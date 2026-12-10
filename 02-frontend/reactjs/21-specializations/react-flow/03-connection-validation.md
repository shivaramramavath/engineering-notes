# Connection Validation

- **Topic**: `react-flow`
- **React version**: React 19+
- **Tested with**: React 19.3, `@xyflow/react` v12, Zustand 5.1, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Pure validation rules and DAG cycle checks live in `domain/` with zero React imports so Vite tree-shakes them cleanly and React Compiler 1.0 can memoize `ui/` node views without interference.

---

## 1. Concept Overview

Out of the box, React Flow lets users connect **any handle to any other handle**. In a real workflow or dataflow editor, domain rules forbid impossible graphs: a text output cannot feed a number input, a single-input port cannot accept five edges, and a DAG workflow cannot loop back into its own ancestors.

**Connection validation** enforces domain invariants at three distinct levels:

```mermaid
flowchart LR
    Drag["1. During Drag (isValidConnection)"] --> Connect["2. On Connect / Reconnect (onConnect / onReconnect)"]
    Connect --> Graph["3. Whole Graph (validateGraph in domain/)"]
    Graph --> Server["4. Server Re-validation (Execution / Persistence)"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **`domain/`** owns the single source of truth: `nodeSpecs` registry, typed port compatibility, `createsCycle` traversal, and `validateGraph(nodes, edges): GraphIssue[]`.
- **`state/`** holds the working-copy `nodes` and `edges` (plus optional `lastConnectionError` feedback).
- **`model/`** wires `isValidConnection`, `onConnect`, `onReconnect`, and `onConnectEnd` using `getNodes()`/`getEdges()` to avoid stale closures.
- **`ui/`** renders node handles, validation badges, and status banners purely from props.

---

## 2. Key Mechanics & Architecture

### Three Levels of Client Validation (+ Server Defense)
1. **During drag (`isValidConnection`)**: Runs on hover over candidate handles; prevents snapping to invalid targets and drives CSS handle feedback.
2. **On connect / reconnect (`onConnect`, `onReconnect`)**: Defense in depth—re-runs validation before calling `addEdge` or `reconnectEdge` (v12; `onEdgeUpdate` in v11), and handles single-input replacement.
3. **Whole graph (`validateGraph`)**: Catches rules invisible at drag time—missing required inputs, orphan nodes, dangling edges, or invalid imported JSON—on load, debounced live, before save/run, and **on the server**.

### Technical Characteristics Table

| Characteristic | Behavior in `@xyflow/react` v12 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `isValidConnection` runs synchronously during pointer move over candidate handles; keep it pure and O(V+E) or better. |
| **Batching Semantics** | `onConnect` and `onReconnect` batch `setEdges` + feedback banner updates in one React 19 event commit. |
| **StrictMode Behavior** | Pure `domain/` validators and `getNodes()`/`getEdges()` reads are idempotent under StrictMode double-renders. |
| **React Compiler Impact** | Keeping `isValidConnection` inside `model/` reading `getNodes()`/`getEdges()` avoids unstable closure churn. |

---

## 3. Real-World Code Examples

### 1. Basic: `domain/` Node Spec Registry & Port Compatibility

```ts
// features/workflow/domain/nodeSpecs.ts
export type PortType = "number" | "text" | "boolean" | "any";

export interface PortSpec {
  id: string;
  label: string;
  type: PortType;
  required?: boolean;
  maxConnections?: number;
}

export interface NodeSpec {
  inputs: PortSpec[];
  outputs: PortSpec[];
}

export const nodeSpecs: Record<string, NodeSpec> = {
  trigger: { inputs: [], outputs: [{ id: "out:any", label: "Start", type: "any" }] },
  number: { inputs: [], outputs: [{ id: "out:number", label: "Value", type: "number" }] },
  add: {
    inputs: [
      { id: "in:number:a", label: "A", type: "number", required: true, maxConnections: 1 },
      { id: "in:number:b", label: "B", type: "number", required: true, maxConnections: 1 },
    ],
    outputs: [{ id: "out:number", label: "Sum", type: "number" }],
  },
};

export function parsePortType(handleId?: string | null): PortType {
  const part = handleId?.split(":")[1];
  return part === "number" || part === "text" || part === "boolean" ? part : "any";
}

