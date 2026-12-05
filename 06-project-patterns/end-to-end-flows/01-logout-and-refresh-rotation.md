# End-to-End Flow 01: Logout and Refresh Rotation

> **Intent:** Rotate refresh tokens atomically on the server via Compare-And-Swap (CAS) while coalescing concurrent `401`s on the client via single-flight refresh and syncing logout across browser tabs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Redis) |
| **Prerequisites** | [Atomic Refresh Rotation as CAS](../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md), [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md), [Logout & Revocation](../auth/04-sessions/04-logout-and-revocation.md) |
| **Datastores** | Redis, Browser Client State (`BroadcastChannel`) |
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

Modern SPAs fire multiple API requests in parallel when a page loads (e.g., `/me`, `/notifications`, `/dashboard`). When the short-lived access token expires:

1. **Refresh storm & false reuse detection:** All 3 parallel requests receive `401 Unauthorized` and independently call `POST /auth/refresh` with the same refresh token `R1`. If the server rotates `R1 -> R2` on the first call, the second and third calls present the now-stale `R1`. The server thinks `R1` was stolen and **revokes the legitimate user's session**.
2. **Server-side read-then-write race:** Without an atomic CAS on the server, two concurrent refresh calls can both read `R1` as valid and issue two different active tokens (`R2` and `R3`).
3. **Zombie tabs after logout:** A user clicks Logout in Tab A, but Tab B keeps polling or holds stale in-memory user state until manually refreshed.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE CLIENT: Every 401 triggers its own POST /auth/refresh
async function naiveFetchWithAuth(url) {
  let res = await fetch(url, { credentials: 'include' });
  if (res.status === 401) {
    // 3 concurrent 401s => 3 concurrent refresh calls with the same R1!
    const refreshRes = await fetch('/auth/refresh', { method: 'POST', credentials: 'include' });
    if (refreshRes.ok) {
      res = await fetch(url, { credentials: 'include' });
    }
  }
  return res;
}
```

**Why this fails:**
- **Client side:** Parallel `401`s send `R1` multiple times. Even if the server has reuse detection, it immediately kills the session on the 2nd in-flight request.
- **Server side:** Doing `GET session:<sid>` followed by `SET session:<sid> H(R2)` in two commands allows two simultaneous refresh requests to both succeed before `H(R1)` is overwritten.
- **Logout:** Simply deleting the cookie on the client without deleting `session:<sid>` on Redis leaves stolen refresh tokens valid until expiry.

---

## 3. Forces and Constraints

- **Single-use refresh tokens:** Each refresh token `R_n` must be valid for at most **one** rotation (`H(R_n) -> H(R_{n+1})`).
- **Reuse detection vs network retries:** If a client loses the `200 OK` response carrying `R2` and retries with `R1`, the server must treat `R1` reuse as a compromise signal and revoke the session (forcing re-login) rather than issuing `R2` twice.
- **Cross-tab coordination:** Multiple tabs share the same `HttpOnly` refresh cookie in the browser, so refresh and logout events must be coordinated across tabs as well as within a single tab.

---

## 4. The Pattern

Combine **client-side single-flight coalescing** with **server-side atomic CAS rotation** and **multi-tab broadcast**:

1. **Client Single-Flight:** Store an in-flight `refreshPromise`. Any concurrent `401` awaits the same promise instead of firing a second `POST /auth/refresh`. (Optionally use `navigator.locks` to serialize across browser tabs.)
2. **Server Atomic CAS (Redis Lua):** In one atomic Redis script, compare `SHA-256(presentedToken)` against the stored `tokenHash` in `session:<sid>`.
   - Match → overwrite `tokenHash = SHA-256(newToken)`, extend TTL, return `1` (`ROTATED`).
   - Mismatch → **reuse detected!** Delete `session:<sid>` and remove `<sid>` from `user:sessions:<uid>`, return `-1` (`REUSE_DETECTED`).
   - Missing → return `0` (`EXPIRED`).
3. **Logout & Multi-Tab Sync:** `POST /logout` deletes `session:<sid>` in Redis, clears the `HttpOnly` cookie, and the browser posts `{ type: 'LOGOUT' }` on `BroadcastChannel('auth')` so all tabs clear state and navigate to `/login`.

```mermaid
flowchart LR
    T1[Tab 1: 401 x3] -->|Single-flight| R[POST /auth/refresh]
    R -->|Lua CAS| Redis[(Redis)]
    Redis -->|Match: H(R1)->H(R2)| API
    Redis -->|Mismatch: DEL session| API
    API -->|200 Set-Cookie R2| T1
    T1 -->|POST /logout| API2[API Logout]
    API2 -->|DEL session + SREM| Redis
    T1 -->|BroadcastChannel LOGOUT| T2[Tab 2: Redirect /login]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE SessionCasStore
    rotateIfMatches(sid, expectedHash, newHash, ttlSeconds) -> "ROTATED" | "REUSE_DETECTED" | "NOT_FOUND"
    revokeSession(sid, userId) -> VOID
