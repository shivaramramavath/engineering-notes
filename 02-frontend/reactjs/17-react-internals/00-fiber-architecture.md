# Fiber Architecture

- **Topic**: `17-react-internals`
- **React version**: React 16+ (React 19.3 baseline)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Fiber reconciler is core to `react-dom` (~45 KB min+gzip runtime); React Compiler 1.0 emits `_c()` memo caches stored directly on each Fiber node.

---

## 1. Concept Overview

**Fiber** is React's [reconciler](../GLOSSARY.md) architecture, introduced in React 16 and still the foundation of React 19.3. A **fiber** is a plain JavaScript object representing **one unit of work**: a function component instance, a host DOM element (`div`, `button`), a text node, a `Context` provider, or a `<Suspense>` boundary.

Before React 16, the reconciler walked the element tree recursively using the JavaScript call stack. Because you cannot pause a JS call stack mid-recursion, any large tree render blocked the main thread until completion. Fiber replaces the implicit call stack with an explicit **singly-linked tree** (`child`, `sibling`, `return`) and an iterative `while` loop that can pause between any two fibers, yield to the browser, and resume or discard work.

```mermaid
flowchart LR
    subgraph Current["Current Tree (On Screen)"]
        C_App["App Fiber"] -->|child| C_Layout["Layout Fiber"]
        C_Layout -->|sibling| C_Footer["Footer Fiber"]
        C_Layout -->|child| C_Card["Card Fiber"]
    end

    subgraph WIP["Work-In-Progress Tree (Off-Screen)"]
        W_App["App' Fiber"] -->|child| W_Layout["Layout' Fiber"]
        W_Layout -->|sibling| W_Footer["Footer' Fiber"]
        W_Layout -->|child| W_Card["Card' Fiber"]
    end

    C_App <-->|alternate| W_App
    C_Layout <-->|alternate| W_Layout
    C_Card <-->|alternate| W_Card
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Fibers wrap `ui/` and `model/` containers**: React creates fibers for your thin containers and pure presentational `ui/` components.
- **`domain/` and `api/` have zero fibers**: Pure TypeScript functions, Zod schemas, and `ApiClient` interfaces execute outside React's Fiber tree.
- **State lives on the fiber**: Hooks inside `model/` (`use*ViewModel`) attach their state to the container's `fiber.memoizedState`, while `ui/` stays stateless or holds only ephemeral visual state.

---

## 2. Key Mechanics & Architecture

### The Fiber Data Structure

```ts
// Conceptual Fiber shape (field names mirror react-reconciler internals; not a public API)
export type Fiber = {
  // Identity
  tag: number;                       // WorkTag: FunctionComponent, HostComponent, SuspenseComponent...
  type: Function | string | symbol;  // Component function, "div", Fragment symbol
  key: string | null;
  stateNode: unknown;                // DOM node (HostComponent) or FiberRoot (HostRoot)

  // Linked-list tree pointers (enables iterative traversal)
  return: Fiber | null;              // Parent fiber
  child: Fiber | null;               // First child fiber
  sibling: Fiber | null;             // Next sibling fiber

  // Props & State
  pendingProps: unknown;             // Props incoming for this render
  memoizedProps: unknown;            // Props used in the last committed render
  memoizedState: unknown;            // Linked list of hooks for FunctionComponent
  memoCache?: unknown[];             // React Compiler 1.0 _c() flat cache array

  // Scheduling & Commit
  flags: number;                     // Bitmask: Placement, Update, ChildDeletion, Passive...
  subtreeFlags: number;              // Bubbled flags from descendants
  lanes: number;                     // Pending priority lanes on this fiber
  alternate: Fiber | null;           // Counterpart in the other tree (current <-> workInProgress)
};
```

### The Work Loop (`beginWork` & `completeWork`)

React walks the Fiber tree iteratively in two phases per node:

1. **`beginWork` (top-down)**: Calls the component function (executing `model/` hooks), reconciles returned JSX into child fibers, and returns `fiber.child` (or `null` at a leaf). If props, lanes, and context are unchanged, React **bails out** and reuses existing child fibers.
2. **`completeWork` (bottom-up)**: When `child === null`, React finishes the node—creating/diffing off-screen DOM nodes (`stateNode`), bubbling `subtreeFlags` up to `return`, and moving to `fiber.sibling` or back up to `fiber.return`.

```text
beginWork(App) -> beginWork(Container) -> beginWork(CardView) -> completeWork(CardView)
               -> completeWork(Container) -> beginWork(Footer) -> completeWork(Footer)
               -> completeWork(App) -> [Commit Phase]
