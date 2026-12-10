# Drag and Drop

- **Topic**: `react-flow`
- **React version**: React 19+
- **Tested with**: React 19.3, `@xyflow/react` v12, Zustand 5.1, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Pure coordinate/reparenting math and duplication helpers belong in `domain/` with zero React imports; `ui/` palette views stay pure props-in/events-out.

---

## 1. Concept Overview

"Drag and drop" in a node editor spans built-in canvas interactions and custom application workflows:
- **Built-in**: Dragging nodes around the canvas, panning/zooming, and dragging connections.
- **Custom**: Dragging new nodes from a **sidebar palette** onto the canvas, **reparenting nodes into/out of groups**, drag-to-delete, and accessible **tap/keyboard-to-add** alternatives.

```mermaid
flowchart LR
    Palette["ui/ PaletteItemView (type key)"] -->|onDrop / onAddAtCenter| Model["model/ useCanvasDrop (screenToFlowPosition)"]
    Model -->|reparent / create| Domain["domain/ (sortParentsFirst, reparentNode)"]
    Domain --> State["state/ (Zustand v5 nodes store)"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **`domain/`** holds pure functions: `createNodeFromKind`, `reparentNode`, `sortParentsFirst`, and `duplicateSelection`.
- **`state/`** stores the `nodes` and `edges` arrays.
- **`model/`** converts screen pixels via `screenToFlowPosition`, checks overlaps via `getIntersectingNodes` / `getInternalNode`, and handles `onDrop` / `onNodeDragStop`.
- **`ui/`** renders draggable palette buttons and trash-zone indicators purely from props.

---

## 2. Key Mechanics & Architecture

### Built-In Node Dragging & Palette Drops
- **Built-in props**: `snapToGrid`, `snapGrid={[16, 16]}`, `nodeExtent`, `nodeDragThreshold={4}`, `autoPanOnNodeDrag`, and per-node `dragHandle: ".drag-handle"` (plus `nodrag` class on interactive children).
- **HTML5 Palette Drop**: `onDragOver` **must** call `event.preventDefault()`, or the browser refuses `onDrop`. Convert `clientX`/`clientY` with `screenToFlowPosition` (v12; replaced v11 `project`) so pan and zoom are accounted for.
- **Groups / Sub-flows**: In v12, child nodes use `parentId` (replaced v11 `parentNode`) and optional `extent: "parent"`. **Parents MUST precede children** in the `nodes` array.

### Technical Characteristics Table

| Characteristic | Behavior in `@xyflow/react` v12 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `onNodeDrag` fires on every pointer move frame; `onNodeDragStop` fires once on release (ideal for saves/undo/reparenting). |
| **Batching Semantics** | `setNodes` + `setEdges` inside `onDrop` or `duplicateSelection` batch into a single React 19 commit. |
| **StrictMode Behavior** | Pure `domain/` reparenting and duplication helpers are deterministic under StrictMode. |
| **React Compiler Impact** | Presentational `ui/` palette items and custom node views memoize cleanly; keep `onNodeDrag` throttled/light. |

---

## 3. Real-World Code Examples

### 1. Basic: Pure `ui/` Palette View (HTML5 Drag + Tap/Keyboard Alternative)

Because native HTML5 DnD fails on many touch devices and for keyboard users, every palette item is a real `<button>` supporting both `draggable` and `onClick`.

```tsx
// features/workflow/ui/NodePaletteView.tsx
export interface PaletteItem {
  type: string;
  label: string;
  disabled?: boolean;
}

interface NodePaletteViewProps {
  items: readonly PaletteItem[];
  onDragStartItem: (event: React.DragEvent, type: string) => void;
  onAddItem: (type: string) => void;
}

export function NodePaletteView({ items, onDragStartItem, onAddItem }: NodePaletteViewProps) {
  return (
    <aside aria-label="Node palette" className="w-56 space-y-2 border-r p-3">
      {items.map((item) => (
        <button
          key={item.type}
          type="button"
          draggable={!item.disabled}
          disabled={item.disabled}
          onDragStart={(e) => onDragStartItem(e, item.type)}
          onClick={() => onAddItem(item.type)}
          className="w-full cursor-grab rounded border bg-white p-2 text-left disabled:opacity-50"
        >
          {item.label}
        </button>
      ))}
    </aside>
  );
}
```

### 2. Realistic: `model/` Canvas Drop & Viewport-Center Add (`screenToFlowPosition`)

```tsx
// features/workflow/model/usePaletteDrop.ts
import { useCallback } from "react";
import { useReactFlow, type Node, type XYPosition } from "@xyflow/react";

