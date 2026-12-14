# Single-Flight Token Refresh

> **Intent:** Coalesce concurrent `401` responses into **one** `/auth/refresh` request so rotating refresh tokens (server-side CAS) never trigger false-positive reuse revocations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Auth State Machine](./00-auth-state-machine.md), [Atomic Refresh Rotation as CAS](../../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md) |
| **Datastores** | Client State (In-Flight Promise), Backend `/auth/refresh` (Redis/SQL CAS) |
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

A dashboard page mounts and fires 4 parallel API requests (`GET /invoices`, `GET /notifications`, `GET /usage`, `GET /profile`). If the user's short-lived access token expired 10 seconds ago, all 4 requests return `401 Unauthorized` within milliseconds of each other.

If each `401` interceptor independently calls `POST /auth/refresh`:
1. Request 1 sends refresh token `RT_1`, which the server rotates atomically via Compare-And-Swap (CAS) to `RT_2` and marks `RT_1` as used.
2. Request 2, 3, and 4 also send `RT_1` a few milliseconds later.
3. The server's **refresh token reuse detector** sees `RT_1` presented after rotation, assumes token theft, revokes the **entire token family**, and logs the user out mid-session!

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: Every 401 triggers its own independent /auth/refresh call
async function naiveFetchWithAuth(url, options) {
  let res = await fetch(url, options);
  if (res.status === 401) {
    const refreshRes = await fetch("/auth/refresh", { method: "POST", credentials: "include" });
    if (!refreshRes.ok) {
      window.location.href = "/login";
      return res;
    }
    // Retry original request
    res = await fetch(url, options);
  }
  return res;
}
```

**Why it fails:**
1. **Self-inflicted token family revocation:** Under rotating refresh tokens, concurrent `POST /auth/refresh` calls with the same old token `RT_1` trigger reuse detection and kill the user's valid session.
2. **Thundering herd on `/auth/refresh`:** N parallel failing requests generate N redundant auth server calls and N `Set-Cookie` races.
3. **Infinite retry loop:** If the retried request *also* returns `401` (e.g., server clock skew or revoked user), naive interceptors without a retry limit loop forever.

## 3. Forces and Constraints

- **Single-flight guarantee:** At most **one** `POST /auth/refresh` network request may be in flight per tab at any instant.
- **Retry cap = 1:** Each original request may be retried **at most once** after a successful refresh.
- **Clean cleanup:** The shared `inFlightRefresh` promise reference must be cleared in a `finally` block so subsequent expiries 15 minutes later can refresh again.
- **Never refresh `/auth/refresh` itself:** A `401` from `/auth/refresh` must transition immediately to `UNAUTHENTICATED`, never recurse.

## 4. The Pattern

Store a module-level `inFlightRefresh` promise. When any request receives `401`:
1. If `inFlightRefresh` is `null`, start `POST /auth/refresh` and assign the promise to `inFlightRefresh`.
2. All concurrent `401` callers `await` the **exact same** `inFlightRefresh` promise.
3. Clear `inFlightRefresh = null` in `finally` once it settles.
4. If the shared refresh succeeded (`200`), each caller retries its original request **once** with the new token/cookie. If it failed, transition to `UNAUTHENTICATED`.

```mermaid
flowchart TD
    R1["401 on /invoices"] --> Check{"inFlightRefresh == null?"}
    R2["401 on /notifications"] --> Check
    Check -- Yes --> Start["Start POST /auth/refresh\nAssign inFlightRefresh"]
    Check -- No --> Join["Await existing inFlightRefresh"]
    Start --> Join
    Join --> Settled{"Refresh 200?"}
    Settled -- Yes --> Retry["Retry each original request ONCE"]
    Settled -- No --> Logout["Transition to UNAUTHENTICATED"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE inFlightRefresh = NULL

FUNCTION fetchWithAuth(httpClient, url, options)
    res = CALL httpClient.send(url, options)
    IF res.status != 401 -> RETURN res

    IF inFlightRefresh IS NULL
        inFlightRefresh = ASYNC CALL httpClient.post("/auth/refresh")
    END IF

    TRY
        refreshRes = CALL AWAIT_SHARED(inFlightRefresh)
    FINALLY
        inFlightRefresh = NULL
    END TRY

    IF refreshRes.status != 200
        CALL transitionToUnauthenticated()
        RETURN res
    END IF
    RETURN CALL httpClient.send(url, options)   // Retry original request once
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Single-Flight Auth Fetcher (ES2024+)
export function createAuthHttpClient({
  fetchImpl,
  tokenVault,
  authMachine,
  refreshUrl = "/auth/refresh",
}) {
  let inFlightRefresh = null;

  async function runSingleFlightRefresh() {
    if (!inFlightRefresh) {
      authMachine.dispatch({ type: "TOKEN_EXPIRED" });

      inFlightRefresh = (async () => {
        try {
          const res = await fetchImpl(refreshUrl, {
            method: "POST",
            credentials: "include",
            headers: { "X-Requested-With": "XMLHttpRequest" },
          });
          if (!res.ok) {
            return { ok: false, status: res.status };
          }
          const data = await res.json();
          tokenVault.setToken(data.accessToken, data.expiresIn);
          authMachine.dispatch({ type: "REFRESH_OK", user: data.user });
          return { ok: true, status: 200 };
        } catch {
          return { ok: false, status: 0 };
        } finally {
          inFlightRefresh = null;
        }
      })();
    }

    return inFlightRefresh;
  }

  function withBearerHeader(options = {}) {
    const token = tokenVault.getToken();
    const headers = new Headers(options.headers || {});
    if (token) {
      headers.set("Authorization", `Bearer ${token}`);
    }
    return { ...options, headers };
  }

  return async function fetchWithAuth(url, options = {}) {
    // Guard: never intercept the refresh endpoint itself
    if (url === refreshUrl) {
      return fetchImpl(url, options);
    }

    const res = await fetchImpl(url, withBearerHeader(options));
    if (res.status !== 401) {
      return res;
    }

    const refreshResult = await runSingleFlightRefresh();
    if (!refreshResult.ok) {
      tokenVault.clear();
      authMachine.dispatch({ type: "REFRESH_FAIL", error: "session_expired" });
      return res;
    }

    // Retry the original request exactly once with the newly minted token
    return fetchImpl(url, withBearerHeader(options));
  };
}
```

### Step-by-Step Explanation

1. **Coalescing via `inFlightRefresh`:** The first `401` creates the IIFE promise and stores it in `inFlightRefresh`. Subsequent `401`s arriving before `/auth/refresh` resolves see `inFlightRefresh !== null` and return the same promise.
2. **`finally { inFlightRefresh = null }` inside the IIFE:** Clearing happens once in the producer promise rather than in every awaiting consumer, preventing a race where Consumer A clears `inFlightRefresh` while Consumer B still needs to join, or clears a *newly started* refresh promise.
3. **FSM coordination:** Dispatches `TOKEN_EXPIRED` when starting refresh, `REFRESH_OK` on `200`, and `REFRESH_FAIL` on failure.
4. **Refresh endpoint guard:** Explicitly bypasses interception if `url === refreshUrl` so a `401` from `/auth/refresh` cannot trigger recursive refresh loops.
5. **Single retry (`fetchImpl` called directly):** After refresh succeeds, the original request is re-sent via `fetchImpl` (not recursively via `fetchWithAuth`), guaranteeing at most 1 retry per caller.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C1 as Call 1 (/invoices)
    participant C2 as Call 2 (/usage)
    participant SF as Single-Flight Coordinator
    participant Auth as POST /auth/refresh (CAS)
    participant API as Resource API

    par Concurrent expired calls
        C1->>API: GET /invoices (expired token)
        C2->>API: GET /usage (expired token)
    end
    API-->>C1: 401 Unauthorized
    API-->>C2: 401 Unauthorized

    C1->>SF: runSingleFlightRefresh() -> starts request
    SF->>Auth: POST /auth/refresh (RT_1)
    C2->>SF: runSingleFlightRefresh() -> awaits same promise

    Auth-->>SF: 200 OK { AT_2 } + Set-Cookie RT_2
    SF-->>C1: { ok: true }
    SF-->>C2: { ok: true }

    par Retry once with AT_2
        C1->>API: GET /invoices (Bearer AT_2)
        C2->>API: GET /usage (Bearer AT_2)
    end
    API-->>C1: 200 OK
    API-->>C2: 200 OK
```

## 7. Data Model & Constraints Required

Backend CAS refresh table/key that single-flight protects from false-positive reuse:

```sql
-- Server-side refresh_tokens table (PostgreSQL)
CREATE TABLE refresh_tokens (
    id           UUID PRIMARY KEY,
    family_id    UUID NOT NULL,
    token_hash   BYTEA NOT NULL UNIQUE,
    used_at      TIMESTAMPTZ NULL,
    revoked_at   TIMESTAMPTZ NULL,
    expires_at   TIMESTAMPTZ NOT NULL
);
```

Atomic CAS rotation on the server (`UPDATE ... WHERE token_hash = $1 AND used_at IS NULL AND revoked_at IS NULL RETURNING *`): only **one** consumer of `token_hash` can win; any second concurrent request from the same tab would look like token theft without client-side single-flight.

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Single-Flight):**

