# Decision Guide: One Statement vs Explicit Transaction

> **Intent:** Choose between a single atomic SQL statement (`ON CONFLICT`, `UPDATE ... WHERE ... RETURNING`) for single-table invariants and an explicit `BEGIN ... COMMIT` transaction when 2+ tables must succeed or fail together.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [00-check-then-insert](./00-check-then-insert.md), [01-select-then-update](./01-select-then-update.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite) |
| **Estimated Time** | 15–20 min |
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
Engineers often reach for the wrong boundary in both directions:
- **Over-transacting:** Opening `BEGIN; SELECT ...; UPDATE ...; COMMIT;` for a simple single-row stock decrement or idempotent upsert—adding 3–4 unnecessary network round trips and longer row locks.
- **Under-transacting:** Executing two separate autocommit statements—such as inserting an `order` and then decrementing `inventory`—so a crash or failure in statement #2 leaves a paid order with unreserved inventory (or vice versa).

Knowing **when one SQL statement is already atomic** versus **when an explicit `BEGIN ... COMMIT` transaction is mandatory** eliminates both race conditions and wasted round trips.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE A: Explicit TX + SELECT-then-UPDATE for a single row (unnecessary round trips + race)
export async function claimCouponNaive(db, couponCode) {
  return db.transaction(async (tx) => {
    const row = await tx.query('SELECT uses_left FROM coupons WHERE code = $1', [couponCode]);
    if (!row || row.uses_left <= 0) throw new Error('COUPON_EXHAUSTED');
    await tx.query('UPDATE coupons SET uses_left = uses_left - 1 WHERE code = $1', [couponCode]);
  }); // Still races under READ COMMITTED without FOR UPDATE, and wastes 4 round trips!
}