END INTERFACE

FUNCTION handleRefresh(store, hasher, tokenGen, sid, presentedToken, ttlSeconds)
    IF sid == NULL OR presentedToken == NULL
        RETURN { status: 401, error: "Missing credentials" }
    END IF

    expectedHash = CALL hasher.sha256(presentedToken)
    newToken = CALL tokenGen.randomBytesBase64Url(32)
    newHash = CALL hasher.sha256(newToken)

    result = CALL store.rotateIfMatches(sid, expectedHash, newHash, ttlSeconds)
    IF result == "ROTATED"
        RETURN { status: 200, newRefreshToken: newToken }
    ELSE IF result == "REUSE_DETECTED"
        RETURN { status: 401, error: "Token reuse detected; session revoked" }
    ELSE
        RETURN { status: 401, error: "Session expired" }
    END IF
END FUNCTION

FUNCTION handleLogout(store, sid, userId)
    IF sid != NULL
        CALL store.revokeSession(sid, userId)
    END IF
    RETURN { status: 204, clearCookies: TRUE }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Server-side handler (Ports & Adapters, ES2024+)
export async function rotateRefreshToken(
  { sessionStore, sha256, randomToken, ttlSeconds },
  { sessionId, presentedToken }
) {
  if (!sessionId || !presentedToken) {
    return { status: 401, body: { error: 'Missing refresh credentials' } };
  }

  const presentedHash = sha256(presentedToken);
  const nextToken = randomToken(32);
  const nextHash = sha256(nextToken);

  // Single atomic CAS in Redis (e.g. via Lua script)
  const outcome = await sessionStore.compareAndSwapToken({
    sessionId,
    expectedHash: presentedHash,
    nextHash,
    ttlSeconds,
  });

  if (outcome.status === 'ROTATED') {
    return {
      status: 200,
      newRefreshToken: nextToken,
      body: { userId: outcome.userId },
    };
  }

  return {
    status: 401,
    clearCookie: true,
    body: {
      error: outcome.status === 'REUSE_DETECTED'
        ? 'Refresh token reuse detected; session revoked'
        : 'Session expired',
    },
  };
}

// Client-side single-flight + BroadcastChannel logout sync
export function createAuthClient({ fetchImpl, onLoggedOut }) {
  let refreshPromise = null;
  const channel = typeof BroadcastChannel !== 'undefined'
    ? new BroadcastChannel('auth')
    : null;

  if (channel) {
    channel.onmessage = (event) => {
      if (event.data?.type === 'LOGOUT') onLoggedOut();
    };
  }

  async function refreshSingleFlight() {
    if (!refreshPromise) {
      refreshPromise = fetchImpl('/auth/refresh', {
        method: 'POST',
        credentials: 'include',
      }).finally(() => {
        refreshPromise = null;
      });
    }
    const res = await refreshPromise;
    if (!res.ok) {
      onLoggedOut();
      throw new Error('Session expired');
    }
  }

  async function authedFetch(url, options = {}) {
    const res = await fetchImpl(url, { ...options, credentials: 'include' });
    if (res.status !== 401) return res;

    await refreshSingleFlight();
    return fetchImpl(url, { ...options, credentials: 'include' });
  }

  async function logout() {
    await fetchImpl('/auth/logout', { method: 'POST', credentials: 'include' });
    channel?.postMessage({ type: 'LOGOUT' });
    onLoggedOut();
  }

  return { authedFetch, logout };
}
```

### Step-by-Step Explanation
1. **Hash before CAS:** The server hashes both the presented token and the newly generated token with SHA-256; raw refresh tokens are never stored in Redis.
2. **Atomic CAS:** `compareAndSwapToken` runs inside a single Redis Lua script, guaranteeing that only one concurrent request can match `expectedHash` and advance it to `nextHash`.
3. **Automatic revocation on reuse:** If the Lua script sees `storedHash !== expectedHash`, it deletes the session immediately so an attacker (or compromised replay) cannot keep using the family.
4. **Client single-flight:** `refreshPromise` ensures 10 simultaneous `401`s trigger only 1 `POST /auth/refresh`, then all 10 callers retry their original request once the promise resolves.
5. **Cross-tab logout:** `BroadcastChannel('auth')` notifies all open tabs immediately when `logout()` completes.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant B as Browser (2 Tabs)
    participant A as API
    participant R as Redis (CAS)

    B->>A: 2 concurrent API calls -> 401
    Note over B: Single-flight coalesces into 1 POST /auth/refresh
    B->>A: POST /auth/refresh (R1)
    A->>R: EVAL CAS(session:S1, H(R1) -> H(R2))
    R-->>A: ROTATED (userId)
    A-->>B: 200 OK (Set-Cookie: R2; HttpOnly)
    B->>A: Retry 2 original API calls -> 200 OK

    B->>A: POST /logout
    A->>R: DEL session:S1 + SREM user:sessions:u1 S1
    A-->>B: 204 No Content (Clear-Cookie)
    Note over B: BroadcastChannel('auth') -> all tabs redirect /login
```

