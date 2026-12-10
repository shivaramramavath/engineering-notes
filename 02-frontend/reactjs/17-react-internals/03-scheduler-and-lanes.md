# Scheduler and Lanes

- **Topic**: `17-react-internals`
- **React version**: React 18+ (React 19.3 baseline)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Uses the `scheduler` package (~4 KB min+gzip) with `MessageChannel` macrotasks; React 19.2+ exposes Scheduler and Component Performance Tracks directly in Chrome DevTools.

---

## 1. Concept Overview

JavaScript is single-threaded and cannot be preempted mid-function. To keep the browser responsive during large updates, React splits scheduling into two cooperating layers:

1. **The Scheduler (`scheduler` package)**: Answers **when** React runs. It breaks concurrent work into short (~5ms) cooperative slices and yields via `MessageChannel` so the browser can handle input events and paint frames.
2. **Lanes (31-bit priority bitmasks)**: Answer **which** updates belong in the current render and which can be deferred or interrupted.

```mermaid
flowchart LR
    Update["setState / startTransition"] --> AssignLane["Assign 31-bit Lane\n(Sync, InputContinuous, Default, Transition)"]
    AssignLane --> PickLanes["getNextLanes(root)\nSelect highest-priority pending lanes"]
    PickLanes --> WorkLoop{"Concurrent Lane?"}
    WorkLoop -->|No: SyncLane| FlushSync["Flush synchronously\nin microtask"]
    WorkLoop -->|Yes: TransitionLane| SlicedLoop["Schedule ~5ms slice\nvia MessageChannel"]
    SlicedLoop --> Yield{"shouldYield()\nor higher lane?"}
    Yield -->|Time slice up| YieldBrowser["Yield to browser\n(input & paint)"] --> SlicedLoop
    Yield -->|Higher lane arrived| Discard["Discard WIP tree\nRestart with urgent lane"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Priority decisions live in `model/`**: `use*ViewModel` wraps expensive filter/sort state updates in `startTransition` or `useDeferredValue`.
- **`ui/` stays priority-agnostic**: Presentational components simply receive `isPending` and `items` props and never call `startTransition` or `flushSync`.

---

## 2. Key Mechanics & Architecture

### Cooperative Time-Slicing (`MessageChannel`)

Between every Fiber in the [work loop](./00-fiber-architecture.md), React calls `shouldYield()`. When ~5ms have elapsed since the slice began, React stops walking fibers and posts a `MessageChannel` message to schedule the next slice as a fresh macrotask—avoiding `setTimeout`'s 4ms nesting clamp and `requestAnimationFrame`'s frame-alignment delays.

> **Crucial limitation**: Yielding only happens **between fibers**, never inside a single component's render body. A single component taking 200ms will still block the main thread for 200ms.

### 31-Bit Priority Lanes

React represents priorities as individual bits in a 31-bit signed integer (`Lanes`). Bitwise operations (`&`, `|`, `~`) let React check whether a Fiber or subtree has pending work for the active render in $O(1)$ CPU instructions:

| Lane Tier | Triggered By | Interruptible? |
| :--- | :--- | :--- |
| **`SyncLane`** | Discrete events (`click`, `keydown`, `input`, `submit`), `flushSync` | No (flushed in microtask) |
| **`InputContinuousLane`** | Continuous events (`scroll`, `mousemove`, `pointermove`, `drag`) | Rarely |
| **`DefaultLane`** | `setTimeout`, `fetch` callbacks, normal `useEffect` state updates | Yes |
| **`TransitionLanes` (16 bits)** | `startTransition`, `useTransition`, `useDeferredValue` | Yes (discardable WIP) |
| **`RetryLanes`** | Suspense boundary retries after a Promise resolves | Yes |
| **`IdleLane` / `OffscreenLane`** | Background/hidden `<Activity>` trees | Yes |

### Interruption, Rebasing & Starvation Prevention

- **Interruption = Restart, Not Resume**: If a `SyncLane` keystroke arrives while a `TransitionLane` render is mid-flight, React **discards** the partial WIP tree (leaving `current` intact), commits the `SyncLane` update immediately, and restarts the transition from scratch afterward.
- **Update Rebasing**: If an update `u2` (Transition) is skipped while `u1` and `u3` (Default) run, React saves `baseState = S1` and keeps `u2` + `u3` in `hook.baseQueue`. When the Transition lane later runs, it replays `u2` then `u3` in original order on top of `S1`.
- **Starvation Prevention**: Each lane tracks an expiration timestamp (`markStarvedLanesAsExpired`). If a low-priority transition is continually preempted, React promotes it to synchronous execution so it is guaranteed to finish.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Lane assignment happens at `setState` call time; lane selection and yielding happen during the **Render phase**; Commit is always synchronous. |
| **Batching Semantics** | All updates sharing the same lane (e.g., multiple `setState` calls in a click handler or `await`) batch into one render pass. |
| **StrictMode Behavior** | Double-renders components in dev to surface side effects that would break when concurrent lanes discard and restart WIP trees. |
| **React Compiler Impact** | React Compiler 1.0 memoizes unchanged subtrees via `_c()`, shrinking the number of fibers processed per 5ms slice and reducing transition restart cost. |

---

## 3. Real-World Code Examples

### Example 1: Layered Search Filter with `useTransition` (`domain/` + `model/` + `ui/`)

```ts
// domain/catalog.ts — Pure TS filtering logic
export interface CatalogItem {
  readonly id: string;
  readonly name: string;
}

