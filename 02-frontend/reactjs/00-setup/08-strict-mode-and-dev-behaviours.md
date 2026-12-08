# StrictMode and Development Behaviours

- **Topic**: `00-setup`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<StrictMode>` is a development-only wrapper (`NODE_ENV !== 'production'`). It compiles away to a zero-overhead pass-through in production builds and validates the purity assumptions required by React Compiler 1.0.

---

## 1. Concept Overview

`<StrictMode>` is React's built-in development stress-tester. It does not render any visible DOM elements; instead, it intentionally double-invokes pure computations and simulates effect unmount/remount cycles so latent bugs surface immediately in local development rather than in production.

Specifically, in development under `<StrictMode>`:
1. **Render bodies, `useState` initializers, `useReducer` reducers, and `useMemo` callbacks run twice** to expose impure mutations.
2. **Effects (`useEffect`, `useLayoutEffect`) run `Mount -> Cleanup -> Remount`** to expose missing cleanups, leaked listeners, and un-aborted network requests.
3. **Deprecated APIs** (`findDOMNode`, legacy string refs, legacy context) trigger immediate console warnings.

```mermaid
flowchart LR
  M["Mount + Render (x2 in Dev)"] --> E1["Run useEffect Setup"]
  E1 --> C["Simulate Cleanup (Dev StrictMode)"]
  C --> E2["Re-run useEffect Setup"]
  E2 --> P["Verify Idempotency (matches <Activity> / Fast Refresh)"]
```

In our layered architecture, keeping `domain/` pure TypeScript and `ui/` purely presentational (props in, events out) eliminates render-phase side effects by construction, while `model/` hooks focus on idempotent effect cleanups.

---

## 2. Key Mechanics & Architecture

### Development vs Production Matrix

| Behaviour | Development (`<StrictMode>`) | Production (`vite build`) |
| :--- | :--- | :--- |
| **Component Function Body** | Invoked **2x** per render | Invoked **1x** per render |
| **`useState(initFn)` / `useReducer`** | Initializer / reducer invoked **2x** | Invoked **1x** |
| **`useEffect` / `useLayoutEffect`** | `Setup -> Cleanup -> Setup` | `Setup` only |
| **Console Output** | Second render's `console.log` is dimmed by React DevTools | Normal logs |
| **Bundle / Runtime Cost** | Dev-only checks | **Zero** (`StrictMode` is a no-op) |

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 |
| :--- | :--- |
| **Execution Phase** | Render double-invocation happens synchronously in `beginWork`; effect double-invocation runs after commit. |
| **Batching Semantics** | Both render passes are reconciled before commit; only the second render's Fiber output is committed to the DOM. |
| **StrictMode Behavior** | Verifies component purity, effect cleanup symmetry, and React 19 `<Activity>` / Action idempotency. |
| **React Compiler Impact** | React Compiler 1.0 assumes components are pure; StrictMode catches impurities that would otherwise break auto-memoization. |

---

## 3. Real-World Code Examples

### Example 1: Effect Cleanup Caught by StrictMode (Basic)

```tsx
// src/shared/dom-hooks/useWindowWidth.ts (neutral browser hook)
import { useEffect, useState } from 'react';

export function useWindowWidth(): number {
  const [width, setWidth] = useState(() => window.innerWidth);

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', onResize);
    return () => window.removeEventListener('resize', onResize);
  }, []);

  return width;
}
```

Output:

```text
StrictMode runs Setup -> Cleanup -> Setup; exactly 1 resize listener remains attached on window.
```

### Example 2: AbortController for In-Flight Requests in `model/` (Realistic)

```ts
// src/features/users/model/useUserSummary.ts (model layer)
import { useEffect, useState } from 'react';
import type { UserApiClient, UserSummary } from '../api/userApi';

