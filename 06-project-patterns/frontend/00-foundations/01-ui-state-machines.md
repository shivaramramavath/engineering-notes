# UI State Machines (Idle, Loading, Success, Error)

> **Intent:** Replace boolean flag soup (`isLoading && !isError && data != null`) with an explicit finite state machine so impossible states cannot render.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Frontend |
| **Prerequisites** | [Server State vs Client State vs URL State](./00-server-state-vs-client-state-vs-url-state.md) |
| **Datastores** | Client State (Tagged Union / State Machine) |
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

Async UI components commonly track request progress with three or four independent booleans: `isLoading`, `isError`, `isSuccess`, plus `data` and `error`. With 3 booleans and 2 nullable fields, there are $2^5 = 32$ possible combinations—most of which are nonsensical (e.g., `isLoading: true` AND `isError: true` AND `data: [...]`).

In production, forgetting to reset `isError = false` before a retry causes the UI to render a spinner *above* a stale error banner, or renders an empty-state screen while the request is still in flight.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: boolean flag soup
const state = {
  isLoading: false,
  isError: false,
  data: null,
  errorMessage: null,
};

async function fetchOrders() {
  state.isLoading = true;
  // BUG 1: Forgot to reset state.isError = false and state.errorMessage = null!
  try {
    const res = await fetch("/api/orders");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    state.data = await res.json();
    // BUG 2: What if a second fetch fails? state.data still has old orders while isError = true!
  } catch (err) {
    state.isError = true;
    state.errorMessage = err.message;
  } finally {
    state.isLoading = false;
  }
}
```

**Why this fails:**
- **Impossible states are representable:** Nothing in the data structure prevents `isLoading && isError` or `isError && data !== null` from existing simultaneously.
- **Forgotten flag resets:** Every new event handler (`retry`, `reset`, `revalidate`) must remember to manually clear every other flag. Miss one, and the UI gets stuck in a hybrid state.
- **Implicit transitions:** Any function can mutate `state.isLoading = false` even when the machine wasn't in a loading state.

## 3. Forces and Constraints

- **Mutual Exclusivity:** At any instant, the UI must be in *exactly one* primary state (`IDLE`, `LOADING`, `SUCCESS`, or `ERROR`).
- **Explicit Transitions:** Only valid `(currentState, event) -> nextState` transitions should be allowed; invalid events (like `RESOLVE` while `IDLE`) must be ignored or rejected.
- **Payload Scoping:** `data` only exists in `SUCCESS` (or optionally during background `REVALIDATING`); `status` and `message` only exist in `ERROR`.
- **Revalidation UX:** When refreshing already-loaded data (`SUCCESS -> LOADING` or `REVALIDATING`), you often want to keep displaying the previous `data` while showing a subtle indicator rather than wiping the screen with a full skeleton.

## 4. The Pattern

Model the async UI lifecycle as a **tagged union (discriminated union)** controlled by a pure `transition(state, event)` reducer.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LOADING: SUBMIT / FETCH
    LOADING --> SUCCESS: 2xx Response
    LOADING --> ERROR: 4xx / 5xx / Timeout
    ERROR --> LOADING: RETRY
    SUCCESS --> LOADING: REVALIDATE
```

Because `state.kind` is a single string discriminant, the UI switches on `state.kind` exhaustively and cannot accidentally render `ERROR` and `LOADING` simultaneously.

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// Tagged union state
STATE = { kind: "IDLE" }
      | { kind: "LOADING" }
      | { kind: "SUCCESS", data: Payload }
      | { kind: "ERROR", status: Integer, message: String }

FUNCTION transition(state: STATE, event: EVENT) -> STATE
    MATCH (state.kind, event.type)
        CASE ("IDLE", "FETCH"):
            RETURN { kind: "LOADING" }
        CASE ("ERROR", "RETRY"):
            RETURN { kind: "LOADING" }
        CASE ("SUCCESS", "REVALIDATE"):
            RETURN { kind: "LOADING" }
        CASE ("LOADING", "RESOLVE"):
            RETURN { kind: "SUCCESS", data: event.data }
        CASE ("LOADING", "REJECT"):
            RETURN { kind: "ERROR", status: event.status, message: event.message }
        CASE (_, "RESET"):
            RETURN { kind: "IDLE" }
        DEFAULT:
            RETURN state   // Ignore invalid transitions
    END MATCH
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Pure finite state machine for async UI lifecycles (zero dependencies)

export const initialState = Object.freeze({ kind: "IDLE" });

export function transition(state, event) {
  switch (state.kind) {
    case "IDLE": {
      if (event.type === "FETCH" || event.type === "SUBMIT") {
        return { kind: "LOADING" };
      }
      return state;
    }

    case "LOADING": {
      if (event.type === "RESOLVE") {
        return { kind: "SUCCESS", data: event.data };
      }
      if (event.type === "REJECT") {
        return {
          kind: "ERROR",
          status: event.status ?? 0,
          message: event.message ?? "Unexpected error",
        };
      }
      if (event.type === "RESET") {
        return initialState;
      }
      return state;
    }

    case "SUCCESS": {
      if (event.type === "REVALIDATE") {
        return { kind: "LOADING" };
      }
      if (event.type === "RESET") {
        return initialState;
      }
      return state;
    }

    case "ERROR": {
      if (event.type === "RETRY") {
        return { kind: "LOADING" };
      }
      if (event.type === "RESET") {
        return initialState;
      }
      return state;
    }

    default:
      return state;
  }
}

