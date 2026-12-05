# Lock Ordering and Deadlock Avoidance

> **Intent:** Eliminate circular lock waits across multi-row transactions by sorting lock acquisition keys in a canonical order, bounding wait time with `lock_timeout`, and retrying transient deadlocks with jitter.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Row and Advisory Locks](./01-row-and-advisory-locks.md), [Double-Spend Prevention for Wallets](../03-limits-and-quotas/05-double-spend-prevention-for-wallets.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, MongoDB, DynamoDB |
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

A peer-to-peer wallet service processes transfers between accounts (`fromId -> toId`), and an e-commerce checkout reserves multiple SKUs in a single cart (`[skuB, skuA]`). When two transactions touch the same set of rows in opposite orders—for example, Alice sends $10 to Bob while Bob sends $5 to Alice—each transaction locks its first row and then blocks waiting for the row held by the other.

The database detects a circular wait (`deadlock_detected`: PostgreSQL `40P01`, MySQL `1213`) and aborts one transaction, causing user-facing `500` errors if unhandled. Worse, bulk `UPDATE` statements without deterministic ordering can deadlock with single-row updates under load.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive: locking accounts in caller-supplied (from_id, to_id) order
-- TX1 (Alice=10 -> Bob=20)
BEGIN;
SELECT balance FROM accounts WHERE id = 10 FOR UPDATE; -- Locks 10
SELECT balance FROM accounts WHERE id = 20 FOR UPDATE; -- Waits for TX2!

-- TX2 (Bob=20 -> Alice=10) running concurrently
BEGIN;
SELECT balance FROM accounts WHERE id = 20 FOR UPDATE; -- Locks 20
SELECT balance FROM accounts WHERE id = 10 FOR UPDATE; -- Waits for TX1 -> DEADLOCK (40P01)!
```

**Why it fails:**
- Locking rows in arbitrary request order (`fromId`, then `toId`; or cart array order) violates the **no circular wait** condition.
- Under concurrent bidirectional transfers or overlapping multi-item carts, deadlocks spike exponentially with concurrency.

## 3. Forces and Constraints

- **Total global order:** Every code path that locks multiple rows in the same table (or across tables) must acquire locks in the exact same canonical order (e.g., ascending primary key).
- **Single-query bulk locking:** When locking a list of SKUs, `SELECT ... WHERE id = ANY($1) ORDER BY id ASC FOR UPDATE` locks all rows in one round trip in sorted order.
- **Defense in depth:** Even with canonical ordering in one endpoint, another code path (e.g., an admin batch job or foreign-key lock) can still cause a deadlock or lock wait—so always set `lock_timeout` and retry `40P01` / `1213` with jitter.

## 4. The Pattern

- **Canonical Ordering:** When locking multiple accounts (`fromId`, `toId`) or bulk-updating SKUs, always sort IDs ascending (`first = MIN(a, b); second = MAX(a, b)`) before acquiring locks.
- **Timeouts + Retries:** Always set `lock_timeout` and retry `40P01` / `1213` deadlocks with jitter.

```mermaid
flowchart LR
    In["Transfer(fromId=20, toId=10)"] --> Sort["Canonical Sort: [10, 20]"]
    Sort --> Timeout["SET LOCAL lock_timeout = '1500ms'"]
    Timeout --> Lock["SELECT ... WHERE id = ANY([10, 20]) ORDER BY id ASC FOR UPDATE"]
    Lock --> Deadlock{"40P01 / 1213?"}
    Deadlock -- Yes --> Backoff["Exponential backoff + jitter & retry"]
    Deadlock -- No --> Commit["Apply debit/credit & COMMIT"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION transferFunds(txRunner, fromId, toId, amount)
    IF fromId == toId THEN THROW InvalidTransferError
    orderedIds = SORT_ASCENDING([fromId, toId])

    RETURN retryOnDeadlock(maxAttempts=3, () =>
        txRunner.withTransaction(lockTimeoutMs=1500, (tx) =>
            rows = tx.query("
                SELECT id, balance FROM accounts
                WHERE id = ANY($1)
                ORDER BY id ASC
                FOR UPDATE
            ", orderedIds)
            // Verify both exist, check fromAccount.balance >= amount, then update both
        )
    )
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

const RETRYABLE_SQL_STATES = new Set([
  '40P01', // PostgreSQL deadlock_detected
  '40001', // PostgreSQL serialization_failure
  1213,    // MySQL ER_LOCK_DEADLOCK
]);

function isDeadlockError(err) {
  return RETRYABLE_SQL_STATES.has(err?.code) || RETRYABLE_SQL_STATES.has(err?.errno);
}

export async function withDeadlockRetry(fn, { maxAttempts = 3, baseDelayMs = 25 } = {}) {
  for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
    try {
      return await fn();
    } catch (err) {
      if (!isDeadlockError(err) || attempt === maxAttempts) {
        throw err;
      }
      // Full jitter backoff prevents synchronized retry storms
      const maxDelay = baseDelayMs * 2 ** (attempt - 1);
      const jitterMs = Math.floor(Math.random() * maxDelay);
      await new Promise((resolve) => setTimeout(resolve, jitterMs));
    }
  }
}

/**
 * Deadlock-free multi-account transfer using canonical ID ordering + lock_timeout + retry.
 */
export async function transferBetweenAccounts(txRunner, { fromId, toId, amount }) {
  if (fromId === toId) throw new Error('Cannot transfer to the same account');
  if (!Number.isInteger(amount) || amount <= 0) throw new Error('amount must be positive');

  const orderedIds = [fromId, toId].sort((a, b) => (a < b ? -1 : a > b ? 1 : 0));

  return withDeadlockRetry(() =>
    txRunner.withTransaction({ lockTimeoutMs: 1500 }, async (tx) => {
      const rows = await tx.queryAll(
        `SELECT id, balance
         FROM accounts
         WHERE id = ANY($1)
         ORDER BY id ASC
         FOR UPDATE`,
        [orderedIds]
      );

      const byId = new Map(rows.map((r) => [r.id, r]));
      const from = byId.get(fromId);
      const to = byId.get(toId);

      if (!from || !to) throw new Error('Account not found');
      if (from.balance < amount) throw new Error('Insufficient funds');

      await tx.execute(`UPDATE accounts SET balance = balance - $1 WHERE id = $2`, [amount, fromId]);
      await tx.execute(`UPDATE accounts SET balance = balance + $1 WHERE id = $2`, [amount, toId]);

      return { fromBalance: from.balance - amount, toBalance: to.balance + amount };
    })
  );
}
```

### Step-by-Step Explanation
1. **`orderedIds`** sorts `[fromId, toId]` in ascending canonical order regardless of transfer direction (`20 -> 10` and `10 -> 20` both sort to `[10, 20]`).
2. **`SELECT ... WHERE id = ANY($1) ORDER BY id ASC FOR UPDATE`** acquires both row locks in a single round trip in strict ascending `id` order, eliminating circular wait.
3. **`lockTimeoutMs: 1500`** bounds how long the transaction will wait for a contended row lock before aborting cleanly (`55P03`).
4. **`withDeadlockRetry`** catches PostgreSQL `40P01` / `40001` and MySQL `1213` errors and retries up to `maxAttempts` with exponential backoff + full jitter.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant TX1 as TX1 (10 -> 20)
    participant TX2 as TX2 (20 -> 10)
    participant DB as PostgreSQL

    Note over TX1,TX2: Both sort IDs to [10, 20]
    TX1->>DB: SELECT ... WHERE id = ANY([10,20]) ORDER BY id ASC FOR UPDATE
    TX2->>DB: SELECT ... WHERE id = ANY([10,20]) ORDER BY id ASC FOR UPDATE
    DB-->>TX1: Locks 10, then locks 20 -> returns both
    Note over TX2: TX2 waits cleanly on row 10 (holds NO lock on 20!)
    TX1->>DB: UPDATE 10 & 20; COMMIT
    Note over DB: TX1 releases 10 & 20
    DB-->>TX2: Locks 10, then locks 20 -> returns both
    TX2->>DB: UPDATE 20 & 10; COMMIT
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE accounts (
    id          BIGINT PRIMARY KEY,
    balance     BIGINT NOT NULL CHECK (balance >= 0),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Always set a bounded lock_timeout inside pessimistic transactions
SET LOCAL lock_timeout = '1500ms';
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Caller Order `fromId -> toId`):**
| Step | TX1 (`10 -> 20`) | TX2 (`20 -> 10`) | Locks Held | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Locks `10` | Locks `20` | TX1=`{10}`, TX2=`{20}` | Both hold 1 lock |
| 2 | Requests `20` (waits) | Requests `10` (waits) | Cycle: `TX1 -> TX2 -> TX1` | **Deadlock (`40P01`):** one aborted |

**Fixed (Canonical Ascending Order `[10, 20]`):**
| Step | TX1 (`10 -> 20`) | TX2 (`20 -> 10`) | Locks Held | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Requests `[10, 20]` → locks `10`, `20` | Requests `[10, 20]` → waits on `10` | TX1=`{10, 20}`, TX2=`{}` | No cycle possible |
| 2 | Updates `10` & `20`, `COMMIT` | Unblocks, locks `10`, `20` | TX2=`{10, 20}` | TX1 commits cleanly |
| 3 | Done | Updates `20` & `10`, `COMMIT` | `{}` | Both succeed, zero deadlocks |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 `SELECT ... FOR UPDATE` for all ordered IDs + `UPDATE`s + `COMMIT`.
- **Locking / Isolation:** Exclusive row locks acquired in total order; safe at `READ COMMITTED`.
- **Observed verification:** Because every transaction acquires locks in strictly increasing key order, a wait-for graph cycle (`A -> B -> A`) is mathematically impossible within that table.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **PostgreSQL `ORDER BY` skipped by planner?** | `FOR UPDATE` + `ORDER BY id` guarantees lock acquisition in `ORDER BY` order | Always include explicit `ORDER BY id ASC` on the `SELECT ... FOR UPDATE` |
| **Mixed string vs numeric sorting** | JS `.sort()` sorts numbers lexicographically (`"10" < "2"`) unless comparator is provided! | Always pass `(a, b) => a - b` (or SQL `ORDER BY id`) and match DB collation |
| **Cross-table deadlocks** | Service A locks `orders` then `inventory`; Service B locks `inventory` then `orders` | Establish a global table-order convention (e.g., always lock `accounts` before `orders` before `inventory`) |
| **Duplicate IDs in bulk array** | `[10, 10]` in cart reservation | Deduplicate & aggregate quantities by `id` before sorting and locking |

## 11. Security & Privacy Notes

- **Retry amplification:** Unbounded deadlock retries can amplify CPU load under an intentional contention attack; cap `maxAttempts` (e.g., 3) and apply jittered backoff.
- **Self-transfer exploit:** Always validate `fromId !== toId` before computing balances in memory; otherwise `from` and `to` point to the same row and could double-credit if computed naively.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `SELECT ... WHERE id = ANY($1) ORDER BY id ASC FOR UPDATE`; `SET LOCAL lock_timeout` | Retry `40P01` (deadlock) and `40001` (serialization) |
| **MySQL (InnoDB)** | `SELECT ... WHERE id IN (...) ORDER BY id ASC FOR UPDATE` | Retry `1213` (`ER_LOCK_DEADLOCK`); watch for gap locks under `REPEATABLE READ` |
| **SQLite** | `BEGIN IMMEDIATE` acquires a single DB-wide write lock upfront | Deadlocks cannot happen between `IMMEDIATE` writers; retry `SQLITE_BUSY` |
| **Redis** | Acquire multiple `lock:<id>` keys in sorted key order | Release in reverse order |
| **MongoDB** | Multi-document transactions (`session.withTransaction`) | Retry `TransientTransactionError` |
| **DynamoDB** | `TransactWriteItems` (atomic all-or-nothing, no multi-step lock holding) | Retry `TransactionCanceledException` on `TransactionConflict` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Bidirectional transfers | 20 concurrent workers alternating `10 -> 20` and `20 -> 10` | Zero deadlocks; total sum of balances invariant |
| Multi-SKU cart overlap | Cart A `[sku2, sku1]`, Cart B `[sku1, sku2]` | Both sort to `[sku1, sku2]`; zero deadlocks |
| Simulated `40P01` retry | Mock `txRunner` throws `{ code: '40P01' }` twice then succeeds | `withDeadlockRetry` retries with jitter and succeeds on attempt 3 |
| Self-transfer guard | Call `transferBetweenAccounts` with `fromId === toId` | Rejects immediately before opening a transaction |

## 14. When NOT to Use It

- **Single-row updates:** If a transaction only modifies one row, deadlocks between two single-row updates cannot occur; use [Lock-Free Alternatives](./04-lock-free-alternatives.md).
- **Cross-service transfers:** If `fromAccount` and `toAccount` live in separate microservices/databases, SQL row ordering cannot span them; use [Saga in Project Terms](../04-workflows/00-saga-in-project-terms.md).

## 15. Related Patterns

- [Row and Advisory Locks](./01-row-and-advisory-locks.md)
- [Double-Spend Prevention for Wallets](../03-limits-and-quotas/05-double-spend-prevention-for-wallets.md)
- [Inventory Reservation and Oversell Prevention](../03-limits-and-quotas/03-inventory-reservation-and-oversell-prevention.md)
- [Lock-Free Alternatives](./04-lock-free-alternatives.md)

## 16. Interview Questions

1. **Why does sorting lock keys (`MIN(a, b)` then `MAX(a, b)`) mathematically prevent deadlocks?**
<details>
<summary>Answer</summary>
Deadlock requires four Coffman conditions, one of which is **circular wait** (T1 waits for a resource held by T2 while T2 waits for a resource held by T1). If every transaction acquires locks in strictly increasing key order, a transaction holding key `k` can only wait for keys `> k`. Any cycle would require `k1 < k2 < ... < k1`, which is impossible.
</details>

2. **If canonical lock ordering prevents deadlocks, why do we still implement deadlock retry logic (`40P01` / `1213`)?**
<details>
<summary>Answer</summary>
Real applications have multiple code paths—ad-hoc admin scripts, background jobs, foreign-key constraint checks, or multi-table updates—where one path might acquire locks in a different table order. Setting `lock_timeout` and retrying `40P01`/`1213` with jitter provides defense-in-depth so an unexpected deadlock becomes a transparent sub-50ms retry instead of a `500` error.
</details>

3. **Why is `jitter` important when retrying a deadlock?**
<details>
<summary>Answer</summary>
Without jitter, two transactions that deadlocked and backed off for the exact same fixed interval (e.g., 50 ms) will wake up at the same millisecond and collide again repeatedly. Randomized jitter desynchronizes the retries.
</details>

## 17. Exercises

1. **Bulk cart reservation:** Write `reserveCartItems(txRunner, items)` that merges duplicate `sku` entries, sorts by `sku` ascending, locks all rows with `ORDER BY sku ASC FOR UPDATE`, verifies all quantities are available, and decrements them.
2. **Global table order:** Document a canonical table-locking order for an e-commerce schema with `users`, `wallets`, `orders`, and `inventory`.

## 18. Summary

- **Sort before locking:** Always lock multiple rows in canonical ascending key order (`ORDER BY id ASC FOR UPDATE`).
- **Bound wait time:** Always set `lock_timeout` inside pessimistic transactions.
- **Retry transient deadlocks:** Catch `40P01` / `1213` and retry with exponential backoff + jitter.

## 19. Further Reading

- [PostgreSQL Explicit Locking: Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
- [MySQL InnoDB Deadlock Detection and Rollback](https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlocks.html)

---

**Navigation:** [Previous: Lock-Free Alternatives](./04-lock-free-alternatives.md) | [Section Index](./README.md) | [Next: —](—)
