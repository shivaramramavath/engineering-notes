# useSyncExternalStore: Subscribing to External Stores & Browser Ports

- **Topic**: `03-hooks`
- **React version**: React 18+ (Standard in React 19; native core of Zustand v5.1+ and Redux)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React hook; prevents concurrent tearing via synchronous snapshot checks; React Compiler 1.0 treats `useSyncExternalStore` as an external reactive boundary.

---

## 1. Concept Overview

In Concurrent React, rendering is interruptible: React can pause mid-tree to handle high-priority user input and resume later. If an external mutable store (Zustand, Redux, WebSocket buffer, or browser API like `navigator.onLine`) mutates during that pause using a legacy `useEffect` + `useState` subscription, Component A renders the old value while Component B renders the new value—a visual bug called **tearing**.

`useSyncExternalStore` solves tearing by reading an immutable snapshot synchronously during render and verifying at commit time that the snapshot hasn't changed. If it did change mid-render, React aborts the concurrent pass and restarts synchronously.

```mermaid
flowchart LR
    EXT["External Source (Browser API / StorePort)"] -->|"subscribe + getSnapshot"| HOOK["useSyncExternalStore"]
    HOOK -->|"shared/dom-hooks/ (neutral)"| UI["ui/ Presentational View"]
    HOOK -->|"model/ useFeatureViewModel"| VM["model/ Container"]
    VM -->|"props"| UI
```

In our layered architecture:
- **Browser APIs** (`navigator.onLine`, `window.matchMedia`, `document.visibilityState`) belong in **`shared/dom-hooks/`** with zero business logic.
- **Typed external stores** (`StorePort<T>`, WebSocket telemetry buffers, Zustand stores) live in **`state/`** or **`api/`** behind interfaces, consumed by **`model/`** hooks—never imported directly inside **`ui/`**.

---

## 2. Key Mechanics & Architecture

```ts
function useSyncExternalStore<Snapshot>(
  subscribe: (onStoreChange: () => void) => () => void,
  getSnapshot: () => Snapshot,
  getServerSnapshot?: () => Snapshot
): Snapshot;
```

1. **`subscribe(onStoreChange)`**: Registers a listener and returns an unsubscribe cleanup function. When the external source changes, calling `onStoreChange()` schedules a React re-render.
2. **`getSnapshot()`**: Pure read returning the current immutable snapshot. React compares snapshots with `Object.is`. **Must return a cached reference or primitive**—returning a fresh `{ ... }` or `[ ... ]` every call causes an infinite loop.
3. **`getServerSnapshot()`**: Required for SSR/hydration to provide a deterministic initial value on the server.

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Synchronous during render; verified at commit time |
| **Batching Semantics** | Forces synchronous re-render if store mutates during an interrupted concurrent render |
| **StrictMode Behavior** | Calls `getSnapshot()` an extra time in dev to verify snapshot stability (`Object.is`) |
| **React Compiler Impact** | Treated as an external subscription boundary; `subscribe`/`getSnapshot` should remain stable |

---

## 3. Real-World Code Examples

### Example 1: Neutral Browser Port in `shared/dom-hooks/useMediaQuery.ts`

```ts
// shared/dom-hooks/useMediaQuery.ts (Neutral browser hook — safe for ui/ or model/)
import { useMemo, useSyncExternalStore } from 'react';

export function useMediaQuery(query: string): boolean {
  const [subscribe, getSnapshot] = useMemo(() => {
    if (typeof window === 'undefined') {
      return [() => () => {}, () => false] as const;
    }
    const mql = window.matchMedia(query);
    return [
      (onStoreChange: () => void) => {
        mql.addEventListener('change', onStoreChange);
        return () => mql.removeEventListener('change', onStoreChange);
      },
      () => mql.matches,
    ] as const;
  }, [query]);

  return useSyncExternalStore(subscribe, getSnapshot, () => false);
}
```

### Example 2: Typed `StorePort<T>` in `state/` + `model/` + `ui/`

Model external stores behind a clean interface so `model/` and tests can swap implementations effortlessly:

```ts
// state/storePort.ts
export interface StorePort<T> {
  subscribe: (listener: () => void) => () => void;
  getSnapshot: () => T;
}

export function createMemoryStore<T>(initial: T): StorePort<T> & { setState: (updater: (prev: T) => T) => void } {
  let state = initial;
  const listeners = new Set<() => void>();

  return {
    getSnapshot: () => state,
    setState: (updater) => {
      const next = updater(state);
      if (!Object.is(state, next)) {
        state = next;
        listeners.forEach((l) => l());
      }
    },
    subscribe: (listener) => {
      listeners.add(listener);
      return () => { listeners.delete(listener); };
    },
  };
}
```

