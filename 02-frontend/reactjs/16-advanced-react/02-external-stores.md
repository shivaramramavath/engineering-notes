# External Stores

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (`useSyncExternalStore` introduced in React 18)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Built into `react`; Zustand v5 and TanStack Query v5 use `useSyncExternalStore` under the hood. React Compiler 1.0 preserves snapshot stability rules—`getSnapshot` must still return cached/immutable references.

---

## 1. Concept Overview

Not all state lives inside React's Fiber tree. Browser APIs (`navigator.onLine`, `matchMedia`, `localStorage`), WebSocket clients, and module-level stores live **outside** React. **`useSyncExternalStore`** is React's concurrency-safe hook for subscribing to external mutable sources without visual **tearing**.

```text
External Store (outside React)         React Concurrent Render
  state = v1  ───────────────────────► Component A reads v1
  [store mutates to v2 mid-render!]
  state = v2  ───────────────────────► Component B reads v2 (TEARING without uSES!)
                                            │
  useSyncExternalStore detects mismatch ────┴──► Aborts & re-renders synchronously with v2
```

**Where it sits in the 6-layer architecture:**
- **Store ports & implementations**: Live in `state/` or `api/` behind a typed TypeScript interface (`ExternalStore<T>`).
- **Browser API hooks**: Live in `shared/dom-hooks/` (`useOnlineStatus`, `useMediaQuery`).
- **Composition**: `model/` (`use*ViewModel`) subscribes to external stores and passes plain values down to `ui/`. **`ui/` never imports stores or calls `useSyncExternalStore` directly.**

---

## 2. Key Mechanics & Architecture

```ts
const snapshot = useSyncExternalStore(
  subscribe,          // (onStoreChange: () => void) => () => void (unsubscribe)
  getSnapshot,        // () => T (must return cached/immutable value compared by Object.is)
  getServerSnapshot?  // () => T (required for SSR/hydration; matches server HTML)
);
```

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` runs during **render** and again before **commit** to detect mid-render mutations; `subscribe` attaches in **commit (passive)** |
| **Batching Semantics** | External store updates force a **synchronous** re-render if triggered mid-concurrent-render to prevent tearing |
| **StrictMode Behavior** | Double-invokes `subscribe` + `unsubscribe` in development to catch leaked listeners |
| **React Compiler Impact** | Compiler 1.0 caches selectors if pure, but `getSnapshot` must still never allocate fresh objects on every call |

---

## 3. Real-World Code Examples

### 3.1 Basic: Browser Online Status in `shared/dom-hooks/`

```ts
// shared/dom-hooks/useOnlineStatus.ts
import { useSyncExternalStore } from "react";

function subscribe(callback: () => void) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine,
    () => true // Server snapshot: assume online during SSR
  );
}
```

### 3.2 Realistic: Store Port Interface + In-Memory Implementation (`state/` + `model/` + `ui/`)

```ts
// features/preferences/state/storePort.ts — replaceable external store interface
export interface ExternalStore<T> {
  getState: () => T;
  setState: (updater: T | ((prev: T) => T)) => void;
  subscribe: (listener: () => void) => () => void;
}