// ❌ NAIVE B: Two separate autocommit statements across two tables (partial failure!)
export async function transferNaive(db, fromId, toId, amount) {
  await db.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
  // Process crashes or DB errors here -> money vanished!
  await db.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
}
```
**Why the naive approaches break:**
- **Naive A** wraps a single-table check-and-update in an explicit transaction with separate `SELECT` and `UPDATE` statements—still vulnerable to a `READ COMMITTED` race unless `FOR UPDATE` is added, while costing 4 round trips (`BEGIN`, `SELECT`, `UPDATE`, `COMMIT`).
- **Naive B** mutates two rows/tables without `BEGIN ... COMMIT`, allowing partial state (money debited from `fromId` but never credited to `toId`).

## 3. Forces and Constraints
- **Autocommit Atomicity:** In SQL, every single statement (`INSERT`, `UPDATE`, `DELETE`, `MERGE`) runs in its own implicit atomic transaction.
- **Round-Trip Latency:** Over a network (e.g., 1 ms per query), 1 statement = 1 ms, whereas `BEGIN + SELECT + UPDATE + COMMIT` = 4 ms plus application-side think time holding locks.
- **Multi-Table Invariants:** Whenever 2+ tables (e.g., `orders` + `inventory` + `outbox`, or `debit` + `credit` + `ledger`) must change atomically, an explicit `BEGIN ... COMMIT` is non-negotiable.

## 4. The Pattern
Apply a simple two-rule decision tree:
1. **Touching 1 table/row?** Use **1 atomic statement**: `INSERT ... ON CONFLICT`, `UPDATE ... WHERE <guard> RETURNING *`, or `DELETE ... WHERE ... RETURNING *`. Zero round-trip lock hold, simpler code, and safe under `READ COMMITTED`.
2. **Touching 2+ tables (or 2+ independent rows) that must succeed/fail together?** Use an **explicit `BEGIN ... COMMIT` transaction** (e.g., `orders` + `inventory` + `outbox`, or `debit` + `credit` + `ledger`).

```mermaid
flowchart TD
    Start["Mutation Request"] --> Q{"How many tables/rows\nmust change atomically?"}
    Q -->|"1 table / 1 row"| One["Use 1 Atomic Statement\n(ON CONFLICT / UPDATE ... WHERE ... RETURNING)"]
    Q -->|"2+ tables or 2+ rows\n(e.g. orders + inventory + outbox)"| Tx["Use Explicit Transaction\n(BEGIN ... COMMIT)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// CASE 1: Single-table invariant -> 1 Statement (No explicit BEGIN/COMMIT needed)
FUNCTION claimCouponOneHit(db, couponCode)
    row = db.queryOne(
        "UPDATE coupons SET uses_left = uses_left - 1
         WHERE code = :code AND uses_left > 0
         RETURNING code, uses_left",
        { code: couponCode }
    )
    IF row IS NULL THEN THROW CouponExhaustedError()
    RETURN row
END FUNCTION

// CASE 2: Multi-table invariant -> Explicit BEGIN ... COMMIT Transaction
FUNCTION placeOrderWithOutbox(db, { orderId, sku, qty, userId })
    RETURN db.transaction(FUNCTION (tx)
        inv = tx.queryOne(
            "UPDATE inventory SET stock = stock - :qty
             WHERE sku = :sku AND stock >= :qty
             RETURNING stock",
            { sku, qty }
        )
        IF inv IS NULL THEN THROW OutOfStockError()

        order = tx.queryOne(
            "INSERT INTO orders (id, user_id, sku, qty) VALUES (:orderId, :userId, :sku, :qty) RETURNING *",
            { orderId, userId, sku, qty }
        )
        tx.execute(
            "INSERT INTO outbox_events (event_type, payload) VALUES ('order.created', :payload)",
            { payload: { orderId, userId, sku, qty } }
        )
        RETURN order
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class ConflictError extends Error {
  constructor(message) {
    super(message);
    this.name = 'ConflictError';
    this.statusCode = 409;
  }
}

/**
 * Pattern A: One Statement (Single-table conditional UPDATE ... RETURNING).
 * Safe under READ COMMITTED with 1 round trip and zero cross-round-trip lock hold.
 */
export async function claimCoupon(db, couponCode) {
  const updated = await db.queryOne(
    `UPDATE coupons
     SET uses_left = uses_left - 1
     WHERE code = $1 AND uses_left > 0
     RETURNING code, uses_left`,
    [couponCode]
  );

  if (!updated) {
    throw new ConflictError(`Coupon ${couponCode} is invalid or exhausted`);
  }

  return updated;
}

/**
 * Pattern B: Explicit Transaction (2+ tables: inventory + orders + outbox_events).
 * Guarantees all three writes commit or roll back atomically.
 */
export async function placeOrderAtomically(db, { orderId, userId, sku, qty }) {
  if (!Number.isInteger(qty) || qty <= 0) {
    throw new RangeError('qty must be a positive integer');
  }

  return db.transaction(async (tx) => {
    const reserved = await tx.queryOne(
      `UPDATE inventory
       SET available = available - $1
       WHERE sku = $2 AND available >= $1
       RETURNING sku, available`,
      [qty, sku]
    );

    if (!reserved) {
      throw new ConflictError(`Insufficient stock for SKU ${sku}`);
    }

    const order = await tx.queryOne(
      `INSERT INTO orders (id, user_id, sku, qty, status)
       VALUES ($1, $2, $3, $4, 'confirmed')
       RETURNING id, user_id, sku, qty, status`,
      [orderId, userId, sku, qty]
    );

    await tx.execute(
      `INSERT INTO outbox_events (event_type, payload)
       VALUES ($1, $2)`,
      ['order.confirmed', JSON.stringify({ orderId: order.id, userId, sku, qty })]
    );

    return { order, remainingStock: reserved.available };
  });
}
```

### Step-by-Step Explanation
1. **`claimCoupon` (1 statement):** Combines the `uses_left > 0` check and the decrement into a single `UPDATE ... WHERE ... RETURNING` statement. PostgreSQL/MySQL/SQLite locks the row only for the microseconds needed to evaluate and update it.
2. **`placeOrderAtomically` (explicit transaction):** Touches three tables (`inventory`, `orders`, `outbox_events`). Wrapping them in `db.transaction` ensures that if `INSERT INTO orders` fails (e.g., duplicate `orderId`), the `inventory` decrement automatically rolls back.
3. **Conditional update even inside TX:** Notice that `placeOrderAtomically` still uses `UPDATE ... WHERE available >= $1 RETURNING` inside the transaction rather than `SELECT` then `UPDATE`, eliminating an extra round trip and preventing `READ COMMITTED` races.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Service
    participant DB as Primary SQL DB

    Note over C,DB: Case 1: Single-Table (1 Statement)
    C->>A: POST /coupons/SAVE20/claim
    A->>DB: UPDATE coupons SET uses_left = uses_left - 1 WHERE code='SAVE20' AND uses_left > 0 RETURNING *
    DB-->>A: { code: 'SAVE20', uses_left: 4 }
    A-->>C: 200 OK

    Note over C,DB: Case 2: Multi-Table (Explicit TX)
    C->>A: POST /orders
    A->>DB: BEGIN
    A->>DB: UPDATE inventory ... WHERE available >= qty RETURNING *
    A->>DB: INSERT INTO orders ...
    A->>DB: INSERT INTO outbox_events ...
    A->>DB: COMMIT
    DB-->>A: Committed
    A-->>C: 201 Created
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE coupons (
    code      TEXT PRIMARY KEY,
    uses_left INTEGER NOT NULL CHECK (uses_left >= 0)
);

CREATE TABLE inventory (
    sku       TEXT PRIMARY KEY,
    available INTEGER NOT NULL CHECK (available >= 0)
);

CREATE TABLE orders (
    id      UUID PRIMARY KEY,
    user_id BIGINT NOT NULL,
    sku     TEXT NOT NULL REFERENCES inventory(sku),
    qty     INTEGER NOT NULL CHECK (qty > 0),
    status  TEXT NOT NULL
);

CREATE TABLE outbox_events (
    id         BIGSERIAL PRIMARY KEY,
    event_type TEXT NOT NULL,
    payload    JSONB NOT NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Case 1 — Coupon Claim (`uses_left = 1`):**
| Step | Request A | Request B | DB State (`uses_left`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE uses_left > 0` acquires row lock | `UPDATE ... WHERE uses_left > 0` waits on row lock | `1 -> 0` | Request A gets `uses_left = 0` |
| 2 | Commits implicitly | Re-evaluates `WHERE uses_left > 0` -> **0 rows** | `0` | Request B gets `null` -> `409 Conflict` |

**Case 2 — Order + Inventory (`available = 5`, `qty = 2`, duplicate `orderId`):**
| Step | Action | `inventory.available` | `orders` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN` + `UPDATE inventory` | `5 -> 3` (uncommitted) | *(unchanged)* | Stock provisionally decremented |
| 2 | `INSERT INTO orders` fails (`UNIQUE` violation) | Rolled back to `5` | *(unchanged)* | **`ROLLBACK` restores `available = 5`** |

## 9. Round Trips, Locks & Consistency Level
- **One Statement:** 1 DB round trip; implicit autocommit; row lock held for microseconds; safe under `READ COMMITTED`.
- **Explicit Transaction:** $2 + K$ round trips (`BEGIN` + $K$ statements + `COMMIT`); row locks held until `COMMIT`; atomic across all $K$ statements.
- **Note on CTEs (PostgreSQL):** PostgreSQL can even combine 2 tables in 1 statement via writable CTEs (`WITH dec AS (UPDATE inventory ... RETURNING ...) INSERT INTO orders ...`), though explicit `BEGIN ... COMMIT` is often clearer for complex error handling.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Updating 2 rows in same table (`debit` + `credit`)** | Deadlock if TX1 locks A then B, TX2 locks B then A | Always lock accounts in deterministic `ORDER BY id ASC` inside `BEGIN ... COMMIT` |
| **`RETURNING` returns `null` in `claimCoupon`** | Could mean "unknown code" OR "0 uses left" | Acceptable for `409`, or run a fallback `SELECT` only on the error path if distinct `404` vs `409` is required |
| **Connection drops mid-explicit-TX** | Uncommitted work stays locked briefly until TCP/idle timeout | DB automatically rolls back uncommitted TX on disconnect |

## 11. Security & Privacy Notes
- **Never skip `WHERE` ownership checks in single-statement updates:** Include tenant/user predicates directly in the statement (e.g., `UPDATE orders SET status = 'cancelled' WHERE id = $1 AND user_id = $2 AND status = 'pending' RETURNING *`).
- **Database `CHECK` constraints as last line of defense:** Always pair `WHERE available >= $1` with `CHECK (available >= 0)` in DDL.

## 12. Datastore Variants
- **PostgreSQL / SQLite (3.35+):** Full support for `UPDATE ... RETURNING *`, `DELETE ... RETURNING *`, and `INSERT ... ON CONFLICT ... RETURNING *`.
- **MySQL (8.0):** Lacks `RETURNING` on `UPDATE`/`DELETE`; check `affectedRows === 1` on `UPDATE ... WHERE uses_left > 0` instead.
- **Redis:** Single commands (`DECR`, `SET NX EX`) or Lua scripts act as "one statement"; `MULTI/EXEC` is the explicit transaction equivalent.
- **MongoDB:** `findOneAndUpdate` is atomic for a single document; multi-document transactions (`session.withTransaction`) are required when updating 2+ documents/collections.

## 13. Test Checklist
- [ ] Run 20 concurrent `claimCoupon` calls on a coupon with `uses_left = 5`; verify exactly 5 succeed and 15 fail with `ConflictError`.
- [ ] Simulate an error on `INSERT INTO outbox_events` inside `placeOrderAtomically`; verify `inventory.available` and `orders` are both rolled back.
- [ ] Verify `claimCoupon` executes exactly 1 SQL statement (no `BEGIN`/`COMMIT` wrapper).

## 14. When NOT to Use It
- **Do NOT use 1 statement** when two separate tables (`orders` + `inventory`, `debit` + `credit` + `ledger`) must be updated atomically—use explicit `BEGIN ... COMMIT`.
- **Do NOT use explicit `BEGIN ... COMMIT`** for a single-row `INSERT ... ON CONFLICT` or `UPDATE ... WHERE ... RETURNING`—it only adds round trips and lock duration.

## 15. Related Patterns
- [00-check-then-insert](./00-check-then-insert.md)
- [01-select-then-update](./01-select-then-update.md)
- [11-giant-transactions](./11-giant-transactions.md)
- [13-optimistic-vs-pessimistic](./13-optimistic-vs-pessimistic.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)

## 16. Interview Questions
1. **Why is `UPDATE coupons SET uses_left = uses_left - 1 WHERE code = $1 AND uses_left > 0` safe under `READ COMMITTED` without `FOR UPDATE`?**
   <details><summary>Answer</summary>
   In PostgreSQL/MySQL, an `UPDATE` acquires a row-level exclusive lock on matching rows. If a concurrent `UPDATE` modifies the row first, the second `UPDATE` waits for the lock, then re-evaluates the `WHERE uses_left > 0` predicate against the newly committed row version and updates 0 rows if `uses_left` is now `0`.
   </details>

2. **When is a single SQL statement NOT enough, even if you only touch one table?**
   <details><summary>Answer</summary>
   When you must update two separate rows atomically (such as transferring money between `account_a` and `account_b` in the `accounts` table) or when you need to insert a companion `ledger` or `outbox_events` row atomically.
   </details>

3. **Why does MySQL require checking `affectedRows` instead of `RETURNING`?**
   <details><summary>Answer</summary>
   MySQL does not support `RETURNING` on `UPDATE` or `DELETE` statements. Checking `result.affectedRows === 1` tells you whether the conditional `WHERE` matched and updated the row.
   </details>

## 17. Exercises
1. **Idempotent transfer:** Write an explicit transaction function `transferFunds(db, { fromId, toId, amount, idempotencyKey })` that locks accounts in `id` order, debits `fromId`, credits `toId`, and inserts a `ledger_entries` row.
2. **Soft-delete one-liner:** Convert a `SELECT ...; UPDATE ... SET deleted_at = NOW()` endpoint into a single `UPDATE ... WHERE id = $1 AND deleted_at IS NULL RETURNING *` statement.

## 18. Summary
- **Single table / single row:** Use **1 atomic statement** (`ON CONFLICT`, `UPDATE ... WHERE ... RETURNING`, `DELETE ... RETURNING`).
- **Two or more tables/rows:** Use an **explicit `BEGIN ... COMMIT` transaction**.
- **Never** split a single-table check-and-act into separate `SELECT` and `UPDATE` statements.

## 19. Further Reading
- [PostgreSQL Concurrency Control (READ COMMITTED Update Behavior)](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
- [SQLite RETURNING Clause](https://www.sqlite.org/lang_returning.html)

---
**Navigation:** [Previous: Giant Transactions](./11-giant-transactions.md) | [Section Index](./README.md) | [Next: Optimistic vs Pessimistic Locking](./13-optimistic-vs-pessimistic.md)
