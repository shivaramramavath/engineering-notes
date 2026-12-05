# Anti-Pattern: Locks Held Across Network Calls

> **Intent:** Prevent database connection-pool exhaustion and lock-wait cascading failures by splitting external network calls out of database transactions: record `PENDING` in a short TX, call the external API outside TX, and finalize in a second short TX.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Transaction Scope Minimisation](../data-access/05-transactions/00-transaction-scope-minimisation.md), [Long Transaction Hazards](../data-access/05-transactions/05-long-transaction-hazards.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite) + External HTTP / Payment / Email APIs |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

A checkout service opens a database transaction, locks the customer's wallet or order row with `SELECT ... FOR UPDATE`, calls `stripe.charges.create()` over HTTPS, and then commits. Under normal conditions Stripe responds in 400 ms—already 100x slower than a 3 ms database query. When Stripe experiences a brownout and takes 8 seconds (or times out at 30 seconds), every active checkout holds a PostgreSQL connection and row lock for 8–30 seconds. Within seconds, all 20 connections in the API's DB pool are pinned waiting on Stripe, and **even unrelated `GET /health` or `GET /products` endpoints fail with connection-pool timeouts**.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive: Holding a DB connection and row lock across a slow external HTTP call
BEGIN;
SELECT id, status, total_cents FROM orders WHERE id = 'ord_123' FOR UPDATE;
-- App now calls stripe.charge() over HTTPS (500 ms .. 30,000 ms)!
-- Connection pool slot and row lock are held the entire time!
UPDATE orders SET status = 'PAID' WHERE id = 'ord_123';
COMMIT;
```

Why this fails catastrophically:

1. **Connection pool starvation:** A typical DB pool has 10–50 connections. If external HTTP calls take 2 seconds and traffic is 25 req/s, `25 * 2 = 50` connections are occupied simultaneously—100% pool saturation.
2. **Row-lock & deadlock amplification:** Any other request touching that row (or adjacent rows in an index) blocks until the HTTP call finishes.
3. **Database bloat (PostgreSQL MVCC):** Long-running open transactions block `VACUUM` from reclaiming dead tuples across the entire database, degrading query performance everywhere.
4. **Ghost charges on commit failure:** If `stripe.charge()` succeeds and then `COMMIT` fails (or the DB connection drops due to idle timeout), the customer was charged while the order remains unpaid.

## 3. Forces and Constraints

- **Database transactions must be millisecond-short:** Only local SQL reads/writes belong inside `BEGIN ... COMMIT`.
- **Mutual exclusion without long locks:** While the external call is in flight, no second worker/request should start charging the same order. Use an atomic state transition (`PENDING -> CHARGING`) instead of holding a SQL row lock.
- **Crash recovery:** If the process crashes *after* calling Stripe but *before* the second transaction commits `PAID`, a reconciliation job (or webhook) must resolve the `CHARGING` state safely.

## 4. The Pattern

Split the workflow into **three phases** (a micro-Saga / state machine):
1. **Short TX 1 (Reserve/Claim, ~2 ms):** Atomically transition the order from `PENDING` to `CHARGING` (`UPDATE orders SET status = 'CHARGING' WHERE id = $1 AND status = 'PENDING' RETURNING *`) and commit immediately, releasing the DB connection and lock.
2. **External Call (No DB TX, ~400 ms):** Call `stripe.charge(order, idempotencyKey)` with zero DB connections held.
3. **Short TX 2 (Finalize, ~2 ms):** Update the order from `CHARGING` to `PAID` (with `provider_charge_id`) or `FAILED` based on Stripe's response.

```mermaid
flowchart LR
    T1["Short TX 1: UPDATE status = 'CHARGING' WHERE status = 'PENDING'"] -->|"Commit & release DB conn"| Ext["External HTTP: stripe.charge()"]
    Ext -->|"Success"| T2["Short TX 2: UPDATE status = 'PAID' WHERE status = 'CHARGING'"]
    Ext -->|"Declined / Error"| T3["Short TX 2: UPDATE status = 'FAILED' WHERE status = 'CHARGING'"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderPaymentStore
    FUNCTION claimOrderForCharging(orderId) -> Order OR NULL
    FUNCTION markOrderPaid(orderId, chargeId) -> Order
    FUNCTION markOrderFailed(orderId, reason) -> Order
END INTERFACE

FUNCTION processOrderPayment(store, paymentClient, orderId)
    // Phase 1: Short atomic claim (no external I/O)
    order = store.claimOrderForCharging(orderId)
    IF order IS NULL THEN
        RETURN Error(409, "Order not found or already being processed")
    END IF

    // Phase 2: External network call OUTSIDE any DB transaction
    TRY
        charge = paymentClient.charge({
            orderId: order.id,
            amountCents: order.totalCents,
            idempotencyKey: "pay:" + order.id
        })
    CATCH networkOrDeclineError
        // Phase 3a: Short finalize as FAILED (or leave CHARGING for timeout reconciliation)
        IF networkOrDeclineError.isDefinitiveDecline THEN
            store.markOrderFailed(order.id, networkOrDeclineError.message)
        END IF
        THROW networkOrDeclineError
    END TRY

    // Phase 3b: Short finalize as PAID
    RETURN store.markOrderPaid(order.id, charge.id)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class OrderNotClaimableError extends Error {
  constructor(orderId) {
    super(`Order ${orderId} does not exist or is already being processed.`);
    this.name = 'OrderNotClaimableError';
    this.statusCode = 409;
  }
}

/**
 * Charges an order without holding any DB connection or lock across the HTTP call.
 * @param {{
 *   claimForCharging: (orderId: string) => Promise<{ id: string, totalCents: number } | null>,
 *   markPaid: (orderId: string, chargeId: string) => Promise<object>,
 *   markFailed: (orderId: string, reason: string) => Promise<void>
 * }} orderStore
 * @param {{ charge: (req: { amountCents: number, idempotencyKey: string }) => Promise<{ id: string }> }} paymentClient
 * @param {string} orderId
 */
export async function chargeOrderSafely(orderStore, paymentClient, orderId) {
  // Phase 1: Short atomic state transition (PENDING -> CHARGING)
  const claimed = await orderStore.claimForCharging(orderId);
  if (!claimed) {
    throw new OrderNotClaimableError(orderId);
  }

  // Phase 2: Slow network call with ZERO database locks/connections held
  let charge;
  try {
    charge = await paymentClient.charge({
      amountCents: claimed.totalCents,
      idempotencyKey: `order-charge:${claimed.id}`,
    });
  } catch (err) {
    // Only mark FAILED on definitive card declines; leave CHARGING on ambiguous timeouts
    // so a reconciliation job can query Stripe before deciding.
    if (err?.isDefinitiveDecline) {
      await orderStore.markFailed(claimed.id, err.message);
    }
    throw err;
  }

  // Phase 3: Short atomic finalization (CHARGING -> PAID)
  return orderStore.markPaid(claimed.id, charge.id);
}

/**
 * PostgreSQL adapter: every method is a single-statement auto-commit (~1-2 ms).
 */
export function createPgOrderPaymentStore(pool) {
  return {
    async claimForCharging(orderId) {
      const res = await pool.query(
        `UPDATE orders
         SET status = 'CHARGING',
             charging_started_at = NOW()
         WHERE id = $1
           AND status = 'PENDING'
         RETURNING id, total_cents AS "totalCents"`,
        [orderId],
      );
      return res.rows[0] ?? null;
    },

    async markPaid(orderId, chargeId) {
      const res = await pool.query(
        `UPDATE orders
         SET status = 'PAID',
             provider_charge_id = $2,
             paid_at = NOW()
         WHERE id = $1
           AND status = 'CHARGING'
         RETURNING id, status, provider_charge_id AS "providerChargeId"`,
        [orderId, chargeId],
      );
      return res.rows[0];
    },

    async markFailed(orderId, reason) {
      await pool.query(
        `UPDATE orders
         SET status = 'FAILED',
             failure_reason = $2
         WHERE id = $1
           AND status = 'CHARGING'`,
        [orderId, reason],
      );
    },
  };
}
```

### Step-by-Step Explanation

1. **State-machine lock (`PENDING -> CHARGING`):** `claimForCharging` executes a single atomic `UPDATE` (~2 ms) and immediately returns the connection to the pool. Concurrent requests for the same `orderId` get `0` rows and fail fast with `409 Conflict` instead of blocking.
2. **Network call in the clear:** `paymentClient.charge` runs with zero DB connections or locks held. Even if Stripe takes 10 seconds, the DB pool remains free for other users.
3. **Distinguishing definitive declines vs. timeouts:** On a definitive decline (`card_declined`), the order moves to `FAILED` so the user can try another card. On an ambiguous network timeout, it stays `CHARGING` so a background reconciler can check Stripe's status before deciding whether to mark `PAID` or `PENDING`.
4. **Short finalization:** `markPaid` updates the row in ~2 ms with `WHERE status = 'CHARGING'`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Checkout API
    participant DB as PostgreSQL (Pool = 20)
    participant Stripe as Stripe API (2s latency)

    C->>API: POST /orders/ord_1/pay
    API->>DB: UPDATE orders SET status='CHARGING' WHERE id='ord_1' AND status='PENDING'
    DB-->>API: Claimed (2 ms) — DB connection returned to pool!
    API->>Stripe: POST /v1/charges (idempotencyKey: order-charge:ord_1)
    Note over DB: Pool has 20/20 connections free during entire 2s Stripe call
    Stripe-->>API: 200 OK (ch_999)
    API->>DB: UPDATE orders SET status='PAID', charge_id='ch_999' WHERE id='ord_1' AND status='CHARGING'
    DB-->>API: Updated (2 ms)
    API-->>C: 200 OK (PAID)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id                  TEXT PRIMARY KEY,
    total_cents         BIGINT NOT NULL,
    status              TEXT NOT NULL CHECK (status IN ('PENDING', 'CHARGING', 'PAID', 'FAILED')),
    provider_charge_id  TEXT NULL,
    failure_reason      TEXT NULL,
    charging_started_at TIMESTAMPTZ NULL,
    paid_at             TIMESTAMPTZ NULL
);

-- Supports fast reconciliation sweep for stuck CHARGING orders
CREATE INDEX orders_stuck_charging_idx
    ON orders (charging_started_at)
    WHERE status = 'CHARGING';
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`BEGIN; SELECT FOR UPDATE; CALL stripe; COMMIT;` with DB pool size = 2):**

| Time | Req 1 (`ord_1`) | Req 2 (`ord_2`) | Req 3 (`GET /health`) | Free DB Conns |
| :--- | :--- | :--- | :--- | :--- |
| `0 ms` | `BEGIN` + `FOR UPDATE` + calls Stripe (slow 5 s) | `BEGIN` + `FOR UPDATE` + calls Stripe (slow 5 s) | — | **0 / 2** |
| `10 ms` | Waiting on Stripe... | Waiting on Stripe... | `SELECT 1` | **0 / 2 -> TIMEOUT!** |

**Fixed (Short TX -> External Call -> Short TX, DB pool size = 2):**

| Time | Req 1 (`ord_1`) | Req 2 (`ord_2`) | Req 3 (`GET /health`) | Free DB Conns |
| :--- | :--- | :--- | :--- | :--- |
| `0 ms` | `UPDATE -> CHARGING` (2 ms) | — | — | `1 / 2` -> `2 / 2` |
| `2 ms` | Calling Stripe (no DB conn) | `UPDATE -> CHARGING` (2 ms) | `SELECT 1` (1 ms) | **2 / 2 (All healthy!)** |
| `2000 ms` | `UPDATE -> PAID` (2 ms) | `UPDATE -> PAID` (2 ms) | — | `2 / 2` |

## 9. Round Trips, Locks & Consistency Level

- **Naive DB lock duration:** `500 ms – 30,000 ms` (entire external HTTP call).
- **Fixed DB lock duration:** `~2 ms` per short statement (0 ms during HTTP call).
- **Consistency level:** Eventual/reconciled consistency across DB and Stripe; guaranteed mutual exclusion via `PENDING -> CHARGING` conditional update.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Crash during `CHARGING`** | Order stays in `CHARGING` even if Stripe succeeded or never received the call. | Run a reconciliation job for `status = 'CHARGING' AND charging_started_at < NOW() - INTERVAL '2 minutes'` that queries Stripe by `idempotencyKey` and finalizes `PAID` or resets to `PENDING`. |
| **Concurrent pay click** | Second request arrives while first is calling Stripe. | `claimForCharging` sees `status = 'CHARGING'`, returns `null`, and fails fast with `409`. |
| **DB `markPaid` fails after Stripe succeeds** | Order stays `CHARGING` while Stripe has the charge. | Retry `markPaid` briefly, or let the webhook/reconciliation job catch it using `provider_charge_id` / `idempotencyKey`. |

## 11. Security & Privacy Notes

- **Timeout hygiene:** Always set strict HTTP client timeouts (e.g., `AbortSignal.timeout(5000)`) on external calls so worker threads/event-loop handlers don't hang indefinitely.
- **Webhook verification:** If reconciliation also listens to Stripe webhooks (`charge.succeeded`), verify the webhook HMAC signature before updating `orders`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... SET status = 'CHARGING' WHERE id = $1 AND status = 'PENDING' RETURNING *` + partial index `WHERE status = 'CHARGING'` | Set `idle_in_transaction_session_timeout` and `statement_timeout` to catch accidental long transactions. |
| **MySQL** | `UPDATE ... SET status = 'CHARGING' WHERE id = ? AND status = 'PENDING'` (check `affectedRows === 1`) | InnoDB row locks held across network calls also block gap/next-key locks. |
| **SQLite** | Short `UPDATE` statements in `WAL` mode | Crucial in SQLite because SQLite only allows **1 writer at a time**; holding a write lock during HTTP freezes all writes in the entire app! |
| **MongoDB** | `findOneAndUpdate({ _id: id, status: 'PENDING' }, { $set: { status: 'CHARGING', chargingStartedAt: new Date() } })` | Atomic per-document without multi-document transactions. |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "#s = :pending"` | Zero connection pool to exhaust, but state-machine `CHARGING` still prevents double-charges. |
| **Redis** | Short-TTL lease `SET lock:order:{id} token NX PX 10000` (only as optimization alongside DB state) | Never rely on Redis alone for financial state; always persist `CHARGING` in the primary DB. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Slow external API | Mock `paymentClient.charge` with 2-second delay; DB pool size = 1 | Other DB queries (`GET /health`) succeed immediately during the 2-second delay. |
| Concurrent double-pay | `Promise.all` calling `chargeOrderSafely` twice for `ord_1` | Exactly 1 claims `CHARGING` and calls `paymentClient.charge`; 1 throws `OrderNotClaimableError` (`409`). |
| Definitive decline | `paymentClient.charge` throws `{ isDefinitiveDecline: true }` | Order transitions to `FAILED`. |
| Ambiguous timeout | `paymentClient.charge` throws network timeout | Order remains `CHARGING` for safe reconciliation. |

## 14. When NOT to Use It

- **Local same-DB multi-table writes:** Updating `orders` and `outbox` in the same database has no external network call—do those in one short ACID transaction.
- **Fire-and-forget non-critical calls:** Just enqueue an `outbox` row in TX 1 and let a background worker make the HTTP call later.

## 15. Related Patterns

- [Transaction Scope Minimisation](../data-access/05-transactions/00-transaction-scope-minimisation.md)
- [Long Transaction Hazards](../data-access/05-transactions/05-long-transaction-hazards.md)
- [Timeouts and Reconciliation Jobs](../consistency-and-concurrency/04-workflows/04-timeouts-and-reconciliation-jobs.md)
- [Anti-Pattern: Dual Writes](./02-dual-writes.md)
- [Anti-Pattern: Retries Without Idempotency](./07-retries-without-idempotency.md)

## 16. Interview Questions

1. **Why is holding a SQLite write transaction open during an HTTP call even worse than in PostgreSQL?**
   <details><summary>Answer</summary>PostgreSQL locks only the selected row(s) and consumes 1 connection from the pool. SQLite allows only **one writer at a time for the entire database file**—holding a write transaction open during a 2-second HTTP call freezes every single write across the entire application for 2 seconds.</details>

2. **What happens if the server crashes after `stripe.charge()` succeeds, before `markOrderPaid()` commits?**
   <details><summary>Answer</summary>The order remains in `CHARGING` with `charging_started_at` set. A background reconciliation job sweeps stale `CHARGING` orders, queries Stripe using the deterministic `idempotencyKey` (`order-charge:<orderId>`), sees the charge succeeded, and transitions the order to `PAID`.</details>

3. **How can you detect this anti-pattern in production PostgreSQL?**
   <details><summary>Answer</summary>Monitor `pg_stat_activity` for sessions in state `'idle in transaction'` lasting > 100 ms, and configure `idle_in_transaction_session_timeout` so runaway transactions are aborted automatically.</details>

## 17. Exercises

1. **Reconciliation job:** Write a `reconcileStuckCharges(store, paymentClient)` function that fetches orders stuck in `CHARGING` for > 2 minutes, checks `paymentClient.getByIdempotencyKey(...)`, and calls `markPaid` or resets `CHARGING -> PENDING`.
2. **Inventory + payment:** Combine [Select-Then-Update](./01-select-then-update.md) with this pattern: reserve inventory (`stock = stock - qty`) in TX 1, call Stripe outside TX, and release inventory in TX 2 if Stripe declines.

## 18. Summary

- Never make external HTTP, gRPC, SMTP, or slow I/O calls inside an open database transaction.
- Transition a durable state column (`PENDING -> CHARGING`) in a fast 2 ms transaction, perform the network call with zero DB locks held, and finalize (`PAID` / `FAILED`) in a second 2 ms transaction.
- Always pair `CHARGING` states with deterministic idempotency keys and a reconciliation sweep.

## 19. Further Reading

- PostgreSQL Documentation: [`idle_in_transaction_session_timeout`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-IDLE-IN-TRANSACTION-SESSION-TIMEOUT)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 9 (Distributed Transactions & Sagas)

---

**Navigation:** [Previous: Anti-Pattern: Retries Without Idempotency](./07-retries-without-idempotency.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Cache as Source of Truth](./09-cache-as-source-of-truth.md)
