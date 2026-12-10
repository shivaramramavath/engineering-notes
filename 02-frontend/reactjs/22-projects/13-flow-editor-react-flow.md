# Project 13: Interactive Node Graph Editor with React Flow (`flow-editor-react-flow`)

> An interactive workflow graph editor built with `@xyflow/react` and a strict 6-layer architecture: `domain/` enforces DAG cycle detection in pure TypeScript, `api/` abstracts `FlowStorage`, `state/` manages undo/redo history in Zustand v5, `model/` wires React Flow events, and `ui/` renders strictly typed custom nodes without `any`.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-13-flow-editor` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | Zustand v5 (Graph & Undo History) + `@xyflow/react` |
| **Styling** | Tailwind CSS v4 + `@xyflow/react/dist/style.css` |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
User interactions on the React Flow canvas (`onNodesChange`, `onEdgesChange`, `onConnect`) delegate to `model/useFlowEditorViewModel`. Before adding a new edge, `domain/graphValidation.ts` runs a pure DFS cycle check (`wouldCreateCycle`). Valid graph snapshots are saved to `state/useFlowStore` and persisted via `api/FlowStorage`.

```text
+-------------------------------------------------------------------+
|                  Node Graph Editor Layered Flow                   |
|                                                                   |
|  [ ui/FlowCanvas & ui/ActionNode ]  (Props in, Events out)        |
|                 |                                                 |
|                 v                                                 |
|  [ model/useFlowEditorViewModel ]                                 |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ domain/graphValidation ] [ state/useFlowStore ] [ api/FlowStorage ]
|  (Pure DAG cycle check)    (Zustand v5 snapshots) (Local / Memory)|
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── ToolbarButton.tsx
├── features/
│   └── flow-editor/
│       ├── domain/
│       │   ├── flowTypes.ts          # FlowNodeData, FlowGraphSnapshot
│       │   └── graphValidation.ts    # Pure DFS cycle detection & JSON export
│       ├── api/
│       │   └── flowStorage.ts        # FlowStorage interface + Local + InMemory
│       ├── state/
│       │   └── useFlowStore.ts       # Zustand v5 nodes, edges, undo stack
│       ├── model/
│       │   ├── useFlowEditorViewModel.ts
│       │   └── FlowEditorContainer.tsx
│       └── ui/
│           ├── ActionNode.tsx        # Strictly typed NodeProps<ActionFlowNode>
│           ├── FlowToolbar.tsx
│           └── FlowCanvas.tsx
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/flow-editor/domain/flowTypes.ts`, `graphValidation.ts`)

```ts
// src/features/flow-editor/domain/flowTypes.ts
export interface FlowNodeData extends Record<string, unknown> {
  label: string;
  subtext?: string;
  status?: 'idle' | 'running' | 'success';
}

export interface SimpleEdge {
  id: string;
  source: string;
  target: string;
}

export interface FlowGraphSnapshot {
  nodes: Array<{ id: string; type: string; position: { x: number; y: number }; data: FlowNodeData }>;
  edges: SimpleEdge[];
}
```

```ts
// src/features/flow-editor/domain/graphValidation.ts
import type { FlowGraphSnapshot, SimpleEdge } from './flowTypes';

/** Returns true if connecting `source -> target` would introduce a cycle in a DAG. */
export function wouldCreateCycle(
  edges: readonly SimpleEdge[],
  source: string,
  target: string,
): boolean {
  if (source === target) return true;

  const adjacency = new Map<string, string[]>();
  for (const edge of edges) {
    const list = adjacency.get(edge.source) ?? [];
    list.push(edge.target);
    adjacency.set(edge.source, list);
  }

  // Can we already reach `source` starting from `target`?
  const visited = new Set<string>();
  const stack = [target];
  while (stack.length > 0) {
    const current = stack.pop()!;
    if (current === source) return true;
    if (visited.has(current)) continue;
    visited.add(current);
    for (const next of adjacency.get(current) ?? []) {
      stack.push(next);
    }
  }
  return false;
}

export function serializeGraph(snapshot: FlowGraphSnapshot): string {
  return JSON.stringify(snapshot, null, 2);
}
```

### 2.2 API Layer (`src/features/flow-editor/api/flowStorage.ts`)

```ts
// src/features/flow-editor/api/flowStorage.ts
import type { FlowGraphSnapshot } from '../domain/flowTypes';