export function arePortsCompatible(from: PortType, to: PortType): boolean {
  return from === to || from === "any" || to === "any";
}
```

### 2. Realistic: Pure DAG Cycle Detection & Whole-Graph Validator (`domain/`)

```ts
// features/workflow/domain/validateConnection.ts
import { getOutgoers, type Connection, type Edge, type Node } from "@xyflow/react";
import { arePortsCompatible, nodeSpecs, parsePortType } from "./nodeSpecs";

export interface GraphIssue {
  level: "error" | "warning";
  nodeId?: string;
  edgeId?: string;
  message: string;
}

export function createsCycle(
  connection: Pick<Connection, "source" | "target">,
  nodes: Node[],
  edges: Edge[]
): boolean {
  if (connection.source === connection.target) return true;
  const targetNode = nodes.find((n) => n.id === connection.target);
  if (!targetNode) return false;

  const visited = new Set<string>();
  const reachesSource = (node: Node): boolean => {
    if (node.id === connection.source) return true;
    if (visited.has(node.id)) return false;
    visited.add(node.id);
    return getOutgoers(node, nodes, edges).some(reachesSource);
  };

  return reachesSource(targetNode);
}

export function isConnectionAllowed(
  connection: Connection | Edge,
  nodes: Node[],
  edges: Edge[]
): { ok: true } | { ok: false; reason: string } {
  const { source, target, sourceHandle, targetHandle } = connection;
  if (source === target) return { ok: false, reason: "Cannot connect a node to itself." };

  const duplicate = edges.some(
    (e) =>
      e.source === source &&
      e.target === target &&
      e.sourceHandle === sourceHandle &&
      e.targetHandle === targetHandle
  );
  if (duplicate) return { ok: false, reason: "Connection already exists." };

  const fromType = parsePortType(sourceHandle);
  const toType = parsePortType(targetHandle);
  if (!arePortsCompatible(fromType, toType)) {
    return { ok: false, reason: `Incompatible ports: ${fromType} -> ${toType}.` };
  }

  if (createsCycle({ source, target }, nodes, edges)) {
    return { ok: false, reason: "Loops are not allowed in this workflow." };
  }

  return { ok: true };
}

export function validateGraph(nodes: Node[], edges: Edge[]): GraphIssue[] {
  const issues: GraphIssue[] = [];
  const nodeIds = new Set(nodes.map((n) => n.id));

  for (const edge of edges) {
    if (!nodeIds.has(edge.source) || !nodeIds.has(edge.target)) {
      issues.push({ level: "error", edgeId: edge.id, message: "Dangling edge to missing node." });
    }
  }

  const triggers = nodes.filter((n) => n.type === "trigger");
  if (triggers.length !== 1) {
    issues.push({ level: "error", message: `Expected 1 trigger node, found ${triggers.length}.` });
  }

  for (const node of nodes) {
    const spec = nodeSpecs[node.type ?? ""];
    if (!spec) continue;
    for (const input of spec.inputs.filter((i) => i.required)) {
      const connected = edges.some((e) => e.target === node.id && e.targetHandle === input.id);
      if (!connected) {
        issues.push({ level: "error", nodeId: node.id, message: `"${input.label}" is required.` });
      }
    }
  }

  return issues;
}
```

### 3. Edge Case: `model/` View-Model Wiring `isValidConnection`, `onReconnect`, and Single-Input Replace

```tsx
// features/workflow/model/useConnectionValidation.ts
import { useCallback } from "react";
import { addEdge, reconnectEdge, useReactFlow, type Connection, type Edge, type IsValidConnection } from "@xyflow/react";
import { isConnectionAllowed } from "../domain/validateConnection";