export function createAsyncController(fetcher, onStateChange) {
  let state = initialState;

  function dispatch(event) {
    const next = transition(state, event);
    if (next !== state) {
      state = next;
      onStateChange(state);
    }
    return state;
  }

  async function run(input) {
    const startEvent = state.kind === "ERROR"
      ? { type: "RETRY" }
      : state.kind === "SUCCESS"
        ? { type: "REVALIDATE" }
        : { type: "FETCH" };

    dispatch(startEvent);
    try {
      const data = await fetcher(input);
      dispatch({ type: "RESOLVE", data });
    } catch (err) {
      dispatch({
        type: "REJECT",
        status: err.status ?? 0,
        message: err.message ?? "Request failed",
      });
    }
  }

  return {
    getState: () => state,
    run,
    reset: () => dispatch({ type: "RESET" }),
  };
}
```

### Step-by-Step Explanation
1. **Tagged union (`state.kind`):** Each state object carries only the fields valid for that state. `IDLE` and `LOADING` have no `data` or `error`; `SUCCESS` has `data`; `ERROR` has `status` and `message`.
2. **Pure `transition(state, event)`:** Given the current state and an event, it returns the next state without side effects. Invalid transitions (such as `RESOLVE` arriving while `IDLE` after a `RESET`) are safely ignored by `return state`.
3. **Automatic cleanup:** Transitioning from `ERROR` to `LOADING` on `RETRY` returns a fresh `{ kind: "LOADING" }` object, guaranteeing `status` and `message` are wiped automatically.
4. **`createAsyncController`:** Wraps `dispatch` and `fetcher`, notifying subscribers only when `next !== state`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant C as AsyncController
    participant M as State Machine
    participant API as Backend API

    U->>C: Click "Load Orders"
    C->>M: dispatch(FETCH) from IDLE
    M-->>U: state = { kind: "LOADING" } (render spinner)
    C->>API: GET /api/orders
    API-->>C: 503 Service Unavailable
    C->>M: dispatch(REJECT, status=503) from LOADING
    M-->>U: state = { kind: "ERROR", status: 503, message } (render Retry)

    U->>C: Click "Retry"
    C->>M: dispatch(RETRY) from ERROR
    M-->>U: state = { kind: "LOADING" } (error automatically cleared)
    C->>API: GET /api/orders
    API-->>C: 200 OK [orders]
    C->>M: dispatch(RESOLVE, data) from LOADING
    M-->>U: state = { kind: "SUCCESS", data } (render list)
```

## 7. Data Model & Constraints Required