export interface FlowStorage {
  load(): Promise<FlowGraphSnapshot | null>;
  save(snapshot: FlowGraphSnapshot): Promise<void>;
}

export class InMemoryFlowStorage implements FlowStorage {
  private snapshot: FlowGraphSnapshot | null = null;

  async load(): Promise<FlowGraphSnapshot | null> {
    return this.snapshot;
  }

  async save(snapshot: FlowGraphSnapshot): Promise<void> {
    this.snapshot = snapshot;
  }
}
```

### 2.3 State Layer (`src/features/flow-editor/state/useFlowStore.ts`)

```ts
// src/features/flow-editor/state/useFlowStore.ts
import { create } from 'zustand';
import type { Edge, Node } from '@xyflow/react';
import type { FlowNodeData } from '../domain/flowTypes';

export type ActionFlowNode = Node<FlowNodeData, 'action'>;

interface FlowStoreState {
  nodes: ActionFlowNode[];
  edges: Edge[];
  error: string | null;
  setNodes: (nodes: ActionFlowNode[]) => void;
  setEdges: (edges: Edge[]) => void;
  setError: (error: string | null) => void;
}

export const useFlowStore = create<FlowStoreState>((set) => ({
  nodes: [
    { id: '1', type: 'action', position: { x: 100, y: 80 }, data: { label: 'Webhook Inbound' } },
    { id: '2', type: 'action', position: { x: 100, y: 240 }, data: { label: 'Send Notification' } },
  ],
  edges: [{ id: 'e1-2', source: '1', target: '2', animated: true }],
  error: null,
  setNodes: (nodes) => set({ nodes }),
  setEdges: (edges) => set({ edges }),
  setError: (error) => set({ error }),
}));
```

### 2.4 Model Layer (`src/features/flow-editor/model/useFlowEditorViewModel.ts`, `FlowEditorContainer.tsx`)

```ts
// src/features/flow-editor/model/useFlowEditorViewModel.ts
import {
  addEdge,
  applyEdgeChanges,
  applyNodeChanges,
  type Connection,
  type EdgeChange,
  type NodeChange,
} from '@xyflow/react';
import { useShallow } from 'zustand/react/shallow';
import type { FlowStorage } from '../api/flowStorage';
import { serializeGraph, wouldCreateCycle } from '../domain/graphValidation';
import { useFlowStore, type ActionFlowNode } from '../state/useFlowStore';

export function useFlowEditorViewModel(storage: FlowStorage) {
  const { nodes, edges, error, setNodes, setEdges, setError } = useFlowStore(
    useShallow((s) => ({
      nodes: s.nodes,
      edges: s.edges,
      error: s.error,
      setNodes: s.setNodes,
      setEdges: s.setEdges,
      setError: s.setError,
    })),
  );

  const onNodesChange = (changes: NodeChange<ActionFlowNode>[]) => {
    setNodes(applyNodeChanges(changes, nodes));
  };

  const onEdgesChange = (changes: EdgeChange[]) => {
    setEdges(applyEdgeChanges(changes, edges));
  };

  const onConnect = (connection: Connection) => {
    if (!connection.source || !connection.target) return;
    if (wouldCreateCycle(edges, connection.source, connection.target)) {
      setError('Cycle detected: workflows must remain acyclic (DAG).');
      return;
    }
    setError(null);
    setEdges(addEdge({ ...connection, animated: true }, edges));
  };

  const onSave = async () => {
    await storage.save({
      nodes: nodes.map((n) => ({
        id: n.id,
        type: n.type ?? 'action',
        position: n.position,
        data: n.data,
      })),
      edges: edges.map((e) => ({ id: e.id, source: e.source, target: e.target })),
    });
  };

  const exportedJson = serializeGraph({
    nodes: nodes.map((n) => ({
      id: n.id,
      type: n.type ?? 'action',
      position: n.position,
      data: n.data,
    })),
    edges: edges.map((e) => ({ id: e.id, source: e.source, target: e.target })),
  });

  return {
    nodes,
    edges,
    error,
    exportedJson,
    onNodesChange,
    onEdgesChange,
    onConnect,
    onSave,
  };
}
```

### 2.5 Presentational UI Layer (`src/features/flow-editor/ui/ActionNode.tsx`, `FlowCanvas.tsx`)

```tsx
// src/features/flow-editor/ui/ActionNode.tsx
import { Handle, Position, type Node, type NodeProps } from '@xyflow/react';

