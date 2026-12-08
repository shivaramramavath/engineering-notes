# State and Snapshots

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (core `useState` snapshot semantics)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `useState` is a core runtime primitive (~0 extra bundle overhead); React Compiler 1.0 auto-memoizes derived values and event handlers across snapshots without manual `useMemo`/`useCallback`.

---

## 1. Concept Overview

Components need memory across renders: what is typed in an input, which tab is active, or whether a drawer is open. Ordinary local variables cannot provide this because every render re-invokes the component function from scratch, resetting local bindings—and mutating a local variable never tells React to re-render.

The single most important mental model in React is that **state is a snapshot**. When React renders a component, it hands that render pass a frozen snapshot of props and state. Everything inside that render—the JSX output and every event handler closure—sees the exact values from that snapshot. Calling a state setter (`setCount(count + 1)`) does **not** mutate the `count` constant in the currently executing function; instead, it enqueues a state update and schedules a **new render** with a fresh snapshot.

```text
Render N (Snapshot: count = 0)
  ├── JSX renders: <button>0</button>
  ├── onClick closure captures: count === 0
  └── User clicks ──> setCount(0 + 1) enqueued ──> console.log(count) still logs 0!
                                                        │
                                                        ▼
Render N+1 (Snapshot: count = 1)
  ├── JSX renders: <button>1</button>
  └── onClick closure captures: count === 1
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`), snapshot state lives in `model/` (via `useState` / `useReducer` in view-model hooks) or `state/` (for shared client stores). Presentational components in `ui/` receive snapshot values as props and emit events upward.

> See also: [Glossary](../GLOSSARY.md) for definitions of *Snapshot*, *Closure*, and *Render*.

---

## 2. Key Mechanics & Architecture

### Why Regular Variables Fail vs. `useState`

1. **Local variables do not persist**: Each render is a fresh function invocation, re-initializing `let count = 0`.
2. **Mutating local variables does not trigger renders**: React has no proxy or observer watching local bindings.
3. **`useState` solves both**: React stores the state value externally on the component's Fiber node (`memoizedState`) and returns `[currentSnapshot, setter]`. Calling `setter` schedules a new render.

### Instance Isolation

State is private to a **component instance** at a specific position in the render tree. Rendering `<CounterView />` twice creates two independent snapshots.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `useState` reads the current snapshot during the **Render** phase; setters are typically called in event handlers or effects (**Commit/Post-commit**). |
| **Batching Semantics** | Multiple setter calls in the same synchronous or async tick are batched into a single re-render; all read the same render snapshot unless using an updater function. |
| **StrictMode Behavior** | Component body and lazy initializers `useState(() => init)` run **twice** in dev to catch impure mutations against the snapshot. |
| **React Compiler Impact** | React Compiler 1.0 tracks snapshot dependencies statically and auto-memoizes JSX subtrees and closures when state snapshot references do not change. |

---

## 3. Real-World Code Examples

### Example 1: Why a Local Variable Fails (Failure Mode)

```tsx
// ❌ Anti-pattern: local variable resets every render and never triggers a re-render
export function BrokenCounter() {
  let count = 0;

  function handleClick() {
    count = count + 1; // Mutates local variable, React is unaware
  }

  return <button onClick={handleClick}>Clicked {count}</button>;
}
```

### Example 2: Snapshot Semantics & The Delayed Alert (Core Mechanics)

```tsx
import { useState } from 'react';

export function DelayedAlertCounter() {
  const [number, setNumber] = useState(0);

  return (
    <button
      onClick={() => {
        setNumber(number + 5);
        console.log('Immediate log:', number);
        setTimeout(() => {
          // Captures `number` from the snapshot in which the click occurred
          console.log('Delayed log (3s):', number);
        }, 3000);
      }}
    >
      Count: {number}
    </button>
  );
}
```
Output (after clicking once when `number` is `0`, then clicking again 1 second later when `number` is `5`):
```text
Immediate log: 0
Immediate log: 5
Delayed log (3s): 0
Delayed log (3s): 5
```

### Example 3: Layered Snapshot Counter (`domain/` + `model/` + `ui/`)

Separating pure business rules (`domain/`), state snapshot orchestration (`model/`), and pure rendering (`ui/`):

