# Drag and Drop with `@dnd-kit`

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@dnd-kit/core` + `@dnd-kit/sortable` (~10 KB gzipped modular) replace deprecated `react-beautiful-dnd`; fully compatible with React 19 StrictMode and React Compiler 1.0.

---

## 1. Concept Overview

Building accessible drag-and-drop (DnD) interfaces—sortable queues, Kanban boards, and grid layouts—with the native HTML5 Drag API fails on touchscreens, breaks keyboard navigation, and produces inconsistent drag previews. Legacy `react-beautiful-dnd` is archived and breaks under React 18/19 StrictMode.

**`@dnd-kit`** solves this with a modular sensor + collision-detection architecture:
- **Sensors**: `PointerSensor` (mouse, touch, pen) with `activationConstraint` (`distance: 8` so clicks still work) and `KeyboardSensor` (`Space`/`Enter` to pick up, Arrow keys to move, `Esc` to cancel).
- **Collision Detection**: `closestCenter` for sortable lists/grids; `pointerWithin` / `rectIntersection` for multi-column Kanban containers.
- **`<DragOverlay>`**: Renders the dragged item in a clean portal without shifting source list layout.

In our layered architecture, **item ordering, column transfers, and optimistic API persistence live in `domain/` (`reorderItems`) + `model/` (`useBoardViewModel`)**, while `ui/` renders presentational `<DndContext>` / `<SortableContext>` / `<SortableItem>` views (props in, `onReorder` events out).

```text
  domain/ (reorderItems via pure arrayMove) + api/ (persistOrder)
          │
          ▼
  model/ (useRoadmapViewModel: items state + handleDragEnd)
          │  passes { items, activeItem, onDragStart, onDragEnd }
          ▼
  ui/ (RoadmapListView) ──▶ <DndContext> + <SortableContext> + <DragOverlay>
```

---

## 2. Key Mechanics & Architecture

### Legacy `react-beautiful-dnd` vs. `@dnd-kit`

| Feature | Legacy `react-beautiful-dnd` | Modern `@dnd-kit` |
| :--- | :--- | :--- |
| **Maintenance** | Archived / Deprecated | Active |
| **React 19 StrictMode** | Broken (relies on legacy DOM lifecycles) | Native React 18/19 support |
| **Inputs** | Mouse + keyboard only | Pointer (mouse/touch/pen) + Keyboard |
| **Layouts** | 1D vertical/horizontal lists | 1D lists, 2D grids, Kanban trees |
| **Drag Preview** | Cloned inline DOM hacks | First-class portal `<DragOverlay>` |

### Technical Characteristics Table

| Characteristic | Behavior in `@dnd-kit` + React 19 |
| :--- | :--- |
| **Execution Phase** | Sensor measurements run on pointer/key events; CSS `transform` updates smoothly via `CSS.Transform.toString`. |
| **Batching Semantics** | `onDragStart` / `onDragEnd` state updates batch cleanly in React 19. |
| **StrictMode Behavior** | 100% compatible; sensor listeners clean up cleanly on unmount. |
| **React Compiler Impact** | Compiler 1.0 memoizes `SortableItem` rows when `item` props are immutable. |

---

## 3. Real-World Code Examples

### Basic: Pure Reorder Helper (`domain/`) & Presentational Sortable Row (`ui/`)

Keep reordering logic pure in `domain/` so it is unit-testable without React or DOM:

```ts
// src/features/roadmap/domain/reorderItems.ts
import { arrayMove } from "@dnd-kit/sortable";

export interface RoadmapItem {
  id: string;
  label: string;
}

export function reorderItems<T extends { id: string }>(
  items: readonly T[],
  activeId: string,
  overId: string,
): T[] {
  const oldIndex = items.findIndex((item) => item.id === activeId);
  const newIndex = items.findIndex((item) => item.id === overId);
  if (oldIndex === -1 || newIndex === -1 || oldIndex === newIndex) {
    return [...items];
  }
  return arrayMove([...items], oldIndex, newIndex);
}
```

```tsx
// src/features/roadmap/ui/SortableRow.tsx (Presentational UI only)
import type { CSSProperties } from "react";
import { useSortable } from "@dnd-kit/sortable";
import { CSS } from "@dnd-kit/utilities";
import type { RoadmapItem } from "../domain/reorderItems";

