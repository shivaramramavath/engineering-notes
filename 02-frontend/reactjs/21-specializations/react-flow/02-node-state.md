# Node State

- **Topic**: `react-flow`
- **React version**: React 19+
- **Tested with**: React 19.3, `@xyflow/react` v12, Zustand 5.1, TanStack Query 5.108, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 memoizes `ui/` views; Zustand v5 requires `useShallow` from `zustand/react/shallow` whenever a selector returns a new object or array reference.

---

## 1. Concept Overview

A node-based editor manages multiple categories of state: the **graph document** (`nodes`, `edges`, domain `data`), **transient UI state** (`selected`, `dragging`, `measured`, open inspector panels), **server state** (saved workflow snapshots), and **undo/redo history**. Separating these cleanly prevents stale closures, noisy autosaves, and sluggish drags.

```mermaid
flowchart LR
  D["domain/ (stripTransientFields, executionOrder, history)"] --> S["state/ (Zustand v5 working-copy store)"]
  A["api/ (WorkflowSnapshotApi + queryOptions)"] --> M["model/ (useNodesData, useNodeConnections, InspectorVM)"]
  S --> M
  M --> U["ui/ (AddNodeView, InspectorView: pure props)"]
```

In our layered architecture:
- **`domain/`** holds pure graph algorithms (`executionOrder` topological sort), transient-field stripping (`stripTransientFields`), and capped undo/redo snapshot transitions.
- **`state/`** holds the client working copy in a [Zustand](../../13-state-management/03-zustand.md) v5 store (`applyNodeChanges`, `applyEdgeChanges`, `addEdge`) so toolbars, inspectors, and the canvas stay in sync without prop drilling.
- **`api/`** owns persistence (`WorkflowSnapshotApi`) and TanStack Query `queryOptions` for loading/saving saved versions.
- **`model/`** composes narrow subscriptions (`useNodesData`, `useNodeConnections`, `useFlowStore` with `useShallow`) and passes plain values + callbacks to `ui/`.
- **`ui/`** renders node summaries and inspector forms purely from props.

---

## 2. Key Mechanics & Architecture

### Immutable Updates & Narrow Subscriptions
- **Reference equality**: React Flow detects updates by object reference. Mutating `node.data.label = "New"` in place does nothing. Always create new arrays/objects via `applyNodeChanges`, `updateNodeData`, or spread syntax.
- **Avoid `useNodes()` inside nodes**: `useNodes()` subscribes to *every* drag tick of *every* node. Inside custom nodes, use `useNodesData(ids)` and `useNodeConnections({ handleType: "target" })` to subscribe only to connected upstream data.
- **Store IDs, not node copies**: For an inspector panel, store `selectedNodeId: string | null` and derive the current node from `nodes.find((n) => n.id === selectedNodeId)` so edits never read a stale snapshot.
- **Delete with `deleteElements`**: Prefer `deleteElements({ nodes: [{ id }] })` over manually filtering `nodes`, because `deleteElements` also removes connected edges and triggers `onNodesDelete` / `onEdgesDelete`.

### Technical Characteristics Table

| Characteristic | Behavior in `@xyflow/react` v12 + Zustand 5.1 |
| :--- | :--- |
| **Execution Phase** | `applyNodeChanges` / `applyEdgeChanges` run synchronously inside `onNodesChange` / `onEdgesChange` handlers. |
| **Batching Semantics** | Zustand v5 uses `useSyncExternalStore` natively; multiple `set()` calls in one React 19 event batch into one commit. |
| **StrictMode Behavior** | Store initialization is outside React render, so StrictMode double-renders do not duplicate nodes or corrupt history. |
| **React Compiler Impact** | Auto-memoizes `InspectorView` and `AddNodeView` props; Zustand selectors returning objects still require `useShallow`. |

---

## 3. Real-World Code Examples

