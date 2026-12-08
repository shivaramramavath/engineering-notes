# State Colocation and Derived State

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (with React Compiler 1.0 auto-memoization)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Eliminating redundant state variables reduces reconciliation work and lets React Compiler 1.0 auto-memoize derived calculations without manual `useMemo`.

---

## 1. Concept Overview

Two of the most common causes of bloat, desynchronization, and sluggish UIs in React applications are:
1. **Lifting State Too High**: Placing local UI state in global stores (Zustand/Context) or root components when only a leaf component needs it.
2. **Redundant State (State Duplication)**: Storing values in `useState` that can be **computed synchronously during render** (derived state).

**State Colocation** keeps state as close as possible to the components that read and update it. **Derived State** computes values directly from existing props or state during the render pass—avoiding `useEffect` synchronization loops, extra render cycles, and stale intermediate UI.

```text
Anti-Pattern: Redundant State + useEffect Sync
Props (items, filter) ──> useState(filtered) ──> Render 1 (stale) ──> useEffect(setFiltered) ──> Render 2!

Idiomatic React: Pure Derived State in Render
Props (items, filter) ──> domain/filterTasks(items, filter) ──> Single Pure Render!
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Pure derivation functions** (`formatFullName`, `filterTasks`, `findSelectedTask`) live in `domain/`.
- **Colocated feature state** (`selectedId`, `showCompletedOnly`) lives in `model/` (`use*ViewModel`) or `ui/` (only for purely visual ephemeral state like `isModalOpen`).
- **`ui/` components** receive derived values as plain props.

---

## 2. Key Mechanics & Architecture

### State Colocation Decision Framework

1. Does this value change over time? If **no**, it is a constant, not state.
2. Can it be computed from existing props or state? If **yes**, **derive it** during render—never store it in `useState`.
3. Do multiple sibling components need it? If **no**, colocate it in the single leaf view-model (`model/`) or visual component (`ui/`). If **yes**, lift it only to the closest common parent.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Derived state calculations execute synchronously during the **Render** phase; zero Commit-phase effects required. |
| **Batching Semantics** | Because derived values recompute in the same render as the source state update, there is never an intermediate stale frame. |
| **StrictMode Behavior** | Double-rendering in dev exposes `useEffect` state-sync anti-patterns as extra render passes and flickers. |
| **React Compiler Impact** | React Compiler 1.0 automatically memoizes derived expressions in `model/` and `ui/`, replacing manual `useMemo` in most cases. |

---

## 3. Real-World Code Examples

### Example 1: Pure Derived State vs. `useEffect` Sync (Basic)

```tsx
import { useState } from 'react';

// ❌ BAD: Redundant `fullName` state + `useEffect` causes 2 renders per keystroke
// const [fullName, setFullName] = useState('');
// useEffect(() => { setFullName(`${firstName} ${lastName}`); }, [firstName, lastName]);

// ✅ GOOD: Derive synchronously during render
export function UserNamePreview() {
  const [firstName, setFirstName] = useState('');
  const [lastName, setLastName] = useState('');

  const fullName = `${firstName} ${lastName}`.trim();

  return (
    <div>
      <input placeholder="First name" value={firstName} onChange={(e) => setFirstName(e.target.value)} />
      <input placeholder="Last name" value={lastName} onChange={(e) => setLastName(e.target.value)} />
      <p>Full Name: {fullName || '(None)'}</p>
    </div>
  );
}
```

### Example 2: Colocating Ephemeral Modal State to Isolate Parent Renders

```tsx
import { useState } from 'react';

function HeavyChart() {
  console.log('HeavyChart rendered');
  return <div>Analytics Chart</div>;
}

function FeedbackModalTrigger() {
  // Colocated strictly inside this leaf: opening/closing does NOT re-render HeavyChart!
  const [isOpen, setIsOpen] = useState(false);
  return (
    <div>
      <button type="button" onClick={() => setIsOpen(true)}>Give Feedback</button>
      {isOpen && (
        <div role="dialog" aria-label="Feedback">
          <button type="button" onClick={() => setIsOpen(false)}>Close</button>
        </div>
      )}
    </div>
  );
}