| Step | Call 1 (`/invoices`) | Call 2 (`/usage`) | Server `RT_1` State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Receives `401` | Receives `401` | `used_at = NULL` | Both start `/auth/refresh` |
| 2 | Sends `RT_1` | — | `RT_1.used_at = now()`, `RT_2` issued | Call 1 gets `200` |
| 3 | — | Sends `RT_1` | Sees `RT_1.used_at != NULL` -> **revokes family** | Call 2 gets `401`; user logged out! |

**Fixed (Single-Flight Coordinator):**

| Step | Call 1 (`/invoices`) | Call 2 (`/usage`) | `inFlightRefresh` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Receives `401` | Receives `401` | `null` -> `Promise` | Call 1 starts `/auth/refresh`; Call 2 awaits it |
| 2 | Awaits `Promise` | Awaits `Promise` | `Promise` | Server rotates `RT_1` -> `RT_2` once |
| 3 | Gets `ok: true` | Gets `ok: true` | Reset to `null` | Both retry with `AT_2` and get `200` |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** $N$ failed calls + $N$ `/auth/refresh` calls + family revocation.
- **Fixed round trips:** $N$ failed calls + **1** `/auth/refresh` call + $N$ retries.
- **Locking:** JavaScript single-threaded event loop makes `if (!inFlightRefresh)` check-and-assign atomic within a single tab (no mutex needed). Cross-tab concurrency still needs [Multi-Tab Sync](./04-multi-tab-sync-and-logout-everywhere.md) or Web Locks (`navigator.locks`).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Two tabs refresh simultaneously** | Tab 1 and Tab 2 each have their own `inFlightRefresh` and both send `RT_1` | Wrap refresh in `navigator.locks.request("auth_refresh", ...)` or broadcast `SESSION_REFRESHED` across tabs |
| **Non-replayable request body (`ReadableStream`)** | Retrying a streaming `POST` upload fails because body was consumed | Clone request/body before sending, or skip auto-retry for non-idempotent/streaming bodies |
| **Refresh returns `503` (transient server outage)** | Treating `503` as `REFRESH_FAIL` logs user out during a 2-second deploy | Only clear session and redirect to `/login` on `401`/`403`; surface a retryable error on `5xx`/network failure |
| **Token expires *just* before request leaves** | Unnecessary `401` round trip | Pair with proactive refresh (if `expiresAtMs - now < 30_000`, call `runSingleFlightRefresh()` *before* sending) |

