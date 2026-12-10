# How Hooks Work

- **Topic**: `17-react-internals`
- **React version**: React 16.8+ (React 19.3 baseline)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Hooks live in `react` + `react-dom` dispatchers; React Compiler 1.0 automates `useMemo`/`useCallback` via `_c()` slots, while `eslint-plugin-react-hooks` v7 enforces hook rules and Compiler diagnostics.

---

## 1. Concept Overview

Hooks allow function components to hold persistent state and side-effect lifecycles without classes. Internally, there is no magic: each function component's [Fiber](./00-fiber-architecture.md) stores a **singly-linked list of Hook objects** on `fiber.memoizedState`, matched strictly by **call order** on every render.

```mermaid
flowchart LR
    Fiber["Component Fiber\n(memoizedState)"] --> H1["Hook #1 (useState)\nmemoizedState: 'Ana'\nqueue: pending -> ..."]
    H1 -->|next| H2["Hook #2 (useState)\nmemoizedState: 30\nqueue: null"]
    H2 -->|next| H3["Hook #3 (useRef)\nmemoizedState: { current: null }"]
    H3 -->|next| H4["Hook #4 (useEffect)\nmemoizedState: { tag, create, deps }"]
```

Because React identifies hooks by their **position in the linked list** rather than variable names, calling a hook conditionally or inside a loop shifts every subsequent hook's slot and corrupts state.

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Hooks belong in `model/` (and neutral `shared/dom-hooks`)**: View-model hooks (`use*ViewModel`) attach their state, effects, and queries to the calling container's Fiber.
- **`ui/` stays hook-free (or only ephemeral visual state)**: Presentational components receive plain props and callbacks, keeping them trivially testable without mocking dispatchers.
- **`domain/` never imports React**: Zero hooks, zero Fiber coupling.

---

## 2. Key Mechanics & Architecture

### The Current Dispatcher & Mount vs. Update

React maintains a global `ReactSharedInternals.H` pointer (the **Hook Dispatcher**). Outside of rendering, it points to `ContextOnlyDispatcher` (which throws `"Invalid hook call"`). Inside `renderWithHooks(current, workInProgress, Component)`:
- **On Mount (`current === null`)**: Dispatcher is set to `HooksDispatcherOnMount`. Each hook allocates a new `Hook` node and appends it to `workInProgress.memoizedState`.
- **On Update (`current !== null`)**: Dispatcher is set to `HooksDispatcherOnUpdate`. Each hook advances `workInProgressHook = currentHook.next`, clones the node, and processes its update queue.

### Hook Node & Circular Update Queue

```ts
// Conceptual internal Hook shape
type Hook = {
  memoizedState: unknown;          // Current state, { current } ref, [val, deps], or Effect
  baseState: unknown;              // Base state before skipped lower-priority updates
  baseQueue: Update | null;        // Skipped updates to rebase later
  queue: UpdateQueue | null;       // Circular linked list of pending updates
  next: Hook | null;               // Pointer to next hook in the fiber's list
};
```

When `setState(action)` is called, React does **not** mutate `memoizedState` immediately. It appends an `Update` node to `hook.queue.pending` (a circular linked list) and schedules a render lane on the Fiber. During the next render, `updateReducer` walks the queue in order, computes the new state, and checks `Object.is(newState, prevState)` for an eager bailout.

### `useContext` and `use()` Are Exceptions

Unlike `useState` or `useEffect`, **`useContext` and React 19's `use(Context | Promise)` do not allocate a Hook node** in `fiber.memoizedState`. Instead, `readContext` reads the context value directly and appends a dependency link to `fiber.dependencies`. Because it occupies no slot, `use(Context)` and `use(promise)` can be called conditionally inside `if` statements or loops.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Hook bodies (`useState`, `useMemo`) run during the **Render phase**; `useLayoutEffect` runs synchronously in Commit (Layout); `useEffect` runs asynchronously after paint (Passive). |
| **Batching Semantics** | Multiple `setState` calls queue into `hook.queue.pending` and flush together in a single render pass. |
| **StrictMode Behavior** | In dev, React runs `renderWithHooks` twice (using a special `HooksDispatcherOnRerender` check) and runs `useState(init)` initializers and `useEffect` mount/cleanup twice to catch impure logic. |
| **React Compiler Impact** | Compiler 1.0 replaces most manual `useMemo`/`useCallback` slots with a flat `fiber.memoCache` array (`_c()`), reducing linked-list traversal overhead. |

---

## 3. Real-World Code Examples

### Example 1: Toy Hook Dispatcher (Mental Model Verification)