export function AnalyticsDashboard() {
  return (
    <main>
      <h1>Analytics</h1>
      <FeedbackModalTrigger />
      <HeavyChart />
    </main>
  );
}
```
Output (after clicking "Give Feedback"):
```text
HeavyChart rendered   (logged once on mount, 0 times on modal toggle)
```

### Example 3: Layered Task Manager (`domain/` + `model/` + `ui/`)

```ts
// features/tasks/domain/taskSelectors.ts (Pure TS — zero React)
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly completed: boolean;
}

export function filterVisibleTasks(tasks: readonly Task[], completedOnly: boolean): Task[] {
  return completedOnly ? tasks.filter((t) => t.completed) : [...tasks];
}

export function findSelectedTask(tasks: readonly Task[], selectedId: string | null): Task | null {
  if (!selectedId) return null;
  return tasks.find((t) => t.id === selectedId) ?? null;
}
```

```ts
// features/tasks/model/useTaskManagerViewModel.ts
import { useState } from 'react';
import { filterVisibleTasks, findSelectedTask, type Task } from '../domain/taskSelectors';

export function useTaskManagerViewModel(tasks: readonly Task[]) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [showCompletedOnly, setShowCompletedOnly] = useState(false);

  // Derived synchronously from props + state
  const visibleTasks = filterVisibleTasks(tasks, showCompletedOnly);
  const selectedTask = findSelectedTask(tasks, selectedId);

  return {
    visibleTasks,
    selectedTask,
    selectedId,
    showCompletedOnly,
    onSelectTask: setSelectedId,
    onToggleCompletedOnly: setShowCompletedOnly,
  };
}
```

```tsx
// features/tasks/ui/TaskManagerView.tsx (Presentational ONLY: props in, events out)
import type { Task } from '../domain/taskSelectors';

export interface TaskManagerViewProps {
  visibleTasks: readonly Task[];
  selectedTask: Task | null;
  selectedId: string | null;
  showCompletedOnly: boolean;
  onSelectTask: (id: string) => void;
  onToggleCompletedOnly: (checked: boolean) => void;
}