---

## 7. Data Model & Constraints Required

```redis
-- Redis Hash per active session
HSET session:S1 userId 42 tokenHash "<sha256_R1>" expiresAt 1733486400
EXPIRE session:S1 604800
SADD user:sessions:42 S1
```

```text
-- Atomic CAS Lua script (executed via EVALSHA)
-- KEYS[1] = session:<sid>
-- ARGV[1] = expectedHash, ARGV[2] = nextHash, ARGV[3] = ttlSeconds
local uid = redis.call('HGET', KEYS[1], 'userId')
if not uid then
  return { 'NOT_FOUND', '' }
end
local stored = redis.call('HGET', KEYS[1], 'tokenHash')
if stored ~= ARGV[1] then
  redis.call('DEL', KEYS[1])
  redis.call('SREM', 'user:sessions:' .. uid, KEYS[1])
  return { 'REUSE_DETECTED', uid }
end
redis.call('HSET', KEYS[1], 'tokenHash', ARGV[2])
redis.call('EXPIRE', KEYS[1], tonumber(ARGV[3]))
return { 'ROTATED', uid }
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Single-Flight + Non-Atomic Refresh):**

| Step | Request 1 (Tab A) | Request 2 (Tab A) | Redis `tokenHash` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `401` -> `POST /refresh (R1)` | `401` -> `POST /refresh (R1)` | `H(R1)` | Both send `R1` |
| 2 | `HGET` -> `H(R1)` (match) | — | `H(R1)` | Req 1 generates `R2` |
| 3 | `HSET H(R2)` | `HGET` -> `H(R2)` (mismatch!) | `H(R2)` | **Req 2 sees mismatch, revokes session!** |
| 4 | Returns `200 (R2)` | Returns `401` | `DELETED` | User unexpectedly logged out |

**Fixed (Single-Flight + Atomic Lua CAS):**

| Step | Request 1 (Tab A) | Request 2 (Tab A) | Redis `tokenHash` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `401` -> creates `refreshPromise` | `401` -> awaits `refreshPromise` | `H(R1)` | Only **1** `POST /refresh (R1)` sent |
| 2 | `EVAL CAS(H(R1) -> H(R2))` | Waiting on `refreshPromise` | `H(R2)` | Atomic swap succeeds |
| 3 | Resolves `refreshPromise` | Wakes up | `H(R2)` | Both retry original API calls with `R2` |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** $N$ refresh HTTP calls + 2 Redis round trips (`HGET` + `HSET`) per call.
- **Fixed round trips:** **1** refresh HTTP call per burst + **1** Redis `EVALSHA` round trip.
- **Locking / Isolation:** Redis executes Lua scripts single-threadedly and atomically—no other command can interleave between `HGET` and `HSET`/`DEL`.
- **Consistency level:** Linearizable on the Redis primary for the session key.

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Two tabs refresh simultaneously** | Tab A and Tab B both hit `401` at the same millisecond | Wrap `refreshSingleFlight` in `navigator.locks.request('auth-refresh', ...)` when available, or allow a short 5s grace window for `prevTokenHash` |
| **Network drops after server rotates** | Server stores `H(R2)`, client never receives `R2` cookie | Client retries `R1` -> server detects reuse -> revokes session -> user re-authenticates safely |
| **Logout while offline** | `POST /logout` fails with network error | Clear local state + broadcast `LOGOUT` anyway; queue or rely on short access token TTL |
| **Redis AOF/replica failover** | Newly rotated `H(R2)` lost before replication | User gets `401` on next refresh and logs in again (fail-closed) |

---

## 11. Security & Privacy Notes

- **Store hashes, never raw tokens:** Hash refresh tokens with SHA-256 before storing in Redis so a Redis memory dump cannot be replayed directly.
- **Cookie scoping:** Scope the refresh cookie to `Path=/auth/refresh` (or `/auth`) with `HttpOnly; Secure; SameSite=Lax` so it is not transmitted on every static asset or normal API call.
- **CSRF protection:** Even with `SameSite=Lax`, require a custom header or CSRF token on `POST /auth/refresh` and `POST /logout` if cookies are used cross-subdomain.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | Lua `EVALSHA` comparing `HGET` and running `HSET`/`DEL` | Single-threaded atomic execution; cluster mode requires all keys in `{sid}` hash tag |
| **PostgreSQL** | `UPDATE sessions SET token_hash = $new WHERE id = $sid AND token_hash = $old RETURNING user_id` | If 0 rows returned, run `DELETE FROM sessions WHERE id = $sid` to revoke on reuse |
| **MySQL** | `UPDATE sessions SET token_hash = ? WHERE id = ? AND token_hash = ?` | Check `affectedRows === 1`; no `RETURNING` so fetch `user_id` via `SELECT` or session claim |
| **SQLite** | `UPDATE sessions SET token_hash = ? WHERE id = ? AND token_hash = ? RETURNING user_id` | Requires `BEGIN IMMEDIATE` if doing conditional delete on 0 rows |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "tokenHash = :old"` | Catch `ConditionalCheckFailedException` -> `DeleteItem` |
| **Client State** | In-memory `refreshPromise` + `BroadcastChannel('auth')` | Never store refresh tokens in `localStorage` |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy-path rotation | Valid `sid` + `R1` | `200 OK`, `Set-Cookie: R2`, `H(R2)` stored in Redis |
| Reuse detection | Present `R1` after `R1 -> R2` already occurred | `401 Unauthorized`, `session:S1` deleted from Redis |
| Concurrent `401`s in 1 tab | Fire 5 parallel requests when access token expired | Exactly 1 `POST /auth/refresh`, all 5 requests succeed after retry |
| Logout | Click logout in Tab 1 while Tab 2 is open | `session:S1` deleted, Tab 1 & Tab 2 both transition to `/login` |