```ts
// features/counter/domain/counterRules.ts (Pure TS — zero React)
export interface CounterSnapshot {
  readonly value: number;
  readonly isAtLimit: boolean;
}

export const MAX_COUNT = 10;

export function buildCounterSnapshot(value: number): CounterSnapshot {
  return {
    value,
    isAtLimit: value >= MAX_COUNT,
  };
}
```

```ts
// features/counter/model/useCounterViewModel.ts
import { useState } from 'react';
import { buildCounterSnapshot, MAX_COUNT } from '../domain/counterRules';

export function useCounterViewModel(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const snapshot = buildCounterSnapshot(count);

  const increment = () => {
    // Compute next value locally if needed immediately in the same handler
    const next = Math.min(count + 1, MAX_COUNT);
    setCount(next);
  };

  const reset = () => setCount(initialValue);

  return {
    value: snapshot.value,
    isAtLimit: snapshot.isAtLimit,
    onIncrement: increment,
    onReset: reset,
  };
}
```

```tsx
// features/counter/ui/CounterView.tsx (Presentational ONLY: props in, events out)
export interface CounterViewProps {
  value: number;
  isAtLimit: boolean;
  onIncrement: () => void;
  onReset: () => void;
}

export function CounterView({ value, isAtLimit, onIncrement, onReset }: CounterViewProps) {
  return (
    <section aria-label="Counter">
      <p>Current snapshot: {value}</p>
      <button type="button" onClick={onIncrement} disabled={isAtLimit}>
        Increment
      </button>
      <button type="button" onClick={onReset}>
        Reset
      </button>
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Reading state immediately after `setCount(next)` expecting the new value | `count` is a `const` snapshot for the current render | Store `const next = count + 1` in a local variable and pass `next` to both `setCount(next)` and `save(next)` |
| Mutating state objects directly (`user.name = 'Ada'; setUser(user)`) | Reference identity does not change, so React skips re-rendering | Create a new object/array reference (`setUser({ ...user, name: 'Ada' })`) |
| Expecting an async `setTimeout` / `await` callback to read fresh state | The async callback closed over the render snapshot when it started | Use an updater function `setCount(c => c + 1)` or a `useRef` when the latest mutable value is genuinely required |
| Storing derived values in `useState` (`fullName`) | Redundant snapshots drift out of sync | Compute derived values synchronously during render |
| Calling `useState` for non-visual values (timer IDs, DOM handles) | Triggers unnecessary re-renders on change | Use `useRef` for mutable values that do not affect JSX output |
| Putting `useState` + business rules directly inside `ui/` components | Violates layer boundaries and couples presentation to state mechanics | Keep `useState` in `model/` (`use*ViewModel`) and pass snapshot props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Inside React's Fiber reconciler, a function component has no persistent `this` instance. Instead:
- React allocates a **Fiber node** for each mounted component position in the tree.
- The Fiber's `memoizedState` field points to a **singly linked list of Hook objects**, one node per `useState` / `useReducer` / `useEffect` call in order.
- On render, React walks that linked list and reads `hook.memoizedState`, passing it as the first element of `[state, setState]`.
- Because `state` is passed by value (or immutable reference) into a fresh function call, JavaScript lexical closures lock that render's variables in place.
- Calling `setState` appends an update object to `hook.queue.pending` and marks the Fiber's **lane** dirty, scheduling a new render pass.

---

## 6. Performance, Bundling & React Compiler

- **Snapshot stability**: Keeping snapshots immutable lets React compare references with `Object.is` in $O(1)$ time.
- **React Compiler 1.0**: Automatically analyzes which snapshot values each JSX block and handler depends on. If `count` changes, only JSX nodes and closures reading `count` are re-allocated; sibling subtrees remain memoized automatically.
- **Lazy initialization**: For expensive initial snapshots (e.g., parsing `localStorage` in `model/`), pass a function `useState(() => parseInitial())` so React executes it only on mount.

---

## 7. Accessibility (a11y) & Usability

- **Predictable UI feedback**: Because handlers capture the snapshot the user actually saw when clicking, a slow network or delayed timer won't accidentally act on a different item than the one visible at click time.
- **Live announcements**: When a snapshot updates dynamically (e.g., reaching `isAtLimit`), expose status text inside an `aria-live="polite"` region in `ui/` so screen readers announce the new snapshot cleanly.
- **Explicit button types**: Always set `type="button"` on non-submit action buttons in `ui/` to prevent accidental form submissions.

---

## 8. Testing & Verification Patterns

### Domain Unit Test (Zero React)

```ts
import { describe, it, expect } from 'vitest';
import { buildCounterSnapshot } from './counterRules';

