# One-Round-Trip SQL Recipes (Portable + Dialect Notes)

> **Intent:** Eliminate check-then-act race conditions and cut database latency by collapsing multi-statement read-modify-write flows into single atomic SQL statements.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Module Index](./README.md), [PostgreSQL Patterns](../data-access/06-datastore-variants/00-postgresql-patterns.md) |
| **Datastores** | PostgreSQL, MySQL 8.0+, SQLite 3.35+ |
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
Application code routinely needs to perform conditional mutations: create a user only if the email is unclaimed, debit a wallet only if the balance is sufficient, update a document only if its `version` has not changed, consume a one-time token only if it has not expired, or claim the next pending background job without colliding with other workers.

When developers express these as `SELECT` followed by `INSERT`, `UPDATE`, or `DELETE` in application code, two things go wrong at scale:
1. **Correctness breaks under concurrency:** Under default `READ COMMITTED` isolation, two concurrent requests see the same pre-condition and both proceed, causing duplicate rows, negative balances, lost updates, double-spent tokens, or duplicate job execution.
2. **Latency and connection-pool pressure multiply:** Every extra round trip holds a database connection open across network hops while the application parses rows and issues the follow-up statement.

## 2. The Naive Approach (and Why It Fails)
```sql
-- ❌ NAIVE: 2+ round trips, wide race window between SELECT and UPDATE
SELECT balance FROM wallets WHERE id = :id;
-- App checks: if (balance >= amt) ...
UPDATE wallets SET balance = balance - :amt WHERE id = :id;
```

```js
// ❌ NAIVE: Check-then-act in JavaScript across two SQL round trips
export async function debitWalletNaive(db, walletId, amount) {
  const row = await db.queryOne('SELECT balance FROM wallets WHERE id = $1', [walletId]);
  if (!row || row.balance < amount) {
    throw new Error('INSUFFICIENT_FUNDS');
  }
  await db.execute('UPDATE wallets SET balance = $1 WHERE id = $2', [row.balance - amount, walletId]);
  return { balance: row.balance - amount };
}
```
**Why the naive approach breaks:**
- **Lost-update / negative-balance race:** If two concurrent `$80` debits read `balance = 100`, both pass `row.balance >= 80`, and both write `balance = 20` (or overdraft if using `balance - amount` without a `WHERE` guard).
- **Double-consumption of one-time tokens:** `SELECT` followed by `DELETE` allows two simultaneous requests with the same reset token to both read the token before either deletes it.
- **Connection pool starvation:** Two network round trips plus application think-time double the duration a pool connection is checked out.

## 3. Forces and Constraints
- **Single-statement atomicity:** The predicate check and state mutation must execute inside a single SQL statement so the database engine's row/index locks serialize conflicting writers.
- **Zero-row distinction:** When a single-statement `UPDATE` or `DELETE` affects `0` rows, the caller must distinguish "record does not exist" from "record exists, but guard failed" (or treat both uniformly when security requires it, as with tokens).
- **Dialect portability:** PostgreSQL, MySQL 8.0+, and SQLite 3.35+ differ on `RETURNING`, `ON CONFLICT`, `INSERT IGNORE`, and `SKIP LOCKED`.

## 4. The Pattern
Push the pre-condition into the `WHERE` clause, `UNIQUE` index (`ON CONFLICT`), or `FOR UPDATE SKIP LOCKED` CTE, and project the resulting state back with `RETURNING` in **one database round trip**.

The 5 core recipes:
1. **Create-if-not-exists:** `INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING RETURNING id`
2. **Guarded counter floor:** `UPDATE wallets SET balance = balance - :amt WHERE id = :id AND balance >= :amt RETURNING balance`
3. **Optimistic lock CAS:** `UPDATE docs SET body = :body, version = version + 1 WHERE id = :id AND version = :v RETURNING version`
4. **Atomic one-time token consume:** `DELETE FROM tokens WHERE token_hash = :h AND expires_at > CURRENT_TIMESTAMP RETURNING user_id`
5. **Claim next job:** `WITH next_job AS (SELECT id FROM jobs WHERE status = 'PENDING' ORDER BY run_at LIMIT 1 FOR UPDATE SKIP LOCKED) UPDATE jobs SET status = 'RUNNING' FROM next_job WHERE jobs.id = next_job.id RETURNING jobs.*`