export function TaskManagerView({
  visibleTasks,
  selectedTask,
  selectedId,
  showCompletedOnly,
  onSelectTask,
  onToggleCompletedOnly,
}: TaskManagerViewProps) {
  return (
    <section aria-label="Tasks">
      <label>
        <input
          type="checkbox"
          checked={showCompletedOnly}
          onChange={(e) => onToggleCompletedOnly(e.target.checked)}
        />
        Completed Only
      </label>

      <ul>
        {visibleTasks.map((t) => (
          <li key={t.id}>
            <button
              type="button"
              aria-pressed={selectedId === t.id}
              onClick={() => onSelectTask(t.id)}
            >
              {t.title}
            </button>
          </li>
        ))}
      </ul>

      {selectedTask && <p>Selected: {selectedTask.title}</p>}
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Storing selected object `useState(item)` instead of `selectedId` | Updates to the parent `items` array leave the copied `selected` object stale | Store `selectedId` and derive `items.find(i => i.id === selectedId)` |
| Using `useEffect` to sync derived state (`setFiltered(items.filter(...))`) | Triggers an extra render pass and displays stale UI for 1 frame | Compute `filtered` synchronously in `domain/` during render |
| Putting ephemeral UI state (dropdown open, hover) in Zustand/Context | Causes broad subscriber re-renders on tiny visual interactions | Colocate purely visual state in the leaf component |
| Lifting state to root `<App />` "just in case" | Creates prop drilling and unnecessarily large render subtrees | Keep state at the lowest common ancestor |
| Resetting colocated state via `useEffect` when an ID prop changes | Extra render pass with stale draft before reset | Pass `key={id}` from the parent container |
| Computing complex business derivations inside `ui/` JSX | Scatters business rules into presentation and prevents unit testing without React | Extract pure derivation helpers into `domain/` |

---

## 5. React Internals: Beneath the Abstraction

When `setState` runs on a Fiber, React marks that Fiber's lane and schedules reconciliation starting at that Fiber (not the root).
- **Lifted state**: Marks a high-level Fiber dirty, forcing React to reconcile all intermediate children down to the leaves.
- **Colocated state**: Marks only the leaf Fiber dirty, skipping the rest of the tree completely.
- **Derived state**: Runs as plain JavaScript during `beginWork()`, producing a single consistent Fiber tree without queueing secondary effect updates.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes derived calculations like `filterVisibleTasks(tasks, showCompletedOnly)` when neither `tasks` nor `showCompletedOnly` changed—meaning manual `useMemo` is rarely needed unless profiling proves an $O(n \log n)$ bottleneck with Compiler disabled.
- **Zero bundle overhead**: Pure derivation functions in `domain/` tree-shake cleanly and require zero runtime library code.

---

## 7. Accessibility (a11y) & Usability

- **Synchronous ARIA consistency**: Because derived labels and counts (`visibleTasks.length`, `selectedTask`) update in the exact same render as the user action, screen readers never announce stale counts before an effect catches up.
- **Pressed state**: Use `aria-pressed={selectedId === t.id}` on toggleable list buttons in `ui/` so assistive technology announces selection state.

---

## 8. Testing & Verification Patterns

### Domain Selector Test (Zero React)

```ts
import { describe, it, expect } from 'vitest';
import { filterVisibleTasks, findSelectedTask } from './taskSelectors';

describe('taskSelectors', () => {
  const tasks = [
    { id: '1', title: 'Write tests', completed: true },
    { id: '2', title: 'Ship', completed: false },
  ];

  it('filters completed tasks and resolves selectedId', () => {
    expect(filterVisibleTasks(tasks, true)).toHaveLength(1);
    expect(findSelectedTask(tasks, '2')?.title).toBe('Ship');
  });
});
```

### UI Props-Only Test

```tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { TaskManagerView } from './TaskManagerView';

describe('TaskManagerView', () => {
  it('renders selected task details from derived props', () => {
    const task = { id: '1', title: 'Write tests', completed: true };
    render(
      <TaskManagerView
        visibleTasks={[task]}
        selectedTask={task}
        selectedId="1"
        showCompletedOnly={false}
        onSelectTask={vi.fn()}
        onToggleCompletedOnly={vi.fn()}
      />
    );
    expect(screen.getByText('Selected: Write tests')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Colocation + manual `useMemo` for expensive derived values | `useEffect` state-sync bugs were common but less visible without double-effects |
| **React 18** | StrictMode double-effects & concurrent rendering expose `useEffect` sync lag | Replace `useEffect` derived-state syncing with render-time derivation |
| **React 19.0–19.3** | React Compiler 1.0 auto-memoizes pure derived values | Remove redundant `useMemo` wrappers around pure derivations when Compiler is active |

---

## 10. Security & Hardening

- **Safe derived lookups**: When deriving `selectedTask` from a URL query param `selectedId` (via `state/` / `nuqs`), always handle `undefined` (`find(...) ?? null`) so tampered URLs never cause uncaught `TypeError` crashes in `ui/`.
- **Account-switch isolation**: Reset colocated feature state via `key={accountId}` when switching tenants/accounts so derived views never display previous-tenant data.

---

## 11. Real-World Case Study

A financial analytics grid stored its search query in a global Zustand store consumed by 40 independent dashboard widgets. Every keystroke re-rendered all 40 widgets, dropping frame rates to 18 FPS. Moving `searchQuery` into a colocated `model/useGridFilterViewModel.ts` and deriving `visibleRows` synchronously via `domain/filterRows.ts` isolated updates to the grid alone—restoring a locked 60 FPS without any `React.memo` boilerplate.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between component state and derived state?</summary>

Component state is source-of-truth data stored by React (`useState`/`useReducer`) that triggers re-renders on update. Derived state is any value computed synchronously from existing props or state during render and should not be stored in its own `useState`.

</details>

<details>
<summary>2. Why is syncing props or state into another `useState` via `useEffect` an anti-pattern?</summary>

It causes two renders per update (one stale render, then an effect-triggered re-render), risks visual flicker, and can drift out of sync under concurrent rendering.

</details>

<details>
<summary>3. What is State Colocation and why does it improve performance?</summary>

State Colocation means placing state as close as possible to the component that uses it. When colocated state updates, React only reconciles that small subtree instead of re-rendering high-level parents and unrelated siblings.

</details>

<details>
<summary>4. Why should you store `selectedId` in state instead of the entire `selectedItem` object?</summary>

Storing the whole object duplicates data. If the source `items` list updates from the server or parent, `selectedItem` becomes stale. Storing `selectedId` and deriving `items.find(i => i.id === selectedId)` guarantees freshness.

</details>

<details>
<summary>5. When is `useMemo` actually needed for derived state in React 19?</summary>

With React Compiler 1.0 enabled, most pure derivations are auto-memoized. Manual `useMemo` is only needed as an explicit escape hatch when Compiler is off and profiling shows an expensive calculation (e.g., sorting tens of thousands of rows) running on unrelated state updates.

</details>

<details>
<summary>6. How do you reset colocated child state without writing a `useEffect`?</summary>

Pass a changing `key` prop (e.g., `key={entityId}`) to the child component so React unmounts the old instance and mounts a fresh one atomically.

</details>

<details>
<summary>7. Where should pure derived-state helper functions live in a layered architecture?</summary>

In `domain/` as pure, framework-free TypeScript functions so they can be unit-tested in Vitest without React or DOM setup, then called from `model/` view-models.

</details>

<details>
<summary>8. How do you decide between colocated `useState` and a global store like Zustand?</summary>

Keep state colocated in `model/`/`ui/` if only one component or small subtree needs it. Use `state/` (Zustand or `nuqs` URL state) only for genuine cross-feature client state (like sidebar collapse or URL filters), and TanStack Query (`api/`/`model/`) for server data.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Remove Redundant `totalCount` State</summary>

Refactor `items` + `totalCount` + `useEffect` into a single `useState` with derived `totalCount`.

```tsx
// Solution
const [items, setItems] = useState<string[]>(['A', 'B']);
const totalCount = items.length;
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix Stale `selectedUser` Copy</summary>

Replace `useState<User | null>(users[0])` with ID-based derivation.

```tsx
// Solution
const [selectedId, setSelectedId] = useState<string | null>(users[0]?.id ?? null);
const selectedUser = users.find((u) => u.id === selectedId) ?? null;
```

</details>

<details>
<summary>Exercise 3 (Medium): Colocate Tooltip Hover State</summary>

Move `hoveredId` out of `<ProductGrid />` into `<ProductCard />` so hovering one card doesn't re-render the entire grid.

```tsx
// Solution
function ProductCard({ name }: { name: string }) {
  const [isHovered, setIsHovered] = useState(false);
  return (
    <div onMouseEnter={() => setIsHovered(true)} onMouseLeave={() => setIsHovered(false)}>
      {name} {isHovered && <span>Quick View</span>}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Layered `domain/` Price Summary Derivation</summary>

Write a pure `domain/` function computing `{ subtotal, tax, total }` from `CartItem[]`.

```ts
// Solution
export interface CartItem {
  readonly price: number;
  readonly qty: number;
}

export function computeCartTotals(items: readonly CartItem[], taxRate = 0.1) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  const tax = subtotal * taxRate;
  return { subtotal, tax, total: subtotal + tax };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Reset Colocated Search Draft via `key`</summary>

Ensure switching `workspaceId` resets a colocated search filter without `useEffect`.

```tsx
// Solution
function WorkspaceSearch({ workspaceId }: { workspaceId: string }) {
  const [query, setQuery] = useState('');
  return <input aria-label={`Search ${workspaceId}`} value={query} onChange={(e) => setQuery(e.target.value)} />;
}

export function WorkspaceShell({ workspaceId }: { workspaceId: string }) {
  return <WorkspaceSearch key={workspaceId} workspaceId={workspaceId} />;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify Synchronous Derivation in Vitest</summary>

Test that `useTaskManagerViewModel` reflects prop updates to `tasks` immediately without extra renders.

```ts
import { renderHook } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useTaskManagerViewModel } from './useTaskManagerViewModel';

describe('useTaskManagerViewModel', () => {
  it('derives updated selectedTask when tasks prop updates', () => {
    const { result, rerender } = renderHook(
      ({ tasks }) => useTaskManagerViewModel(tasks),
      { initialProps: { tasks: [{ id: '1', title: 'Old', completed: false }] } }
    );
    result.current.onSelectTask('1');
    rerender({ tasks: [{ id: '1', title: 'Updated', completed: true }] });
    expect(result.current.selectedTask?.title).toBe('Updated');
  });
});
```

</details>

---

**Navigation:** [← Previous: State Preservation and Reset](./05-state-preservation-and-reset.md) | [Module Index](./README.md) | [Next: Immutable Updates with Immer →](./07-immutable-updates-with-immer.md)
