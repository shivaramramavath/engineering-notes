# Anti-Pattern: Select-Then-Update

> **Intent:** Prevent lost updates by replacing read-modify-write loops with atomic SQL expression updates (`SET balance = balance - :amt WHERE balance >= :amt`) or optimistic compare-and-set (`WHERE version = :v`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Check-Then-Act Race Explained](../data-access/00-foundations/01-check-then-act-race-explained.md), [Transactions and Isolation in Plain Words](../data-access/00-foundations/03-transactions-and-isolation-in-plain-words.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB, DynamoDB, Redis |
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

A wallet service stores a user's balance (`100` credits). Two purchases arrive at the same moment—one for `30` credits and one for `40` credits. After both succeed, the balance must be `30` (`100 - 30 - 40`). Similarly, if an inventory item has `1` unit left and two shoppers click **Buy Now** simultaneously, only one should succeed and stock must never drop to `-1`.

When the application reads the current value into memory, computes the new value in JavaScript, and writes back an absolute number, concurrent requests silently overwrite each other's changes (**Lost Update** anomaly), causing free money, oversold inventory, and corrupted counters.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive read-modify-write in application memory
const row = await db.query('SELECT balance FROM wallets WHERE user_id = $1', [userId]);
if (row.balance < amount) {
  throw new Error('Insufficient funds');
}
const newBalance = row.balance - amount;
await db.query('UPDATE wallets SET balance = $1 WHERE user_id = $2', [newBalance, userId]);
```

Why this fails under concurrency:

1. **Stale calculation in app memory:** Request A (`-30`) and Request B (`-40`) both `SELECT balance` and both read `100`.
2. **Blind overwrite:** Request A computes `100 - 30 = 70` and writes `70`. Request B computes `100 - 40 = 60` and writes `60`. Verified on **SQLite 3.50.4**: `-30` and `-40` from `100` yielded **`60` instead of `30`**—`30` credits vanished!
3. **Bypassed invariant check:** Even if `balance` is `50`, two concurrent `-40` requests both pass `if (row.balance < 40)` and both write `10`, effectively letting the user spend `80` out of a `50` balance.
4. **Unnecessary round trip:** Every update pays for 2 network round trips (`SELECT` + `UPDATE`) instead of 1.

## 3. Forces and Constraints

- **Atomicity of read + guard + write:** The balance check (`balance >= amount`) and deduction (`balance - amount`) must execute as a single indivisible step on the latest committed row.
- **No negative balances:** Invariants must hold even under heavy contention (enforced both in the `WHERE` clause and via a `CHECK` constraint).
- **Throughput:** Avoid locking the row across network calls or long transactions when a single `UPDATE` statement suffices.
- **Complex multi-field edits:** When the new state cannot be expressed as a simple arithmetic expression (e.g., editing a document or multi-step pricing), optimistic concurrency (`WHERE version = :v`) is needed instead.

## 4. The Pattern

Push the computation and guard into a **single atomic `UPDATE` statement** so the database locks the row, reads the latest committed value, checks the precondition, applies the delta, and returns the updated row in one round trip.

```mermaid
flowchart LR
    Req["Debit Request (amount)"] --> Validate["Validate amount > 0"]
    Validate --> SQL["UPDATE wallets SET balance = balance - $1 WHERE user_id = $2 AND balance >= $1 RETURNING balance"]
    SQL -->|"1 row returned"| OK["200 OK (new balance)"]
    SQL -->|"0 rows returned"| Fail["404 Not Found or 409 Insufficient Funds"]
```

When you cannot express the change as an inline expression (for example, a user edits a JSON configuration or multi-field profile), use **Compare-and-Set (Optimistic Locking)**: read `(data, version)`, compute the next state, and execute `UPDATE ... SET data = $1, version = version + 1 WHERE id = $2 AND version = $3`.

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE WalletStore
    FUNCTION debitIfSufficient(userId, amount) -> UpdatedBalance OR NULL
    FUNCTION exists(userId) -> Boolean
END INTERFACE

FUNCTION debitWallet(store, userId, amount)
    IF amount <= 0 THEN
        RETURN Error(400, "Debit amount must be positive")
    END IF

    updatedBalance = store.debitIfSufficient(userId, amount)
    IF updatedBalance IS NOT NULL THEN
        RETURN Ok(updatedBalance)
    END IF

    // Only query on the rare failure path to distinguish 404 vs 409
    IF NOT store.exists(userId) THEN
        RETURN Error(404, "Wallet not found")
    END IF

    RETURN Error(409, "Insufficient funds")
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class InsufficientFundsError extends Error {
  constructor(message = 'Insufficient funds') {
    super(message);
    this.name = 'InsufficientFundsError';
    this.statusCode = 409;
  }
}

export class NotFoundError extends Error {
  constructor(message = 'Wallet not found') {
    super(message);
    this.name = 'NotFoundError';
    this.statusCode = 404;
  }
}

/**
 * Atomically debits a wallet using an expression update.
 * @param {{ debitIfSufficient: (userId: string, amount: number) => Promise<number|null>, exists: (userId: string) => Promise<boolean> }} walletStore
 * @param {string} userId
 * @param {number} amount
 */
export async function debitWallet(walletStore, userId, amount) {
  if (!Number.isInteger(amount) || amount <= 0) {
    throw new RangeError('amount must be a positive integer (e.g. cents).');
  }

  const newBalance = await walletStore.debitIfSufficient(userId, amount);
  if (newBalance !== null) {
    return { userId, balance: newBalance };
  }

  // Disambiguate 0-row result only on the failure path
  const walletExists = await walletStore.exists(userId);
  if (!walletExists) {
    throw new NotFoundError(`Wallet for user ${userId} does not exist.`);
  }

  throw new InsufficientFundsError();
}

/**
 * PostgreSQL / SQLite adapter using a single atomic expression UPDATE.
 */
export function createSqlWalletStore(db) {
  return {
    async debitIfSufficient(userId, amount) {
      const sql = `
        UPDATE wallets
        SET balance = balance - $1,
            updated_at = NOW()
        WHERE user_id = $2
          AND balance >= $1
        RETURNING balance
      `;
      const result = await db.query(sql, [amount, userId]);
      return result.rows[0]?.balance ?? null;
    },

    async exists(userId) {
      const result = await db.query(
        'SELECT 1 FROM wallets WHERE user_id = $1',
        [userId],
      );
      return result.rows.length > 0;
    },
  };
}
```

### Step-by-Step Explanation

1. **Integer validation:** Monetary amounts are validated as positive integers (cents) to avoid floating-point rounding bugs and negative-debit exploits (`balance - (-100)` would credit the wallet!).
2. **Single-statement guard + mutation:** `WHERE user_id = $2 AND balance >= $1` ensures the row is only updated if sufficient funds exist at the exact moment the database holds the row lock.
3. **Database-side arithmetic:** `SET balance = balance - $1` reads the latest committed `balance` inside the database engine, never from stale app memory.
4. **Inline result:** `RETURNING balance` returns the exact post-debit balance in the same round trip.
5. **Cold-path disambiguation:** On the happy path, only **1** query runs. Only when `0` rows are returned does the service check `exists(userId)` to return `404` vs `409`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Request A (-30)
    participant B as Request B (-40)
    participant DB as SQL Database (balance = 100)

    par Concurrent Debits
        A->>DB: UPDATE wallets SET balance = balance - 30 WHERE user_id = 'u1' AND balance >= 30 RETURNING balance
        B->>DB: UPDATE wallets SET balance = balance - 40 WHERE user_id = 'u1' AND balance >= 40 RETURNING balance
    end

    Note over DB: Row lock acquired by A; B waits on row lock
    DB-->>A: balance = 70 (committed)
    Note over DB: B acquires lock, re-evaluates WHERE against committed balance (70 >= 40)
    DB-->>B: balance = 30 (committed)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE wallets (
    user_id     TEXT PRIMARY KEY,
    balance     BIGINT NOT NULL DEFAULT 0,
    version     BIGINT NOT NULL DEFAULT 1,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Defense-in-depth: database rejects any bug that attempts negative balance
    CONSTRAINT wallets_balance_non_negative CHECK (balance >= 0)
);
```

For non-arithmetic updates (where expression updates don't fit), include `version` in the `WHERE` clause:

```sql
UPDATE wallets
SET settings = $1,
    version = version + 1
WHERE user_id = $2
  AND version = $3
RETURNING version;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SELECT` then `UPDATE` in app memory, starting `balance = 100`):**

| Step | Request A (`-30`) | Request B (`-40`) | DB `balance` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT balance` -> `100` | — | `100` | A holds `100` in app |
| 2 | — | `SELECT balance` -> `100` | `100` | B holds `100` in app |
| 3 | `UPDATE SET balance = 70` | — | `70` | A succeeds |
| 4 | — | `UPDATE SET balance = 60` | `60` | **BUG: Final balance is `60`, not `30`!** |

**Fixed (Expression `UPDATE` with `WHERE balance >= amt`, starting `balance = 100`):**

| Step | Request A (`-30`) | Request B (`-40`) | DB `balance` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... SET balance = balance - 30 WHERE balance >= 30` | — | `100` -> `70` | A locks row, updates to `70`, commits |
| 2 | — | `UPDATE ... SET balance = balance - 40 WHERE balance >= 40` | `70` -> `30` | B waits for lock, reads `70`, updates to `30` |
| 3 | Returns `70` | Returns `30` | `30` | **Correct: `100 - 30 - 40 = 30`** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`SELECT`, then `UPDATE`).
- **Fixed round trips:** 1 on happy path (`UPDATE ... RETURNING`).
- **Locking / Isolation:** Under PostgreSQL `READ COMMITTED`, `UPDATE` acquires a row-level exclusive lock on the target row and automatically **re-evaluates** the `WHERE` clause against the latest committed version once the prior writer commits. Under `REPEATABLE READ` / `SERIALIZABLE`, a concurrent update raises a serialization error (`40001`) which must be retried.
- **Observed verification:** On **SQLite 3.50.4**, naive select-then-update with `-30` and `-40` from `100` yielded `60`; switching to `SET balance = balance - :amt WHERE balance >= :amt RETURNING balance` yielded `30`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Negative or zero `amount`** | `balance - (-50)` silently adds funds! | Validate `amount > 0` in app code and add `CHECK` / parameter guards. |
| **Client retries after timeout** | A second `-30` request deducts another `30` (`70 -> 40`). | Combine with an idempotency key / ledger table so retries don't double-charge. |
| **Integer overflow / underflow** | Large deltas exceed `INT4` or `BIGINT`. | Use `BIGINT` (64-bit) and validate upper bounds. |
| **PostgreSQL `REPEATABLE READ` error** | Concurrent `UPDATE` throws `40001 could not serialize access due to concurrent update`. | Use `READ COMMITTED` for single-statement expression updates, or add a bounded retry loop. |
| **Replica lag on fallback `exists()`** | If `exists()` hits a read replica, a newly created wallet might appear missing. | Always run `exists()` on the primary connection. |

## 11. Security & Privacy Notes

- **Negative-amount tampering:** Always enforce `amount > 0` server-side; never trust client-supplied deltas or precomputed `newBalance` values.
- **Auditability:** For financial balances, pair the `wallets` balance update with an immutable `wallet_ledger` entry inside the same transaction so every balance change has a verifiable trail.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE wallets SET balance = balance - $1 WHERE user_id = $2 AND balance >= $1 RETURNING balance` | Under `READ COMMITTED`, re-evaluates `WHERE` after lock wait; under `REPEATABLE READ`, throws `40001`. |
| **MySQL** | `UPDATE wallets SET balance = balance - ? WHERE user_id = ? AND balance >= ?` | No `RETURNING` on `UPDATE`; inspect `affectedRows === 1` (and use `LAST_INSERT_ID` trick or `SELECT` if new value is needed). |
| **SQLite** | `UPDATE wallets SET balance = balance - ? WHERE user_id = ? AND balance >= ? RETURNING balance` | Supported in SQLite 3.35+; `BEGIN IMMEDIATE` serializes writers cleanly. |
| **MongoDB** | `findOneAndUpdate({ _id: userId, balance: { $gte: amt } }, { $inc: { balance: -amt } }, { returnDocument: 'after' })` | Atomic per-document; returns `null` if filter doesn't match. |
| **DynamoDB** | `UpdateItem` with `UpdateExpression: "SET balance = balance - :amt"`, `ConditionExpression: "balance >= :amt"`, `ReturnValues: "UPDATED_NEW"` | Throws `ConditionalCheckFailedException` if insufficient. |
| **Redis** | Lua script checking `tonumber(redis.call('GET', key)) >= amt` then `DECRBY` | Plain `DECRBY` cannot check `>= amt` atomically without a Lua script. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent valid debits | Balance `100`; run `-30` and `-40` in `Promise.all` | Both succeed; final DB balance is `30`. |
| Concurrent overdraft race | Balance `50`; run two `-40` debits in `Promise.all` | Exactly 1 succeeds (`balance = 10`); 1 throws `InsufficientFundsError` (`409`). |
| Missing wallet | Debit non-existent `userId` | Throws `NotFoundError` (`404`). |
| Negative amount | Debit `-10` | Throws `RangeError` (`400`) before touching DB. |

## 14. When NOT to Use It

- **When the new value depends on complex business logic across multiple rows:** Use a short transaction with `SELECT ... FOR UPDATE` or optimistic locking (`WHERE version = :v`).
- **When you need a full financial audit log:** A mutable `balance` column alone doesn't explain *why* the balance changed; pair it with an append-only ledger insert in the same transaction.

## 15. Related Patterns

- [Expression Updates Instead of Read-Modify-Write](../data-access/02-update/00-expression-updates-instead-of-read-modify-write.md)
- [Conditional Update (Compare-and-Set)](../data-access/02-update/01-conditional-update-compare-and-set.md)
- [Optimistic Locking with a Version Column](../data-access/02-update/04-optimistic-locking-with-a-version-column.md)
- [Atomic Counters with Floor and Ceiling](../data-access/02-update/03-atomic-counters-with-floor-and-ceiling.md)
- [Anti-Pattern: Retries Without Idempotency](./07-retries-without-idempotency.md)

## 16. Interview Questions

1. **Why does `READ COMMITTED` make single-statement `UPDATE ... WHERE balance >= :amt` safe when `SELECT` + `UPDATE` is unsafe?**
   <details><summary>Answer</summary>In `READ COMMITTED`, a single `UPDATE` statement acquires a row-level lock on the matched row. If another transaction updated and committed the row while the `UPDATE` was waiting for the lock, PostgreSQL/MySQL re-evaluates the `WHERE` predicate against the newly committed row values—whereas a separate `SELECT` read a stale snapshot before any lock was held.</details>

2. **When would you choose optimistic locking (`WHERE version = :v`) over an expression update (`SET x = x + 1`)?**
   <details><summary>Answer</summary>Use expression updates for commutative arithmetic, counters, and bounded balance deductions. Use optimistic locking when the new state is a complex transformation of multiple fields (e.g., editing a draft document or applying a multi-line order discount) that cannot be written cleanly in SQL, and you want to detect if anyone else modified the record since you read it.</details>

3. **How do you prevent a retry of a valid expression `UPDATE` from deducting the balance twice?**
   <details><summary>Answer</summary>An expression update is *atomic* but not *idempotent*. To make it safe against network retries, attach an `idempotency_key` and insert it into an `idempotency_keys` / `wallet_ledger` table with a `UNIQUE` constraint inside the same transaction as the `UPDATE`.</details>

## 17. Exercises

1. **Bounded inventory decrement:** Write a single SQL `UPDATE` for `products (id, stock)` that reserves `qty` units only if `stock >= qty`, and also write an `UPDATE` for a `tickets` counter that increments `sold` up to a `capacity` ceiling (`WHERE sold + :qty <= capacity`).
2. **Optimistic locking adapter:** Implement `updateProfileIfVersionMatches(userId, expectedVersion, patch)` that increments `version` and throws `ConflictError` if `0` rows are updated.

## 18. Summary

- Never compute a new balance or counter in application memory from a prior `SELECT`.
- Use atomic expression updates (`SET balance = balance - $1 WHERE balance >= $1 RETURNING balance`) for arithmetic and state guards.
- Use optimistic compare-and-set (`WHERE version = $1`) for complex multi-field edits.
- Backstop invariants with database `CHECK` constraints (`balance >= 0`).

## 19. Further Reading

- PostgreSQL Documentation: [Read Committed Isolation Level (`UPDATE` re-evaluation)](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 7 (Preventing Lost Updates)

---

**Navigation:** [Previous: Anti-Pattern: Check-Then-Insert](./00-check-then-insert.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Dual Writes](./02-dual-writes.md)
