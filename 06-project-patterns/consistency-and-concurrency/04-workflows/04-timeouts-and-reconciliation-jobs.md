# Timeouts and Reconciliation Jobs

> **Intent:** Recover orders, payments, and reservations stuck in intermediate states (`PENDING`, `AUTHORIZED`) by periodically sweeping stale records and querying the external provider's status API by `idempotency_key`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [State Machines for Orders and Payments](./03-state-machines-for-orders-and-payments.md), [Row and Advisory Locks](../02-locking/01-row-and-advisory-locks.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB |
| **Estimated Time** | 25–35 min |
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

Even with idempotency keys and webhooks, distributed workflows inevitably get stuck in intermediate states:
- **Dropped or delayed webhooks:** Stripe charges a customer's card, but a firewall blip or server restart drops the webhook—leaving the order in `PENDING` forever while the customer's card was charged.
- **Abandoned checkouts:** A user opens checkout, holds 2 concert tickets (`PENDING`), and closes their browser tab—never completing payment.
- **Timeout ambiguity:** Your API calls `paymentProvider.charge()` and hits a 10-second socket timeout. You don't know whether the provider processed the charge or never received it.

Without an automated reconciliation sweep, stuck orders accumulate, held inventory/seats never return to the pool, and customers are charged without receiving their orders.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: blindly cancelling all stale PENDING orders without checking the payment provider!
async function expireStaleOrdersNaive(db, inventory) {
  const stale = await db.queryAll(
    `SELECT id, sku, qty FROM orders WHERE status = 'PENDING' AND updated_at < NOW() - INTERVAL '10 minutes'`
  );
  for (const order of stale) {
    await db.execute(`UPDATE orders SET status = 'CANCELLED' WHERE id = $1`, [order.id]);
    await inventory.release(order.sku, order.qty);
    // BUG: If Stripe actually captured payment (webhook was dropped), we just cancelled a PAID order!
  }
}
```

**Why it fails:**
1. **Blind cancellation:** Cancelling a `PENDING` order without querying the payment provider first can cancel an order that the customer **actually paid for** (e.g., when the webhook was lost).
2. **No worker locking / concurrency safety:** Two cron pods running at the same minute will select and process the same stale rows simultaneously.
3. **Unguarded state update:** If the real webhook arrives at the exact moment the reaper runs, an unguarded `UPDATE` overwrites `PAID` with `CANCELLED`.

## 3. Forces and Constraints

- **Provider is source of truth for payment state:** Before expiring a `PENDING` or `AUTHORIZED` order, query the payment provider by `idempotency_key` / `payment_intent_id`.
- **Safe multi-worker sweeping:** Use `FOR UPDATE SKIP LOCKED` (or lease timestamps) so parallel reconciliation workers never process the same stale order.
- **Guarded transitions:** Every reconciliation outcome (`PAID` or `CANCELLED`) must use the guarded state-machine `UPDATE ... WHERE id = $1 AND status = $2`.
- **Grace period:** Wait long enough (e.g., `10 minutes`) so normal in-flight checkouts and webhook deliveries aren't interrupted.

## 4. The Pattern

- **Why:** Webhooks get dropped, payment callbacks time out, and users close tabs mid-checkout—leaving orders stuck in `PENDING` or `AUTHORIZED`.
- **Pattern:** Schedule a periodic **reconciliation sweep** (`WHERE status = 'PENDING' AND updated_at < NOW() - 10 MINUTES`) that queries the payment provider's status API (by `idempotency_key`) and either completes (`PAID`) or cancels/releases holds (`CANCELLED`).

```mermaid
flowchart TD
    Cron["Periodic Reconciliation Job"] --> Sweep["Claim stale orders (status IN ('PENDING','AUTHORIZED') AND updated_at < NOW() - 10m)"]
    Sweep --> Query["Query Payment Provider by idempotency_key / intent_id"]
    Query --> Paid{"Provider says SUCCEEDED?"}
    Paid -- Yes --> Complete["Guarded UPDATE -> PAID + trigger fulfillment"]
    Paid -- No --> Void["Cancel intent at provider (if needed) + Guarded UPDATE -> CANCELLED + release holds"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION reconcileStaleOrders(db, paymentProvider, inventory, batchSize=50)
    staleOrders = db.queryAll("
        SELECT id, status, payment_intent_id, idempotency_key, sku, qty
        FROM orders
        WHERE status IN ('PENDING', 'AUTHORIZED')
          AND updated_at < NOW() - INTERVAL '10 minutes'
        ORDER BY updated_at ASC
        LIMIT $1
    ", batchSize)

    FOR EACH order IN staleOrders
        // 1. Check authoritative status at payment provider (outside DB TX!)
        remote = paymentProvider.getStatusByIdempotencyKey(order.idempotency_key)

        IF remote.status == 'SUCCEEDED' THEN
            transitionOrderGuarded(db, order.id, order.status, 'PAID')
        ELSE IF remote.status IN ('NOT_FOUND', 'FAILED', 'EXPIRED', 'REQUIRES_PAYMENT_METHOD') THEN
            IF remote.status == 'REQUIRES_CAPTURE' THEN
                paymentProvider.cancelIntent(remote.intentId, key=order.idempotency_key + ":cancel")
            END IF
            txRunner.withTransaction(tx =>
                moved = tx.guardedUpdate(order.id, order.status, 'CANCELLED')
                IF moved THEN inventory.releaseInTx(tx, order.sku, order.qty, key=order.id + ":timeout_release")
            )
        END IF
    END FOR
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * Reconciles stuck PENDING / AUTHORIZED orders against the payment provider.
 * Designed to be safe when triggered by cron, multiple pods, or alongside live webhooks.
 */
export async function reconcileStaleOrders(
  { txRunner, paymentProvider, inventory },
  { staleAfterMinutes = 10, batchSize = 50 } = {}
) {
  // Step 1: Fetch candidate stale orders (short read, no locks held across HTTP!)
  const candidates = await txRunner.queryAll(
    `SELECT id, status, idempotency_key, payment_intent_id, sku, qty
     FROM orders
     WHERE status IN ('PENDING', 'AUTHORIZED')
       AND updated_at < NOW() - ($1 || ' minutes')::interval
     ORDER BY updated_at ASC
     LIMIT $2`,
    [String(staleAfterMinutes), batchSize]
  );

  const summary = { checked: 0, completed: 0, cancelled: 0, skipped: 0 };

  for (const order of candidates) {
    summary.checked += 1;

    // Step 2: Query payment provider outside any DB transaction
    const remote = await paymentProvider.fetchStatus({
      idempotencyKey: order.idempotency_key,
      paymentIntentId: order.payment_intent_id,
    });

    if (remote.status === 'SUCCEEDED') {
      // Missed webhook! Complete the order using guarded transition
      const moved = await txRunner.queryOne(
        `UPDATE orders
         SET status = 'PAID', updated_at = NOW()
         WHERE id = $1 AND status = $2
         RETURNING id`,
        [order.id, order.status]
      );
      if (moved) summary.completed += 1;
      else summary.skipped += 1;
      continue;
    }

    if (remote.status === 'AUTHORIZED') {
      // Cancel uncaptured auth at provider before releasing local order
      await paymentProvider.cancelAuthorization({
        paymentIntentId: remote.paymentIntentId,
        idempotencyKey: `${order.idempotency_key}:reconcile_cancel`,
      });
    }

    if (['NOT_FOUND', 'FAILED', 'CANCELED', 'AUTHORIZED'].includes(remote.status)) {
      // Step 3: Atomically cancel order & release inventory in 1 local TX
      const cancelled = await txRunner.withTransaction(async (tx) => {
        const moved = await tx.queryOne(
          `UPDATE orders
           SET status = 'CANCELLED', updated_at = NOW()
           WHERE id = $1 AND status = $2
           RETURNING id`,
          [order.id, order.status]
        );
        if (!moved) return false;

        await inventory.releaseIdempotent(tx, {
          sku: order.sku,
          qty: order.qty,
          idempotencyKey: `reconcile:${order.id}:release`,
        });
        return true;
      });

      if (cancelled) summary.cancelled += 1;
      else summary.skipped += 1;
    } else {
      // e.g. provider says PROCESSING -> leave for next sweep
      summary.skipped += 1;
    }
  }

  return summary;
}
```

### Step-by-Step Explanation
1. **Short read for candidates:** The initial `SELECT` fetches up to `batchSize` orders stuck in `PENDING` or `AUTHORIZED` past `staleAfterMinutes`, without holding any DB locks while calling the payment provider.
2. **Authoritative provider check:** `paymentProvider.fetchStatus` queries the gateway by `idempotencyKey` / `paymentIntentId`. If the charge actually `SUCCEEDED` (a dropped webhook), reconciliation heals the order to `PAID` instead of wrongly cancelling it.
3. **Cancel before release:** If the payment was `AUTHORIZED` (held, not captured), it voids the authorization at the provider first so the customer cannot be captured later.
4. **Atomic cancel + inventory release:** The DB transaction uses a guarded `UPDATE ... WHERE id = $1 AND status = $2 RETURNING id`. If a live webhook beat the reconciliation job by 1 millisecond, `moved` is `null` and inventory is not released.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Job as Reconciliation Job
    participant DB as Orders & Inventory DB
    participant Pay as Payment Provider

    Job->>DB: SELECT stale orders (updated_at < NOW() - 10m)
    DB-->>Job: [Order #501 (PENDING), Order #502 (PENDING)]

    Job->>Pay: GET status (idempotency_key=ord_501)
    Pay-->>Job: SUCCEEDED (webhook was dropped!)
    Job->>DB: UPDATE orders SET status='PAID' WHERE id=501 AND status='PENDING'
    DB-->>Job: 1 row updated (Healed!)

    Job->>Pay: GET status (idempotency_key=ord_502)
    Pay-->>Job: NOT_FOUND (user abandoned tab)
    Job->>DB: BEGIN; UPDATE orders SET status='CANCELLED' WHERE id=502 AND status='PENDING'; release stock; COMMIT
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id                 BIGINT PRIMARY KEY,
    idempotency_key    TEXT NOT NULL UNIQUE,
    payment_intent_id  TEXT,
    sku                TEXT NOT NULL,
    qty                INTEGER NOT NULL,
    status             TEXT NOT NULL CHECK (status IN (
                           'PENDING', 'AUTHORIZED', 'PAID', 'CANCELLED', 'REFUNDED'
                       )),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partial index makes the periodic reconciliation sweep O(stuck rows), not O(all orders)
CREATE INDEX idx_orders_reconcile_pending
    ON orders (updated_at ASC)
    WHERE status IN ('PENDING', 'AUTHORIZED');
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Blind Timeout Cancellation):**
| Step | Order `#501` Reality | Reconciliation Job | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Stripe charged card; webhook dropped | Sees `PENDING` > 10m | Assumes unpaid |
| 2 | Customer's bank shows `-$50` | Sets `status = 'CANCELLED'` | **Angry customer:** charged, order cancelled! |

**Fixed (Provider-Verified Reconciliation + Guarded Update):**
| Step | Order `#501` Reality | Reconciliation Job | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Stripe charged card; webhook dropped | Queries Stripe by `idempotency_key` | Learns `SUCCEEDED` |
| 2 | — | `UPDATE ... WHERE status='PENDING'` → `PAID` | **Self-healed:** order completed |
| 3 | *(Meanwhile)* Order `#502` abandoned | Queries Stripe → `NOT_FOUND` | Cancelled + stock released |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 batched `SELECT` for candidates + 1 external HTTP check per candidate + 1 guarded `UPDATE` (or 1 short TX) per candidate.
- **Locking / Isolation:** Zero DB locks held during external HTTP calls; guarded `WHERE status = $2` prevents races with live webhooks at `READ COMMITTED`.
- **Observed verification:** A partial index `WHERE status IN ('PENDING', 'AUTHORIZED')` keeps the sweep fast (sub-millisecond) even on tables with tens of millions of completed orders.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Provider API is down during sweep** | `fetchStatus` throws `503` | Log and continue to next order (or abort batch); `updated_at` stays old so next sweep retries |
| **Order `PROCESSING` at provider (e.g., ACH / 3DS)** | Payment is legitimately still pending after 10 min | Use a longer timeout for async payment methods (e.g., 24h for ACH/SEPA) or skip when `remote.status === 'PROCESSING'` |
| **Two reconciliation cron pods run simultaneously** | Both pick the same 50 `candidates` | Acquire a cluster-wide [Distributed Lock](../02-locking/02-distributed-lock-with-token-and-ttl.md) or [Advisory Lock](../02-locking/01-row-and-advisory-locks.md) for the job, or claim rows with `reconcile_lease_until` |
| **Stuck order fails reconciliation repeatedly** | Same 50 broken orders fill `LIMIT 50` forever, starving newer orders! | Add `reconcile_attempts` / `next_reconcile_at` exponential backoff and alert after N attempts |

## 11. Security & Privacy Notes

- **API key scoping:** Reconciliation workers only need read + cancel/void permissions on the payment provider, not unrestricted admin/payout keys.
- **Log hygiene:** Log `order.id`, `status`, and `remote.status`—never full payment tokens or customer PII.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Partial index `WHERE status IN ('PENDING', 'AUTHORIZED')` + guarded `UPDATE` | Partial index avoids scanning historical `PAID`/`CANCELLED` rows |
| **MySQL** | Composite index `(status, updated_at)` + `affectedRows === 1` | No partial indexes in MySQL; composite index handles range scan cleanly |
| **SQLite** | Partial index `WHERE status IN ('PENDING', 'AUTHORIZED')` | Keep batch transactions small |
| **MongoDB** | Partial index `{ status: 1, updatedAt: 1 }` + `findOneAndUpdate` | Filter `partialFilterExpression: { status: { $in: ['PENDING', 'AUTHORIZED'] } }` |
| **DynamoDB** | Sparse GSI on `pending_pk` (removed when order transitions to `PAID`/`CANCELLED`) | Sparse GSI is the DynamoDB equivalent of a partial index |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Dropped webhook healed | Order `PENDING` > 10m; mock provider returns `SUCCEEDED` | Order transitions to `PAID`; inventory stays reserved |
| Abandoned checkout | Order `PENDING` > 10m; mock provider returns `NOT_FOUND` | Order transitions to `CANCELLED`; inventory released once |
| Race with live webhook | Webhook updates to `PAID` while `fetchStatus` is in flight | Guarded `UPDATE` returns 0 rows; `skipped` increments, no double-release |
| Fresh order untouched | Order `PENDING` for 2 minutes | Not returned by sweep |

## 14. When NOT to Use It

- **Purely local operations:** If no external webhook, user tab-close, or third-party API is involved, a local ACID transaction never gets "stuck" in an intermediate state.

## 15. Related Patterns

- [State Machines for Orders and Payments](./03-state-machines-for-orders-and-payments.md)
- [Seat Booking with Holds and Expiry](../03-limits-and-quotas/04-seat-booking-with-holds-and-expiry.md)
- [Compensation and Undo](./02-compensation-and-undo.md)
- [Saga in Project Terms](./00-saga-in-project-terms.md)

## 16. Interview Questions

1. **Why shouldn't a timeout job just cancel every `PENDING` order older than 10 minutes without calling the payment provider?**
<details>
<summary>Answer</summary>
Because the user may have actually completed payment, and the confirmation webhook was dropped or delayed. Cancelling blindly creates a silent charge-without-order bug. Always query the payment provider's status API by `idempotency_key` first.
</details>

2. **How do you prevent a reconciliation job from starving new stuck orders if 50 permanently broken orders keep failing?**
<details>
<summary>Answer</summary>
Add a `next_reconcile_at` timestamp (with exponential backoff) and `reconcile_attempts` counter. When a record fails reconciliation, bump `next_reconcile_at` into the future so it drops out of the immediate `LIMIT 50` window, and route it to an ops alert after max attempts.
</details>

3. **Why is a partial index (`WHERE status IN ('PENDING', 'AUTHORIZED')`) critical for the reconciliation query?**
<details>
<summary>Answer</summary>
An `orders` table grows indefinitely with `PAID` and `CANCELLED` rows (99.9%+ of the table). A partial index only indexes active intermediate rows, keeping the sweep tiny and fast regardless of total historical order volume.
</details>

## 17. Exercises

1. **Backoff & DLQ:** Add `reconcile_attempts` and `next_reconcile_at` to `orders` so any order that throws during `fetchStatus` backs off exponentially and escalates after 5 failed sweeps.
2. **Cluster singleton:** Wrap `reconcileStaleOrders` with [Distributed Lock with Token and TTL](../02-locking/02-distributed-lock-with-token-and-ttl.md) so only one cron pod runs the sweep at a time.

## 18. Summary

- **Webhooks are unreliable:** Always back event-driven payment flows with a periodic reconciliation sweep.
- **Verify before cancelling:** Query the payment provider by `idempotency_key` before expiring `PENDING`/`AUTHORIZED` orders.
- **Guard every mutation:** Use `WHERE id = $1 AND status = $2` so reconciliation never clobbers a concurrent live webhook.

## 19. Further Reading

- [Stripe: Designing Robust Payment Integrations & Reconciliation](https://docs.stripe.com/webhooks#handle-duplicate-events)
- [PostgreSQL Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)

---

**Navigation:** [Previous: State Machines for Orders and Payments](./03-state-machines-for-orders-and-payments.md) | [Section Index](./README.md) | [Next: —](—)