```ts
// domain/toyHooks.ts — Standalone mental-model simulator (not React itself)
export function createHookRuntime() {
  const slots: unknown[] = [];
  let cursor = 0;

  function useState<T>(initial: T): [T, (next: T | ((prev: T) => T)) => void] {
    const idx = cursor++;
    if (!(idx in slots)) slots[idx] = initial;

    const setState = (next: T | ((prev: T) => T)) => {
      const prev = slots[idx] as T;
      slots[idx] = typeof next === 'function' ? (next as (p: T) => T)(prev) : next;
    };

    return [slots[idx] as T, setState];
  }

  function render<P>(fn: (props: P) => string, props: P): string {
    cursor = 0;
    return fn(props);
  }

  return { useState, render };
}
```

`Output:`
```text
Render 1: cursor resets to 0 -> slot[0] initialized to 0 -> returns "Count: 0"
setCount(c => c + 1) -> updates slot[0] to 1
Render 2: cursor resets to 0 -> reads slot[0] = 1 -> returns "Count: 1"
```

### Example 2: Layered `model/` View-Model with Functional Updates & `useEffect`

```ts
// domain/poll.ts — Pure TS
export interface PollState {
  readonly ticks: number;
  readonly active: boolean;
}

export const nextTick = (state: PollState): PollState => ({
  ...state,
  ticks: state.ticks + 1,
});
```

```ts
// model/usePollViewModel.ts — Hooks live in model/, never in ui/
import { useEffect, useState } from 'react';
import { nextTick, type PollState } from '../domain/poll';

export function usePollViewModel(intervalMs = 1000) {
  const [poll, setPoll] = useState<PollState>({ ticks: 0, active: false });

  useEffect(() => {
    if (!poll.active) return;
    const id = setInterval(() => {
      // Functional updater avoids stale closure over `poll`
      setPoll((prev) => nextTick(prev));
    }, intervalMs);
    return () => clearInterval(id);
  }, [poll.active, intervalMs]);

  return {
    ticks: poll.ticks,
    active: poll.active,
    onToggle: () => setPoll((prev) => ({ ...prev, active: !prev.active })),
  };
}
```

```tsx
// ui/PollWidget.tsx — Strictly presentational (zero hooks)
export interface PollWidgetProps {
  ticks: number;
  active: boolean;
  onToggle: () => void;
}

export function PollWidget({ ticks, active, onToggle }: PollWidgetProps) {
  return (
    <div>
      <span>Ticks: {ticks}</span>
      <button type="button" onClick={onToggle}>
        {active ? 'Pause' : 'Start'}
      </button>
    </div>
  );
}
```

### Example 3: Failure Mode & Fix — Conditional Hook Corrupting Slots

```tsx
// BAD: Conditional hook shifts cursor on re-render -> React throws "Rendered fewer hooks"
export function BrokenProfile({ isAdmin }: { isAdmin: boolean }) {
  if (isAdmin) {
    const [badge] = useState('ADMIN'); // Hook #1 only when isAdmin === true!
    void badge;
  }
  const [name] = useState('Guest'); // Hook #2 when isAdmin=true, Hook #1 when isAdmin=false!
  return <span>{name}</span>;
}

// GOOD: Call hooks unconditionally at the top level; branch on the value instead
export function FixedProfile({ isAdmin }: { isAdmin: boolean }) {
  const [badge] = useState('ADMIN');
  const [name] = useState('Guest');
  return <span>{isAdmin ? `${name} (${badge})` : name}</span>;
}
```

### Example 4: Modern React 19 — Conditional `use(Context)` & `useEffectEvent`