## 11. Security & Privacy Notes

- **Never retry `403 Forbidden`:** A `403` means valid credentials lack permission; refreshing tokens will not grant new roles and wastes auth server capacity (see [Handling 401 vs 403](./05-handling-401-vs-403.md)).
- **Clear token vault on `REFRESH_FAIL`:** Immediately zero out in-memory tokens before transitioning to `UNAUTHENTICATED`.

## 12. Datastore Variants

| Client / HTTP Stack | Pattern / Implementation | Key Caveat |
| :--- | :--- | :--- |
| **Fetch Wrapper (Vanilla JS)** | Closure `inFlightRefresh` promise around `fetch` | Must clone/preserve `options.headers` cleanly |
| **Axios Interceptor** | Response interceptor queues failed requests or shares `refreshPromise` | Must mark retried config `_retry = true` to prevent infinite loop |
| **TanStack Query / SWR** | Global `fetchWithAuth` passed as `queryFn` fetcher | Disable automatic `retry` on `401` in query client config |
| **Cross-Tab Web Locks (`navigator.locks`)** | `navigator.locks.request("auth-refresh", ...)` + `BroadcastChannel` | Prevents two open tabs from racing on the same `HttpOnly` cookie |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| 5 concurrent `401`s | Fire 5 `fetchWithAuth` calls in `Promise.all` | `POST /auth/refresh` called **exactly 1 time**; all 5 calls retry and return `200` |
| Refresh fails (`401`) | Fire 3 `fetchWithAuth` calls; mock `/auth/refresh` -> `401` | `POST /auth/refresh` called once; `authMachine` moves to `UNAUTHENTICATED`; no retries |
| Sequential expiries | Refresh succeeds at $t=0$; expire again at $t=15\text{m}$ | `inFlightRefresh` was reset to `null`, so second expiry triggers a fresh `/auth/refresh` |
| Retry still returns `401` | Mock `/api/data` -> `401` twice, `/auth/refresh` -> `200` | Retries only **once**; returns `401` instead of looping infinitely |