export function useUserSummary(userId: string, api: UserApiClient) {
  const [user, setUser] = useState<UserSummary | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    api
      .getById(userId, controller.signal)
      .then((data) => setUser(data))
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err.message : 'Failed to load user');
      });

    return () => controller.abort();
  }, [userId, api]);

  return { user, error };
}
```

Output:

```text
First StrictMode effect run is aborted cleanly on simulated unmount; second run resolves and sets user state.
```

### Example 3: Failure Mode & Fix — Impure Mutation During Render (Edge Case)

```tsx
// BAD: Mutating an external array during render duplicates items in StrictMode!
const renderAuditLog: string[] = [];

export function ImpureBadge({ label }: { label: string }) {
  renderAuditLog.push(label); // Side effect during render!
  return <span>{label} ({renderAuditLog.length})</span>;
}

// GOOD: Derive values purely from props/domain; log only inside event handlers or effects
export function PureBadge({ label, count }: { label: string; count: number }) {
  return <span>{label} ({count})</span>;
}
```

Output:

```text
ImpureBadge renders "(2)" on first mount in StrictMode; PureBadge renders the exact deterministic count.
```

### Example 4: Failure Mode & Fix — `useRef(false)` Guard Anti-Pattern

```tsx
// BAD: Suppressing StrictMode's second effect run breaks <Activity> and Fast Refresh remounts
// const ran = useRef(false);
// useEffect(() => { if (ran.current) return; ran.current = true; subscribe(); }, []);

// GOOD: Make setup + cleanup symmetric so remounting always works
import { useEffect } from 'react';

export function useSubscription(subscribe: () => () => void) {
  useEffect(() => {
    const unsubscribe = subscribe();
    return () => unsubscribe();
  }, [subscribe]);
}
```

Output:

```text
Symmetric setup/cleanup works identically under StrictMode, <Activity mode="hidden">, and Fast Refresh.
```

### Example 5: Layered `ui/` + `model/` Separation Under StrictMode (Modern React 19)

```tsx
// src/features/users/ui/UserBadgeView.tsx (ui/ layer: pure props, zero side effects)
export interface UserBadgeViewProps {
  name: string | null;
  error: string | null;
}

export function UserBadgeView({ name, error }: UserBadgeViewProps) {
  if (error) return <p role="alert">{error}</p>;
  return <div>User: {name ?? 'Loading...'}</div>;
}
```

Output:

```text
UserBadgeView is 100% pure and idempotent under StrictMode double-renders.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Deleting `<StrictMode>` from `main.tsx` | Hides memory leaks, race conditions, and impure renders until production | Keep `<StrictMode>` enabled and fix the underlying cleanup or impurity |
| Using `const didRun = useRef(false)` to skip the 2nd effect | Breaks `<Activity>` hidden-to-visible remounts and Fast Refresh | Implement symmetric `return () => cleanup()` |
| Mutating state arrays in `useReducer` (`state.items.push(x)`) | Reducer runs twice in StrictMode, duplicating items | Return immutable copies (`[...state.items, x]`) |
| Firing one-off `POST` mutations inside `useEffect` | Effect runs twice in StrictMode, sending duplicate mutations | Trigger mutations from event handlers or React 19 Actions |
| Putting `fetch()` or `localStorage.setItem` inside `ui/` render | Violates both render purity and `ui/` layer boundaries | Move data access to `api/` and orchestration to `model/` |
| Ignoring `AbortError` in effect catch blocks | Aborted StrictMode first-pass requests falsely trigger error UI | Ignore `err.name === 'AbortError'` in cleanup-aborted fetches |

---

## 5. React Internals: Beneath the Abstraction

### Fiber Reconciler Double-Invocation
When a Fiber carries `StrictLegacyMode` / `ConcurrentMode` flags in `__DEV__`:
1. **`beginWork()`** invokes the component function once, then discards its child fibers and invokes it a **second time** before reconciling the returned React elements.
2. **`commitPassiveUnmountEffects()` / `commitPassiveMountEffects()`** runs the component's `useEffect` cleanup immediately after initial mount and re-runs the setup function, verifying that `setup -> cleanup -> setup` leaves the external system in a clean state.

