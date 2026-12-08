# State Updates and Batching

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (Automatic batching since React 18; React 19 Transitions & Actions)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `flushSync` from `react-dom` opts out of batching and forces a synchronous commit; React Compiler 1.0 auto-memoizes updater callbacks cleanly.

---

## 1. Concept Overview

Because state is a snapshot ([`00-state-and-snapshots.md`](./00-state-and-snapshots.md)), calling `setCount(count + 1)` three times in a single event handler only increments `count` once: all three calls read the same `count` from the current render snapshot.

To update state based on the latest queued value, React provides **updater functions**: `setCount((prev) => prev + 1)`. Furthermore, React does not re-render after every individual setter call; instead, it **batches** all state updates triggered within the same event handler, timeout, promise, or native listener into a **single render pass**.

```text
Event Handler:
  setFirstName("Ada")     ──┐
  setLastName("Lovelace") ──┼──> Update Queue (Batched) ──> 1 Single Render + Commit
  setCount(c => c + 1)    ──┘
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`), update queues and immutable transformations live in `domain/` (pure reducers/transforms) and `model/` (`useState` / `useReducer` / view-model actions). `ui/` components only invoke callback props (`onIncrement`, `onAddTodo`).

---

## 2. Key Mechanics & Architecture

### Automatic Batching (Everywhere Since React 18)

- **Event handlers**: Multiple setters execute together and produce one render.
- **Async boundaries**: Updates inside `setTimeout`, `Promise.then`, `fetch`, and `addEventListener` are also automatically batched.
- **Event isolation**: React guarantees one user event is processed completely before the next begins; two rapid clicks are never merged into one event.

### Updater Functions vs. Replacement Values

- **Direct value** `setCount(5)`: Replaces the queued state with `5`.
- **Updater function** `setCount((prev) => prev + 1)`: Receives the latest queued state (`prev`) and returns the next state. Updaters must be **pure**—no mutations or side effects inside them.
- **Mixing both**: Processed strictly in queue order (`setCount(count + 5)` → `setCount(c => c + 1)` → `setCount(42)` results in `42`).

### Immutability & Replacement Semantics