```mermaid
flowchart LR
    App["Application Service"] -->|"1. Single Atomic SQL Statement"| DB["Primary SQL Engine"]
    DB -->|"2a. Row Matched & Mutated"| Hit["RETURNING row (Committed)"]
    DB -->|"2b. Guard Failed / Conflict"| Miss["0 Rows Returned (Safe No-Op)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE SqlRecipesPort
    FUNCTION createUserIfNotExists(id, email) -> { created: BOOLEAN, id: UUID | NULL }
    FUNCTION debitWallet(walletId, amount) -> { ok: BOOLEAN, balance: INT | NULL }
    FUNCTION updateDocCas(docId, expectedVersion, body) -> { ok: BOOLEAN, version: INT | NULL }
    FUNCTION consumeToken(tokenHash) -> { userId: UUID | NULL }
    FUNCTION claimNextJob() -> Job | NULL
END INTERFACE

FUNCTION executeDebitsAndClaims(recipes, walletId, amount)
    res = CALL recipes.debitWallet(walletId, amount)
    IF NOT res.ok THEN
        RETURN { status: 409, error: "INSUFFICIENT_FUNDS_OR_NOT_FOUND" }
    END IF
    RETURN { status: 200, balance: res.balance }
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters implementation of the 5 one-round-trip SQL recipes
export function createPgSqlRecipes(db) {
  return {
    // 1. Create-if-not-exists (1 hit)
    async createUserIfNotExists(id, email) {
      const sql = `
        INSERT INTO users (id, email)
        VALUES ($1, LOWER($2))
        ON CONFLICT (LOWER(email)) DO NOTHING
        RETURNING id
      `;
      const row = await db.queryOne(sql, [id, email]);
      return row ? { created: true, id: row.id } : { created: false, id: null };
    },

    // 2. Guarded counter floor (1 hit)
    async debitWallet(walletId, amount) {
      if (!Number.isInteger(amount) || amount <= 0) {
        throw new RangeError('amount must be a positive integer');
      }
      const sql = `
        UPDATE wallets
        SET balance = balance - $2
        WHERE id = $1 AND balance >= $2
        RETURNING balance
      `;
      const row = await db.queryOne(sql, [walletId, amount]);
      return row ? { ok: true, balance: row.balance } : { ok: false, balance: null };
    },

    // 3. Optimistic lock CAS (1 hit)
    async updateDocCas(docId, expectedVersion, body) {
      const sql = `
        UPDATE docs
        SET body = $3, version = version + 1
        WHERE id = $1 AND version = $2
        RETURNING version
      `;
      const row = await db.queryOne(sql, [docId, expectedVersion, body]);
      return row ? { ok: true, version: row.version } : { ok: false, version: null };
    },

    // 4. Atomic one-time token consume (1 hit)
    async consumeToken(tokenHash) {
      const sql = `
        DELETE FROM tokens
        WHERE token_hash = $1 AND expires_at > CURRENT_TIMESTAMP
        RETURNING user_id
      `;
      const row = await db.queryOne(sql, [tokenHash]);
      return row ? { userId: row.user_id } : { userId: null };
    },

    // 5. Claim next job (PostgreSQL / MySQL 8.0+ style; Postgres RETURNING shown)
    async claimNextJob() {
      const sql = `
        WITH next_job AS (
          SELECT id
          FROM jobs
          WHERE status = 'PENDING' AND run_at <= CURRENT_TIMESTAMP
          ORDER BY run_at ASC
          LIMIT 1
          FOR UPDATE SKIP LOCKED
        )
        UPDATE jobs
        SET status = 'RUNNING', started_at = CURRENT_TIMESTAMP
        FROM next_job
        WHERE jobs.id = next_job.id
        RETURNING jobs.*
      `;
      return db.queryOne(sql, []);
    },
  };
}
```

