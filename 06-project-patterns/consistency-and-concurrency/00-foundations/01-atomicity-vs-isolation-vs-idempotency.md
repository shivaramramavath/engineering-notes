# Atomicity vs Isolation vs Idempotency

> **Intent:** Distinguish Atomicity (all-or-nothing), Isolation (concurrent safety), and Idempotency (retry safety) so you never rely on database transactions alone to stop duplicate requests.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Race Condition Catalogue](./00-race-condition-catalogue.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite) |
| **Estimated Time** | 20–30 min |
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

Engineers frequently assume that wrapping a `POST /orders` handler in `BEGIN ... COMMIT` with `ISOLATION LEVEL SERIALIZABLE` makes it "safe." Then a mobile user taps **Place Order** on a flaky subway connection:

1. Request 1 reaches the server, runs an atomic `SERIALIZABLE` transaction (inserts order, debits wallet), and commits.
2. The `201 Created` response drops before reaching the phone.
3. The client automatically retries `POST /orders` 2 seconds later.
4. Request 2 runs in a **brand-new** `SERIALIZABLE` transaction, sees the updated committed state, and creates a **second order** and a **second wallet debit**.

Atomicity and Isolation protect **within** and **between** concurrent transactions—they do **nothing** against sequential retries of the same logical request.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: Atomic + SERIALIZABLE, but NOT idempotent
export async function naiveCreateOrder(pool, { userId, items, totalCents }) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN ISOLATION LEVEL SERIALIZABLE');

    const debit = await client.query(
      'UPDATE wallets SET balance_cents = balance_cents - $2 WHERE user_id = $1 AND balance_cents >= $2 RETURNING balance_cents',
      [userId, totalCents]
    );
    if (debit.rowCount === 0) {
      await client.query('ROLLBACK');
      return { status: 402, body: { error: 'Insufficient funds' } };
    }

    const order = await client.query(
      'INSERT INTO orders (user_id, total_cents, status) VALUES ($1, $2, $3) RETURNING id',
      [userId, totalCents, 'CONFIRMED']
    );

    await client.query('COMMIT');
    return { status: 201, body: { orderId: order.rows[0].id } };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

**Why it fails:**
- **Atomicity works:** If `INSERT INTO orders` fails, the wallet debit rolls back.
- **Isolation works:** If two *different* orders race, `SERIALIZABLE` prevents negative balance or dirty reads.
- **Idempotency is missing:** When the *same* `POST /orders` is retried after a dropped `201`, the second transaction commits cleanly and charges the user twice.

## 3. Forces and Constraints

- **Orthogonal guarantees:** You cannot trade Atomicity for Idempotency or Isolation for Atomicity; real payment/order endpoints need all three.
- **Sequential vs. Concurrent duplicates:** Isolation handles *overlapping* transactions; Idempotency handles *both* overlapping and sequential retries.
- **Cost of `SERIALIZABLE`:** Using `SERIALIZABLE` everywhere increases `40001` aborts under contention; often `READ COMMITTED` + atomic `UPDATE` + `Idempotency-Key` achieves the same safety with higher throughput.
- **RFC 9110 semantics:** `GET`, `PUT`, and `DELETE` are defined as idempotent by HTTP semantics, whereas `POST` and `PATCH` require explicit `Idempotency-Key` or natural unique keys.

## 4. The Pattern

Combine all three properties deliberately:
1. **Atomicity (`BEGIN ... COMMIT`):** Debit wallet, insert order, and record the idempotency outcome in **one** transaction so all succeed or all roll back.
2. **Isolation (`READ COMMITTED` + row lock / `SERIALIZABLE`):** Prevent concurrent transactions from reading uncommitted state or corrupting invariants.
3. **Idempotency (`Idempotency-Key` + `UNIQUE`):** Ensure executing the same logical request $N$ times produces the exact same final state and response as executing it once.

