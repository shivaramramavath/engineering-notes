# Frontend Async Checklist

> **Intent:** Prevent stale UI overwrites, boolean state bugs, refresh storms, and unrecoverable mutation errors by combining explicit state machines, request cancellation, single-flight auth refresh, and optimistic rollback.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Module Index](./README.md), [UI State Machines](../frontend/00-foundations/01-ui-state-machines.md) |
| **Datastores** | Client State (In-Memory / Store), Browser `AbortController`, `BroadcastChannel` |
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
Browser applications juggle overlapping network requests, rapid typing, tab switching, expiring access tokens, optimistic UI edits, and background polling. Without disciplined async coordination, users see stale search results overwrite newer ones, impossible UI states (`isLoading: true` and `error: 'Failed'` simultaneously), cascading `/auth/refresh` failures that log them out, and silent data loss on `409`/`412` conflicts.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Boolean soup, no cancellation, uncoordinated 401 refresh
let isLoading = false;
let error = null;
let results = [];

async function onSearchInputNaive(query) {
  isLoading = true;
  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
    if (res.status === 401) {
      await fetch('/api/auth/refresh', { method: 'POST' }); // Fires N times in parallel!
    }
    results = await res.json(); // Slow response for "re" overwrites fast response for "react"!
  } catch (err) {
    error = err.message; // Forgot to reset isLoading or clear stale results
  }
}
```
**Why the naive approach breaks:**
- **Out-of-order response race:** Typing `"react"` triggers requests for `"r"`, `"re"`, `"rea"`, `"reac"`, `"react"`. If `"re"` resolves after `"react"`, the UI renders stale `"re"` results.
- **Boolean soup:** Separate `isLoading`, `isSuccess`, `isError` booleans allow `2^3 = 8` combinations, half of which are invalid.
- **Refresh token storm:** When 5 dashboard widgets hit `401` simultaneously, 5 parallel `/auth/refresh` calls race against single-use refresh token rotation, revoking the user's session.
- **Wasted background polling:** Polling continues when the browser tab is hidden, draining battery and hammering APIs.

## 3. Forces and Constraints
- **Single source of truth for UI phase:** Model async lifecycles as a discriminated union (`IDLE | LOADING | SUCCESS | ERROR`), never independent booleans.
- **Latest-wins cancellation:** Cancel superseded in-flight requests via `AbortController` and guard state updates with a monotonic request ID.
- **Single-flight refresh:** Coalesce all concurrent `401` responses onto **one** shared `/auth/refresh` promise.
- **Optimistic safety:** Snapshot previous client state before applying optimistic mutations and roll back cleanly on `4xx`/`5xx`; surface Reload vs Overwrite on `409`/`412`.

## 4. The Pattern
Apply the **5-Point Frontend Async Checklist**:
- [ ] UI modeled as explicit state machine (`IDLE | LOADING | SUCCESS | ERROR`), not boolean soup.
- [ ] Search/tab fetches use **debounce + cancellation token** (latest-wins).
- [ ] Concurrent `401`s share **1 single-flight `/auth/refresh`**.
- [ ] Optimistic mutations snapshot previous state & roll back on `4xx`/`5xx`.
- [ ] `409`/`412` conflicts offer Reload vs Overwrite UX; polling pauses when tab hidden.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LOADING: fetch() / mutate()
    LOADING --> SUCCESS: 2xx (latest requestId)
    LOADING --> ERROR: 4xx/5xx (non-abort)
    LOADING --> LOADING: superseded (AbortController.abort)
    ERROR --> LOADING: retry()
    SUCCESS --> LOADING: refetch()
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
STATE_MACHINE AsyncView
    STATES: IDLE, LOADING, SUCCESS(data), ERROR(message)
END STATE_MACHINE

FUNCTION createSingleFlightRefresh(refreshFn)
    inFlight = NULL
    RETURN FUNCTION ensureFreshSession()
        IF inFlight IS NULL THEN
            inFlight = CALL refreshFn() FINALLY { inFlight = NULL }
        END IF
        RETURN AWAIT inFlight
    END FUNCTION
END FUNCTION

FUNCTION createLatestWinsSearcher(fetchFn, debounceMs)
    timer = NULL
    activeController = NULL
    latestSeq = 0
    // Debounce, abort previous controller, ignore stale seq on resolve
END FUNCTION
```

