# Custom Nodes and Edges

- **Topic**: `react-flow`
- **React version**: React 19+
- **Tested with**: React 19.3, `@xyflow/react` v12, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes custom node views and edge renderers; keep `nodeTypes` and `edgeTypes` at module scope so React Flow does not remount nodes on every render.

---

## 1. Concept Overview

Built-in React Flow nodes are plain labeled boxes. Production editors—workflow builders, SQL/data-pipeline canvases, prompt chains—need nodes with forms, status badges, dynamic branching handles, toolbars, and clickable edge labels. A **custom node** or **custom edge** is a standard React component registered in a `nodeTypes` / `edgeTypes` map.

```mermaid
flowchart LR
  D["domain/ (Branch metadata, port definitions)"] --> M["model/ (FilterNodeContainer: useReactFlow + useUpdateNodeInternals)"]
  M --> U["ui/ (FilterNodeView + DeletableEdgeView: Handle, BaseEdge, nodrag)"]
```

Following strict layer separation:
- **`domain/`** defines typed node payloads (`FilterNodeData`), port lists, and pure edge-branch presentation metadata (e.g., `"true"` vs `"false"` stroke color tokens).
- **`model/`** houses thin node/edge containers (`FilterNodeContainer`, `DeletableEdgeContainer`) that call `useReactFlow()` (`updateNodeData`, `deleteElements`) or `useUpdateNodeInternals()`.
- **`ui/`** renders the pure JSX (`<Handle>`, `<NodeToolbar>`, `<NodeResizer>`, `<BaseEdge>`, `<EdgeLabelRenderer>`) from props and callbacks—never importing stores or calling `useReactFlow()` directly.

---

## 2. Key Mechanics & Architecture

### Handles, `nodrag`, and Dynamic Internals
- **`<Handle type="target" | "source" position={Position.Left | Right | Top | Bottom} id="..." />`**: Defines where edges attach. `id` is required whenever a node has multiple handles of the same `type`.
- **Gesture isolation classes**: Interactive HTML elements inside nodes or edge labels compete with canvas drag/pan/zoom gestures. Add:
  - `nodrag` on `<input>`, `<select>`, `<button>`, and sliders so pointer events don't drag the node.
  - `nopan` on edge label controls so dragging/clicking doesn't pan the canvas.
  - `nowheel` on scrollable containers inside nodes so mouse-wheel scrolling doesn't zoom the canvas.
- **`useUpdateNodeInternals()`**: Whenever handles are added, removed, or repositioned dynamically after mount, call `updateNodeInternals(id)` so React Flow re-measures handle coordinates.
- **`EdgeLabelRenderer`**: Portals HTML overlays above the SVG edge layer. Labels must set `style={{ pointerEvents: "all" }}` and `className="nodrag nopan"` to receive clicks.

### Technical Characteristics Table

| Characteristic | Behavior in `@xyflow/react` v12 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Custom node geometry and handle positions are measured via `ResizeObserver` after commit; `useUpdateNodeInternals(id)` schedules re-measurement. |
| **Batching Semantics** | `updateNodeData(id, patch)` batches with sibling state updates in React 19 event handlers. |
| **StrictMode Behavior** | Double-renders custom nodes in dev; if `nodeTypes` is defined inline inside a component, StrictMode + renders remount every node and wipe input focus. |
| **React Compiler Impact** | Auto-memoizes custom node views (`FilterNodeView`) so dragging node `A` does not re-render node `B` even without manual `React.memo`. |

---

## 3. Real-World Code Examples

### 1) `domain/` — Node Data Types & Edge Branch Metadata
```ts
// features/workflow/domain/customNodes.ts
export type BranchKind = "true" | "false" | "default";

export interface FilterNodeData extends Record<string, unknown> {
  field: string;
  operator: ">" | "=" | "contains";
  value: string;
}

export interface BranchEdgeData extends Record<string, unknown> {
  branch?: BranchKind;
}

export function resolveBranchStroke(branch?: BranchKind): string {
  switch (branch) {
    case "false":
      return "#ef4444";
    case "true":
      return "#22c55e";
    default:
      return "#64748b";
  }
}
```