```mermaid
flowchart LR
    Req["Incoming Request<br/>(Idempotency-Key: K1)"] --> Idem{"Idempotency<br/>Check (UNIQUE)"}
    Idem -->|"Already Completed"| Replay["Replay Stored 201<br/>(No Side Effects)"]
    Idem -->|"First Attempt"| TX["BEGIN Transaction (Atomicity)"]
    TX --> Iso["Atomic Debit + Insert Order<br/>(Isolation: Row Lock / SERIALIZABLE)"]
    Iso --> Save["Save Response for K1<br/>COMMIT"]
    Save --> Resp["Return 201 Created"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderTransactionPort
    FUNCTION executeIdempotentOrder(tenantId, idempotencyKey, reqHash, userId, totalCents) -> Response
END INTERFACE

FUNCTION placeOrder(port, tenantId, idempotencyKey, payload)
    IF idempotencyKey IS EMPTY THEN RETURN status(400, "Missing Idempotency-Key")
    reqHash = SHA256(CANONICAL_JSON(payload))
    RETURN CALL port.executeIdempotentOrder(tenantId, idempotencyKey, reqHash, payload.userId, payload.totalCents)
END FUNCTION
```

### Clean JavaScript Implementation

```js
import { createHash } from 'node:crypto';

export function hashPayload(payload) {
  const canonical = JSON.stringify(payload, Object.keys(payload).sort());
  return createHash('sha256').update(canonical).digest('hex');
}

export class AtomicIdempotentOrderAdapter {
  constructor(pool) {
    this.pool = pool;
  }

  async executeIdempotentOrder({ tenantId, idempotencyKey, reqHash, userId, totalCents }) {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');

      // 1. Idempotency claim inside the same ACID transaction
      const claim = await client.query(
        `INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, expires_at)
         VALUES ($1, $2, $3, 'IN_PROGRESS', NOW() + INTERVAL '24 hours')
         ON CONFLICT (tenant_id, idempotency_key) DO NOTHING
         RETURNING id`,
        [tenantId, idempotencyKey, reqHash]
      );

      if (claim.rowCount === 0) {
        const existing = await client.query(
          `SELECT request_hash, status, response_code, response_body
           FROM idempotency_keys
           WHERE tenant_id = $1 AND idempotency_key = $2
           FOR UPDATE`,
          [tenantId, idempotencyKey]
        );
        const row = existing.rows[0];
        await client.query('COMMIT');

        if (row.request_hash !== reqHash) {
          return { status: 422, body: { error: 'Idempotency-Key reused with different payload' } };
        }
        if (row.status === 'IN_PROGRESS') {
          return { status: 409, body: { error: 'Request still in progress' } };
        }
        return { status: row.response_code, body: row.response_body };
      }

      // 2. Isolation + Atomicity: atomic conditional debit
      const debit = await client.query(
        `UPDATE wallets
         SET balance_cents = balance_cents - $2
         WHERE user_id = $1 AND balance_cents >= $2
         RETURNING balance_cents`,
        [userId, totalCents]
      );

      let responseCode;
      let responseBody;

      if (debit.rowCount === 0) {
        responseCode = 402;
        responseBody = { error: 'Insufficient funds' };
      } else {
        const order = await client.query(
          `INSERT INTO orders (user_id, total_cents, status)
           VALUES ($1, $2, 'CONFIRMED')
           RETURNING id`,
          [userId, totalCents]
        );
        responseCode = 201;
        responseBody = { orderId: order.rows[0].id, remainingBalance: debit.rows[0].balance_cents };
      }

      // 3. Persist response atomically with business state
      await client.query(
        `UPDATE idempotency_keys
         SET status = 'COMPLETED', response_code = $3, response_body = $4
         WHERE tenant_id = $1 AND idempotency_key = $2`,
        [tenantId, idempotencyKey, responseCode, JSON.stringify(responseBody)]
      );

      await client.query('COMMIT');
      return { status: responseCode, body: responseBody };
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}
```

### Step-by-Step Explanation

1. **Idempotency claim (`INSERT ... ON CONFLICT DO NOTHING`):** Guarantees that at most one execution of `(tenantId, idempotencyKey)` proceeds to mutate state, whether the duplicate arrives concurrently or 10 minutes later.
2. **Isolation (`UPDATE wallets ... WHERE balance_cents >= $2` + row lock):** Under `READ COMMITTED`, PostgreSQL locks the `wallets` row for `user_id` until `COMMIT`, preventing concurrent orders (with *different* idempotency keys) from double-spending the wallet.
3. **Atomicity (`BEGIN ... COMMIT`):** The wallet debit, order creation, and `idempotency_keys` completion all commit together. If any step throws (e.g., DB crash), `ROLLBACK` undoes the wallet debit, order insert, and the `IN_PROGRESS` key so a retry can cleanly re-execute.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Mobile Client
    participant API as Order API
    participant DB as PostgreSQL

    C->>API: POST /orders (Key: K1)
    API->>DB: BEGIN + INSERT K1 + Debit Wallet + INSERT Order + Update K1=COMPLETED + COMMIT
    DB-->>API: Committed (orderId: 901)
    API--xC: 201 Created (Dropped by network!)

    Note over C: Client times out and retries with same Key: K1
    C->>API: POST /orders (Key: K1)
    API->>DB: INSERT K1 -> Conflict! SELECT stored response
    DB-->>API: status=COMPLETED, code=201, body={orderId: 901}
    API-->>C: 201 Created ({orderId: 901}) - No second debit!
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE wallets (
    user_id       BIGINT PRIMARY KEY,
    balance_cents BIGINT NOT NULL CHECK (balance_cents >= 0)
);

