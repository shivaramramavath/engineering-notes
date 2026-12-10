# Reconciliation

- **Topic**: `17-react-internals`
- **React version**: React 16+ (React 19.3 baseline)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Reconciliation runs inside `react-dom` during `beginWork`; React Compiler 1.0 preserves JSX element references across unchanged branches, enabling $O(1)$ subtree bailouts before diffing.

---

## 1. Concept Overview

**Reconciliation** is React's algorithm for comparing newly returned React elements against the existing `current` [Fiber](./00-fiber-architecture.md) tree to determine the minimal set of DOM mutations (`flags`) to apply during commit.

A general tree-edit-distance algorithm runs in $O(n^3)$ time, which is unusable for interactive UIs. React achieves **$O(n)$** heuristic diffing by relying on two foundational assumptions:

1. **Different element types produce different trees**: If `<div>` changes to `<section>`, or `<Counter />` changes to `<Profile />`, React tears down the old subtree and mounts a fresh one.
2. **A `key` prop identifies stable siblings across renders**: In dynamic lists, `key` lets React match, reorder, and reuse existing fibers instead of mutating items by positional index.

```mermaid
flowchart TD
    NewEl["New React Element (type, key, props)"] --> CheckType{"Same type & key\nas current fiber?"}
    CheckType -->|Yes| Reuse["Reuse Fiber & stateNode\nUpdate pendingProps"]
    Reuse --> Bailout{"Props & lanes\nunchanged?"}
    Bailout -->|Yes| Skip["Bailout: Skip subtree"]
    Bailout -->|No| ReconcileKids["Call component / diff children"]
    CheckType -->|No| Replace["Mark old fiber Deletion\nMount new Fiber & stateNode"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Identity is controlled by `ui/` and `model/`**: `domain/` supplies stable entity `id`s; `ui/` maps those `id`s to `key={item.id}` so React preserves DOM focus, scroll position, and child state.
- **Deliberate state resets**: Changing `key={selectedId}` on a `model/` container is the idiomatic way to reset view-model state when switching records without `useEffect`.

---

## 2. Key Mechanics & Architecture

### Single-Element Reconciliation (`reconcileSingleElement`)

During `beginWork`, React compares the incoming element against the `current` fiber at the same position:
- **Same `type` and `key`**: React calls `useFiber(current, pendingProps)` to clone the WIP fiber from `current.alternate`. Component state (`memoizedState`) and the DOM `stateNode` are **preserved**.
- **Different `type` or `key`**: React marks the old fiber with `ChildDeletion` (scheduling unmount and effect cleanups) and creates a brand-new fiber with `Placement`.

### Multi-Child List Diffing (`reconcileChildrenArray`)

When reconciling an array of elements (e.g., `items.map(...)`), React runs a **two-pass algorithm**:
1. **Pass 1 (Linear Prefix Scan)**: Walks old fibers and new elements simultaneously from index `0`. As long as `oldFiber.key === newChild.key`, it reuses the fiber. The moment a mismatch occurs (e.g., an item was prepended or moved), Pass 1 breaks.
2. **Pass 2 (Keyed Map Lookup)**: Inserts all remaining old fibers into a `Map<key | index, Fiber>`. For each remaining new element, React looks up the matching old fiber in $O(1)$, tracks `lastPlacedIndex` to detect moves, or creates a new fiber. Any fibers left in the map are marked `ChildDeletion`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Runs in the **Render phase** (`beginWork`). Produces `Placement`, `Update`, and `ChildDeletion` flags; never mutates the DOM directly. |
| **Batching Semantics** | Multiple state updates batch into a single render, so reconciliation diffs only the final element snapshot. |
| **StrictMode Behavior** | Double-invokes component functions in dev to verify that returned elements and keys are deterministic. |
| **React Compiler Impact** | React Compiler 1.0 caches unchanged JSX elements in `_c()`, allowing `reconcileChildren` to bail out early via `oldElement === newElement`. |

---

## 3. Real-World Code Examples

### Example 1: Stable Keys Preserving Row State (`domain/` + `model/` + `ui/`)

When prepending an item to a list, using `key={row.id}` ensures React moves existing fibers instead of shifting state into the wrong row:

```ts
// domain/task.ts — Pure TS
export interface TaskItem {
  readonly id: string;
  readonly title: string;
}