```tsx
// model/useThemeAwareLogger.ts — React 19.2+ useEffectEvent + React 19 use()
import { createContext, use, useEffect, useEffectEvent } from 'react';

export const ThemeContext = createContext<'light' | 'dark'>('light');

export function useThemeAwareLogger(pageId: string, includeTheme: boolean) {
  // Valid in React 19+: use(Context) does NOT occupy a hook slot, so conditional call is legal
  const theme = includeTheme ? use(ThemeContext) : 'light';

  // React 19.2+: useEffectEvent reads latest `theme` without re-triggering the effect on theme change
  const logVisit = useEffectEvent((id: string) => {
    console.debug(`Visited ${id} in ${theme} mode`);
  });

  useEffect(() => {
    logVisit(pageId);
  }, [pageId]);
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling hooks inside `if`, loops, or after early `return`** | Shifts the `fiber.memoizedState` linked-list cursor, mismatching hook slots. | Always call hooks unconditionally at the top level of `model/` hooks or components. |
| **Calling `setCount(count + 1)` multiple times in one handler** | Each call closes over the current render's `count` snapshot, overwriting previous queued updates. | Use functional updaters: `setCount((c) => c + 1)`. |
| **Mutating state objects in place (`state.items.push(x); setState(state)`)** | `Object.is(prev, next)` returns `true` (same reference), so React bails out and skips re-rendering. | Return a new immutable reference (`[...state.items, x]`). |
| **Suppressing `react-hooks/exhaustive-deps` with eslint-disable** | Leaves stale closures inside `useEffect` and hides data dependencies from React Compiler 1.0. | Fix dependencies, use functional updaters, or extract non-reactive logic with `useEffectEvent`. |
| **Sharing state by importing the same custom hook in two components** | Each caller's Fiber allocates its own `memoizedState` slots—custom hooks share *logic*, not *state*. | Lift state up, use Context, or use a `state/` store (Zustand). |
| **Calling `useState`/`useQuery` inside `ui/` components** | Couples presentational JSX to Fiber state and data-fetching, violating layer boundaries. | Keep hooks in `model/` view-models and pass plain props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Effect Linked List (`fiber.updateQueue`)**: During render, `useEffect` and `useLayoutEffect` append `Effect` objects (`{ tag, create, destroy, deps, next }`) onto a separate circular linked list on `fiber.updateQueue` (distinct from `fiber.memoizedState`).
2. **Dependency Comparison (`areHookInputsEqual`)**: On update, React iterates `prevDeps` and `nextDeps` comparing each item with `Object.is`. If all match, the effect's `HookFlags` omits `HookHasEffect`, so the commit phase skips running it.
3. **Eager State Bailout**: When `setState` is called on a Fiber with *no* pending work (`fiber.lanes === NoLanes`), React can eagerly compute `nextState = reducer(lastState, action)` right inside `dispatchSetState`. If `Object.is(nextState, lastState)`, React returns immediately without even scheduling a Fiber render.
4. **React 19 `useActionState`**: Replaces `useFormState` (`react-dom`). Internally, it composes a reducer/queue with `startTransition` and tracks `isPending` automatically for async Form Actions.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Eliminates the need for manual `useMemo` and `useCallback` in most components by storing dependencies in `fiber.memoCache` (`_c()`), which uses a flat array instead of allocating linked-list Hook nodes.
- **Lazy `useState(() => compute())`**: Passing an initializer function ensures `compute()` runs only during `mountState` (never on updates), avoiding wasted work on every re-render.
- **Linting**: `eslint-plugin-react-hooks` v7.1+ bundles both Rules of Hooks (`rules-of-hooks`, `exhaustive-deps`) and React Compiler purity diagnostics into a single flat-config preset.

---

## 7. Accessibility (a11y) & Usability

- **Stable `useId()` for ARIA bindings**: `useId` generates a deterministic, hydration-safe string stored in a hook slot—ideal for linking `<label htmlFor={id}>` and `aria-describedby={id}` in `ui/` primitives.
- **Focus restoration in `useLayoutEffect`**: Because `useLayoutEffect` runs synchronously in the Layout commit sub-phase before browser paint, calling `.focus()` or measuring `getBoundingClientRect()` prevents visible focus jumps for keyboard users.

---

## 8. Testing & Verification Patterns

Test `model/` hooks with `renderHook` and `ui/` components with pure props:

```tsx
// model/usePollViewModel.test.ts — Testing hook state & interval cleanup
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { usePollViewModel } from './usePollViewModel';

