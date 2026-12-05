# Register and Login

> **Intent:** The two endpoints that start every account's life. This note builds them on the architecture so far: Argon2id hashes in MongoDB, a Redis session per login, a refresh cookie, and an

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner → Intermediate |
| **Area** | Backend |
| **Prerequisites** | [00-hashing-argon2id.md](./00-hashing-argon2id.md), [01-password-policy](./01-password-policy.md) |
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
In production systems, **Register and Login** addresses a common failure mode where concurrent requests, retries, or uncoordinated layers create race conditions, duplicate side effects, extra database round trips, or security leaks.

### Key Domain Context
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Check-then-insert races under concurrent requests (2 round trips)
export async function signupNaive(db, hasher, email, password) {
  const norm = email.trim().toLowerCase();
  const existing = await db.query('SELECT id FROM users WHERE LOWER(email) = $1', [norm]);
  if (existing.rows.length > 0) return { status: 409 };
  const hash = await hasher.hash(password);
  const created = await db.query('INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id', [norm, hash]);
  return { status: 201, id: created.rows[0].id };
}
```
**Why the naive approach breaks:**
- **Check-then-act / Read-modify-write race:** Under concurrent requests (even inside `READ COMMITTED`), two callers observe the same pre-condition before either writes.
- **Extra round trips & lock hold time:** Splitting validation and mutation across multiple network calls increases tail latency and pool pressure.
- **Unsafe retries:** Without idempotency or conditional guards, transient network retries duplicate effects.

## 3. Forces and Constraints
- **Atomicity & Invariants:** State checks and mutations must execute indivisibly at the datastore boundary.
- **Latency Budget:** Minimize synchronous primary-DB round trips; offload non-urgent updates (analytics, `last_seen`, fan-out) to Redis or a background queue.
- **Portability:** Domain services depend on clean port interfaces so storage/transport adapters can be swapped or tested cleanly.

## 4. The Pattern
Push the invariant into the datastore constraint or single-statement condition (`ON CONFLICT`, `WHERE version = :v`, `DELETE ... RETURNING`, or atomic Redis/client state-machine guard), and wrap external dependencies behind explicit interfaces.

```mermaid
flowchart LR
    Client["Client / Caller"] --> API["Validated Boundary / Service"]
    API -->|"1 Atomic Hit"| Store["Primary Store (Constraints / CAS)"]
    API -.->|"Non-Urgent / Async"| Queue["Redis / Outbox Queue"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// controllers/auth.controller.js
FUNCTION register(req, res) {
  const { email, password } = registerSchema.parse(req.body);

  if (CALL isBreached(password)) {
    return res.status(400).json({ message: "That password has appeared in a data breach. Choose another." });
  }

  const passwordHash = CALL Hasher.hash(password, hashOptions);

  try {
    const user = CALL User.create({ email, passwordHash });
    CALL sendVerificationEmail(user); // see 03-tokens/08-email-verification-tokens.md
  } catch (err) {
    if (err.code !== 11000) throw err; // 11000 = duplicate key (email exists)
    // swallow: do not reveal that the account already exists
  }

  res.status(201).json({
    message: "If this email can be registered, a verification link has been sent.",
  });
}
```

### JavaScript Implementation & Explanation
```js
// ✅ FIXED: One-database-hit signup with Argon2id before TX + uniform anti-enumeration response
export async function signup(userRepo, hasher, outbox, idGen, email, password) {
  const normalizedEmail = email.trim().toLowerCase();
  // Hash BEFORE opening any DB transaction (keeps TX < 5ms and equalizes timing)
  const passwordHash = await hasher.hash(password);
  const userId = idGen.nextId();

  const created = await userRepo.createIfNotExists({
    id: userId,
    email: normalizedEmail,
    passwordHash,
  });

  if (!created) {
    // Conflict: DO NOTHING returned 0 rows. Enqueue notice asynchronously; return uniform 202.
    await outbox.enqueue('auth.duplicate_signup_notice', { email: normalizedEmail });
    return { status: 202, message: 'If eligible, check your email for next steps.' };
  }

  await outbox.enqueue('auth.verify_email', { userId: created.id, email: normalizedEmail });
  return { status: 202, message: 'If eligible, check your email for next steps.' };
}
```

**Explanation:**
1. **Hash outside the DB transaction:** Argon2id takes 100–500 ms; running it before acquiring a DB connection prevents pool starvation.
2. **Single atomic DB hit:** `userRepo.createIfNotExists` executes `INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING RETURNING id`. One row means created; zero rows means conflict.
3. **Anti-enumeration:** Both paths enqueue mail asynchronously and return `202 Accepted` with identical wording.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API / Service
    participant S as Primary Store
    participant Q as Redis / Queue

    C->>A: Request (with Idempotency-Key / version if mutating)
    A->>S: Single atomic check + mutation (RETURNING)
    S-->>A: Row / Conflict (0 rows)
    opt Async side effects or non-urgent writes
        A->>Q: Enqueue / Buffer delta
    end
    A-->>C: Authoritative HTTP Status & Payload
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    email TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE UNIQUE INDEX uq_users_email_lower ON users (LOWER(email));

-- One-hit create-if-not-exists:
INSERT INTO users (id, email, password_hash)
VALUES ($1, LOWER($2), $3)
ON CONFLICT (LOWER(email)) DO NOTHING
RETURNING id, email;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Race / Extra Round Trips):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reads initial state | — | `initial` | A passes check |
| 2 | — | Reads initial state | `initial` | B also passes stale check |
| 3 | Writes update/insert | Writes update/insert | `corrupted / duplicate` | **Race condition or lost update!** |

**Fixed (Atomic / One-Hit):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Executes atomic statement | — | `updated (lock/index)` | A succeeds (1 row returned) |
| 2 | — | Executes atomic statement | `updated` | B sees post-A state (0 rows / `409` / replay) |

## 9. Round Trips, Locks & Consistency Level
- **Round trips & locking:** Naive: 2 DB round trips + race. Fixed: **1 DB round trip** (observed on SQLite 3.50.4: naive 2-connection race produced 2 duplicate rows; `ON CONFLICT DO NOTHING RETURNING` returned `(1, email)` then `None`).
- **Verification note:** Naive: 2 DB round trips + race. Fixed: **1 DB round trip** (observed on SQLite 3.50.4: naive 2-connection race produced 2 duplicate rows; `ON CONFLICT DO NOTHING RETURNING` returned `(1, email)` then `None`).
- **Isolation level:** Safe under PostgreSQL default `READ COMMITTED` because mutual exclusion is enforced by unique indexes, row locks, or conditional `WHERE` predicates.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry / duplicate** | Same request arrives twice after dropped `200 OK` | Use `Idempotency-Key` / `inbox` table / natural unique key |
| **Network timeout** | Client unsure if mutation committed | Retry only idempotent/keyed operations with exponential backoff + jitter |
| **Partial failure** | Primary DB commits, downstream notification fails | Persist outbound event in `outbox` table in the same ACID transaction |
| **Clock skew** | Wall-clock `now()` differs across nodes | Use monotonic counters/versions (`version + 1`, `fencing_token`) for ordering |
| **Replica lag** | Immediate read after write hits stale replica | Return `RETURNING *` directly or pin recent writers to primary briefly |

## 11. Security & Privacy Notes
- Derive `userId` and `tenantId` strictly from verified session/token context, never from unverified client payloads.
- Never log raw passwords, tokens, API keys, or unredacted PII; return RFC 9457 Problem Details without internal SQL stack traces.
- Use constant-time comparisons and uniform error responses on public auth endpoints to prevent enumeration.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ON CONFLICT ... DO NOTHING / DO UPDATE RETURNING *`; `SKIP LOCKED` | `DO NOTHING` returns 0 rows on conflict (PG 19+ adds `DO SELECT RETURNING`) |
| **MySQL** | `INSERT IGNORE` / `ON DUPLICATE KEY UPDATE`; `SKIP LOCKED` (8.0+) | `ON DUPLICATE KEY` reports `ROW_COUNT()` `1` (insert) vs `2` (update) and burns auto-inc IDs |
| **SQLite** | `ON CONFLICT` (3.24+) + `RETURNING` (3.35+) | Single-writer lock; use `BEGIN IMMEDIATE` for multi-statement write TXs; no `SKIP LOCKED` |
| **MongoDB** | `findOneAndUpdate(..., { upsert: true })` | Enforce unique index and catch `E11000` in a bounded retry loop |
| **DynamoDB** | `ConditionExpression` / `TransactWriteItems` | Throws `ConditionalCheckFailedException` on mismatch |
| **Redis** | `SET NX PX`, `GETDEL` (6.2+), atomic Lua / Functions | In-memory; pair locks with fencing tokens for strict storage correctness |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Happy path** | Valid input and constraints satisfied | Succeeds in minimal round trips with expected state |
| **Concurrent duplicate** | 2+ parallel requests with identical key/target | Exactly 1 mutates; others see `0 rows` / `409` / cached replay |
| **Timeout & retry** | Simulate dropped response and client retry | Final state identical to single execution; zero duplicate side effects |

## 14. When NOT to Use It
- Avoid adding distributed locks, Sagas, or complex caching when a single indexed SQL statement or simple `WHERE` guard solves the problem cleanly.
- Do not defer financial, inventory, or security-critical writes to Redis write-behind.

## 15. Related Patterns
- [Data Access: One-DB-Hit Patterns](../../data-access/README.md)
- [Consistency & Concurrency](../../consistency-and-concurrency/README.md)
- [SOLID & Design Principles](../../../08-solid-design-patterns/README.md)

## 16. Interview Questions
<details>
<summary>1. Why does the naive check-then-act approach fail even inside a default PostgreSQL transaction?</summary>
Under PostgreSQL's default `READ COMMITTED` isolation level, each statement gets a fresh snapshot, so two concurrent transactions can both `SELECT` empty state before either commits an `INSERT` or `UPDATE`. A unique index, row lock, or single-statement conditional write is required.
</details>

<details>
<summary>2. How do you balance low endpoint latency with durable downstream side effects?</summary>
Keep only core invariant checks and primary writes (plus an `outbox` row) inside the synchronous ACID transaction; defer emails, webhooks, and non-urgent `last_seen`/counter updates to Redis or background workers.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Trace and Implement Concurrent Safety for Register and Login</summary>
```pseudo
// 1. Define the narrowest interface port needed for Register and Login
// 2. Replace any SELECT-then-write with a single atomic statement or CAS
// 3. Verify what happens when Request A and Request B execute concurrently
```
```js
// Practice starter: wrap the repository call with an explicit conflict/idempotency check
export async function exerciseSolution(port, input) {
  return port.executeAtomically(input);
}
```
</details>

## 18. Summary
- **Register and Login:** The two endpoints that start every account's life. This note builds them on the architecture so far: Argon2id hashes in MongoDB, a Redis session per login, a refresh cookie, and an
- Prefer **one-database-hit** atomic operations backed by real constraints over multi-round-trip application checks.
- Separate synchronous invariants from asynchronous side effects, and pair frontend retries/optimistic UI with explicit server contracts.

## 19. Further Reading
- [PostgreSQL Documentation — INSERT & Concurrency](https://www.postgresql.org/docs/current/sql-insert.html)
- [SQLite UPSERT & RETURNING](https://www.sqlite.org/lang_UPSERT.html)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [01-password-policy](./01-password-policy.md) | [Module README](./README.md) | [03-password-change-and-reset](./03-password-change-and-reset.md) |
