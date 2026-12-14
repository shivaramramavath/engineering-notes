# Auth State Machine in the Client

> **Intent:** Model client authentication as an explicit finite state machine (`BOOTSTRAPPING`, `AUTHENTICATED`, `REFRESHING`, `UNAUTHENTICATED`) so protected routes never flash before `/me` settles and concurrent transitions never corrupt session state.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Session Basics](../../auth/04-sessions/00-session-basics.md), [Trusting Client State](../../anti-patterns-and-decisions/05-trusting-client-state.md) |
| **Datastores** | Client State (In-Memory Store), Backend `/me` & `/auth/refresh` |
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

When a Single Page Application (SPA) loads in a fresh browser tab, JavaScript starts with zero in-memory user context, even if the browser holds an `HttpOnly` session or refresh cookie. During the 80–300 ms window while `GET /me` is in flight:

- If the app assumes the user is logged out (`user === null`), a signed-in user visiting `/dashboard` gets prematurely redirected to `/login?returnTo=/dashboard`, creating a jarring redirect loop or flash of login screen.
- If the app assumes the user is logged in based on a stale `localStorage` flag, a signed-out user briefly sees the protected `/dashboard` shell (and fires a burst of `401` API calls) before being kicked back to `/login`.
- Later, when an access token expires mid-session, multiple components may simultaneously dispatch `LOGOUT`, `REFRESH_START`, and `LOGIN_SUCCESS` actions, leaving `isAuthenticated: true` alongside `user: null` (an impossible boolean combination).

## 2. The Naive Approach (and Why It Fails)

```js
// Naive boolean flags allow impossible state combinations
const authState = {
  isLoading: true,
  isAuthenticated: false,
  isRefreshing: false,
  user: null,
};

async function initAuth() {
  // Bug 1: Router renders before initAuth settles; isAuthenticated is false -> redirects to /login
  const res = await fetch("/api/me");
  if (res.ok) {
    authState.user = await res.json();
    authState.isAuthenticated = true;
  }
  authState.isLoading = false;
}
```

**Why it fails:**
1. **Boolean explosion & impossible states:** Three booleans (`isLoading`, `isAuthenticated`, `isRefreshing`) produce $2^3 = 8$ combinations, half of which are invalid (e.g., `isAuthenticated: true` while `user: null`, or `isLoading: true` and `isRefreshing: true`).
2. **Flash of unauthenticated/protected content:** Route guards that check `!authState.isAuthenticated` without first checking `isLoading` redirect valid users to `/login` on every hard reload.
3. **Uncontrolled transitions:** A background `401` handler can set `isAuthenticated = false` right after a user completes login in a modal, overwriting the newer `AUTHENTICATED` state.

## 3. Forces and Constraints

- **Zero-flash startup:** Never render protected routes or redirect to `/login` while in `BOOTSTRAPPING`—show a neutral application shell or spinner until `/me` settles.
- **Total transition table:** Every `(currentState, event)` pair must either have an explicit, valid next state or be a deterministic no-op.
- **Single source of truth:** User profile, permissions, and session status live in one immutable state object rather than scattered booleans.
- **Network resilience:** Transient `5xx` or offline errors during `/me` should not silently destroy a valid session if the user can retry.

## 4. The Pattern

Replace loose boolean flags with an explicit **Finite State Machine (FSM)** with four mutually exclusive states:

- `BOOTSTRAPPING`: Initial state on app boot. Only a neutral shell/spinner renders.
- `AUTHENTICATED`: `/me` or `/login` succeeded; `user` is guaranteed non-null.
- `REFRESHING`: Access token expired (`401`); a single-flight refresh is in progress while preserving `user` context so UI does not unmount.
- `UNAUTHENTICATED`: Confirmed no active session; `user` is `null` and route guards may redirect to `/login`.

