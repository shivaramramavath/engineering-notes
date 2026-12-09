# Using Zustand Stores Outside React

- **Topic**: `13-state-management`
- **React version**: React 19.3 (React 18+ `useSyncExternalStore`, React 19 `use`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `zustand/vanilla` is ~600 bytes gzipped with zero React dependency; React Compiler 1.0 auto-memoizes `model/` hooks and `ui/` components, while imperative `.getState()` / `.subscribe()` calls live outside the compiler's component scope.

---

## 1. Concept Overview

Zustand is not just a React hook library—its core is a **framework-agnostic vanilla store** (`createStore` from `zustand/vanilla`). Every React store created with `create` wraps that same vanilla engine, exposing three imperative methods directly on the store object:

- `store.getState()` — synchronously reads the latest snapshot without subscribing.
- `store.setState(partial, replace?)` — updates state and notifies all listeners (both React components and non-React subscribers).
- `store.subscribe(listener)` — registers a callback that runs on every state change and returns an `unsubscribe` function.

Why does this matter? Real applications have **non-React boundaries**: HTTP client interceptors attaching auth tokens, WebSocket message handlers, global keyboard shortcut managers, analytics loggers, and background timers. Trying to force those into React `useEffect` hooks creates fragile lifecycles and stale closures.

```text
┌───────────────────────────────────────────────────────────────────────┐
│                         Application Boundaries                        │
├──────────────────────────────┬────────────────────────────────────────┤
│       Non-React Layers       │              React Layers              │
│  api/httpClient.ts           │  model/useSessionViewModel.ts          │
│  api/wsClient.ts             │    └── useStore(sessionStore, sel)     │
│  state/keyboardShortcuts.ts  │  ui/SessionBanner.tsx                  │
│    │                         │    └── pure props only (NO store!)     │
│    ▼                         │                                        │
│  sessionStore.getState()     │                                        │
│  sessionStore.setState()     │                                        │
│  sessionStore.subscribe()    │                                        │
└──────────────┬───────────────┴────────────────────┬───────────────────┘
               │                                    │
               └──────────▶ state/sessionStore ◀────┘
                        (zustand/vanilla createStore)
```

In our layered architecture:
- **`state/`** owns the `createStore` instance.
- **`api/`** may read/update `state/` via a typed port or `.getState()`/`.setState()` in interceptors and socket handlers.
- **`model/`** bridges the vanilla store into React using `useStore(store, selector)` from `zustand`.
- **`ui/`** **never** imports `sessionStore` or `zustand`—it only receives plain props from `model/`.

---

## 2. Key Mechanics & Architecture

1. **`createStore` (`zustand/vanilla`) vs `create` (`zustand`)**:
   - `createStore<T>()((set, get, store) => ...)` returns a plain `StoreApi<T>` object with `{ getState, getInitialState, setState, subscribe }`. It has **no React dependency** and can run in Node, Web Workers, or Vitest without a DOM.
   - `create<T>()(...)` calls `createStore` internally and wraps it in a React hook (`useStore(api, selector)`), while attaching `getState`, `setState`, `subscribe`, and `getInitialState` as static properties on the hook function.
2. **Reading at Call Time vs Stale Closures**:
   - Calling `sessionStore.getState().token` inside an async `fetch` interceptor always reads the *current* token at the moment the request fires—never a stale closure captured when a component mounted.
3. **Fine-Grained Non-React Subscriptions with `subscribeWithSelector`**:
   - Raw `store.subscribe(fn)` fires on *every* state change. Wrapping the store with `subscribeWithSelector` from `zustand/middleware` adds a 3-argument overload: `store.subscribe(selector, callback, { equalityFn, fireImmediately })`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `.getState()` and `.setState()` execute synchronously at call time, outside React's render phase. |
| **Batching Semantics** | Multiple `.setState()` calls inside a React event handler batch via React 19 automatic batching; calls in `setTimeout`/WebSocket callbacks trigger React updates synchronously/microtask-batched per React 19 `useSyncExternalStore` scheduling. |
| **StrictMode Behavior** | Imperative subscriptions registered in `model/` `useEffect` must return `unsubscribe()` so StrictMode's double-invoke mount/cleanup does not leak duplicate listeners. |
| **React Compiler Impact** | React Compiler 1.0 ignores non-React `.ts` files (`state/`, `api/`); inside `model/` hooks, it memoizes derived values returned from `useStore` selectors. |

---

## 3. Real-World Code Examples

### Example 1: Basic Vanilla Store + `api/` Interceptor (No React)

```ts
// state/authStore.ts
import { createStore } from "zustand/vanilla";

export interface AuthState {
  accessToken: string | null;
  expiresAt: number | null;
  setSession: (token: string, expiresAt: number) => void;
  clearSession: () => void;
}

export const authStore = createStore<AuthState>()((set) => ({
  accessToken: null,
  expiresAt: null,
  setSession: (accessToken, expiresAt) => set({ accessToken, expiresAt }),
  clearSession: () => set({ accessToken: null, expiresAt: null }),
}));
```

```ts
// api/httpClient.ts
import { authStore } from "../state/authStore";

export async function authorizedFetch(input: string, init?: RequestInit): Promise<Response> {
  // Read fresh token at request time—never a stale closure
  const { accessToken } = authStore.getState();

  const headers = new Headers(init?.headers);
  if (accessToken) {
    headers.set("Authorization", `Bearer ${accessToken}`);
  }

  const response = await fetch(input, { ...init, headers });
  if (response.status === 401) {
    authStore.getState().clearSession();
  }
  return response;
}
```

### Example 2: Bridging Vanilla Store to `model/` and Pure `ui/`

```ts
// model/useAuthViewModel.ts
import { useStore } from "zustand";
import { authStore } from "../state/authStore";

export function useAuthViewModel() {
  const isAuthenticated = useStore(authStore, (s) => s.accessToken !== null);
  const clearSession = useStore(authStore, (s) => s.clearSession);

  return {
    isAuthenticated,
    onSignOut: clearSession,
  };
}
```

```tsx
// ui/AuthStatusBar.tsx — UI ONLY: zero zustand, zero state/ imports
interface AuthStatusBarProps {
  isAuthenticated: boolean;
  onSignOut: () => void;
}

export function AuthStatusBar({ isAuthenticated, onSignOut }: AuthStatusBarProps) {
  return (
    <header aria-label="Session status">
      {isAuthenticated ? (
        <button type="button" onClick={onSignOut}>
          Sign out
        </button>
      ) : (
        <span>Guest mode</span>
      )}
    </header>
  );
}
```

### Example 3: Fine-Grained Subscription with `subscribeWithSelector`

```ts
// state/telemetryStore.ts
import { createStore } from "zustand/vanilla";
import { subscribeWithSelector } from "zustand/middleware";

interface TelemetryState {
  connectionStatus: "connected" | "disconnected";
  lastPingMs: number;
  setStatus: (status: "connected" | "disconnected") => void;
  recordPing: (ms: number) => void;
}

export const telemetryStore = createStore<TelemetryState>()(
  subscribeWithSelector((set) => ({
    connectionStatus: "disconnected",
    lastPingMs: 0,
    setStatus: (connectionStatus) => set({ connectionStatus }),
    recordPing: (lastPingMs) => set({ lastPingMs }),
  }))
);

// Non-React analytics listener: fires ONLY when connectionStatus changes, ignoring recordPing
export const stopStatusAudit = telemetryStore.subscribe(
  (s) => s.connectionStatus,
  (nextStatus, prevStatus) => {
    console.info(`[telemetry] ${prevStatus} -> ${nextStatus}`);
  }
);
```

```text
Output:
(recordPing(42) called -> no log)
[telemetry] disconnected -> connected
```

### Example 4: Failure Mode — Calling `setState` Inside a Non-React `subscribe` Listener Unconditionally

```ts
// ✗ BAD: Unconditional setState inside subscribe triggers infinite recursion
const unsubscribe = authStore.subscribe((state) => {
  if (!state.accessToken) {
    // Calling setState even when already cleared notifies subscribers again!
    authStore.setState({ expiresAt: null });
  }
});
```

```ts
// ✓ GOOD: Guard with a selector or equality check before mutating
const unsubscribe = telemetryStore.subscribe(
  (s) => s.connectionStatus,
  (status) => {
    if (status === "disconnected" && telemetryStore.getState().lastPingMs !== 0) {
      telemetryStore.setState({ lastPingMs: 0 });
    }
  }
);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `authStore` inside `ui/Header.tsx` | Violates `ui/` layer boundary; couples presentational JSX to Zustand and breaks isolated UI tests. | Subscribe in `model/useAuthViewModel.ts` via `useStore(authStore, selector)` and pass plain props to `ui/`. |
| Calling `useAuthStore()` inside an async `fetch` helper | React hooks throw `Invalid hook call` outside component/hook render. | Call `authStore.getState()` at execution time. |
| Capturing `const token = authStore.getState().token` at module top level | Captures the initial `null` value forever; never updates after login. | Call `authStore.getState().token` *inside* the function/callback that needs it. |
| Registering `store.subscribe(...)` inside a `model/` component without cleanup | Leaks duplicate listeners on unmount and StrictMode double-mount. | Always return the `unsubscribe` function from `useEffect`, or register app-lifetime listeners once at bootstrap. |
| Mutating `store.getState().items.push(x)` directly | Mutates state in place; `Object.is` sees the same reference, so subscribers never re-render. | Always update immutably via `store.setState((s) => ({ items: [...s.items, x] }))`. |
| Using `create()` when a store is only ever accessed outside React | Pulls React hook bindings into non-React modules unnecessarily. | Use `createStore` from `zustand/vanilla` and pair with `useStore` in `model/` when needed. |

---

## 5. React Internals: Beneath the Abstraction

Inside React, `useStore(api, selector)` delegates directly to React's built-in `useSyncExternalStore(api.subscribe, () => selector(api.getState()), () => selector(api.getInitialState()))`.

- **Outside React**: `api.subscribe` simply adds your listener to a `Set<StateListener>`. When `api.setState` computes `nextState`, if `!Object.is(nextState, previousState)`, Zustand iterates over that `Set` synchronously and invokes every listener with `(nextState, previousState)`.
- **Inside React**: One of those listeners is React's internal `handleStoreChange` callback created by `useSyncExternalStore`. It re-runs `selector(api.getState())`, compares the result with `Object.is`, and schedules a fiber re-render on the component's lane only if the selected slice changed.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking**: Importing `createStore` from `zustand/vanilla` in `api/` or Web Workers avoids bundling React bindings in non-UI worker chunks.
- **Zero React Re-renders for Non-React Subscribers**: `store.subscribe(selector, cb)` runs in plain JavaScript without touching React's Fiber tree, making it ideal for logging, WebSocket heartbeats, or canvas/WebGL loops.
- **React Compiler 1.0**: Because `useStore` takes a selector, React Compiler preserves the selector call and memoizes the resulting JSX in `ui/` when props haven't changed.

---

## 7. Accessibility (a11y) & Usability

When non-React events (like a WebSocket disconnect or session expiry in `api/httpClient.ts`) update a store, `model/` translates that state into accessible `ui/` props:
- Expose a boolean `isSessionExpired` prop to `ui/` so `ui/` renders an `aria-live="assertive"` alert banner or moves focus to a re-authentication dialog (`role="dialog"`, `aria-modal="true"`).
- Never trigger browser `alert()` from `api/` or `state/`—let `ui/` render accessible, keyboard-navigable feedback.

---

## 8. Testing & Verification Patterns

```ts
// state/authStore.test.ts — Pure Vitest, zero React, zero DOM
import { describe, it, expect, beforeEach } from "vitest";
import { authStore } from "./authStore";

describe("authStore (vanilla)", () => {
  beforeEach(() => {
    authStore.setState(authStore.getInitialState(), true);
  });

  it("updates and clears session outside React", () => {
    authStore.getState().setSession("tok_123", 999999);
    expect(authStore.getState().accessToken).toBe("tok_123");

    authStore.getState().clearSession();
    expect(authStore.getState().accessToken).toBeNull();
  });
});
```

```tsx
// ui/AuthStatusBar.test.tsx — Props-only UI test, zero Zustand
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { AuthStatusBar } from "./AuthStatusBar";

describe("AuthStatusBar", () => {
  it("calls onSignOut when authenticated", async () => {
    const onSignOut = vi.fn();
    render(<AuthStatusBar isAuthenticated={true} onSignOut={onSignOut} />);
    await userEvent.click(screen.getByRole("button", { name: /sign out/i }));
    expect(onSignOut).toHaveBeenCalledOnce();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Zustand v3/v4** | Custom subscription shims; `zustand/vanilla` existed as `create.js` / `vanilla.js`. | Upgrade to React 18+ and Zustand v5 to use native `useSyncExternalStore`. |
| **React 18 + Zustand v4** | `useStore(vanillaStore, selector)` stabilized; `subscribeWithSelector` middleware added. | Replace custom `useEffect` store listeners with `useStore`. |
| **React 19.3 + Zustand v5.1** | `useStore` uses `getInitialState()` for SSR hydration; `createStore` in `zustand/vanilla` is first-class. | Ensure `useStore` selectors return stable references (or use `useShallow`); no legacy shims needed. |

---

## 10. Security & Hardening

- **Never log `getState()` blindly**: If `authStore` holds tokens or PII, avoid `console.log(authStore.getState())` in `subscribe` telemetry listeners—select only non-sensitive metadata (`isAuthenticated: Boolean(s.accessToken)`).
- **401 Clearing**: Clearing auth state inside `api/httpClient.ts` on `401 Unauthorized` prevents stale authenticated UI from lingering after token revocation.

---

## 11. Real-World Case Study

In a real-time trading dashboard, a WebSocket client (`api/quoteSocket.ts`) receives 50 price ticks per second. Instead of storing ticks in React state or dispatching through Context:
1. `state/quoteStore.ts` uses `createStore` with `subscribeWithSelector`.
2. `api/quoteSocket.ts` calls `quoteStore.getState().applyTick(tick)` directly on each socket message.
3. A non-React risk-alert service (`state/riskMonitor.ts`) subscribes via `quoteStore.subscribe((s) => s.marginRatio, checkMarginThreshold)` without triggering any React renders.
4. `model/useQuoteRowViewModel.ts` subscribes a single row to `(s) => s.quotesBySymbol[symbol]`, passing plain formatted strings to `ui/QuoteRow.tsx`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `create` from `zustand` and `createStore` from `zustand/vanilla`?</summary>

`createStore` returns a plain `StoreApi` object (`getState`, `setState`, `subscribe`, `getInitialState`) with zero React dependency. `create` calls `createStore` under the hood and wraps it in a React hook so components/view-models can call `useMyStore(selector)` directly.

</details>

<details>
<summary>2. How do you read Zustand state inside an Axios or `fetch` interceptor?</summary>

Call `authStore.getState().accessToken` inside the request interceptor function. Never call a React hook (`useAuthStore`) inside an interceptor, and never read `getState()` once at module initialization time (which creates a stale closure).

</details>

<details>
<summary>3. Why should `ui/` components never call `store.getState()` or `useStore(store)`?</summary>

Importing stores into `ui/` couples presentational components to global state, making them harder to reuse, impossible to test with plain props, and prone to hidden side effects. Keep store subscriptions in `model/` view-models and pass plain props to `ui/`.

</details>

<details>
<summary>4. How do you listen to changes on a single field outside React?</summary>

Wrap the store creator in `subscribeWithSelector` from `zustand/middleware`, then call `store.subscribe((s) => s.field, (next, prev) => { ... })`. Without `subscribeWithSelector`, `store.subscribe` fires on every state update regardless of which field changed.

</details>

<details>
<summary>5. Does `store.setState` inside a `setTimeout` or WebSocket handler update React components?</summary>

Yes. `useStore` registers React's `useSyncExternalStore` listener via `store.subscribe`. Any `store.setState` call—whether from React, a timer, or a WebSocket—notifies that listener and schedules a re-render for components whose selected slice changed.

</details>

<details>
<summary>6. What happens if you mutate `store.getState().list.push(item)` directly?</summary>

Nothing re-renders. Zustand compares the previous and next state references using `Object.is`. Mutating in place keeps the same reference, so listeners are not notified (or selectors see identical references). Always use `store.setState` with immutable updates.

</details>

<details>
<summary>7. How do you avoid memory leaks when subscribing outside React?</summary>

Store the `unsubscribe` function returned by `store.subscribe(...)`. If the subscription is scoped to a feature or view-model lifecycle, call `unsubscribe()` in `useEffect` cleanup; if it is app-wide, register it once at app bootstrap (avoiding duplicate registration on HMR).

</details>

<details>
<summary>8. How does `useStore` in Zustand v5 handle SSR initial state?</summary>

`useStore` passes `() => selector(api.getInitialState())` as the third (`getServerSnapshot`) argument to React's `useSyncExternalStore`, ensuring server rendering and initial client hydration read the deterministic initial snapshot.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Vanilla Feature-Flag Store Read by an API Helper</summary>

Create `state/flagStore.ts` using `createStore` with `{ darkCharts: boolean; toggleDarkCharts: () => void }` and a plain TS helper `getChartTheme()` that reads `flagStore.getState().darkCharts` without React.

**Solution:**
```ts
// state/flagStore.ts
import { createStore } from "zustand/vanilla";

export interface FlagState {
  darkCharts: boolean;
  toggleDarkCharts: () => void;
}

export const flagStore = createStore<FlagState>()((set) => ({
  darkCharts: false,
  toggleDarkCharts: () => set((s) => ({ darkCharts: !s.darkCharts })),
}));

export function getChartTheme(): "dark" | "light" {
  return flagStore.getState().darkCharts ? "dark" : "light";
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Expose Vanilla Store State to a Pure UI Component via `model/`</summary>

Write `model/useFlagViewModel.ts` using `useStore` and `ui/ThemeToggleButton.tsx` accepting only `{ isDark: boolean; onToggle: () => void }`.

**Solution:**
```ts
// model/useFlagViewModel.ts
import { useStore } from "zustand";
import { flagStore } from "../state/flagStore";

export function useFlagViewModel() {
  const isDark = useStore(flagStore, (s) => s.darkCharts);
  const onToggle = useStore(flagStore, (s) => s.toggleDarkCharts);
  return { isDark, onToggle };
}
```

```tsx
// ui/ThemeToggleButton.tsx
interface ThemeToggleButtonProps {
  isDark: boolean;
  onToggle: () => void;
}

export function ThemeToggleButton({ isDark, onToggle }: ThemeToggleButtonProps) {
  return (
    <button type="button" aria-pressed={isDark} onClick={onToggle}>
      {isDark ? "Switch to light charts" : "Switch to dark charts"}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Subscribe to Cart Count Changes Outside React</summary>

Use `subscribeWithSelector` on a vanilla `cartStore` so `document.title` updates whenever `items.length` changes, without firing when `couponCode` changes.

**Solution:**
```ts
// state/cartTitleSync.ts
import { createStore } from "zustand/vanilla";
import { subscribeWithSelector } from "zustand/middleware";

interface CartState {
  items: string[];
  couponCode: string | null;
  addItem: (id: string) => void;
  setCoupon: (code: string) => void;
}

export const cartStore = createStore<CartState>()(
  subscribeWithSelector((set) => ({
    items: [],
    couponCode: null,
    addItem: (id) => set((s) => ({ items: [...s.items, id] })),
    setCoupon: (couponCode) => set({ couponCode }),
  }))
);

export const unsubscribeTitleSync = cartStore.subscribe(
  (s) => s.items.length,
  (count) => {
    document.title = count > 0 ? `(${count}) Cart — Shop` : "Shop";
  },
  { fireImmediately: true }
);
```

</details>

<details>
<summary>Exercise 4 (Medium): Global Escape-Key Listener Calling `getState()`</summary>

Write a non-React `registerEscapeHandler()` function that closes an open modal in `modalStore` when `Escape` is pressed, only calling `close()` if `isOpen` is currently `true`.

**Solution:**
```ts
// state/modalKeyboard.ts
import { createStore } from "zustand/vanilla";

export const modalStore = createStore<{
  isOpen: boolean;
  open: () => void;
  close: () => void;
}>()((set) => ({
  isOpen: false,
  open: () => set({ isOpen: true }),
  close: () => set({ isOpen: false }),
}));

export function registerEscapeHandler(): () => void {
  const onKeyDown = (event: KeyboardEvent) => {
    if (event.key === "Escape" && modalStore.getState().isOpen) {
      modalStore.getState().close();
    }
  };
  window.addEventListener("keydown", onKeyDown);
  return () => window.removeEventListener("keydown", onKeyDown);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Token Refresh Queue in `api/` Using `authStore.getState()`</summary>

Implement `getValidToken(refreshFn)` so concurrent 401 responses share a single in-flight refresh promise and update `authStore` once.

**Solution:**
```ts
// api/tokenManager.ts
import { authStore } from "../state/authStore";

let refreshInFlight: Promise<string | null> | null = null;

export async function refreshAccessToken(
  refreshFn: () => Promise<{ token: string; expiresAt: number }>
): Promise<string | null> {
  if (!refreshInFlight) {
    refreshInFlight = refreshFn()
      .then(({ token, expiresAt }) => {
        authStore.getState().setSession(token, expiresAt);
        return token;
      })
      .catch(() => {
        authStore.getState().clearSession();
        return null;
      })
      .finally(() => {
        refreshInFlight = null;
      });
  }
  return refreshInFlight;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest Suite Testing `subscribeWithSelector` Listener Isolation</summary>

Verify with Vitest that updating `couponCode` does not invoke a `subscribeWithSelector` listener watching `items.length`.

**Solution:**
```ts
// state/cartTitleSync.test.ts
import { describe, it, expect, vi, beforeEach } from "vitest";
import { cartStore } from "./cartTitleSync";

describe("cartStore selector subscription", () => {
  beforeEach(() => {
    cartStore.setState(cartStore.getInitialState(), true);
  });

  it("ignores unrelated couponCode updates", () => {
    const spy = vi.fn();
    const unsub = cartStore.subscribe((s) => s.items.length, spy);

    cartStore.getState().setCoupon("SAVE10");
    expect(spy).not.toHaveBeenCalled();

    cartStore.getState().addItem("sku-1");
    expect(spy).toHaveBeenCalledWith(1, 0);
    unsub();
  });
});
```

</details>

---

**Navigation:** [← Previous: Async Actions and Side Effects](./14-async-actions-and-side-effects.md) | [Module Index](./README.md) | [Next: Store Per Request and Context for SSR and Tests →](./16-store-per-request-and-context-for-ssr-and-tests.md)