Output (pure domain helper):
```text
resolveBranchStroke("true")  // => "#22c55e"
resolveBranchStroke("false") // => "#ef4444"
```

### 2) `ui/` — Pure Custom Node View (Props In, Events Out)
```tsx
// features/workflow/ui/FilterNodeView.tsx
import { Handle, NodeResizer, NodeToolbar, Position } from "@xyflow/react";

export interface FilterNodeViewProps {
  value: string;
  selected: boolean;
  onValueChange: (nextValue: string) => void;
  onDelete: () => void;
}

export function FilterNodeView({
  value,
  selected,
  onValueChange,
  onDelete,
}: FilterNodeViewProps) {
  return (
    <div
      className={`w-56 rounded-lg border bg-white p-3 shadow-sm ${
        selected ? "ring-2 ring-indigo-500" : ""
      }`}
    >
      <NodeResizer isVisible={selected} minWidth={180} minHeight={80} />
      <NodeToolbar isVisible={selected} position={Position.Top}>
        <button
          type="button"
          className="nodrag rounded border bg-white px-2 py-0.5 text-xs"
          onClick={onDelete}
        >
          Delete
        </button>
      </NodeToolbar>

      <Handle type="target" position={Position.Left} />
      <p className="mb-2 text-sm font-medium">Filter</p>
      <input
        className="nodrag nowheel w-full rounded border px-2 py-1 text-sm"
        value={value}
        onChange={(e) => onValueChange(e.target.value)}
        aria-label="Filter value"
      />
      <Handle type="source" position={Position.Right} id="true" style={{ top: "35%" }} />
      <Handle type="source" position={Position.Right} id="false" style={{ top: "70%" }} />
    </div>
  );
}
```

### 3) `model/` — Thin Node & Edge Containers + Module-Scoped Registries
```tsx
// features/workflow/model/nodeContainers.tsx
import { useEffect } from "react";
import {
  useReactFlow,
  useUpdateNodeInternals,
  type Edge,
  type EdgeProps,
  type Node,
  type NodeProps,
} from "@xyflow/react";
import { resolveBranchStroke, type BranchEdgeData, type FilterNodeData } from "../domain/customNodes";
import { FilterNodeView } from "../ui/FilterNodeView";
import { DeletableEdgeView } from "../ui/DeletableEdgeView";

export type FilterNode = Node<FilterNodeData, "filter">;
export type BranchEdge = Edge<BranchEdgeData, "deletable">;

export function FilterNodeContainer({ id, data, selected }: NodeProps<FilterNode>) {
  const { updateNodeData, deleteElements } = useReactFlow();
  const updateNodeInternals = useUpdateNodeInternals();

  useEffect(() => {
    updateNodeInternals(id);
  }, [id, data.operator, updateNodeInternals]);

  return (
    <FilterNodeView
      value={data.value}
      selected={selected}
      onValueChange={(value) => updateNodeData(id, { value })}
      onDelete={() => void deleteElements({ nodes: [{ id }] })}
    />
  );
}

export function DeletableEdgeContainer(props: EdgeProps<BranchEdge>) {
  const { deleteElements } = useReactFlow();
  const stroke = resolveBranchStroke(props.data?.branch);

  return (
    <DeletableEdgeView
      id={props.id}
      sourceX={props.sourceX}
      sourceY={props.sourceY}
      targetX={props.targetX}
      targetY={props.targetY}
      sourcePosition={props.sourcePosition}
      targetPosition={props.targetPosition}
      markerEnd={props.markerEnd}
      stroke={stroke}
      onDelete={() => void deleteElements({ edges: [{ id: props.id }] })}
    />
  );
}

// CRITICAL: Defined at module scope, never inside a component render body
export const nodeTypes = { filter: FilterNodeContainer } as const;
export const edgeTypes = { deletable: DeletableEdgeContainer } as const;
```

