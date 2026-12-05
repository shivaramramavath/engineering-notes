# Login in One Query with Lockout Fields

> **Intent:** Fetch the user's credential hash, account status, and lockout counters in **one database query**, and atomically update failure counters or reset them on success.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [04-single-statement-signup-check-and-create.md](./04-single-statement-signup-check-and-create.md), [02-account-lockout.md](../08-hardening/02-account-lockout.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis |
| **Estimated Time** | 20 min |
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
A login handler often fires 3–4 separate queries: fetch user by email, fetch lockout state from another table, verify password, read failed-attempt count, write `failed_attempts = count + 1`, and update `last_login_at`. Under concurrent brute-force requests, read-modify-write on `failed_attempts` loses increments, and extra round trips slow valid logins.

## 2. The Naive Approach (and Why It Fails)
```pseudo
FUNCTION naiveLogin(repo, hasher, email, password)
    user = CALL repo.findByEmail(email)             // Round trip 1
    lockout = CALL repo.getLockoutState(user.id)    // Round trip 2
    // ... verify password ...
    IF NOT ok
        CALL repo.setFailedCount(user.id, lockout.count + 1) // Round trip 3 (LOST UPDATE!)
    END IF
END FUNCTION
```

## 3. Forces and Constraints
- **Atomicity**: Incrementing `failed_attempts` must use an expression update (`failed_attempts + 1`), never read-modify-write.
- **Non-Urgent `last_login_at`**: Can be updated via Redis write-behind or batched asynchronously so login latency stays low.

## 4. The Pattern
Store `password_hash`, `status`, `failed_attempts`, and `locked_until` on the user/credential record so **1 `SELECT`** fetches everything needed to evaluate the login, followed by **1 atomic `UPDATE`** (`failed_attempts = failed_attempts + 1` with threshold `CASE`, or reset to `0` on success).

```mermaid
flowchart LR
    L["Login Request"] --> Q1["1 SELECT: id, password_hash, status, failed_attempts, locked_until"]
    Q1 --> V["Verify Argon2id (constant-time path)"]
    V -->|Fail| Q2["1 Atomic UPDATE: failed_attempts = failed_attempts + 1"]
    V -->|Pass| Q3["1 Atomic UPDATE: failed_attempts = 0, locked_until = NULL"]
```

## 5. Pseudocode
```pseudo
INTERFACE LoginRepository
    FUNCTION findCredentialByEmail(normalizedEmail) -> CredentialRecord OR NULL
    FUNCTION recordFailedAttempt(userId, now, maxAttempts, lockDuration)
    FUNCTION resetLockoutOnSuccess(userId)
END INTERFACE

FUNCTION login(repo, hasher, clock, cache, email, password)
    now = CALL clock.now()
    cred = CALL repo.findCredentialByEmail(LOWERCASE(TRIM(email)))

    IF cred IS NULL
        CALL hasher.verify(DUMMY_ARGON2_HASH, password)   // Constant-time mitigation
        RETURN error(401, "Invalid credentials")
    END IF

    IF cred.lockedUntil IS NOT NULL AND cred.lockedUntil > now
        CALL hasher.verify(DUMMY_ARGON2_HASH, password)
        RETURN error(401, "Invalid credentials")
    END IF

    ok = CALL hasher.verify(cred.passwordHash, password)
    IF NOT ok
        CALL repo.recordFailedAttempt(cred.userId, now, 5, MINUTES(15))
        RETURN error(401, "Invalid credentials")
    END IF

    IF cred.failedAttempts > 0 OR cred.lockedUntil IS NOT NULL
        CALL repo.resetLockoutOnSuccess(cred.userId)
    END IF

    ASYNC CALL cache.enqueueLastSeen(cred.userId, now)   // Non-urgent write via Redis/queue
    RETURN ok(cred.userId)
END FUNCTION
```

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as Primary DB
    participant R as Redis (Write-Behind)

    C->>A: POST /login
    A->>DB: SELECT id, password_hash, failed_attempts, locked_until WHERE email = ?
    DB-->>A: CredentialRecord
    A->>A: Verify Argon2id
    alt Password Valid
        A->>DB: UPDATE ... SET failed_attempts = 0 WHERE id = ? AND failed_attempts > 0
        A->>R: HSET last_seen:<id> <ts> (non-urgent)
        A-->>C: 200 OK + Session
    else Password Invalid
        A->>DB: UPDATE ... SET failed_attempts = failed_attempts + 1, locked_until = CASE ...
        A-->>C: 401 Invalid credentials
    end
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE user_credentials (
    user_id TEXT PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    failed_attempts INTEGER NOT NULL DEFAULT 0,
    locked_until TIMESTAMP NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`failed_attempts = readCount + 1`):**