---

## 14. When NOT to Use It

- **Pure server-rendered apps with sliding Redis sessions:** If every request already hits the server with an opaque session cookie, you do not need JWT + refresh token rotation; simply extend the session TTL in Redis.

---

## 15. Related Patterns

- [Atomic Refresh Rotation as Compare-and-Swap](../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md)
- [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md)
- [Multi-Tab Sync and Logout Everywhere](../frontend/03-auth-in-the-client/04-multi-tab-sync-and-logout-everywhere.md)
- [Logout and Revocation](../auth/04-sessions/04-logout-and-revocation.md)
- [Flow 00: Signup and Login](./00-signup-and-login.md)

---

## 16. Interview Questions

<details>
<summary>1. Why does refresh token rotation need both client single-flight and server CAS?</summary>
Client single-flight prevents legitimate parallel `401`s from sending the same refresh token multiple times and triggering false reuse detection. Server CAS guarantees that if two requests *do* arrive concurrently (e.g., from two tabs or an attacker), at most one can advance the token hash.
</details>

<details>
<summary>2. What should happen when the server detects a previously used refresh token?</summary>
Treat it as token theft: immediately delete/revoke the entire session (or token family) in Redis, clear the cookie, and return `401`. The legitimate user will be forced to re-authenticate, locking out the attacker.
</details>

<details>
<summary>3. How do you prevent two browser tabs from racing on `POST /auth/refresh`?</summary>
Use the Web Locks API (`navigator.locks.request('auth-refresh', ...)`) around the refresh call, or combine single-flight with a short 5-second server-side grace window for the immediately preceding token hash (while still rejecting older tokens).
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Add "Logout Everywhere" to revoke all devices for a user</summary>

```pseudo
FUNCTION logoutAllDevices(redis, userId)
    sids = CALL redis.smembers("user:sessions:" + userId)
    FOR EACH sid IN sids
        CALL redis.del("session:" + sid)
    END FOR
    CALL redis.del("user:sessions:" + userId)
    RETURN { status: 204, revokedCount: LENGTH(sids) }
END FUNCTION
```
</details>

---

## 18. Summary

- Coalesce concurrent `401`s on the client into a single `refreshPromise` (single-flight).
- Rotate refresh tokens on the server with an atomic Redis Lua Compare-And-Swap on `SHA-256(token)`.
- Revoke the session immediately if token reuse is detected.
- Delete the session server-side on logout and broadcast `LOGOUT` across tabs via `BroadcastChannel`.

---

## 19. Further Reading

- [RFC 9700: OAuth 2.0 Security Best Current Practice (Refresh Token Rotation)](https://datatracker.ietf.org/doc/html/rfc9700)
- [MDN: BroadcastChannel API](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)
- [Redis Lua Scripting](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/)

---

**Navigation:** [Previous: Signup and Login](./00-signup-and-login.md) | [Section Index](./README.md) | [Next: Password Reset](./02-password-reset.md)