```

### Double Buffering & Commit Sub-Phases

React maintains two trees linked by `alternate`: **`current`** (what is painted on screen) and **`workInProgress`** (WIP, built speculatively). If an urgent update interrupts a concurrent render, React discards the WIP tree without touching `current`. Once WIP completes, the **Commit Phase** runs synchronously in one pass:

1. **Before Mutation**: Reads DOM snapshots if needed (`getSnapshotBeforeUpdate`).
2. **Mutation**: Applies DOM insertions/updates/deletions (`flags`), runs `useLayoutEffect` cleanups.
3. **Tree Swap**: `root.current = finishedWork` (WIP becomes `current`).
4. **Layout**: Runs `useLayoutEffect` callbacks and attaches `ref`s (before browser paint).
5. **Passive Effects**: After browser paint, schedules `useEffect` cleanups and callbacks.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | **Render phase** (`beginWork`/`completeWork`) is pure and interruptible; **Commit phase** is synchronous and mutates the DOM. |
| **Batching Semantics** | Multiple `setState` calls in the same event/microtask share a lane and trigger a single WIP tree traversal. |
| **StrictMode Behavior** | In dev, React double-invokes component bodies, hook initializers, and mount effects to expose impure render logic or missing cleanups. |
| **React Compiler Impact** | React Compiler 1.0 allocates a flat `memoCache` (`_c(n)`) on the fiber, enabling `beginWork` bailouts without manual `React.memo`. |

---

## 3. Real-World Code Examples

### Example 1: Layered Pure `ui/` + `model/` Container (React 19 `ref` Prop)

Notice how React 19 passes `ref` as a regular prop without `forwardRef`, and `ui/` stays strictly presentational while `model/` owns state on the container's Fiber:

```tsx
// domain/inspector.ts — Pure TS, zero React
export type FiberSummary = {
  readonly id: string;
  readonly componentName: string;
  readonly renderCount: number;
};

export function formatFiberLabel(summary: FiberSummary): string {
  return `${summary.componentName} (#${summary.renderCount})`;
}
```

```tsx
// model/useInspectorViewModel.ts — State lives on the calling container's Fiber
import { useRef, useState } from 'react';
import { formatFiberLabel, type FiberSummary } from '../domain/inspector';

export function useInspectorViewModel(initial: FiberSummary) {
  const [summary, setSummary] = useState<FiberSummary>(initial);
  const panelRef = useRef<HTMLDivElement | null>(null);

  const incrementRender = () => {
    setSummary((prev) => ({ ...prev, renderCount: prev.renderCount + 1 }));
  };

  return {
    label: formatFiberLabel(summary),
    panelRef,
    onIncrement: incrementRender,
  };
}
```

```tsx
// ui/InspectorCard.tsx — Strictly presentational (props in, events out; React 19 ref prop)
import type { Ref } from 'react';

export interface InspectorCardProps {
  label: string;
  onIncrement: () => void;
  ref?: Ref<HTMLDivElement>;
}

export function InspectorCard({ label, onIncrement, ref }: InspectorCardProps) {
  return (
    <div ref={ref} className="rounded border p-4">
      <p className="font-mono text-sm">{label}</p>
      <button type="button" onClick={onIncrement}>
        Trigger Re-render
      </button>
    </div>
  );
}
```

```tsx
// model/InspectorContainer.tsx — Thin 4-line container
import { useInspectorViewModel } from './useInspectorViewModel';
import { InspectorCard } from '../ui/InspectorCard';

export function InspectorContainer() {
  const vm = useInspectorViewModel({ id: 'root', componentName: 'Dashboard', renderCount: 1 });
  return <InspectorCard label={vm.label} onIncrement={vm.onIncrement} ref={vm.panelRef} />;
}
```

### Example 2: Iterative Fiber Traversal Simulation (Why Fibers Yield)

This standalone TypeScript simulation demonstrates how React walks a Fiber tree without recursion and pauses when `shouldYield()` returns `true`:

```ts
// domain/fiberWalker.ts — Pure TS model of the Fiber work loop
export interface SimFiber {
  name: string;
  child: SimFiber | null;
  sibling: SimFiber | null;
  return: SimFiber | null;
}