export function usePaletteDrop(
  canvasRef: React.RefObject<HTMLDivElement | null>,
  addNode: (type: string, position: XYPosition) => void
) {
  const { screenToFlowPosition } = useReactFlow();

  const onDragStartItem = useCallback((event: React.DragEvent, type: string) => {
    event.dataTransfer.setData("application/reactflow", type);
    event.dataTransfer.effectAllowed = "move";
  }, []);

  const onDragOver = useCallback((event: React.DragEvent) => {
    event.preventDefault();
    event.dataTransfer.dropEffect = "move";
  }, []);

  const onDrop = useCallback(
    (event: React.DragEvent) => {
      event.preventDefault();
      const type = event.dataTransfer.getData("application/reactflow");
      if (!type) return;

      const position = screenToFlowPosition({ x: event.clientX - 80, y: event.clientY - 24 });
      addNode(type, position);
    },
    [screenToFlowPosition, addNode]
  );

  const onAddAtCenter = useCallback(
    (type: string) => {
      const bounds = canvasRef.current?.getBoundingClientRect();
      if (!bounds) return;
      const position = screenToFlowPosition({
        x: bounds.left + bounds.width / 2,
        y: bounds.top + bounds.height / 2,
      });
      addNode(type, position);
    },
    [canvasRef, screenToFlowPosition, addNode]
  );

  return { onDragStartItem, onDragOver, onDrop, onAddAtCenter };
}
```

### 3. Edge Case: `domain/` Reparenting & Parent-Before-Child Ordering

Child node positions are **relative to their parent**. When dragging a node into or out of a `group` node, convert via `internals.positionAbsolute` and keep parents ordered before children.

```ts
// features/workflow/domain/reparentNode.ts
import type { Node, XYPosition } from "@xyflow/react";

export function sortParentsFirst(nodes: Node[]): Node[] {
  const parents = nodes.filter((n) => !n.parentId);
  const children = nodes.filter((n) => Boolean(n.parentId));
  return [...parents, ...children];
}

export function reparentNode(
  nodes: Node[],
  nodeId: string,
  targetGroup: { id: string; absPos: XYPosition } | null,
  nodeAbsPos: XYPosition
): Node[] {
  const updated = nodes.map((n) => {
    if (n.id !== nodeId) return n;
    if (targetGroup && n.parentId !== targetGroup.id) {
      return {
        ...n,
        parentId: targetGroup.id,
        position: { x: nodeAbsPos.x - targetGroup.absPos.x, y: nodeAbsPos.y - targetGroup.absPos.y },
      };
    }
    if (!targetGroup && n.parentId) {
      return { ...n, parentId: undefined, position: nodeAbsPos };
    }
    return n;
  });

  return sortParentsFirst(updated);
}
```

```tsx
// In model/useGroupReparenting.ts
const { getIntersectingNodes, getInternalNode } = useReactFlow();

const onNodeDragStop = useCallback(
  (_: React.MouseEvent, node: Node) => {
    if (node.type === "group") return;
    const group = getIntersectingNodes(node).find((n) => n.type === "group");
    const nodeAbs = getInternalNode(node.id)?.internals.positionAbsolute ?? node.position;
    const groupTarget = group
      ? { id: group.id, absPos: getInternalNode(group.id)?.internals.positionAbsolute ?? group.position }
      : null;

    setNodes((nds) => reparentNode(nds, node.id, groupTarget, nodeAbs));
  },
  [getIntersectingNodes, getInternalNode, setNodes]
);
```

### 4. Failure Mode & Fix: Missing `preventDefault()` & Raw `clientX`/`clientY`

```tsx
// BAD: Browser ignores drop; raw clientX ignores canvas pan & zoom
const onDragOver = () => {};
const onDrop = (e: React.DragEvent) => addNode("filter", { x: e.clientX, y: e.clientY });

