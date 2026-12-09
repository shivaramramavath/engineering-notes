# Reorder & Lists (`Reorder.Group`, `Reorder.Item`, List Presence)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `Reorder` requires layout projection + drag gestures (`domMax` if using `LazyMotion`); React Compiler 1.0 stabilizes `onReorder` callbacks automatically when passed down from `model/`.

---

## 1. Concept Overview

Lists in real apps are rarely static: items are inserted, deleted, filtered, and dragged into new positions. Motion v15 provides two complementary primitives:
1. **`AnimatePresence` + `layout` prop** on list items for smooth insertions, removals, and sort changes.
2. **`Reorder.Group` and `Reorder.Item`** for direct drag-to-reorder lists with automatic sibling displacement.

```text
domain/ (pure TS)       ──▶ moveItemByIndex(), validateOrder()
   │
api/ (ApiClient)        ──▶ persistOrder(ids) (optimistic mutation)
   │
model/ (ViewModel hook) ──▶ Holds items[], handles onReorder + keyboard moveUp/moveDown
   │
ui/ (Reorder.Group)     ──▶ Renders <Reorder.Group values={items} onReorder={onReorder}>
```

Crucially, **`Reorder` is pointer/drag-first**. Accessibility requires keyboard controls ("Move up" / "Move down" buttons or `ArrowUp`/`ArrowDown` handlers) wired through `model/` so keyboard and screen-reader users can reorder the same list.

---

## 2. Key Mechanics & Architecture