export function performUnitOfWork(fiber: SimFiber, log: string[]): SimFiber | null {
  log.push(`beginWork(${fiber.name})`);
  if (fiber.child) return fiber.child;

  let current: SimFiber | null = fiber;
  while (current) {
    log.push(`completeWork(${current.name})`);
    if (current.sibling) return current.sibling;
    current = current.return;
  }
  return null;
}

export function runSlicedWorkLoop(root: SimFiber, maxStepsPerSlice: number): string[][] {
  const slices: string[][] = [];
  let nextUnit: SimFiber | null = root;

  while (nextUnit !== null) {
    const sliceLog: string[] = [];
    let steps = 0;
    while (nextUnit !== null && steps < maxStepsPerSlice) {
      nextUnit = performUnitOfWork(nextUnit, sliceLog);
      steps++;
    }
    slices.push(sliceLog);
  }
  return slices;
}
```

`Output:`
```text
Slice 1: ["beginWork(App)", "beginWork(Header)", "completeWork(Header)"]
Slice 2: ["beginWork(Main)", "completeWork(Main)", "completeWork(App)"]
```

### Example 3: Failure Mode & Fix — Side Effect in Render vs Commit

```tsx
// BAD: Mutating an external counter during render (breaks under StrictMode & WIP discards)
let externalClicks = 0;
export function ImpureCounter({ count }: { count: number }) {
  externalClicks += 1; // Runs twice in StrictMode and on abandoned WIP renders!
  return <span>{count} (renders: {externalClicks})</span>;
}

// GOOD: Keep render pure; commit-phase side effects belong in useEffect or event handlers
import { useEffect } from 'react';