## 14. When NOT to Use It

- **Opaque sliding-window cookie sessions (no rotation):** If the backend uses a sliding-expiration `HttpOnly` session cookie with no `/auth/refresh` endpoint, `401` means the session is truly dead—redirect to `/login` directly.
- **Public unauthenticated endpoints:** Never attach bearer tokens or intercept `401`s on public routes.

## 15. Related Patterns

- [Auth State Machine](./00-auth-state-machine.md)
- [Token Storage Options & Trade-Offs](./01-token-storage-options-and-trade-offs.md)
- [Multi-Tab Sync & Logout Everywhere](./04-multi-tab-sync-and-logout-everywhere.md)
- [Handling 401 vs 403](./05-handling-401-vs-403.md)
- [Atomic Refresh Rotation as CAS](../../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md)

## 16. Interview Questions

<details>
<summary>1. Why does firing two concurrent `/auth/refresh` requests log the user out in a secure auth system?</summary>

Modern auth servers use **rotating refresh tokens** with **reuse detection**. Only the first `/auth/refresh` call succeeds via atomic Compare-And-Swap (CAS), marking `RT_1` as used and issuing `RT_2`. When the second concurrent request arrives milliseconds later with `RT_1`, the server assumes `RT_1` was stolen and replayed, so it revokes the entire token family and terminates the user's session.
</details>

<details>
<summary>2. Why should `inFlightRefresh = null` be inside the `finally` block of the producer promise rather than after `await` in each caller?</summary>

If each caller cleared `inFlightRefresh = null` after its `await`, Caller A could resume and clear a *different* `inFlightRefresh` that started later, or create subtle timing windows. Placing `finally { inFlightRefresh = null }` inside the single-flight producer guarantees it runs exactly once when that specific refresh call settles.
</details>

<details>
<summary>3. What happens if two browser tabs hit `401` at the exact same millisecond?</summary>

An in-memory `inFlightRefresh` variable only deduplicates requests within a single tab's JS heap. Across tabs, you can coordinate using `navigator.locks.request("auth_refresh", ...)` combined with `BroadcastChannel` (or a small server-side grace window of 5–10 seconds for the rotated token) so Tab 2 receives the refreshed token without sending a duplicate `RT_1`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add proactive pre-expiry refresh to `fetchWithAuth`</summary>

```pseudo
FUNCTION fetchWithAuth(url, options)
    IF tokenVault.getToken() IS NULL AND authMachine.status == AUTHENTICATED
        // Token expired locally; refresh proactively before wasting a 401 round trip
        refreshResult = CALL runSingleFlightRefresh()
        IF NOT refreshResult.ok -> RETURN synthetic401Response()
    END IF
    // Proceed with fetch + single 401 fallback
END FUNCTION
```
</details>

## 18. Summary

- Coalesce concurrent `401` responses into a single shared `inFlightRefresh` promise.
- Clear `inFlightRefresh` in `finally` inside the producer promise, and never intercept `/auth/refresh` itself.
- Retry each original request **at most once** after a successful refresh.
- Pair single-flight refresh with server-side [Atomic Refresh Rotation as CAS](../../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md) so rotating tokens never cause false-positive session revocations.

## 19. Further Reading

- [RFC 9700: OAuth 2.0 Security Best Current Practice (Refresh Token Rotation)](https://datatracker.ietf.org/doc/html/rfc9700)
- [MDN: Web Locks API (`navigator.locks`)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)

---

**Navigation:** [Previous: Token Storage Options & Trade-Offs](./01-token-storage-options-and-trade-offs.md) | [Section Index](./README.md) | [Next: Route Guards & Permission-Based UI](./03-route-guards-and-permission-based-ui.md)
