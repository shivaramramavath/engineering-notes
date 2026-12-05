# Single-Statement Signup: Check and Create in One Database Hit

> **Intent:** Atomically enforce email uniqueness and create a user account in **one database round trip** without a check-then-insert race condition.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner → Intermediate |
| **Area** | Backend |
| **Prerequisites** | [02-register-and-login.md](./02-register-and-login.md), [Constraints as the Source of Truth](../../data-access/00-foundations/02-constraints-as-the-source-of-truth.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), MongoDB, DynamoDB |
| **Estimated Time** | 25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode](#5-pseudocode)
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
During user signup, two concurrent requests with the same email (a user double-clicking **Sign Up**, or a mobile retry) hit the API simultaneously. If the server runs `SELECT` to check whether the email exists and then `INSERT`s, both requests can pass the `SELECT` check before either inserts—producing either duplicate accounts or an unhandled unique-constraint crash (`500`).

## 2. The Naive Approach (and Why It Fails)
```pseudo
FUNCTION naiveSignup(userRepo, hasher, email, password)
    normalized = LOWERCASE(TRIM(email))
    existing = CALL userRepo.findByEmail(normalized)     // Round trip 1
    IF existing IS NOT NULL
        RETURN error(409, "Email already registered")
    END IF
    hash = CALL hasher.hash(password)
    RETURN CALL userRepo.insert(normalized, hash)        // Round trip 2 (RACE!)
END FUNCTION
```
Between `findByEmail` and `insert`, a concurrent request inserts the same email. Even inside a `READ COMMITTED` transaction (PostgreSQL's default), each statement sees a fresh snapshot and does **not** prevent a phantom insert unless a `UNIQUE` constraint or `SERIALIZABLE` isolation is used.

## 3. Forces and Constraints
- **Atomicity**: Uniqueness check and row creation must be indivisible.
- **Latency**: Hashing Argon2id already takes 100–500 ms; minimize DB round trips to **1**.
- **Anti-Enumeration**: Public signup endpoints may return a uniform `"Check your email"` response instead of leaking `409 Conflict` (see [06-constant-time-and-uniform-responses.md](./06-constant-time-and-uniform-responses.md)).

## 4. The Pattern
Let the database's `UNIQUE` index be the single source of truth. Hash the password first, then execute **one statement**: `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id, email`. If 1 row is returned, the user was created; if **0 rows** are returned, the email already existed.

```mermaid
flowchart LR
    Req["Signup Request"] --> Norm["Normalize email + Hash password"]
    Norm --> DB["1 SQL Statement:<br/>INSERT ... ON CONFLICT DO NOTHING RETURNING"]
    DB -->|"1 row returned"| Created["Created -> Send verification"]
    DB -->|"0 rows returned"| Conflict["Already existed -> Uniform response / 409"]
```

## 5. Pseudocode
```pseudo
INTERFACE UserRepository
    FUNCTION createIfNotExists(id, normalizedEmail, passwordHash) -> User OR NULL
END INTERFACE

INTERFACE PasswordHasher
    FUNCTION hash(plainPassword) -> String
END INTERFACE

INTERFACE IdGenerator
    FUNCTION nextId() -> String
END INTERFACE

FUNCTION signup(userRepo, hasher, idGen, email, password)
    normalized = LOWERCASE(TRIM(email))
    passwordHash = CALL hasher.hash(password)
    id = CALL idGen.nextId()

    createdUser = CALL userRepo.createIfNotExists(id, normalized, passwordHash)
    IF createdUser IS NULL
        // Handle silently (send "someone tried to register" email) or return uniform 202
        RETURN status(202, "If eligible, check your email for next steps.")
    END IF

    RETURN status(201, createdUser.id)
END FUNCTION
```

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant H as Hasher
    participant DB as Primary DB (UNIQUE email)

    C->>A: POST /signup (email, password)
    A->>H: hash(password)
    H-->>A: passwordHash
    A->>DB: INSERT ... ON CONFLICT (email) DO NOTHING RETURNING *
    alt New Email
        DB-->>A: 1 row (createdUser)
        A-->>C: 201 / 202 Uniform Response
    else Duplicate Email
        DB-->>A: 0 rows
        A-->>C: 202 Uniform Response (or 409 for private/admin APIs)
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Case-insensitive uniqueness guarantee at the engine level
CREATE UNIQUE INDEX uq_users_email_lower ON users (LOWER(email));
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`SELECT` then `INSERT`, no unique index):**
| Step | Request A (`a@x.com`) | Request B (`a@x.com`) | `users` Table | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` → empty | — | `[]` | A thinks email is free |
| 2 | — | `SELECT` → empty | `[]` | B thinks email is free |
| 3 | `INSERT` → OK | — | `[A]` | A creates account |
| 4 | — | `INSERT` → OK | `[A, B]` | **Duplicate account created!** |

**Fixed (`INSERT ... ON CONFLICT DO NOTHING RETURNING` with `UNIQUE` index):**
| Step | Request A (`a@x.com`) | Request B (`a@x.com`) | `users` Table | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT ... ON CONFLICT DO NOTHING RETURNING` | — | `[A]` (index lock acquired) | Returns `A` (1 row) |
| 2 | — | `INSERT ... ON CONFLICT DO NOTHING RETURNING` | `[A]` (waits on index, then conflicts) | Returns **0 rows** (`NULL`) |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2 (`SELECT` + `INSERT`).
- **Fixed round trips:** **1** (`INSERT ... ON CONFLICT DO NOTHING RETURNING`).
- **Locking & Isolation:** Works safely under default `READ COMMITTED` because the `UNIQUE` index enforces mutual exclusion on the conflicting key.
- **Observed verification (SQLite 3.50.4):** Reproducing the naive approach across two concurrent Python `sqlite3` connections produced `row_count_in_table = 2` (`ReqA` and `ReqB` both inserted). Running `INSERT INTO users_fixed (email) VALUES ('alice@example.com') ON CONFLICT(email) DO NOTHING RETURNING id, email` returned `(1, 'alice@example.com')` for the first connection and `None` (0 rows) for the conflicting second connection.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retries after timeout** | First request succeeded; retry hits conflict and gets 0 rows | Return uniform `202` or handle idempotency key |
| **Case/whitespace variance** (`Alice@X.com ` vs `alice@x.com`) | Treated as different strings if not normalized | Normalize in app AND enforce `UNIQUE (LOWER(email))` |
| **Wasted Argon2id CPU on duplicate signup** | Hashing runs before DB conflict check | Acceptable trade-off: keeps timing uniform (defeats timing enumeration) and avoids pre-auth DB probing |

## 11. Security & Privacy Notes
- Never log `password` or `passwordHash`.
- On public signup, prefer a uniform `202 Accepted` + email notification rather than `409 Conflict` to prevent account enumeration (see [01-enumeration-protection.md](../08-hardening/01-enumeration-protection.md)).

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id` | Returns 0 rows on conflict; PG 19+ adds `DO SELECT RETURNING` if existing row is needed |
| **MySQL** | `INSERT IGNORE INTO users ...` | `ROW_COUNT()` is `1` (created) or `0` (skipped); **burns `AUTO_INCREMENT` IDs** on conflict |
| **SQLite** | `INSERT ... ON CONFLICT(email) DO NOTHING RETURNING id` | `ON CONFLICT` since 3.24.0; `RETURNING` since 3.35.0 |
| **MongoDB** | `insertOne` or `findOneAndUpdate(..., { upsert: true })` | Catch `E11000` duplicate key error on unique index and handle/retry |
| **DynamoDB** | `PutItem` with `ConditionExpression: attribute_not_exists(PK)` | Throws `ConditionalCheckFailedException` if email key exists |
| **Redis** | `SET user:email:<norm> <id> NX` | Only for ephemeral/cache coordination; primary store still needs durable uniqueness |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Fresh signup | New normalized email | 1 row inserted and returned |
| Concurrent duplicate | Two parallel requests for same email | Exactly 1 row in DB; second gets 0 rows / conflict signal |
| Case sensitivity | `Alice@Example.com` then `alice@example.com` | Second conflicts on `LOWER(email)` unique index |

## 14. When NOT to Use It
- When you *always* need the existing user record back on conflict without a second query (use [Get-or-Create Returning the Row](../../data-access/01-create/02-get-or-create-returning-the-row.md) or PostgreSQL 19+ `ON CONFLICT DO SELECT`).

## 15. Related Patterns
- [Create-If-Not-Exists in One Statement](../../data-access/01-create/01-create-if-not-exists-in-one-statement.md)
- [Constant-Time & Uniform Responses](./06-constant-time-and-uniform-responses.md)

## 16. Interview Questions
<details>
<summary>1. Why does `INSERT ... ON CONFLICT DO NOTHING RETURNING *` return nothing when a row already exists?</summary>
Because `DO NOTHING` skips writing the conflicting row, and PostgreSQL/SQLite `RETURNING` only emits rows actually modified or inserted by the statement (PostgreSQL 19+ added `ON CONFLICT DO SELECT RETURNING` to return existing rows without a dummy update).
</details>

<details>
<summary>2. Why hash the password *before* checking the database?</summary>
Running Argon2id unconditionally keeps response latency nearly identical whether the email exists or not, preventing timing-based user enumeration.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add Idempotency-Key Support to Signup</summary>
```pseudo
// Combine Idempotency-Key check or rely on normalized email uniqueness + uniform 202 response
```
</details>

## 18. Summary
- Never `SELECT` then `INSERT` for user registration.
- Enforce `UNIQUE (LOWER(email))` in the database and perform `INSERT ... ON CONFLICT DO NOTHING RETURNING` in **1 DB round trip**.

## 19. Further Reading
- [PostgreSQL INSERT Documentation](https://www.postgresql.org/docs/current/sql-insert.html)
- [SQLite UPSERT](https://www.sqlite.org/lang_UPSERT.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Password Change & Reset](./03-password-change-and-reset.md) | [02 Passwords](./README.md) | [Login in One Query with Lockout Fields](./05-login-in-one-query-with-lockout-fields.md) |