export function filterCatalog(items: readonly CatalogItem[], query: string): CatalogItem[] {
  const q = query.trim().toLowerCase();
  if (!q) return [...items];
  return items.filter((item) => item.name.toLowerCase().includes(q));
}
```

```ts
// model/useCatalogSearchViewModel.ts — Splits Sync input lane from Transition list lane
import { useState, useTransition } from 'react';
import { filterCatalog, type CatalogItem } from '../domain/catalog';

export function useCatalogSearchViewModel(allItems: readonly CatalogItem[]) {
  const [query, setQuery] = useState('');
  const [filtered, setFiltered] = useState<readonly CatalogItem[]>(allItems);
  const [isPending, startTransition] = useTransition();

  const onQueryChange = (nextQuery: string) => {
    // Urgent (SyncLane): keeps controlled <input> responsive on every keystroke
    setQuery(nextQuery);
    // Non-urgent (TransitionLane): interruptible if user types again
    startTransition(() => {
      setFiltered(filterCatalog(allItems, nextQuery));
    });
  };

  return { query, filtered, isPending, onQueryChange };
}
```

```tsx
// ui/CatalogSearchView.tsx — Strictly presentational (zero transition/lane imports)
import type { CatalogItem } from '../domain/catalog';

export interface CatalogSearchViewProps {
  query: string;
  filtered: readonly CatalogItem[];
  isPending: boolean;
  onQueryChange: (value: string) => void;
}