export function SortableRow({ item }: { item: RoadmapItem }) {
  const { attributes, listeners, setNodeRef, transform, transition, isDragging } = useSortable({
    id: item.id,
  });

  const style: CSSProperties = {
    transform: CSS.Transform.toString(transform),
    transition,
    opacity: isDragging ? 0.4 : 1,
  };

  return (
    <div
      ref={setNodeRef}
      style={style}
      {...attributes}
      className="flex items-center justify-between rounded-lg border bg-card p-3 shadow-xs"
    >
      <span className="text-sm font-medium">{item.label}</span>
      <button
        type="button"
        {...listeners}
        aria-label={`Drag ${item.label}`}
        className="cursor-grab rounded px-2 py-1 text-xs text-muted-foreground active:cursor-grabbing"
      >
        ⋮⋮
      </button>
    </div>
  );
}
```

Notice placing `{...listeners}` on a dedicated drag handle `<button>` lets row buttons/links remain clickable without sensor interference!

### Realistic: View-Model (`model/`) + Presentational Board (`ui/`) with `<DragOverlay>`

```ts
// src/features/roadmap/model/useRoadmapViewModel.ts
import { useState } from "react";
import type { DragEndEvent, DragStartEvent } from "@dnd-kit/core";
import { reorderItems, type RoadmapItem } from "../domain/reorderItems";

export function useRoadmapViewModel(
  initialItems: RoadmapItem[],
  onPersistOrder: (ids: string[]) => void,
) {
  const [items, setItems] = useState(initialItems);
  const [activeId, setActiveId] = useState<string | null>(null);

  const activeItem = items.find((i) => i.id === activeId) ?? null;

  const onDragStart = (event: DragStartEvent) => {
    setActiveId(String(event.active.id));
  };

  const onDragEnd = (event: DragEndEvent) => {
    const { active, over } = event;
    setActiveId(null);
    if (!over || active.id === over.id) return;

    const next = reorderItems(items, String(active.id), String(over.id));
    setItems(next);
    onPersistOrder(next.map((i) => i.id));
  };

  return { items, activeItem, onDragStart, onDragEnd };
}
```

```tsx
// src/features/roadmap/ui/RoadmapListView.tsx (Presentational UI only)
import {
  closestCenter,
  DndContext,
  DragOverlay,
  KeyboardSensor,
  PointerSensor,
  useSensor,
  useSensors,
  type DragEndEvent,
  type DragStartEvent,
} from "@dnd-kit/core";
import {
  SortableContext,
  sortableKeyboardCoordinates,
  verticalListSortingStrategy,
} from "@dnd-kit/sortable";
import type { RoadmapItem } from "../domain/reorderItems";
import { SortableRow } from "./SortableRow";

export interface RoadmapListViewProps {
  items: readonly RoadmapItem[];
  activeItem: RoadmapItem | null;
  onDragStart: (e: DragStartEvent) => void;
  onDragEnd: (e: DragEndEvent) => void;
}

export function RoadmapListView({
  items,
  activeItem,
  onDragStart,
  onDragEnd,
}: RoadmapListViewProps) {
  const sensors = useSensors(
    useSensor(PointerSensor, { activationConstraint: { distance: 8 } }),
    useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates }),
  );

  return (
    <DndContext
      sensors={sensors}
      collisionDetection={closestCenter}
      onDragStart={onDragStart}
      onDragEnd={onDragEnd}
    >
      <SortableContext items={items.map((i) => i.id)} strategy={verticalListSortingStrategy}>
        <div className="space-y-2">
          {items.map((item) => (
            <SortableRow key={item.id} item={item} />
          ))}
        </div>
      </SortableContext>
      <DragOverlay>
        {activeItem ? (
          <div className="rounded-lg border bg-card p-3 text-sm font-medium shadow-lg">
            {activeItem.label}
          </div>
        ) : null}
      </DragOverlay>
    </DndContext>
  );
}
```

### Edge Case: Multi-Column Kanban Boards & `onDragOver`

When moving cards *between* columns, update the card's column in `onDragOver` (so the target column shows a live drop gap) and persist the final order in `onDragEnd`. Always pass `activeId` to `<DragOverlay>` so the dragged card is not clipped by a column's `overflow-y-auto`.

### Failure Mode & Fix: Clicks Swallowed by `PointerSensor`

```tsx
// Failure: PointerSensor without activationConstraint starts dragging on 0px movement,
// hijacking clicks on buttons inside the draggable row!
useSensor(PointerSensor)

// Fix: Require 8px pointer movement (or use a dedicated drag-handle button with {...listeners}).
useSensor(PointerSensor, { activationConstraint: { distance: 8 } })
```

```text
Failure: Click button inside card -> PointerSensor captures pointerdown -> onClick never fires!
Fixed:   distance: 8 (or handle button) -> < 8px movement = normal click; >= 8px = drag starts
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `PointerSensor` without `activationConstraint` | 0px drag threshold hijacks normal `onClick` events inside cards | Set `{ activationConstraint: { distance: 8 } }` or attach `{...listeners}` to a handle |
| Omitting `KeyboardSensor` | Excludes keyboard-only and screen-reader users from reordering | Always register `KeyboardSensor` with `sortableKeyboardCoordinates` |
| Omitting `<DragOverlay>` in scrollable Kanban columns | Dragged item gets clipped by `overflow-y-auto` container | Render floating preview inside `<DragOverlay>` |
| Mutating `items` array in place instead of `arrayMove` | React bails out on identical array reference | Return a new array via `arrayMove` in `domain/` |
| Calling `fetch()` inside `onDragEnd` in `ui/` | Couples presentation to API layer and breaks optimistic rollback | Dispatch persistence from `model/` via `useMutation` |
| Using array index as `SortableContext` `id` | Reordering shifts indexes and corrupts animations/transforms | Use stable unique string IDs (`item.id`) |