describe('usePollViewModel', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it('increments ticks when active and cleans up on pause', () => {
    const { result } = renderHook(() => usePollViewModel(500));
    expect(result.current.ticks).toBe(0);

    act(() => result.current.onToggle());
    act(() => vi.advanceTimersByTime(1500));
    expect(result.current.ticks).toBe(3);

    act(() => result.current.onToggle());
    act(() => vi.advanceTimersByTime(1000));
    expect(result.current.ticks).toBe(3);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Hook rules enforced; `useEffect` cleanup ran asynchronously after paint, but some edge cases weren't batched outside events. | Upgrade to `createRoot` in 18 for full automatic batching. |
| **React 18** | Added `useId`, `useTransition`, `useDeferredValue`, `useSyncExternalStore`; StrictMode simulates unmount/remount on effects in dev. | Ensure all `useEffect`s have idempotent cleanup functions. |
| **React 19 (19.3)** | Added `use(Promise \| Context)`, `useActionState`, `useOptimistic`; React 19.2 added `useEffectEvent`; `useFormState` deprecated. | Replace `useFormState` with `useActionState`; use `useEffectEvent` instead of suppressing `exhaustive-deps`. |

---

## 10. Security & Hardening

- **Never store secrets in `useState` if serialized to DOM**: Hook state is client-side JS memory; avoid keeping raw API keys or sensitive tokens in component state where browser extensions or XSS could read them.
- **Two copies of React**: Bundler misconfigurations (e.g., linked monorepo packages) can load two instances of `ReactSharedInternals`, causing `"Invalid hook call"` and breaking dispatcher isolation. Enforce `resolve.dedupe: ['react', 'react-dom']` in Vite 8.4.

---

## 11. Real-World Case Study

**Scenario**: A real-time chat view suffered from duplicate WebSocket messages and stale user-mention autocompletes whenever a user switched rooms quickly.

**Root Cause & Fix**:
1. The `useEffect` subscribing to the WebSocket closed over an outdated `activeRoom` object and lacked a cleanup unsubscribe, while `setMessages([...messages, incoming])` captured stale `messages` from Render #1.
2. Moving the subscription into `model/useChatRoomViewModel.ts` with `setMessages((prev) => appendMessage(prev, incoming))`, a proper `return () => socket.unsubscribe(roomId)` cleanup, and React 19.2's `useEffectEvent` for reading current notification preferences eliminated both stale closures and duplicate listeners.

---

## 12. Interview Q&A

<details>
<summary>1. How does React know which `useState` call corresponds to which state variable?</summary>

React does not know variable names. It stores hooks as a singly-linked list on `fiber.memoizedState` and matches each hook call by its **exact call order** (cursor index) on every render.
</details>

<details>
<summary>2. Why can't hooks be called inside `if` statements or loops?</summary>

If a hook is skipped on a re-render, all subsequent hook calls shift up by one position in the linked list, reading the wrong `Hook` node's `memoizedState` and `queue`. React detects the mismatched hook count in dev and throws an error.
</details>

<details>
<summary>3. Why is React 19's `use(Context)` allowed inside `if` blocks while `useContext` is not (by lint rule)?</summary>

Neither `useContext` nor `use()` allocates a node in `fiber.memoizedState`—they read from the Context stack and register on `fiber.dependencies`. React 19's `use()` API explicitly relaxes the Rules-of-Hooks restriction for `use()` so you can read Context or Promises conditionally after early returns.
</details>

<details>
<summary>4. What happens internally when you call `setState(nextValue)`?</summary>

React creates an `Update` object tagged with the current priority lane, appends it to `hook.queue.pending` (a circular linked list), and schedules a render on the Fiber. If the Fiber has no pending work, React may eagerly compute the next state and bail out if `Object.is(next, prev)` is `true`.
</details>

<details>
<summary>5. Explain why `setCount(count + 1)` three times in one click only increments by 1.</summary>

`count` is a `const` captured from the current render's closure. All three calls enqueue an update with the same literal value (`0 + 1 = 1`). Using `setCount((c) => c + 1)` queues three updater functions that each receive the previous queued result, producing `3`.
</details>

<details>
<summary>6. What causes `"Invalid hook call"` in a Vite/monorepo app?</summary>

Three causes: (1) calling a hook outside a function component or custom hook (e.g., in an event handler or `domain/` file), (2) mismatched `react` and `react-dom` versions, or (3) duplicate copies of `react` in the bundle so the component's `useState` reads a different `ReactSharedInternals.H` dispatcher than the renderer.
</details>

<details>
<summary>7. How do `useEffect` and `useLayoutEffect` differ in the Fiber lifecycle?</summary>

Both record `Effect` objects on `fiber.updateQueue` during render. In the Commit phase, `useLayoutEffect` runs **synchronously** during the Layout sub-phase (after DOM mutation, before browser paint), while `useEffect` (passive) is scheduled to run **asynchronously after** the browser paints.
</details>

<details>
<summary>8. Does a custom hook share state between two components that call it?</summary>

No. A custom hook is just a function that calls built-in hooks. When Component A and Component B each call `useCounter()`, their hook slots are allocated on Component A's Fiber and Component B's Fiber respectively. Custom hooks share *logic*, not *state*.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Stale Closure in a Counter Interval</summary>

Fix this `useEffect` so the counter increments every second instead of getting stuck at `1`:
```tsx
function Timer() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setCount(count + 1), 1000);
    return () => clearInterval(id);
  }, []);
  return <span>{count}</span>;
}
```

**Solution:**
```tsx
function Timer() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setCount((c) => c + 1), 1000);
    return () => clearInterval(id);
  }, []);
  return <span>{count}</span>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fix Conditional Hook Order Violation</summary>

Refactor `UserBanner` so hooks are never skipped on early return:
```tsx
function UserBanner({ user }: { user: { name: string } | null }) {
  if (!user) return <p>Guest</p>;
  const [expanded, setExpanded] = useState(false);
  return <button onClick={() => setExpanded((e) => !e)}>{user.name} ({String(expanded)})</button>;
}
```

**Solution:**
```tsx
function UserBanner({ user }: { user: { name: string } | null }) {
  const [expanded, setExpanded] = useState(false);
  if (!user) return <p>Guest</p>;
  return (
    <button type="button" onClick={() => setExpanded((e) => !e)}>
      {user.name} ({String(expanded)})
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Add `useEffect` Support to `createHookRuntime`</summary>

Extend `createHookRuntime` from Example 1 with a `useEffect(fn, deps)` that compares dependencies with `Object.is` and runs after `render`.

**Solution:**
```ts
export function createHookRuntimeWithEffects() {
  const slots: unknown[] = [];
  const pendingEffects: Array<() => void> = [];
  let cursor = 0;

  function useEffect(effect: () => void | (() => void), deps?: readonly unknown[]) {
    const idx = cursor++;
    const prev = slots[idx] as { deps?: readonly unknown[]; cleanup?: () => void } | undefined;
    const changed = !prev || !deps || !prev.deps || deps.some((d, i) => !Object.is(d, prev.deps![i]));

    if (changed) {
      pendingEffects.push(() => {
        prev?.cleanup?.();
        const cleanup = effect();
        slots[idx] = { deps, cleanup: typeof cleanup === 'function' ? cleanup : undefined };
      });
    }
  }

  function render(fn: () => string): string {
    cursor = 0;
    const out = fn();
    while (pendingEffects.length) pendingEffects.shift()!();
    return out;
  }

  return { useEffect, render };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Migrate `useFormState` to React 19 `useActionState`</summary>

Update a legacy form view-model from `useFormState` (`react-dom`) to `useActionState` (`react`) with pending state.

**Solution:**
```tsx
// model/useSignupViewModel.ts
import { useActionState } from 'react';

async function submitEmail(_prev: { message: string }, formData: FormData) {
  const email = String(formData.get('email') ?? '');
  return { message: email ? `Subscribed ${email}` : 'Email required' };
}

export function useSignupViewModel() {
  const [state, formAction, isPending] = useActionState(submitEmail, { message: '' });
  return { message: state.message, formAction, isPending };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a `renderHook` Test Proving Custom Hooks Don't Share State</summary>

Write a Vitest test mounting two independent instances of a `useCounter` hook and asserting their states remain isolated.

**Solution:**
```ts
import { act, renderHook } from '@testing-library/react';
import { useState } from 'react';
import { describe, expect, it } from 'vitest';

function useCounter() {
  const [count, setCount] = useState(0);
  return { count, inc: () => setCount((c) => c + 1) };
}

describe('hook slot isolation', () => {
  it('keeps state independent across two callers', () => {
    const first = renderHook(() => useCounter());
    const second = renderHook(() => useCounter());

    act(() => first.result.current.inc());
    expect(first.result.current.count).toBe(1);
    expect(second.result.current.count).toBe(0);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Eager Bailout Verification</summary>

Explain why `onClick={() => setValue(sameValue)}` logs `"render"` at most once (or zero times) in React 19, and write a Vitest test verifying no extra render occurs when setting an `Object.is`-identical value.

**Solution:**
When `setValue(sameValue)` is called on an idle Fiber, React computes the next state eagerly and sees `Object.is(sameValue, currentState) === true`, bailing out before scheduling a render. (If one update was already queued, React renders once to verify, then bails out on subsequent identical sets.)
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { useState } from 'react';
import { describe, expect, it } from 'vitest';

describe('Object.is bailout', () => {
  it('skips re-render when setting identical primitive', async () => {
    const user = userEvent.setup();
    let renders = 0;
    function Box() {
      renders++;
      const [val, setVal] = useState('A');
      return <button onClick={() => setVal('A')}>{val}</button>;
    }
    render(<Box />);
    expect(renders).toBe(1);
    await user.click(screen.getByRole('button'));
    expect(renders).toBe(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: 01 — Reconciliation](./01-reconciliation.md) | [Module Index](./README.md) | [Next: 03 — Scheduler and Lanes →](./03-scheduler-and-lanes.md)