### Clean JavaScript Implementation
```js
// 1. Single-flight /auth/refresh coordinator
export function createSingleFlightRefresh(refreshRequest) {
  let inflightRefresh = null;

  return function refreshOnce() {
    if (!inflightRefresh) {
      inflightRefresh = Promise.resolve()
        .then(() => refreshRequest())
        .finally(() => {
          inflightRefresh = null;
        });
    }
    return inflightRefresh;
  };
}

// 2. Debounced + AbortController latest-wins search controller
export function createSearchController({ fetchSearch, onStateChange, debounceMs = 250 }) {
  let timerId = null;
  let activeController = null;
  let seq = 0;

  return {
    search(query) {
      clearTimeout(timerId);
      if (activeController) activeController.abort();

      if (!query.trim()) {
        onStateChange({ status: 'IDLE', data: null, error: null });
        return;
      }

      onStateChange({ status: 'LOADING', data: null, error: null });
      const requestSeq = ++seq;

      timerId = setTimeout(async () => {
        activeController = new AbortController();
        try {
          const data = await fetchSearch(query, { signal: activeController.signal });
          if (requestSeq === seq) {
            onStateChange({ status: 'SUCCESS', data, error: null });
          }
        } catch (err) {
          if (err?.name === 'AbortError') return;
          if (requestSeq === seq) {
            onStateChange({ status: 'ERROR', data: null, error: err.message });
          }
        }
      }, debounceMs);
    },
    destroy() {
      clearTimeout(timerId);
      if (activeController) activeController.abort();
    },
  };
}

// 3. Optimistic mutation with rollback & 409/412 conflict branching
export async function applyOptimisticMutation({
  getState,
  setState,
  optimisticPatch,
  sendMutation,
  onConflict,
}) {
  const snapshot = structuredClone(getState());
  setState(optimisticPatch(snapshot));

  try {
    const serverResult = await sendMutation();
    return { ok: true, data: serverResult };
  } catch (err) {
    setState(snapshot); // Roll back on any 4xx/5xx
    if (err?.status === 409 || err?.status === 412) {
      onConflict({ currentLocal: optimisticPatch(snapshot), serverState: err.serverState });
      return { ok: false, conflict: true };
    }
    throw err;
  }
}
```

### Step-by-Step Explanation
1. **`createSingleFlightRefresh`**: Stores the active promise in `inflightRefresh`. If 5 API calls fail with `401` at `t=0`, all 5 await the same promise; `.finally()` clears the slot only after settlement.
2. **`createSearchController`**: Debounces keystrokes (`250ms`), aborts any previous `AbortController`, and checks `requestSeq === seq` before transitioning to `SUCCESS` or `ERROR` so late responses never overwrite newer queries.
3. **`AbortError` filtering**: Aborted requests return early without flashing an `ERROR` banner.
4. **`applyOptimisticMutation`**: Captures `structuredClone(getState())` before mutating UI state, rolls back to `snapshot` on error, and delegates `409`/`412` to a Reload vs Overwrite conflict handler.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant W1 as Widget 1
    participant W2 as Widget 2
    participant Auth as Single-Flight Refresh
    participant API as Backend API

    par Parallel Dashboard Loads
        W1->>API: GET /metrics (expired token)
        W2->>API: GET /profile (expired token)
    end
    API-->>W1: 401 Unauthorized
    API-->>W2: 401 Unauthorized
    W1->>Auth: refreshOnce()
    W2->>Auth: refreshOnce() (joins existing promise!)
    Auth->>API: POST /auth/refresh (1 single call)
    API-->>Auth: 200 OK (New Access + Rotated Refresh Token)
    Auth-->>W1: Resolved
    Auth-->>W2: Resolved
    W1->>API: Retry GET /metrics -> 200 OK
    W2->>API: Retry GET /profile -> 200 OK