---

## 5. React Internals: Beneath the Abstraction

`@dnd-kit` avoids triggering React re-renders on every `pointermove` frame. Instead, `DndContext` tracks delta coordinates (`{ x, y }`) via internal listeners and updates `transform` values on active `useSortable` subscribers, which apply GPU-composited `translate3d(...)` CSS transforms directly. React state only updates on `onDragStart`, `onDragOver` (column cross), and `onDragEnd`.

---

## 6. Performance, Bundling & React Compiler

- **GPU-composited transforms**: Using `CSS.Transform.toString(transform)` animates via `transform` without triggering browser layout reflows.
- **Modular imports**: Only import `@dnd-kit/sortable` or `@dnd-kit/modifiers` when needed.
- **React Compiler 1.0**: Auto-memoizes `SortableRow` items so non-moving rows skip unnecessary renders.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard reordering**: `KeyboardSensor` + `sortableKeyboardCoordinates` enables `Space`/`Enter` to pick up, `ArrowUp`/`ArrowDown` to move, `Space`/`Enter` to drop, and `Esc` to cancel.
- **Screen-reader announcements**: Pass custom `accessibility={{ announcements }}` to `<DndContext>` with domain-meaningful labels (e.g., `"Picked up task Configure Vite. Current position 1 of 4."`).
- **Handle button**: Attach `{...listeners}` to a semantic `<button aria-label="Drag ...">` rather than a non-focusable `<div>`.

---

## 8. Testing & Verification Patterns

Test `reorderItems` in `domain/` with pure unit tests, and test `SortableRow` rendering with props only:

```ts
// src/features/roadmap/domain/reorderItems.test.ts
import { describe, expect, it } from "vitest";
import { reorderItems } from "./reorderItems";

describe("reorderItems", () => {
  it("moves active item to over position immutably", () => {
    const initial = [
      { id: "a", label: "First" },
      { id: "b", label: "Second" },
      { id: "c", label: "Third" },
    ];
    const next = reorderItems(initial, "a", "c");
    expect(next.map((i) => i.id)).toEqual(["b", "c", "a"]);
    expect(initial.map((i) => i.id)).toEqual(["a", "b", "c"]);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-beautiful-dnd` dominant; `@dnd-kit` introduced | Legacy `react-beautiful-dnd` incompatible with React 18+ StrictMode |
| **React 18** | `@dnd-kit/core` v6 + `@dnd-kit/sortable` became standard | Replaced `react-beautiful-dnd` across React ecosystem |
| **React 19** | `@dnd-kit` v6 fully compatible with React 19 StrictMode & Compiler | Keep reordering in `domain/` and persistence in `model/` |

---

## 10. Security & Hardening

- **Server-side order validation**: When persisting reordered IDs to an API, validate on the backend that the user owns all submitted IDs and that no duplicate/foreign IDs were injected.

---

## 11. Real-World Case Study

A sprint-planning app migrated from `react-beautiful-dnd` to `@dnd-kit` after upgrading to React 19. By separating `reorderCard` into `domain/`, `useBoardViewModel` (with TanStack Query optimistic rollback) into `model/`, and `<DragOverlay>` into `ui/`, they unlocked 2D Kanban column transfers, cut DnD bundle size by ~65%, and achieved full keyboard accessibility.

---

## 12. Interview Q&A

<details>
<summary>1. Why did the React ecosystem move from `react-beautiful-dnd` to `@dnd-kit`?</summary>
`react-beautiful-dnd` was archived by Atlassian, breaks under React 18/19 StrictMode, and only supports 1D lists. `@dnd-kit` is modular, StrictMode-safe, touch-friendly, and supports 2D grids and multi-container Kanban boards.
</details>

<details>
<summary>2. Why should `PointerSensor` include `activationConstraint: { distance: 8 }`?</summary>
Without a distance threshold, any `pointerdown` immediately starts a drag, swallowing `onClick` events on buttons, links, or inputs inside draggable cards.
</details>

<details>
<summary>3. What problem does `<DragOverlay>` solve?</summary>
It renders the dragged item in a top-level portal so the preview escapes `overflow: hidden` / `overflow-y-auto` scroll containers and prevents layout shifts in the source list.
</details>