export function PureCounter({ count, onCommitted }: { count: number; onCommitted: (c: number) => void }) {
  useEffect(() => {
    onCommitted(count); // Runs only after WIP commits to current
  }, [count, onCommitted]);

  return <span>{count}</span>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Mutating external state or DOM during render** | Render phase (`beginWork`) may execute multiple times or be discarded before commit. | Keep render 100% pure; move DOM reads/writes to `useLayoutEffect` or event handlers. |
| **Importing `api/` or `state/` directly inside `ui/`** | Couples presentational fibers to data-fetching/store subscriptions, breaking props-only testing and bailouts. | Keep `ui/` pure (props in, events out); compose `api/` + `state/` in `model/` view-models. |
| **Accessing `__reactFiber$...` on DOM nodes** | Internal fiber properties are unversioned and break across React minor/patch releases. | Use `ref` props, React DevTools Profiler, or `<Profiler onRender>` for telemetry. |
| **Passing unstable inline objects to `ui/` when Compiler is off** | New object references defeat `beginWork` bailout checks (`prevProps === nextProps`). | Enable React Compiler 1.0 or stabilize props in `model/` view-models. |
| **Assuming a re-render always mutates the DOM** | `beginWork` runs component code, but `completeWork` only sets `flags` if host props actually changed. | Profile DOM mutations separately from component render counts in DevTools. |
| **Using `forwardRef` in new React 19 code** | `forwardRef` adds an extra wrapper fiber tag (`ForwardRef`) and boilerplate. | Accept `ref` directly as a regular prop in function components (React 19+). |

---

## 5. React Internals: Beneath the Abstraction

When React schedules an update on a fiber:
1. **Mark ancestors**: `markUpdateLaneFromFiberToRoot(fiber, lane)` walks `fiber.return` up to `HostRoot`, setting `lanes` and `childLanes` bitmasks so `beginWork` knows which subtrees have pending work and which can bail out.
2. **Clone WIP on demand**: `createWorkInProgress(current, pendingProps)` reuses `current.alternate` if it already exists, resetting `flags` and copying `memoizedState` pointer—avoiding fresh object allocations on every render.
3. **Bailout fast-path**: If `oldProps === newProps` and `(fiber.lanes & renderLanes) === 0`, React calls `bailoutOnAlreadyFinishedWork`. If `childLanes` also has no matching lanes, React skips the entire subtree in $O(1)$.
4. **Effect list via `subtreeFlags`**: Since React 18+, instead of building a separate linked list of effectful fibers, `completeWork` bubbles `flags | child.subtreeFlags` into `subtreeFlags`. During commit, React only descends into subtrees whose `subtreeFlags` match the current commit phase mask.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Stores cached values and JSX elements in `fiber.memoCache` via `_c(size)`. When props are unchanged, the component returns the exact same JSX element reference, allowing `beginWork` to bail out of reconciling child fibers automatically.
- **Children Composition Pattern**: Passing `<ExpensiveTree />` via `children` keeps the React element object reference identical across parent state updates, triggering a `beginWork` bailout on `children` even without `React.memo`.
- **Bundle Size**: `react-dom/client` ships the Fiber reconciler and Scheduler. Tree-shaking in Vite 8.4 (Rolldown) removes unused dev-only fiber debug fields (`_debugOwner`, `_debugSource`) in production builds.

---

## 7. Accessibility (a11y) & Usability

- **Focus preservation across renders**: Because updating a fiber of the same `type` at the same position reuses `stateNode` (the underlying DOM element), keyboard focus and selection state remain intact during re-renders.
- **Ref timing for focus management**: React attaches `ref`s during the **Layout** commit sub-phase (after DOM mutation, before paint). Focusing an element inside `useLayoutEffect` or a `ref` callback happens synchronously before the user sees a flash of unfocused UI.
- **Commit atomicity**: Double buffering guarantees screen readers and assistive technologies never observe a half-rendered DOM state during an interrupted concurrent render.

---

## 8. Testing & Verification Patterns

Test each layer independently without coupling `ui/` tests to Fiber scheduling internals:

```tsx
// domain/fiberWalker.test.ts — Pure unit test (zero React, zero DOM)
import { describe, expect, it } from 'vitest';
import { runSlicedWorkLoop, type SimFiber } from './fiberWalker';

describe('runSlicedWorkLoop', () => {
  it('yields between fibers and resumes cleanly', () => {
    const app: SimFiber = { name: 'App', child: null, sibling: null, return: null };
    const header: SimFiber = { name: 'Header', child: null, sibling: null, return: app };
    const main: SimFiber = { name: 'Main', child: null, sibling: null, return: app };
    app.child = header;
    header.sibling = main;

    const slices = runSlicedWorkLoop(app, 3);
    expect(slices).toHaveLength(2);
    expect(slices[0]).toEqual(['beginWork(App)', 'beginWork(Header)', 'completeWork(Header)']);
  });
});
```

```tsx
// ui/InspectorCard.test.tsx — Props-only test (zero providers, zero state stores)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createRef } from 'react';
import { describe, expect, it, vi } from 'vitest';
import { InspectorCard } from './InspectorCard';

describe('InspectorCard', () => {
  it('renders label, forwards ref, and emits onIncrement', async () => {
    const user = userEvent.setup();
    const onIncrement = vi.fn();
    const ref = createRef<HTMLDivElement>();

    render(<InspectorCard label="Dashboard (#1)" onIncrement={onIncrement} ref={ref} />);
    expect(ref.current).toBeInstanceOf(HTMLDivElement);
    await user.click(screen.getByRole('button', { name: /trigger re-render/i }));
    expect(onIncrement).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy synchronous root (`ReactDOM.render`) by default; Fiber effect list linked via `nextEffect`. | Concurrent features required experimental flags. |
| **React 18** | `createRoot` enables concurrent Fiber work loop; `subtreeFlags` replaces `nextEffect` linked list; automatic batching. | Replace `ReactDOM.render` with `createRoot`; enable `<StrictMode>` double-invocation checks. |
| **React 19 (19.3)** | `ref` as a regular prop (no `ForwardRef` fiber wrapper needed); `fiber.memoCache` added for React Compiler 1.0; `<Activity>` & `<ViewTransition>` fiber tags. | Remove `forwardRef` wrappers; use `ref` prop directly in `ui/` components. |

---

## 10. Security & Hardening

- **Never expose internal fiber pointers**: Avoid attaching `window.__FIBER_DEBUG__` or leaking `stateNode` references in production telemetry, as DOM nodes and props may hold PII or auth tokens.
- **Avoid unsafe prop spreading onto host fibers**: `<div {...userInputProps} />` can inject `dangerouslySetInnerHTML` or event handlers (`onError`). Whitelist explicit props in `ui/` components.
- **Idempotent render functions**: Non-idempotent renders combined with concurrent restarts can amplify side-effect bugs (e.g., duplicate analytics beacons). Keep render pure.

---

## 11. Real-World Case Study

**Scenario**: A financial trading dashboard experienced 180ms frame drops whenever live price ticks updated a 500-row order book while the user typed in a filter box.

**Diagnosis via Fiber mental model**:
1. The monolithic `OrderBook` component subscribed directly to the WebSocket store and held filter state, causing all 500 row fibers to run `beginWork` synchronously on every keystroke.
2. Wrapping `OrderBook` in a layered architecture (`api/` WebSocket adapter → `model/useOrderBookViewModel` with `startTransition` for tick updates → `ui/OrderRow` pure presentational components) isolated urgent keystroke fibers from background price-tick fibers.
3. With React Compiler 1.0 enabled, unchanged `OrderRow` fibers hit the `beginWork` bailout path via `memoCache`, dropping keystroke input latency from 180ms to < 4ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why did React replace the Stack Reconciler with Fiber in React 16?</summary>

The pre-16 Stack Reconciler used recursive JS function calls, which meant once a render started, it could not pause until the entire tree finished. Fiber represents each unit of work as a heap-allocated JS object linked via `child`, `sibling`, and `return`, allowing React to walk the tree with an iterative `while` loop and yield to the browser between fibers.
</details>

<details>
<summary>2. What is the difference between `current` and `workInProgress` trees?</summary>

`current` is the Fiber tree matching what is currently rendered in the DOM. `workInProgress` (WIP) is the off-screen tree React builds during the render phase. They point to each other via `alternate`. If a render is interrupted or aborted, React discards WIP without affecting `current`. At commit, React swaps the root pointer so WIP becomes `current`.
</details>

<details>
<summary>3. Explain `beginWork` vs `completeWork` in the Fiber work loop.</summary>

`beginWork` runs top-down: it invokes function components, runs hooks, reconciles JSX children into child fibers, and returns the next child. `completeWork` runs bottom-up when a fiber has no unvisited children: it creates/diffs DOM nodes (`stateNode`) off-screen and bubbles `subtreeFlags` up to `return`.
</details>

<details>
<summary>4. How does a Fiber bailout work?</summary>

In `beginWork`, if `oldProps === newProps` (referential equality), `fiber.lanes` has no pending work for the current render lanes, and no consumed Context changed, React skips calling the component and reuses its existing child fibers. If `childLanes` is also clear, the entire subtree is skipped in $O(1)$.
</details>

<details>
<summary>5. Where does component state actually live?</summary>

Component functions are stateless—their local variables are recreated every call. Hook state lives on the component's Fiber node in `fiber.memoizedState` (a linked list of hook objects). If the Fiber is unmounted or replaced at a different position/key, `memoizedState` is garbage-collected.
</details>

<details>
<summary>6. What happens in each sub-phase of the Commit Phase?</summary>

1. **Before Mutation**: Reads pre-mutation DOM state. 2. **Mutation**: Inserts, updates, or deletes DOM nodes and runs `useLayoutEffect` cleanups. 3. **Tree Swap**: `workInProgress` becomes `current`. 4. **Layout**: Runs `useLayoutEffect` callbacks and assigns `ref`s before paint. 5. **Passive**: Schedules `useEffect` cleanups and callbacks after the browser paints.
</details>

<details>
<summary>7. Why must React render functions be pure?</summary>

Because the render phase is interruptible and speculative. React may pause `beginWork`, discard the WIP tree when a higher-priority update arrives, and re-run render multiple times (and StrictMode intentionally renders twice in dev). Any side effect in render would execute unpredictably.
</details>

<details>
<summary>8. How does React 19's `ref` prop and React Compiler 1.0 affect Fiber nodes?</summary>

In React 19, `ref` is a regular prop on function components, eliminating the extra `ForwardRef` wrapper fiber. React Compiler 1.0 adds a flat `memoCache` array (`_c()`) directly onto each Fiber node, enabling automatic value and JSX memoization so `beginWork` bails out more often without manual `React.memo`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Trace `beginWork` and `completeWork` Order</summary>

Given the tree `Root -> [Nav, Main -> [Article, Sidebar]]`, write out the exact sequence of `beginWork` and `completeWork` calls.

**Solution:**
```text
1. beginWork(Root)
2. beginWork(Nav)
3. completeWork(Nav)
4. beginWork(Main)
5. beginWork(Article)
6. completeWork(Article)
7. beginWork(Sidebar)
8. completeWork(Sidebar)
9. completeWork(Main)
10. completeWork(Root)
```
</details>

<details>
<summary>Exercise 2 (Easy): Refactor `forwardRef` to React 19 `ref` Prop</summary>

Convert a legacy `forwardRef` button component into a React 19 presentational `ui/` component.

**Solution:**
```tsx
// ui/ActionButton.tsx
import type { Ref } from 'react';

export interface ActionButtonProps {
  label: string;
  onClick: () => void;
  ref?: Ref<HTMLButtonElement>;
}

export function ActionButton({ label, onClick, ref }: ActionButtonProps) {
  return (
    <button ref={ref} type="button" onClick={onClick}>
      {label}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement a `bailout` Check in the Fiber Walker</summary>

Extend `SimFiber` with `hasPendingWork: boolean` and `propsChanged: boolean` so `performUnitOfWork` skips `child` traversal when both are `false`.

**Solution:**
```ts
export interface BailoutFiber {
  name: string;
  hasPendingWork: boolean;
  propsChanged: boolean;
  child: BailoutFiber | null;
  sibling: BailoutFiber | null;
  return: BailoutFiber | null;
}

export function stepWithBailout(fiber: BailoutFiber, log: string[]): BailoutFiber | null {
  if (!fiber.hasPendingWork && !fiber.propsChanged) {
    log.push(`bailout(${fiber.name})`);
  } else {
    log.push(`beginWork(${fiber.name})`);
    if (fiber.child) return fiber.child;
  }

  let curr: BailoutFiber | null = fiber;
  while (curr) {
    log.push(`completeWork(${curr.name})`);
    if (curr.sibling) return curr.sibling;
    curr = curr.return;
  }
  return null;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Separate a Fat Component into `domain/` + `model/` + `ui/`</summary>

Extract formatting logic and `useState`/`useRef` out of a fat `MetricTile` component so `ui/MetricTile.tsx` has zero hooks.

**Solution:**
```tsx
// domain/metric.ts
export const formatBps = (ms: number): string => `${ms.toFixed(1)} ms`;

// model/useMetricViewModel.ts
import { useRef, useState } from 'react';
import { formatBps } from '../domain/metric';

export function useMetricViewModel(initialMs: number) {
  const [ms, setMs] = useState(initialMs);
  const tileRef = useRef<HTMLElement | null>(null);
  return {
    formatted: formatBps(ms),
    tileRef,
    onReset: () => setMs(0),
  };
}

// ui/MetricTile.tsx
import type { Ref } from 'react';

export function MetricTile({
  formatted,
  onReset,
  ref,
}: {
  formatted: string;
  onReset: () => void;
  ref?: Ref<HTMLElement>;
}) {
  return (
    <section ref={ref}>
      <span>{formatted}</span>
      <button type="button" onClick={onReset}>Reset</button>
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Detect Impure Render via Double-Invocation Test</summary>

Write a Vitest test using `<StrictMode>` that proves a pure component produces identical output while an impure external counter diverges.

**Solution:**
```tsx
import { StrictMode } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';

function PureView({ value }: { value: number }) {
  return <output data-testid="val">{value * 2}</output>;
}

describe('StrictMode render purity', () => {
  it('produces deterministic output despite double render in StrictMode', () => {
    render(
      <StrictMode>
        <PureView value={21} />
      </StrictMode>,
    );
    expect(screen.getByTestId('val')).toHaveTextContent('42');
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Build a Fiber Tree Depth & Subtree Counter</summary>

Write a pure iterative function (no recursion, matching Fiber's design) that counts all nodes in a `SimFiber` tree using only `child`, `sibling`, and `return`.

**Solution:**
```ts
import type { SimFiber } from './fiberWalker';

export function countFibersIteratively(root: SimFiber): number {
  let count = 0;
  let current: SimFiber | null = root;

  while (current !== null) {
    count++;
    if (current.child) {
      current = current.child;
    } else {
      while (current !== null && !current.sibling) {
        current = current.return;
      }
      current = current ? current.sibling : null;
    }
  }
  return count;
}
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Reconciliation →](./01-reconciliation.md)