### Step-by-Step Explanation
1. **`createUserIfNotExists`**: Uses a functional unique index on `LOWER(email)` and `ON CONFLICT (LOWER(email)) DO NOTHING RETURNING id`. If a concurrent signup already inserted that email, `RETURNING id` yields `null` without raising an unhandled unique-violation error or burning a transaction rollback.
2. **`debitWallet`**: Validates `amount > 0` in JS, then pushes `balance >= $2` directly into the `UPDATE ... WHERE` predicate. PostgreSQL acquires a row-level exclusive lock on the matching wallet row; if a concurrent transaction already reduced `balance`, Postgres re-evaluates the `WHERE` predicate against the newly committed row version and returns `0` rows if funds are now insufficient.
3. **`updateDocCas`**: Increments `version` atomically only when `version = $2` matches. A `null` return means either the document was deleted or another writer bumped `version` first, which maps cleanly to HTTP `409 Conflict`.
4. **`consumeToken`**: Combines verification (`expires_at > CURRENT_TIMESTAMP`) and invalidation (`DELETE`) in one statement. Only the winning request receives `user_id`; any concurrent replay receives `null`.
5. **`claimNextJob`**: `FOR UPDATE SKIP LOCKED` instructs workers to skip rows already locked by peer workers instead of blocking on a lock queue, enabling horizontal worker scaling in one round trip.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C1 as Client A
    participant C2 as Client B
    participant API as App Server
    participant DB as PostgreSQL (wallets)

    par Concurrent $80 Debits on $100 Wallet
        C1->>API: POST /debit ($80)
        C2->>API: POST /debit ($80)
    end
    API->>DB: Tx A: UPDATE wallets SET balance = balance - 80 WHERE id=1 AND balance >= 80 RETURNING balance
    API->>DB: Tx B: UPDATE wallets SET balance = balance - 80 WHERE id=1 AND balance >= 80 RETURNING balance
    Note over DB: Row lock serializes Tx B behind Tx A
    DB-->>API: Tx A returns { balance: 20 }
    Note over DB: Tx B re-evaluates WHERE against balance=20 (20 >= 80 is FALSE)
    DB-->>API: Tx B returns 0 rows (null)
    API-->>C1: 200 OK { balance: 20 }
    API-->>C2: 409 Conflict (Insufficient funds)
```

## 7. Data Model & Constraints Required
```sql
-- 1. Case-insensitive unique email index
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email TEXT NOT NULL
);
CREATE UNIQUE INDEX idx_users_email_lower ON users (LOWER(email));

-- 2. Wallet with non-negative invariant as defense-in-depth
CREATE TABLE wallets (
    id UUID PRIMARY KEY,
    balance BIGINT NOT NULL CHECK (balance >= 0)
);

-- 3. Optimistic-locked document
CREATE TABLE docs (
    id UUID PRIMARY KEY,
    body TEXT NOT NULL,
    version BIGINT NOT NULL DEFAULT 1
);

-- 4. One-time hashed tokens
CREATE TABLE tokens (
    token_hash TEXT PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    expires_at TIMESTAMPTZ NOT NULL
);