<details>
<summary>4. How does `@dnd-kit` maintain 60fps during dragging?</summary>
It applies GPU-composited CSS `transform: translate3d(...)` updates via `CSS.Transform.toString(transform)` rather than mutating layout properties like `top`/`left` or re-rendering the entire list on every pixel.
</details>

<details>
<summary>5. How do you make `@dnd-kit` accessible to keyboard-only users?</summary>
Include `useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates })` in `useSensors`, attach `{...attributes}` and `{...listeners}` to a focusable `<button>` handle, and provide meaningful `accessibility.announcements`.
</details>

<details>
<summary>6. What is the difference between `onDragOver` and `onDragEnd` in a Kanban board?</summary>
`onDragOver` fires continuously as a dragged card enters another column (used to optimistically move the card between columns for live visual feedback), while `onDragEnd` finalizes the sort order and triggers persistence.
</details>

<details>
<summary>7. Why should `SortableContext` receive stable string IDs instead of array indexes?</summary>
Array indexes change when items reorder, confusing `@dnd-kit`'s rect tracking and causing broken drop animations.
</details>

<details>
<summary>8. When should you use native HTML5 `onDrop` instead of `@dnd-kit`?</summary>
When dragging files from the operating system's desktop/file explorer into the browser (`e.dataTransfer.files`), where `@dnd-kit` pointer sensors do not apply (use `react-dropzone` or native `onDrop`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure Pointer + Keyboard Sensors with 8px Threshold</summary>
Create a reusable `useAccessibleDndSensors` hook in `shared/dom-hooks/`.

```ts
import { KeyboardSensor, PointerSensor, useSensor, useSensors } from "@dnd-kit/core";
import { sortableKeyboardCoordinates } from "@dnd-kit/sortable";

export function useAccessibleDndSensors() {
  return useSensors(
    useSensor(PointerSensor, { activationConstraint: { distance: 8 } }),
    useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates }),
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Dedicated Accessible Drag Handle</summary>
Spread `{...listeners}` onto a `<button>` rather than the whole card so card actions stay clickable.

```tsx
<button type="button" {...listeners} aria-label="Reorder item" className="cursor-grab px-2">
  ⋮⋮
</button>
```
</details>

<details>
<summary>Exercise 3 (Medium): Restrict Dragging to the Vertical Axis</summary>
Use `@dnd-kit/modifiers` (`restrictToVerticalAxis`) on `<DndContext>`.

```tsx
import { DndContext } from "@dnd-kit/core";
import { restrictToVerticalAxis } from "@dnd-kit/modifiers";

// <DndContext modifiers={[restrictToVerticalAxis]} ...>
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a Pure `moveCardBetweenColumns` Helper in `domain/`</summary>
Move a card from one column array to another immutably.

```ts
export function moveBetweenLists<T extends { id: string }>(
  source: readonly T[],
  target: readonly T[],
  cardId: string,
): { source: T[]; target: T[] } {
  const card = source.find((c) => c.id === cardId);
  if (!card) return { source: [...source], target: [...target] };
  return {
    source: source.filter((c) => c.id !== cardId),
    target: [...target, card],
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Custom Screen-Reader Announcements for Reordering</summary>
Provide clear `announcements` to `<DndContext accessibility={{ announcements }}>`.

```ts
import type { Announcements } from "@dnd-kit/core";

export const roadmapAnnouncements: Announcements = {
  onDragStart: ({ active }) => `Picked up item ${active.id}.`,
  onDragOver: ({ active, over }) =>
    over ? `Item ${active.id} is over ${over.id}.` : `Item ${active.id} is not over a drop zone.`,
  onDragEnd: ({ active, over }) =>
    over ? `Dropped item ${active.id} onto ${over.id}.` : `Dropped item ${active.id}.`,
  onDragCancel: ({ active }) => `Cancelled dragging item ${active.id}.`,
};
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Test `reorderItems` Edge Cases in Vitest</summary>
Verify `reorderItems` is a no-op when `activeId === overId` or when an ID is missing.

```ts
import { describe, expect, it } from "vitest";
import { reorderItems } from "./reorderItems";

describe("reorderItems edge cases", () => {
  it("returns equivalent order when overId is missing", () => {
    const items = [{ id: "1", label: "A" }, { id: "2", label: "B" }];
    expect(reorderItems(items, "1", "missing").map((i) => i.id)).toEqual(["1", "2"]);
  });
});
```
</details>

---

**Navigation:** [← Previous: TanStack Table Deep Dive](./10-tanstack-table-deep-dive.md) | [Module Index](./README.md) | [Next: Floating UI Popovers →](./12-floating-ui-popovers.md)