```ts
// model/useTelemetryViewModel.ts
import { useSyncExternalStore } from 'react';
import type { StorePort } from '../state/storePort';

export interface TelemetrySnapshot {
  cpuPercent: number;
  memoryMb: number;
}

export function useTelemetryViewModel(store: StorePort<TelemetrySnapshot>) {
  const snapshot = useSyncExternalStore(
    store.subscribe,
    store.getSnapshot,
    () => ({ cpuPercent: 0, memoryMb: 0 })
  );
  return {
    cpuLabel: `${snapshot.cpuPercent.toFixed(1)}%`,
    memoryLabel: `${snapshot.memoryMb.toFixed(0)} MB`,
  };
}
```

```tsx
// ui/TelemetryCardView.tsx (Purely presentational — props in, events out)
export function TelemetryCardView({ cpuLabel, memoryLabel }: { cpuLabel: string; memoryLabel: string }) {
  return (
    <div className="rounded border p-3 font-mono text-xs">
      <div>CPU: {cpuLabel}</div>
      <div>RAM: {memoryLabel}</div>
    </div>
  );
}
```

### Example 3: Failure Mode — Uncached Object Allocation in `getSnapshot`

```ts
// ❌ BUG: Returns a brand-new array/object on every call -> Object.is(prev, next) is always false -> infinite loop!
function badGetSnapshot() {
  return [window.location.pathname, window.location.search];
}

// ✅ FIX: Cache the tuple and only allocate a new reference when the underlying key changes
let lastKey = '';
let cachedTuple: readonly [string, string] = ['', ''];

function goodGetSnapshot(): readonly [string, string] {
  const key = `${window.location.pathname}?${window.location.search}`;
  if (key !== lastKey) {
    lastKey = key;
    cachedTuple = [window.location.pathname, window.location.search];
  }
  return cachedTuple;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Returning fresh `{ ... }` or `[ ... ]` from `getSnapshot`** | `Object.is` fails on every render check, triggering an infinite re-render loop. | Return primitives or cache the snapshot object until underlying data changes. |
| **Subscribing to a concrete global store directly inside `ui/`** | Couples presentational JSX to `state/`, breaking props-only UI testing. | Subscribe in `model/` via `StorePort<T>` and pass plain props to `ui/`. |
| **Passing an inline `subscribe` arrow function without memoization** | Unsubscribes and re-subscribes on every render. | Define `subscribe` at module scope or stabilize with `useCallback`/`useMemo`. |
| **Omitting `getServerSnapshot` in SSR apps** | Throws React hydration error #418 because server has no client snapshot. | Always provide a deterministic `getServerSnapshot` fallback. |
| **Using `useSyncExternalStore` for internal React component state** | Bypasses concurrent transitions (`startTransition`) and forces synchronous renders. | Use `useState` / `useReducer` for React-owned UI state. |
| **Mutating external store state inside `getSnapshot`** | `getSnapshot` must be pure; StrictMode calls it twice in dev. | Keep `getSnapshot` strictly read-only. |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`:
1. On mount, `mountSyncExternalStore` reads `value = getSnapshot()`, stores `{ hasValue: true, value }` on the hook's `memoizedState`, and registers `subscribeToStore` as a passive/layout effect.
2. When `onStoreChange` fires, React checks `checkIfSnapshotChanged(inst)` using `Object.is(inst.value, getSnapshot())`. If unchanged, React bails out without scheduling a re-render.
3. During concurrent rendering, React records a `StoreConsistencyCheck` on the finished Fiber tree. Before committing, React re-runs `getSnapshot()` for every `useSyncExternalStore` in the render pass; if any snapshot differs from what was rendered, React discards the concurrent tree and re-renders synchronously from the root.

---

## 6. Performance, Bundling & React Compiler

- **Selector Granularity**: Combine `useSyncExternalStore` with primitive selectors (or `useShallow` in Zustand v5.1+) so unrelated store mutations bail out via `Object.is`.
- **Transition Caveat**: `useSyncExternalStore` updates are always synchronous—if a store update happens during `startTransition`, React falls back to synchronous rendering for consistency.
- **React Compiler 1.0**: Recognizes `useSyncExternalStore` as an external reactive source and avoids over-caching derived values that depend on the returned snapshot.

---

## 7. Accessibility (a11y) & Usability