export function createExternalStore<T>(initialState: T): ExternalStore<T> {
  let state = initialState;
  const listeners = new Set<() => void>();

  return {
    getState: () => state,
    setState(updater) {
      const next = typeof updater === "function" ? (updater as (p: T) => T)(state) : updater;
      if (Object.is(next, state)) return;
      state = next;
      listeners.forEach((l) => l());
    },
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}
```

```ts
// features/preferences/model/useThemeViewModel.ts — subscribes via port
import { useSyncExternalStore } from "react";
import type { ExternalStore } from "../state/storePort";

export interface ThemeState {
  mode: "light" | "dark";
}

export function useThemeViewModel(store: ExternalStore<ThemeState>) {
  const mode = useSyncExternalStore(
    store.subscribe,
    () => store.getState().mode, // Primitive string: Object.is safe
    () => "light" as const
  );

  const toggleMode = () => {
    store.setState((s) => ({ mode: s.mode === "light" ? "dark" : "light" }));
  };

  return { mode, toggleMode };
}
```

```tsx
// features/preferences/ui/ThemeToggleView.tsx — pure UI, zero store imports
export interface ThemeToggleViewProps {
  mode: "light" | "dark";
  onToggle: () => void;
}

export function ThemeToggleView({ mode, onToggle }: ThemeToggleViewProps) {
  return (
    <button type="button" onClick={onToggle} aria-pressed={mode === "dark"}>
      Theme: {mode}
    </button>
  );
}
```

### 3.3 Edge Case: Caching Object Snapshots (Viewport Dimensions)

```ts
// shared/dom-hooks/useViewportWidth.ts
import { useSyncExternalStore } from "react";

let cachedSize = { width: 0, height: 0 };

function getViewportSnapshot() {
  if (typeof window === "undefined") return cachedSize;
  if (cachedSize.width !== window.innerWidth || cachedSize.height !== window.innerHeight) {
    cachedSize = { width: window.innerWidth, height: window.innerHeight };
  }
  return cachedSize; // Same reference when unchanged!
}

function subscribeResize(cb: () => void) {
  window.addEventListener("resize", cb);
  return () => window.removeEventListener("resize", cb);
}

export function useViewportSize() {
  return useSyncExternalStore(subscribeResize, getViewportSnapshot, () => cachedSize);
}
```

### 3.4 Failure Mode & Fix: Uncached Object in `getSnapshot`

```tsx
// ✗ Failure: returns a new object literal on every call -> infinite re-render!
const size = useSyncExternalStore(
  subscribeResize,
  () => ({ width: window.innerWidth, height: window.innerHeight })
);

// ✓ Fix: return a primitive (window.innerWidth) or memoize/cache the object reference
```

```text
Output (React 19.3 Dev Warning):
Warning: The result of getSnapshot should be cached to avoid an infinite loop.
```

### 3.5 Modern React 19 + Zustand v5: `useShallow` Behind a Store Port

Zustand v5 uses `useSyncExternalStore` natively and requires `useShallow` from `zustand/react/shallow` when selecting multiple fields as an object, preventing the same `Object.is` loop.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Returning `{ a, b }` directly from `getSnapshot`** | `Object.is` fails every call, triggering an infinite render loop | Return a primitive, a cached object, or use `useShallow` |
| **Mutating store state in place (`state.count++`)** | `Object.is(prev, next)` returns `true`, so React skips re-rendering | Replace with a new immutable object (`{ ...state, count: state.count + 1 }`) |
| **Defining `subscribe` inline without `useCallback`** | New function identity causes unsubscribe + resubscribe every render | Define at module level or wrap in `useCallback` |
| **Omitting `getServerSnapshot` in SSR apps** | React throws during server rendering and hydration | Provide a deterministic `getServerSnapshot` matching server HTML |
| **Mirroring external state with `useState` + `useEffect`** | Misses updates between render and effect, and tears in concurrent mode | Replace with `useSyncExternalStore` |
| **Importing a concrete store singleton inside `ui/`** | Breaks layer isolation and prevents prop-only unit testing | Inject `ExternalStore<T>` into `model/` view-model; pass props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Inside `react-reconciler`, `useSyncExternalStore` stores `{ value, getSnapshot }` on the Fiber's hook queue:
1. **Render**: Calls `getSnapshot()` and compares against `getServerSnapshot()` during hydration.
2. **Passive Effect**: Subscribes `handleStoreChange` via `subscribe()`. When the store notifies, `handleStoreChange` checks `checkIfSnapshotChanged(inst)`. If `Object.is(prev, next)` is `false`, it schedules a **SyncLane** update on the Fiber.
3. **Consistency Check (`useSyncExternalStore` commit check)**: Before committing a concurrent render, React re-invokes `getSnapshot()`. If the store mutated mid-render, React discards the work-in-progress tree and forces a synchronous re-render—completely eliminating tearing.

---

## 6. Performance, Bundling & React Compiler

- **Granular selectors**: `() => selector(store.getState())` ensures a component re-renders only when its selected slice changes by `Object.is`.
- **No transition slicing**: Because `useSyncExternalStore` cannot tear, updates triggered by external stores flush synchronously rather than yielding in `startTransition`. For heavy non-urgent UI updates, wrap downstream state or use `useDeferredValue`.
- **Keep `getSnapshot` O(1)**: React calls `getSnapshot` on every render and commit check; never run sorting or `JSON.parse` inside it.

---

## 7. Accessibility (a11y) & Usability

- **Offline / reduced-motion awareness**: Combining `useSyncExternalStore` with `prefers-reduced-motion` (`window.matchMedia`) lets `model/` disable heavy animations cleanly for vestibular-sensitive users (WCAG 2.2 SC 2.3.3).
- **Live regions for connectivity**: When `useOnlineStatus()` flips to `false`, render a `role="status"` banner so screen readers announce offline mode without stealing focus.

---

## 8. Testing & Verification Patterns

```ts
// features/preferences/model/useThemeViewModel.test.ts — test with in-memory fake store
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { createExternalStore } from "../state/storePort";
import { useThemeViewModel, type ThemeState } from "./useThemeViewModel";

describe("useThemeViewModel", () => {
  it("subscribes to external store and toggles mode", () => {
    const fakeStore = createExternalStore<ThemeState>({ mode: "light" });
    const { result } = renderHook(() => useThemeViewModel(fakeStore));

    expect(result.current.mode).toBe("light");

    act(() => {
      result.current.toggleMode();
    });

    expect(result.current.mode).toBe("dark");
    expect(fakeStore.getState().mode).toBe("dark");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `use-subscription` shim package used | Replace `useSubscription` with `useSyncExternalStore` |
| **React 18** | `useSyncExternalStore` introduced in `react` | Required for Redux 8+, Zustand 4+, TanStack Query 4+ |
| **React 19.3** | Same stable API; Zustand v5 & React Compiler 1.0 compatibility | Ensure `getSnapshot` never allocates new objects per call |

---

## 10. Security & Hardening

- **`localStorage` safety**: Wrapping `localStorage.getItem(key)` in `useSyncExternalStore` must use `try/catch` (private browsing or quota errors throw) and **never** store JWTs or secrets there.
- **Cross-tab `storage` events**: Validate data read from `localStorage` with a Zod schema in `domain/` before trusting it, as any same-origin script or user can edit DevTools storage.

---

## 11. Real-World Case Study

A real-time trading terminal receives 50+ WebSocket price ticks per second. Putting ticks into React Context caused the entire order book to re-render 50 times/sec.

**Layered Solution:**
1. **`api/priceFeedPort.ts`**: Defines `PriceFeedStore` interface (`getPrice(symbol)`, `subscribe(listener)`).
2. **`api/wsPriceFeed.ts`**: Holds a mutable `Map<string, number>` updated by WebSocket messages outside React.
3. **`model/useTickerPrice.ts`**: Uses `useSyncExternalStore` with `() => feed.getPrice(symbol)` so each row subscribes only to its own primitive number.
4. **`ui/TickerRowView.tsx`**: Pure presentational row receiving `price: number` as a prop.

---

## 12. Interview Q&A

<details>
<summary>1. What is "tearing" and how does useSyncExternalStore prevent it?</summary>

Tearing occurs in concurrent rendering when React pauses mid-render, an external store mutates, and the remaining components render with the new value while earlier ones rendered with the old value. `useSyncExternalStore` re-checks `getSnapshot()` before commit and restarts synchronously if the snapshot changed.
</details>

<details>
<summary>2. Why does getSnapshot cause an infinite loop if it returns a new object every time?</summary>

React compares the previous and current snapshots using `Object.is`. A newly allocated object `{}` is never `Object.is`-equal to the previous `{}` even with identical fields, so React thinks the store changed and schedules another render endlessly.
</details>

<details>
<summary>3. Why is getServerSnapshot needed for SSR?</summary>

Browser globals like `window` or `navigator` do not exist on the server, and the client's initial hydration pass must produce the exact same DOM as the server HTML. `getServerSnapshot` provides that deterministic initial value.
</details>

<details>
<summary>4. Can useSyncExternalStore updates be deferred with startTransition?</summary>

No. Because `useSyncExternalStore` guarantees tear-free consistency with an external mutable source, React falls back to synchronous rendering when an external store triggers an update during a transition.
</details>

<details>
<summary>5. Why shouldn't you define subscribe inline inside a component without useCallback?</summary>

If `subscribe` is a new function reference on every render, React unsubscribes the old listener and resubscribes the new one on every render, wasting work and risking missed notifications between renders.
</details>

<details>
<summary>6. How does Zustand v5 relate to useSyncExternalStore?</summary>

Zustand v5 is built directly on `useSyncExternalStore`. Its `useStore(selector)` passes `() => selector(api.getState())` as `getSnapshot`, which is why selecting a new object without `useShallow` causes infinite re-render warnings.
</details>

<details>
<summary>7. When should you use useState instead of useSyncExternalStore?</summary>

Whenever the state is owned by React components (form inputs, modal open state, UI toggles). `useState` participates in transitions (`startTransition`) and requires zero external subscription boilerplate.
</details>

<details>
<summary>8. How do you sync localStorage across tabs and within the same tab?</summary>

Subscribe to `window.addEventListener("storage", cb)` for cross-tab updates, and manually dispatch `new StorageEvent("storage", { key })` (or notify a local listener `Set`) when writing in the current tab, since the browser `storage` event only fires in other tabs.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Subscribe to prefers-reduced-motion</summary>

Write a `usePrefersReducedMotion()` hook in `shared/dom-hooks/` using `useSyncExternalStore`.

```ts
import { useSyncExternalStore } from "react";

const QUERY = "(prefers-reduced-motion: reduce)";

function subscribe(cb: () => void) {
  const mql = window.matchMedia(QUERY);
  mql.addEventListener("change", cb);
  return () => mql.removeEventListener("change", cb);
}

export function usePrefersReducedMotion(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia(QUERY).matches,
    () => false
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Document Visibility Hook</summary>

Create `useDocumentVisible()` to pause polling when the browser tab is hidden.

```ts
import { useSyncExternalStore } from "react";

function subscribe(cb: () => void) {
  document.addEventListener("visibilitychange", cb);
  return () => document.removeEventListener("visibilitychange", cb);
}

export function useDocumentVisible(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => document.visibilityState === "visible",
    () => true
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Cross-Tab localStorage Hook with Safe Try/Catch</summary>

Implement `useLocalStorageKey(key)` safely handling private-mode exceptions.

```ts
import { useCallback, useSyncExternalStore } from "react";

export function useLocalStorageKey(key: string): string | null {
  const subscribe = useCallback((cb: () => void) => {
    window.addEventListener("storage", cb);
    return () => window.removeEventListener("storage", cb);
  }, []);

  return useSyncExternalStore(
    subscribe,
    () => {
      try {
        return localStorage.getItem(key);
      } catch {
        return null;
      }
    },
    () => null
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Keyed Slice Selector for ExternalStore</summary>

Extend `useExternalStore` with a `selector` parameter and verify it only returns the selected primitive.

```ts
import { useSyncExternalStore } from "react";
import type { ExternalStore } from "../state/storePort";

export function useStoreSelector<T, S>(store: ExternalStore<T>, selector: (state: T) => S): S {
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),
    () => selector(store.getState())
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Cached Snapshot Wrapper for Derived Objects</summary>

Write a helper `createCachedSnapshot(getRaw, isEqual)` that prevents `useSyncExternalStore` infinite loops when a store selector returns a derived object.

```ts
export function createCachedSnapshot<T>(getRaw: () => T, isEqual: (a: T, b: T) => boolean): () => T {
  let hasCache = false;
  let cached: T;

  return () => {
    const next = getRaw();
    if (hasCache && isEqual(cached, next)) return cached;
    hasCache = true;
    cached = next;
    return cached;
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Replaceable Realtime Notification Port</summary>

Define a `NotificationFeedPort` interface and a `useUnreadCount(feed)` view-model hook with zero direct WebSocket imports.

```ts
import { useSyncExternalStore } from "react";

export interface NotificationFeedPort {
  getUnreadCount: () => number;
  subscribe: (listener: () => void) => () => void;
}

export function useUnreadCount(feed: NotificationFeedPort): number {
  return useSyncExternalStore(feed.subscribe, feed.getUnreadCount, () => 0);
}
```
</details>

---

**Navigation:** [← Previous: 01 — Refs and Imperative Handles](./01-refs-and-imperative-handles.md) | [Module Index](./README.md) | [Next: 03 — Internationalization →](./03-internationalization.md)
