# Rendering & Internals — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 transforms AST → HIR → SSA → reactive scopes emitting flat `_c()` memoization arrays.

> React Fiber architecture, cooperative work loop, double buffering, 31-bit Lane priority bitmasks, Render vs Commit vs Passive Effect phases, React Compiler 1.0 internals, and `<ViewTransition>` (React 19.3).

---

## Question 1: What is a React Fiber, and why did React replace the Stack Reconciler with the Fiber Reconciler?

### The Stack Reconciler Bottleneck
In React 15 and earlier, reconciliation was a synchronous recursive traversal down the JavaScript call stack:
- Once started, it **could not pause or yield** to the browser.
- A 35ms tree diff blocked input events (`click`, `keydown`) and missed the 16.6ms (60fps) frame budget.

### The Fiber Solution
A **Fiber** is a plain JS object representing a unit of work for a component or host element, organized as a **singly linked tree** (`child`, `sibling`, `return`) rather than a call stack:

```ts
interface FiberNode {
  tag: WorkTag;
  key: string | null;
  type: unknown;
  stateNode: unknown;        // DOM node, class instance, or FragmentInstance
  return: FiberNode | null;  // Parent fiber
  child: FiberNode | null;   // First child fiber
  sibling: FiberNode | null; // Next sibling fiber
  lanes: Lanes;              // 31-bit priority bitmask
  alternate: FiberNode | null; // Link between current <-> workInProgress
  memoizedState: unknown;    // Head of hook linked list
}
```

Because traversal uses explicit pointers (`workInProgress = nextUnitOfWork`), the work loop can check `shouldYield()` between fibers, yield to the browser to paint or process a keystroke, and resume later.

---

## Question 2: Explain Double Buffering (`current` vs `workInProgress` Fiber trees).

### The Double Buffering Pattern
React maintains two Fiber trees in memory:
1. **`current` tree**: Mirrors the exact DOM currently painted on screen.
2. **`workInProgress` (WIP) tree**: A draft tree built off-screen during the interruptible Render Phase.

```text
                   HostRoot (FiberRootNode)
                     │
       currentFiber ─┼────────── alternate ──────────▶ workInProgressFiber
    (On-Screen DOM)                                      (Draft Diff Tree)
```

### Atomic Swap in the Commit Phase
1. During the Render Phase, React clones/reuses nodes from `current` into `workInProgress` via `.alternate`.
2. If a high-priority update interrupts a Transition render, React can discard `workInProgress` without ever touching the real DOM.
3. Once rendering completes, the synchronous **Commit Phase** applies DOM mutations and executes a single atomic pointer swap:

```ts
root.current = finishedWork;
```

This guarantees users never see half-updated or torn UI.

---

## Question 3: How does React's 31-bit Lanes Model schedule and interrupt concurrent tasks?

### Bitmask Priorities
React 18/19 uses a **31-bit Lane bitmask** (fitting in a 32-bit signed SMI integer in V8):

```ts
const SyncLane =            0b0000000000000000000000000000001;
const InputContinuousLane = 0b0000000000000000000000000000100;
const DefaultLane =         0b0000000000000000000001000000000;
const TransitionLanes =     0b0000000001111111110000000000000;
```

### Why Bitmasks Beat Numeric Priorities
- **Set operations in O(1)**: Combine pending work with bitwise OR (`lanes |= nextLane`), check work with bitwise AND (`(lanes & renderLanes) !== 0`), and clear completed lanes with `lanes &= ~renderLanes`.
- **Preemption**: If a `TransitionLane` render is mid-flight and a user types (`SyncLane`), React detects higher-priority pending lanes, aborts the transition work, flushes the `SyncLane` update immediately, and restarts the transition afterward.
- **Starvation Prevention**: React tracks `expirationTimes` per lane; if a low-priority lane is starved repeatedly, it expires and upgrades to synchronous execution.

---

## Question 4: How does React Compiler 1.0 automate memoization under the hood?