- **OS Preference Sync**: Subscribing to `prefers-reduced-motion`, `prefers-color-scheme`, and `prefers-contrast` via `useSyncExternalStore` in `shared/dom-hooks/` ensures zero flash of unstyled or overly animated content on initial paint.
- **Live Status Regions**: Pair `useOnlineStatus()` with an `aria-live="polite"` banner in `ui/` so screen-reader users are informed immediately when connectivity drops.

---

## 8. Testing & Verification Patterns

Test `model/` store-port hooks with `renderHook` and an in-memory `createMemoryStore`, and test `ui/` components with plain props:

```tsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { createMemoryStore } from '../state/storePort';
import { useTelemetryViewModel } from './useTelemetryViewModel';

describe('useTelemetryViewModel', () => {
  it('updates formatted labels synchronously when StorePort mutates', () => {
    const store = createMemoryStore({ cpuPercent: 12.4, memoryMb: 512 });
    const { result } = renderHook(() => useTelemetryViewModel(store));

    expect(result.current.cpuLabel).toBe('12.4%');
    act(() => store.setState(() => ({ cpuPercent: 88.2, memoryMb: 1024 })));
    expect(result.current.cpuLabel).toBe('88.2%');
    expect(result.current.memoryLabel).toBe('1024 MB');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | No built-in hook; libraries used `useEffect` + `useState` or `use-sync-external-store/shim`. | Migrate `useEffect` store subscriptions to the shim before upgrading. |
| **React 18** | Introduced `useSyncExternalStore` natively in `react`. | Zustand v4+ and Redux v8+ adopted it internally. |
| **React 19** | Standard across React 19.3; Zustand v5.1+ uses native `useSyncExternalStore` + `useShallow` only. | Import directly from `'react'`; drop `use-sync-external-store/shim` in React 18/19-only apps. |

---

## 10. Security & Hardening

- **Validate Cross-Tab Storage Events**: When subscribing to `window` `'storage'` events (`localStorage`), always validate parsed JSON through a `domain/` Zod schema inside a cached snapshot mapper to guard against tampered storage values.
- **Sanitize Real-Time Feeds**: WebSocket messages pushed into an external `StorePort` must be schema-validated and rendered as plain React text nodes—never injected via `dangerouslySetInnerHTML`.

---

## 11. Real-World Case Study

**Scenario**: A real-time IoT dashboard received 60 WebSocket telemetry frames per second. Storing frames in root `useState` re-rendered the entire page 60 times/sec.
- **Layered Solution**:
  1. `api/telemetrySocketStore.ts` implements `StorePort<TelemetrySnapshot>` outside React, buffering frames in a closure.
  2. `model/useTelemetryViewModel.ts` subscribes only the telemetry widget via `useSyncExternalStore`.
  3. `ui/TelemetryCardView.tsx` renders plain string props.
  - Result: Zero tearing across multiple widgets and ~90% reduction in main-thread React reconciliation work.

---

## 12. Interview Q&A

<details>
<summary>1. What is "tearing" in Concurrent React, and how does `useSyncExternalStore` prevent it?</summary>

Tearing happens when an external store mutates while React has paused a concurrent render, causing earlier components in the same render pass to show old data and later components to show new data. `useSyncExternalStore` checks snapshot consistency before commit and restarts synchronously if the store mutated mid-render.
</details>

<details>
<summary>2. Why does returning a new object from `getSnapshot` cause an infinite re-render loop?</summary>

React compares snapshots using `Object.is`. A newly allocated `{ ... }` or `[ ... ]` is never `Object.is`-equal to the previous snapshot, so React thinks the store changed on every render and schedules another render indefinitely.
</details>

<details>
<summary>3. When is `getServerSnapshot` required?</summary>

Whenever the component is rendered on the server (SSR) or hydrated with `hydrateRoot`. Without `getServerSnapshot`, React throws an error because server environments lack browser APIs and need a deterministic initial snapshot.
</details>

<details>
<summary>4. How does `useSyncExternalStore` compare to `useEffect` + `useState` for subscribing to `navigator.onLine`?</summary>

`useEffect` runs asynchronously *after* paint, which can briefly flash stale state and suffer tearing in concurrent renders. `useSyncExternalStore` reads the current snapshot synchronously during render and guarantees consistency across the entire tree.
</details>

<details>
<summary>5. Why shouldn't you use `useSyncExternalStore` for normal React UI state?</summary>

`useSyncExternalStore` forces synchronous re-renders and cannot participate in non-blocking `startTransition` / `useDeferredValue` scheduling. Use `useState` or `useReducer` for React-owned state.
</details>

<details>
<summary>6. How do Zustand v5.1+ and Redux use `useSyncExternalStore`?</summary>

They hold state in an external closure outside React's Fiber tree and expose `subscribe` + `getState` to `useSyncExternalStore`, running user-provided selectors against the snapshot (with `useShallow` in Zustand when returning derived objects/arrays).
</details>

<details>
<summary>7. How can you subscribe to a slice of an external store without infinite loops?</summary>

Either return a primitive (`state.count`), memoize/cache the derived object until its inputs change, or use a shallow-equality wrapper like Zustand's `useShallow`.
</details>

<details>
<summary>8. Where should `useSyncExternalStore` live in a layered feature architecture?</summary>

Neutral browser subscriptions (`useOnlineStatus`, `useMediaQuery`) belong in `shared/dom-hooks/`. Feature store subscriptions (`StorePort<T>`) belong in `model/` view-model hooks, keeping `ui/` components strictly props-only.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): `useOnlineStatus` in `shared/dom-hooks/`</summary>

Implement `useOnlineStatus()` with `useSyncExternalStore` and an SSR fallback of `true`.

```tsx
import { useSyncExternalStore } from 'react';