Unlike legacy class `this.setState` (which shallow-merged objects), `useState` setters **replace** the state value. Objects and arrays must be updated immutably (`{ ...prev, field }`, `[...prev, item]`, `filter`, `map`, `toSorted()`, `toReversed()`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Setters enqueue updates during events/effects; updater functions `(prev) => next` execute during the **Render** phase. |
| **Batching Semantics** | Automatic across synthetic events, promises, timeouts, and native listeners; opt-out via `flushSync` (`react-dom`). |
| **StrictMode Behavior** | Updater functions are invoked **twice** in development to verify purity and absence of side effects. |
| **React Compiler Impact** | React Compiler 1.0 automatically memoizes event handlers that dispatch updaters, preventing child re-renders when passing `onIncrement`. |

---

## 3. Real-World Code Examples

### Example 1: Snapshot Trap vs. Updater Queue (Basic)

```tsx
import { useState } from 'react';

export function BatchingCounter() {
  const [count, setCount] = useState(0);

  const handleBrokenTriple = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1); // Result: 0 -> 1 (all read snapshot count = 0)
  };

  const handleCorrectTriple = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1); // Result: 0 -> 3
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button type="button" onClick={handleBrokenTriple}>+1 (Broken +3)</button>
      <button type="button" onClick={handleCorrectTriple}>+3 (Updater)</button>
    </div>
  );
}
```

### Example 2: Automatic Batching Across Async Boundaries

```tsx
import { useState } from 'react';

export function AsyncBatchDemo() {
  const [status, setStatus] = useState<'idle' | 'loaded'>('idle');
  const [items, setItems] = useState<string[]>([]);

  console.log('Render:', status, items.length);

  const loadAsync = async () => {
    await Promise.resolve();
    // Both updates are batched into a single render in React 18/19!
    setStatus('loaded');
    setItems(['Alpha', 'Beta']);
  };

  return (
    <button type="button" onClick={loadAsync}>
      Load ({status}: {items.length})
    </button>
  );
}
```
Output (after clicking once):
```text
Render: idle 0
Render: loaded 2
```

### Example 3: Layered Immutable Todo Updates (`domain/` + `model/` + `ui/`)

```ts
// features/todos/domain/todoTransforms.ts (Pure TS)
export interface TodoItem {
  readonly id: string;
  readonly text: string;
  readonly done: boolean;
}

export function addTodoItem(todos: readonly TodoItem[], id: string, text: string): TodoItem[] {
  const trimmed = text.trim();
  if (!trimmed) return [...todos];
  return [...todos, { id, text: trimmed, done: false }];
}

export function toggleTodoItem(todos: readonly TodoItem[], id: string): TodoItem[] {
  return todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
}

export function removeTodoItem(todos: readonly TodoItem[], id: string): TodoItem[] {
  return todos.filter((t) => t.id !== id);
}
```

```ts
// features/todos/model/useTodosViewModel.ts
import { useState } from 'react';
import { addTodoItem, removeTodoItem, toggleTodoItem, type TodoItem } from '../domain/todoTransforms';

export function useTodosViewModel(initialTodos: TodoItem[] = []) {
  const [todos, setTodos] = useState<TodoItem[]>(initialTodos);

  const add = (text: string) => {
    setTodos((prev) => addTodoItem(prev, crypto.randomUUID(), text));
  };

  const toggle = (id: string) => {
    setTodos((prev) => toggleTodoItem(prev, id));
  };

  const remove = (id: string) => {
    setTodos((prev) => removeTodoItem(prev, id));
  };

  return { todos, add, toggle, remove };
}
```

```tsx
// features/todos/ui/TodoListView.tsx (Presentational ONLY)
import type { TodoItem } from '../domain/todoTransforms';

export interface TodoListViewProps {
  todos: readonly TodoItem[];
  onToggle: (id: string) => void;
  onRemove: (id: string) => void;
}

export function TodoListView({ todos, onToggle, onRemove }: TodoListViewProps) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <label>
            <input
              type="checkbox"
              checked={todo.done}
              onChange={() => onToggle(todo.id)}
            />
            <span>{todo.text}</span>
          </label>
          <button type="button" onClick={() => onRemove(todo.id)} aria-label={`Delete ${todo.text}`}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Example 4: Opting Out with `flushSync` (Rare DOM Measurement Escape Hatch)

```tsx
import { useRef, useState } from 'react';
import { flushSync } from 'react-dom';

export function ScrollToNewMessage() {
  const [messages, setMessages] = useState<string[]>(['Welcome']);
  const listRef = useRef<HTMLUListElement>(null);

  const addMessage = (text: string) => {
    flushSync(() => {
      setMessages((prev) => [...prev, text]);
    });
    // DOM is guaranteed to be updated synchronously before scrolling
    listRef.current?.lastElementChild?.scrollIntoView({ behavior: 'smooth' });
  };

  return (
    <div>
      <ul ref={listRef}>
        {messages.map((m, i) => <li key={i}>{m}</li>)}
      </ul>
      <button type="button" onClick={() => addMessage(`Msg ${messages.length + 1}`)}>
        Send
      </button>
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `setX(x + 1)` multiple times in one handler | All calls read the same snapshot value | Use updater form: `setX((prev) => prev + 1)` |
| Mutating arrays in place (`arr.push()`, `arr.sort()`, `arr.reverse()`) | Same array reference returned; React skips render or mutates past snapshots | Use `[...arr, item]`, `filter`, `map`, `toSorted()`, `toReversed()` |
| Forgetting `useState` replaces objects instead of merging | `setUser({ name: 'Ada' })` drops all other fields | Spread previous fields: `setUser((prev) => ({ ...prev, name: 'Ada' }))` |
| Side effects inside an updater function (`setX(prev => { log(prev); return prev + 1; })`) | Updaters run during render and twice in StrictMode | Keep updaters 100% pure; run side effects in handlers or `useEffect` |
| Wrapping every update in `flushSync` | Forces synchronous DOM commits per call, destroying batching performance | Let React batch automatically; reserve `flushSync` for rare DOM-scroll/print cases |
| Putting array/object transformation logic directly inside `ui/` click handlers | Mixes business/domain transforms with JSX presentation | Put pure transforms in `domain/` and state updates in `model/` |

---

## 5. React Internals: Beneath the Abstraction

- **Update Queue (`hook.queue`)**: Each `useState` hook maintains a circular singly linked list of pending updates (`action`). Calling `setState` appends an update node and schedules work on the Fiber's lane.
- **Batching via Microtask / Event Wrapper**: React 19 schedules a root flush using a microtask (or synchronous discrete-event flush at the end of a DOM event). All setters invoked before the flush boundary land in the same queue.
- **Queue Processing**: During the next Render phase, React iterates through `hook.queue`, applying functions (`typeof action === 'function' ? action(baseState) : action`) sequentially to compute the final `memoizedState` for the new snapshot.

---

## 6. Performance, Bundling & React Compiler

- **Zero wasted intermediate renders**: Automatic batching prevents "tearing" and redundant reconciliation passes when updating multiple slices of state together.
- **React Compiler 1.0**: When `useTodosViewModel` passes `toggle` and `remove` to `TodoListView`, React Compiler automatically stabilizes those callbacks if they use updater functions (`setTodos((prev) => ...)`), because updaters do not even need to capture `todos` in their closure!
- **ES2023 immutable array methods**: `toSorted()`, `toReversed()`, and `with()` are natively supported in modern browsers and TypeScript 7.0, avoiding accidental `.sort()` mutations.

---

## 7. Accessibility (a11y) & Usability

- **Atomic UI transitions**: Batching guarantees screen readers and assistive tech never observe half-updated intermediate DOM states (e.g., `isLoading: false` with `items: []` before `items` arrives).
- **Accessible list controls**: Always provide explicit `aria-label` on icon/delete buttons (e.g., `aria-label={`Delete ${todo.text}`}`) so screen-reader users know which item is targeted.

---

## 8. Testing & Verification Patterns

### Domain Transform Test (Zero React)

```ts
import { describe, it, expect } from 'vitest';
import { toggleTodoItem } from './todoTransforms';

describe('toggleTodoItem', () => {
  it('returns a new array without mutating the original', () => {
    const initial = [{ id: '1', text: 'Test', done: false }];
    const next = toggleTodoItem(initial, '1');
    expect(next[0].done).toBe(true);
    expect(initial[0].done).toBe(false);
    expect(next).not.toBe(initial);
  });
});
```

### View-Model Batching Test (`renderHook`)

```ts
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useTodosViewModel } from './useTodosViewModel';

describe('useTodosViewModel', () => {
  it('batches multiple additions cleanly', () => {
    const { result } = renderHook(() => useTodosViewModel());
    act(() => {
      result.current.add('First');
      result.current.add('Second');
    });
    expect(result.current.todos).toHaveLength(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Batched only inside React synthetic event handlers; `unstable_batchedUpdates` needed for async | `setTimeout` / `fetch` callbacks triggered one render per `setState` call |
| **React 18** | Automatic batching everywhere (`createRoot`); `flushSync` introduced as opt-out | Remove `unstable_batchedUpdates`; wrap rare sync-DOM cases in `flushSync` |
| **React 19.0–19.3** | Automatic batching + Transitions/Actions batching; `useActionState` for async form updates | Prefer `startTransition` / Actions for async pending states over manual multi-state flags |

---

## 10. Security & Hardening

- **Sanitize dynamic text before storing or rendering**: Trim and validate user-provided strings in `domain/` (`addTodoItem`) before persisting to state; React escapes JSX text nodes automatically, preventing XSS.
- **Avoid `crypto.randomUUID` assumptions in insecure contexts**: In non-HTTPS local test environments, provide a fallback ID generator or inject an ID generator dependency into `model/` for deterministic testing.

---

## 11. Real-World Case Study

In a real-time order-book dashboard, a WebSocket message handler receives 3 state updates per tick (`setBids`, `setAsks`, `setLastUpdated`). Prior to React 18, WebSocket `onmessage` callbacks bypassed batching and caused 3 full table re-renders per tick. Under React 19's automatic batching, all three updates coalesce into a single render pass, while `domain/orderBook.ts` produces immutable sorted snapshots via `toSorted()` and `ui/OrderBookTable.tsx` renders pure props.

---

## 12. Interview Q&A

<details>
<summary>1. What is automatic batching in React 18/19, and how does it differ from React 17?</summary>

Automatic batching groups multiple `setState` calls inside the same execution context into a single re-render. React 17 only batched inside React synthetic event handlers, whereas React 18+ batches inside promises, `setTimeout`, native event listeners, and React events alike.

</details>

<details>
<summary>2. When should you pass an updater function `setState(prev => ...)` instead of a value?</summary>

Whenever the next state depends on the previous state—especially when calling the setter multiple times in one handler or inside async callbacks where the closed-over snapshot may be stale.

</details>

<details>
<summary>3. Why must updater functions be pure?</summary>

React executes updater functions during the Render phase and calls them twice in development under `<StrictMode>`. Impure mutations or side effects inside an updater will execute twice and corrupt state.

</details>

<details>
<summary>4. How does `useState` differ from class `this.setState` for object updates?</summary>

`this.setState` shallow-merged partial objects into `this.state`. `useState` setters completely replace the state value, so you must copy existing fields (`{ ...prev, field }`) or use separate state variables.

</details>

<details>
<summary>5. Why does `arr.sort()` inside a state update cause subtle bugs?</summary>

`Array.prototype.sort()` mutates the array in place and returns the same reference. React's `Object.is` comparison sees the same reference and may skip re-rendering, while also mutating the previous render's snapshot. Use `[...arr].sort()` or `arr.toSorted()`.

</details>

<details>
<summary>6. What does `flushSync` do and when should you avoid it?</summary>

`flushSync` from `react-dom` forces React to flush queued state updates and commit DOM changes synchronously before continuing. Avoid it for normal state updates because it disables batching and can hurt frame rates; use it only for rare cases like measuring or scrolling to newly added DOM nodes immediately.

</details>

<details>
<summary>7. Can React batch updates across two separate button clicks?</summary>

No. React processes each discrete user event completely before handling the next event, so two separate clicks are never merged.

</details>

<details>
<summary>8. How do updater functions help React Compiler and `useCallback`?</summary>

Because `setTodos(prev => ...)` reads `prev` from React's queue rather than closing over `todos`, the callback has zero state dependencies and remains referentially stable across renders.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the Non-Stacking Increment</summary>

Fix `incrementByThree` so clicking once adds 3 instead of 1.

```tsx
// Solution
const incrementByThree = () => {
  setCount((c) => c + 1);
  setCount((c) => c + 1);
  setCount((c) => c + 1);
};
```

</details>

<details>
<summary>Exercise 2 (Easy): Immutable Nested Object Update</summary>

Update `user.settings.theme` to `'dark'` without mutating `user` or `user.settings`.

```tsx
// Solution
setUser((prev) => ({
  ...prev,
  settings: {
    ...prev.settings,
    theme: 'dark',
  },
}));
```

</details>

<details>
<summary>Exercise 3 (Medium): Predict Mixed Queue Result</summary>

Starting at `count = 0`, what is the final state after:
```tsx
setCount(count + 5);
setCount((c) => c * 2);
setCount(10);
setCount((c) => c + 1);
```

**Answer:** `11`. Queue evaluation: `0 + 5 = 5` → `5 * 2 = 10` → replaced with `10` → `10 + 1 = 11`.

</details>

<details>
<summary>Exercise 4 (Medium): Pure Domain Array Insert & Sort</summary>

Write a pure `domain/` function `insertAndSortByScore(items, newItem)` that never mutates `items`.

```ts
// Solution
export interface Player {
  readonly id: string;
  readonly score: number;
}

export function insertAndSortByScore(items: readonly Player[], newItem: Player): Player[] {
  return [...items, newItem].toSorted((a, b) => b.score - a.score);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Layered Undoable Counter with Batching</summary>

Build a `model/` hook that batches `count` and `history` updates cleanly using a single state object or `useReducer`.

```ts
// Solution
import { useReducer } from 'react';

type State = { count: number; history: number[] };
type Action = { type: 'inc' } | { type: 'undo' };

function reducer(state: State, action: Action): State {
  if (action.type === 'inc') {
    return { count: state.count + 1, history: [...state.history, state.count] };
  }
  if (action.type === 'undo' && state.history.length > 0) {
    const prev = state.history[state.history.length - 1];
    return { count: prev, history: state.history.slice(0, -1) };
  }
  return state;
}

export function useUndoableCounterViewModel() {
  const [state, dispatch] = useReducer(reducer, { count: 0, history: [] });
  return {
    count: state.count,
    canUndo: state.history.length > 0,
    onIncrement: () => dispatch({ type: 'inc' }),
    onUndo: () => dispatch({ type: 'undo' }),
  };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Async Race + Batching Verification</summary>

Write a Vitest test verifying that two setters inside an `async` handler only cause 1 render.

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { useState } from 'react';
import { describe, it, expect } from 'vitest';

function Probe({ onRender }: { onRender: () => void }) {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  onRender();
  return (
    <button
      type="button"
      onClick={async () => {
        await Promise.resolve();
        setA((x) => x + 1);
        setB((y) => y + 1);
      }}
    >
      {a}-{b}
    </button>
  );
}

describe('Async batching', () => {
  it('renders only once per async update batch', async () => {
    let renders = 0;
    render(<Probe onRender={() => { renders += 1; }} />);
    await userEvent.click(screen.getByRole('button'));
    expect(screen.getByRole('button')).toHaveTextContent('1-1');
    expect(renders).toBe(2); // 1 initial + 1 batched async update
  });
});
```

</details>

---

**Navigation:** [← Previous: State and Snapshots](./00-state-and-snapshots.md) | [Module Index](./README.md) | [Next: State Structure and Lifting →](./02-state-structure-and-lifting.md)
