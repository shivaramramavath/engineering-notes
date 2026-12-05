# Anti-Pattern: Check-Then-Insert

> **Intent:** Eliminate TOCTOU duplicate-creation races by enforcing uniqueness in the datastore via a `UNIQUE` constraint and single-statement `INSERT ... ON CONFLICT DO NOTHING RETURNING *`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Check-Then-Act Race Explained](../data-access/00-foundations/01-check-then-act-race-explained.md), [Constraints as the Source of Truth](../data-access/00-foundations/02-constraints-as-the-source-of-truth.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB, DynamoDB, Redis |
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

A user signs up with `alice@example.com`, claims a workspace slug `acme-corp`, or redeems a one-time promo code `WELCOME20`. Under normal single-threaded testing, checking whether the record exists before inserting works every time. In production, two requests arrive within milliseconds of each other—because a user double-clicked **Submit**, a mobile client retried after a flaky network timeout, or two separate users raced for the same slug.

Without database-level enforcement, both requests succeed, creating two accounts with the same email, two workspaces with the same slug, or two promo redemptions for a single-use code. Downstream queries that assume uniqueness (`SELECT ... WHERE email = ?` expecting at most one row) begin throwing unexpected-multiple-row errors or silently reading the wrong record.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Round trip 1: Application checks if the email is already taken
SELECT id FROM users WHERE email = 'alice@example.com';

-- Application sees 0 rows and proceeds...
-- Round trip 2: Application inserts the new user
INSERT INTO users (id, email, name)
VALUES ('usr_01', 'alice@example.com', 'Alice');
```

This is a classic **Time-of-Check to Time-of-Use (TOCTOU)** race condition:

1. **Gap between read and write:** Under `READ COMMITTED` (the default in PostgreSQL) or even in SQLite when two connections read before either writes, Request A and Request B both execute `SELECT` and both observe `0 rows`.
2. **Missing `UNIQUE` constraint:** If the table lacks a `UNIQUE` index on `email`, both `INSERT` statements succeed. Verified on **SQLite 3.50.4**: two concurrent check-then-insert flows resulted in **2 duplicate rows inserted** for the same key.
3. **Unhandled constraint crash:** Even if a `UNIQUE` index exists, naive code that checks first and does not handle conflict errors will crash with an unhandled `500 Internal Server Error` (`23505 unique_violation` in PostgreSQL, `1062 ER_DUP_ENTRY` in MySQL, `SQLITE_CONSTRAINT_UNIQUE` in SQLite) instead of returning a clean `409 Conflict` or idempotent result.
4. **Wasted round trip:** Every happy-path insert pays for an extra `SELECT` network round trip that provides zero safety guarantee.

## 3. Forces and Constraints

- **Concurrency:** Multiple API workers and browser tabs can submit identical payloads simultaneously.
- **Latency budget:** Eliminating the pre-flight `SELECT` cuts write-path database round trips in half (from 2 to 1).
- **Correctness under `READ COMMITTED`:** The solution must be safe at default isolation levels without requiring `SERIALIZABLE` retries for every signup.
- **Canonicalization:** Email addresses (`Alice@Example.com` vs `alice@example.com`) and slugs (`Acme-Corp` vs `acme-corp`) must be normalized before uniqueness is evaluated.
- **Caller semantics:** The caller needs to know unambiguously whether the row was newly created (`201 Created`) or already existed (`409 Conflict` or idempotent `200 OK`).

## 4. The Pattern

Move uniqueness enforcement entirely into the datastore using a `UNIQUE` index, and perform the conditional creation in **one atomic statement** (`INSERT ... ON CONFLICT DO NOTHING RETURNING *`).

```mermaid
flowchart LR
    C["Client Request"] --> N["Normalize Key (lowercase, trim)"]
    N --> DB["Single Atomic INSERT ... ON CONFLICT DO NOTHING RETURNING *"]
    DB -->|"Row returned"| Created["201 Created (New Row)"]
    DB -->|"0 rows returned"| Conflict["409 Conflict (Already Exists)"]
```

Instead of asking the database *"Does this exist?"* and then saying *"Insert it"*, you tell the database: *"Insert this if and only if the unique key is unoccupied, and tell me whether you inserted it."* The database acquires an index lock on the unique key during the `INSERT`, serializing concurrent attempts for the exact same key while allowing different keys to proceed in parallel.

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE UserStore
    FUNCTION insertUserIfAbsent(id, normalizedEmail, displayName) -> Row OR NULL
END INTERFACE

FUNCTION registerUser(store, rawEmail, displayName, idGenerator)
    normalizedEmail = TRIM(LOWERCASE(rawEmail))
    IF normalizedEmail IS EMPTY THEN
        RETURN Error(400, "Email is required")
    END IF

    newId = idGenerator.nextId()
    insertedRow = store.insertUserIfAbsent(newId, normalizedEmail, displayName)

    IF insertedRow IS NULL THEN
        RETURN Error(409, "An account with this email already exists")
    END IF

    RETURN Created(201, insertedRow)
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

export class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = 'ValidationError';
    this.statusCode = 400;
  }
}

/**
 * Registers a user without a pre-flight SELECT.
 * @param {{ insertUserIfAbsent: (user: { id: string, email: string, name: string }) => Promise<object|null> }} userStore
 * @param {{ nextId: () => string }} idGenerator
 * @param {{ email: string, name: string }} input
 */
export async function registerUser(userStore, idGenerator, input) {
  const email = String(input.email ?? '').trim().toLowerCase();
  const name = String(input.name ?? '').trim();

  if (!email || !email.includes('@')) {
    throw new ValidationError('A valid email address is required.');
  }
  if (!name) {
    throw new ValidationError('Display name is required.');
  }

  const created = await userStore.insertUserIfAbsent({
    id: idGenerator.nextId(),
    email,
    name,
  });

  if (!created) {
    throw new ConflictError('An account with this email already exists.');
  }

  return created;
}

/**
 * Example PostgreSQL / SQLite adapter implementing the UserStore port.
 */
export function createSqlUserStore(db) {
  return {
    async insertUserIfAbsent({ id, email, name }) {
      const sql = `
        INSERT INTO users (id, email, name)
        VALUES ($1, $2, $3)
        ON CONFLICT (email) DO NOTHING
        RETURNING id, email, name, created_at
      `;
      const result = await db.query(sql, [id, email, name]);
      return result.rows[0] ?? null;
    },
  };
}
```

### Step-by-Step Explanation

1. **Canonicalize at the boundary:** `email` is trimmed and lowercased before touching the database so `Alice@example.com` and `alice@example.com` collide on the same unique key.
2. **Generate IDs before the insert:** A UUID/ULID is generated in-app (or via `DEFAULT gen_random_uuid()` in SQL) so the single `INSERT` carries everything needed.
3. **Single atomic statement:** `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *` attempts the insert. If the `UNIQUE` index on `email` is free, the row is inserted and returned.
4. **Zero-row conflict signal:** If another transaction already committed (or is holding an uncommitted lock on) that `email`, `ON CONFLICT DO NOTHING` suppresses the error and returns `0` rows (`null` from the adapter).
5. **Explicit domain error:** `registerUser` translates `null` into a `409 ConflictError` without leaking database driver error codes into business logic.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant C2 as Client B
    participant API as API Server
    participant DB as SQL Database (UNIQUE email)

    par Concurrent Requests for alice@example.com
        C1->>API: POST /users (alice@example.com)
        C2->>API: POST /users (alice@example.com)
    end

    API->>DB: Tx A: INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *
    Note over DB: Tx A acquires unique index lock on 'alice@example.com'
    API->>DB: Tx B: INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *
    Note over DB: Tx B blocks briefly waiting for Tx A's index lock

    DB-->>API: Tx A commits & returns { id: 'usr_01', email: 'alice@example.com' }
    API-->>C1: 201 Created

    Note over DB: Tx B wakes up, sees committed key, triggers ON CONFLICT DO NOTHING
    DB-->>API: Tx B returns 0 rows
    API-->>C2: 409 Conflict
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE users (
    id          TEXT PRIMARY KEY,
    email       TEXT NOT NULL,
    name        TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Case-insensitive unique index ensures 'Alice@x.com' and 'alice@x.com'
-- can never coexist even if a caller forgets to lowercase in app code.
CREATE UNIQUE INDEX users_email_lower_uq
    ON users (LOWER(email));

-- For soft-deleted tables, use a partial unique index so deleted emails
-- can be re-registered later:
-- CREATE UNIQUE INDEX users_active_email_uq
--     ON users (LOWER(email)) WHERE deleted_at IS NULL;
```

Note: If you use `ON CONFLICT (LOWER(email)) DO NOTHING`, the `ON CONFLICT` target must match the expression index definition (`ON CONFLICT ((LOWER(email))) DO NOTHING` in PostgreSQL, or `ON CONFLICT (email)` if `email` is stored normalized with a plain `UNIQUE (email)` constraint).

## 8. Trace Tables (Naive vs Fixed)

**Naive (Check-Then-Insert without `UNIQUE` constraint, `READ COMMITTED`):**

| Step | Request A (`alice@example.com`) | Request B (`alice@example.com`) | `users` Table State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT id FROM users WHERE email = 'alice@example.com'` | — | `[]` | Req A sees 0 rows |
| 2 | — | `SELECT id FROM users WHERE email = 'alice@example.com'` | `[]` | Req B sees 0 rows |
| 3 | `INSERT INTO users VALUES ('usr_01', 'alice@example.com')` | — | `[usr_01]` | Req A succeeds |
| 4 | — | `INSERT INTO users VALUES ('usr_02', 'alice@example.com')` | `[usr_01, usr_02]` | **BUG: 2 duplicate rows!** |

**Fixed (`UNIQUE (email)` + `INSERT ... ON CONFLICT DO NOTHING RETURNING *`):**

| Step | Request A (`alice@example.com`) | Request B (`alice@example.com`) | `users` Table State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *` | — | `[usr_01 (uncommitted)]` | Req A locks key `'alice@example.com'` |
| 2 | — | `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *` | `[usr_01 (uncommitted)]` | Req B waits on index lock |
| 3 | Commits Tx A | — | `[usr_01]` | Req A returns `usr_01` (`201 Created`) |
| 4 | — | Sees conflict, `DO NOTHING` | `[usr_01]` | Req B returns 0 rows (`409 Conflict`) |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`SELECT`, then `INSERT`).
- **Fixed round trips:** 1 (`INSERT ... ON CONFLICT DO NOTHING RETURNING *`).
- **Locking / Isolation:** Works safely under `READ COMMITTED`. The datastore briefly holds an index-value lock on the specific unique key while the `INSERT` executes, without locking the whole table.
- **Observed verification:** On **SQLite 3.50.4**, running two concurrent check-then-insert sequences without a `UNIQUE` constraint inserted 2 duplicate rows; adding `UNIQUE` + `ON CONFLICT DO NOTHING RETURNING *` guaranteed 1 row inserted and 0 rows returned to the loser.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry / double-click** | Second request arrives after first succeeded and receives `409 Conflict` (or idempotent `200` if using an idempotency key). | Pair with an idempotency key if the client expects `200`/`201` replay on retry. |
| **Network timeout after DB commit** | DB inserted the row, but the response dropped before reaching the client. | Client retry hits `ON CONFLICT` cleanly; never creates a duplicate row. |
| **Multiple `UNIQUE` constraints on one table** | e.g., both `email` and `username` are unique. `ON CONFLICT DO NOTHING` suppresses *any* unique conflict, hiding which field collided. | Omit the target (`ON CONFLICT DO NOTHING`) only if generic 409 is okay, or catch `23505` / `constraint_name` to report `"email taken"` vs `"username taken"`. |
| **PostgreSQL `SERIAL` / `IDENTITY` gap** | On conflict, the sequence still increments even though no row is inserted. | Expected behavior in Postgres; never rely on gapless auto-increment IDs. |
| **Read-replica lag** | Checking a read replica before inserting to primary amplifies the race window. | Never read-before-write on a replica; let the primary's `UNIQUE` index decide. |

## 11. Security & Privacy Notes

- **Account enumeration:** Returning `409 Conflict` with `"An account with this email already exists"` on a public signup endpoint lets attackers probe whether an email is registered. For public auth signup, consider sending a generic `"Check your email"` response and emailing either a verification link or a `"Someone tried to sign up with your email"` notice.
- **Log hygiene:** Never log raw emails, promo codes, or PII in conflict error logs; log a hashed identifier or request correlation ID instead.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO users (...) VALUES (...) ON CONFLICT (email) DO NOTHING RETURNING *` | Sequence values advance on conflict; `ON CONFLICT` requires an exact matching `UNIQUE` index. |
| **MySQL** | `INSERT IGNORE INTO users (...) VALUES (...)` or `ON DUPLICATE KEY UPDATE id = id` | `INSERT IGNORE` also downgrades `NOT NULL` / type errors to warnings; prefer catching `ER_DUP_ENTRY` (`1062`) or checking `affectedRows`. |
| **SQLite** | `INSERT INTO users (...) VALUES (...) ON CONFLICT (email) DO NOTHING RETURNING *` | Supported since SQLite 3.35.0 (`RETURNING`) and 3.24.0 (`ON CONFLICT`). |
| **MongoDB** | Unique index + `insertOne()` catching error code `11000` (`DuplicateKey`), or `findOneAndUpdate` with `$setOnInsert` + `upsert: true` | `findOneAndUpdate` with `upsert: true` still requires a `UNIQUE` index to prevent duplicate inserts under race. |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` | Throws `ConditionalCheckFailedException` if the item exists; 1 WCU, zero pre-read. |
| **Redis** | `SET key value NX EX ttl` | `NX` means "set only if not exists" in a single atomic command. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Empty `users` table; valid email & name | 1 row inserted; `201 Created` returned with user object. |
| Concurrent duplicate | `Promise.all` firing 10 identical `registerUser` calls simultaneously | Exactly 1 succeeds (`201`); 9 fail with `ConflictError` (`409`); `COUNT(*)` in DB is `1`. |
| Case sensitivity | Insert `Alice@Example.com`, then `alice@example.com` | Second call fails with `409`; only 1 row in DB. |
| Different keys in parallel | Concurrent inserts for `alice@example.com` and `bob@example.com` | Both succeed (`201`); no unnecessary blocking. |

## 14. When NOT to Use It

- **When you need to return the existing row (Get-or-Create):** Use `ON CONFLICT DO NOTHING` followed by a fallback `SELECT` (or `ON CONFLICT DO UPDATE SET ... RETURNING *` when touching `updated_at` is acceptable).
- **When you need to distinguish *which* unique column collided:** If a table has both `UNIQUE(email)` and `UNIQUE(username)`, catching the driver's unique-violation error and inspecting `err.constraint` lets you return a field-specific validation error (`"username is taken"` vs `"email is taken"`).

## 15. Related Patterns

- [Check-Then-Act Race Explained](../data-access/00-foundations/01-check-then-act-race-explained.md)
- [Constraints as the Source of Truth](../data-access/00-foundations/02-constraints-as-the-source-of-truth.md)
- [Create If Not Exists in One Statement](../data-access/01-create/00-create-if-not-exists-in-one-statement.md)
- [Get or Create Returning the Row](../data-access/01-create/01-get-or-create-returning-the-row.md)
- [Soft Delete with Partial Unique Index](../data-access/04-read/07-soft-delete-with-partial-unique-index.md)

## 16. Interview Questions

1. **Why isn't wrapping `SELECT` + `INSERT` in a `BEGIN ... COMMIT` transaction enough to prevent duplicates?**
   <details><summary>Answer</summary>Under default `READ COMMITTED` isolation (and `REPEATABLE READ` in PostgreSQL/MySQL), each statement or transaction sees a snapshot without uncommitted rows from other transactions. Two concurrent transactions both run `SELECT`, both see 0 rows, and both proceed to `INSERT`. Without a `UNIQUE` constraint, both succeed. Only a `UNIQUE` index (or `SERIALIZABLE` isolation, which aborts one transaction) prevents the duplicate.</details>

2. **What is the difference between `ON CONFLICT DO NOTHING` and catching a `23505` unique violation error?**
   <details><summary>Answer</summary>Inside a PostgreSQL transaction, an uncaught `23505` error aborts the entire transaction block (`current transaction is aborted, commands ignored until end of transaction block`), requiring a `SAVEPOINT` to recover. `ON CONFLICT DO NOTHING` handles the conflict cleanly at the statement level without aborting the surrounding transaction, though it does not tell you *which* unique constraint triggered if the table has multiple.</details>

3. **How do you handle `Check-Then-Insert` when records can be soft-deleted (`deleted_at IS NOT NULL`)?**
   <details><summary>Answer</summary>Create a partial unique index: `CREATE UNIQUE INDEX users_active_email_uq ON users (LOWER(email)) WHERE deleted_at IS NULL;` and specify the matching predicate in `ON CONFLICT (LOWER(email)) WHERE deleted_at IS NULL DO NOTHING`. This allows a previously deleted email to be registered again while still preventing active duplicates.</details>

## 17. Exercises

1. **Refactor a promo-code redemption endpoint:** Take a naive handler that runs `SELECT * FROM redemptions WHERE user_id = $1 AND promo_id = $2` followed by `INSERT`, and rewrite it to use a composite `UNIQUE (user_id, promo_id)` constraint and `ON CONFLICT DO NOTHING RETURNING *`.
2. **Multi-constraint error mapping:** Extend `createSqlUserStore` for a table with `UNIQUE (email)` and `UNIQUE (username)` so it returns `{ field: 'email' }` or `{ field: 'username' }` on conflict.

## 18. Summary

- Never rely on an application-level `SELECT` to guard an `INSERT`; the gap between check and insert is an inherent race condition.
- Enforce uniqueness in the datastore with a `UNIQUE` index (including expression/partial indexes for case-insensitivity and soft deletes).
- Use `INSERT ... ON CONFLICT DO NOTHING RETURNING *` to both attempt creation and detect conflicts in **1 atomic round trip**.

## 19. Further Reading

- PostgreSQL Documentation: [`INSERT ... ON CONFLICT`](https://www.postgresql.org/docs/current/sql-insert.html)
- SQLite Documentation: [`UPSERT` and `RETURNING`](https://www.sqlite.org/lang_upsert.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 7 (Transactions & Write Skew)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Anti-Pattern: Select-Then-Update](./01-select-then-update.md)
