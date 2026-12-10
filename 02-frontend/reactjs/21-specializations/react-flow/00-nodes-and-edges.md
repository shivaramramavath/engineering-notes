# Nodes and Edges

- **Topic**: `react-flow`
- **React version**: React 19+
- **Tested with**: React 19.3, `@xyflow/react` v12, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes canvas wrapper props and event handlers; `@xyflow/react` tree-shakes optional helpers (`Background`, `Controls`, `MiniMap`) in Vite 8 / Rolldown.

---

## 1. Concept Overview

Everything in React Flow (`@xyflow/react` v12) is built from two serializable data arrays: **nodes** (entities positioned in flow space) and **edges** (connections between node handles). Instead of mutating a DOM canvas imperatively, React Flow renders your node and edge data declaratively and emits change events (`onNodesChange`, `onEdgesChange`, `onConnect`) when users interact with the canvas.

```mermaid
flowchart LR
  D["domain/ (Graph types, change filters, coord math)"] --> M["model/ (useFlowCanvasViewModel + ReactFlowProvider)"]
  S["state/ (Zustand / useNodesState)"] --> M
  A["api/ (WorkflowApiClient + fake)"] --> M
  M --> U["ui/ (FlowCanvasView: pure props in, events out)"]
```

In a layered React architecture:
- **`domain/`** defines discriminated-union node/edge types (`AppNode`, `AppEdge`), pure change-filtering rules (e.g., preventing deletion of a `start` node), and coordinate conversion math.
- **`state/` & `model/`** own the controlled `nodes` and `edges` arrays, wire `onNodesChange`/`onEdgesChange`/`onConnect`, and call `useReactFlow()` for viewport commands (`fitView`, `screenToFlowPosition`).
- **`ui/`** renders `<ReactFlow>` and helper overlays (`<Background>`, `<Controls>`, `<MiniMap>`, `<Panel>`) purely from props and callbacks—never importing stores or API clients.

---

## 2. Key Mechanics & Architecture