### 4) `ui/` — Pure Custom Edge View with `EdgeLabelRenderer`
```tsx
// features/workflow/ui/DeletableEdgeView.tsx
import { BaseEdge, EdgeLabelRenderer, getBezierPath, type Position } from "@xyflow/react";

export interface DeletableEdgeViewProps {
  id: string;
  sourceX: number;
  sourceY: number;
  targetX: number;
  targetY: number;
  sourcePosition: Position;
  targetPosition: Position;
  markerEnd?: string;
  stroke: string;
  onDelete: () => void;
}

export function DeletableEdgeView({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  markerEnd,
  stroke,
  onDelete,
}: DeletableEdgeViewProps) {
  const [path, labelX, labelY] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <BaseEdge id={id} path={path} markerEnd={markerEnd} style={{ stroke, strokeWidth: 2 }} />
      <EdgeLabelRenderer>
        <button
          type="button"
          className="nodrag nopan absolute rounded-full border bg-white px-1.5 text-xs shadow"
          style={{
            transform: `translate(-50%, -50%) translate(${labelX}px, ${labelY}px)`,
            pointerEvents: "all",
          }}
          onClick={onDelete}
          aria-label="Delete connection"
        >
          ×
        </button>
      </EdgeLabelRenderer>
    </>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Defining `nodeTypes` inside a component | New object reference per render forces React Flow to unmount/remount all nodes | Define `nodeTypes` and `edgeTypes` at module scope (or `useMemo` with `[]`) |
| Missing `nodrag` on `<input>` or `<button>` | Pointer-down bubbles to the node wrapper and starts a node drag | Add `nodrag` (and `nowheel` on scrollable textareas) to interactive controls |
| Multiple handles without `id` | React Flow cannot distinguish between handles of the same `type` | Give every handle an explicit `id` when `count > 1` |
| Dynamic handles without `useUpdateNodeInternals` | Edge anchors stay pinned to stale handle coordinates | Call `updateNodeInternals(id)` in an effect when handles change |
| `EdgeLabelRenderer` button missing `pointerEvents: "all"` | Overlay container has `pointer-events: none`, so clicks pass through | Set `pointerEvents: "all"` and `className="nodrag nopan"` on the label |
| Calling `useNodes()` inside every custom node | Subscribes every node to every drag frame across the entire graph | Use `useNodesData(id)` or pass narrow props from a `model/` container |
| Using v11 `NodeProps<FilterData>` | In v12, `NodeProps` expects the full `Node<Data, Type>` union member | Type `type FilterNode = Node<FilterData, "filter">` and `NodeProps<FilterNode>` |

---

## 5. React Internals: Beneath the Abstraction

When a custom node mounts, React Flow wraps your registered component in an internal `NodeWrapper` Fiber that reads from `nodeLookup` via `useSyncExternalStore`. `NodeWrapper` attaches a `ResizeObserver` ref to the outer node DOM element and queries `.react-flow__handle` bounding boxes relative to the node wrapper. Those handle bounds are stored in `internalNode.internals.handleBounds` so edges compute `sourceX/Y` and `targetX/Y` without re-rendering the node itself. If you add handles dynamically without calling `updateNodeInternals(id)`, `handleBounds` is never refreshed.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Auto-memoizes `FilterNodeView` and `DeletableEdgeView` so parent node wrapper updates only re-render when `value`, `selected`, or path coordinates actually change.
- **Keep `data` flat and serializable**: Avoid storing large arrays, DOM refs, or class instances inside `node.data`; keep heavy detail editors in a side inspector panel.
- **Viewport virtualization**: Set `onlyRenderVisibleElements` on `<ReactFlow>` for large workflows so off-screen custom nodes unmount cleanly from the DOM.

---

## 7. Accessibility (a11y) & Usability

- **Semantic controls**: Always render real `<button type="button">` and labeled `<input aria-label="...">` inside custom nodes—never clickable `<div>`s ([semantic HTML](../../08-accessibility/00-semantic-html.md)).
- **Non-color status cues**: Pair branch colors (`#22c55e` / `#ef4444`) with text labels or icons (`"True"` / `"False"`) so color-blind users can distinguish branches.
- **Keyboard deletion**: Custom edge delete buttons (`aria-label="Delete connection"`) complement `Backspace`/`Delete` key shortcuts.

---

## 8. Testing & Verification Patterns

