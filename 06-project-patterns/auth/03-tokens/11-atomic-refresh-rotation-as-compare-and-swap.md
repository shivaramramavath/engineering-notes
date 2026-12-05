# Atomic Refresh Rotation as Compare-and-Swap (CAS)

> **Intent:** Rotate a refresh token with reuse detection using a single atomic **Compare-and-Swap (CAS)** operation in SQL or Redis—preventing concurrent refresh requests from issuing two valid chains or triggering false-positive revocations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Backend |
| **Prerequisites** | [04-refresh-token-rotation.md](./04-refresh-token-rotation.md), [05-atomic-rotation-lua.md](./05-atomic-rotation-lua.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, MongoDB, DynamoDB |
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
In [04-refresh-token-rotation.md](./04-refresh-token-rotation.md), presenting `R1` replaces it with `R2`, and presenting an *old* `R1` revokes the entire session family. If two browser tabs refresh `R1` at the exact same millisecond—or an attacker races the user—naive read-compare-write lets both rotate `R1` into `R2` and `R3`.

## 2. The Naive Approach (and Why It Fails)
```pseudo
FUNCTION naiveRotate(store, sessionId, oldHash, newHash)
    session = CALL store.get(sessionId)                  // Round trip 1
    IF session.refreshHash != oldHash -> REVOKE; RETURN error
    CALL store.setHash(sessionId, newHash)               // Round trip 2 (RACE!)
END FUNCTION
```

## 3. Forces and Constraints
- **Mutual Exclusion**: Only **one** caller presenting `oldHash` can swap it to `newHash`.
- **Reuse Detection**: A second caller presenting `oldHash` after `R2` was committed must fail (and revoke the family, unless within a short network-retry grace window paired with client single-flight).

## 4. The Pattern
Treat refresh rotation as **Compare-and-Swap**:
```sql
UPDATE sessions
SET refresh_hash = :new_hash, last_used_at = :now
WHERE id = :session_id AND status = 'active' AND refresh_hash = :old_hash
RETURNING user_id;
```
If **1 row** returns, rotation succeeded. If **0 rows** return, either the session doesn't exist/expired OR `refresh_hash` already changed (**reuse detected** → revoke `session_id`).

## 5. Pseudocode
```pseudo
INTERFACE SessionRotationStore
    FUNCTION compareAndSwapRefresh(sessionId, expectedHash, newHash, now) -> String OR NULL
    FUNCTION revokeSession(sessionId)
END INTERFACE

FUNCTION rotateRefreshToken(store, hasher, tokenGen, clock, sessionId, rawRefresh)
    oldHash = CALL hasher.sha256(rawRefresh)
    newRaw = CALL tokenGen.randomBytes(32)
    newHash = CALL hasher.sha256(newRaw)
    now = CALL clock.now()

    userId = CALL store.compareAndSwapRefresh(sessionId, oldHash, newHash, now)
    IF userId IS NULL
        CALL store.revokeSession(sessionId)   // Reuse or invalid -> lock down family
        RETURN error(401, "Invalid or reused refresh token")
    END IF

    RETURN ok({ userId: userId, refreshToken: newRaw })
END FUNCTION
```

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant T1 as Tab 1 (R1)
    participant T2 as Attacker (R1)
    participant DB as Session Store (CAS)

    T1->>DB: CAS(S1, H(R1) -> H(R2))
    T2->>DB: CAS(S1, H(R1) -> H(R3))
    DB-->>T1: 1 row (Swapped to H(R2))
    DB-->>T2: 0 rows (H(R1) no longer matches!)
    Note over T2: Reuse detected -> Revoke S1!
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    refresh_hash TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'active',
    last_used_at TIMESTAMP NOT NULL
);
```

## 8. Trace Tables (Naive vs Fixed)
**Fixed (CAS):**
| Step | Request A (`H(R1)`) | Request B (`H(R1)`) | Stored `refresh_hash` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE refresh_hash = H(R1)` | — | `H(R2)` | A gets 1 row (Success) |
| 2 | — | `UPDATE ... WHERE refresh_hash = H(R1)` | `H(R2)` | B gets 0 rows → Revokes `S1` |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2 (`SELECT` + `UPDATE`).
- **Fixed round trips:** **1** on happy path (2 only on reuse/failure to revoke).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Two browser tabs refresh simultaneously** | Tab 2 triggers reuse revocation! | Pair with [Single-Flight Token Refresh](../../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md) on client + optional 5s grace window |

## 11. Security & Privacy Notes
- Always store `SHA-256` digests of refresh tokens, never raw tokens.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL / SQLite** | `UPDATE sessions SET refresh_hash = :new WHERE id = :id AND refresh_hash = :old RETURNING user_id` | 1 atomic statement |
| **Redis** | Atomic script checking `HGET` == `expectedHash` then `HSET` (or `DEL` on mismatch) | Single-threaded atomic execution |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: refresh_hash = :old AND #s = :active` | Throws `ConditionalCheckFailedException` on mismatch |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent refresh of `R1` | 2 parallel calls with `R1` | Exactly 1 rotates to `R2`; second gets `401` and revokes session |

## 14. When NOT to Use It
- Opaque stateless sessions without refresh rotation.

## 15. Related Patterns
- [Conditional Update (Compare-and-Set)](../../data-access/02-update/01-conditional-update-compare-and-set.md)
- [Single-Flight Token Refresh](../../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md)

## 16. Interview Questions
<details>
<summary>1. Why does client-side single-flight refresh matter when using CAS refresh rotation?</summary>
Without single-flight on the client, two concurrent API calls receiving `401` will both send the same `R1` to `/refresh`—and the server's CAS reuse detector will treat the second call as token theft and log the user out!
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Redis CAS Sequence</summary>
```redis
-- Atomic script:
-- 1. stored = HGET session:<id> refreshHash
-- 2. IF stored != expectedHash THEN DEL session:<id>; RETURN -1
-- 3. HSET session:<id> refreshHash newHash; RETURN 1
```
</details>

## 18. Summary
- Refresh token rotation is a **Compare-and-Swap** problem.
- Always pair server-side CAS with client-side single-flight refresh.

## 19. Further Reading
- [OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Atomic One-Time Token Consumption](./10-atomic-one-time-token-consumption.md) | [03 Tokens](./README.md) | [04 Sessions](../04-sessions/README.md) |
