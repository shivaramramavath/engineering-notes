# dnd-kit (`@dnd-kit/core`, `@dnd-kit/sortable`)

- **Category**: UI Primitives (Drag & Drop)
- **Package**: `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities`
- **Version tested**: `@dnd-kit/core@6.3.1`, `@dnd-kit/sortable@8.0.0` (verified late 2026)
- **Maintenance status**: Stable
- **Architecture layer**: `ui/` | `shared/dom-hooks/`

---

## 1. Purpose & When to Use (and Not Use)

`@dnd-kit` is a lightweight, accessible, modular drag-and-drop toolkit for React. It abstracts pointer, touch, and keyboard sensors into a unified `DndContext`, supports `<DragOverlay>` for 60fps portal-based drag previews without layout shifts, and provides built-in ARIA announcements for screen readers.

**Use `@dnd-kit` when:**
- You need accessible drag-and-drop reordering (sortable lists, grids, multi-column Kanban boards) with full keyboard support (`KeyboardSensor`).
- You want hardware-accelerated CSS transforms without HTML5 Drag-and-Drop API quirks on touch devices.

**Do NOT use `@dnd-kit` when:**
- Simple up/down move buttons (`Move Up` / `Move Down`) are sufficient and faster for users.
- You only need file dropzones — use `react-dropzone` or native `<input type="file">` + `onDrop` instead.

---

## 2. Installation & Setup

```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
```

No Vite or TypeScript special config is required. Ensure your draggable item components avoid mutating state directly — use `arrayMove` in your `model/` or `domain/` layer.

---

## 3. Minimal Layered Example

Keep reordering logic in `domain/` (`reorderTasks`), state/persistence in `model/`, and `@dnd-kit` sensors/markup strictly inside `ui/`:

```ts
// features/board/domain/reorderTasks.ts
// Pure TypeScript — zero React or @dnd-kit imports
export interface BoardTask {
  id: string;
  title: string;
}

export function reorderTasks(tasks: BoardTask[], activeId: string, overId: string): BoardTask[] {
  const oldIndex = tasks.findIndex((t) => t.id === activeId);
  const newIndex = tasks.findIndex((t) => t.id === overId);
  if (oldIndex === -1 || newIndex === -1 || oldIndex === newIndex) {
    return tasks;
  }
  const next = [...tasks];
  const [moved] = next.splice(oldIndex, 1);
  next.splice(newIndex, 0, moved);
  return next;
}
```

```ts
// features/board/model/useTaskBoardViewModel.ts
import { useState } from 'react';
import { reorderTasks, type BoardTask } from '../domain/reorderTasks';

export function useTaskBoardViewModel(initialTasks: BoardTask[]) {
  const [tasks, setTasks] = useState<BoardTask[]>(initialTasks);

  function handleReorder(activeId: string, overId: string) {
    setTasks((prev) => reorderTasks(prev, activeId, overId));
  }

  return { tasks, onReorder: handleReorder };
}
```

```tsx
// features/board/ui/SortableTaskList.tsx
// Presentational UI ONLY — emits (activeId, overId) upward
import {
  DndContext,
  KeyboardSensor,
  PointerSensor,
  closestCenter,
  useSensor,
  useSensors,
  type DragEndEvent,
} from '@dnd-kit/core';
import {
  SortableContext,
  sortableKeyboardCoordinates,
  useSortable,
  verticalListSortingStrategy,
} from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

export interface SortableTaskItem {
  id: string;
  title: string;
}

function SortableRow({ id, title }: SortableTaskItem) {
  const { attributes, listeners, setNodeRef, transform, transition, isDragging } = useSortable({ id });

  return (
    <li
      ref={setNodeRef}
      style={{
        transform: CSS.Transform.toString(transform),
        transition,
        opacity: isDragging ? 0.5 : 1,
      }}
      {...attributes}
      {...listeners}
      className="flex cursor-grab items-center justify-between rounded-lg border bg-white p-3 shadow-sm active:cursor-grabbing"
    >
      <span>{title}</span>
      <span aria-hidden="true" className="text-slate-400">⠿</span>
    </li>
  );
}

export interface SortableTaskListProps {
  items: SortableTaskItem[];
  onReorder: (activeId: string, overId: string) => void;
}

export function SortableTaskList({ items, onReorder }: SortableTaskListProps) {
  const sensors = useSensors(
    useSensor(PointerSensor, { activationConstraint: { distance: 8 } }),
    useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates }),
  );

  function handleDragEnd(event: DragEndEvent) {
    const { active, over } = event;
    if (over && active.id !== over.id) {
      onReorder(String(active.id), String(over.id));
    }
  }

  return (
    <DndContext sensors={sensors} collisionDetection={closestCenter} onDragEnd={handleDragEnd}>
      <SortableContext items={items} strategy={verticalListSortingStrategy}>
        <ul className="space-y-2">{items.map((item) => <SortableRow key={item.id} {...item} />)}</ul>
      </SortableContext>
    </DndContext>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<DndContext>` | Root sensor & collision coordinator | `ui/` | Accepts `sensors`, `collisionDetection`, `onDragStart`, `onDragEnd` |
| `useSensors` / `useSensor` | Configures Pointer, Touch, Keyboard inputs | `ui/` | Always set `PointerSensor` `activationConstraint: { distance: 8 }` |
| `<SortableContext>` | Tracks ordered item IDs for sorting | `ui/` | `items` prop accepts `string[]` or `{ id: UniqueIdentifier }[]` |
| `useSortable({ id })` | Combines draggable + droppable for a row | `ui/` | Spread `attributes` + `listeners` onto the drag handle or row |
| `<DragOverlay>` | Renders a portal clone following cursor | `ui/` | Prevents layout shift and clipping inside `overflow: hidden` lists |
| `CSS.Transform.toString` | Serializes `{ x, y, scaleX, scaleY }` | `ui/` | Prefer `Transform` over `Translate` to preserve scale transitions |

---

## 5. Gotchas & Common Mistakes

- **Omitting `activationConstraint: { distance: 8 }`:** Without a movement threshold, clicking a button or checkbox inside a draggable card immediately triggers a drag and swallows the click event.
- **Omitting `KeyboardSensor`:** Keyboard-only users cannot reorder items, violating WCAG 2.1.1. Always pair `PointerSensor` with `KeyboardSensor` and `sortableKeyboardCoordinates`.
- **Using `CSS.Translate.toString` instead of `CSS.Transform.toString`:** Drops `scaleX`/`scaleY` values when items resize during drag transitions.
- **Putting API calls inside `onDragEnd` in `ui/`:** `ui/` should only emit `onReorder(activeId, overId)`. Optimistic mutations and rollbacks belong in `model/` + `api/`.

---

## 6. Layer Fit & Replaceability

`@dnd-kit` is a **UI-layer (`ui/`)** interaction primitive. It owns DOM refs, pointer/keyboard sensors, and CSS transforms, while `domain/` owns pure list-reordering math and `model/` owns optimistic state updates. Because `SortableTaskList` only accepts `{ items, onReorder }` props, you can replace `@dnd-kit` with `@hello-pangea/dnd`, Pragmatic Drag and Drop, or simple Move Up/Down buttons without changing `domain/`, `api/`, or `model/`.

---

## 7. Official Links & Further Reading

- [Official Docs (docs.dndkit.com)](https://docs.dndkit.com/)
- Deep dive in this track: [Accessibility](../08-accessibility/README.md) & [UI Components](../09-ui-components/README.md)
