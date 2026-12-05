# Frontend Patterns Q&A

> **Intent:** Eliminate client-side async race conditions by coalescing concurrent `401` token refreshes into a single-flight promise and enforcing latest-wins cancellation on search-as-you-type.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md), [Search-as-You-Type Debounce & Cancel](../frontend/01-data-fetching/04-search-as-you-type-debounce-and-cancel.md) |
| **Datastores** | Client State (In-Memory Promise Cache / `AbortController`), HTTP API |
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

Modern SPAs fire multiple parallel HTTP requests on page load and rapid keystrokes in search bars, creating two notorious frontend race conditions:
1. **Refresh Token Reuse False Positives (Self-Logout):** A dashboard mounts and fires `GET /me`, `GET /notifications`, and `GET /orders` simultaneously. The short-lived access token just expired, so all 3 return `401`. If all 3 independently call `POST /auth/refresh` with refresh token `R1`, the first rotates `R1 -> R2`, while the second sends the already-consumed `R1`—triggering backend reuse detection and revoking the user's entire session!
2. **Out-of-Order Search Results (Stale Overwrite):** A user types `"re"` (slow 600 ms response) then `"react"` (fast 120 ms response). Without cancellation or sequence guards, `"react"` renders first and then `"re"` arrives late and overwrites the UI with stale results.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive 1: Every 401 triggers its own /refresh call
async function apiFetchNaive(url) {
  let res = await fetch(url);
  if (res.status === 401) {
    await fetch("/auth/refresh", { method: "POST" }); // 3 concurrent 401s = 3 /refresh calls!
    res = await fetch(url);
  }
  return res.json();
}