```mermaid
stateDiagram-v2
    [*] --> BOOTSTRAPPING
    BOOTSTRAPPING --> AUTHENTICATED: /me -> 200
    BOOTSTRAPPING --> UNAUTHENTICATED: /me -> 401
    AUTHENTICATED --> REFRESHING: Access token 401
    REFRESHING --> AUTHENTICATED: Refresh 200
    REFRESHING --> UNAUTHENTICATED: Refresh 401
    AUTHENTICATED --> UNAUTHENTICATED: Explicit logout / Cross-tab logout
    UNAUTHENTICATED --> AUTHENTICATED: Login / OAuth callback 200
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
ENUM AuthStatus { BOOTSTRAPPING, AUTHENTICATED, REFRESHING, UNAUTHENTICATED }

TRANSITIONS = {
    BOOTSTRAPPING:   { BOOTSTRAP_OK -> AUTHENTICATED, BOOTSTRAP_FAIL -> UNAUTHENTICATED },
    AUTHENTICATED:   { TOKEN_EXPIRED -> REFRESHING, LOGOUT -> UNAUTHENTICATED },
    REFRESHING:      { REFRESH_OK -> AUTHENTICATED, REFRESH_FAIL -> UNAUTHENTICATED, LOGOUT -> UNAUTHENTICATED },
    UNAUTHENTICATED: { LOGIN_OK -> AUTHENTICATED }
}

FUNCTION transition(state, event)
    nextStatus = TRANSITIONS[state.status][event.type]
    IF nextStatus IS NULL
        RETURN state   // Ignore invalid or stale event for current state
    END IF
    RETURN buildNextState(nextStatus, event.payload, state)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Auth Finite State Machine (ES2024+)
export const AuthStatus = Object.freeze({
  BOOTSTRAPPING: "BOOTSTRAPPING",
  AUTHENTICATED: "AUTHENTICATED",
  REFRESHING: "REFRESHING",
  UNAUTHENTICATED: "UNAUTHENTICATED",
});

const TRANSITIONS = Object.freeze({
  [AuthStatus.BOOTSTRAPPING]: {
    BOOTSTRAP_OK: (event) => ({ status: AuthStatus.AUTHENTICATED, user: event.user, error: null }),
    BOOTSTRAP_FAIL: (event) => ({ status: AuthStatus.UNAUTHENTICATED, user: null, error: event.error ?? null }),
  },
  [AuthStatus.AUTHENTICATED]: {
    TOKEN_EXPIRED: (_event, prev) => ({ status: AuthStatus.REFRESHING, user: prev.user, error: null }),
    LOGOUT: () => ({ status: AuthStatus.UNAUTHENTICATED, user: null, error: null }),
  },
  [AuthStatus.REFRESHING]: {
    REFRESH_OK: (event, prev) => ({ status: AuthStatus.AUTHENTICATED, user: event.user ?? prev.user, error: null }),
    REFRESH_FAIL: (event) => ({ status: AuthStatus.UNAUTHENTICATED, user: null, error: event.error ?? "session_expired" }),
    LOGOUT: () => ({ status: AuthStatus.UNAUTHENTICATED, user: null, error: null }),
  },
  [AuthStatus.UNAUTHENTICATED]: {
    LOGIN_OK: (event) => ({ status: AuthStatus.AUTHENTICATED, user: event.user, error: null }),
  },
});

export function createAuthMachine(initialState = { status: AuthStatus.BOOTSTRAPPING, user: null, error: null }) {
  let state = Object.freeze({ ...initialState });
  const listeners = new Set();

  function dispatch(event) {
    const handler = TRANSITIONS[state.status]?.[event.type];
    if (!handler) {
      return state; // Deterministic no-op for invalid transitions
    }
    const nextState = Object.freeze(handler(event, state));
    if (nextState.status === AuthStatus.AUTHENTICATED && !nextState.user) {
      throw new Error("Invariant violation: AUTHENTICATED state requires a non-null user");
    }
    state = nextState;
    for (const listener of listeners) listener(state);
    return state;
  }

  async function bootstrap(fetchMe) {
    if (state.status !== AuthStatus.BOOTSTRAPPING) return state;
    try {
      const res = await fetchMe();
      if (res.ok) {
        return dispatch({ type: "BOOTSTRAP_OK", user: res.user });
      }
      return dispatch({ type: "BOOTSTRAP_FAIL", error: res.status === 401 ? null : "bootstrap_error" });
    } catch {
      return dispatch({ type: "BOOTSTRAP_FAIL", error: "network_error" });
    }
  }

  return {
    getState: () => state,
    dispatch,
    bootstrap,
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}
```