-- 5. Job queue table with partial index for fast SKIP LOCKED scans
CREATE TABLE jobs (
    id UUID PRIMARY KEY,
    status TEXT NOT NULL CHECK (status IN ('PENDING', 'RUNNING', 'DONE', 'FAILED')),
    run_at TIMESTAMPTZ NOT NULL,
    started_at TIMESTAMPTZ
);
CREATE INDEX idx_jobs_pending_run_at ON jobs (run_at) WHERE status = 'PENDING';
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`SELECT` then `UPDATE` on `balance = 100`):**
| Step | Request A (`-$80`) | Request B (`-$80`) | DB `balance` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT balance` -> `100` | — | `100` | A sees `100 >= 80` |
| 2 | — | `SELECT balance` -> `100` | `100` | B sees `100 >= 80` |
| 3 | `UPDATE SET balance = 20` | — | `20` | A succeeds |
| 4 | — | `UPDATE SET balance = 20` | `20` | **Lost update! $80 vanished** |

**Fixed (One-Round-Trip `UPDATE ... WHERE balance >= :amt RETURNING balance`):**
| Step | Request A (`-$80`) | Request B (`-$80`) | DB `balance` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acquires row lock, `100 >= 80` | Waits on row lock | `100` | A updates `balance = 20` |
| 2 | Commits, returns `20` | Lock released, re-reads `20` | `20` | A returns `200 OK` |
| 3 | — | `20 >= 80` is `FALSE` | `20` | B gets `0` rows -> `409` |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2+ (plus `BEGIN`/`COMMIT` = 4 round trips if wrapped in an explicit transaction).
- **Fixed round trips:** **1** (single auto-commit statement with `RETURNING`).
- **Locking / Isolation:** Row-level exclusive lock (`UPDATE`/`DELETE`) or unique index lock (`INSERT ... ON CONFLICT`). Safe under default `READ COMMITTED` in PostgreSQL/MySQL because `UPDATE`/`DELETE` re-evaluate the `WHERE` clause against the latest committed tuple after lock acquisition.
- **Observed verification:** SQLite `ON CONFLICT` supported since `3.24.0`; `RETURNING` supported since `3.35.0`; `SKIP LOCKED` is not supported in SQLite.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **0 rows returned ambiguity** | `UPDATE ... WHERE id = $1 AND version = $2` returns `0` rows for both "not found" and "version mismatch" | Follow up with a lightweight `SELECT version FROM docs WHERE id = $1` *only* on the `0`-row error path to return `404` vs `409`. |
| **Auto-increment ID burn in MySQL** | `INSERT IGNORE` or `ON DUPLICATE KEY UPDATE` allocates and discards an `AUTO_INCREMENT` value on conflict | Use `UUIDv7` generated in-app or monitor `BIGINT` headroom. |
| **Expired token never consumed** | `DELETE ... WHERE expires_at > CURRENT_TIMESTAMP` leaves expired rows in `tokens` | Schedule a periodic cleanup (`DELETE FROM tokens WHERE expires_at <= CURRENT_TIMESTAMP LIMIT 5000`). |
| **Stuck `RUNNING` job on worker crash** | Worker claims job via `SKIP LOCKED` and crashes before finishing | Add a `lease_expires_at` timestamp and a sweeper that resets expired `RUNNING` jobs to `PENDING`. |
| **Replica read lag** | Reading from a replica immediately after a one-hit write sees stale state | Use `RETURNING` from the primary write so the caller never needs a follow-up `SELECT`. |

## 11. Security & Privacy Notes
- **Token hashing:** Recipe 4 queries `token_hash = :h` (a `SHA-256` digest), never a raw secret token, so a DB dump or SQL log cannot be used to hijack sessions.
- **Uniform token failure:** Returning `null` for both "unknown token" and "expired token" prevents attackers from probing token existence.
- **Parameterized bindings:** Always bind `:amt`, `:email`, `:body`, and `:h` as prepared-statement parameters; never interpolate user input into SQL strings.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Full support for all 5 recipes including `ON CONFLICT ... DO NOTHING RETURNING` and `FOR UPDATE SKIP LOCKED` | Functional index `ON CONFLICT (LOWER(email))` requires matching the exact expression in the index definition. |
| **MySQL 8.0+** | `INSERT IGNORE` (or `ON DUPLICATE KEY UPDATE id = id`); `FOR UPDATE SKIP LOCKED` supported in 8.0+ | **No `RETURNING` on `UPDATE`/`DELETE`**; use `ROW_COUNT()` or `LAST_INSERT_ID()` / session variables, or `SELECT` after `UPDATE` inside a short transaction. `INSERT IGNORE` burns `AUTO_INCREMENT` IDs. |
| **SQLite** | `ON CONFLICT` since `3.24.0`; `RETURNING` since `3.35.0` | **No `SKIP LOCKED`**; single-writer lock (`BEGIN IMMEDIATE`) serializes concurrent writers, so worker polling should use a single dispatcher or `UPDATE ... WHERE id = (SELECT id ... LIMIT 1)`. |
| **MongoDB** | `findOneAndUpdate` / `findOneAndDelete` with filter predicate (`{ _id, balance: { $gte: amt } }`) | Single-document atomicity only; multi-document invariants require a multi-document transaction. |
| **DynamoDB** | `UpdateItem` / `DeleteItem` with `ConditionExpression` (`balance >= :amt`, `attribute_not_exists(pk)`) and `ReturnValues: 'ALL_NEW'` | Throws `ConditionalCheckFailedException` on guard failure instead of returning `0` rows. |
| **Redis** | Lua script (`EVALSHA`) combining `GET` + check + `DECRBY` / `DEL` | Single-threaded execution guarantees atomicity, but Redis is not a durable ACID source of truth for financial balances. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent signup | Fire 10 parallel `createUserIfNotExists` calls with `'Alice@example.com'` and `'alice@example.com'` | Exactly 1 returns `{ created: true }`; 9 return `{ created: false }` |
| Concurrent wallet debit | Wallet has `balance = 100`; fire 2 parallel `$80` debits | Exactly 1 succeeds (`balance = 20`); 1 fails (`ok: false`); DB `balance = 20` |
| CAS version conflict | Doc at `version = 3`; two writers submit `expectedVersion = 3` | First returns `version = 4`; second returns `{ ok: false }` |
| Token replay | Valid token; fire 2 parallel `consumeToken` calls | Exactly 1 returns `{ userId }`; second returns `{ userId: null }` |
| Worker contention | 5 workers call `claimNextJob` with 3 `PENDING` jobs | 3 workers each claim a distinct job; 2 receive `null` without blocking |

## 14. When NOT to Use It
- **Multi-table invariants:** When a single operation must debit a wallet *and* insert an order *and* write an outbox event, wrap those statements in one short explicit `BEGIN ... COMMIT` transaction.
- **Complex business-rule diagnostics:** If the UI needs 5 distinct validation messages (e.g., "account frozen", "daily limit exceeded", "insufficient balance"), a single `0`-row return requires either a `CASE` projection or a fallback `SELECT` on failure.

## 15. Related Patterns
- [Check-Then-Insert Anti-Pattern](../anti-patterns-and-decisions/00-check-then-insert.md)
- [Select-Then-Update Anti-Pattern](../anti-patterns-and-decisions/01-select-then-update.md)
- [PostgreSQL Patterns](../data-access/06-datastore-variants/00-postgresql-patterns.md)
- [MySQL Patterns](../data-access/06-datastore-variants/01-mysql-patterns.md)
- [SQLite Notes](../data-access/06-datastore-variants/02-sqlite-notes.md)

## 16. Interview Questions
<details>
<summary>1. Why is `UPDATE wallets SET balance = balance - $2 WHERE id = $1 AND balance >= $2` safe under PostgreSQL `READ COMMITTED` without `SELECT FOR UPDATE`?</summary>
Under PostgreSQL `READ COMMITTED`, if Transaction B tries to update a row currently locked by Transaction A, Transaction B blocks until A commits or rolls back. Once A commits, B re-fetches the latest committed row version and re-evaluates the `WHERE` predicate (`balance >= $2`). If A reduced the balance below `$2`, B's predicate evaluates to false and B updates `0` rows.
</details>

<details>
<summary>2. How do you emulate `DELETE ... RETURNING` or `UPDATE ... RETURNING` in MySQL 8.0?</summary>
MySQL does not support `RETURNING` on `UPDATE` or `DELETE` (only `INSERT ... RETURNING` in MariaDB, not MySQL 8.0). In MySQL 8.0, check `ROW_COUNT()` after a guarded `UPDATE`/`DELETE` (e.g., for token consumption, `DELETE FROM tokens WHERE token_hash = ? AND expires_at > NOW()` followed by `ROW_COUNT() = 1` inside a transaction where you `SELECT user_id ... FOR UPDATE` first, or use a session variable trick `UPDATE ... SET balance = (@new_bal := balance - ?) WHERE ...`).
</details>

<details>
<summary>3. Why does `FOR UPDATE SKIP LOCKED` outperform `FOR UPDATE` for job queues?</summary>
Plain `FOR UPDATE` causes all idle workers to block on the head-of-line job row until the winning worker commits, serializing throughput. `SKIP LOCKED` lets each worker immediately skip locked rows and claim the next available `PENDING` job in a single round trip.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Single-hit rate-limited seat reservation</summary>
Write a one-round-trip SQL statement to reserve `k` seats on an event (`events(id, capacity, reserved)`) only if `reserved + k <= capacity`, returning the remaining seats.

```sql
UPDATE events
SET reserved = reserved + $2
WHERE id = $1 AND reserved + $2 <= capacity
RETURNING (capacity - reserved) AS remaining_seats;
```
</details>

## 18. Summary
- Collapse `SELECT` + `INSERT`/`UPDATE`/`DELETE` into a single statement whenever the invariant lives in one table.
- Use `ON CONFLICT ... DO NOTHING RETURNING`, `WHERE balance >= :amt`, `WHERE version = :v`, `DELETE ... RETURNING`, and `FOR UPDATE SKIP LOCKED`.
- Always verify dialect support (`RETURNING` in SQLite 3.35+, no `RETURNING` on `UPDATE`/`DELETE` in MySQL 8.0, no `SKIP LOCKED` in SQLite).

## 19. Further Reading
- [PostgreSQL Documentation: INSERT ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL Documentation: SELECT FOR UPDATE SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [SQLite Documentation: RETURNING Clause](https://www.sqlite.org/lang_returning.html)

---

**Navigation:** [Previous: —](./README.md) | [Section Index](./README.md) | [Next: Idempotency Checklist](./01-idempotency-checklist.md)
