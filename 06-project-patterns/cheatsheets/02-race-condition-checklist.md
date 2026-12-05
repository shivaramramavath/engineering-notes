# Race-Condition Checklist

> **Intent:** Eliminate TOCTOU races, lost updates, double-spent tokens, deadlocks, and pool exhaustion by enforcing 5 non-negotiable concurrency rules at the datastore boundary.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Module Index](./README.md), [One-Round-Trip SQL Recipes](./00-one-round-trip-sql-recipes.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Redis |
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
Concurrency bugs rarely appear in single-user local testing, yet they routinely corrupt production data: duplicate user records, lost counter increments, double-redeemed promo codes, database deadlocks during multi-account transfers, and connection-pool exhaustion when transactions wait on slow third-party HTTP APIs.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Unsorted multi-row lock + external HTTP call inside open SQL transaction
export async function transferFundsNaive(txRunner, fraudApi, fromId, toId, amount) {
  return txRunner.inTransaction(async (tx) => {
    const src = await tx.queryOne('SELECT balance FROM accounts WHERE id = $1 FOR UPDATE', [fromId]);
    if (src.balance < amount) throw new Error('INSUFFICIENT_FUNDS');

    // Hazard 1: External HTTP call holds row lock & DB connection for 200ms–5s!
    const risk = await fraudApi.score({ fromId, toId, amount });
    if (!risk.allowed) throw new Error('BLOCKED');

    // Hazard 2: Unsorted lock order (A->B vs B->A) causes cyclic deadlock!
    await tx.execute('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
    await tx.execute('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
  });
}
```
**Why the naive approach breaks:**
- **Cyclic deadlock:** Transfer `A -> B` locks `A` then requests `B`, while concurrent transfer `B -> A` locks `B` then requests `A`. Neither can proceed until the DB kills one with `40P01` (`deadlock_detected`).
- **Lock & pool starvation:** Holding an open SQL transaction across `fraudApi.score()` pins a database connection and blocks all other transfers touching `fromId` for the entire network timeout.
- **TOCTOU races:** Any `SELECT` -> `INSERT`, `SELECT` -> `UPDATE`, or `SELECT` -> `DELETE` without atomic SQL constraints allows concurrent requests to interleave between read and write.

## 3. Forces and Constraints
- **Zero check-then-act:** Never rely on a prior `SELECT` to guard an `INSERT`, `UPDATE`, or `DELETE`.
- **Total lock ordering:** Whenever a transaction must lock multiple rows of the same table (or parent/child tables), acquire locks in a deterministic canonical order (sorted IDs).
- **Short transaction boundary:** Perform external HTTP calls (fraud checks, payment gateways, emails) *before* opening the SQL transaction or *after* committing via the Transactional Outbox.

## 4. The Pattern
Audit every write path against the **5-Point Race-Condition Checklist**:
- [ ] Zero `SELECT` -> `INSERT` patterns (use `UNIQUE` + `ON CONFLICT`).
- [ ] Zero `SELECT` -> `UPDATE` patterns (use expression updates `SET x = x + d WHERE ...` or `version`).
- [ ] Zero `SELECT` -> `DELETE` on one-time tokens (use `DELETE ... RETURNING`).
- [ ] Multi-row locks acquired in **sorted ID order** to prevent deadlocks.
- [ ] No external HTTP calls inside open SQL transactions.

```mermaid
flowchart TD
    Req["Transfer Request (fromId, toId, amount)"] --> Ext["1. External HTTP Check (Fraud API) OUTSIDE Transaction"]
    Ext --> Sort["2. Canonical Lock Order: [firstId, secondId] = sort(fromId, toId)"]
    Sort --> TX["3. Short ACID Transaction"]
    TX --> Lock["Lock rows in sorted order (FOR UPDATE)"]
    Lock --> Guard["Expression Update: WHERE balance >= amount"]
    Guard --> Commit["Commit & Release Locks"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION transferFundsSafe(txRunner, fraudClient, fromId, toId, amount)
    IF fromId == toId OR amount <= 0 THEN THROW InvalidInput

    // Rule 5: External HTTP call BEFORE opening SQL transaction
    risk = CALL fraudClient.score(fromId, toId, amount)
    IF NOT risk.allowed THEN RETURN { status: 403, error: "RISK_BLOCKED" }

    // Rule 4: Acquire multi-row locks in sorted ID order
    orderedIds = SORT([fromId, toId])

    RETURN TRANSACTION txRunner
        CALL tx.lockRowsInOrder(orderedIds)
        // Rule 2: Expression update with balance guard
        debited = CALL tx.debitIfSufficient(fromId, amount)
        IF NOT debited THEN THROW InsufficientFunds
        CALL tx.credit(toId, amount)
        RETURN { status: 200 }
    END TRANSACTION
END FUNCTION
```

### Clean JavaScript Implementation
```js
export async function transferFundsSafe({ txRunner, fraudClient, fromId, toId, amount }) {
  if (fromId === toId) throw new Error('SELF_TRANSFER_NOT_ALLOWED');
  if (!Number.isInteger(amount) || amount <= 0) throw new RangeError('INVALID_AMOUNT');

  // Checklist #5: External HTTP call happens strictly OUTSIDE the SQL transaction
  const risk = await fraudClient.score({ fromId, toId, amount });
  if (!risk.allowed) {
    return { status: 403, error: 'RISK_BLOCKED' };
  }

  // Checklist #4: Sort IDs canonically so A->B and B->A lock in the exact same order
  const [firstId, secondId] = fromId < toId ? [fromId, toId] : [toId, fromId];

  return txRunner.inTransaction(async (tx) => {
    // Lock both accounts in deterministic order in 1 query
    const locked = await tx.queryAll(
      'SELECT id FROM accounts WHERE id IN ($1, $2) ORDER BY id ASC FOR UPDATE',
      [firstId, secondId],
    );
    if (locked.length !== 2) {
      return { status: 404, error: 'ACCOUNT_NOT_FOUND' };
    }

    // Checklist #2: Expression update with balance guard (no JS-computed balance)
    const debited = await tx.queryOne(
      'UPDATE accounts SET balance = balance - $2 WHERE id = $1 AND balance >= $2 RETURNING balance',
      [fromId, amount],
    );
    if (!debited) {
      throw new Error('INSUFFICIENT_FUNDS'); // Triggers TX rollback
    }

    const credited = await tx.queryOne(
      'UPDATE accounts SET balance = balance + $2 WHERE id = $1 RETURNING balance',
      [toId, amount],
    );

    return { status: 200, fromBalance: debited.balance, toBalance: credited.balance };
  });
}
```

### Step-by-Step Explanation
1. **External call outside TX:** `fraudClient.score()` runs before `txRunner.inTransaction()`, ensuring zero DB locks or pool connections are held during network I/O.
2. **Canonical ID sorting:** `fromId < toId ? [fromId, toId] : [toId, fromId]` guarantees that concurrent `A -> B` and `B -> A` transfers both request the lock on `min(A, B)` first, making a lock cycle mathematically impossible.
3. **Single ordered lock query:** `ORDER BY id ASC FOR UPDATE` locks both rows in one round trip in sorted order.
4. **Expression update:** `balance = balance - $2 WHERE id = $1 AND balance >= $2` avoids stale-read math in JS and enforces non-negativity atomically.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant T1 as Transfer A -> B
    participant T2 as Transfer B -> A
    participant DB as SQL DB (accounts)

    par Concurrent Opposite Transfers
        T1->>DB: BEGIN; SELECT ... WHERE id IN (A, B) ORDER BY id FOR UPDATE
        T2->>DB: BEGIN; SELECT ... WHERE id IN (A, B) ORDER BY id FOR UPDATE
    end
    DB-->>T1: Locks A, then B (Success)
    Note over DB: T2 waits cleanly on A (No cycle!)
    T1->>DB: Debit A, Credit B, COMMIT
    DB-->>T2: Locks A, then B (Success)
    T2->>DB: Debit B, Credit A, COMMIT
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE accounts (
    id UUID PRIMARY KEY,
    balance BIGINT NOT NULL CHECK (balance >= 0),
    version BIGINT NOT NULL DEFAULT 1
);

-- Prevents duplicate claims (Checklist #1)
CREATE TABLE promo_redemptions (
    promo_id UUID NOT NULL,
    user_id UUID NOT NULL,
    redeemed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (promo_id, user_id)
);

-- One-time token table (Checklist #3)
CREATE TABLE one_time_tokens (
    token_hash CHAR(64) PRIMARY KEY,
    user_id UUID NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Unsorted Locks `A->B` vs `B->A`):**
| Step | Tx 1 (`A -> B`) | Tx 2 (`B -> A`) | Lock Ownership | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Locks `A` | Locks `B` | `T1: {A}`, `T2: {B}` | Both proceed |
| 2 | Requests `B` (blocks) | Requests `A` (blocks) | Cycle `T1 -> B -> T2 -> A -> T1` | **Deadlock (`40P01`)** |

**Fixed (Sorted Lock Order `min(A, B)` first):**
| Step | Tx 1 (`A -> B`) | Tx 2 (`B -> A`) | Lock Ownership | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Requests `A` then `B` | Requests `A` then `B` | `T1: {A, B}`, `T2` waits on `A` | No cycle |
| 2 | Updates `A`, `B`, commits | Wakes up, locks `A`, `B` | `T2: {A, B}` | Both succeed cleanly |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 4–5 inside TX + blocking external HTTP call.
- **Fixed round trips:** 3 SQL statements inside a tight TX (lock -> debit -> credit), 0 external calls inside TX.
- **Locking / Isolation:** Pessimistic row locks (`FOR UPDATE`) in canonical order, safe under `READ COMMITTED`. For `SERIALIZABLE` / `REPEATABLE READ`, pair with bounded retry on `40001` / `40P01`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **External state changes after pre-check** | Fraud score was valid at `t=0`, account frozen at `t=1` | Add `AND status = 'ACTIVE'` to the `UPDATE` inside the TX; use Outbox for post-commit notifications. |
| **Multi-table lock ordering** | One endpoint locks `orders` then `items`; another locks `items` then `orders` | Document a global table-lock hierarchy (e.g., `tenants -> accounts -> orders -> order_items`). |
| **Bulk batch deadlock** | Batch update touches `[id3, id1, id2]` in arbitrary order | Always `array.sort()` IDs before `IN (...)` or bulk `UPDATE`. |
| **Transient `40001` serialization error** | Even with sorted locks, `SERIALIZABLE` can abort | Wrap `inTransaction` in a bounded retry loop (e.g., max 3 attempts with jitter). |

## 11. Security & Privacy Notes
- **TOCTOU privilege escalation:** Checking `user.role === 'ADMIN'` in one query and performing a sensitive mutation in a separate unguarded query can race with role revocation; enforce `WHERE EXISTS (SELECT 1 FROM users WHERE id = $1 AND role = 'ADMIN')` or lock the membership row inside the TX.
- **Token replay:** Always use `DELETE ... RETURNING` for one-time tokens so an attacker firing parallel requests cannot redeem a password reset or invite twice.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ORDER BY id ASC FOR UPDATE`; `ON CONFLICT DO NOTHING`; `DELETE ... RETURNING` | Lock timeout (`SET LOCAL lock_timeout = '2s'`) prevents unbounded pileups. |
| **MySQL 8.0+** | `ORDER BY id ASC FOR UPDATE`; `INSERT IGNORE`; `SET x = x + d WHERE ...` | InnoDB gap locks under `REPEATABLE READ` can deadlock on `INSERT` into ranges; prefer `READ COMMITTED` when using unique indexes. |
| **SQLite** | `BEGIN IMMEDIATE` acquires the single writer lock upfront | No row-level locks; sorting IDs is still good practice, and `busy_timeout` prevents immediate `SQLITE_BUSY`. |
| **Redis** | Single-threaded Lua script (`EVALSHA`) for multi-key atomic updates | Keys in Redis Cluster must share a hash tag (`{accountId}`) to run in one Lua script. |
| **MongoDB** | `findOneAndUpdate` for single doc; multi-doc TX for transfers | Sort document IDs when updating multiple docs in a transaction to avoid WiredTiger write conflicts. |
| **DynamoDB** | `TransactWriteItems` with `ConditionExpression` | All-or-nothing across up to 100 items; throws `TransactionCanceledException` on contention. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Opposite-direction transfers | 20 concurrent `A -> B` and 20 `B -> A` transfers | 0 deadlocks; total `balance(A) + balance(B)` invariant preserved |
| Concurrent promo claim | 10 parallel requests for same `(promo_id, user_id)` | 1 succeeds; 9 rejected cleanly via `ON CONFLICT` |
| One-time token race | 5 parallel `consumeToken` calls | Exactly 1 succeeds; 4 return `null` |
| Slow external fraud API | Inject 3s delay in `fraudClient.score()` | DB connection pool remains idle during the 3s delay |

## 14. When NOT to Use It
- **Single-row optimistic updates:** If you only update one row (e.g., `docs` with `version`), a single `UPDATE ... WHERE id = $1 AND version = $2` is simpler and lock-free compared to `SELECT ... FOR UPDATE`.
- **Append-only event logs:** Immutable `INSERT`-only tables with `UUIDv7` keys do not contend on shared rows and need no pessimistic locking.

## 15. Related Patterns
- [One-Round-Trip SQL Recipes](./00-one-round-trip-sql-recipes.md)
- [Check-Then-Insert Anti-Pattern](../anti-patterns-and-decisions/00-check-then-insert.md)
- [Select-Then-Update Anti-Pattern](../anti-patterns-and-decisions/01-select-then-update.md)
- [Locks Held Across Network Calls](../anti-patterns-and-decisions/08-locks-held-across-network-calls.md)
- [Retry on Serialisation Failure and Deadlock](../data-access/05-transactions/01-retry-on-serialisation-failure-and-deadlock.md)

## 16. Interview Questions
<details>
<summary>1. How does sorting row IDs before `FOR UPDATE` prevent deadlocks?</summary>
A deadlock requires a circular wait (Coffman's 4th condition). By imposing a strict total order on lock acquisition (`min(id)` before `max(id)`), no transaction holding a higher ID can ever wait on a lower ID, breaking the cycle.
</details>

<details>
<summary>2. Why is calling a payment gateway inside a SQL transaction an availability hazard even if the happy path takes 150ms?</summary>
Under a third-party slowdown (e.g., 5-second timeout), every concurrent checkout holds a finite DB pool connection and row locks for 5 seconds, exhausting the connection pool and causing unrelated endpoints to fail with pool timeouts.
</details>

<details>
<summary>3. Why is `SELECT` followed by `DELETE` unsafe for password-reset tokens?</summary>
Two concurrent HTTP requests carrying the same token can both execute `SELECT` and see the row before either executes `DELETE`. Both requests then reset the password or issue sessions. `DELETE ... RETURNING` atomically claims and removes the row in one step.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Deadlock-free bulk inventory reservation</summary>
Given an array of `{ skuId, qty }` items in arbitrary order, write pseudocode to reserve stock without deadlocks or negative inventory.

```pseudo
FUNCTION reserveCart(tx, items)
    sorted = SORT_BY(items, item => item.skuId)
    FOR EACH item IN sorted
        updated = CALL tx.queryOne(
            "UPDATE inventory SET stock = stock - $2 WHERE sku_id = $1 AND stock >= $2 RETURNING stock",
            [item.skuId, item.qty]
        )
        IF updated IS NULL THEN THROW OutOfStock(item.skuId)
    END FOR
END FUNCTION
```
</details>

## 18. Summary
- Eliminate all `SELECT` -> `INSERT`/`UPDATE`/`DELETE` races with `ON CONFLICT`, expression updates, and `DELETE ... RETURNING`.
- Always acquire multi-row locks in sorted ID order.
- Keep external HTTP calls strictly outside open SQL transactions.

## 19. Further Reading
- [PostgreSQL Documentation: Explicit Locking & Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Designing Data-Intensive Applications: Transactions & Concurrency](https://dataintensive.net/)

---

**Navigation:** [Previous: Idempotency Checklist](./01-idempotency-checklist.md) | [Section Index](./README.md) | [Next: Frontend Async Checklist](./03-frontend-async-checklist.md)