CREATE TABLE orders (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES wallets(user_id),
    total_cents BIGINT NOT NULL CHECK (total_cents > 0),
    status      TEXT NOT NULL
);

CREATE TABLE idempotency_keys (
    id              BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id       TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_code   INT NULL,
    response_body   JSONB NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SERIALIZABLE` without `Idempotency-Key`):**
| Step | Attempt 1 | Attempt 2 (Retry after dropped 201) | Wallet Balance | Orders Created |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN SERIALIZABLE`, debit 50, insert order #1, `COMMIT` | — | `100 → 50` | 1 |
| 2 | `201` lost on network | — | `50` | 1 |
| 3 | — | `BEGIN SERIALIZABLE`, debit 50, insert order #2, `COMMIT` | `50 → 0` | **2 (Bug!)** |

**Fixed (Atomicity + Isolation + Idempotency):**
| Step | Attempt 1 (`K1`) | Attempt 2 (`K1` Retry) | Wallet Balance | Orders Created |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN`, claim `K1`, debit 50, insert order #1, save `K1=201`, `COMMIT` | — | `100 → 50` | 1 |
| 2 | `201` lost on network | — | `50` | 1 |
| 3 | — | Claim `K1` conflicts → read `K1=COMPLETED (201)` | `50` | **1 (Safe!)** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 4 (`BEGIN`, `UPDATE`, `INSERT`, `COMMIT`).
- **Fixed round trips:** 5 inside one transaction (`BEGIN`, `INSERT` key, `UPDATE` wallet, `INSERT` order, `UPDATE` key, `COMMIT`); 2 on replay.
- **Locking / Isolation:** `READ COMMITTED` suffices here because `UPDATE wallets` acquires a row lock and `idempotency_keys` uses a `PRIMARY KEY` unique index. Use `SERIALIZABLE` only if cross-row invariants (e.g., global daily spend across multiple accounts) are involved.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Crash before `COMMIT`** | PostgreSQL rolls back `idempotency_keys` insert, debit, and order | Client retry acquires `K1` cleanly |
| **Concurrent retry while first TX is open** | `INSERT` blocks on index lock until first TX commits or rolls back | Use `ON CONFLICT DO NOTHING` or short lock timeout; return `409` if `IN_PROGRESS` |
| **Same key, different payload** | Client bug reuses `K1` for a $500 order after a $50 order | Compare `request_hash`; return `422 Unprocessable Entity` |
| **`402 Insufficient Funds` cached** | Should deterministic `4xx` business failures be cached? | Yes, caching `402` prevents re-running failed attempts; use a fresh key after topping up |

## 11. Security & Privacy Notes

- **Tenant scoping:** Always key on `(tenant_id, idempotency_key)` so Tenant A cannot probe or collide with Tenant B's keys.
- **Hash canonicalization:** Sort object keys or hash raw request bytes consistently so whitespace differences don't trigger false `422` mismatches.
- **No sensitive tokens in `response_body`:** Redact secrets before persisting `response_body` in `idempotency_keys`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Single ACID TX with `ON CONFLICT DO NOTHING` + `UPDATE ... WHERE` | `ROLLBACK` cleans up `idempotency_keys` automatically on crash |
| **MySQL (InnoDB)** | `INSERT IGNORE INTO idempotency_keys` inside `START TRANSACTION` | Check `affectedRows === 0` to detect duplicate |
| **SQLite** | `BEGIN IMMEDIATE` + `INSERT OR IGNORE` | `BEGIN IMMEDIATE` acquires write lock upfront, avoiding `SQLITE_BUSY` mid-TX |
| **Redis** | Lua script (`SET NX` + `DECRBY` + `HSET`) | Atomic per-key/single-shard, but no multi-table relational foreign keys |
| **MongoDB** | Multi-document transaction (`session.withTransaction`) | Requires replica set; single-doc embedding is faster if order+key fit one doc |
| **DynamoDB** | `TransactWriteItems` (`Put` idempotency item + `Update` wallet `ConditionExpression`) | Max 100 items per transaction; 4 MB total size limit |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Balance `100`, order `40`, key `K1` | `201`, balance `60`, 1 order |
| Sequential retry | Replay `POST /orders` with `K1` after `201` | `201` with same `orderId`, balance still `60`, 1 order |
| Concurrent duplicate | 5 parallel `POST /orders` with `K1` | 1 creates order; 4 replay `201` (or `409` while in flight) |
| Concurrent distinct keys | Balance `100`, 2 parallel `60` orders (`K1`, `K2`) | 1 gets `201` (balance `40`), 1 gets `402` |
| Crash simulation | Throw error after `UPDATE wallets`, before `COMMIT` | Balance remains `100`, `K1` not stuck in `IN_PROGRESS` |

## 14. When NOT to Use It

- **Natural `PUT` / `DELETE` endpoints:** Replacing a resource by ID (`PUT /profiles/42`) or deleting (`DELETE /items/99`) is already idempotent without an `idempotency_keys` table.
- **Read-only `GET` queries:** No state mutation occurs, so transactions and idempotency keys are unnecessary overhead.

## 15. Related Patterns

- [Race Condition Catalogue](./00-race-condition-catalogue.md)
- [At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md)
- [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md)
- [Designing Idempotent Endpoints](../01-idempotency/01-designing-idempotent-endpoints.md)
- [Double-Spend Prevention for Wallets](../03-limits-and-quotas/05-double-spend-prevention-for-wallets.md)

## 16. Interview Questions

<details>
<summary>1. Why isn't `ISOLATION LEVEL SERIALIZABLE` enough to prevent duplicate orders?</summary>
`SERIALIZABLE` only ensures that *concurrent* transactions produce a result equivalent to some serial execution. If a client sends Request 1, it commits, the `201` response is lost on the network, and the client sends Request 2 sequentially, `SERIALIZABLE` treats Request 2 as a valid new serial transaction and creates a second order. Idempotency keys are required to deduplicate retries across time.
</details>

<details>
<summary>2. What breaks if you store the `Idempotency-Key` in Redis and commit the order in PostgreSQL?</summary>
You introduce a **dual-write** failure mode: if PostgreSQL commits the order and the process crashes before writing `COMPLETED` to Redis, a retry sees no key in Redis and creates a duplicate order. Storing `idempotency_keys` in the same PostgreSQL transaction as the business write guarantees they commit or roll back atomically.
</details>

<details>
<summary>3. How do Atomicity and Idempotency interact when a request fails halfway?</summary>
If a transient error (e.g., DB timeout) aborts the transaction, **Atomicity** rolls back both the partial business changes and the `IN_PROGRESS` idempotency record. That allows the client's next retry with the same `Idempotency-Key` to execute cleanly instead of being stuck seeing `IN_PROGRESS` forever.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Identify which ACID/Idempotency property failed in each bug</summary>
1. A transfer debits Account A, crashes before crediting Account B, and leaves money missing.
2. Two concurrent transfers both read balance `$100`, both deduct `$80`, and leave balance `$20`.
3. A user clicks "Pay" twice; two separate transactions run back-to-back and charge `$50` twice.

**Worked Answers:**
1. **Atomicity** failed (no `BEGIN ... COMMIT` wrapping both steps).
2. **Isolation** failed (Read-Modify-Write race under non-atomic `SELECT` + `UPDATE`).
3. **Idempotency** failed (no `Idempotency-Key` deduplicating the repeated intent).
</details>

## 18. Summary

- **Atomicity** = all-or-nothing within one transaction (`BEGIN ... COMMIT`).
- **Isolation** = concurrent transactions don't corrupt each other's view or invariants.
- **Idempotency** = executing the same logical request $N$ times yields the same state and response as executing it once.
- An atomic `SERIALIZABLE` transaction still creates duplicate orders on network retries unless paired with an `Idempotency-Key` committed in the same transaction.

## 19. Further Reading

- [RFC 9110: HTTP Semantics — Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2)
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

---

**Navigation:** [Previous: Race Condition Catalogue](./00-race-condition-catalogue.md) | [Section Index](./README.md) | [Next: At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md)