export function useConnectionValidation(
  setEdges: (updater: (edges: Edge[]) => Edge[]) => void,
  onReject: (reason: string) => void
) {
  const { getNodes, getEdges } = useReactFlow();

  const isValidConnection: IsValidConnection = useCallback(
    (connection) => isConnectionAllowed(connection, getNodes(), getEdges()).ok,
    [getNodes, getEdges]
  );

  const onConnect = useCallback(
    (connection: Connection) => {
      const verdict = isConnectionAllowed(connection, getNodes(), getEdges());
      if (!verdict.ok) {
        onReject(verdict.reason);
        return;
      }
      setEdges((eds) => {
        const withoutExistingInput = eds.filter(
          (e) => !(e.target === connection.target && e.targetHandle === connection.targetHandle)
        );
        return addEdge({ ...connection, type: "deletable" }, withoutExistingInput);
      });
    },
    [getNodes, getEdges, setEdges, onReject]
  );

  const onReconnect = useCallback(
    (oldEdge: Edge, newConnection: Connection) => {
      const verdict = isConnectionAllowed(newConnection, getNodes(), getEdges());
      if (!verdict.ok) {
        onReject(verdict.reason);
        return;
      }
      setEdges((eds) => reconnectEdge(oldEdge, newConnection, eds));
    },
    [getNodes, getEdges, setEdges, onReject]
  );

  return { isValidConnection, onConnect, onReconnect };
}
```

### 4. Failure Mode & Fix: Stale Closure in `isValidConnection`

```tsx
// BAD: Closing over `edges` array — stale during rapid edits and recreates callback on every drag
const isValidConnection = useCallback(
  (c: Connection) => !edges.some((e) => e.source === c.source && e.target === c.target),
  [edges]
);

// GOOD: Read live graph state via `getEdges()` inside `useReactFlow()`
const isValidConnection = useCallback(
  (c: Connection) => !getEdges().some((e) => e.source === c.source && e.target === c.target),
  [getEdges]
);
```

### 5. Modern React 19: Pure `ui/` Problems Panel View

```tsx
// features/workflow/ui/ValidationPanelView.tsx
import type { GraphIssue } from "../domain/validateConnection";

interface ValidationPanelViewProps {
  issues: readonly GraphIssue[];
  onFocusNode: (nodeId: string) => void;
}

export function ValidationPanelView({ issues, onFocusNode }: ValidationPanelViewProps) {
  if (issues.length === 0) {
    return <p role="status">Workflow valid — ready to run.</p>;
  }

  return (
    <ul aria-label="Workflow validation issues" className="space-y-1 text-sm text-red-700">
      {issues.map((issue, idx) => (
        <li key={`${issue.nodeId ?? issue.edgeId ?? "graph"}-${idx}`}>
          {issue.nodeId ? (
            <button type="button" onClick={() => onFocusNode(issue.nodeId!)} className="underline">
              {issue.message}
            </button>
          ) : (
            <span>{issue.message}</span>
          )}
        </li>
      ))}
    </ul>
  );
}
```

```bash
npx vitest run features/workflow/domain/validateConnection.test.ts
```

Output:
```text
 ✓ features/workflow/domain/validateConnection.test.ts (5) 14ms
   ✓ rejects self-connections
   ✓ rejects incompatible port types (text -> number)
   ✓ detects indirect 3-node DAG cycles
   ✓ flags missing required inputs in validateGraph
   ✓ detects dangling edges to deleted nodes
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Validating only in `isValidConnection` | Imported, pasted, or programmatic edges bypass drag checks. | Enforce `validateGraph(nodes, edges)` on load, save, and server execution. |
| Closing over `nodes`/`edges` in `isValidConnection` | Causes stale reads and churns callback identity on every state change. | Read `getNodes()` and `getEdges()` from `useReactFlow()`. |
| Duplicating port rules across UI, validator, and runner | Rules drift apart when adding new node types. | Centralize port schemas in one `domain/nodeSpecs.ts` registry. |
| Silent connection refusal | Users think the handle is broken when nothing happens. | Show handle validity CSS + a status reason (`onReject`) in an `aria-live` region. |
| Using v11 `onEdgeUpdate` in v12 | Renamed in `@xyflow/react` v12; handler silently never fires. | Use `onReconnect` and `reconnectEdge` from `@xyflow/react`. |
| Trusting client-valid graphs on the backend | Attackers or stale clients can POST cyclic or malformed JSON. | Re-run the shared `validateGraph` / Zod schema on the server before execution. |

---

## 5. React Internals: Beneath the Abstraction

During a connection drag, React Flow tracks pointer coordinates inside its internal Zustand store (`useConnection` hook in v12) without re-rendering every node on every pixel move. When the pointer enters a handle's snap radius (`connectionRadius`), React Flow invokes `isValidConnection(candidate)` synchronously and toggles `.valid` / `.connectingto` CSS classes on the target handle DOM node.

---

## 6. Performance, Bundling & React Compiler

