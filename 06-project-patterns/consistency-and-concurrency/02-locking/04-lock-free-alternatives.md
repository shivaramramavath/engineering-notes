# Lock-Free Alternatives

> **Intent:** Replace explicit multi-step locks with 1-statement atomic SQL predicates (`ON CONFLICT`, conditional `UPDATE`, `WHERE version = :v`) to eliminate lock queues and deadlocks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md), [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, MongoDB, DynamoDB |
| **Estimated Time** | 20–25 min |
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

Engineers often reach for `SELECT ... FOR UPDATE`, advisory locks, or Redis distributed locks for routine operations like:
- Registering a unique username or email
- Decrementing product inventory (`stock >= qty`)
- Transitioning an order from `PENDING` to `PAID`
- Saving a versioned document edit

Using explicit multi-round-trip locks for these cases adds unnecessary network round trips (`BEGIN` → `SELECT ... FOR UPDATE` → `UPDATE` → `COMMIT`), increases connection hold time, and introduces deadlock risk when multiple rows are touched.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: 3-round-trip explicit lock or check-then-act for a simple stock decrement
async function reserveStockWithExplicitLock(db, sku, qty) {
  await db.query('BEGIN');
  const { rows } = await db.query('SELECT stock FROM inventory WHERE sku = $1 FOR UPDATE', [sku]);
  if (rows[0].stock < qty) {
    await db.query('ROLLBACK');
    return false;
  }
  await db.query('UPDATE inventory SET stock = $1 WHERE sku = $2', [rows[0].stock - qty, sku]);
  await db.query('COMMIT');
  return true;
}
```

**Why it is suboptimal (or fails without `FOR UPDATE`):**
- Without `FOR UPDATE`, two concurrent requests both read `stock = 5` and oversell.
- *With* `FOR UPDATE`, you pay 4 database round trips (`BEGIN`, `SELECT`, `UPDATE`, `COMMIT`) and hold a row lock across application-level network latency—when a single atomic SQL statement can do the entire check-and-update inside the database engine in 1 round trip.

## 3. Forces and Constraints

- **Latency & pool efficiency:** Fewer round trips mean shorter connection hold time and higher throughput under load.
- **Single-statement atomicity:** Moving the invariant (`stock >= :qty`, `status = 'PENDING'`, `version = :v`) into the SQL `WHERE` clause or `UNIQUE` constraint lets the database evaluate and mutate the row atomically.
- **Scope limit:** 1-statement atomic SQL works when all required invariants live in a single statement (one table/row or CTE); multi-row transfers or external API calls still need transactions or sagas.

## 4. The Pattern

Before reaching for explicit locks, check if a **1-statement atomic SQL pattern** solves it lock-free:
- **Uniqueness** → `UNIQUE` index + `ON CONFLICT DO NOTHING`
- **Counters / Stock** → `UPDATE ... SET stock = stock - :qty WHERE stock >= :qty`
- **State machine** → `UPDATE ... SET status = 'PAID' WHERE status = 'PENDING'`
- **Optimistic edits** → `WHERE version = :v`

```mermaid
flowchart TD
    Q["Need concurrency control in SQL?"] --> U{"Prevent duplicate insert?"}
    U -- Yes --> OC["UNIQUE index + ON CONFLICT DO NOTHING"]
    U -- No --> C{"Decrement stock / quota?"}
    C -- Yes --> Stock["UPDATE ... SET stock = stock - qty WHERE stock >= qty"]
    C -- No --> S{"Transition workflow status?"}
    S -- Yes --> State["UPDATE ... SET status = 'PAID' WHERE id = :id AND status = 'PENDING'"]
    S -- No --> V["Optimistic: WHERE version = :v"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION registerUserIdempotent(db, email, name)
    RETURN db.queryOne("
        INSERT INTO users (email, name) VALUES ($1, $2)
        ON CONFLICT (email) DO NOTHING
        RETURNING *
    ", email, name)
END FUNCTION

FUNCTION reserveInventoryAtomic(db, sku, qty)
    RETURN db.queryOne("
        UPDATE inventory SET stock = stock - $1
        WHERE sku = $2 AND stock >= $1
        RETURNING sku, stock
    ", qty, sku)
END FUNCTION

FUNCTION markOrderPaidAtomic(db, orderId)
    RETURN db.queryOne("
        UPDATE orders SET status = 'PAID', paid_at = NOW()
        WHERE id = $1 AND status = 'PENDING'
        RETURNING *
    ", orderId)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export async function claimCouponOnce(db, { userId, couponCode }) {
  // 1. Uniqueness via UNIQUE(user_id, coupon_code) + ON CONFLICT DO NOTHING
  const claimed = await db.queryOne(
    `INSERT INTO coupon_redemptions (user_id, coupon_code)
     VALUES ($1, $2)
     ON CONFLICT (user_id, coupon_code) DO NOTHING
     RETURNING id, redeemed_at`,
    [userId, couponCode]
  );
  return { alreadyClaimed: claimed === null, redemption: claimed };
}

export async function decrementStockAtomic(db, { sku, quantity }) {
  if (!Number.isInteger(quantity) || quantity <= 0) {
    throw new Error('quantity must be a positive integer');
  }

  // 2. Conditional counter/stock update in 1 round trip
  const updated = await db.queryOne(
    `UPDATE inventory
     SET stock = stock - $1, updated_at = NOW()
     WHERE sku = $2 AND stock >= $1
     RETURNING sku, stock`,
    [quantity, sku]
  );

  if (!updated) {
    return { reserved: false, reason: 'INSUFFICIENT_STOCK_OR_UNKNOWN_SKU' };
  }
  return { reserved: true, remainingStock: updated.stock };
}

export async function transitionOrderStatusAtomic(db, { orderId, fromStatus, toStatus }) {
  // 3. Guarded state-machine transition in 1 round trip
  const updated = await db.queryOne(
    `UPDATE orders
     SET status = $1, updated_at = NOW()
     WHERE id = $2 AND status = $3
     RETURNING id, status`,
    [toStatus, orderId, fromStatus]
  );
  return updated; // null means order did not exist or was not in fromStatus
}
```

### Step-by-Step Explanation
1. **`claimCouponOnce`** relies on a composite `UNIQUE (user_id, coupon_code)` constraint and `ON CONFLICT DO NOTHING RETURNING ...`. No `SELECT` check is needed; if two requests race, one inserts and gets the row back while the other gets `null`.
2. **`decrementStockAtomic`** pushes `stock >= $1` directly into the `UPDATE ... WHERE` predicate. The database evaluates `stock >= $1` and subtracts `$1` atomically on the latest committed row version.
3. **`transitionOrderStatusAtomic`** enforces valid state-machine transitions (`PENDING -> PAID`) in a single statement, preventing double-processing when two payment webhooks arrive simultaneously.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant R1 as Request 1 (qty=3)
    participant R2 as Request 2 (qty=3)
    participant DB as Database (stock=4)

    R1->>DB: UPDATE inventory SET stock = stock - 3 WHERE sku='A' AND stock >= 3 RETURNING *
    R2->>DB: UPDATE inventory SET stock = stock - 3 WHERE sku='A' AND stock >= 3 RETURNING *
    Note over DB: R1 acquires brief internal row latch first
    DB-->>R1: { sku: 'A', stock: 1 } (1 row updated)
    Note over DB: R2 re-evaluates WHERE stock >= 3 against stock=1 -> false!
    DB-->>R2: 0 rows (null)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE coupon_redemptions (
    id           BIGSERIAL PRIMARY KEY,
    user_id      BIGINT NOT NULL,
    coupon_code  TEXT NOT NULL,
    redeemed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, coupon_code)
);

CREATE TABLE inventory (
    sku         TEXT PRIMARY KEY,
    stock       INTEGER NOT NULL CHECK (stock >= 0),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id          BIGINT PRIMARY KEY,
    status      TEXT NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED', 'REFUNDED')),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SELECT stock` then `UPDATE stock` without lock):**
| Step | Request 1 (`qty=3`) | Request 2 (`qty=3`) | `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT stock` → `4` | `SELECT stock` → `4` | `4` | Both see `4 >= 3` |
| 2 | `UPDATE SET stock = 1` | — | `1` | R1 succeeds |
| 3 | — | `UPDATE SET stock = 1` | `1` | **Oversell:** 6 units sold from 4 in stock! |

**Fixed (1-Statement Atomic `UPDATE ... WHERE stock >= $1`):**
| Step | Request 1 (`qty=3`) | Request 2 (`qty=3`) | `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE stock >= 3` | — | `1` | R1 succeeds (`stock = 1`) |
| 2 | — | `UPDATE ... WHERE stock >= 3` | `1` | Evaluates `1 >= 3` → `0 rows` → rejected |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (check-then-act, racy) or 4 (`BEGIN` + `FOR UPDATE` + `UPDATE` + `COMMIT`).
- **Fixed round trips:** **1** single auto-committed statement.
- **Locking / Isolation:** No application-held locks; the database engine takes an internal row latch only for the microsecond duration of the single statement. Safe under `READ COMMITTED`.
- **Observed verification:** In PostgreSQL, MySQL, and SQLite, a single `UPDATE ... WHERE` statement never suffers from lost updates under `READ COMMITTED` because concurrent writers serialize at the row and re-evaluate the `WHERE` predicate on the newly committed row.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`0 rows` ambiguity** | `UPDATE ... WHERE id = $1 AND status = 'PENDING'` returns `0` rows for both "not found" and "already PAID" | Run a lightweight `SELECT status` only on the rare `0`-row path to return `404` vs `409` |
| **PostgreSQL `SERIAL` gap on `ON CONFLICT DO NOTHING`** | Skipped insert still increments the `BIGSERIAL` sequence | Expected behavior; never rely on gapless auto-increment IDs |
| **Lost response on client timeout** | Client retries `decrementStockAtomic`, decrementing stock twice! | Pair with an [Idempotency Key](../01-idempotency/00-idempotency-keys-end-to-end.md) (`idempotency_key` `UNIQUE` insert + stock update in one TX) |

## 11. Security & Privacy Notes

- **Negative quantity injection:** Always validate `quantity > 0` in application code **and** add `CHECK (stock >= 0)` in SQL; otherwise passing `quantity = -100` turns `stock - (-100)` into a free stock/credit top-up!

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ON CONFLICT DO NOTHING RETURNING *`; `UPDATE ... WHERE ... RETURNING *` | `RETURNING *` avoids a second `SELECT` |
| **MySQL** | `INSERT IGNORE` or `ON DUPLICATE KEY UPDATE`; `UPDATE ... WHERE ...` + `affectedRows` | No `RETURNING` on `UPDATE` (use `affectedRows === 1`) |
| **SQLite (3.35+)** | `ON CONFLICT DO NOTHING RETURNING *`; `UPDATE ... WHERE ... RETURNING *` | Full `RETURNING` support in modern SQLite |
| **Redis** | `DECRBY` in Lua script checking `tonumber(val) >= qty` | Standard `DECRBY` alone can go negative without a Lua guard |
| **MongoDB** | `findOneAndUpdate({ sku, stock: { $gte: qty } }, { $inc: { stock: -qty } })` | Single-document atomic; returns updated doc |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "stock >= :q"` and `ADD stock :neg_q` | Throws `ConditionalCheckFailedException` if insufficient |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent stock race | `stock = 4`; fire 5 parallel requests for `qty = 3` | Exactly 1 succeeds (`remainingStock = 1`); 4 return `reserved: false` |
| Duplicate coupon claim | Fire 10 parallel `claimCouponOnce` calls for same `(user, code)` | Exactly 1 has `alreadyClaimed: false`; 9 have `alreadyClaimed: true` |
| Negative quantity guard | Call `decrementStockAtomic` with `quantity = -5` | Throws validation error before hitting DB |
| Guarded state transition | Order is `PAID`; call `transitionOrderStatusAtomic` from `PENDING` to `CANCELLED` | Returns `null`; status remains `PAID` |

## 14. When NOT to Use It

- **Multi-row invariants:** Transferring money between two accounts (`from` and `to`) or reserving 3 different SKUs in one cart cannot be expressed as one simple `WHERE` check on a single row; use a transaction with [Lock Ordering and Deadlock Avoidance](./05-lock-ordering-and-deadlock-avoidance.md).
- **Complex business rules requiring external data:** If validation depends on calling an external fraud API mid-decision, use [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md) or [Saga in Project Terms](../04-workflows/00-saga-in-project-terms.md).

## 15. Related Patterns

- [Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md)
- [Inventory Reservation and Oversell Prevention](../03-limits-and-quotas/03-inventory-reservation-and-oversell-prevention.md)
- [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md)
- [Lock Ordering and Deadlock Avoidance](./05-lock-ordering-and-deadlock-avoidance.md)

## 16. Interview Questions

1. **Why is `UPDATE inventory SET stock = stock - 1 WHERE sku = $1 AND stock >= 1` safe under `READ COMMITTED` without `SELECT ... FOR UPDATE`?**
<details>
<summary>Answer</summary>
When two transactions execute that `UPDATE` concurrently, the first acquires the row lock. The second waits for the first to commit, then re-evaluates `WHERE stock >= 1` against the newly committed value. If stock dropped to `0`, the second `UPDATE` matches 0 rows and cannot oversell.
</details>

2. **What is the difference between `ON CONFLICT DO NOTHING` and `SELECT` followed by `INSERT`?**
<details>
<summary>Answer</summary>
`SELECT` followed by `INSERT` has a TOCTOU race window where two concurrent callers both see no existing row and then one crashes with a `23505` unique violation error. `ON CONFLICT DO NOTHING` handles the race atomically inside the database in 1 round trip without raising an exception.
</details>

3. **When does a 1-statement atomic `UPDATE` still need an idempotency key?**
<details>
<summary>Answer</summary>
When the client might retry due to a lost HTTP response! A conditional `UPDATE ... WHERE stock >= 1` prevents stock from going negative, but if stock is `10` and a client retries a timed-out `POST /orders`, it will decrement stock twice (`10 -> 9 -> 8`) unless deduplicated by an idempotency key.
</details>

## 17. Exercises

1. **Multi-item cart reservation:** Write a single PostgreSQL CTE or `UPDATE ... FROM (VALUES ...)` statement that decrements multiple SKUs only if *all* SKUs have sufficient stock (hint: check `COUNT(*) = expectedCount`).
2. **Redis Lua equivalent:** Write the Redis Lua script that atomically checks `tonumber(redis.call('GET', KEYS[1])) >= tonumber(ARGV[1])` and executes `DECRBY`.

## 18. Summary

- **Default to 1-statement atomic SQL** before reaching for explicit `FOR UPDATE` or distributed locks.
- **Four workhorses:** `ON CONFLICT DO NOTHING`, `WHERE stock >= :qty`, `WHERE status = :expected`, and `WHERE version = :v`.
- **Always add `CHECK` constraints** in the schema as a defense-in-depth safety net.

## 19. Further Reading

- [PostgreSQL `INSERT ... ON CONFLICT` Documentation](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL `READ COMMITTED` Concurrency Rules](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)

---

**Navigation:** [Previous: Fencing Tokens](./03-fencing-tokens.md) | [Section Index](./README.md) | [Next: Lock Ordering and Deadlock Avoidance](./05-lock-ordering-and-deadlock-avoidance.md)