### 1) `domain/` — Topological Execution Order, Persistence Stripping & Undo History
```ts
// features/workflow/domain/graphState.ts
export interface BaseNode {
  id: string;
  type: string;
  position: { x: number; y: number };
  selected?: boolean;
  dragging?: boolean;
  measured?: { width: number; height: number };
  data: Record<string, unknown>;
}

export interface BaseEdge {
  id: string;
  source: string;
  target: string;
}

export function executionOrder<N extends BaseNode, E extends BaseEdge>(nodes: N[], edges: E[]): N[] {
  const incoming = new Map(nodes.map((n) => [n.id, 0]));
  for (const e of edges) {
    if (incoming.has(e.target)) incoming.set(e.target, (incoming.get(e.target) ?? 0) + 1);
  }
  const queue = nodes.filter((n) => incoming.get(n.id) === 0);
  const nodeMap = new Map(nodes.map((n) => [n.id, n]));
  const order: N[] = [];

  while (queue.length > 0) {
    const node = queue.shift()!;
    order.push(node);
    for (const e of edges) {
      if (e.source === node.id && incoming.has(e.target)) {
        const next = (incoming.get(e.target) ?? 0) - 1;
        incoming.set(e.target, next);
        if (next === 0) {
          const target = nodeMap.get(e.target);
          if (target) queue.push(target);
        }
      }
    }
  }
  return order; // if order.length < nodes.length, graph contains a cycle
}

export function stripTransientFields<N extends BaseNode>(nodes: N[]) {
  return nodes.map(({ selected: _s, dragging: _d, measured: _m, ...persisted }) => persisted);
}
```

Output (verified with Node 24):
```text
executionOrder(sampleNodes, sampleEdges).map((n) => n.id)
// => [ 'n1', 'n2', 'n3' ]

stripTransientFields([{ id: 'n1', type: 'trigger', position: { x: 0, y: 0 }, dragging: true, measured: { width: 160, height: 48 }, data: { label: 'Webhook' } }])
// => [ { id: 'n1', type: 'trigger', position: { x: 0, y: 0 }, data: { label: 'Webhook' } } ]
```

### 2) `state/` — Zustand v5 Working-Copy Store
```ts
// features/workflow/state/useFlowStore.ts
import { create } from "zustand";
import {
  addEdge,
  applyEdgeChanges,
  applyNodeChanges,
  type Connection,
  type Edge,
  type EdgeChange,
  type Node,
  type NodeChange,
} from "@xyflow/react";

export type AppNode = Node<{ label: string; value?: number }, "number" | "add">;

interface FlowStoreState {
  nodes: AppNode[];
  edges: Edge[];
  selectedNodeId: string | null;
  onNodesChange: (changes: NodeChange<AppNode>[]) => void;
  onEdgesChange: (changes: EdgeChange<Edge>[]) => void;
  onConnect: (connection: Connection) => void;
  selectNode: (id: string | null) => void;
  updateNodeData: (id: string, patch: Partial<AppNode["data"]>) => void;
}

export const useFlowStore = create<FlowStoreState>()((set, get) => ({
  nodes: [],
  edges: [],
  selectedNodeId: null,
  onNodesChange: (changes) => set({ nodes: applyNodeChanges(changes, get().nodes) }),
  onEdgesChange: (changes) => set({ edges: applyEdgeChanges(changes, get().edges) }),
  onConnect: (connection) => set({ edges: addEdge(connection, get().edges) }),
  selectNode: (id) => set({ selectedNodeId: id }),
  updateNodeData: (id, patch) =>
    set({
      nodes: get().nodes.map((n) => (n.id === id ? { ...n, data: { ...n.data, ...patch } } : n)),
    }),
}));
```

### 3) `model/` — Narrow Upstream Data Subscription & Inspector Selector
```tsx
// features/workflow/model/AddNodeContainer.tsx
import { useNodeConnections, useNodesData, type NodeProps } from "@xyflow/react";
import { useShallow } from "zustand/react/shallow";
import { useFlowStore, type AppNode } from "../state/useFlowStore";
import { AddNodeView } from "../ui/AddNodeView";
import { InspectorView } from "../ui/InspectorView";

export function AddNodeContainer({ id }: NodeProps<AppNode>) {
  const connections = useNodeConnections({ handleType: "target" });
  const upstream = useNodesData<AppNode>(connections.map((c) => c.source));
  const total = upstream.reduce((sum, n) => sum + (n?.data.value ?? 0), 0);

  return <AddNodeView total={total} />;
}

export function InspectorContainer() {
  const { selectedNode, updateNodeData } = useFlowStore(
    useShallow((s) => ({
      selectedNode: s.nodes.find((n) => n.id === s.selectedNodeId) ?? null,
      updateNodeData: s.updateNodeData,
    }))
  );

  if (!selectedNode) return <InspectorView node={null} onLabelChange={() => {}} />;

  return (
    <InspectorView
      node={{ id: selectedNode.id, label: selectedNode.data.label }}
      onLabelChange={(label) => updateNodeData(selectedNode.id, { label })}
    />
  );
}
```