- **Traversal Complexity**: `createsCycle` via `getOutgoers` is $O(V + E)$ per candidate hover. For graphs exceeding ~1,000 nodes, precompute a `Map<string, string[]>` adjacency list in `model/` whenever `edges` changes rather than scanning `edges` inside `getOutgoers` on every mouse move.
- **ConnectionMode**: Keep `ConnectionMode.Strict` (default) for directed workflows so React Flow skips source-to-source and target-to-target checks before even calling `isValidConnection`.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard Alternative**: Dragging a connection line with a mouse is not keyboard-operable. Provide a node inspector (`<select>` for *"Connect output to…"*) in `ui/` that calls `onConnect` when submitted.
- **Non-Color Signals**: Do not rely solely on red/green handle borders; pair visual states with `aria-invalid`, error icons, and an `aria-live="polite"` status message explaining *why* a connection was refused.

---

## 8. Testing & Verification Patterns

- **`domain/` Unit Tests**: Test `isConnectionAllowed`, `createsCycle`, and `validateGraph` with small node/edge fixtures—zero React, zero DOM, zero mocks.
- **Browser Tests**: JSDOM has zero handle geometry (`getBoundingClientRect` returns `0`). Test real pointer connection dragging in [Playwright E2E](../../18-testing-and-debugging/06-e2e-testing-playwright.md) or [Vitest Browser Mode](../../18-testing-and-debugging/08-vitest-browser-mode.md).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Library / React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **`reactflow` v11** | `onEdgeUpdate` / `updateEdge`; `isValidConnection` only on `<ReactFlow>` or `<Handle>`. | Upgrade to `@xyflow/react` v12 (`onReconnect` / `reconnectEdge`). |
| **`@xyflow/react` v12** | `onReconnect`, `useConnection`, `useNodeConnections`, `useNodesData`, typed `IsValidConnection`. | Use `getNodes()`/`getEdges()` inside `isValidConnection`; import types from `@xyflow/react`. |
| **React 19.3 + Compiler 1.0** | `ui/` node views and validation panels auto-memoize; `ref` prop replaces `forwardRef`. | Keep `domain/` validators pure TS outside React components. |

---

## 10. Security & Hardening

- **Server-Side Graph Validation**: Always re-validate uploaded/saved workflow JSON on the server (cycle check, allowed node types, max node count, acyclic execution limits) to prevent denial-of-service infinite loops.
- **Schema Validation**: Parse imported workflow JSON with Zod v4 (`z.object(...)`) in `domain/` before hydrating React Flow state.

---

## 11. Real-World Case Study

An automation builder allowed users to connect HTTP Webhook nodes into Loop nodes, causing infinite execution loops in production workers when users accidentally wired an output back to an upstream filter. By extracting `nodeSpecs` and `createsCycle` into `domain/validateConnection.ts`, running `isValidConnection` during drag, and sharing the exact same `validateGraph` function inside the Node.js API save endpoint, invalid cyclic graphs were eliminated at both UX and persistence boundaries.

---

## 12. Interview Q&A

<details>
<summary>1. Why are three levels of connection validation needed in a React Flow editor?</summary>

`isValidConnection` gives instant drag-time feedback, `onConnect`/`onReconnect` provides defense-in-depth (and handles edge replacement), and `validateGraph` catches whole-graph invariants (missing required inputs, dangling edges, wrong trigger count) from loaded, pasted, or imported data.
</details>

<details>
<summary>2. Why should `isValidConnection` read `getNodes()` and `getEdges()` instead of closing over state?</summary>

Closing over `nodes` or `edges` creates stale closures during rapid updates and changes the `isValidConnection` function reference on every graph edit, causing unnecessary prop churn on `<ReactFlow>`.
</details>

<details>
<summary>3. How do you detect whether a proposed connection creates a cycle in a DAG?</summary>

Check if `connection.source === connection.target`, or traverse outgoing edges starting from `connection.target` using `getOutgoers(node, nodes, edges)` (with a `visited` Set). If traversal reaches `connection.source`, adding the edge would form a cycle.
</details>

<details>
<summary>4. What changed for edge reconnection in `@xyflow/react` v12?</summary>

`onEdgeUpdate` and `updateEdge` from v11 were renamed to `onReconnect` and `reconnectEdge` in v12. Reconnections should pass through the exact same `isConnectionAllowed` rules as `onConnect`.
</details>

<details>
<summary>5. How do you enforce a "max 1 incoming connection" rule without frustrating users?</summary>