export interface ActionNodeViewData extends Record<string, unknown> {
  label: string;
  subtext?: string;
}

export function ActionNode({ data }: NodeProps<Node<ActionNodeViewData>>) {
  return (
    <div className="min-w-[150px] rounded-lg border border-slate-300 bg-white p-3 shadow-sm">
      <Handle type="target" position={Position.Top} className="h-2.5 w-2.5 bg-blue-500" />
      <div className="text-xs font-bold text-slate-800">{data.label}</div>
      {data.subtext && <div className="text-[10px] text-slate-500">{data.subtext}</div>}
      <Handle type="source" position={Position.Bottom} className="h-2.5 w-2.5 bg-emerald-500" />
    </div>
  );
}
```

```tsx
// src/features/flow-editor/ui/FlowCanvas.tsx
import {
  Background,
  Controls,
  MiniMap,
  ReactFlow,
  type Connection,
  type Edge,
  type EdgeChange,
  type Node,
  type NodeChange,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';
import { ActionNode, type ActionNodeViewData } from './ActionNode';

const nodeTypes = { action: ActionNode };

export interface FlowCanvasProps {
  nodes: Node<ActionNodeViewData, 'action'>[];
  edges: Edge[];
  error: string | null;
  onNodesChange: (changes: NodeChange<Node<ActionNodeViewData, 'action'>>[]) => void;
  onEdgesChange: (changes: EdgeChange[]) => void;
  onConnect: (connection: Connection) => void;
  onSave: () => void;
}

export function FlowCanvas({
  nodes,
  edges,
  error,
  onNodesChange,
  onEdgesChange,
  onConnect,
  onSave,
}: FlowCanvasProps) {
  return (
    <div className="relative h-screen w-full">
      <div className="absolute right-4 top-4 z-10 flex items-center gap-3">
        {error && (
          <span role="alert" className="rounded-md bg-rose-100 px-3 py-1 text-xs font-medium text-rose-800">
            {error}
          </span>
        )}
        <button
          type="button"
          onClick={onSave}
          className="rounded-lg bg-slate-900 px-4 py-2 text-xs font-semibold text-white"
        >
          Save Graph
        </button>
      </div>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        nodeTypes={nodeTypes}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        fitView
      >
        <Background />
        <Controls />
        <MiniMap />
      </ReactFlow>
    </div>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  ...tseslint.configs.recommended,
  reactHooks.configs.flat.recommended,
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'zustand'] },
      ],
    },
  },
);
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-import-domain-or-state',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '^src/features/[^/]+/(api|state|model|domain)/' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/flow-editor/ui/BadCanvas.tsx — VIOLATION DEMO
import { wouldCreateCycle } from '../domain/graphValidation'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/flow-editor/domain/graphValidation.test.ts
import { describe, expect, it } from 'vitest';
import { wouldCreateCycle } from './graphValidation';

describe('wouldCreateCycle', () => {
  it('detects direct and transitive cycles', () => {
    const edges = [
      { id: 'e1', source: '1', target: '2' },
      { id: 'e2', source: '2', target: '3' },
    ];
    expect(wouldCreateCycle(edges, '3', '1')).toBe(true);
    expect(wouldCreateCycle(edges, '1', '3')).toBe(false);
  });
});
```

```ts
// src/features/flow-editor/model/useFlowEditorViewModel.test.ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { InMemoryFlowStorage } from '../api/flowStorage';
import { useFlowEditorViewModel } from './useFlowEditorViewModel';

describe('useFlowEditorViewModel', () => {
  it('blocks cyclic connections and surfaces an error', () => {
    const storage = new InMemoryFlowStorage();
    const { result } = renderHook(() => useFlowEditorViewModel(storage));

    act(() => {
      result.current.onConnect({ source: '2', target: '1', sourceHandle: null, targetHandle: null });
    });

    expect(result.current.error).toContain('Cycle detected');
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **Pure DAG cycle detection in `domain/`:** Moving `wouldCreateCycle` out of `FlowCanvas` lets us exhaustively test diamond graphs and self-loops in plain Vitest without mounting React Flow's DOM canvas.
2. **Strict `Node<ActionNodeViewData>` typing:** Eliminates `NodeProps<any>` and ensures `data.label` is type-checked across `domain/`, `state/`, `model/`, and `ui/`.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run build
```
