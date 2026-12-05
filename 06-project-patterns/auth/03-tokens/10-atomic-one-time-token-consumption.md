# Atomic One-Time Token Consumption

> **Intent:** Verify and consume a single-use token (email verification, password reset, magic link) in **one atomic database statement** (`DELETE ... RETURNING` or `UPDATE ... RETURNING`) so two concurrent requests can never redeem the same token twice.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [01-token-hashing.md](./01-token-hashing.md), [08-email-verification-tokens.md](./08-email-verification-tokens.md), [09-reset-tokens.md](./09-reset-tokens.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, MongoDB, DynamoDB |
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
Users double-click magic links, email security scanners pre-fetch URLs, and attackers replay captured reset links concurrently. If you `SELECT` the token, check `used_at IS NULL`, and then `UPDATE` or `DELETE` it in a second query, two concurrent requests both see `used_at IS NULL` and both succeed.

## 2. The Naive Approach (and Why It Fails)
```pseudo
FUNCTION naiveConsume(tokenStore, rawToken, now)
    tokenHash = CALL sha256(rawToken)
    row = CALL tokenStore.findByHash(tokenHash)          // Round trip 1
    IF row IS NULL OR row.usedAt IS NOT NULL OR row.expiresAt < now
        RETURN error(400, "Invalid or expired token")
    END IF
    CALL tokenStore.markUsed(tokenHash, now)             // Round trip 2 (RACE!)
    RETURN ok(row.userId)
END FUNCTION
```

## 3. Forces and Constraints
- **Single-Use Guarantee**: At most **one** caller may ever receive the `user_id` for a given `token_hash`.
- **Audit vs Cleanup**: `DELETE ... RETURNING` leaves zero stale rows; `UPDATE ... SET used_at = :now WHERE used_at IS NULL ... RETURNING` keeps an audit trail.

## 4. The Pattern
Perform the existence check, expiry check, unused check, and consumption in **one atomic statement** (`DELETE ... WHERE token_hash = :h AND expires_at > :now RETURNING user_id`, or `UPDATE ... SET used_at = :now WHERE token_hash = :h AND used_at IS NULL AND expires_at > :now RETURNING user_id`).

## 5. Pseudocode
```pseudo
INTERFACE OneTimeTokenStore
    FUNCTION consumeAtomically(tokenHash, now) -> String OR NULL
END INTERFACE

FUNCTION redeemToken(store, hasher, clock, rawToken)
    tokenHash = CALL hasher.sha256(rawToken)
    now = CALL clock.now()
    userId = CALL store.consumeAtomically(tokenHash, now)
    IF userId IS NULL
        RETURN error(400, "Invalid or expired token")
    END IF
    RETURN ok(userId)
END FUNCTION
```

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant R1 as Request A
    participant R2 as Request B (Replay)
    participant DB as Primary DB

    R1->>DB: DELETE FROM tokens WHERE hash = :h AND expires_at > :now RETURNING user_id
    R2->>DB: DELETE FROM tokens WHERE hash = :h AND expires_at > :now RETURNING user_id
    DB-->>R1: ('u1') -> Redeemed!
    DB-->>R2: 0 rows (NULL) -> 400 Invalid!
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE one_time_tokens (
    token_hash TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used_at TIMESTAMP NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (`SELECT` then `DELETE`):**
| Step | Request A | Request B | `used_at` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` → `used_at=NULL` | `SELECT` → `used_at=NULL` | `NULL` | Both pass check |
| 2 | `DELETE` | `DELETE` | Deleted | **Both redeem token!** |

**Fixed (`DELETE ... RETURNING`):**
| Step | Request A | Request B | Row Lock | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `DELETE ... RETURNING user_id` | — | Locked & deleted | Returns `('u1')` |
| 2 | — | `DELETE ... RETURNING user_id` | Row gone | Returns **0 rows** (`NULL`) |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2.
- **Fixed round trips:** **1**.
- **Observed verification (SQLite 3.50.4):** Executing `DELETE FROM tokens WHERE token_hash = 'h1' AND used_at IS NULL RETURNING user_id` on two connections returned `('u1',)` for the first connection and `None` (0 rows) for the replay connection.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Email link pre-fetchers** (corporate antivirus) | Scanner `GET`s the link and consumes the token | Make the `GET` page render a confirmation form; consume only on `POST` |
| **Downstream failure after token deleted** | User couldn't complete reset | Wrap token consumption + password update in the **same SQL transaction** |

## 11. Security & Privacy Notes
- Always store `SHA-256(rawToken)` in `token_hash`, never the raw secret.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL / SQLite** | `DELETE FROM ... WHERE token_hash = :h AND expires_at > :now RETURNING user_id` | SQLite `RETURNING` requires 3.35.0+ |
| **MySQL** | `UPDATE ... SET used_at = :now WHERE token_hash = :h AND used_at IS NULL AND expires_at > :now` + check `ROW_COUNT() == 1` | MySQL lacks `DELETE ... RETURNING` |
| **MongoDB** | `findOneAndDelete({ tokenHash: h, expiresAt: { $gt: now } })` | Atomic single-document operation |
| **DynamoDB** | `DeleteItem` with `ConditionExpression: expiresAt > :now` + `ReturnValues: ALL_OLD` | Fails with `ConditionalCheckFailedException` if missing/expired |
| **Redis** | `GETDEL ott:<hash>` (Redis 6.2+) | Atomic get-and-delete in 1 command |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent double-click | 2 parallel calls with same token | Exactly 1 succeeds, 1 gets `400` |
| Expired token | `expires_at < now` | 0 rows returned, `400` |

## 14. When NOT to Use It
- Multi-use OAuth refresh tokens where reuse must trigger **family revocation** (use [11-atomic-refresh-rotation-as-compare-and-swap.md](./11-atomic-refresh-rotation-as-compare-and-swap.md)).

## 15. Related Patterns
- [Delete Returning for One-Time Tokens](../../data-access/03-consume-and-claim/00-delete-returning-for-one-time-tokens.md)

## 16. Interview Questions
<details>
<summary>1. Why do email-verification links often fail when consumed on `GET`?</summary>
Corporate email security scanners pre-fetch URLs via `GET`, consuming the single-use token before the user clicks it. Render a button on `GET` and consume the token on `POST`.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Transactional Password Reset</summary>
```pseudo
TRANSACTION
    userId = CALL tokenStore.consumeAtomically(hash, now)
    IF userId IS NULL -> ROLLBACK & RETURN 400
    CALL userRepo.updatePassword(userId, newPasswordHash)
COMMIT
```
</details>

## 18. Summary
- Never `SELECT` then `DELETE`/`UPDATE` for one-time tokens.
- Use `DELETE ... RETURNING` (or `GETDEL` in Redis) in **1 atomic hit**.

## 19. Further Reading
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Reset Tokens](./09-reset-tokens.md) | [03 Tokens](./README.md) | [Atomic Refresh Rotation as CAS](./11-atomic-refresh-rotation-as-compare-and-swap.md) |