### HIR, SSA, and Reactive Scopes
React Compiler 1.0 is a build-time Babel/Vite transform:
1. **Lower to HIR (High-level Intermediate Representation)** and convert to **SSA (Static Single Assignment)** form so every variable assignment has a unique version.
2. **Alias & Mutability Analysis**: Tracks which values are mutated locally vs frozen after creation (e.g., JSX props).
3. **Reactive Scope Grouping**: Groups expressions sharing dependencies into memoization blocks.
4. **Emit Flat `_c()` Cache**: Instead of nested `useMemo`/`useCallback` hooks, the compiler inserts a flat slot array on the Fiber:

```js
// Simplified compiler output
import { c as _c } from 'react/compiler-runtime';

function PriceRow(props) {
  const $ = _c(4);
  let t0;
  if ($[0] !== props.price || $[1] !== props.taxRate) {
    t0 = formatCurrency(props.price * (1 + props.taxRate));
    $[0] = props.price;
    $[1] = props.taxRate;
    $[2] = t0;
  } else {
    t0 = $[2];
  }
  let t1;
  if ($[3] !== t0) {
    t1 = _jsx('span', { children: t0 });
    $[3] = t0;
    $[4] = t1;
  } else {
    t1 = $[4];
  }
  return t1;
}
```

> **Key Advantage**: Even JSX elements themselves (`t1`) are memoized when their inputs don't change, eliminating manual `React.memo`, `useMemo`, and `useCallback` across pure `ui/` and `model/` layers.

---

## Question 5: Trace the exact execution order of Render Phase, Commit Phase, and Passive Effects.

### Three Distinct Phases
1. **Render Phase (Pure, Interruptible)**:
   - Calls component functions, runs `useMemo`, evaluates JSX, diffs Fibers, and builds an effect/mutation list.
   - **Must have zero side effects**—React may run it multiple times or discard it.
2. **Commit Phase (Synchronous, Uninterruptible)**:
   - **BeforeMutation**: Reads DOM snapshots (`getSnapshotBeforeUpdate`).
   - **Mutation**: Inserts, updates, and removes DOM nodes; runs `useLayoutEffect` cleanups; swaps `root.current = finishedWork`.
   - **Layout**: Runs `useLayoutEffect` setup callbacks and attaches `ref`s *synchronously before the browser paints*.
3. **Passive Effects Phase (Asynchronous, Post-Paint)**:
   - After the browser paints the frame, React schedules `useEffect` cleanups followed by `useEffect` setups so they do not block visual paint.

---

## Question 6: How do React 19.2 Performance Tracks and React 19.3 `<ViewTransition>` improve rendering observability and transitions?

### Performance Tracks (React 19.2+)
React 19.2 integrates custom **Scheduler & Components tracks** directly into Chrome DevTools Performance recordings. You can see exact Lane priorities (`Blocking`, `Transition`, `Idle`), Suspense boundaries waiting, and which component triggered a commit without guessing.

### `<ViewTransition>` (React 19.3)
`<ViewTransition>` wraps subtrees whose DOM changes happen inside `startTransition`, `useDeferredValue`, or `Suspense` reveals, coordinating with the browser's `document.startViewTransition()` API automatically:

```tsx
// ui/GalleryView.tsx (presentational ui/ component)
import { ViewTransition } from 'react';

export function GalleryView({ activePhoto }: { activePhoto: { id: string; url: string } }) {
  return (
    <ViewTransition name={`photo-${activePhoto.id}`}>
      <img src={activePhoto.url} alt="" className="rounded-lg" />
    </ViewTransition>
  );
}
```

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Does `setState` always trigger a re-render if you pass the exact same value?</summary>

No. React checks `Object.is(prevState, nextState)`. If `true`, React bails out. One nuance: if a component is currently *not* idle and has queued updates, it may run the render function once more to verify the bailout, then skip rendering children ("eager bailout" vs "shallow bailout").

</details>

<details>
<summary>Trap 2: Why can `useLayoutEffect` hurt INP if overused?</summary>

`useLayoutEffect` runs synchronously *after* DOM mutation and *before* browser paint. Reading `getBoundingClientRect()` and then mutating styles inside `useLayoutEffect` forces synchronous layout thrashing, inflating Presentation Delay in INP.

</details>

---

**Navigation:** [← Previous: Hooks & Closures](./01-hooks.md) | [Module Index](./README.md) | [Next: State Management →](./03-state-management.md)