---

## 6. Performance, Bundling & React Compiler

- **Zero Production Overhead**: Production builds strip dev-only double-invocation branches via dead-code elimination (`import.meta.env.DEV === false`).
- **React Compiler 1.0 Synergy**: React Compiler assumes every component and hook follows the Rules of React (pure renders, immutable props/state). StrictMode is the runtime companion that catches violations during development.

---

## 7. Accessibility (a11y) & Usability

- **Focus Trap Symmetry**: StrictMode's simulated unmount/remount immediately verifies that modal/drawer focus traps restore focus on cleanup and re-acquire focus cleanly on remount.
- **Live Region Stability**: Pure renders ensure `aria-live` / `role="alert"` regions do not announce duplicate messages during double-renders.

---

## 8. Testing & Verification Patterns

```tsx
import { StrictMode } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useSubscription } from './useSubscription';

function Harness({ subscribe }: { subscribe: () => () => void }) {
  useSubscription(subscribe);
  return <div>Active</div>;
}

describe('StrictMode cleanup symmetry', () => {
  it('calls cleanup before re-subscribing in StrictMode', () => {
    const unsubscribe = vi.fn();
    const subscribe = vi.fn(() => unsubscribe);

    const { unmount } = render(
      <StrictMode>
        <Harness subscribe={subscribe} />
      </StrictMode>
    );

    expect(subscribe).toHaveBeenCalledTimes(2);
    expect(unsubscribe).toHaveBeenCalledTimes(1);
    expect(screen.getByText('Active')).toBeInTheDocument();

    unmount();
    expect(unsubscribe).toHaveBeenCalledTimes(2);
  });
});
```

---

## 9. Version History & Migration

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 16.3–17** | Double-invoked render & legacy lifecycle warnings | Wrap root or subtrees in `<StrictMode>`. |
| **React 18** | Added `Mount -> Cleanup -> Remount` for effects | Add `AbortController` and symmetric cleanups to all `useEffect` hooks. |
| **React 19.0–19.3** | Verifies Action idempotency, `<Activity>` remounts, and `useEffectEvent` | Use TanStack Query in `model/` for server state and Actions for mutations. |

---

## 10. Security & Hardening

- **Auth Listener Leaks**: Failing to return `unsubscribe()` from auth or WebSocket effects leaves zombie listeners attached after logout/unmount, risking cross-session data leaks. StrictMode catches missing unsubscribes immediately.

---

## 11. Real-World Case Study

A team building a live support chat noticed duplicate WebSocket messages in dev and initially blamed React by deleting `<StrictMode>`. After restoring `<StrictMode>`, they discovered their `useChatSocket` hook in `model/` never called `socket.close()` in its `useEffect` cleanup. Adding `return () => socket.close()` fixed both the StrictMode duplicate and a production memory leak when switching tickets.

---

## 12. Interview Q&A

<details>
<summary>1. Why does StrictMode run useEffect twice in development?</summary>
To simulate unmount-and-remount lifecycles (such as Fast Refresh, back/forward cache, and React 19 <code>&lt;Activity&gt;</code>) and catch missing cleanup functions, leaked event listeners, and un-aborted fetches early.
</details>

<details>
<summary>2. Does StrictMode slow down production apps?</summary>
No. Double-invocation and deprecation checks only run in development builds; in production, <code>&lt;StrictMode&gt;</code> has zero runtime or bundle-size cost.
</details>

<details>
<summary>3. Why is using a useRef(false) flag to block the second effect run an anti-pattern?</summary>
It masks missing cleanups and breaks real remounts in production (for example, when <code>&lt;Activity&gt;</code> toggles from <code>hidden</code> back to <code>visible</code>).
</details>

<details>
<summary>4. Which functions are double-invoked by StrictMode?</summary>
Function component bodies, <code>useState</code> initializer functions, <code>useReducer</code> reducers, <code>useMemo</code> callbacks, and <code>useEffect</code> / <code>useLayoutEffect</code> setup + cleanup cycles.
</details>