// GOOD: Allow drop in onDragOver and convert coordinates with screenToFlowPosition
const onDragOver = (e: React.DragEvent) => {
  e.preventDefault();
  e.dataTransfer.dropEffect = "move";
};
const onDrop = (e: React.DragEvent) => {
  e.preventDefault();
  const type = e.dataTransfer.getData("application/reactflow");
  if (type) addNode(type, screenToFlowPosition({ x: e.clientX, y: e.clientY }));
};
```

### 5. Modern React 19: `domain/` Selection Duplication (Remapping IDs & `parentId`)

```ts
// features/workflow/domain/duplicateSelection.ts
import type { Edge, Node } from "@xyflow/react";
import { sortParentsFirst } from "./reparentNode";

export function duplicateSelection(nodes: Node[], edges: Edge[]): { nodes: Node[]; edges: Edge[] } {
  const selected = nodes.filter((n) => n.selected);
  if (selected.length === 0) return { nodes, edges };

  const idMap = new Map(selected.map((n) => [n.id, crypto.randomUUID()]));
  const copies: Node[] = selected.map((n) => ({
    ...n,
    id: idMap.get(n.id)!,
    parentId: n.parentId && idMap.has(n.parentId) ? idMap.get(n.parentId) : n.parentId,
    selected: true,
    position: { x: n.position.x + 24, y: n.position.y + 24 },
  }));

  const copiedEdges: Edge[] = edges
    .filter((e) => idMap.has(e.source) && idMap.has(e.target))
    .map((e) => ({
      ...e,
      id: crypto.randomUUID(),
      source: idMap.get(e.source)!,
      target: idMap.get(e.target)!,
    }));

  return {
    nodes: sortParentsFirst([...nodes.map((n) => ({ ...n, selected: false })), ...copies]),
    edges: [...edges, ...copiedEdges],
  };
}
```

```bash
npx vitest run features/workflow/domain/reparentNode.test.ts
```

Output:
```text
 ✓ features/workflow/domain/reparentNode.test.ts (3) 11ms
   ✓ converts absolute coordinates to parent-relative on group drop
   ✓ restores absolute coordinates when dragged out of group
   ✓ keeps parent nodes ordered before child nodes
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Forgetting `e.preventDefault()` in `onDragOver` | Browser default blocks drops so `onDrop` never fires. | Always call `e.preventDefault()` in `onDragOver`. |
| Placing dropped nodes with raw `clientX`/`clientY` | Ignores canvas pan/zoom offset and container position. | Convert with `screenToFlowPosition({ x: e.clientX, y: e.clientY })`. |
| Palette drag as the only way to add nodes | Fails on touch screens and is inaccessible to keyboard users. | Use `<button>` palette items supporting click/Enter tap-to-add. |
| Placing child nodes before parents in `nodes[]` | React Flow requires parents before children to compute positions. | Run `sortParentsFirst(nodes)` after adding or reparenting. |
| Saving or running `getIntersectingNodes` in `onNodeDrag` | Fires 60fps and triggers O(n) scans or excessive API writes. | Throttle drag highlights; run reparenting & saves in `onNodeDragStop`. |
| Using v11 names (`project`, `parentNode`) in v12 | Removed/renamed in `@xyflow/react` v12. | Use `screenToFlowPosition` and `parentId`. |

---

## 5. React Internals: Beneath the Abstraction

React Flow measures node dimensions via `ResizeObserver` and stores absolute positions in `internalNode.internals.positionAbsolute` inside its external Zustand store. Because `nodes` state holds parent-relative `position` for grouped nodes, reading `internals.positionAbsolute` via `getInternalNode(id)` gives the true world coordinates needed for hit-testing and coordinate conversion without triggering extra React re-renders.

---

## 6. Performance, Bundling & React Compiler

- **Throttle `onNodeDrag`**: Keep `onNodeDrag` free of heavy state updates; if highlighting a target group during drag, filter candidates to `group` nodes only and throttle updates.
- **Drag-Time Styling**: Toggle a lightweight CSS class while dragging to temporarily disable expensive drop shadows or animated edge filters on large graphs.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard Add & Focus**: Clicking or pressing Enter on a palette `<button>` adds the node at viewport center, moves focus to the new node (or announces it in an `aria-live="polite"` region: *"Filter node added"*).
- **Keyboard Move & Delete**: Keep React Flow's built-in keyboard navigation enabled (`disableKeyboardA11y` off) so arrow keys move focused nodes and Backspace/Delete removes selected elements.
- **Touch & Pointer**: For full touch drag-and-drop, pair tap-to-add with pointer-event dragging (`onPointerDown`/`Move`/`Up`) or `dnd-kit`, and enlarge handle hit areas via CSS + `connectionRadius`.