export function CatalogSearchView({
  query,
  filtered,
  isPending,
  onQueryChange,
}: CatalogSearchViewProps) {
  return (
    <div>
      <input
        aria-label="Filter catalog"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
      />
      {isPending && <span role="status">Updating list…</span>}
      <ul>
        {filtered.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Example 2: Pure Lane Bitmask & Rebasing Simulation

```ts
// domain/laneMath.ts — Demonstrates why React uses 31-bit bitmasks
export const NoLanes = 0b0000;
export const SyncLane = 0b0001;
export const DefaultLane = 0b0100;
export const TransitionLane = 0b1000;

export function mergeLanes(a: number, b: number): number {
  return a | b;
}

export function includesSomeLane(set: number, subset: number): boolean {
  return (set & subset) !== 0;
}

export function getHighestPriorityLane(lanes: number): number {
  // Two's complement isolates the rightmost (lowest bit = highest priority) set bit
  return lanes & -lanes;
}
```

`Output:`
```text
mergeLanes(SyncLane, TransitionLane) -> 0b1001 (9)
getHighestPriorityLane(0b1100)       -> 0b0100 (DefaultLane beats TransitionLane)
```

### Example 3: Failure Mode & Fix — Putting Controlled Input State Inside `startTransition`

```tsx
// BAD: Wrapping controlled input state in startTransition makes typing feel laggy/broken
function BrokenInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [text, setText] = useState('');
  const [, startTransition] = useTransition();

  return (
    <input
      value={text}
      onChange={(e) => {
        const next = e.target.value;
        startTransition(() => {
          setText(next); // Lowered to TransitionLane -> keystrokes drop/lag under load!
          onSearch(next);
        });
      }}
    />
  );
}

// GOOD: Keep controlled input in SyncLane; defer only the expensive derived view
function FixedInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [text, setText] = useState('');
  const [, startTransition] = useTransition();

  return (
    <input
      value={text}
      onChange={(e) => {
        const next = e.target.value;
        setText(next); // Urgent SyncLane
        startTransition(() => onSearch(next)); // Interruptible TransitionLane
      }}
    />
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Wrapping controlled `<input value>` updates in `startTransition`** | Input typing must commit on `SyncLane`; deferring it causes dropped characters and cursor jumps. | Update `input` state synchronously; defer only the heavy downstream state in `startTransition`. |
| **Using `flushSync` casually for "instant" updates** | Forces synchronous render + commit, bypassing automatic batching and time-slicing. | Reserve `flushSync` for rare DOM-measurement integrations (e.g., third-party print/scroll APIs). |
| **Assuming `startTransition` adds a fixed debounce delay** | Transitions lower *priority*, not time—on an idle CPU they run immediately without waiting. | Use a real debounce (`use-debounce`) in `model/` when you need to throttle network API calls. |
| **Writing non-functional updates (`setCount(count + 1)`) in concurrent apps** | When skipped updates are rebased on a new `baseState`, captured closures overwrite intermediate state. | Always use functional updaters `setCount((c) => c + 1)` when depending on prior state. |
| **Putting a single 200ms synchronous loop inside one component** | Scheduler only yields *between* fibers, never mid-function. | Split work across smaller components or move heavy math to a Web Worker. |
| **Calling `startTransition` inside `ui/` components** | Leaks scheduling orchestration into presentational views. | Keep `startTransition` in `model/` view-models and pass `isPending` + `onChange` to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **`getHighestPriorityLane(lanes)`**: Uses the bitwise trick `lanes & -lanes` to isolate the lowest-order set bit in a single CPU instruction. Lower bit index = higher urgency.
2. **Microtask vs. Macrotask Flushing**: `SyncLane` updates are queued into `syncQueue` and flushed in a microtask (`queueMicrotask`) at the end of the current event. Concurrent lanes (`DefaultLane`, `TransitionLanes`) are scheduled via `Scheduler.scheduleCallback` using `MessageChannel`.
3. **16 Transition Lanes**: React allocates multiple bits for transitions so independent `startTransition` calls can either batch or entangle cleanly, while keeping urgent `SyncLane` bits untouched.
4. **React 19 Async Transitions**: In React 19, `startTransition(async () => { await api.save(); setSaved(true); })` tracks the pending state across `await` boundaries (and automatically wraps post-`await` `setState` calls in a transition context in React 19+!).

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: When a transition restarts after a `SyncLane` interruption, Compiler-cached subtrees (`_c()`) whose inputs didn't change are skipped in $O(1)$, making restarts dramatically cheaper.
- **Performance Tracks (React 19.2+)**: In dev/profiling builds, React emits custom **Scheduler** and **Components** tracks in Chrome DevTools Performance panel, letting you visually inspect 5ms slices, lane priorities, and yielding points.
- **`useDeferredValue` vs `useTransition`**: Use `useTransition` in `model/` when you own the `setState` call; use `useDeferredValue(value, initialValue)` when you receive a fast-changing prop from above.

---

## 7. Accessibility (a11y) & Usability

- **Keep `isPending` accessible**: When a transition delays visual results, expose `isPending` via a polite live region (`<span role="status">Updating…</span>`) or `aria-busy={isPending}` in `ui/` so screen-reader users know content is refreshing.
- **Immediate input feedback**: Keeping keystrokes on `SyncLane` guarantees zero input lag for users relying on keyboard navigation, switch devices, or speech-to-text.

---

## 8. Testing & Verification Patterns

Test `laneMath` in pure unit tests and `useTransition` view-models with `renderHook`:

```ts
// model/useCatalogSearchViewModel.test.ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useCatalogSearchViewModel } from './useCatalogSearchViewModel';

describe('useCatalogSearchViewModel', () => {
  it('updates query and filters catalog items', () => {
    const items = [
      { id: '1', name: 'Fiber' },
      { id: '2', name: 'Scheduler' },
    ];
    const { result } = renderHook(() => useCatalogSearchViewModel(items));

    act(() => {
      result.current.onQueryChange('sched');
    });

    expect(result.current.query).toBe('sched');
    expect(result.current.filtered).toEqual([{ id: '2', name: 'Scheduler' }]);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy synchronous mode by default; expiration-time priority model (pre-Lanes). | Upgrade root to `createRoot` to opt into Lanes. |
| **React 18** | Introduced 31-bit Lanes, `startTransition`, `useTransition`, `useDeferredValue`, and automatic batching. | Wrap non-urgent UI updates in `startTransition`; remove manual `unstable_batchedUpdates`. |
| **React 19 (19.3)** | Async `startTransition` support; `useDeferredValue(val, initialValue)` initial value arg; React 19.2 Performance Tracks in DevTools. | Pass `initialValue` to `useDeferredValue` during initial mount if needed; inspect Scheduler tracks in Chrome DevTools. |

---

## 10. Security & Hardening

- **Do not rely on `startTransition` for rate-limiting**: Because transitions run immediately on idle CPUs, never use `startTransition` to throttle sensitive or expensive backend API requests—use explicit debouncing/abort controllers (`AbortSignal`) in `api/` and `model/`.
- **Avoid `flushSync` in untrusted loops**: Repeatedly calling `flushSync` inside high-frequency event listeners (`scroll`, `pointermove`) can create a client-side DoS (UI freeze).

---

## 11. Real-World Case Study

**Scenario**: An e-commerce analytics table with 3,000 rows froze for 240ms whenever users typed into the column filter input.

**Root Cause & Fix**:
1. Typing called `setFilterText(val)` on `SyncLane`, forcing React to synchronously reconcile all 3,000 rows on every keystroke before painting the character in the `<input>`.
2. Splitting the state in `model/useAnalyticsFilterViewModel.ts`—keeping `inputText` on `SyncLane` and wrapping `setTableFilter(val)` in `startTransition`—allowed React to paint each keystroke in < 5ms while slicing the 3,000-row table render into interruptible chunks.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between the React Scheduler and React Lanes?</summary>

The **Scheduler** (`scheduler` package) manages *when* React gets main-thread time using cooperative ~5ms slices and `MessageChannel` macrotasks. **Lanes** are 31-bit priority bitmasks inside `react-reconciler` that determine *which* pending updates belong in the current render and which can be preempted.
</details>

<details>
<summary>2. Why does React's Scheduler use `MessageChannel` instead of `setTimeout(..., 0)` or `requestAnimationFrame`?</summary>

Nested `setTimeout(..., 0)` calls are clamped by browsers to >= 4ms, wasting frame budget. `requestAnimationFrame` only fires once per display refresh (~16.6ms) and pauses in background tabs. `MessageChannel` schedules a clean macrotask immediately after browser input/paint with no 4ms clamp.
</details>

<details>
<summary>3. Why can't React interrupt a single component that takes 300ms to render?</summary>

Cooperative yielding (`shouldYield()`) only runs **between fibers** in the work loop. JavaScript cannot preempt a running function mid-execution, so a 300ms synchronous loop inside one component blocks the thread until it returns.
</details>

<details>
<summary>4. When a higher-priority `SyncLane` update interrupts a `TransitionLane` render, does React pause and resume the WIP tree?</summary>

No—React **discards** the partial WIP tree, renders and commits the `SyncLane` update immediately, and later **restarts** the `TransitionLane` render from scratch on top of the newly committed state.
</details>

<details>
<summary>5. What is update rebasing in React's update queue?</summary>

If a lower-priority update (`u2`) is skipped during an urgent render while a later urgent update (`u3`) runs, React saves `baseState` right before `u2` and keeps both `u2` and `u3` in `baseQueue`. When the lower-priority lane later runs, it replays `u2` then `u3` in original order so no state is lost.
</details>

<details>
<summary>6. How does React prevent low-priority transitions from starving forever?</summary>

React tracks expiration times per lane. If a pending lane waits past its deadline, `markStarvedLanesAsExpired` marks it expired so the next render flushes it synchronously without yielding.
</details>

<details>
<summary>7. Why should controlled `<input>` state never be wrapped in `startTransition`?</summary>

Typing requires immediate visual feedback on `SyncLane`. Deferring the `<input>`'s `value` state to a `TransitionLane` causes React to skip or delay committing keystrokes while background work runs, breaking cursor position and responsiveness.
</details>

<details>
<summary>8. What changed with `startTransition` in React 19?</summary>

React 19 added native support for `async` functions inside `startTransition`, automatically maintaining `isPending` across `await` boundaries (paired with `useActionState` and `useOptimistic` for server/async mutations).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Identify the Assigned Lane</summary>

Match each update to its conceptual Lane:
1. `onClick={() => setOpen(true)}`
2. `startTransition(() => setTab('analytics'))`
3. `onScroll={() => setScrollY(window.scrollY)}`
4. `fetch('/api').then(() => setData(res))`

**Solution:**
1. `SyncLane` (discrete event)
2. `TransitionLane`
3. `InputContinuousLane` (continuous event)
4. `DefaultLane` (async promise callback)
</details>

<details>
<summary>Exercise 2 (Easy): Fix Laggy Controlled Input</summary>

Fix this component so typing stays responsive while filtering a 5,000-item list:
```tsx
function BadFilter({ items }: { items: string[] }) {
  const [q, setQ] = useState('');
  const [, startTransition] = useTransition();
  return <input value={q} onChange={(e) => startTransition(() => setQ(e.target.value))} />;
}
```

**Solution:**
```tsx
function GoodFilter({ items }: { items: string[] }) {
  const [q, setQ] = useState('');
  const [filtered, setFiltered] = useState(items);
  const [, startTransition] = useTransition();

  return (
    <input
      value={q}
      onChange={(e) => {
        const next = e.target.value;
        setQ(next);
        startTransition(() => setFiltered(items.filter((i) => i.includes(next))));
      }}
    />
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement `removeLanes` and `intersectLanes`</summary>

Add `removeLanes(set, subset)` and `intersectLanes(a, b)` to `domain/laneMath.ts` and verify with bitmasks.

**Solution:**
```ts
export const removeLanes = (set: number, subset: number): number => set & ~subset;
export const intersectLanes = (a: number, b: number): number => a & b;
```
</details>

<details>
<summary>Exercise 4 (Medium): Simulate Update Queue Rebasing</summary>

Write a pure function `replayQueue(baseState, updates, renderLanes)` in `domain/` that skips updates outside `renderLanes` and records the new `baseState` + `remainingQueue` for the next pass.

**Solution:**
```ts
export interface QueuedUpdate<S> {
  lane: number;
  apply: (s: S) => S;
}

export function processQueue<S>(
  baseState: S,
  updates: readonly QueuedUpdate<S>[],
  renderLanes: number,
) {
  let state = baseState;
  let newBaseState = baseState;
  let hasSkipped = false;
  const remaining: QueuedUpdate<S>[] = [];

  for (const u of updates) {
    if ((u.lane & renderLanes) !== 0) {
      if (hasSkipped) remaining.push(u);
      state = u.apply(state);
    } else {
      if (!hasSkipped) {
        hasSkipped = true;
        newBaseState = state;
      }
      remaining.push(u);
    }
  }

  if (!hasSkipped) newBaseState = state;
  return { state, newBaseState, remaining };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Async Transition Pending State Test</summary>

Write a Vitest test for a React 19 `useTransition` hook wrapping an async `saveAction` that verifies `isPending` is `true` while awaiting and `false` after resolution.

**Solution:**
```ts
import { act, renderHook } from '@testing-library/react';
import { useState, useTransition } from 'react';
import { describe, expect, it } from 'vitest';

function useAsyncSave(saveFn: () => Promise<void>) {
  const [saved, setSaved] = useState(false);
  const [isPending, startTransition] = useTransition();

  const submit = () => {
    startTransition(async () => {
      await saveFn();
      setSaved(true);
    });
  };

  return { saved, isPending, submit };
}

describe('React 19 async transition', () => {
  it('tracks isPending across await', async () => {
    let resolve!: () => void;
    const promise = new Promise<void>((r) => { resolve = r; });
    const { result } = renderHook(() => useAsyncSave(() => promise));

    act(() => result.current.submit());
    expect(result.current.isPending).toBe(true);

    await act(async () => { resolve(); await promise; });
    expect(result.current.isPending).toBe(false);
    expect(result.current.saved).toBe(true);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Profile Time-Slicing vs Synchronous Render</summary>

Using Chrome DevTools Performance panel (or React 19.2 Scheduler Track), explain what visual difference you observe between rendering 2,000 list items inside `setState` vs `startTransition`.

**Solution:**
In the synchronous `setState` trace, the Main thread shows a single long task (e.g., 120ms+ red triangle) blocking input and paint until commit completes. In the `startTransition` trace, the Main thread and React 19.2 Scheduler Track show multiple ~5ms green slices separated by browser paint/input gaps, with `MessageChannel` continuations between slices.
</details>

---

**Navigation:** [← Previous: 02 — How Hooks Work](./02-how-hooks-work.md) | [Module Index](./README.md) | [Next: 04 — Event System →](./04-event-system.md)