- **Pure `ui/` test**: Render `<FilterNodeView value="10" selected={true} onValueChange={fn} onDelete={fn} />` inside a `<ReactFlowProvider>` (needed only if `<Handle>`/`<NodeToolbar>` are rendered) with zero API or store mocks.
- **Pure `domain/` test**: Assert `resolveBranchStroke("false") === "#ef4444"` with Vitest.
- **Edge geometry**: Test path/deletion logic in `domain/` + `ui/`, and verify pointer-based edge creation in Playwright.

```tsx
// features/workflow/ui/FilterNodeView.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { ReactFlowProvider } from "@xyflow/react";
import { describe, expect, it, vi } from "vitest";
import { FilterNodeView } from "./FilterNodeView";

describe("FilterNodeView", () => {
  it("calls onValueChange when typing into the filter input", async () => {
    const user = userEvent.setup();
    const onValueChange = vi.fn();
    render(
      <ReactFlowProvider>
        <FilterNodeView value="10" selected={false} onValueChange={onValueChange} onDelete={vi.fn()} />
      </ReactFlowProvider>
    );
    await user.type(screen.getByLabelText("Filter value"), "5");
    expect(onValueChange).toHaveBeenCalledWith("105");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + `reactflow` v11** | `NodeProps<Data>` took only the `data` generic; `forwardRef` needed for custom node refs | Update `NodeProps<Node<Data, Type>>` when moving to v12 |
| **React 18 + `@xyflow/react` v12** | `NodeProps<AppNode>` expects full node type; `useUpdateNodeInternals` stabilizes dynamic handles | Wrap `EdgeLabelRenderer` with `nodrag nopan` and `pointerEvents: "all"` |
| **React 19.3 + `@xyflow/react` v12** | `ref` is a normal prop; React Compiler 1.0 auto-memoizes node/edge components | Remove manual `React.memo` boilerplate where React Compiler is enabled |

---

## 10. Security & Hardening

- **Safe `data` rendering**: Render user-supplied `data.field` and `data.value` as React text children—never via `dangerouslySetInnerHTML`.
- **Edge label sanitization**: If edge labels display user-authored text inside `EdgeLabelRenderer`, rely on JSX escaping and enforce length limits in `domain/` Zod schemas.
- **Registry allowlist**: Only register trusted components in `nodeTypes` / `edgeTypes`; unknown `node.type` strings from imported JSON fall back to React Flow's `"default"` node safely rather than executing arbitrary component names.

---

## 11. Real-World Case Study

A SaaS data-pipeline editor suffered from input focus loss every time a user typed a single character into a custom SQL node. Investigation revealed two bugs: `nodeTypes` was created inline inside `PipelineCanvas` (`nodeTypes={{ sql: SqlNode }}`), and `SqlNode` called `useNodes()` to read sibling nodes, causing every keystroke to re-render the canvas and remount the node. Moving `nodeTypes` to module scope, extracting `SqlNodeContainer` (`model/`) + `SqlNodeView` (`ui/`), and switching to `useNodesData` eliminated the focus bug and reduced keystroke render time from 42ms to 3ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why does defining `nodeTypes` inside a React component cause nodes to lose focus?</summary>

Creating `{ filter: FilterNode }` inside render produces a new object reference every render. React Flow treats a new `nodeTypes` reference as a type-registry change and unmounts/remounts custom node instances, destroying DOM focus and local component state.

</details>

<details>
<summary>2. What do `nodrag`, `nopan`, and `nowheel` do inside custom nodes?</summary>

`nodrag` stops pointer events from initiating a node drag, `nopan` stops pointer drags from panning the canvas, and `nowheel` stops wheel scrolling inside scrollable node content from zooming the viewport.

</details>

<details>
<summary>3. When is `useUpdateNodeInternals(id)` required?</summary>

Whenever a custom node dynamically adds, removes, or moves `<Handle>` elements after initial mount. Calling `updateNodeInternals(id)` tells React Flow to re-query handle DOM bounds so connected edges attach to the new positions.

</details>

<details>
<summary>4. Why must `<EdgeLabelRenderer>` buttons set `pointerEvents: "all"`?</summary>

The `<EdgeLabelRenderer>` overlay container uses `pointer-events: none` so it doesn't block canvas panning. Individual interactive elements inside it must opt back in with `pointerEvents: "all"` and `nodrag nopan`.

</details>

<details>
<summary>5. How does `NodeProps` typing differ in `@xyflow/react` v12 compared to v11?</summary>

In v11, `NodeProps<MyData>` accepted the `data` payload type. In v12, `NodeProps<MyNode>` accepts the full `Node<MyData, "myType">` type so `type`, `data`, and discriminated unions narrow cleanly.

</details>

<details>
<summary>6. Why should custom node views avoid calling `useReactFlow()` directly?</summary>

Calling `useReactFlow()` inside `ui/` couples presentational components to React Flow's provider context and store actions, making them harder to reuse or test with plain props. Keep `useReactFlow()` in a thin `model/` container and pass callbacks to `ui/`.

</details>

<details>
<summary>7. What is the purpose of `<BaseEdge>`'s `interactionWidth` prop?</summary>

SVG strokes of `1px`–`2px` are hard to click. `<BaseEdge>` renders an invisible wider stroke (`interactionWidth`, default `20`) underneath the visible path so users can easily click or hover edges.

</details>

<details>
<summary>8. When should node details live in a side inspector instead of inside the custom node?</summary>

When nodes contain heavy editors (rich text, Monaco, charts) or large forms. Keeping nodes lightweight summaries on the canvas and editing full configuration in an inspector keeps 100+ node graphs smooth.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a `dragHandle` class to `FilterNodeView`</summary>

Configure the node object with `dragHandle: ".node-header"` and add `className="node-header cursor-grab"` to the header `<p>` in `FilterNodeView` so only the header drags the node.

```tsx
<p className="node-header mb-2 cursor-grab text-sm font-medium">Filter</p>
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a second output handle with explicit `id`</summary>