- **`Reorder.Group`**: Accepts `axis="y" | "x"`, `values={items}`, and `onReorder={setItems}`. It measures child bounding boxes and notifies `onReorder` with the new array whenever a dragged item crosses a sibling midpoint.
- **`Reorder.Item`**: Accepts `value={item}` (matched by reference or stable primitive) and `dragListener={false}` when using a dedicated drag handle via `useDragControls()`.
- **Stable `key` requirement**: Always key by `item.id`, **never** by array index `i`. Index keys break both React reconciliation and Motion's FLIP layout tracking.
- **Enterprise DnD boundary**: `Reorder` excels at single-axis, single-list reordering. For multi-column Kanban boards, cross-list transfers, or tree grids, use `@dnd-kit` (covered in `09-ui-components/11-drag-and-drop-dnd-kit.md`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Layout measurements happen in `getSnapshotBeforeUpdate` / `useLayoutEffect`; drag transforms run in `frameloop`. |
| **Batching Semantics** | `onReorder` fires synchronously during pointer move when a threshold is crossed; React 19 batches state updates. |
| **StrictMode Behavior** | Double-mount re-registers layout projection nodes cleanly as long as `key={item.id}` is stable. |
| **React Compiler Impact** | Auto-memoizes `onReorder` and item render props, reducing sibling re-render work during drags. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Simple Vertical Reorder List

```tsx
// ui/SimpleReorderList.tsx
import { Reorder } from 'motion/react';

export interface SimpleReorderListProps {
  items: readonly string[];
  onReorder: (next: string[]) => void;
}

export function SimpleReorderList({ items, onReorder }: SimpleReorderListProps) {
  return (
    <Reorder.Group axis="y" values={[...items]} onReorder={onReorder} className="space-y-2">
      {items.map((item) => (
        <Reorder.Item
          key={item}
          value={item}
          className="cursor-grab rounded border bg-white px-4 py-2 shadow-sm active:cursor-grabbing"
        >
          {item}
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```

### 3.2 Realistic Layered Example: Task List with Drag Handle & Keyboard Controls

```ts
// domain/taskOrder.ts (Pure TypeScript — zero React)
export interface PriorityTask {
  id: string;
  title: string;
}

export function moveTaskByIndex(
  tasks: readonly PriorityTask[],
  from: number,
  to: number
): PriorityTask[] {
  if (from === to || from < 0 || to < 0 || from >= tasks.length || to >= tasks.length) {
    return [...tasks];
  }
  const next = [...tasks];
  const [moved] = next.splice(from, 1);
  next.splice(to, 0, moved);
  return next;
}
```

```ts
// api/taskOrderApi.ts
import type { PriorityTask } from '../domain/taskOrder';

export interface TaskOrderApi {
  saveOrder(orderedIds: string[]): Promise<void>;
}

export function createFakeTaskOrderApi(): TaskOrderApi {
  return {
    async saveOrder(orderedIds) {
      if (orderedIds.length === 0) throw new Error('Cannot save empty order');
    },
  };
}
```

```ts
// model/useTaskOrderViewModel.ts
import { useCallback, useState } from 'react';
import { moveTaskByIndex, type PriorityTask } from '../domain/taskOrder';
import type { TaskOrderApi } from '../api/taskOrderApi';

export function useTaskOrderViewModel(initialTasks: PriorityTask[], api: TaskOrderApi) {
  const [tasks, setTasks] = useState<PriorityTask[]>(initialTasks);
  const [saveError, setSaveError] = useState<string | null>(null);

  const commitOrder = useCallback(
    async (next: PriorityTask[], previous: PriorityTask[]) => {
      setTasks(next);
      setSaveError(null);
      try {
        await api.saveOrder(next.map((t) => t.id));
      } catch {
        setTasks(previous); // rollback on failure
        setSaveError('Failed to save order. Reverted.');
      }
    },
    [api]
  );

  const handleReorder = useCallback(
    (next: PriorityTask[]) => {
      void commitOrder(next, tasks);
    },
    [commitOrder, tasks]
  );

  const moveUp = useCallback(
    (index: number) => {
      void commitOrder(moveTaskByIndex(tasks, index, index - 1), tasks);
    },
    [commitOrder, tasks]
  );

  const moveDown = useCallback(
    (index: number) => {
      void commitOrder(moveTaskByIndex(tasks, index, index + 1), tasks);
    },
    [commitOrder, tasks]
  );

  return { tasks, saveError, handleReorder, moveUp, moveDown };
}
```

```tsx
// ui/TaskReorderList.tsx (UI only — props in, events out)
import { AnimatePresence, Reorder, useDragControls } from 'motion/react';

export interface TaskRowData {
  id: string;
  title: string;
}

export interface TaskReorderListProps<T extends TaskRowData> {
  tasks: readonly T[];
  onReorder: (next: T[]) => void;
  onMoveUp: (index: number) => void;
  onMoveDown: (index: number) => void;
}

function TaskReorderRow<T extends TaskRowData>({
  task,
  index,
  total,
  onMoveUp,
  onMoveDown,
}: {
  task: T;
  index: number;
  total: number;
  onMoveUp: (index: number) => void;
  onMoveDown: (index: number) => void;
}) {
  const controls = useDragControls();

  return (
    <Reorder.Item
      value={task}
      dragListener={false}
      dragControls={controls}
      className="flex items-center justify-between rounded border bg-white p-3 shadow-sm"
    >
      <div className="flex items-center gap-3">
        <button
          type="button"
          aria-label={`Drag ${task.title}`}
          onPointerDown={(e) => controls.start(e)}
          className="cursor-grab touch-none px-1 text-slate-500"
        >
          ⋮⋮
        </button>
        <span>{task.title}</span>
      </div>
      <div className="flex gap-1">
        <button type="button" disabled={index === 0} onClick={() => onMoveUp(index)} aria-label={`Move ${task.title} up`}>
          ↑
        </button>
        <button type="button" disabled={index === total - 1} onClick={() => onMoveDown(index)} aria-label={`Move ${task.title} down`}>
          ↓
        </button>
      </div>
    </Reorder.Item>
  );
}

export function TaskReorderList<T extends TaskRowData>({
  tasks,
  onReorder,
  onMoveUp,
  onMoveDown,
}: TaskReorderListProps<T>) {
  return (
    <Reorder.Group axis="y" values={[...tasks]} onReorder={onReorder} className="space-y-2">
      <AnimatePresence initial={false}>
        {tasks.map((task, index) => (
          <TaskReorderRow
            key={task.id}
            task={task}
            index={index}
            total={tasks.length}
            onMoveUp={onMoveUp}
            onMoveDown={onMoveDown}
          />
        ))}
      </AnimatePresence>
    </Reorder.Group>
  );
}
```

### 3.3 Edge Case: `AnimatePresence mode="popLayout"` for List Removals

When removing items from a `layout` list, normal unmounting elements keep occupying space until their exit animation finishes, causing siblings to jump at the end. Wrap items in `<AnimatePresence mode="popLayout">` so exiting items are popped out of document flow immediately while siblings glide smoothly into place.

### 3.4 Failure Mode & Fix: Scrollable Container Offset Drift

- **Failure**: Placing `<Reorder.Group>` inside a `overflow-y: auto` container causes dragged items to jump vertically after scrolling.
- **Fix**: Add `layoutScroll` to the scrollable parent element (`<motion.div layoutScroll className="overflow-y-auto">`) so Motion's projection system factors in scroll offsets.

### 3.5 Modern React 19: Optimistic Reorder with `useOptimistic`

When persisting list order via a React 19 Server Action or async mutation, wrap `tasks` in `useOptimistic` inside `model/` so drag-and-drop updates feel instantaneous while the server request settles.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `key={index}` on `Reorder.Item` | React reuses DOM nodes across reorders, breaking FLIP measurements | Always use a stable unique `key={item.id}` |
| Calling `api.saveOrder()` inside `ui/` | Violates `ui/` layer boundary and mixes network errors with drag UI | Pass `onReorder` from `model/` view-model hook |
| Shipping `Reorder` without keyboard controls | `Reorder.Item` only listens to pointer/touch drag events | Add accessible Move Up / Move Down buttons or keyboard handlers |
| Missing `touch-none` on drag handles | Mobile browsers hijack vertical drag for page scrolling | Add `touch-none` (`touch-action: none`) to the drag handle |
| Missing `layoutScroll` on scrollable wrappers | Projection math ignores container scroll offset | Put `layoutScroll` on the scrolling ancestor `motion.div` |
| Using `Reorder` for multi-column Kanban | `Reorder.Group` only manages a single 1D array | Use `@dnd-kit` for multi-container drag-and-drop |

---

## 5. React Internals: Beneath the Abstraction

`Reorder.Group` registers a `ReorderContext` that collects bounding-box measurements (`layout.x`, `layout.y`) from each child `Reorder.Item` projection node. During pointer drag, Motion compares the dragged item's projected center against sibling midpoints in `frameloop.update`. When a threshold is crossed, it invokes `onReorder(nextArray)`, triggering a React re-render while Motion's FLIP engine automatically animates siblings to their new positions using inverse transforms.

---

## 6. Performance, Bundling & React Compiler

- **Virtualization**: Do not wrap 500+ items in `Reorder.Group`—each `Reorder.Item` registers layout projection listeners. For long lists, paginate or use `@tanstack/react-virtual` without `Reorder`.
- **Bundle**: `Reorder` requires `domMax` (~28 KB gzipped) when using `LazyMotion` because it combines layout projection and pan/drag gestures.
- **React Compiler 1.0**: Automatically memoizes `TaskReorderRow` props (`onMoveUp`, `onMoveDown`), preventing unaffected rows from re-rendering unnecessarily.

---

## 7. Accessibility (a11y) & Usability

- Provide explicit Move Up (`↑`) and Move Down (`↓`) buttons with descriptive `aria-label`s (`Move "Deploy API" up`).
- Announce reorder results using an `aria-live="polite"` status region managed by `model/` (e.g., `"Moved Deploy API to position 2 of 5"`).
- Disable `↑` on index `0` and `↓` on `length - 1` so keyboard focus order remains predictable.

---

## 8. Testing & Verification Patterns

```ts
// domain/taskOrder.test.ts
import { describe, expect, it } from 'vitest';
import { moveTaskByIndex } from './taskOrder';

describe('moveTaskByIndex', () => {
  it('moves an item forward without mutating input', () => {
    const input = [{ id: '1', title: 'A' }, { id: '2', title: 'B' }, { id: '3', title: 'C' }];
    expect(moveTaskByIndex(input, 0, 2).map((t) => t.id)).toEqual(['2', '3', '1']);
    expect(input[0].id).toBe('1');
  });
});
```

```text
Output:
 ✓ domain/taskOrder.test.ts (1 test) 2ms
```

For `ui/TaskReorderList.tsx`, test keyboard reordering (`userEvent.click` on `Move A down`) with Vitest + `@testing-library/react`, and verify pointer drag in Playwright.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Motion Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Framer Motion 5** | `Reorder` introduced; `forwardRef` needed on custom row wrappers | Update imports to `motion/react` |
| **React 18 + Framer Motion 11** | `AnimatePresence mode="popLayout"` stabilized for list exits | Prefer `popLayout` over `sync` for smooth sibling collapse |
| **React 19.3 + Motion v15** | `useOptimistic` pairs cleanly with `Reorder` mutations; `ref` as prop | Keep `dragListener={false}` + `useDragControls()` for accessible handles |

---

## 10. Security & Hardening

- **Server-side validation of order**: Never trust client-submitted `orderedIds` blindly; validate ownership, deduplicate IDs, and reject unknown IDs on the server.
- **Avoid index-based mutations on stale lists**: Pass item `id`s or compare version/etag tokens in `api/` so concurrent edits do not silently overwrite another user's reorder.

---

## 11. Real-World Case Study

A playlist editor lets users drag tracks on desktop/mobile and reorder via keyboard shortcuts:
1. `domain/playlistOrder.ts` handles pure array moves and boundary clamping.
2. `model/usePlaylistViewModel.ts` optimistically updates track order and persists via `PlaylistApi`, rolling back on network failure.
3. `ui/PlaylistTracks.tsx` renders `Reorder.Group` with `useDragControls()` handles (`touch-none`) and accessible `↑` / `↓` buttons, keeping 100% of business logic out of JSX.

---

## 12. Interview Q&A

<details>
<summary>1. Why must <code>Reorder.Item</code> never use the array index as its React <code>key</code>?</summary>

When items reorder, index keys tell React to keep the same component instances at each index and swap their props, which breaks Motion's FLIP layout identity tracking and causes visual glitches or broken drag states.

</details>

<details>
<summary>2. How do you restrict dragging to a specific handle icon in <code>Reorder.Item</code>?</summary>

Pass `dragListener={false}` to `<Reorder.Item>` and attach `dragControls={controls}` from `useDragControls()`. On the handle button, call `onPointerDown={(e) => controls.start(e)}` with `touch-none`.

</details>

<details>
<summary>3. Why is <code>Reorder</code> insufficient on its own for accessibility?</summary>

`Reorder` listens to pointer/touch drag events and does not provide built-in keyboard reordering or screen-reader announcements. You must add keyboard buttons or `ArrowUp`/`ArrowDown` shortcuts plus an `aria-live="polite"` region.

</details>

<details>
<summary>4. What does <code>AnimatePresence mode="popLayout"</code> solve in animated lists?</summary>

It takes exiting items out of normal document flow (`position: absolute`) immediately on unmount so remaining `layout` items can animate smoothly into their new positions without waiting for the exit animation to finish.

</details>

<details>
<summary>5. When should you choose <code>@dnd-kit</code> over Motion <code>Reorder</code>?</summary>

Choose `@dnd-kit` for multi-column Kanban boards, dragging between separate lists, virtualized grids, or complex keyboard-sensor presets. Use Motion `Reorder` for single-axis lists where spring physics and simplicity shine.

</details>

<details>
<summary>6. What causes dragged items to jump inside a scrollable container?</summary>

Motion's layout projection needs to know about scroll offsets on scrollable ancestors. Adding `layoutScroll` to the scrolling `<motion.div>` fixes the coordinate math.

</details>

<details>
<summary>7. How do you handle failed API persistence after an optimistic reorder?</summary>

Capture the previous array in `model/` before calling `api.saveOrder(nextIds)`. If the promise rejects, restore the previous array and expose an error message prop to `ui/`.

</details>

<details>
<summary>8. Why shouldn't you use <code>Reorder.Group</code> on a 1,000-row table?</summary>

Every `Reorder.Item` measures DOM bounding boxes and participates in layout projection on every drag frame, which will degrade frame rates on large lists. Paginate or virtualize instead.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Pure <code>moveItem</code> Utility in <code>domain/</code></summary>

Write `moveItem<T>(items: readonly T[], from: number, to: number): T[]` that safely handles out-of-bounds indices without mutating the input array.

```ts
export function moveItem<T>(items: readonly T[], from: number, to: number): T[] {
  if (from === to || from < 0 || to < 0 || from >= items.length || to >= items.length) {
    return [...items];
  }
  const copy = [...items];
  const [item] = copy.splice(from, 1);
  copy.splice(to, 0, item);
  return copy;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add <code>layoutScroll</code> to a Scrollable Reorder Container</summary>

Wrap a `Reorder.Group` in a `max-h-64 overflow-y-auto` container with `layoutScroll` so dragging works after scrolling.

```tsx
import { motion, Reorder } from 'motion/react';

export function ScrollableReorder({ items, onReorder }: { items: string[]; onReorder: (v: string[]) => void }) {
  return (
    <motion.div layoutScroll className="max-h-64 overflow-y-auto border p-2">
      <Reorder.Group axis="y" values={items} onReorder={onReorder} className="space-y-2">
        {items.map((id) => (
          <Reorder.Item key={id} value={id} className="rounded bg-slate-100 p-2">
            {id}
          </Reorder.Item>
        ))}
      </Reorder.Group>
    </motion.div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Add <code>AnimatePresence mode="popLayout"</code> with Delete Buttons</summary>

Render a `Reorder.Group` where each item has a Delete button and exiting items pop out smoothly without snapping siblings.

```tsx
import { AnimatePresence, Reorder } from 'motion/react';

export function RemovableList({
  items,
  onReorder,
  onRemove,
}: {
  items: { id: string; label: string }[];
  onReorder: (next: { id: string; label: string }[]) => void;
  onRemove: (id: string) => void;
}) {
  return (
    <Reorder.Group axis="y" values={items} onReorder={onReorder} className="space-y-2">
      <AnimatePresence mode="popLayout">
        {items.map((item) => (
          <Reorder.Item
            key={item.id}
            value={item}
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.9 }}
            className="flex justify-between rounded border p-2"
          >
            <span>{item.label}</span>
            <button type="button" onClick={() => onRemove(item.id)}>Remove</button>
          </Reorder.Item>
        ))}
      </AnimatePresence>
    </Reorder.Group>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Implement Dedicated Drag Handles with <code>useDragControls</code></summary>

Ensure clicking text inside a row does not start a drag; only dragging the `⋮⋮` button moves the item.

```tsx
import { Reorder, useDragControls } from 'motion/react';

export function HandleItem({ item }: { item: { id: string; name: string } }) {
  const controls = useDragControls();
  return (
    <Reorder.Item value={item} dragListener={false} dragControls={controls} className="flex gap-2 border p-2">
      <button type="button" onPointerDown={(e) => controls.start(e)} className="touch-none cursor-grab" aria-label="Drag handle">
        ⋮⋮
      </button>
      <span>{item.name}</span>
    </Reorder.Item>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Optimistic Reorder with Rollback in <code>model/</code></summary>

Implement `useOptimisticOrder` that updates items immediately, calls an async `save(ids)` function, and reverts on error while exposing an `error` string.

```ts
import { useCallback, useState } from 'react';

export function useOptimisticOrder<T extends { id: string }>(initial: T[], save: (ids: string[]) => Promise<void>) {
  const [items, setItems] = useState(initial);
  const [error, setError] = useState<string | null>(null);

  const reorder = useCallback(
    async (next: T[]) => {
      const prev = items;
      setItems(next);
      setError(null);
      try {
        await save(next.map((i) => i.id));
      } catch {
        setItems(prev);
        setError('Could not save order');
      }
    },
    [items, save]
  );

  return { items, error, reorder };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Accessible Live-Region Reorder Announcements</summary>

Extend `model/` to return an `announcement` string whenever an item moves via keyboard (`"Moved Item B to position 1 of 3"`), rendered inside `<div role="status" aria-live="polite" className="sr-only">` in `ui/`.

```tsx
// ui/AnnouncementRegion.tsx
export function AnnouncementRegion({ message }: { message: string }) {
  return (
    <div role="status" aria-live="polite" className="sr-only">
      {message}
    </div>
  );
}
```

</details>

---

**Navigation:** [← Previous: 10 SVG & Path Animation](./10-svg-and-path-animation.md) | [Module Index](./README.md) | [Next: 12 Page Transitions vs. the View Transitions API →](./12-page-transitions-vs-the-view-transitions-api.md)