<details>
<summary>5. How should fetch calls inside useEffect handle StrictMode?</summary>
Pass an <code>AbortController</code> signal to <code>fetch</code> (or your <code>ApiClient</code>), call <code>controller.abort()</code> in the cleanup function, and ignore <code>AbortError</code> in the catch block—or better yet, use TanStack Query in <code>model/</code>.
</details>

<details>
<summary>6. How does StrictMode help React Compiler 1.0?</summary>
React Compiler relies on render purity and immutability. StrictMode's double-invocation surfaces render-time mutations during development before they can cause subtle memoization bugs.
</details>

<details>
<summary>7. Can StrictMode be enabled incrementally in a legacy app?</summary>
Yes. You can wrap individual feature subtrees in <code>&lt;StrictMode&gt;</code> while migrating legacy code gradually.
</details>

<details>
<summary>8. Why do mutations belong in event handlers or Actions instead of useEffect?</summary>
Effects are for synchronizing with external systems and must be safe to re-run. User-triggered mutations (like creating an order) are not idempotent synchronization and belong in event handlers or React 19 Actions.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Symmetric Document Title Hook</summary>

```tsx
import { useEffect } from 'react';

export function useDocumentTitle(title: string) {
  useEffect(() => {
    const prev = document.title;
    document.title = title;
    return () => {
      document.title = prev;
    };
  }, [title]);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Safe Interval Hook</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useInterval(callback: () => void, delayMs: number | null) {
  const onTick = useEffectEvent(callback);

  useEffect(() => {
    if (delayMs === null) return;
    const id = window.setInterval(() => onTick(), delayMs);
    return () => window.clearInterval(id);
  }, [delayMs]);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): StrictMode-Safe Abortable Fetch Hook</summary>

```tsx
import { useEffect, useState } from 'react';

export function useAbortableJson<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    fetch(url, { signal: controller.signal })
      .then((r) => r.json() as Promise<T>)
      .then(setData)
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err.message : 'Request failed');
      });
    return () => controller.abort();
  }, [url]);

  return { data, error };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Immutable Reducer Safe Under Double-Invocation</summary>

```ts
type Action = { type: 'add'; item: string };

export function itemsReducer(state: string[], action: Action): string[] {
  switch (action.type) {
    case 'add':
      return [...state, action.item]; // Never state.push(action.item)
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Realtime Subscription Hook Behind Interface</summary>

```ts
import { useEffect } from 'react';

export interface RealtimeChannel {
  subscribe(onMessage: (msg: string) => void): () => void;
}

export function useRealtimeMessages(channel: RealtimeChannel, onMessage: (msg: string) => void) {
  useEffect(() => {
    const unsubscribe = channel.subscribe(onMessage);
    return () => unsubscribe();
  }, [channel, onMessage]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): StrictMode Cleanup Vitest Assertion</summary>

```tsx
import { StrictMode, useEffect } from 'react';
import { render } from '@testing-library/react';
import { expect, it, vi } from 'vitest';

function Probe({ onMount, onCleanup }: { onMount: () => void; onCleanup: () => void }) {
  useEffect(() => {
    onMount();
    return onCleanup;
  }, [onMount, onCleanup]);
  return null;
}

it('verifies mount -> cleanup -> mount sequence', () => {
  const onMount = vi.fn();
  const onCleanup = vi.fn();
  render(
    <StrictMode>
      <Probe onMount={onMount} onCleanup={onCleanup} />
    </StrictMode>
  );
  expect(onMount).toHaveBeenCalledTimes(2);
  expect(onCleanup).toHaveBeenCalledTimes(1);
});
```
</details>

---

**Navigation:** [← Previous: Bundlers Compared: Vite, Rspack, Turbopack](./07-bundlers-compared-vite-rspack-turbopack.md) | [Module Index](./README.md) | [Next: Monorepo Setup for React →](./09-monorepo-setup-for-react.md)