```

## 7. Data Model & Constraints Required
```js
// Canonical Client State Shape (Discriminated Union)
export const INITIAL_ASYNC_STATE = {
  status: 'IDLE', // 'IDLE' | 'LOADING' | 'SUCCESS' | 'ERROR'
  data: null,
  error: null,
  conflict: null, // { localDraft, serverVersion, serverData } when 409/412 occurs
};
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Out-of-order search `"re"` vs `"react"`):**
| Step | Action | Network | UI `results` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User types `"re"` | Req 1 sent (slow: 600ms) | `[]` | Loading |
| 2 | User types `"react"` | Req 2 sent (fast: 100ms) | `[]` | Loading |
| 3 | Req 2 resolves | — | `["React"]` | Correct briefly |
| 4 | Req 1 resolves | — | `["Redux", "Redis"]` | **Stale overwrite!** |

**Fixed (Debounce + `AbortController` + `seq`):**
| Step | Action | Network | UI `status` / `data` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User types `"re"` | Debounce pending | `LOADING` | No request yet |
| 2 | User types `"react"` | Timer resets; Req 2 sent (`seq=2`) | `LOADING` | Only 1 request sent |
| 3 | Req 2 resolves (`seq=2 === seq`) | — | `SUCCESS`, `["React"]` | Always consistent |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1 per keystroke + N parallel `/auth/refresh` calls.
- **Fixed round trips:** 1 debounced search request + **1** single-flight `/auth/refresh` across all concurrent `401`s.
- **Consistency level:** Eventual UI consistency with monotonic latest-wins ordering and deterministic rollback on mutation failure.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Infinite `401` retry loop** | Retried request still returns `401` after refresh | Allow at most **1** refresh-and-retry per request; on second `401`, transition auth state to `LOGGED_OUT`. |
| **Background tab polling** | `setInterval` keeps firing while user switched tabs | Listen to `document.visibilitychange`; pause polling when `document.hidden === true` and trigger one immediate refresh on focus. |
| **Multi-tab refresh race** | Tab A and Tab B both refresh a rotated token simultaneously | Coordinate refresh across tabs using `navigator.locks.request('auth-refresh', ...)` or `BroadcastChannel`. |
| **Optimistic rollback clobbers newer edit** | User edits Item B while Item A's mutation fails | Snapshot and roll back per-entity (`byId[id]`), not the entire global store. |

## 11. Security & Privacy Notes
- **Never trust client state:** Optimistic UI is purely a latency illusion; the server must still validate permissions, prices, and `version` / `If-Match`.
- **In-memory access tokens:** Prefer `HttpOnly; Secure; SameSite` cookies for refresh tokens and short-lived in-memory access tokens over `localStorage` to limit XSS blast radius.

## 12. Datastore Variants
| Layer | Pattern / Mechanism | Key Caveat |
| :--- | :--- | :--- |
| **Client State (Vanilla / Reducer)** | Discriminated union `{ status, data, error }` | Never store redundant booleans (`isLoading && isError`). |
| **TanStack Query / SWR** | Built-in request deduplication, `AbortSignal`, `onMutate` rollback | Still configure `retry: false` on `4xx` and pause `refetchIntervalInBackground: false`. |
| **Browser Locks / Multi-Tab** | `navigator.locks` + `BroadcastChannel` | Fallback gracefully if `navigator.locks` is unavailable in restricted iframes. |
| **Server API** | Return `ETag` / `version` + `409`/`412` | Without server `ETag` or `version`, Reload vs Overwrite UX cannot detect lost updates. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Fast typing search | Type `"a"`, `"ab"`, `"abc"` within 50ms | Only `"abc"` hits the network; `"ab"` never overwrites |
| Concurrent `401` storm | Fire 5 parallel requests with expired token | `/auth/refresh` is called **once**; all 5 requests retry and succeed |
| Optimistic failure | Toggle like offline (`500` / network error) | UI toggles on immediately, then rolls back to unliked on failure |
| `409` edit conflict | Submit stale `version = 1` when server is at `version = 2` | Mutation rolls back and opens Reload vs Overwrite prompt |
| Hidden tab | Set `document.hidden = true` | Polling timer pauses until tab becomes visible |