Render `"true"` and `"false"` source handles on `Position.Right` with distinct `top` offsets and test connecting edges with `sourceHandle: "true"`.

```tsx
<Handle type="source" position={Position.Right} id="true" style={{ top: "30%" }} />
<Handle type="source" position={Position.Right} id="false" style={{ top: "70%" }} />
```

</details>

<details>
<summary>Exercise 3 (Medium): Dynamic output handles with `useUpdateNodeInternals`</summary>

Create a `RouterNodeContainer` in `model/` that accepts `routes: string[]` in `data` and calls `updateNodeInternals(id)` whenever `routes.length` changes.

```tsx
useEffect(() => {
  updateNodeInternals(id);
}, [id, data.routes.length, updateNodeInternals]);
```

</details>

<details>
<summary>Exercise 4 (Medium): Custom edge with `getSmoothStepPath` and branch badge</summary>

Modify `DeletableEdgeView` to use `getSmoothStepPath` and display `"True"` / `"False"` next to the delete button.

```tsx
const [path, labelX, labelY] = getSmoothStepPath({
  sourceX,
  sourceY,
  sourcePosition,
  targetX,
  targetY,
  targetPosition,
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Extract `NodeToolbar` actions into a pure `ui/` slot</summary>

Pass `actions: Array<{ label: string; onClick: () => void }>` to `FilterNodeView` so the toolbar is data-driven and reusable across node types.

```tsx
<NodeToolbar isVisible={selected} position={Position.Top}>
  <div className="flex gap-1">
    {actions.map((a) => (
      <button key={a.label} type="button" className="nodrag rounded border bg-white px-2 py-0.5 text-xs" onClick={a.onClick}>
        {a.label}
      </button>
    ))}
  </div>
</NodeToolbar>
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a negative ESLint boundary rule for `ui/`</summary>

Configure `no-restricted-imports` in `eslint.config.js` so files in `**/ui/**` cannot import `useReactFlow` or `**/model/**`.

```js
{
  files: ["**/ui/**/*.{ts,tsx}"],
  rules: {
    "no-restricted-imports": ["error", { patterns: ["**/model/**", "**/state/**", "**/api/**"] }],
  },
}
```

</details>

---

**Navigation:** [← Previous: 00 — Nodes and Edges](./00-nodes-and-edges.md) | [Module Index](./README.md) | [Next: 02 — Node State →](./02-node-state.md)