### Step-by-Step Explanation

1. **`AuthStatus` enum:** Defines the four mutually exclusive states as frozen string constants, eliminating boolean flag combinations.
2. **`TRANSITIONS` lookup table:** Encodes every legal `(currentState, event.type)` transition. Any event that does not belong in the current state (e.g., `TOKEN_EXPIRED` arriving while already `UNAUTHENTICATED`) is safely ignored instead of corrupting state.
3. **Invariant enforcement:** Inside `dispatch`, transitioning to `AUTHENTICATED` without a `user` object throws immediately during development/testing, catching broken callers early.
4. **`REFRESHING` preserves `prev.user`:** While a token refresh is in flight, the UI keeps rendering the current user's shell rather than unmounting forms or flashing a spinner over the entire page.
5. **`bootstrap(fetchMe)`:** Accepts an injected `fetchMe` adapter so the FSM stays framework-agnostic and unit-testable without a DOM or network.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Browser as Browser Tab
    participant Router as Route Guard
    participant FSM as Auth State Machine
    participant API as Backend (/me, /refresh)

    Browser->>FSM: Initialize (status = BOOTSTRAPPING)
    FSM->>Router: Render neutral shell/spinner
    FSM->>API: GET /api/me (with HttpOnly cookie)
    alt Active session exists
        API-->>FSM: 200 OK { user, permissions }
        FSM->>FSM: dispatch(BOOTSTRAP_OK) -> AUTHENTICATED
        FSM->>Router: Notify -> Render protected route
    else No active session
        API-->>FSM: 401 Unauthorized
        FSM->>FSM: dispatch(BOOTSTRAP_FAIL) -> UNAUTHENTICATED
        FSM->>Router: Notify -> Redirect to /login?returnTo=...
    end
```

## 7. Data Model & Constraints Required

Client auth state is held in memory with strict structural invariants enforced per state:

```text
AuthState =
  | { status: "BOOTSTRAPPING",   user: null, error: null }
  | { status: "AUTHENTICATED",   user: UserProfile, error: null }
  | { status: "REFRESHING",      user: UserProfile, error: null }
  | { status: "UNAUTHENTICATED", user: null, error: string | null }