describe('buildCounterSnapshot', () => {
  it('marks snapshot at limit when value reaches MAX_COUNT', () => {
    expect(buildCounterSnapshot(10)).toEqual({ value: 10, isAtLimit: true });
  });
});
```

### View-Model Test (`renderHook`)

```ts
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useCounterViewModel } from './useCounterViewModel';

describe('useCounterViewModel', () => {
  it('updates snapshot on increment and respects limit', () => {
    const { result } = renderHook(() => useCounterViewModel(9));
    act(() => result.current.onIncrement());
    expect(result.current.value).toBe(10);
    expect(result.current.isAtLimit).toBe(true);
  });
});
```

### UI Props-Only Test (Zero Providers)

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { CounterView } from './CounterView';

describe('CounterView', () => {
  it('disables increment button when at limit', async () => {
    const onIncrement = vi.fn();
    render(<CounterView value={10} isAtLimit={true} onIncrement={onIncrement} onReset={vi.fn()} />);
    expect(screen.getByRole('button', { name: /increment/i })).toBeDisabled();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useState` snapshot semantics; batching only inside React synthetic events | Async callbacks (`setTimeout`, `fetch`) triggered immediate unbatched renders |
| **React 18** | Automatic batching across all contexts (promises, timeouts, native events) | Multiple `setState` calls in async handlers share one snapshot and produce one re-render |
| **React 19.0–19.3** | Snapshot semantics unchanged; React Compiler 1.0 auto-memoizes snapshot closures | Remove manual `useCallback`/`useMemo` wrappers around snapshot-derived handlers where Compiler is enabled |

---

## 10. Security & Hardening

- **Never store secrets in client state snapshots**: Tokens or sensitive PII in React state can be inspected via React DevTools in development or memory dumps. Keep auth tokens in `HttpOnly` cookies handled by `api/`.
- **Validate initial snapshots**: When hydrating `useState` from URL params or storage in `model/`/`state/`, validate with Zod in `domain/` before rendering.

---

## 11. Real-World Case Study

In a multi-step checkout wizard, a user clicks **"Pay $49.00"** while a background coupon request is in flight. Because React event handlers close over the **snapshot** rendered on screen, the payment handler submits `total = 49.00` (what the user explicitly confirmed) rather than silently charging a newly arrived discount or price mutation mid-click. Meanwhile, `model/useCheckoutViewModel.ts` holds the `useState` snapshot, `domain/pricing.ts` computes totals purely, and `ui/CheckoutSummaryView.tsx` renders only the confirmed props.

---

## 12. Interview Q&A

<details>
<summary>1. Why does console.log(count) immediately after setCount(count + 1) log the old value?</summary>

Because `count` is a `const` binding for the current render's snapshot. Calling `setCount` schedules a future render with a new snapshot; it does not mutate the variable in the currently running function.

</details>

<details>
<summary>2. Why can't we use a regular `let count = 0` variable instead of `useState`?</summary>

Two reasons: local variables are re-initialized every time the component function is called, and mutating a local variable does not notify React to schedule a re-render.

</details>

<details>
<summary>3. If you render the same component twice, do they share state?</summary>

No. State is tied to a specific component instance at a specific position in the Fiber tree, not to the function definition itself.

</details>

<details>
<summary>4. In the delayed alert example, why does `setTimeout(() => alert(number), 3000)` show the old number?</summary>

The arrow function passed to `setTimeout` is a closure that captured `number` from the render snapshot in which the click event occurred. Even if state updates before 3 seconds elapse, that closure still points to the old render's `number`.

</details>

<details>
<summary>5. How do you use the newly computed state value immediately in the same event handler?</summary>

Store the next value in a local variable first: `const next = count + 1; setCount(next); sendAnalytics(next);`.

</details>

<details>
<summary>6. What happens if you call `setCount(count)` with the exact same value?</summary>

React compares the new value with the current snapshot using `Object.is`. If they are identical, React bails out and skips re-rendering the component and its children.

</details>