### 4) `ui/` — Pure Presentational Views
```tsx
// features/workflow/ui/AddNodeView.tsx
import { Handle, Position } from "@xyflow/react";

export function AddNodeView({ total }: { total: number }) {
  return (
    <div className="rounded border bg-white p-3">
      <Handle type="target" position={Position.Left} />
      <p className="text-sm font-medium">Sum: {total}</p>
      <Handle type="source" position={Position.Right} />
    </div>
  );
}
```

```tsx
// features/workflow/ui/InspectorView.tsx
export interface InspectorViewProps {
  node: { id: string; label: string } | null;
  onLabelChange: (label: string) => void;
}

export function InspectorView({ node, onLabelChange }: InspectorViewProps) {
  if (!node) return <aside className="p-4 text-sm text-slate-500">Select a node to inspect.</aside>;

  return (
    <aside className="space-y-2 border-l p-4">
      <h2 className="text-sm font-semibold">Node {node.id}</h2>
      <label className="block text-xs">
        Label
        <input
          className="mt-1 w-full rounded border px-2 py-1 text-sm"
          value={node.label}
          onChange={(e) => onLabelChange(e.target.value)}
        />
      </label>
    </aside>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mutating `node.data.label` in place | React Flow compares references; mutations skip re-render | Use `updateNodeData(id, patch)` or immutable `.map()` |
| Calling `useNodes()` inside every node | Subscribes every node to every drag frame across the canvas | Use `useNodesData(ids)` and `useNodeConnections` in `model/` |
| Copying TanStack Query data into Zustand without working-copy rules | Creates two sources of truth that drift on refetch | Treat query cache as saved server state and Zustand as local draft |
| Returning `{ a, b }` from Zustand v5 selector without `useShallow` | New object reference each snapshot triggers infinite re-render | Wrap object/array selectors with `useShallow` |
| Saving `selected`, `dragging`, `measured` to DB | Bloats diffs and triggers false dirty-state warnings | Run `stripTransientFields(nodes)` in `domain/` before saving |
| Recording undo snapshots on every `onNodesChange` | One drag fills the undo stack with 100+ micro-steps | Commit snapshots only on `onNodeDragStop`, `onConnect`, and `onNodesDelete` |
| Removing nodes with `setNodes` filter only | Leaves dangling edges pointing at deleted node IDs | Use `deleteElements({ nodes: [{ id }] })` |

---

## 5. React Internals: Beneath the Abstraction

Both Zustand v5 (`useFlowStore`) and React Flow's internal store are built on `useSyncExternalStore`. When `useNodesData(sourceIds)` runs inside `AddNodeContainer`, React Flow registers a selector that compares only the `data` fields of those specific `sourceIds`. Meanwhile, `useFlowStore(useShallow(...))` performs a shallow equality check on the returned `{ selectedNode, updateNodeData }` object before scheduling a Fiber update. This guarantees that dragging an unrelated node `C` never schedules work on `AddNodeContainer` or `InspectorContainer`.

---

## 6. Performance, Bundling & React Compiler

- **Zustand v5 + `useShallow`**: Always pair multi-field selectors with `useShallow` to prevent React 19 `useSyncExternalStore` infinite loop warnings.
- **Undo history cap**: Cap `past` at ~50 snapshots; because immutable updates share unchanged node/edge references structurally, 50 snapshots consume minimal memory.
- **Debounced autosave**: Trigger persistence on `onNodeDragStop` and debounced `data` edits rather than on every `onNodesChange` tick.

---

## 7. Accessibility (a11y) & Usability

- **Inspector as a keyboard fallback**: An inspector panel (`InspectorView`) lets keyboard and screen-reader users inspect and edit node configuration with standard `<label>` and `<input>` controls.
- **Undo/Redo buttons + shortcuts**: Expose visible Undo/Redo buttons alongside `Ctrl/Cmd+Z` and `Shift+Z`, and announce state restoration in an `aria-live="polite"` region.
- **Unsaved changes guard**: Warn users before navigating away when the working copy differs from the last saved server snapshot.

---

## 8. Testing & Verification Patterns

- **`domain/` unit test**: Test `executionOrder` (linear + cycle detection) and `stripTransientFields` directly in Vitest.
- **`state/` store test**: Call `useFlowStore.getState().updateNodeData(...)` and assert immutable updates without rendering any React tree.
- **`ui/` props-only test**: Render `<InspectorView node={{ id: "n1", label: "Old" }} onLabelChange={vi.fn()} />` with zero Zustand or React Flow providers.

```ts
// features/workflow/state/useFlowStore.test.ts
import { beforeEach, describe, expect, it } from "vitest";
import { useFlowStore } from "./useFlowStore";