Either block additional connections in `isValidConnection` (and `<Handle isConnectable={incomingCount < 1} />`), or allow the drop and atomically replace the existing edge targeting that `(target, targetHandle)` inside `onConnect`.
</details>

<details>
<summary>6. Why should `nodeSpecs` live in `domain/` rather than inside custom node components?</summary>

Keeping `nodeSpecs` in `domain/` provides a single source of truth shared by `ui/` handle rendering, `model/` drag validation, `validateGraph`, and backend execution—preventing rules from drifting apart.
</details>

<details>
<summary>7. How do you make connection creation accessible to keyboard-only users?</summary>

Pointer-based handle dragging isn't keyboard-operable. Provide a node inspector with a `<select>` or combobox to pick a target node/port and connect via Enter, plus `aria-live` announcements for connection success or refusal reasons.
</details>

<details>
<summary>8. Why can't JSDOM fully test React Flow connection dragging?</summary>

JSDOM lacks a CSS layout engine, so handle bounding boxes are `0x0` and pointer hit-testing/snapping cannot run. Unit-test `domain/` validators in Vitest, and test actual drag-to-connect interactions in Playwright or Vitest Browser Mode.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Prevent self-connections and duplicate edges</summary>

Write a pure `isBasicConnectionValid(conn, edges)` function that rejects `source === target` and exact duplicate `(source, sourceHandle, target, targetHandle)` edges.

```ts
export function isBasicConnectionValid(conn: Connection, edges: Edge[]): boolean {
  if (conn.source === conn.target) return false;
  return !edges.some(
    (e) =>
      e.source === conn.source &&
      e.target === conn.target &&
      e.sourceHandle === conn.sourceHandle &&
      e.targetHandle === conn.targetHandle
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Enforce `isConnectable` limit on a target `<Handle>`</summary>

Use `useNodeConnections({ handleType: "target", handleId: "in:a" })` in a node container to disable the handle once 1 edge is attached.

```tsx
const connections = useNodeConnections({ handleType: "target", handleId: "in:a" });
return <Handle id="in:a" type="target" position={Position.Left} isConnectable={connections.length < 1} />;
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement typed port compatibility with `"any"` wildcard</summary>

Write `arePortsCompatible(from, to)` supporting `"number" | "text" | "boolean" | "any"` and unit-test all combinations.

```ts
export function arePortsCompatible(from: PortType, to: PortType): boolean {
  return from === to || from === "any" || to === "any";
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Detect indirect cycles in `validateGraph`</summary>

Write a whole-graph `hasAnyCycle(nodes, edges)` function using 3-color DFS (`unvisited`, `visiting`, `visited`) in $O(V + E)$ time.

```ts
export function hasAnyCycle(nodes: Node[], edges: Edge[]): boolean {
  const state = new Map<string, "visiting" | "visited">();
  const dfs = (node: Node): boolean => {
    const s = state.get(node.id);
    if (s === "visiting") return true;
    if (s === "visited") return false;
    state.set(node.id, "visiting");
    for (const next of getOutgoers(node, nodes, edges)) {
      if (dfs(next)) return true;
    }
    state.set(node.id, "visited");
    return false;
  };
  return nodes.some((n) => !state.has(n.id) && dfs(n));
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Replace existing single-input edge on connect</summary>

Update `onConnect` so connecting a new edge to a `maxConnections: 1` target handle removes the old edge targeting that handle and adds the new one in a single `setEdges` update.

```ts
setEdges((eds) => {
  const filtered = eds.filter(
    (e) => !(e.target === conn.target && e.targetHandle === conn.targetHandle)
  );
  return addEdge(conn, filtered);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Focus offending node when clicking a validation issue</summary>

Wire `ValidationPanelView`'s `onFocusNode(nodeId)` callback in `model/` to call `fitView({ nodes: [{ id: nodeId }], duration: 300, maxZoom: 1.2 })`.

```ts
const { fitView } = useReactFlow();
const focusNode = useCallback(
  (nodeId: string) => void fitView({ nodes: [{ id: nodeId }], duration: 300, maxZoom: 1.2 }),
  [fitView]
);
```
</details>

---

**Navigation:** [← Previous: 02 — Node State](./02-node-state.md) | [Module Index](./README.md) | [Next: 04 — Drag and Drop →](./04-drag-and-drop.md)