<details>
<summary>7. Where does React actually store `useState` values between renders?</summary>

On the component's Fiber node in a linked list under `fiber.memoizedState`. Each hook call corresponds to a node in that list, matched by call order.

</details>

<details>
<summary>8. In a layered architecture, should `useState` live in `ui/`?</summary>

Only for purely visual ephemeral state (like `isTooltipOpen`). Domain or feature state belongs in `model/` (`use*ViewModel`) or `state/`, keeping `ui/` purely presentational (props in, events out).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the Stale Log Bug</summary>

A button increments `score` by 10 and immediately calls `onSaveScore(score)`. Currently `onSaveScore` receives the old score. Fix it in `model/`.

```tsx
// Solution
function useScoreViewModel(onSaveScore: (score: number) => void) {
  const [score, setScore] = useState(0);

  const addTen = () => {
    const nextScore = score + 10;
    setScore(nextScore);
    onSaveScore(nextScore);
  };

  return { score, addTen };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Lazy Initializer for Expensive Snapshot</summary>

Refactor `useState(JSON.parse(localStorage.getItem('prefs') ?? '{}'))` so `JSON.parse` does not run on every re-render.

```tsx
// Solution
const [prefs, setPrefs] = useState(() => {
  const raw = localStorage.getItem('prefs');
  return raw ? (JSON.parse(raw) as Record<string, unknown>) : {};
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Separate Snapshot Logic from UI</summary>

Refactor a fat `<LikeButton />` component that holds `useState` and business rules (`maxLikes = 5`) into `domain/` + `model/` + `ui/`.

```tsx
// domain/likeRules.ts
export const canLike = (likes: number, max = 5) => likes < max;

// model/useLikeViewModel.ts
import { useState } from 'react';
import { canLike } from '../domain/likeRules';

export function useLikeViewModel() {
  const [likes, setLikes] = useState(0);
  const disabled = !canLike(likes);
  const onLike = () => {
    if (canLike(likes)) setLikes(likes + 1);
  };
  return { likes, disabled, onLike };
}

// ui/LikeButtonView.tsx
export function LikeButtonView({
  likes,
  disabled,
  onLike,
}: {
  likes: number;
  disabled: boolean;
  onLike: () => void;
}) {
  return (
    <button type="button" onClick={onLike} disabled={disabled}>
      Likes: {likes}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Predict the Console Output</summary>

Given `count = 0`, what does clicking once log?
```tsx
function handleClick() {
  setCount(count + 1);
  setCount(count + 2);
  console.log(count);
}
```

**Answer:** Logs `0` immediately, and the next render's snapshot is `2` (because both calls read `count === 0` from the current snapshot, so the second call overwrites the first with `0 + 2`).

</details>

<details>
<summary>Exercise 5 (Hard): Async Snapshot Drift Prevention</summary>

A search box fires an async request. If the user types `"re"` then `"react"`, how do you ensure the `"re"` response doesn't overwrite `"react"` when both resolve?

```tsx
// Solution: track active request or AbortController per snapshot effect
import { useEffect, useState } from 'react';

export function useSearchViewModel(query: string, fetchResults: (q: string, signal: AbortSignal) => Promise<string[]>) {
  const [results, setResults] = useState<string[]>([]);

  useEffect(() => {
    const controller = new AbortController();
    fetchResults(query, controller.signal)
      .then(setResults)
      .catch((err) => {
        if (err.name !== 'AbortError') setResults([]);
      });
    return () => controller.abort();
  }, [query, fetchResults]);

  return { results };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Snapshot Replay / Undo Stack in Domain</summary>

Implement a pure `domain/` undo stack helper that stores immutable snapshots without mutating history.

```ts
// domain/snapshotHistory.ts
export interface HistoryState<T> {
  readonly past: readonly T[];
  readonly present: T;
}

export function pushSnapshot<T>(history: HistoryState<T>, next: T): HistoryState<T> {
  return {
    past: [...history.past, history.present],
    present: next,
  };
}

export function undoSnapshot<T>(history: HistoryState<T>): HistoryState<T> {
  if (history.past.length === 0) return history;
  const previous = history.past[history.past.length - 1];
  return {
    past: history.past.slice(0, -1),
    present: previous,
  };
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: State Updates and Batching →](./01-state-updates-and-batching.md)