| Step | Attacker Req A | Attacker Req B | `failed_attempts` | Outcome |
| :--- | :--- | :--- | :---: | :--- |
| 1 | Reads `count = 4` | Reads `count = 4` | 4 | Both see 4 |
| 2 | Writes `5` | Writes `5` | 5 | Lost increment! |

**Fixed (Expression `UPDATE`):**
| Step | Attacker Req A | Attacker Req B | `failed_attempts` | Outcome |
| :--- | :--- | :--- | :---: | :--- |
| 1 | `UPDATE SET failed_attempts = failed_attempts + 1` | — | 5 (locks account) | Row lock held briefly |
| 2 | — | `UPDATE SET failed_attempts = failed_attempts + 1` | 6 | No lost increment |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 3–4.
- **Fixed round trips:** **1 `SELECT`** + **1 conditional `UPDATE`** (0 updates on clean success when `failed_attempts == 0` and `last_seen` goes to Redis!).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Account locked but attacker probes timing** | Fast rejection reveals account exists | Still run dummy Argon2id verification or uniform delay |
| **Redis write-behind fails for `last_seen`** | `last_seen` lags or drops slightly | Acceptable loss/delay for non-urgent metadata |

## 11. Security & Privacy Notes
- Always return the same `401 Invalid credentials` message for unknown email, wrong password, and locked account (paired with [06-constant-time-and-uniform-responses.md](./06-constant-time-and-uniform-responses.md)).

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL / SQLite** | `UPDATE ... SET failed_attempts = failed_attempts + 1, locked_until = CASE WHEN failed_attempts + 1 >= 5 THEN :lock ELSE locked_until END` | Evaluate threshold using `failed_attempts + 1` consistently |
| **MySQL** | Same expression `UPDATE` | Note MySQL evaluates `SET` clauses left-to-right; compute `CASE` before/with `failed_attempts + 1` |
| **MongoDB** | `$inc: { failedAttempts: 1 }` | Atomic field increment |
| **DynamoDB** | `UpdateItem` `ADD failed_attempts :one` | Atomic numeric increment |
| **Redis** | `INCR` + `EXPIRE` in atomic script | Ideal for sliding-window IP/email rate limits |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Clean login | `failed_attempts = 0`, valid password | 1 DB `SELECT`, 0 DB `UPDATE`s, `last_seen` queued to Redis |
| 5 concurrent wrong passwords | 5 parallel requests | `failed_attempts` reaches 5 and `locked_until` is set |

## 14. When NOT to Use It
- When lockout counters are high-churn across IPs/usernames and belong purely in Redis rate limiters.

## 15. Related Patterns
- [Expression Updates Instead of Read-Modify-Write](../../data-access/02-update/00-expression-updates-instead-of-read-modify-write.md)
- [Non-Urgent Database Updates via Redis](../../async-and-caching/02-write-behind/00-non-urgent-database-updates-via-redis.md)

## 16. Interview Questions
<details>
<summary>1. Why skip updating `last_login_at` synchronously in SQL on every login?</summary>
Updating the `users` row on every login creates write amplification and lock contention; deferring non-urgent timestamps to Redis/a background worker keeps login fast.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Atomic SQL Lockout Threshold</summary>
```sql
UPDATE user_credentials
SET failed_attempts = failed_attempts + 1,
    locked_until = CASE WHEN failed_attempts + 1 >= 5 THEN :lock_ts ELSE locked_until END
WHERE user_id = :id;
```
</details>

## 18. Summary
- Fetch credential + lockout fields in **1 query**.
- Update `failed_attempts` with an atomic expression `UPDATE`, never read-modify-write.

## 19. Further Reading
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Single-Statement Signup](./04-single-statement-signup-check-and-create.md) | [02 Passwords](./README.md) | [Constant-Time & Uniform Responses](./06-constant-time-and-uniform-responses.md) |