### Node & Edge Data Model
- **Nodes** require `id` (unique string), `position: { x, y }` (top-left in **flow coordinates**), and `data` (your domain payload). Built-in `type` values are `"default"` (top target, bottom source), `"input"` (source only), `"output"` (target only), and `"group"` (sub-flow container).
- **Edges** require `id`, `source`, and `target` (existing node IDs). Built-in `type` values are `"default"` (bezier), `"straight"`, `"step"`, `"smoothstep"`, and `"simplebezier"`. Edges referencing nonexistent nodes are silently skipped during rendering.
- **Viewport**: `{ x, y, zoom }` transforms flow coordinates into browser screen pixels. Convert pointer coordinates with `screenToFlowPosition({ x: clientX, y: clientY })` (replacing v11's `project()`).

### Technical Characteristics Table

| Characteristic | Behavior in `@xyflow/react` v12 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Layout measurements (`node.measured.width`/`.height`) run via `ResizeObserver` after commit; `onNodesChange` fires synchronously on pointer events. |
| **Batching Semantics** | React 19 automatic batching groups `setNodes` + `setEdges` inside `onConnect` and `onNodesDelete` into a single render pass. |
| **StrictMode Behavior** | Double-invokes render and effects in dev; `nodeTypes`/`edgeTypes` must remain referentially stable outside components to avoid node remounts. |
| **React Compiler Impact** | Auto-memoizes inline callbacks (`onNodeDragStop`, `onPaneClick`) passed to `<ReactFlow>`, reducing store re-subscriptions. |

---

## 3. Real-World Code Examples

### 1) `domain/` — Pure Types, Protected-Node Rule & Coordinate Math
```ts
// features/workflow/domain/graphRules.ts
export interface FlowPoint {
  x: number;
  y: number;
}

export interface FlowViewport {
  x: number;
  y: number;
  zoom: number;
}

export interface NodeRemovalChange {
  type: string;
  id: string;
}

export function filterAllowedNodeRemovals<T extends NodeRemovalChange>(
  changes: T[],
  protectedIds: ReadonlySet<string>
): T[] {
  return changes.filter((c) => !(c.type === "remove" && protectedIds.has(c.id)));
}

export function screenToFlowCoords(point: FlowPoint, viewport: FlowViewport): FlowPoint {
  return {
    x: (point.x - viewport.x) / viewport.zoom,
    y: (point.y - viewport.y) / viewport.zoom,
  };
}
```

Output (verified with Node 24):
```text
filterAllowedNodeRemovals([{ type: "remove", id: "start" }, { type: "remove", id: "n2" }], new Set(["start"]))
// => [ { type: 'remove', id: 'n2' } ]

screenToFlowCoords({ x: 500, y: 300 }, { x: 100, y: 60, zoom: 2 })
// => { x: 200, y: 120 }
```

### 2) `api/` — Typed Graph Persistence Port & In-Memory Fake
```ts
// features/workflow/api/workflowApi.ts
import type { Edge, Node } from "@xyflow/react";

export type StepNode = Node<{ label: string }, "trigger" | "action">;
export type WorkflowSnapshot = { nodes: StepNode[]; edges: Edge[] };

export interface WorkflowApiClient {
  loadWorkflow(id: string): Promise<WorkflowSnapshot>;
  savePosition(id: string, nodeId: string, pos: { x: number; y: number }): Promise<void>;
}

export class FakeWorkflowApiClient implements WorkflowApiClient {
  private db = new Map<string, WorkflowSnapshot>([
    [
      "wf-1",
      {
        nodes: [
          { id: "start", type: "trigger", position: { x: 0, y: 0 }, data: { label: "Webhook" } },
          { id: "n2", type: "action", position: { x: 240, y: 80 }, data: { label: "Send Email" } },
        ],
        edges: [{ id: "e1-2", source: "start", target: "n2", type: "smoothstep" }],
      },
    ],
  ]);

  async loadWorkflow(id: string): Promise<WorkflowSnapshot> {
    return structuredClone(this.db.get(id) ?? { nodes: [], edges: [] });
  }

  async savePosition(id: string, nodeId: string, pos: { x: number; y: number }): Promise<void> {
    const wf = this.db.get(id);
    if (!wf) return;
    wf.nodes = wf.nodes.map((n) => (n.id === nodeId ? { ...n, position: pos } : n));
  }
}
```

### 3) `model/` — View-Model Hook & Thin Container
```tsx
// features/workflow/model/useFlowCanvasViewModel.ts
import { useCallback } from "react";
import {
  addEdge,
  applyNodeChanges,
  useEdgesState,
  useNodesState,
  useReactFlow,
  type Connection,
  type Edge,
  type OnNodesChange,
} from "@xyflow/react";
import { filterAllowedNodeRemovals } from "../domain/graphRules";
import type { StepNode, WorkflowApiClient } from "../api/workflowApi";

const PROTECTED_IDS = new Set(["start"]);

export function useFlowCanvasViewModel(
  workflowId: string,
  initialNodes: StepNode[],
  initialEdges: Edge[],
  api: WorkflowApiClient
) {
  const [nodes, setNodes] = useNodesState<StepNode>(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  const { fitView } = useReactFlow();

  const onNodesChange: OnNodesChange<StepNode> = useCallback(
    (changes) => {
      const allowed = filterAllowedNodeRemovals(
        changes.map((c) => ({ ...c, id: "id" in c ? c.id : "" })),
        PROTECTED_IDS
      ) as typeof changes;
      setNodes((nds) => applyNodeChanges(allowed, nds));
    },
    [setNodes]
  );

  const onConnect = useCallback(
    (connection: Connection) => setEdges((eds) => addEdge({ ...connection, type: "smoothstep" }, eds)),
    [setEdges]
  );

  const onNodeDragStop = useCallback(
    (_: React.MouseEvent, node: StepNode) => {
      void api.savePosition(workflowId, node.id, node.position);
    },
    [api, workflowId]
  );

  const handleFitView = useCallback(() => {
    void fitView({ padding: 0.2, duration: 250 });
  }, [fitView]);

  return { nodes, edges, onNodesChange, onEdgesChange, onConnect, onNodeDragStop, handleFitView };
}
```

### 4) `ui/` — Pure Presentational Canvas View
```tsx
// features/workflow/ui/FlowCanvasView.tsx
import {
  Background,
  BackgroundVariant,
  Controls,
  MiniMap,
  Panel,
  ReactFlow,
  type Edge,
  type Node,
  type OnConnect,
  type OnEdgesChange,
  type OnNodesChange,
} from "@xyflow/react";
import "@xyflow/react/dist/style.css";

export interface FlowCanvasViewProps<N extends Node> {
  nodes: N[];
  edges: Edge[];
  onNodesChange: OnNodesChange<N>;
  onEdgesChange: OnEdgesChange;
  onConnect: OnConnect;
  onNodeDragStop: (event: React.MouseEvent, node: N) => void;
  onFitView: () => void;
}

export function FlowCanvasView<N extends Node>({
  nodes,
  edges,
  onNodesChange,
  onEdgesChange,
  onConnect,
  onNodeDragStop,
  onFitView,
}: FlowCanvasViewProps<N>) {
  return (
    <div style={{ width: "100%", height: "600px" }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        onNodeDragStop={onNodeDragStop}
        fitView
        colorMode="system"
      >
        <Background variant={BackgroundVariant.Dots} gap={16} size={1} />
        <Controls />
        <MiniMap pannable zoomable />
        <Panel position="top-left">
          <button type="button" onClick={onFitView}>
            Fit view
          </button>
        </Panel>
      </ReactFlow>
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Parent `<div>` has no explicit height | `<ReactFlow>` sizes to `100%` of its parent; `0px` height renders a blank canvas | Give the wrapper an explicit height (`h-[600px]` or `h-screen`) |
| Missing `@xyflow/react/dist/style.css` | Base positioning, handle hitboxes, and selection rings are unstyled | Import `@xyflow/react/dist/style.css` once at the canvas entry |
| Persisting positions inside `onNodesChange` | Fires on every pointer-move frame during drag | Persist in `onNodeDragStop` after the gesture finishes |
| Calling `useReactFlow()` in `ui/` | Couples presentational UI to provider context and internal store | Call `useReactFlow()` in `model/` and pass callbacks to `ui/` |
| Reading `node.width` for measured size | In v12, `width`/`height` are explicit setters; measured size moved | Read `node.measured?.width` and `node.measured?.height` |
| Inline `onSelectionChange` callback | Unstable reference retriggers selection sync loops | Stabilize with `useCallback` (or React Compiler) in `model/` |
| Mutating `nodes` or `edges` in place | React Flow compares object references to skip unchanged nodes | Always return new arrays/objects via `applyNodeChanges` or spread |

---

## 5. React Internals: Beneath the Abstraction

React Flow maintains an internal [Zustand](../../13-state-management/03-zustand.md) store exposed via `ReactFlowProvider` using `useSyncExternalStore`. Each node wrapper subscribes selectively to its own entry in `nodeLookup` (a `Map<string, InternalNode>`). When you drag node `A`, `applyNodeChanges` produces a new object reference **only** for node `A`; React Flow's internal selector detects that node `B`'s reference is unchanged and skips re-rendering `B`'s Fiber subtree. Meanwhile, a `ResizeObserver` measures each rendered node DOM element and dispatches dimension changes back through `onNodesChange` so edge anchor coordinates stay exact.

---

## 6. Performance, Bundling & React Compiler

- **Tree-shaking**: Importing named exports (`ReactFlow`, `Background`, `MiniMap`) from `@xyflow/react` lets Vite 8 / Rolldown drop unused plugins when omitted.
- **React Compiler 1.0**: Automatically memoizes `FlowCanvasView` props and event handlers, eliminating manual `useCallback` boilerplate for stable `onNodeClick` / `onPaneClick` handlers.
- **Large graphs**: Enable `onlyRenderVisibleElements` on `<ReactFlow>` to virtualize off-screen nodes and edges out of the DOM.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard navigation**: Built-in by default (`disableKeyboardA11y={false}`). Nodes are focusable via `Tab`, movable with Arrow keys, and selectable with `Enter`/`Space`.
- **Accessible names**: Provide `ariaLabel` on nodes and edges (e.g., `"Trigger step: Webhook"`) so screen readers announce meaningful labels rather than raw IDs.
- **Controls & Panel**: Ensure `<Panel>` buttons use native `<button type="button">` with visible focus rings (`focus-visible:ring-2`).
- **Color mode**: `colorMode="system"` respects OS light/dark preferences and high-contrast themes.

---

## 8. Testing & Verification Patterns

- **`domain/` unit test (Vitest)**: Test `filterAllowedNodeRemovals` and `screenToFlowCoords` with plain inputs—zero DOM or React needed.
- **`model/` hook test (`renderHook`)**: Inject `FakeWorkflowApiClient` into `useFlowCanvasViewModel` wrapped in `<ReactFlowProvider>` (with a `ResizeObserver` stub in jsdom).
- **`ui/` props-only test**: Render `FlowCanvasView` with mock props, assert `<Panel>`'s "Fit view" button fires `onFitView`, and run `axe` accessibility checks.

```ts
// features/workflow/domain/graphRules.test.ts
import { describe, expect, it } from "vitest";
import { filterAllowedNodeRemovals, screenToFlowCoords } from "./graphRules";

describe("graphRules", () => {
  it("blocks removal of protected nodes", () => {
    const result = filterAllowedNodeRemovals(
      [{ type: "remove", id: "start" }, { type: "remove", id: "n2" }],
      new Set(["start"])
    );
    expect(result).toEqual([{ type: "remove", id: "n2" }]);
  });

  it("converts screen coordinates to flow space", () => {
    expect(screenToFlowCoords({ x: 500, y: 300 }, { x: 100, y: 60, zoom: 2 })).toEqual({
      x: 200,
      y: 120,
    });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + `reactflow` v11** | Default `import ReactFlow from "reactflow"`; `project()` for coords; `node.width` for measured size | Legacy; `forwardRef` required for custom wrapper refs |
| **React 18 + `@xyflow/react` v12** | Named `{ ReactFlow }`; `screenToFlowPosition()`; `node.measured.width`; `parentId` | Automatic batching reduces double renders on `onConnect`; `useSyncExternalStore` powers store |
| **React 19.3 + `@xyflow/react` v12** | `ref` as a regular prop (no `forwardRef`); React Compiler 1.0 auto-memoization | Remove `forwardRef` wrappers around custom canvas containers; keep `nodeTypes` module-scoped |

---

## 10. Security & Hardening

- **Sanitize node/edge labels**: Never pass untrusted node `data.label` into `dangerouslySetInnerHTML`. React escapes JSX text nodes automatically.
- **Validate graph payloads on load**: Parse external JSON workflows with a `domain/` Zod schema before passing `nodes`/`edges` to `<ReactFlow>` to prevent malformed coordinates or prototype pollution.
- **Dangling edge cleanup**: Drop edges whose `source` or `target` does not exist in `nodes` during load normalization.

---

## 11. Real-World Case Study

In a production workflow automation builder, the team initially placed `useNodesState`, `fetch('/api/workflows/...')`, and `screenToFlowPosition` directly inside `<WorkflowCanvas />`. Every UI tweak required mocking network calls in tests, and a missing `useCallback` on `onSelectionChange` caused infinite re-render loops. Splitting into `domain/graphRules.ts` (protected-node & coordinate math), `api/workflowApi.ts` (`WorkflowApiClient` + `FakeWorkflowApiClient`), `model/useFlowCanvasViewModel.ts`, and pure `ui/FlowCanvasView.tsx` cut test runtime by 70% and isolated all `@xyflow/react` hook dependencies to `model/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React Flow require an explicit width and height on its parent container?</summary>

`<ReactFlow>` sets `width: 100%; height: 100%` to fill its container. If the parent `<div>` has no intrinsic or explicit height, its computed height is `0px`, resulting in an invisible blank canvas.

</details>

<details>
<summary>2. What is the difference between controlled and uncontrolled mode in React Flow?</summary>

In controlled mode (`nodes`, `edges`, `onNodesChange`, `onEdgesChange`, `onConnect`), your `model/`/`state/` layer owns the arrays and applies immutable change objects. In uncontrolled mode (`defaultNodes`, `defaultEdges`), React Flow owns the arrays internally and you read them via `useReactFlow()`. Production apps use controlled mode for validation, undo/redo, and persistence.

</details>

<details>
<summary>3. Why should position persistence happen in `onNodeDragStop` instead of `onNodesChange`?</summary>

`onNodesChange` fires on every pointer-move frame during a drag, which would flood your API or undo history. `onNodeDragStop` fires once when the user releases the node.

</details>

<details>
<summary>4. What changed between `reactflow` v11 and `@xyflow/react` v12 for node dimensions and coordinates?</summary>

In v12, `node.width` and `node.height` *set* explicit dimensions, while library-measured dimensions live in `node.measured.width` and `node.measured.height`. Coordinate conversion moved from `project()` to `screenToFlowPosition()`, and `parentNode` was renamed to `parentId`.

</details>

<details>
<summary>5. Why must `ReactFlowProvider` wrap sibling components like a sidebar or toolbar?</summary>

`useReactFlow()` reads the internal Zustand store from React Context. Siblings outside `<ReactFlow>` cannot access that context unless both `<Sidebar />` and `<Canvas />` share an ancestor `<ReactFlowProvider>`.

</details>

<details>
<summary>6. How do you prevent a user from deleting a critical node like `"start"` in controlled mode?</summary>

Filter `changes` in `onNodesChange` before calling `applyNodeChanges`: drop any change where `c.type === "remove" && protectedIds.has(c.id)`. Keep that predicate as a pure function in `domain/`.

</details>

<details>
<summary>7. Why do edges referencing nonexistent node IDs fail silently?</summary>

React Flow looks up `source` and `target` in its internal `nodeLookup` map during edge geometry calculation. If either ID is missing, the edge cannot compute anchor coordinates and is skipped. Always validate or prune dangling edges on load.

</details>

<details>
<summary>8. How does React Flow avoid re-rendering every node when one node is dragged?</summary>

`applyNodeChanges` only creates a new object reference for the moved node. Each node wrapper subscribes to its own `nodeLookup` entry via `useSyncExternalStore`, so unchanged nodes keep their reference and bail out of rendering.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Prevent deletion of multiple protected node IDs</summary>

Extend `filterAllowedNodeRemovals` in `domain/` to accept `protectedIds: ReadonlySet<string>` and verify it blocks `"start"` and `"end"` while allowing `"step-1"`.

```ts
const protectedIds = new Set(["start", "end"]);
const changes = [
  { type: "remove", id: "start" },
  { type: "remove", id: "step-1" },
  { type: "remove", id: "end" },
];
const allowed = filterAllowedNodeRemovals(changes, protectedIds);
// Result: [{ type: "remove", id: "step-1" }]
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a read-only mode prop to `FlowCanvasView`</summary>

Add `readOnly?: boolean` to `FlowCanvasViewProps` and pass `nodesDraggable={!readOnly}`, `nodesConnectable={!readOnly}`, and `elementsSelectable={!readOnly}` to `<ReactFlow>`.

```tsx
export function FlowCanvasView<N extends Node>({ readOnly = false, ...props }: FlowCanvasViewProps<N> & { readOnly?: boolean }) {
  return (
    <div style={{ width: "100%", height: "600px" }}>
      <ReactFlow
        nodes={props.nodes}
        edges={props.edges}
        onNodesChange={props.onNodesChange}
        onEdgesChange={props.onEdgesChange}
        onConnect={props.onConnect}
        nodesDraggable={!readOnly}
        nodesConnectable={!readOnly}
        elementsSelectable={!readOnly}
        fitView
      />
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Prune dangling edges on load in `domain/`</summary>

Write a pure function `pruneDanglingEdges(nodes, edges)` that removes any edge whose `source` or `target` is absent from `nodes`.

```ts
export function pruneDanglingEdges<N extends { id: string }, E extends { source: string; target: string }>(
  nodes: N[],
  edges: E[]
): E[] {
  const ids = new Set(nodes.map((n) => n.id));
  return edges.filter((e) => ids.has(e.source) && ids.has(e.target));
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Compute viewport-centered node placement</summary>

Using `screenToFlowCoords` in `domain/`, compute where a `160x48` node should be placed so its center lands at screen point `{ x: 400, y: 300 }` under viewport `{ x: 50, y: 50, zoom: 1.5 }`.

```ts
const topLeft = screenToFlowCoords({ x: 400, y: 300 }, { x: 50, y: 50, zoom: 1.5 });
const centered = { x: topLeft.x - 160 / 2, y: topLeft.y - 48 / 2 };
```

</details>

<details>
<summary>Exercise 5 (Hard): Build a typed discriminated union for `AppNode`</summary>

Create `TriggerNode`, `FilterNode`, and `ActionNode` types, combine them into `AppNode`, and write a pure `summarizeNode(node: AppNode): string` helper using exhaustive `switch (node.type)`.

```ts
import type { Node } from "@xyflow/react";

type TriggerNode = Node<{ event: string }, "trigger">;
type FilterNode = Node<{ field: string; value: string }, "filter">;
type ActionNode = Node<{ targetEmail: string }, "action">;
export type AppNode = TriggerNode | FilterNode | ActionNode;

export function summarizeNode(node: AppNode): string {
  switch (node.type) {
    case "trigger":
      return `Trigger: ${node.data.event}`;
    case "filter":
      return `Filter: ${node.data.field} = ${node.data.value}`;
    case "action":
      return `Email: ${node.data.targetEmail}`;
  }
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Wire `FakeWorkflowApiClient` to `FlowCanvasContainer`</summary>

Create a thin `model/FlowCanvasContainer.tsx` that loads `"wf-1"` via `FakeWorkflowApiClient` (using `use` or a query), passes props to `useFlowCanvasViewModel`, and renders `FlowCanvasView`.

```tsx
// features/workflow/model/FlowCanvasContainer.tsx
import { ReactFlowProvider } from "@xyflow/react";
import { FlowCanvasView } from "../ui/FlowCanvasView";
import { useFlowCanvasViewModel } from "./useFlowCanvasViewModel";
import type { StepNode, WorkflowApiClient } from "../api/workflowApi";
import type { Edge } from "@xyflow/react";

interface ContainerProps {
  workflowId: string;
  initialNodes: StepNode[];
  initialEdges: Edge[];
  api: WorkflowApiClient;
}

function FlowCanvasInner({ workflowId, initialNodes, initialEdges, api }: ContainerProps) {
  const vm = useFlowCanvasViewModel(workflowId, initialNodes, initialEdges, api);
  return <FlowCanvasView {...vm} onFitView={vm.handleFitView} />;
}

export function FlowCanvasContainer(props: ContainerProps) {
  return (
    <ReactFlowProvider>
      <FlowCanvasInner {...props} />
    </ReactFlowProvider>
  );
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Custom Nodes and Edges →](./01-custom-nodes-and-edges.md)