```sql
-- Client-side tagged union contract (enforced via state.kind discriminant)
-- State 1: { kind: "IDLE" }
-- State 2: { kind: "LOADING" }
-- State 3: { kind: "SUCCESS", data: JSONB }
-- State 4: { kind: "ERROR", status: INTEGER, message: TEXT }
--
-- Invariant:
--   CHECK (kind IN ('IDLE', 'LOADING', 'SUCCESS', 'ERROR'))
--   CHECK (kind = 'SUCCESS' IMPLIES data IS NOT NULL)
--   CHECK (kind = 'ERROR'   IMPLIES message IS NOT NULL)
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Boolean Flag Soup):**
| Step | Action | `isLoading` | `isError` | `data` | Rendered UI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Initial | `false` | `false` | `null` | Empty |
| 2 | Fetch fails (503) | `false` | `true` | `null` | Error banner |
| 3 | User clicks Retry (forgot `isError = false`) | `true` | `true` | `null` | **Bug:** Spinner + Error banner together! |
| 4 | Retry succeeds | `false` | `true` | `[...]` | **Bug:** Data + Error banner together! |

**Fixed (Finite State Machine):**
| Step | Action | Event | `state.kind` | Payload | Rendered UI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Initial | — | `IDLE` | — | Idle CTA |
| 2 | Fetch starts | `FETCH` | `LOADING` | — | Spinner |
| 3 | Fetch fails (503) | `REJECT` | `ERROR` | `status: 503` | Error banner + Retry |
| 4 | User clicks Retry | `RETRY` | `LOADING` | — | Spinner only (error wiped) |
| 5 | Retry succeeds | `RESOLVE` | `SUCCESS` | `data: [...]` | Data list only |

## 9. Round Trips, Locks & Consistency Level

- **Network Round Trips:** Unchanged by the state machine itself (1 per fetch/retry), but prevents accidental double-submission if `SUBMIT` is ignored while `state.kind === "LOADING"`.
- **Concurrency:** Synchronous single-threaded state transitions in JS; pair with [Latest-Wins & Cancellation](../01-data-fetching/02-latest-wins-and-cancellation.md) if multiple `FETCH` calls can overlap.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Double-click on Submit** | Second click fires `SUBMIT` while `LOADING` | `transition` ignores `SUBMIT` when `state.kind === "LOADING"`, blocking duplicate requests at the UI layer. |
| **Late response after `RESET`** | Component resets to `IDLE`, then old promise resolves | `IDLE` ignores `RESOLVE` because `RESOLVE` is only valid from `LOADING`. |
| **Blank screen during `REVALIDATE`** | `SUCCESS -> LOADING` hides existing list | Add a `REVALIDATING` state (or `isRefreshing` sub-flag inside `SUCCESS`) that keeps `data` visible while showing a subtle top progress bar. |
| **Empty array `[]` in `SUCCESS`** | `SUCCESS` with `data: []` looks like a bug if no empty state exists | Treat `data.length === 0` as a view branch inside `SUCCESS` ("No orders yet"), not as `IDLE` or `ERROR`. |

## 11. Security & Privacy Notes

- **Error message sanitization:** In `REJECT`, never render raw stack traces, SQL errors, or internal hostnames from `500` responses; map `5xx` to a generic user-safe message while logging the correlation `requestId` for support.

## 12. Datastore Variants

- **Client State (Vanilla JS / React `useReducer`):** Implement `transition(state, event)` directly as a reducer function.
- **Client State (XState / Robot):** Use formal statecharts when you also need hierarchical states, parallel regions, or invoked actors with automatic `AbortController` cleanup.
- **Client State (TanStack Query):** Exposes `status: "pending" | "error" | "success"` plus `fetchStatus: "fetching" | "paused" | "idle"`—an orthogonal two-machine model that separates cached data availability from active network activity.

## 13. Test Checklist

- [ ] `transition(IDLE, FETCH)` returns `{ kind: "LOADING" }`.
- [ ] `transition(LOADING, SUBMIT)` is a no-op (prevents double-submit).
- [ ] `transition(ERROR, RETRY)` clears `status` and `message` and returns `{ kind: "LOADING" }`.
- [ ] `transition(IDLE, RESOLVE)` is ignored (late response after `RESET` cannot corrupt `IDLE`).
- [ ] UI renders distinct, non-overlapping views for `IDLE`, `LOADING`, `SUCCESS` (including empty `[]`), and `ERROR`.

## 14. When NOT to Use It

- **Purely synchronous toggles** (like a single checkbox or accordion `open: boolean`) where there are only 2 valid states and no async transitions.

## 15. Related Patterns

- [Server State vs Client State vs URL State](./00-server-state-vs-client-state-vs-url-state.md)
- [Latest-Wins and Cancellation](../01-data-fetching/02-latest-wins-and-cancellation.md)
- [Retry and Backoff UI](../01-data-fetching/06-retry-and-backoff-ui.md)
- [Auth State Machine](../03-auth-in-the-client/00-auth-state-machine.md)

## 16. Interview Questions

1. **How many states can 4 independent booleans represent vs a 4-state tagged union?**
   <details><summary>Answer</summary>4 booleans create $2^4 = 16$ combinations (12 of which are invalid or ambiguous). A 4-variant tagged union has exactly 4 valid states, making impossible states unrepresentable.</details>
2. **How do you support "stale-while-revalidate" without losing the previous data when transitioning from `SUCCESS`?**
   <details><summary>Answer</summary>Either add a 5th state `{ kind: "REVALIDATING", data }` entered via `SUCCESS + REVALIDATE`, or keep `state.kind === "SUCCESS"` with a nested `isRefreshing: true` field so the UI continues rendering `data` while showing a subtle spinner.</details>
3. **Why does `transition(IDLE, RESOLVE)` return `IDLE` instead of throwing?**
   <details><summary>Answer</summary>In async UIs, late network responses or cancelled timers can arrive after a user resets or navigates away. Ignoring invalid transitions makes the machine resilient to out-of-order events without crashing the UI.</details>

## 17. Exercises

1. Extend the `transition` function to support a `REVALIDATING` state that preserves `data` when `SUCCESS` receives `REVALIDATE`.
2. Write unit tests asserting every invalid `(state, event)` pair is a pure no-op.

## 18. Summary

- Replace boolean flag soup (`isLoading`, `isError`, `isSuccess`) with a tagged union (`IDLE | LOADING | SUCCESS | ERROR`).
- Drive all state changes through a pure `transition(state, event)` function.
- Impossible states become unrepresentable, and retries/resets automatically clean up stale fields.

## 19. Further Reading

- [XState: Finite State Machines & Statecharts](https://stately.ai/docs/state-machines-and-statecharts)
- [Kent C. Dodds: Stop using `isLoading` booleans](https://kentcdodds.com/blog/stop-using-isloading-booleans)

---
**Navigation:** [Previous: Server State vs Client State vs URL State](./00-server-state-vs-client-state-vs-url-state.md) | [Section Index](./README.md) | [Next: Where Validation Lives](./02-where-validation-lives.md)