export function prependTask(tasks: readonly TaskItem[], title: string): TaskItem[] {
  return [{ id: `task-${Date.now()}`, title }, ...tasks];
}
```

```tsx
// model/useTaskListViewModel.ts
import { useState } from 'react';
import { prependTask, type TaskItem } from '../domain/task';

export function useTaskListViewModel(initial: TaskItem[]) {
  const [tasks, setTasks] = useState<TaskItem[]>(initial);
  const [draft, setDraft] = useState('');

  const addTop = () => {
    if (!draft.trim()) return;
    setTasks((prev) => prependTask(prev, draft.trim()));
    setDraft('');
  };

  return { tasks, draft, onDraftChange: setDraft, onAddTop: addTop };
}
```

```tsx
// ui/TaskListView.tsx — Presentational only (props in, events out)
import type { TaskItem } from '../domain/task';

export interface TaskListViewProps {
  tasks: readonly TaskItem[];
  draft: string;
  onDraftChange: (value: string) => void;
  onAddTop: () => void;
}

export function TaskListView({ tasks, draft, onDraftChange, onAddTop }: TaskListViewProps) {
  return (
    <div>
      <input
        aria-label="New task"
        value={draft}
        onChange={(e) => onDraftChange(e.target.value)}
      />
      <button type="button" onClick={onAddTop}>Prepend</button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <span>{task.title}</span>
            <input aria-label={`Notes for ${task.title}`} placeholder="Local DOM state" />
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Example 2: Deliberate State Reset via `key`

```tsx
// model/EditorContainer.tsx — Resetting form/editor state cleanly when recordId changes
import { useEditorViewModel } from './useEditorViewModel';
import { EditorView } from '../ui/EditorView';

function InnerEditor({ recordId }: { recordId: string }) {
  const vm = useEditorViewModel(recordId);
  return <EditorView {...vm} />;
}

export function EditorContainer({ recordId }: { recordId: string }) {
  // Changing key forces React to unmount old Fiber and mount a fresh InnerEditor Fiber
  return <InnerEditor key={recordId} recordId={recordId} />;
}
```

### Example 3: Edge Case — Conditional Slots Keep Positional Identity

```tsx
// Position 0 is ALWAYS the warning slot (either <WarningBanner /> or false/null).
// Position 1 is ALWAYS <CounterView />. Toggling showWarning does NOT reset CounterView!
export function Panel({ showWarning, count }: { showWarning: boolean; count: number }) {
  return (
    <div>
      {showWarning && <WarningBanner />}
      <CounterView count={count} />
    </div>
  );
}
```

### Example 4: Failure Mode & Fix — Inner Component Definition Trap

Defining a component inside another component creates a brand-new function reference (`type`) on every render, forcing React to unmount and remount the subtree every time:

```tsx
// BAD: InnerInput gets a new function identity on every render -> input loses focus!
export function BrokenSearch({ query, onChange }: { query: string; onChange: (v: string) => void }) {
  function InnerInput() {
    return <input value={query} onChange={(e) => onChange(e.target.value)} />;
  }
  return <InnerInput />;
}

// GOOD: Module-scoped component preserves function reference identity
function StableInput({ query, onChange }: { query: string; onChange: (v: string) => void }) {
  return <input value={query} onChange={(e) => onChange(e.target.value)} />;
}

export function FixedSearch({ query, onChange }: { query: string; onChange: (v: string) => void }) {
  return <StableInput query={query} onChange={onChange} />;
}
```

`Output:`
```text
BrokenSearch: typing 1 character unmounts <InnerInput>, blurs <input>, resets cursor.
FixedSearch:  same function reference -> fiber reused -> DOM node & focus preserved.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using array `index` as `key` on mutable/sortable lists** | Pass 1 matches by index, attaching old fiber state and uncontrolled DOM values to the wrong items. | Use stable, unique entity IDs (`key={item.id}`) from `domain/`. |
| **Using `Math.random()` or `crypto.randomUUID()` inline as `key`** | Generates a new key every render, forcing `ChildDeletion` + `Placement` on every update. | Compute stable IDs once when creating the entity in `domain/` or `api/`. |
| **Defining components inside other components** | New function reference fails `oldFiber.type === newElement.type`, remounting the subtree. | Hoist components to module scope; pass data via props. |
| **Changing wrapper tags conditionally (`<div>` vs `<section>`)** | Different host `type` destroys the entire child fiber tree and resets all descendant state. | Keep wrapper element types consistent or conditionally style one element. |
| **Syncing props to state in `useEffect` to reset a form** | Causes an extra render pass with stale state before the effect resets it. | Pass `key={recordId}` at the container boundary for an instant synchronous reset. |
| **Reading `props.key` inside a child component** | `key` is consumed by React's reconciler and stripped from `props` (`undefined`). | Pass `id={item.id}` explicitly alongside `key={item.id}` if the child needs it. |

---

## 5. React Internals: Beneath the Abstraction

Inside `react-reconciler` (`ReactChildFiber.js`):
1. **Bailout before diffing**: If `current !== null` and `oldProps === newProps`, React skips `reconcileChildren` entirely.
2. **Host property diffing (`diffProperties`)**: For matched DOM elements (`HostComponent`), `completeWork` compares `oldProps` and `newProps` in two loops: first marking removed attributes, then marking added/changed attributes (such as `className`, `style` sub-keys, or `value`). Event handlers are **not** diffed into DOM calls—they stay on `fiber.memoizedProps` for the root event delegator.
3. **`lastPlacedIndex` move heuristic**: During Pass 2 of list reconciliation, React tracks the highest old index of fibers that didn't move (`lastPlacedIndex`). If a matched old fiber's `index < lastPlacedIndex`, it receives a `Placement` flag (DOM `insertBefore`); otherwise `lastPlacedIndex` updates to `oldFiber.index`. This means moving the last item to the front only moves 1 DOM node, whereas moving the first item to the end moves all other items—good to know for large lists.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes JSX expressions in `_c()` slots. When a parent re-renders and a child's props haven't changed, the parent passes the exact same React element object (`prevElement === nextElement`), triggering an immediate bailout in `reconcileSingleElement`.
- **Keyed reconciliation vs Virtualization**: Even with $O(n)$ diffing, reconciling 10,000 list fibers is expensive. Pair stable keys with `@tanstack/react-virtual` in `ui/` for large datasets.
- **Production vs Dev**: In development, React validates duplicate keys among siblings and warns; Vite 8.4 strips these checks in production builds.

---

## 7. Accessibility (a11y) & Usability

- **Focus & screen-reader stability**: Unintended remounts caused by unstable keys or inner components destroy the DOM node, kicking keyboard users back to `<body>` and interrupting screen-reader announcements.
- **Controlled input cursor jumps**: Reconciling an `<input>` with a mismatched `key` resets selection range; stable keys preserve caret position.
- **Animated list reordering**: When pairing `motion/react` (`<AnimatePresence>` / `layout`) with list reconciliation in `ui/`, stable `key`s are mandatory so exit animations play on the removed fiber rather than the wrong row.

---

## 8. Testing & Verification Patterns

Test list identity preservation by verifying that DOM state (e.g., an uncontrolled input value or focus) stays attached to the correct item after prepending:

```tsx
// ui/TaskListView.test.tsx — Props-only test verifying key stability
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { TaskListView } from './TaskListView';

describe('TaskListView reconciliation', () => {
  it('preserves row input state on the original item when prepending', async () => {
    const user = userEvent.setup();
    const initial = [{ id: 't1', title: 'Write tests' }];

    const { rerender } = render(
      <TaskListView tasks={initial} draft="" onDraftChange={() => {}} onAddTop={() => {}} />,
    );

    const rowInput = screen.getByLabelText('Notes for Write tests') as HTMLInputElement;
    await user.type(rowInput, 'keep me');

    rerender(
      <TaskListView
        tasks={[{ id: 't2', title: 'New top' }, ...initial]}
        draft=""
        onDraftChange={() => {}}
        onAddTop={() => {}}
      />,
    );

    expect((screen.getByLabelText('Notes for Write tests') as HTMLInputElement).value).toBe('keep me');
    expect((screen.getByLabelText('Notes for New top') as HTMLInputElement).value).toBe('');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Classic JSX transform (`React.createElement`); new `react/jsx-runtime` introduced. | Adopt automatic JSX runtime in Vite/TS config. |
| **React 18** | Concurrent reconciliation in `createRoot`; `useId` generates hydration-safe stable IDs (not for list `key`s). | Never use `useId()` for list keys; use domain entity IDs. |
| **React 19 (19.3)** | `ref` passed as normal prop (no `forwardRef` wrapper fiber); Fragment Refs (`<Fragment ref={...}>`); React Compiler 1.0 caches JSX elements. | Remove `forwardRef`; rely on Compiler 1.0 instead of manual `React.memo` on JSX subtrees. |

---

## 10. Security & Hardening

- **Sanitize keys from untrusted data**: While React escapes text content, duplicate or crafted keys from API payloads can cause UI state confusion (e.g., showing User A's cached row state under User B's row). Validate unique IDs in `domain/` Zod schemas.
- **Avoid dynamic component types from user strings**: Never pass unvalidated strings directly as `<DynamicTag />` (e.g., `<tag>` from query params), which could mount unexpected HTML elements like `<script>` or `<iframe>`. Whitelist allowed tags in `ui/`.

---

## 11. Real-World Case Study

**Scenario**: A multi-step onboarding wizard suffered from a bug where switching between "Personal" and "Business" account types retained stale validation errors and partially filled tax-ID inputs in the form.

**Root Cause & Fix**:
1. Both account types rendered `<AccountDetailsForm />` at the same tree position without a `key`, so React reused the existing fiber and `memoizedState` across mode switches.
2. Adding `key={accountType}` on `<AccountDetailsContainer key={accountType} />` instructed reconciliation to unmount the old fiber (cleaning up old form state) and mount a fresh fiber cleanly—eliminating 40 lines of brittle `useEffect` reset logic.

---

## 12. Interview Q&A

<details>
<summary>1. How does React reduce tree diffing from O(n³) to O(n)?</summary>

React makes two heuristic assumptions: (1) elements of different types produce different trees (so it tears down and rebuilds instead of deep-diffing across mismatched types), and (2) developers provide stable `key` props to identify sibling elements across renders.
</details>

<details>
<summary>2. What happens to component state when an element's type changes at the same position?</summary>

React marks the existing fiber for `ChildDeletion` (unmounting it, running effect cleanups, and discarding `memoizedState` and its DOM `stateNode`) and mounts a brand-new fiber with fresh initial state.
</details>

<details>
<summary>3. Why does defining a component inside another component break reconciliation?</summary>

Each render of the outer component creates a new function object with a new reference. During reconciliation, `oldFiber.type !== newElement.type`, so React treats it as a completely different component type—unmounting and remounting it on every render, losing state and DOM focus.
</details>

<details>
<summary>4. Explain the two-pass list reconciliation algorithm.</summary>

Pass 1 iterates old fibers and new elements from index 0 while keys match. On the first mismatch, Pass 2 puts remaining old fibers into a `Map` keyed by `key` (or index), iterates remaining new elements to reuse or create fibers in $O(1)$ per item, and deletes any leftover fibers in the map.
</details>

<details>
<summary>5. Why are array indices dangerous as `key`s, and when are they safe?</summary>

If items are prepended, inserted, deleted, or reordered, indices shift. React reuses fibers by index, attaching old component state and uncontrolled DOM values to the wrong data items. Index keys are only safe for static lists that never reorder, insert, or delete and have no item state.
</details>

<details>
<summary>6. How do you intentionally reset a component's state using reconciliation?</summary>

Pass a changing `key` prop (e.g., `<ProfileContainer key={userId} />`). When `userId` changes, React sees a different identity, unmounts the old fiber, and mounts a new fiber with clean initial state.
</details>

<details>
<summary>7. Does reconciliation skip rendering when props don't change?</summary>

No—reconciliation *compares* the output after a component renders. Skipping a component's render is a **bailout** in `beginWork` (triggered when `oldProps === newProps` and no lanes/context changed, or via `React.memo` / React Compiler 1.0 `_c()` caching).
</details>

<details>
<summary>8. Why is `props.key` undefined inside a component?</summary>

React extracts `key` (and `ref` in pre-19) from the element before passing `pendingProps` to the component function because `key` is metadata for the reconciler, not an application prop. Pass an explicit `id` prop if the component needs the identifier.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Predict State Preservation Across Conditional Branches</summary>

Will `Counter` keep its state when `isPrimary` toggles?
```tsx
function Wrapper({ isPrimary }: { isPrimary: boolean }) {
  return isPrimary ? (
    <div className="a"><Counter /></div>
  ) : (
    <section className="b"><Counter /></section>
  );
}
```

**Solution:**
No. The root element changes type from `div` to `section`, so React unmounts the `div` subtree (destroying `Counter` and resetting its state) and mounts a fresh `section` subtree.
</details>

<details>
<summary>Exercise 2 (Easy): Fix Random Key Remounting</summary>

Fix this `ui/TagList.tsx` component so tags don't remount on every parent render:
```tsx
export function TagList({ tags }: { tags: string[] }) {
  return <ul>{tags.map((t) => <li key={Math.random()}>{t}</li>)}</ul>;
}
```

**Solution:**
```tsx
// ui/TagList.tsx
export function TagList({ tags }: { tags: readonly string[] }) {
  return (
    <ul>
      {tags.map((tag) => (
        <li key={tag}>{tag}</li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement a Pure Two-Pass Keyed Diff Simulator</summary>

Write a pure TypeScript function in `domain/` that takes `oldKeys: string[]` and `newKeys: string[]` and returns `{ reused: string[]; created: string[]; deleted: string[] }`.

**Solution:**
```ts
// domain/diffKeys.ts
export function diffKeys(oldKeys: readonly string[], newKeys: readonly string[]) {
  const reused: string[] = [];
  const created: string[] = [];
  let i = 0;

  // Pass 1: prefix scan
  while (i < oldKeys.length && i < newKeys.length && oldKeys[i] === newKeys[i]) {
    reused.push(newKeys[i]);
    i++;
  }

  // Pass 2: map remaining old keys
  const remainingOld = new Set(oldKeys.slice(i));
  for (let j = i; j < newKeys.length; j++) {
    const key = newKeys[j];
    if (remainingOld.has(key)) {
      reused.push(key);
      remainingOld.delete(key);
    } else {
      created.push(key);
    }
  }

  return { reused, created, deleted: Array.from(remainingOld) };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Resetting a Layered Form Container Without `useEffect`</summary>

Refactor a `UserFormContainer` that currently uses `useEffect` to reset `name` when `user.id` changes, using `key` instead.

**Solution:**
```tsx
// model/UserFormContainer.tsx
import { useState } from 'react';

function UserFormInner({ initialName }: { initialName: string }) {
  const [name, setName] = useState(initialName);
  return <input aria-label="User name" value={name} onChange={(e) => setName(e.target.value)} />;
}

export function UserFormContainer({ user }: { user: { id: string; name: string } }) {
  return <UserFormInner key={user.id} initialName={user.name} />;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Detect Inner-Component Remounts in Vitest</summary>

Write a Vitest test proving that a module-scoped component preserves an uncontrolled input's value across parent re-renders.

**Solution:**
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { FixedSearch } from './FixedSearch';

describe('FixedSearch', () => {
  it('keeps input DOM node and focus across prop updates', async () => {
    const user = userEvent.setup();
    const { rerender } = render(<FixedSearch query="a" onChange={() => {}} />);
    const input = screen.getByRole('textbox');
    await user.click(input);
    expect(input).toHaveFocus();

    rerender(<FixedSearch query="ab" onChange={() => {}} />);
    expect(screen.getByRole('textbox')).toBe(input);
    expect(input).toHaveFocus();
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Predict `lastPlacedIndex` DOM Moves</summary>

Given old list `[A, B, C, D]` (indices 0, 1, 2, 3) and new list `[D, A, B, C]`, which items receive a `Placement` move flag during React's Pass 2?

**Solution:**
1. `D` (oldIndex 3): `3 >= lastPlacedIndex (0)` → stays, `lastPlacedIndex = 3`.
2. `A` (oldIndex 0): `0 < 3` → marked `Placement` (moved).
3. `B` (oldIndex 1): `1 < 3` → marked `Placement` (moved).
4. `C` (oldIndex 2): `2 < 3` → marked `Placement` (moved).
Result: `A`, `B`, and `C` are moved after `D` (3 DOM moves instead of 1).
</details>

---

**Navigation:** [← Previous: 00 — Fiber Architecture](./00-fiber-architecture.md) | [Module Index](./README.md) | [Next: 02 — How Hooks Work →](./02-how-hooks-work.md)
