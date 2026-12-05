# End-to-End Flow 06: Create Order with Idempotency

> **Intent:** Guarantee at-most-once order creation and inventory deduction across double-clicks and network retries using `Idempotency-Key`, an atomic inventory floor guard, and an Outbox event in 1 ACID transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Primary DB, Queue) |
| **Prerequisites** | [Idempotency Key Table](../data-access/03-consume-and-claim/03-idempotency-key-table.md), [Atomic Counters with Floor & Ceiling](../data-access/02-update/03-atomic-counters-with-floor-and-ceiling.md), [Double-Submit Prevention](../frontend/02-mutations/01-double-submit-prevention-with-idempotency-keys.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Message Queue |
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

When a customer clicks "Place Order" on mobile or flaky Wi-Fi, three things regularly go wrong:

1. **Duplicate orders on retry:** The server creates the order, the `201 Created` response drops on the network, and the client (or user) retries `POST /orders`—creating **two** orders and deducting inventory twice.
2. **Overselling inventory:** Two buyers simultaneously purchase the last item (`available = 1`). Both read `available >= 1` and both decrement, leaving `available = -1`.
3. **Key-reuse bugs:** A buggy client reuses the same `Idempotency-Key` for a completely different cart, silently receiving the old order's `201` response instead of an error.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: No idempotency key, check-then-decrement oversells inventory
async function naiveCreateOrder(db, userId, sku, qty) {
  const inv = await db.query('SELECT available FROM inventory WHERE sku = $1', [sku]);
  if (inv.rows[0].available < qty) {
    return { status: 409, error: 'Out of stock' };
  }
  await db.query('UPDATE inventory SET available = available - $1 WHERE sku = $2', [qty, sku]);
  const order = await db.query(
    'INSERT INTO orders (user_id, sku, qty) VALUES ($1, $2, $3) RETURNING *',
    [userId, sku, qty]
  );
  return { status: 201, order: order.rows[0] };
}
```

**Why this fails:**
- **Retries create duplicate orders:** Nothing stops a retried `POST /orders` from running a second `INSERT INTO orders`.
- **Overselling race:** Two concurrent buyers both see `available = 1 >= 1` and both run `available = available - 1`.
- **No Outbox:** Sending an order confirmation email inline or after commit risks dual-write inconsistency.

---

## 3. Forces and Constraints

- **Per-attempt client key:** The frontend must generate **1 UUID** per checkout attempt (`crypto.randomUUID()`), keep it across retries of that attempt, and regenerate it only when the user edits the cart or starts a new order.
- **Request-hash verification:** Store `SHA-256(canonicalPayload)` on `idempotency_keys` so reusing a key with a different payload returns `422 Unprocessable Entity`.
- **Zero negative inventory:** Enforce `available >= 0` at both the `UPDATE` predicate (`AND available >= $qty`) and a table `CHECK (available >= 0)` constraint.
- **Same-TX Outbox:** Persist the `order.created` event in `outbox` inside the same transaction so downstream email/analytics never diverge.

---

## 4. The Pattern

1. **Client:** Generate `Idempotency-Key: <uuid>` once when the user clicks "Place Order" and send it in the request header.
2. **API Transaction (1 ACID TX):**
   - **Claim key:** `INSERT INTO idempotency_keys (user_id, key, request_hash, status) VALUES (...) ON CONFLICT (user_id, key) DO NOTHING RETURNING id`.
   - **If conflict (0 rows):** Read the existing `idempotency_keys` row. If `request_hash !== currentHash`, return `422`; if `status === 'IN_PROGRESS'`, return `409`; if `status === 'COMPLETED'`, replay the saved `(response_status, response_body)`.
   - **If claimed:** Atomically decrement inventory (`UPDATE inventory SET available = available - $qty WHERE sku = $sku AND available >= $qty RETURNING available`). If 0 rows, roll back and return `409 Out of stock`.
   - **Persist order + Outbox:** `INSERT INTO orders`, `INSERT INTO outbox ('order.created')`, and `UPDATE idempotency_keys SET status = 'COMPLETED', response_status = 201, response_body = ...`.
3. **Worker:** Asynchronously reads `outbox` and dispatches confirmation emails and analytics.

```mermaid
flowchart LR
    B[Browser: 1 UUID per click] -->|POST /orders + Idempotency-Key| API
    API -->|1. INSERT idempotency_keys ON CONFLICT| DB[(Primary DB)]
    DB -->|Conflict| API -->|Replay 201 or 409 / 422| B
    DB -->|Claimed| API2[2. UPDATE inventory floor guard]
    API2 -->|3. INSERT orders + outbox + COMPLETE key| DB
    API2 -->|201 Created| B
    W[Worker] -->|Poll outbox| Q[Email / Analytics]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE OrderTxStore
    runInTransaction(fn) -> Result
END INTERFACE

FUNCTION createOrder(store, hasher, userId, idempotencyKey, payload)
    IF idempotencyKey == NULL
        RETURN { status: 400, error: "Idempotency-Key header is required" }
    END IF

    requestHash = CALL hasher.sha256(CANONICAL_JSON(payload))

    RETURN CALL store.runInTransaction(FUNCTION(tx)
        claimed = tx.insertIdempotencyKeyIfAbsent(userId, idempotencyKey, requestHash)
        IF NOT claimed
            existing = tx.findIdempotencyKey(userId, idempotencyKey)
            IF existing.requestHash != requestHash
                RETURN { status: 422, error: "Idempotency-Key reused with different payload" }
            END IF
            IF existing.status == "IN_PROGRESS"
                RETURN { status: 409, error: "Request already in progress" }
            END IF
            RETURN { status: existing.responseStatus, body: existing.responseBody }
        END IF

        remaining = tx.decrementInventoryIfAvailable(payload.sku, payload.qty)
        IF remaining == NULL
            THROW RollbackError(409, "Insufficient inventory")
        END IF

        order = tx.insertOrder(userId, payload.sku, payload.qty)
        tx.insertOutbox("order.created", { orderId: order.id, userId: userId })
        tx.completeIdempotencyKey(userId, idempotencyKey, 201, order)
        RETURN { status: 201, body: order }
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
export async function createOrderWithIdempotency(
  { orderTxRepo, sha256 },
  { userId, idempotencyKey, sku, qty }
) {
  if (!idempotencyKey) {
    return { status: 400, body: { error: 'Idempotency-Key header is required' } };
  }
  if (!Number.isInteger(qty) || qty <= 0) {
    return { status: 400, body: { error: 'Quantity must be a positive integer' } };
  }

  const requestHash = sha256(JSON.stringify({ sku, qty }));

  return orderTxRepo.inTransaction(async (tx) => {
    const claimed = await tx.claimIdempotencyKey({ userId, key: idempotencyKey, requestHash });

    if (!claimed) {
      const existing = await tx.getIdempotencyKey({ userId, key: idempotencyKey });
      if (existing.requestHash !== requestHash) {
        return {
          status: 422,
          body: { error: 'Idempotency-Key cannot be reused with a different payload' },
        };
      }
      if (existing.status === 'IN_PROGRESS') {
        return { status: 409, body: { error: 'Order request is currently in progress' } };
      }
      return { status: existing.responseStatus, body: existing.responseBody };
    }

    // Atomic floor guard: never drops below 0
    const updatedInv = await tx.decrementInventory({ sku, qty });
    if (!updatedInv) {
      // Rolling back also releases the IN_PROGRESS idempotency key so user can retry later.
      await tx.rollback();
      return { status: 409, body: { error: 'Insufficient inventory' } };
    }

    const order = await tx.insertOrder({ userId, sku, qty, status: 'PENDING' });
    await tx.insertOutbox({
      eventType: 'order.created',
      payload: { orderId: order.id, userId, sku, qty },
    });
    await tx.completeIdempotencyKey({
      userId,
      key: idempotencyKey,
      responseStatus: 201,
      responseBody: order,
    });

    return { status: 201, body: order };
  });
}
```

### Step-by-Step Explanation
1. **Input & key validation:** Rejects missing `Idempotency-Key` or invalid `qty` before touching the DB.
2. **Canonical `requestHash`:** Hashes `{ sku, qty }` so key reuse with modified items is caught with `422`.
3. **1-hit key claim:** `INSERT ... ON CONFLICT DO NOTHING RETURNING id` acquires the key atomically.
4. **Atomic inventory floor guard:** `UPDATE inventory SET available = available - $qty WHERE sku = $sku AND available >= $qty RETURNING available` prevents overselling without a prior `SELECT`.
5. **Rollback on out-of-stock:** Rolling back the transaction removes the `IN_PROGRESS` key so the customer isn't stuck if inventory is restocked.
6. **Outbox + key completion:** Both `orders`, `outbox`, and `idempotency_keys` commit together atomically.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant W as Outbox Worker

    B->>A: POST /orders (Idempotency-Key: K1, sku=A, qty=1)
    A->>D: TX: INSERT idempotency_keys(K1, IN_PROGRESS) ON CONFLICT DO NOTHING
    D-->>A: Claimed
    A->>D: TX: UPDATE inventory SET available = available - 1 WHERE available >= 1
    D-->>A: available = 4
    A->>D: TX: INSERT orders + INSERT outbox + UPDATE key=COMPLETED(201)
    D-->>A: Committed
    A-->>B: 201 Created

    Note over B,A: Network glitch -> Browser retries same K1
    B->>A: POST /orders (Idempotency-Key: K1, sku=A, qty=1)
    A->>D: TX: INSERT idempotency_keys(K1) -> Conflict -> SELECT cached response
    D-->>A: status=COMPLETED, 201, order
    A-->>B: 201 Created (Replayed, 0 inventory deducted!)
    W->>D: Poll outbox -> send order confirmation email
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    user_id         BIGINT NOT NULL REFERENCES users(id),
    key             TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_status INTEGER NULL,
    response_body   JSONB NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '24 hours',
    PRIMARY KEY (user_id, key)
);

CREATE TABLE inventory (
    sku       TEXT PRIMARY KEY,
    available INTEGER NOT NULL CHECK (available >= 0)
);

CREATE TABLE orders (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id),
    sku        TEXT NOT NULL REFERENCES inventory(sku),
    qty        INTEGER NOT NULL CHECK (qty > 0),
    status     TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Retry + Concurrent Buyer on Last Item `available = 1`):**

| Step | Buyer 1 (Retry) | Buyer 2 | `inventory.available` | `orders` Count | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT available` -> `1` | `SELECT available` -> `1` | `1` | `0` | Both pass check |
| 2 | `UPDATE available - 1` | `UPDATE available - 1` | **`-1` (oversold!)** | `2` | **Negative inventory!** |

**Fixed (`Idempotency-Key` + Floor Guard in 1 TX):**

| Step | Buyer 1 (Attempt 1) | Buyer 1 (Retry `K1`) | Buyer 2 (`K2`) | `inventory.available` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Claims `K1`, decrements `1 -> 0`, commits | — | `UPDATE ... WHERE available >= 1` (waits on row lock) | `0` | Buyer 1 gets `201` |
| 2 | — | `K1` conflict -> replays `201` | Resumes `UPDATE`, sees `available=0` | `0` | Retry gets `201`; **Buyer 2 gets `409 Out of stock`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 3+ uncoordinated queries.
- **Fixed round trips:** **1 ACID transaction** (3–4 statements on 1 connection; 0 extra HTTP/SMTP calls).
- **Locking / Isolation:** Exclusive row lock on `idempotency_keys(user_id, key)` and `inventory(sku)` under `READ COMMITTED`. Keep inventory decrements ordered by `sku` if an order has multiple line items to prevent deadlocks!

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Multi-item cart deadlock** | Order A locks `sku1` then `sku2`; Order B locks `sku2` then `sku1` | Always sort line items by `sku` ascending before updating `inventory` |
| **Client reuses `K1` for new cart** | `request_hash` differs from stored hash | Return `422 Unprocessable Entity` |
| **Process crashes mid-TX** | DB rolls back `IN_PROGRESS` key automatically | Client can safely retry with the same `K1` |
| **Idempotency table grows unbounded** | Millions of old keys | Partition by `created_at` or sweep `WHERE expires_at < NOW()` |

---

## 11. Security & Privacy Notes

- **Scope keys by `user_id`:** `PRIMARY KEY (user_id, key)` prevents User B from guessing/replaying User A's `Idempotency-Key` to read User A's order response.
- **Never trust client prices:** Accept `{ sku, qty }` from the client and look up authoritative `unit_price` on the server.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING` + `UPDATE inventory ... WHERE available >= $qty` | Sort SKUs to avoid multi-row deadlocks |
| **MySQL** | Same flow in `InnoDB` TX (`INSERT IGNORE` or `ON DUPLICATE KEY` + `UPDATE ... WHERE available >= ?`) | Check `affectedRows === 1` on inventory update |
| **SQLite** | `BEGIN IMMEDIATE` + `INSERT ... ON CONFLICT DO NOTHING` + `UPDATE ... WHERE available >= ?` | Single-writer lock prevents concurrent write deadlocks |
| **MongoDB** | Multi-doc TX: `insertOne` idempotency doc + `findOneAndUpdate({ sku, available: { $gte: qty } }, { $inc: { available: -qty } })` | Requires replica set for multi-doc TX |
| **DynamoDB** | `TransactWriteItems`: `Put` idempotency (`attribute_not_exists`) + `Update` inventory (`available >= :qty`) + `Put` order | Max 100 items per `TransactWriteItems` |
| **Redis** | `SET idem:<uid>:<key> ... NX EX 86400` | Cannot share an ACID TX with SQL `orders`/`inventory`; prefer SQL `idempotency_keys` |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | `available = 5`, `qty = 2`, key `K1` | `201 Created`, `available = 3`, 1 `orders` row, 1 `outbox` row |
| Exact retry | Repeat `POST /orders` with same `K1` and `{ sku, qty }` | `201 Created` (replayed), `available` stays `3`, still 1 `orders` row |
| Key reuse mismatch | Repeat `K1` with `qty = 3` | `422 Unprocessable Entity` |
| Concurrent last item | `available = 1`, 2 users send `K1` and `K2` simultaneously | 1 gets `201`, 1 gets `409 Out of stock`, `available = 0` |

---

## 14. When NOT to Use It

- **Simple read-only or idempotent `PUT` endpoints:** `GET` and `PUT /users/me/settings` are naturally idempotent and do not need an `idempotency_keys` table.

---

## 15. Related Patterns

- [Idempotency Key Table](../data-access/03-consume-and-claim/03-idempotency-key-table.md)
- [Atomic Counters with Floor and Ceiling](../data-access/02-update/03-atomic-counters-with-floor-and-ceiling.md)
- [Double-Submit Prevention with Idempotency Keys](../frontend/02-mutations/01-double-submit-prevention-with-idempotency-keys.md)
- [Retries Without Idempotency](../anti-patterns-and-decisions/07-retries-without-idempotency.md)
- [Flow 07: Checkout and Payment Webhook](./07-checkout-and-payment-webhook.md)

---

## 16. Interview Questions

<details>
<summary>1. Why must `idempotency_keys` be scoped to `(user_id, key)` instead of `key` alone?</summary>
If `key` is global, User B could send a predictable UUID and either collide with User A (`409`/`422`) or worse, replay User A's cached `response_body` and leak PII.
</details>

<details>
<summary>2. What happens if the server crashes *after* inserting `IN_PROGRESS` into `idempotency_keys`?</summary>
Because `claimIdempotencyKey` runs inside the same ACID database transaction as the order and inventory update, a server crash rolls back the entire transaction—including the `IN_PROGRESS` row—so the client's retry cleanly re-executes.
</details>

<details>
<summary>3. How do you prevent deadlocks when an order contains multiple SKUs?</summary>
Sort the cart's SKUs lexicographically (`items.sort((a, b) => a.sku.localeCompare(b.sku))`) before running `UPDATE inventory` so all transactions acquire row locks in the exact same order.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Extend the SQL inventory update for a multi-item cart using `UNNEST` in 1 statement</summary>

```sql
UPDATE inventory AS i
SET available = i.available - req.qty
FROM UNNEST($1::text[], $2::int[]) AS req(sku, qty)
WHERE i.sku = req.sku
  AND i.available >= req.qty
RETURNING i.sku, i.available;
-- Application verifies returned row count === req.length; otherwise ROLLBACK (409 Out of stock).
```
</details>

---

## 18. Summary

- Generate 1 `Idempotency-Key` UUID per user checkout click and persist it with `request_hash` in `idempotency_keys`.
- Claim the key, decrement inventory with `available >= qty`, insert the order + Outbox event, and mark the key `COMPLETED` in **1 ACID transaction**.
- Replay `201` on identical retries, return `422` on payload mismatch, and return `409` on concurrent `IN_PROGRESS` or out-of-stock.

---

## 19. Further Reading

- [Stripe: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [IETF Draft: The `Idempotency-Key` HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)

---

**Navigation:** [Previous: Invite and Onboard Team Member](./05-invite-and-onboard-team-member.md) | [Section Index](./README.md) | [Next: Checkout and Payment Webhook](./07-checkout-and-payment-webhook.md)
