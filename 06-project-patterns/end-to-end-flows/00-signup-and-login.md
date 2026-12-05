# End-to-End Flow 00: Signup and Login

> **Intent:** Provision a new user in 1 database hit with zero email-enumeration leaks, and authenticate returning users with 1 `SELECT` plus Redis write-behind `last_seen` tracking.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Primary DB, Redis, Queue) |
| **Prerequisites** | [Single-Statement Signup](../auth/02-passwords/04-single-statement-signup-check-and-create.md), [Login in One Query](../auth/02-passwords/05-login-in-one-query-with-lockout-fields.md), [Constant-Time & Uniform Responses](../auth/02-passwords/06-constant-time-and-uniform-responses.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis, Message Queue |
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

User registration and login are the front door of almost every web application, yet naive implementations suffer from three classic production failures:

1. **Duplicate-account race conditions:** Two rapid `POST /signup` requests (e.g., double-click or retry) both pass a `SELECT EXISTS` check and collide on `INSERT`, crashing with an unhandled `500` unique-constraint error.
2. **Account enumeration leaks:** Returning `409 Email already exists` on signup or `404 User not found` vs `401 Wrong password` on login (or skipping Argon2id when the email does not exist, creating a 100ms timing side channel) lets attackers harvest registered emails.
3. **Write amplification on every login:** Running `UPDATE users SET last_seen_at = NOW()` synchronously on the primary database during every login creates unnecessary row locks, WAL churn, and replication lag under login spikes.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: 3+ round trips, race condition on signup, timing leak on login, synchronous DB write on login
async function naiveSignup(db, email, password) {
  const existing = await db.query('SELECT id FROM users WHERE email = $1', [email]);
  if (existing.rows.length > 0) {
    return { status: 409, error: 'Email already registered' }; // Enumeration leak!
  }
  const hash = await argon2.hash(password);
  const inserted = await db.query(
    'INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id',
    [email, hash]
  );
  await sendVerificationEmailSync(email); // Blocks HTTP response on SMTP!
  return { status: 201, userId: inserted.rows[0].id };
}
```

**Why this fails:**
- **Check-then-insert race:** Concurrent requests for `alice@example.com` both observe `existing.rows.length === 0`, then one fails with `23505 unique_violation`.
- **Enumeration:** Both the `409` status code and the latency difference (no Argon2id hash when email exists) reveal whether `alice@example.com` has an account.
- **Synchronous SMTP:** Sending email inline adds 300–2,000 ms to `POST /signup` and fails the request if the mail provider hiccups.
- **Naive login:** Doing `SELECT` without `failed_attempts`/`locked_until`, skipping Argon2id when `user == null`, and running `UPDATE users SET last_seen_at = NOW()` synchronously wastes DB write capacity.

---

## 3. Forces and Constraints

- **CPU-heavy hashing vs DB connections:** Argon2id takes ~50–150 ms of CPU time. Never compute it inside an open database transaction, or you will exhaust the DB connection pool under load.
- **Uniform external responses:** External callers must see the same HTTP status (`202 Accepted` on signup, `401 Unauthorized` on failed login) and roughly constant latency regardless of whether the email exists.
- **Write-behind tolerance:** `last_seen_at` can tolerate a few seconds of lag or minor loss on Redis restart; session creation and lockout increments cannot.
- **Concurrency:** Multiple parallel login attempts with wrong passwords must not lose increments to `failed_attempts`.

---

## 4. The Pattern

Split CPU work, primary DB writes, and non-urgent telemetry across clear boundaries:

1. **Signup (1 DB hit):** Normalize email (`trim().toLowerCase()`), compute Argon2id hash **before** touching the DB, then run `INSERT INTO users (...) VALUES (...) ON CONFLICT (email) DO NOTHING RETURNING id`. If a row is returned, enqueue a verification email; if `0` rows are returned (conflict), enqueue a "someone tried to sign up with your email" security notice (or no-op) and still return `202 Accepted`.
2. **Login (1 DB `SELECT`, 0 synchronous DB writes on success):** Fetch `id, password_hash, failed_attempts, locked_until, email_verified_at` in one `SELECT`. If no user is found, run Argon2id against a dummy hash so response timing stays constant. On success, store the session in Redis and buffer `last_seen` in a Redis hash (`HSET last_seen <userId> <ts>`) for a background worker to batch-flush to the DB. On failure, atomically increment `failed_attempts` in the DB (`failed_attempts = failed_attempts + 1`).

```mermaid
flowchart LR
    B[Browser] -->|POST /signup| API
    API -->|1. Normalize + Argon2id| API
    API -->|2. INSERT ON CONFLICT DO NOTHING| DB[(Primary DB)]
    API -->|3. Enqueue email| Q[Queue]
    API -->|4. 202 Uniform Response| B

    B -->|POST /login| API
    API -->|1. SELECT auth fields| DB
    API -->|2. Argon2id verify or dummy| API
    API -->|3a. Success: SET session + HSET last_seen| R[(Redis)]
    API -->|3b. Failure: Atomic failed_attempts + 1| DB
    API -->|4. 200 HttpOnly Cookie or 401| B
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE UserRepo
    insertIfAbsent(email, passwordHash) -> UserId | NULL
    findAuthRecord(email) -> AuthRecord | NULL
    recordFailedAttempt(userId, now, maxAttempts, lockDuration) -> VOID
    resetFailedAttempts(userId) -> VOID
END INTERFACE

INTERFACE Hasher
    hash(password) -> String
    verify(hash, password) -> Boolean
END INTERFACE

INTERFACE SessionStore
    createSession(userId, meta) -> SessionId
    bufferLastSeen(userId, timestamp) -> VOID
END INTERFACE

INTERFACE MailQueue
    enqueue(jobType, payload) -> VOID
END INTERFACE

FUNCTION signup(repo, hasher, queue, rawEmail, password)
    email = LOWER(TRIM(rawEmail))
    passwordHash = CALL hasher.hash(password) // CPU work outside DB TX

    userId = CALL repo.insertIfAbsent(email, passwordHash)
    IF userId != NULL
        ENQUEUE queue.enqueue("email.verify", { userId: userId, email: email })
    ELSE
        ENQUEUE queue.enqueue("email.already_registered_notice", { email: email })
    END IF

    RETURN { status: 202, message: "Check your email to continue." }
END FUNCTION

FUNCTION login(repo, hasher, sessions, clock, rawEmail, password, dummyHash)
    email = LOWER(TRIM(rawEmail))
    now = CALL clock.now()
    record = CALL repo.findAuthRecord(email)

    IF record == NULL
        CALL hasher.verify(dummyHash, password) // Constant-time path
        RETURN { status: 401, error: "Invalid credentials" }
    END IF

    IF record.lockedUntil != NULL AND record.lockedUntil > now
        CALL hasher.verify(dummyHash, password)
        RETURN { status: 401, error: "Invalid credentials" }
    END IF

    valid = CALL hasher.verify(record.passwordHash, password)
    IF NOT valid
        CALL repo.recordFailedAttempt(record.id, now, 5, 900)
        RETURN { status: 401, error: "Invalid credentials" }
    END IF

    IF record.failedAttempts > 0
        CALL repo.resetFailedAttempts(record.id)
    END IF

    sid = CALL sessions.createSession(record.id, { createdAt: now })
    CALL sessions.bufferLastSeen(record.id, now)
    RETURN { status: 200, sessionId: sid }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export function normalizeEmail(rawEmail) {
  if (typeof rawEmail !== 'string') throw new TypeError('Email must be a string');
  return rawEmail.trim().toLowerCase();
}

export async function signup({ userRepo, hasher, mailQueue }, { email: rawEmail, password }) {
  const email = normalizeEmail(rawEmail);
  // Compute Argon2id hash before acquiring a DB connection.
  const passwordHash = await hasher.hash(password);

  const inserted = await userRepo.insertIfAbsent({ email, passwordHash });

  if (inserted) {
    await mailQueue.enqueue('email.verify', { userId: inserted.id, email });
  } else {
    // Uniform flow: notify existing owner without revealing existence to caller.
    await mailQueue.enqueue('email.already_registered_notice', { email });
  }

  return {
    status: 202,
    body: { message: 'If this email can be registered, we have sent next steps.' },
  };
}

export async function login(
  { userRepo, hasher, sessionStore, clock, dummyHash },
  { email: rawEmail, password, userAgent, ip }
) {
  const email = normalizeEmail(rawEmail);
  const now = clock.now();
  const record = await userRepo.findAuthRecord(email);

  const isLocked = Boolean(record?.lockedUntil && record.lockedUntil > now);
  const targetHash = record && !isLocked ? record.passwordHash : dummyHash;

  // Always execute Argon2id verification to equalize response timing.
  const passwordValid = await hasher.verify(targetHash, password);

  if (!record || isLocked || !passwordValid) {
    if (record && !isLocked && !passwordValid) {
      await userRepo.recordFailedAttempt(record.id, now, {
        maxAttempts: 5,
        lockSeconds: 900,
      });
    }
    return { status: 401, body: { error: 'Invalid email or password' } };
  }

  if (record.failedAttempts > 0) {
    await userRepo.resetFailedAttempts(record.id);
  }

  const session = await sessionStore.createSession({
    userId: record.id,
    createdAt: now,
    userAgent,
    ip,
  });

  // Non-urgent write-behind: buffered in Redis, flushed in batches to Primary DB.
  await sessionStore.bufferLastSeen(record.id, now);

  return {
    status: 200,
    sessionId: session.id,
    body: { userId: record.id, emailVerified: Boolean(record.emailVerifiedAt) },
  };
}
```

### Step-by-Step Explanation
1. **`normalizeEmail`:** Trims whitespace and lowercases the address so `Alice@Example.com` and `alice@example.com` map to the same canonical key.
2. **Hash outside DB:** `hasher.hash(password)` runs before `userRepo.insertIfAbsent`, keeping DB connections free during the ~100 ms Argon2id computation.
3. **One-hit signup:** `insertIfAbsent` executes `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id`, eliminating the check-then-insert race in a single round trip.
4. **Uniform `202` response:** Regardless of whether `inserted` is truthy or `null`, the API returns `202 Accepted` with an identical message body.
5. **Constant-time login path:** When `record` is missing or locked, `hasher.verify(dummyHash, password)` still runs so an attacker cannot distinguish "unknown email" from "wrong password" by measuring response time.
6. **Zero DB writes on clean login:** When `failedAttempts === 0`, login performs **only 1 DB `SELECT`**; the session and `last_seen` timestamp are written to Redis.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Primary DB
    participant R as Redis
    participant Q as Queue

    B->>A: POST /signup (email, password)
    A->>A: Normalize email + Argon2id hash
    A->>D: INSERT users ... ON CONFLICT DO NOTHING RETURNING id
    D-->>A: id (or 0 rows)
    A->>Q: ENQUEUE verify or notice email
    A-->>B: 202 Accepted (uniform response)

    B->>A: POST /login (email, password)
    A->>D: SELECT id, password_hash, failed_attempts, locked_until
    D-->>A: AuthRecord (or null)
    A->>A: Argon2id verify (or dummyHash)
    alt Valid credentials
        A->>R: SET session:<sid> + HSET last_seen <uid> <ts>
        A-->>B: 200 OK (Set-Cookie: sid; HttpOnly; Secure; SameSite=Lax)
    else Invalid or locked
        A->>D: UPDATE users SET failed_attempts = failed_attempts + 1 ...
        A-->>B: 401 Unauthorized
    end
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE users (
    id                BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email             TEXT NOT NULL,
    password_hash     TEXT NOT NULL,
    email_verified_at TIMESTAMPTZ NULL,
    failed_attempts   INTEGER NOT NULL DEFAULT 0,
    locked_until      TIMESTAMPTZ NULL,
    last_seen_at      TIMESTAMPTZ NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Enforces uniqueness atomically for ON CONFLICT (email) DO NOTHING
CREATE UNIQUE INDEX ux_users_email_lower ON users (LOWER(email));
```

```sql
-- 1-hit signup
INSERT INTO users (email, password_hash)
VALUES ($1, $2)
ON CONFLICT (LOWER(email)) DO NOTHING
RETURNING id;

-- 1-hit atomic lockout increment on failed login
UPDATE users
SET failed_attempts = failed_attempts + 1,
    locked_until = CASE
        WHEN failed_attempts + 1 >= 5 THEN NOW() + INTERVAL '15 minutes'
        ELSE locked_until
    END
WHERE id = $1
  AND (locked_until IS NULL OR locked_until <= NOW());
```

```redis
-- Session creation & write-behind last_seen
SET session:<sid> "{\"userId\":42,\"createdAt\":1733400000}" EX 604800
SADD user:sessions:42 <sid>
HSET last_seen 42 1733400000
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (Concurrent Double-Submit Signup for `alice@example.com`):**

| Step | Request A | Request B | DB State (`users`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT id WHERE email='alice@...'` -> 0 rows | — | `[]` | A proceeds |
| 2 | — | `SELECT id WHERE email='alice@...'` -> 0 rows | `[]` | B proceeds |
| 3 | `INSERT` (`alice@...`) | — | `[1: alice@...]` | A returns `201` |
| 4 | — | `INSERT` (`alice@...`) | `[1: alice@...]` | **B crashes with `23505` (`500`)** |

**Fixed (One-Hit `ON CONFLICT DO NOTHING` Signup):**

| Step | Request A | Request B | DB State (`users`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Argon2id hash (outside DB) | Argon2id hash (outside DB) | `[]` | No locks held |
| 2 | `INSERT ... ON CONFLICT DO NOTHING RETURNING id` | — | `[1: alice@...]` | Returns `id = 1`; enqueues `email.verify`; returns `202` |
| 3 | — | `INSERT ... ON CONFLICT DO NOTHING RETURNING id` | `[1: alice@...]` | Returns `0 rows`; enqueues notice; returns **`202` uniform** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 DB round trips + 1 blocking SMTP call on signup; 2 DB round trips (`SELECT` + `UPDATE last_seen_at`) on login.
- **Fixed round trips:** **1 DB round trip** on signup (+1 async queue push); **1 DB round trip** on clean login (+1 Redis pipeline for session + `last_seen`).
- **Locking / Isolation:** Unique index lock on `ux_users_email_lower` held only for the single `INSERT` statement under `READ COMMITTED`. Lockout increment uses an atomic row-level `UPDATE` expression (`failed_attempts + 1`), preventing lost updates.
- **Consistency trade-off:** `last_seen_at` buffered in Redis `HSET last_seen` has eventual consistency (flushed every 10–30 seconds by a cron/worker); losing a few seconds of `last_seen` on Redis crash is acceptable.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client double-clicks Signup** | Two parallel `POST /signup` requests arrive | `ON CONFLICT DO NOTHING` ensures 1 row created; both get `202` |
| **Mail queue / Outbox unavailable** | User row exists in DB, but verification email not sent | Write verification job to an Outbox table in the same DB TX if delivery is strict, or let user request "Resend verification" |
| **Account already locked** | Attacker keeps sending `POST /login` | `isLocked` short-circuits DB update, runs `dummyHash`, returns `401` |
| **Redis down during login** | `sessionStore.createSession` fails | Fail closed (`503 Service Unavailable`)—never issue unstored or unsigned sessions |
| **Case/whitespace variations** | `Alice@Example.com ` vs `alice@example.com` | `normalizeEmail` + `UNIQUE INDEX (LOWER(email))` |

---

## 11. Security & Privacy Notes

- **Password hashing:** Use Argon2id (`memoryCost >= 19 MiB`, `timeCost >= 2`, `parallelism = 1` per OWASP). Never log raw passwords or password hashes.
- **Enumeration defence:** Return `202` for both new and duplicate signups, and `401` for unknown email, locked account, and wrong password. Equalize timing with `dummyHash`.
- **Cookie flags:** Set session cookies with `HttpOnly; Secure; SameSite=Lax; Path=/` so JavaScript cannot read them via XSS.
- **Rate limiting:** Apply IP + email-bucket rate limits at the edge/API gateway before Argon2id hashing to prevent CPU-exhaustion DoS.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (LOWER(email)) DO NOTHING RETURNING id` | Supports expression indexes directly |
| **MySQL** | `INSERT IGNORE INTO users ...` + check `affectedRows === 1`, or store `email_normalized` column with `UNIQUE` | `INSERT IGNORE` also suppresses other warnings (e.g. truncation); prefer `ON DUPLICATE KEY UPDATE id = id` + `affectedRows` check |
| **SQLite** | `INSERT INTO users ... ON CONFLICT(email) DO NOTHING RETURNING id` (SQLite 3.35+) | Store normalized lowercase email; `NOCASE` collation only covers ASCII |
| **MongoDB** | `updateOne({ email }, { $setOnInsert: doc }, { upsert: true })` | Check `upsertedCount === 1` to know if user was newly created |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(email)"` | Catch `ConditionalCheckFailedException` and still return `202` |
| **Redis** | `SET session:<sid> <json> EX <ttl>` + `HSET last_seen <uid> <ts>` | `last_seen` is write-behind; persist sessions with AOF if durability is required |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy-path signup | Fresh email, valid password | `202 Accepted`, 1 row in `users`, `email.verify` enqueued |
| Concurrent duplicate signup | 5 parallel `POST /signup` for same email | All 5 return `202`, exactly 1 row in `users`, 1 `email.verify` job |
| Unknown email login | Non-existent email | `401 Unauthorized`, Argon2id dummy verification executed (timing matches real user) |
| Brute-force lockout | 5 consecutive wrong passwords | 5th failure sets `locked_until`; 6th attempt with **correct** password still returns `401` |
| Clean login | Valid credentials, `failed_attempts = 0` | `200 OK`, `HttpOnly` cookie set, 1 DB `SELECT`, 0 DB `UPDATE`s, `last_seen` in Redis |

---

## 14. When NOT to Use It

- **B2B / Invite-only apps:** Where self-serve signup does not exist and an admin must explicitly see `409 User already in org` (see [Flow 05: Invite & Onboard Team Member](./05-invite-and-onboard-team-member.md)).
- **Strict compliance audit of every login:** If regulations require synchronous, durable DB logging of every `last_seen_at` or login event, write an append-only `login_events` row in the DB instead of Redis write-behind.

---

## 15. Related Patterns

- [Single-Statement Signup Check and Create](../auth/02-passwords/04-single-statement-signup-check-and-create.md)
- [Login in One Query with Lockout Fields](../auth/02-passwords/05-login-in-one-query-with-lockout-fields.md)
- [Constant-Time and Uniform Responses](../auth/02-passwords/06-constant-time-and-uniform-responses.md)
- [Check-Then-Insert Anti-Pattern](../anti-patterns-and-decisions/00-check-then-insert.md)
- [Flow 01: Logout and Refresh Rotation](./01-logout-and-refresh-rotation.md)
- [Flow 03: Email Verification](./03-email-verification.md)

---

## 16. Interview Questions

<details>
<summary>1. Why should Argon2id hashing happen before opening a database transaction?</summary>
Argon2id intentionally consumes 50–150 ms of CPU time. Holding a database connection/transaction open during CPU-bound hashing starves the connection pool under moderate concurrency and causes cascading timeouts.
</details>

<details>
<summary>2. How do you prevent email enumeration on both signup and login without breaking UX?</summary>
On signup, always return `202 Accepted` with a generic "check your email" message; if the email already exists, send a security notice to the existing inbox instead of returning `409`. On login, always return `401` for unknown email, locked account, and wrong password, and run Argon2id against a dummy hash when the user is not found so timing stays uniform.
</details>

<details>
<summary>3. Why buffer `last_seen` in Redis instead of updating `users.last_seen_at` on every login?</summary>
Every `UPDATE` on `users` acquires a row lock, generates WAL/undo logs, and dirties index pages. Buffering `last_seen` in a Redis hash (`HSET last_seen <uid> <ts>`) and flushing in batches reduces primary DB write load by orders of magnitude while trading only a few seconds of staleness.
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Extend login to require verified email before issuing a full session</summary>

```pseudo
FUNCTION loginRequireVerified(repo, hasher, sessions, clock, rawEmail, password, dummyHash)
    // Run the standard constant-time verification first
    // Only after passwordValid == TRUE, check record.emailVerifiedAt
    IF record.emailVerifiedAt == NULL
        ENQUEUE mailQueue.enqueue("email.verify", { userId: record.id, email: email })
        RETURN { status: 403, error: "Email verification required" }
    END IF
    // Issue session only for verified accounts
END FUNCTION
```
</details>

---

## 18. Summary

- Hash passwords with Argon2id **outside** database transactions.
- Use `INSERT ... ON CONFLICT DO NOTHING RETURNING id` for race-free, 1-hit signup and return `202` uniformly.
- Run a single `SELECT` on login, equalize timing with a dummy hash, and atomically increment `failed_attempts` on failure.
- Offload `last_seen` updates to Redis write-behind so clean logins perform zero synchronous DB writes.

---

## 19. Further Reading

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [PostgreSQL `INSERT ... ON CONFLICT` Documentation](https://www.postgresql.org/docs/current/sql-insert.html)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Logout and Refresh Rotation](./01-logout-and-refresh-rotation.md)