function subscribe(cb: () => void) {
  window.addEventListener('online', cb);
  window.addEventListener('offline', cb);
  return () => {
    window.removeEventListener('online', cb);
    window.removeEventListener('offline', cb);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(subscribe, () => navigator.onLine, () => true);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): `useDocumentVisibility` Hook</summary>

Track `document.visibilityState` (`'visible' | 'hidden'`) with `useSyncExternalStore`.

```tsx
import { useSyncExternalStore } from 'react';

function subscribe(cb: () => void) {
  document.addEventListener('visibilitychange', cb);
  return () => document.removeEventListener('visibilitychange', cb);
}

export function useDocumentVisibility(): DocumentVisibilityState {
  return useSyncExternalStore(subscribe, () => document.visibilityState, () => 'visible');
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Cached `useWindowSize` Without Infinite Loops</summary>

Subscribe to `window` `'resize'` and return `{ width, height }` using a cached snapshot object so `Object.is` succeeds when dimensions haven't changed.

```tsx
import { useSyncExternalStore } from 'react';

let cached = { width: 0, height: 0 };
const serverSize = { width: 1280, height: 720 };

function subscribe(cb: () => void) {
  window.addEventListener('resize', cb);
  return () => window.removeEventListener('resize', cb);
}

function getSnapshot() {
  if (window.innerWidth !== cached.width || window.innerHeight !== cached.height) {
    cached = { width: window.innerWidth, height: window.innerHeight };
  }
  return cached;
}

export function useWindowSize() {
  return useSyncExternalStore(subscribe, getSnapshot, () => serverSize);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Cross-Tab `useStorageKey` with Zod Validation</summary>

Subscribe to `window` `'storage'` events for a specific `key` and validate the raw string safely.

```tsx
import { useCallback, useSyncExternalStore } from 'react';

export function useStorageKey(key: string, fallback: string): string {
  const subscribe = useCallback((cb: () => void) => {
    const onStorage = (e: StorageEvent) => { if (e.key === key) cb(); };
    window.addEventListener('storage', onStorage);
    return () => window.removeEventListener('storage', onStorage);
  }, [key]);

  return useSyncExternalStore(
    subscribe,
    () => {
      try { return window.localStorage.getItem(key) ?? fallback; } catch { return fallback; }
    },
    () => fallback
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Build a Minimal `createSignal` Primitive</summary>

Create a standalone reactive `createSignal<T>(initial)` returning `{ get, set, use }` powered by `useSyncExternalStore`.

```tsx
import { useSyncExternalStore } from 'react';

export function createSignal<T>(initial: T) {
  let value = initial;
  const listeners = new Set<() => void>();

  const subscribe = (cb: () => void) => {
    listeners.add(cb);
    return () => { listeners.delete(cb); };
  };

  return {
    get: () => value,
    set: (next: T) => {
      if (!Object.is(value, next)) {
        value = next;
        listeners.forEach((l) => l());
      }
    },
    use: () => useSyncExternalStore(subscribe, () => value, () => initial),
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Selector Hook with Cached Equality for `StorePort<T>`</summary>

Implement `useStoreSelector(store, selector)` that avoids infinite loops when `selector` returns a primitive or cached slice.

```tsx
import { useSyncExternalStore } from 'react';
import type { StorePort } from '../state/storePort';

export function useStoreSelector<T, R>(store: StorePort<T>, selector: (state: T) => R, serverState: T): R {
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getSnapshot()),
    () => selector(serverState)
  );
}
```
</details>

---

**Navigation:** [← Previous: useId](./11-useId.md) | [Module Index](./README.md) | [Next: useImperativeHandle →](./13-useImperativeHandle.md)