UserProfile = {
  id: string,
  email: string,
  tenantId: string,
  roles: string[],
  permissions: string[]
}
```

Backend `/me` endpoint contract supporting `BOOTSTRAPPING`:
- Returns `200 OK` with `Cache-Control: no-store` so browser/CDN caches never serve a stale user profile across logouts.
- Returns `401 Unauthorized` when no valid session/cookie exists.

## 8. Trace Tables (Naive vs Fixed)

**Naive (Boolean Flags):**

| Step | Event | `isLoading` | `isAuthenticated` | `user` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | App boots on `/invoices` | `true` | `false` | `null` | Guard checks `!isAuthenticated` -> redirects to `/login` |
| 2 | `GET /me` returns `200` | `false` | `true` | `{ id: 42 }` | User is already on `/login`; awkward bounce back or stuck |
| 3 | `401` fires after modal login | `false` | `false` | `{ id: 42 }` | Impossible state: `isAuthenticated=false` with non-null `user` |

**Fixed (Finite State Machine):**

| Step | Event | Current State | Next State | `user` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | App boots on `/invoices` | `BOOTSTRAPPING` | `BOOTSTRAPPING` | `null` | Guard renders neutral spinner; no redirect |
| 2 | `GET /me` returns `200` | `BOOTSTRAPPING` | `AUTHENTICATED` | `{ id: 42 }` | Guard renders `/invoices` cleanly |
| 3 | Stale `401` fires after login | `AUTHENTICATED` | `REFRESHING` | `{ id: 42 }` | Preserves `user`; single-flight refresh resolves cleanly |

## 9. Round Trips, Locks & Consistency Level

- **Startup round trips:** 1 (`GET /api/me`) before resolving `BOOTSTRAPPING`.
- **In-memory synchronization:** JavaScript's single-threaded event loop makes synchronous `dispatch()` transitions atomic; no locks are needed for state transitions, though network refresh calls require [Single-Flight Token Refresh](./02-single-flight-token-refresh.md).
- **Consistency:** Eventual with respect to server revocation (detected on next API call `401` or cross-tab broadcast).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`GET /me` returns `500` or times out** | Naive code treats `500` as `UNAUTHENTICATED` and wipes session | Distinguish `401` (unauthenticated) from `5xx`/network error; offer a "Retry" button on a neutral error shell |
| **Stale `BOOTSTRAP_FAIL` arrives after manual login** | Could log user out right after they logged in | `TRANSITIONS[AUTHENTICATED]` has no `BOOTSTRAP_FAIL` handler, so stale bootstrap results are ignored |
| **Protected route mounts during `BOOTSTRAPPING`** | Fires premature API calls that all return `401` | Gate the entire protected router subtree on `status === AUTHENTICATED || status === REFRESHING` |
| **User logs out while `/refresh` is in flight** | Refresh `200` arrives after logout and re-authenticates user | Include `LOGOUT` transition from `REFRESHING` -> `UNAUTHENTICATED`; `TRANSITIONS[UNAUTHENTICATED]` ignores `REFRESH_OK` |

## 11. Security & Privacy Notes

- **Never trust `BOOTSTRAPPING` defaults:** Defaulting to `AUTHENTICATED` leaks protected UI layout and triggers unauthorized API calls.
- **No sensitive PII in `localStorage`:** Keep `UserProfile` in memory only; fetch fresh from `/me` on reload so revoked roles/permissions take effect immediately.
- **Cache-Control:** Ensure `/me` responds with `Cache-Control: no-store, private` so shared proxies or browser back-forward cache (`bfcache`) never leak a previous user's profile.

## 12. Datastore Variants

| Store / Environment | Pattern / Implementation | Key Caveat |
| :--- | :--- | :--- |
| **Client State (Vanilla JS / Redux / Zustand)** | Discriminated union state + pure reducer `TRANSITIONS` table | Avoid spreading partial flags; always replace state object wholesale |
| **XState / Robot** | Declarative statechart with `invoke` service for `/me` | Great for complex MFA/step-up sub-states, adds bundle size |
| **React Query / TanStack Query** | `useQuery(['me'])` drives `BOOTSTRAPPING` via `isPending` | Must disable `retry` on `401` so `BOOTSTRAPPING` does not stall for 6 seconds |
| **SSR + Hydration (Next.js / Remix)** | Server resolves `/me` and hydrates `AUTHENTICATED` or `UNAUTHENTICATED` | Eliminates `BOOTSTRAPPING` spinner on initial load, but still needs `REFRESHING` on client |
| **PostgreSQL / Redis (Backend `/me`)** | Session lookup by `HttpOnly` cookie hash or JWT `sub` | Must return `roles`/`permissions` freshly queried or short-TTL cached |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Initial boot with valid cookie | Start in `BOOTSTRAPPING`, mock `/me` -> `200` | Transitions to `AUTHENTICATED`; `user` populated; no `/login` flash |
| Initial boot with expired/missing cookie | Start in `BOOTSTRAPPING`, mock `/me` -> `401` | Transitions to `UNAUTHENTICATED`; `user === null` |
| Logout during in-flight refresh | State `REFRESHING`, dispatch `LOGOUT`, then `REFRESH_OK` | `LOGOUT` moves to `UNAUTHENTICATED`; late `REFRESH_OK` is ignored |
| Invalid transition guard | State `UNAUTHENTICATED`, dispatch `TOKEN_EXPIRED` | Remains `UNAUTHENTICATED` (no-op) |

## 14. When NOT to Use It

- **Purely static or public marketing sites:** No protected routes or authenticated user state exist.
- **Server-rendered multi-page apps (MPAs) with full-page reloads:** The server evaluates session cookies before rendering HTML on every navigation, so there is no client `BOOTSTRAPPING` phase.

## 15. Related Patterns

- [Token Storage Options & Trade-Offs](./01-token-storage-options-and-trade-offs.md)
- [Single-Flight Token Refresh](./02-single-flight-token-refresh.md)
- [Route Guards & Permission-Based UI](./03-route-guards-and-permission-based-ui.md)
- [Multi-Tab Sync & Logout Everywhere](./04-multi-tab-sync-and-logout-everywhere.md)
- [Session Basics](../../auth/04-sessions/00-session-basics.md)

## 16. Interview Questions

<details>
<summary>1. Why should a SPA never render protected routes or redirect to `/login` while in `BOOTSTRAPPING`?</summary>

During `BOOTSTRAPPING`, the client does not yet know whether an `HttpOnly` session cookie is valid. Redirecting immediately flashes `/login` for authenticated users and breaks deep links (`returnTo`), while rendering protected routes flashes private layout and fires a burst of `401` API requests for unauthenticated users. Showing a neutral shell until `/me` settles prevents both failure modes.
</details>

<details>
<summary>2. Why should `REFRESHING` preserve the `user` object instead of clearing it?</summary>

Clearing `user` during a background token refresh unmounts the user's active view (including unsaved form inputs, scroll position, and modal state) and flashes a full-page loader. Keeping `user` intact during `REFRESHING` makes silent token rotation invisible to the user unless the refresh actually fails.
</details>

<details>
<summary>3. How does a state machine prevent a race condition between `LOGOUT` and an in-flight `REFRESH_OK`?</summary>

Because transitions are keyed by `(currentState, eventType)`. Once `LOGOUT` moves the machine from `REFRESHING` to `UNAUTHENTICATED`, the `UNAUTHENTICATED` state has no transition for `REFRESH_OK`. When the stale refresh response resolves later, the machine ignores it instead of flipping the user back to `AUTHENTICATED`.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Extend the FSM to support an `MFA_REQUIRED` state</summary>

```pseudo
// Add MFA_REQUIRED state between UNAUTHENTICATED/BOOTSTRAPPING and AUTHENTICATED
TRANSITIONS[UNAUTHENTICATED].LOGIN_MFA_REQUIRED = MFA_REQUIRED
TRANSITIONS[MFA_REQUIRED].MFA_VERIFY_OK = AUTHENTICATED
TRANSITIONS[MFA_REQUIRED].LOGOUT = UNAUTHENTICATED
// Ensure MFA_REQUIRED stores a short-lived challengeToken, not full user permissions
```
</details>

## 18. Summary

- Model client auth as four mutually exclusive states: `BOOTSTRAPPING`, `AUTHENTICATED`, `REFRESHING`, and `UNAUTHENTICATED`.
- Never render protected routes or redirect to `/login` during `BOOTSTRAPPING`; render a neutral shell until `/me` settles.
- Use a strict transition table so stale async events (`REFRESH_OK` after `LOGOUT`, `BOOTSTRAP_FAIL` after `LOGIN_OK`) are safely ignored.
- Preserve `user` during `REFRESHING` so silent token rotation does not unmount active UI.

## 19. Further Reading

- [MDN: Finite State Machines in UI](https://developer.mozilla.org/en-US/docs/Glossary/State_machine)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Token Storage Options & Trade-Offs](./01-token-storage-options-and-trade-offs.md)