// Naive 2: Firing search on every keystroke without debounce or AbortController
async function onSearchInputNaive(query, setResults) {
  const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  const data = await res.json();
  setResults(data.items); // Slow earlier response overwrites newer results!
}
```

**Why it fails:**
- **Parallel `/refresh` destroys rotating sessions:** Under refresh token rotation, `R1` is single-use. The second concurrent `/refresh` call looks like a stolen token replay to the backend.
- **Unbounded search storms & stale UI:** Every keystroke hits the backend, and network jitter reorders responses so the UI shows results for a query the user already deleted.

## 3. Forces and Constraints

- **Single-Flight Coalescing:** Any number of concurrent `401` responses must share one in-flight `refreshPromise` and clear it in `finally`.
- **No Infinite Retry Loops:** If the retried request *still* returns `401` after a fresh token, or if `/refresh` itself returns `401`, fail immediately and transition to logged-out state.
- **Responsive Search UX:** Debounce typing (~300 ms), cancel superseded requests via `AbortController`, and track a monotonic `requestSeq` so even an un-aborted late response is ignored.

## 4. The Pattern

1. **Single-Flight Refresh Gate:** Store `let refreshInFlight = null` in the HTTP client module. On `401`, if `refreshInFlight` is non-null, `await` it; otherwise assign `refreshInFlight = doRefresh().finally(() => { refreshInFlight = null; })`.
2. **Debounced + Canceled + Sequenced Search:** Wait 300 ms after the last keystroke, abort the previous `AbortController`, increment `latestSeq`, and only commit state if `seq === latestSeq` and the error is not `AbortError`.

```mermaid
flowchart TD
    C1["Call 1: 401"] --> Gate{"refreshInFlight != null?"}
    C2["Call 2: 401"] --> Gate
    C3["Call 3: 401"] --> Gate
    Gate -->|"First arrives"| Ref["POST /auth/refresh (R1 -> R2)"]
    Gate -->|"Others wait"| Ref
    Ref -->|"Success"| Retry["All 3 retry with new access token"]
    Ref -->|"401 / Fail"| Logout["Clear session & redirect to /login"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
STATE refreshInFlight = NULL

FUNCTION authFetch(httpClient, url, options)
    res = httpClient.send(url, options)
    IF res.status != 401 THEN RETURN res

    IF refreshInFlight == NULL THEN
        refreshInFlight = httpClient.post("/auth/refresh")
            .FINALLY(() => refreshInFlight = NULL)
    END IF

    ok = AWAIT refreshInFlight
    IF NOT ok THEN THROW SessionExpiredError()
    RETURN httpClient.send(url, options) // retry once
END FUNCTION
```

### Clean JavaScript Implementation

```js
// 1. Single-Flight Auth Fetch Client (ES2024+, zero dependencies)
export function createAuthClient(fetchImpl = fetch, onSessionExpired = () => {}) {
  let refreshInFlight = null;

  async function refreshSingleFlight() {
    if (!refreshInFlight) {
      refreshInFlight = (async () => {
        const res = await fetchImpl("/auth/refresh", {
          method: "POST",
          credentials: "include",
        });
        if (!res.ok) {
          onSessionExpired();
          throw new Error("SESSION_EXPIRED");
        }
        return true;
      })().finally(() => {
        refreshInFlight = null;
      });
    }
    return refreshInFlight;
  }

  return async function authFetch(url, options = {}) {
    const res = await fetchImpl(url, { ...options, credentials: "include" });
    if (res.status !== 401) return res;

    await refreshSingleFlight();
    // Retry original request exactly once (avoid infinite 401 loop)
    return fetchImpl(url, { ...options, credentials: "include" });
  };
}

// 2. Search-as-You-Type Controller (Debounce + AbortController + Latest-Wins)
export function createSearchController(fetchImpl = fetch, delayMs = 300) {
  let timerId = null;
  let activeController = null;
  let latestSeq = 0;

  return {
    search(query, { onResults, onError, onLoading }) {
      clearTimeout(timerId);
      if (activeController) {
        activeController.abort();
        activeController = null;
      }

      const trimmed = query.trim();
      if (!trimmed) {
        latestSeq += 1;
        onLoading(false);
        onResults([]);
        return;
      }

      const seq = ++latestSeq;
      onLoading(true);

      timerId = setTimeout(async () => {
        const controller = new AbortController();
        activeController = controller;

        try {
          const res = await fetchImpl(
            `/api/search?q=${encodeURIComponent(trimmed)}`,
            { signal: controller.signal }
          );
          if (!res.ok) throw new Error(`HTTP_${res.status}`);
          const data = await res.json();

          // Latest-wins guard in case response resolved right before abort
          if (seq === latestSeq) {
            onResults(data.items);
          }
        } catch (err) {
          if (err.name === "AbortError") return; // Expected cancellation
          if (seq === latestSeq) onError(err);
        } finally {
          if (seq === latestSeq) onLoading(false);
        }
      }, delayMs);
    },

    dispose() {
      clearTimeout(timerId);
      activeController?.abort();
    },
  };
}
```

### Step-by-Step Explanation
1. **`refreshInFlight` promise sharing:** The first `401` creates the `/auth/refresh` promise and stores it in `refreshInFlight`. Concurrent `401` calls await that exact same promise instead of firing duplicate `/refresh` requests.
2. **`.finally(() => { refreshInFlight = null; })`:** Guarantees the gate resets whether `/refresh` succeeds or fails, preventing a permanently stuck client.
3. **Single retry (`authFetch`):** After `refreshSingleFlight()` resolves, the original request is retried once. If it still returns `401` (e.g., revoked permissions), the caller receives `401` instead of looping infinitely.
4. **Triple-layer search protection:**
   - `clearTimeout` debounces rapid keystrokes for 300 ms.
   - `activeController.abort()` cancels any in-flight HTTP request at the browser/network layer.
   - `seq === latestSeq` discards any response that raced past `abort()`, and `AbortError` is silently ignored so canceled requests never flash an error banner.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant UI as Dashboard Components
    participant Client as authFetch (Single-Flight)
    participant API as Backend API (/me, /orders)
    participant Auth as POST /auth/refresh

    par 3 Parallel Mount Calls
        UI->>Client: GET /me
        UI->>Client: GET /orders
        UI->>Client: GET /notifications
    end
    Client->>API: 3 requests with expired AT1
    API-->>Client: 3x 401 Unauthorized
    Note over Client: Call 1 sets refreshInFlight.<br/>Calls 2 & 3 await same promise!
    Client->>Auth: 1x POST /auth/refresh (R1)
    Auth-->>Client: 200 OK (Sets AT2, rotates R1 -> R2)
    Client->>API: Retry /me, /orders, /notifications with AT2
    API-->>Client: 3x 200 OK
    Client-->>UI: All 3 resolve cleanly
```

## 7. Data Model & Constraints Required

```js
// Client-side state shapes (no SQL required on client)
const AuthClientState = {
  refreshInFlight: null, // Promise<boolean> | null
};

const SearchControllerState = {
  timerId: null,          // number | null
  activeController: null, // AbortController | null
  latestSeq: 0,           // monotonically increasing integer
};
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (3 concurrent `401`s without single-flight):**

| Step | Request 1 (`/me`) | Request 2 (`/orders`) | Backend Refresh Token | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Gets `401` | Gets `401` | Active = `R1` | Both need refresh |
| 2 | Calls `/refresh` with `R1` | Calls `/refresh` with `R1` | `R1` rotated to `R2` for Req 1 | Req 1 succeeds |
| 3 | Retries `/me` | Req 2's `/refresh` hits server with `R1` | **Reuse detected! Session revoked!** | **User logged out!** |

**Fixed (Single-Flight Refresh):**

| Step | Request 1 (`/me`) | Request 2 (`/orders`) | Backend Refresh Token | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Gets `401`, creates `refreshInFlight` | Gets `401`, awaits `refreshInFlight` | Active = `R1` | Only 1 `/refresh` sent |
| 2 | `/refresh` rotates `R1 -> R2` | Still awaiting | Active = `R2` | `refreshInFlight` resolves |
| 3 | Retries `/me` with `AT2` | Retries `/orders` with `AT2` | Active = `R2` | **Both succeed cleanly** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** $N$ `/refresh` calls for $N$ concurrent `401`s; $K$ search requests for $K$ keystrokes.
- **Fixed round trips:** Exactly **1** `/refresh` call per expiry window; **1** search call per pause >= 300 ms.
- **Locking / Consistency:** JavaScript's single-threaded event loop makes `if (!refreshInFlight)` atomic within a single browser tab. Across *multiple* tabs, coordinate via `navigator.locks.request("auth-refresh", ...)` or `BroadcastChannel` so two tabs don't race on the same `HttpOnly` refresh cookie.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Multi-tab concurrent refresh** | Tab A and Tab B both get `401` and send `R1` | Wrap `refreshSingleFlight` in Web Locks API (`navigator.locks.request`) when available |
| **User clears search box** | Debounce timer still pending for old query | Clear timer, abort controller, increment `latestSeq`, and immediately set `results = []` |
| **Component unmounts mid-search** | `onResults` updates unmounted component | Call `controller.dispose()` in cleanup (`useEffect` return) |
| **Body stream already consumed on retry** | Retrying a `POST` `Request` fails if body was a one-shot stream | Pass plain serializable options or clone `Request` before first send |

## 11. Security & Privacy Notes

- **Store refresh tokens in `HttpOnly`, `Secure`, `SameSite=Lax` cookies** rather than `localStorage` so XSS cannot exfiltrate them.
- **Clear sensitive cached UI data on `onSessionExpired()`:** Wipe in-memory query caches (e.g., TanStack Query `queryClient.clear()`) on logout so the next user on a shared machine cannot glimpse previous data.
- **Never trust client-side route guards for security:** UI permission checks only improve UX; the backend must enforce authorization on every API call.

## 12. Datastore Variants

| Datastore / Environment | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Browser Single Tab** | Module-level `refreshInFlight` promise | Resets on page reload (expected) |
| **Browser Multi-Tab** | `navigator.locks.request("token-refresh", fn)` + `BroadcastChannel` | Prevents two open tabs from tripping backend refresh-token reuse detection |
| **React / TanStack Query** | `queryKey` + `signal` passed to `fetch` | TanStack Query automatically aborts stale `queryFn` calls via `signal` |
| **React Native / Mobile** | Single-flight interceptor in `axios` / `fetch` wrapper | App backgrounding can pause timers; handle network-reconnect errors separately from `401` |
| **Client State (Redux/Zustand)** | Store only `status: 'authenticated' \| 'unauthenticated'`, never raw refresh token | Keep tokens out of Redux DevTools / persisted storage |
| **URL State (Search)** | Sync `?q=` via `history.replaceState` after debounce | Avoid pushing a history entry per keystroke |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent `401` burst | Fire 5 parallel `authFetch` calls returning `401` | `/auth/refresh` called **exactly once**; all 5 retry and return `200` |
| Refresh failure (`401`) | `/auth/refresh` returns `401` | `onSessionExpired` called once; `refreshInFlight` reset to `null` |
| Rapid typing | Type `"a"`, `"ab"`, `"abc"` within 100 ms | Only `"abc"` triggers a network request after 300 ms |
| Out-of-order responses | Mock `"re"` taking 500 ms, `"react"` taking 50 ms | UI shows `"react"` results; `"re"` is aborted/ignored |

## 14. When NOT to Use It

- **Client-side-only filtering of <200 already-loaded items:** Debouncing 300 ms feels sluggish when filtering an in-memory array; filter synchronously without network calls.
- **Non-rotating, stateless bearer tokens (if you don't use refresh tokens):** Single-flight refresh only applies when a refresh flow exists.

## 15. Related Patterns

- [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md)
- [Multi-Tab Sync and Logout Everywhere](../frontend/03-auth-in-the-client/04-multi-tab-sync-and-logout-everywhere.md)
- [Search-as-You-Type Debounce & Cancel](../frontend/01-data-fetching/04-search-as-you-type-debounce-and-cancel.md)
- [Auth Flows Q&A](./04-auth-flows-qa.md)

## 16. Interview Questions

<details>
<summary>1. Why does rotating refresh tokens on the backend require single-flight refresh on the frontend?</summary>
If 3 concurrent API calls get `401` and all send the same `R1` to `/refresh`, the first rotates `R1 -> R2` and the second triggers server-side reuse detection and revokes the user's session. Single-flight coalesces them into 1 `/refresh` call.
</details>

<details>
<summary>2. How do you prevent race conditions in search-as-you-type?</summary>
Debounce input (~300 ms), cancel previous in-flight requests via `AbortController`, and ignore any stale responses using a monotonic request sequence number (`seq === latestSeq`).
</details>

<details>
<summary>3. What happens if two browser tabs both hit `401` at the exact same millisecond?</summary>
In-memory `refreshInFlight` is per-tab, so both tabs would send `R1`. Use the browser's `navigator.locks.request("auth-refresh", ...)` (Web Locks API) to serialize refresh calls across tabs, or add a short server-side grace window (e.g., 5–10s) for `R1` if single-use strictness permits.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add Web Locks API (`navigator.locks`) to `refreshSingleFlight` for multi-tab safety</summary>

```pseudo
FUNCTION refreshAcrossTabs(doRefresh)
    IF navigator.locks EXISTS THEN
        RETURN navigator.locks.request("auth_refresh_lock", ASYNC () => {
            // Optionally check a timestamp in sessionStorage/BroadcastChannel
            // to skip refreshing if another tab just refreshed < 5s ago
            RETURN AWAIT doRefresh()
        })
    END IF
    RETURN AWAIT doRefresh()
END FUNCTION
```
</details>

## 18. Summary

- **Single-flight `refreshInFlight`:** Coalesces concurrent `401`s into one `/auth/refresh` call so rotating refresh tokens don't trigger false reuse-detection logouts.
- **Triple-guard search-as-you-type:** Combine 300 ms debounce + `AbortController` + monotonic `latestSeq` to eliminate both request storms and stale-response overwrites.
- **Reset state in `finally` and `dispose`:** Prevent stuck promises and unmounted-component memory leaks.

## 19. Further Reading

- [MDN: `AbortController`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN: Web Locks API (`navigator.locks`)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [OAuth 2.0 for Browser-Based Applications (IETF BCP)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps)

---

**Navigation:** [Previous: Idempotency & Consistency Q&A](./02-idempotency-and-consistency-qa.md) | [Section Index](./README.md) | [Next: Auth Flows Q&A](./04-auth-flows-qa.md)