## 14. When NOT to Use It
- **Irreversible destructive actions:** Do not use optimistic UI for "Delete Account" or "Wire Transfer"; show an explicit `LOADING` spinner and wait for server confirmation.
- **Simple static pages:** A single mount-time fetch without search, polling, or mutations does not need debounce or optimistic rollback.

## 15. Related Patterns
- [UI State Machines](../frontend/00-foundations/01-ui-state-machines.md)
- [Latest-Wins and Cancellation](../frontend/01-data-fetching/02-latest-wins-and-cancellation.md)
- [Search-As-You-Type Debounce and Cancel](../frontend/01-data-fetching/04-search-as-you-type-debounce-and-cancel.md)
- [Single-Flight Token Refresh](../frontend/03-auth-in-the-client/02-single-flight-token-refresh.md)
- [Optimistic Update and Rollback](../frontend/02-mutations/00-optimistic-update-and-rollback.md)
- [Conflict Handling 409/412 UI](../frontend/02-mutations/02-conflict-handling-409-412-ui.md)

## 16. Interview Questions
<details>
<summary>1. Why is `AbortController` alone sometimes insufficient without a sequence counter (`requestSeq`)?</summary>
If a fetch already resolved its headers/body right as `.abort()` was called, or if a custom transport doesn't propagate `AbortSignal` synchronously, checking `requestSeq === seq` guarantees a superseded promise can never commit stale state.
</details>

<details>
<summary>2. What happens if 5 API calls receive `401` at the same time and you don't use single-flight refresh?</summary>
All 5 calls invoke `/auth/refresh`. With refresh token rotation, the first call succeeds and invalidates the old refresh token; calls 2–5 fail reuse detection, which revokes the entire token family and unexpectedly logs the user out.
</details>

<details>
<summary>3. How should the UI handle a `409` or `412` conflict after an optimistic mutation?</summary>
Roll back the optimistic state, preserve the user's unsaved draft in a conflict banner, and offer **Reload** (discard local edits, adopt server state) or **Overwrite** (retry `PUT`/`PATCH` with the server's latest `ETag`/`version`).
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Visibility-aware poller</summary>
Write a JavaScript helper that polls `fetchFn` every `intervalMs` only while `document.hidden` is `false`.

```js
export function startVisibilityPoller(fetchFn, intervalMs) {
  let timer = null;
  const tick = async () => {
    if (!document.hidden) await fetchFn();
  };
  const sync = () => {
    clearInterval(timer);
    if (!document.hidden) {
      tick();
      timer = setInterval(tick, intervalMs);
    }
  };
  document.addEventListener('visibilitychange', sync);
  sync();
  return () => {
    clearInterval(timer);
    document.removeEventListener('visibilitychange', sync);
  };
}
```
</details>

## 18. Summary
- Replace boolean soup with an explicit `IDLE | LOADING | SUCCESS | ERROR` state machine.
- Pair debounce + `AbortController` + sequence check for latest-wins search/tab fetches.
- Coalesce concurrent `401`s into 1 single-flight `/auth/refresh`, roll back optimistic mutations on `4xx`/`5xx`, handle `409`/`412` with Reload vs Overwrite, and pause polling when hidden.

## 19. Further Reading
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN: Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)

---

**Navigation:** [Previous: Race-Condition Checklist](./02-race-condition-checklist.md) | [Section Index](./README.md) | [Next: Auth Flow Checklist](./04-auth-flow-checklist.md)