describe("useFlowStore", () => {
  beforeEach(() => {
    useFlowStore.setState({
      nodes: [{ id: "n1", type: "number", position: { x: 0, y: 0 }, data: { label: "Input", value: 5 } }],
      edges: [],
      selectedNodeId: "n1",
    });
  });

  it("updates node data immutably", () => {
    const before = useFlowStore.getState().nodes[0];
    useFlowStore.getState().updateNodeData("n1", { label: "Updated" });
    const after = useFlowStore.getState().nodes[0];
    expect(after).not.toBe(before);
    expect(after.data.label).toBe("Updated");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Zustand v3/v4** | Legacy context/subscription shims; `useHandleConnections` in early React Flow | Upgrade selectors to `useShallow` when moving to Zustand v5 |
| **React 18 + Zustand v5 + `@xyflow/react` v12** | Native `useSyncExternalStore`; `useNodesData` + `useNodeConnections` | Replace `useHandleConnections` with `useNodeConnections`; use `gcTime` in TanStack Query v5 |
| **React 19.3 + Zustand v5.1 + `@xyflow/react` v12** | Automatic batching across async saves + React Compiler 1.0 | Keep `useShallow` on object selectors; remove manual `useCallback` wrappers around store actions |

---

## 10. Security & Hardening

- **Validate loaded JSON with Zod**: Saved workflows loaded from an API or `localStorage` may be corrupted or from an older schema version. Parse with a `domain/` Zod v4 schema and migrate by `version` before calling `setNodes` / `setEdges`.
- **Never execute workflows in React components**: Compute `executionOrder` on the backend and re-validate graph topology server-side before running any side-effecting step ([security](../../19-production/05-security.md)).
- **Unique IDs**: Generate IDs with `crypto.randomUUID()` rather than sequential counters to avoid collisions across sessions.

---

## 11. Real-World Case Study

In a visual ETL builder, users could edit node SQL queries in a side inspector while dragging nodes on the canvas. Originally, the inspector stored a copy of the selected `Node` object in `useState`, which went stale whenever another node updated upstream schemas or the node was dragged. Switching to a Zustand v5 `useFlowStore` storing only `selectedNodeId`, deriving `selectedNode` via `useShallow`, and persisting via `stripTransientFields` on `onNodeDragStop` eliminated stale-save overwrites and kept drag frame times under 4ms on 250-node graphs.

---

## 12. Interview Q&A

<details>
<summary>1. Why should a workflow editor separate the saved graph document from transient UI state?</summary>

Saving `selected`, `dragging`, or `measured` fields pollutes database diffs, triggers false unsaved-change indicators, and couples backend execution schemas to browser layout state. Strip transient fields in `domain/` before persisting.

</details>

<details>
<summary>2. Why is `useNodes()` inside a custom node component an anti-pattern?</summary>

`useNodes()` subscribes the component to every change to *any* node in the graph, causing all custom nodes to re-render on every drag frame. Use `useNodesData(ids)` and `useNodeConnections` to subscribe only to connected upstream nodes.

</details>

<details>
<summary>3. Why does Zustand v5 require `useShallow` for object or array selectors?</summary>

Zustand v5 uses `useSyncExternalStore` with `Object.is` equality. A selector returning `{ selectedNode, updateNodeData }` creates a new object reference on every store update, triggering an infinite re-render loop unless wrapped in `useShallow`.

</details>

<details>
<summary>4. How should an inspector panel track the currently selected node?</summary>

Store only `selectedNodeId: string | null` (or read `nodes.find(n => n.selected)`), and derive the current node from the store. Storing a copy of the node object causes edits to overwrite newer positions or data.

</details>

<details>
<summary>5. Why should workflow execution run on graph data via topological sort rather than through React components?</summary>

React components only exist while mounted in a browser and tie execution to render cycles. A pure `domain/` topological sort (`executionOrder`) runs deterministically in unit tests, Node.js workers, and backend APIs.

</details>

<details>
<summary>6. What happens if you delete a node using `setNodes(nds => nds.filter(...))` instead of `deleteElements`?</summary>

Edges whose `source` or `target` referenced the deleted node remain in `edges` as dangling edges, and `onNodesDelete`/`onEdgesDelete` callbacks do not fire. `deleteElements` cleans up both nodes and connected edges atomically.

</details>

<details>
<summary>7. When should undo/redo history record a snapshot?</summary>

At gesture boundaries (`onNodeDragStop`, `onConnect`, `onNodesDelete`, or debounced inspector edits)—never on every `onNodesChange` tick, and excluding selection/viewport changes.

</details>

<details>
<summary>8. How do TanStack Query and Zustand work together in a node editor?</summary>

TanStack Query fetches and caches the saved server snapshot (`api/`), while Zustand (`state/`) holds the mutable local working copy during editing. On save, `stripTransientFields` prepares the payload for a TanStack Query mutation.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `stripTransientFields` test</summary>

Write a Vitest unit test verifying that `selected`, `dragging`, and `measured` are removed while `id`, `type`, `position`, and `data` are preserved.

```ts
expect(
  stripTransientFields([
    { id: "n1", type: "trigger", position: { x: 10, y: 20 }, selected: true, dragging: false, data: { label: "Start" } },
  ])
).toEqual([{ id: "n1", type: "trigger", position: { x: 10, y: 20 }, data: { label: "Start" } }]);
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a node-count selector to `useFlowStore`</summary>

Read `const nodeCount = useFlowStore((s) => s.nodes.length)` in a toolbar container—returning a primitive number so `useShallow` is not needed.

```ts
const nodeCount = useFlowStore((s) => s.nodes.length);
```

</details>

<details>
<summary>Exercise 3 (Medium): Implement a capped undo/redo history reducer in `domain/`</summary>

Create `commitSnapshot(history, nextGraph, max = 50)`, `undo(history)`, and `redo(history)` as pure functions.

```ts
export interface HistoryState<T> {
  past: T[];
  present: T;
  future: T[];
}

export function commitSnapshot<T>(history: HistoryState<T>, next: T, max = 50): HistoryState<T> {
  return {
    past: [...history.past, history.present].slice(-max),
    present: next,
    future: [],
  };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Detect cycles using `executionOrder`</summary>

Write `hasCycle(nodes, edges)` in `domain/` by checking `executionOrder(nodes, edges).length < nodes.length`.

```ts
export function hasCycle<N extends BaseNode, E extends BaseEdge>(nodes: N[], edges: E[]): boolean {
  return executionOrder(nodes, edges).length < nodes.length;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Validate loaded workflow JSON with Zod v4</summary>

Define a Zod schema in `domain/` for `{ version: z.literal(1), nodes: z.array(...), edges: z.array(...) }` and return a typed `Result` before hydrating `useFlowStore`.

```ts
import { z } from "zod";

export const GraphDocumentSchema = z.object({
  version: z.literal(1),
  nodes: z.array(
    z.object({
      id: z.string().min(1),
      type: z.string().min(1),
      position: z.object({ x: z.number(), y: z.number() }),
      data: z.record(z.string(), z.unknown()),
    })
  ),
  edges: z.array(z.object({ id: z.string().min(1), source: z.string().min(1), target: z.string().min(1) })),
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a reactive `MultiplyNodeContainer` using `useNodesData`</summary>

Subscribe to target connections with `useNodeConnections({ handleType: "target" })`, read upstream values with `useNodesData`, multiply them, and pass `product` to a pure `ui/` `MultiplyNodeView`.

```tsx
export function MultiplyNodeContainer() {
  const connections = useNodeConnections({ handleType: "target" });
  const upstream = useNodesData<AppNode>(connections.map((c) => c.source));
  const product = upstream.reduce((acc, n) => acc * (n?.data.value ?? 1), 1);
  return <AddNodeView total={product} />;
}
```

</details>

---

**Navigation:** [← Previous: 01 — Custom Nodes and Edges](./01-custom-nodes-and-edges.md) | [Module Index](./README.md) | [Next: 03 — Connection Validation →](./03-connection-validation.md)