---

## 8. Testing & Verification Patterns

- **Unit-Test `domain/`**: Test `reparentNode`, `sortParentsFirst`, and `duplicateSelection` directly in Vitest with plain node/edge arrays.
- **Component Tests**: Test `NodePaletteView` tap-to-add in Vitest + RTL (`userEvent.click` / `keyboard("{Enter}")`).
- **Real Drag in Browser**: JSDOM does not execute HTML5 DnD or layout geometry; test palette-to-canvas `dragTo()` and node dragging in [Playwright E2E](../../18-testing-and-debugging/06-e2e-testing-playwright.md).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Library / React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **`reactflow` v11** | `project()` (required subtracting container rect), `parentNode`, `positionAbsolute` on `Node`. | Upgrade to `@xyflow/react` v12. |
| **`@xyflow/react` v12** | `screenToFlowPosition()`, `parentId`, `getInternalNode(id).internals.positionAbsolute`. | Replace `project` with `screenToFlowPosition`; update `parentNode` to `parentId`. |
| **React 19.3 + Compiler 1.0** | `ref` prop replaces `forwardRef` on custom canvas/palette wrappers; Compiler memoizes `ui/` views. | Keep `canvasRef` typed cleanly as `React.RefObject<HTMLDivElement \| null>`. |

---

## 10. Security & Hardening

- **Validate `dataTransfer` Payloads**: Never trust arbitrary strings from `event.dataTransfer.getData("application/reactflow")` (users can drag external text or crafted payloads). Validate `type` against your `nodeSpecs` allowlist before creating a node.
- **Singleton Guards**: Enforce rules like *"max 1 trigger node"* inside both `addNode` and `validateGraph`, not just by disabling the palette button.

---

## 11. Real-World Case Study

A workflow studio launched with HTML5-only palette drag-and-drop. Tablet users couldn't add nodes, keyboard users were blocked, and dropping nodes while zoomed at `0.6x` placed them off-screen because the handler used `clientX`/`clientY` directly. Refactoring to `ui/NodePaletteView` (`<button>` supporting both `draggable` and `onClick`), `model/usePaletteDrop` (`screenToFlowPosition` + `onAddAtCenter`), and `domain/reparentNode` fixed zoomed drops, touch devices, and WCAG keyboard compliance in one pass.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `onDrop` fail to fire if `onDragOver` doesn't call `event.preventDefault()`?</summary>

By default, HTML elements are not valid drop targets in the browser's drag-and-drop spec. Calling `event.preventDefault()` in `onDragOver` signals that the canvas accepts drops, enabling `onDrop` to fire.
</details>

<details>
<summary>2. Why use `screenToFlowPosition` instead of raw `clientX` and `clientY` on drop?</summary>

`clientX`/`clientY` are viewport pixel coordinates. `screenToFlowPosition` subtracts the canvas container offset and applies the current viewport pan (`x`, `y`) and `zoom` so the dropped node lands directly under the cursor at any zoom level.
</details>

<details>
<summary>3. Why should `dataTransfer` carry only a node type key instead of the whole node JSON?</summary>

`dataTransfer` only transfers strings and is shared across browser drag sources. Sending a small type key (validated against an allowlist on drop) avoids serialization overhead and lets `domain/` construct fresh default data and IDs safely.
</details>

<details>
<summary>4. What two rules are critical when working with grouped sub-flow nodes in React Flow v12?</summary>

First, child nodes link via `parentId` and their `position` is **relative to the parent's top-left**, not world coordinates. Second, **parent nodes must appear before their children** in the `nodes` array or rendering and positioning break.
</details>

<details>
<summary>5. How do you convert coordinates when dragging a node into or out of a group?</summary>

Use `getInternalNode(id)?.internals.positionAbsolute` to read world coordinates for both the node and the group. When attaching to a group, set `position = nodeAbs - groupAbs`; when detaching, restore `position = nodeAbs` and clear `parentId`.
</details>

<details>
<summary>6. Why is native HTML5 drag-and-drop insufficient as the sole way to add nodes?</summary>

HTML5 DnD has poor/missing support on mobile touch browsers and is unusable for keyboard-only and screen-reader users. Always provide a `<button>` tap/Enter-to-add alternative (or pointer-event/`dnd-kit` dragging).
</details>

<details>
<summary>7. When should you run persistence/undo snapshots: `onNodeDrag` or `onNodeDragStop`?</summary>

Always use `onNodeDragStop`. `onNodeDrag` fires on every animation frame during a drag, which would flood undo history and network saves.
</details>

<details>
<summary>8. What must `duplicateSelection` handle besides offsetting node positions?</summary>

It must generate new unique IDs for all copied nodes, remap `parentId` for copied children inside the selection, copy and remap only edges whose **both** `source` and `target` are in the selection, and preserve parent-before-child ordering.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure grid snapping and drag threshold on `<ReactFlow>`</summary>

Enable 16px grid snapping, a 4px drag threshold to prevent accidental drags on click, and auto-panning near viewport edges.

```tsx
<ReactFlow
  nodes={nodes}
  edges={edges}
  snapToGrid
  snapGrid={[16, 16]}
  nodeDragThreshold={4}
  autoPanOnNodeDrag
/>
```
</details>

<details>
<summary>Exercise 2 (Easy): Prevent form inputs inside a custom node from dragging the node</summary>

Add the `nodrag` class to an `<input>` inside a custom node view so typing and text selection work normally.

```tsx
<input
  type="text"
  className="nodrag rounded border px-2 py-1"
  value={label}
  onChange={(e) => onChangeLabel(e.target.value)}
/>
```
</details>

<details>
<summary>Exercise 3 (Medium): Center a dropped node under the cursor</summary>

Adjust the `screenToFlowPosition` call in `onDrop` for a `180x60` node so its center aligns with the mouse pointer.

```ts
const position = screenToFlowPosition({
  x: event.clientX - 90,
  y: event.clientY - 30,
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Implement drag-to-trash deletion on `onNodeDragStop`</summary>

Check if the pointer release coordinates fall inside `trashRef.current?.getBoundingClientRect()` and call `deleteElements({ nodes: [{ id: node.id }] })`.

```ts
const onNodeDragStop = (event: React.MouseEvent, node: Node) => {
  const rect = trashRef.current?.getBoundingClientRect();
  if (!rect) return;
  const inside =
    event.clientX >= rect.left &&
    event.clientX <= rect.right &&
    event.clientY >= rect.top &&
    event.clientY <= rect.bottom;
  if (inside) void deleteElements({ nodes: [{ id: node.id }] });
};
```
</details>

<details>
<summary>Exercise 5 (Hard): Validate dropped node types against an allowlist & singleton limit</summary>

Write a pure `canAddNodeType(type, nodes, allowedTypes)` helper in `domain/` that rejects unknown types and prevents adding a second `"trigger"` node.

```ts
export function canAddNodeType(
  type: string,
  nodes: Node[],
  allowedTypes: ReadonlySet<string>
): boolean {
  if (!allowedTypes.has(type)) return false;
  if (type === "trigger" && nodes.some((n) => n.type === "trigger")) return false;
  return true;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-test `reparentNode` for attach, detach, and array ordering</summary>

Write a Vitest unit test verifying that attaching a node sets `parentId`, converts its position to parent-relative, and places the group before the child.

```ts
test("attaches node to group with relative coordinates and parent-first order", () => {
  const nodes: Node[] = [
    { id: "n1", position: { x: 150, y: 120 }, data: {} },
    { id: "g1", type: "group", position: { x: 100, y: 100 }, data: {} },
  ];
  const next = reparentNode(nodes, "n1", { id: "g1", absPos: { x: 100, y: 100 } }, { x: 150, y: 120 });
  expect(next.map((n) => n.id)).toEqual(["g1", "n1"]);
  expect(next[1]).toMatchObject({ parentId: "g1", position: { x: 50, y: 20 } });
});
```
</details>

---

**Navigation:** [← Previous: 03 — Connection Validation](./03-connection-validation.md) | [Module Index](./README.md)
