# Custom Renderers with `react-reconciler`

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (`react-reconciler` v0.31+ paired with React 19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `react-reconciler` is platform-agnostic; React Compiler 1.0 optimizes components rendered by custom renderers identically because compilation happens at the JSX/hook level.

---

## 1. Concept Overview

**React is not a DOM library.** React is a declarative scheduling and tree-diffing engine split into two distinct packages:
1. **Reconciler (`react-reconciler`)**: Manages Fiber nodes, priority lanes, hooks, Suspense, and diffing.
2. **Host Renderer (`react-dom`, `react-native`, `@react-three/fiber`, `ink`)**: Implements a **`HostConfig`** contract that translates Fiber mutations into target platform operations (HTML elements, native views, WebGL meshes, or ANSI terminal text).

```mermaid
flowchart TD
    JSX["React Components (JSX + Hooks)"] --> Reconciler["react-reconciler (Fiber Work Loop)"]
    Reconciler --> HostPort["HostConfig Contract (createInstance, commitUpdate, resetAfterCommit)"]
    HostPort --> DOM["react-dom (Browser DOM)"]
    HostPort --> Canvas["Custom 2D Canvas Renderer"]
    HostPort --> Ink["ink (CLI Terminal)"]
    HostPort --> Three["@react-three/fiber (WebGL)"]
```

**Where it sits in the 6-layer architecture:** Put the `HostConfig` and platform drawing engine behind a **`RendererPort`** interface in `api/` or `shared/renderer/`. Your declarative scene components (`ui/`) emit custom intrinsic elements (`<rect>`, `<circle>`), while `model/` drives state and animation ticks.

---

## 2. Key Mechanics & Architecture

`react-reconciler` supports two modes:
- **Mutation mode (`supportsMutation: true`)**: Mutates host nodes in place during commit (`appendChild`, `commitUpdate`, `removeChild`). Used by `react-dom`, `react-native`, and Canvas/Three.js renderers.
- **Persistence mode (`supportsPersistence: true`)**: Clones immutable host trees on update (`cloneInstance`, `replaceContainerChildren`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `createInstance` / `appendInitialChild` run during **render (`completeWork`)**; `commitUpdate` / `resetAfterCommit` run during **commit** |
| **Batching Semantics** | Uses the exact same React 19 automatic batching and `DefaultEventPriority` / Lane scheduling |
| **StrictMode Behavior** | Double-invokes component renders and effects; `createInstance` must be pure |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes custom JSX elements (`<circle />`, `<rect />`) identically to DOM elements |

---

## 3. Real-World Code Examples

### 3.1 Basic: Minimal `HostConfig` & `CanvasNode` Tree

```ts
// shared/renderer/canvasHostConfig.ts
import Reconciler from "react-reconciler";
import { DefaultEventPriority } from "react-reconciler/constants";

export interface CanvasNode {
  type: string;
  props: Record<string, unknown>;
  children: CanvasNode[];
}

export interface CanvasRoot {
  ctx: CanvasRenderingContext2D;
  children: CanvasNode[];
  onDraw: (root: CanvasRoot) => void;
}

export const canvasHostConfig: Reconciler.HostConfig<
  string,
  Record<string, unknown>,
  CanvasRoot,
  CanvasNode,
  CanvasNode,
  never,
  never,
  CanvasNode,
  Record<string, never>,
  boolean,
  never,
  number,
  number
> = {
  supportsMutation: true,
  supportsPersistence: false,
  supportsHydration: false,
  isPrimaryRenderer: false,
  createInstance: (type, props) => ({ type, props, children: [] }),
  createTextInstance: (text) => ({ type: "TEXT", props: { text }, children: [] }),
  appendInitialChild: (parent, child) => { parent.children.push(child); },
  appendChild: (parent, child) => { parent.children.push(child); },
  appendChildToContainer: (container, child) => { container.children.push(child); },
  removeChild: (parent, child) => {
    const i = parent.children.indexOf(child);
    if (i !== -1) parent.children.splice(i, 1);
  },
  removeChildFromContainer: (container, child) => {
    const i = container.children.indexOf(child);
    if (i !== -1) container.children.splice(i, 1);
  },
  commitUpdate: (instance, _type, _prevProps, nextProps) => {
    instance.props = nextProps;
  },
  clearContainer: (container) => { container.children = []; },
  finalizeInitialChildren: () => false,
  prepareForCommit: () => null,
  resetAfterCommit: (container) => container.onDraw(container),
  getRootHostContext: () => ({}),
  getChildHostContext: () => ({}),
  shouldSetTextContent: () => false,
  getCurrentEventPriority: () => DefaultEventPriority,
  getInstanceFromNode: () => null,
  beforeActiveInstanceBlur: () => {},
  afterActiveInstanceBlur: () => {},
  prepareScopeUpdate: () => {},
  getInstanceFromScope: () => null,
  detachDeletedInstance: () => {},
  preparePortalMount: () => {},
  scheduleTimeout: setTimeout,
  cancelTimeout: clearTimeout,
  noTimeout: -1,
};
```

### 3.2 Realistic: Renderer Port + Canvas Mount Helper

```ts
// shared/renderer/canvasRenderer.ts
import Reconciler from "react-reconciler";
import type { ReactNode } from "react";
import { canvasHostConfig, type CanvasNode, type CanvasRoot } from "./canvasHostConfig";

const CanvasReconciler = Reconciler(canvasHostConfig);

function drawNode(ctx: CanvasRenderingContext2D, node: CanvasNode) {
  if (node.type === "rect") {
    const { x = 0, y = 0, w = 50, h = 50, fill = "#0f172a" } = node.props as Record<string, number & string>;
    ctx.fillStyle = String(fill);
    ctx.fillRect(Number(x), Number(y), Number(w), Number(h));
  }
  node.children.forEach((c) => drawNode(ctx, c));
}

export function mountCanvasTree(element: ReactNode, canvas: HTMLCanvasElement) {
  const ctx = canvas.getContext("2d");
  if (!ctx) throw new Error("2D context unavailable");

  const container: CanvasRoot = {
    ctx,
    children: [],
    onDraw: (root) => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      root.children.forEach((n) => drawNode(ctx, n));
    },
  };

  const root = CanvasReconciler.createContainer(container, 1, null, false, null, "", console.error, null);
  CanvasReconciler.updateContainer(element, root, null, () => container.onDraw(container));
  return () => CanvasReconciler.updateContainer(null, root, null, () => ctx.clearRect(0, 0, canvas.width, canvas.height));
}
```

### 3.3 Edge Case: Hosting Inside `react-dom` with React 19 Callback Ref Cleanup

```tsx
// features/canvas/ui/CanvasHostView.tsx — pure UI host wrapper
import { useCallback, type ReactNode } from "react";
import { mountCanvasTree } from "../../../shared/renderer/canvasRenderer";

export function CanvasHostView({ scene }: { scene: ReactNode }) {
  const canvasRef = useCallback(
    (canvas: HTMLCanvasElement | null) => {
      if (!canvas) return;
      return mountCanvasTree(scene, canvas); // Returns unmount cleanup directly!
    },
    [scene]
  );

  return <canvas ref={canvasRef} width={400} height={200} className="rounded border" />;
}
```

### 3.4 Failure Mode & Fix: `isPrimaryRenderer: true` Inside a `react-dom` App

```ts
// ✗ Failure: setting isPrimaryRenderer: true when hosted inside react-dom
// Breaks React Context sharing and throws dispatcher conflicts!

// ✓ Fix: set isPrimaryRenderer: false for secondary embedded renderers (Canvas, WebGL)
```

### 3.5 Modern React 19: `commitUpdate` Signature Change in `react-reconciler`

In React 19's reconciler, `prepareUpdate` was removed and `commitUpdate` receives `(instance, type, prevProps, nextProps, internalHandle)` directly—simplifying diffing and reducing render-phase allocations.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Setting `isPrimaryRenderer: true` in embedded renderers** | Conflicts with `react-dom`'s ReactCurrentDispatcher and Context | Set `isPrimaryRenderer: false` when hosted inside `react-dom` |
| **Drawing inside `createInstance` or `commitUpdate`** | Causes partial/flickering draws mid-commit | Batch all host updates and redraw once in `resetAfterCommit` |
| **Forgetting `unmount` cleanup on `<canvas>` unmount** | Leaks Fiber trees, timers, and `useEffect` intervals | Return `updateContainer(null, root, ...)` from callback ref cleanup |
| **Mismatched `react` and `react-reconciler` major versions** | Internal Fiber flags and dispatcher fields differ across major versions | Pin `react-reconciler` version to match `react@19.3` |
| **Recreating `Reconciler(hostConfig)` per render** | Allocates a brand-new reconciler engine on every render | Instantiate `Reconciler(hostConfig)` once at module scope |
| **Putting hit-testing or business math inside `ui/` JSX** | Couples scene layout to coordinate geometry | Keep geometry/hit-testing in `domain/` and event bridges in `shared/` |

---

## 5. React Internals: Beneath the Abstraction

During `completeWork`, `react-reconciler` calls `hostConfig.createInstance(type, props)` and attaches child instances via `appendInitialChild`. Only when the entire Fiber tree finishes reconciling does `commitMutationEffects` invoke `prepareForCommit`, `commitUpdate`/`appendChild`/`removeChild`, and finally `resetAfterCommit`. That is why Canvas/WebGL renderers can redraw the entire frame once per commit cleanly.

---

## 6. Performance, Bundling & React Compiler

- **60fps updates**: For high-frequency animations (60–120fps), avoid calling `setState` every `requestAnimationFrame` if mutating a ref + imperative Canvas/Three.js draw loop is faster; reserve React reconciliation for structural scene changes.
- **Compiler 1.0**: Components using custom intrinsic elements (`<rect>`, `<mesh>`) are memoized identically to HTML elements, skipping unnecessary `commitUpdate` calls when props are unchanged.

---

## 7. Accessibility (a11y) & Usability

- **Canvas invisibility**: Screen readers cannot inspect pixels drawn onto `<canvas>`. Provide fallback DOM inside `<canvas>` or a parallel ARIA-live/SR-only summary synchronized from `model/` (WCAG 2.2 SC 1.1.1 Non-text Content).
- **Keyboard focus**: Map keyboard events on the `<canvas tabIndex={0}>` host to virtual focus state in `model/`.

---

## 8. Testing & Verification Patterns

Test custom renderers headlessly by substituting a fake in-memory `CanvasNode` tree without a real browser 2D context:

```ts
// shared/renderer/canvasHostConfig.test.ts
import { describe, it, expect, vi } from "vitest";
import { canvasHostConfig, type CanvasRoot } from "./canvasHostConfig";

describe("canvasHostConfig", () => {
  it("creates instances and triggers resetAfterCommit", () => {
    const onDraw = vi.fn();
    const root: CanvasRoot = { ctx: {} as CanvasRenderingContext2D, children: [], onDraw };
    const rect = canvasHostConfig.createInstance("rect", { x: 10, y: 20 }, root, {}, null);

    canvasHostConfig.appendChildToContainer(root, rect);
    canvasHostConfig.resetAfterCommit(root);

    expect(root.children).toHaveLength(1);
    expect(onDraw).toHaveBeenCalledWith(root);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy root (`LegacyRoot = 0`) + `prepareUpdate` / `commitUpdate` split | `react-reconciler@0.26` |
| **React 18** | `ConcurrentRoot = 1`, `getCurrentEventPriority`, lane-based scheduling | `react-reconciler@0.29` |
| **React 19.3** | `prepareUpdate` removed; `commitUpdate` receives `prevProps`/`nextProps` directly; `detachDeletedInstance` | Upgrade to `react-reconciler@0.31+` |

---

## 10. Security & Hardening

- **Validate host props**: Custom renderers bypass HTML sanitization; if your renderer executes `eval`, `Function`, or shell ANSI escapes (CLI renderers), sanitize string props to prevent terminal escape-sequence injection.

---

## 11. Real-World Case Study

An interactive floor-plan designer renders 2,000+ desks, walls, and sensors. Rendering 2,000 SVG DOM nodes caused 120ms layout thrashing on pan/zoom.

**Layered Solution:**
- **`domain/floorPlan.ts`**: Pure geometry & hit-testing (`findSeatAtPoint(x, y)`).
- **`shared/renderer/canvasHostConfig.ts`**: Custom `react-reconciler` targeting `<canvas>` with `resetAfterCommit` redraw.
- **`ui/FloorPlanScene.tsx`**: Declarative `<rect>` and `<circle>` JSX driven by `model/` state—cutting pan/zoom frame time from 120ms to 4ms.

---

## 12. Interview Q&A

<details>
<summary>1. How does React separate reconciliation from rendering?</summary>

`react-reconciler` handles Fiber traversal, hooks, lanes, and diffing without knowing anything about HTML or pixels. The host renderer (`react-dom`, `react-native`, or a custom `HostConfig`) implements platform primitives like `createInstance`, `appendChild`, and `commitUpdate`.
</details>

<details>
<summary>2. What is the difference between mutation mode and persistence mode in HostConfig?</summary>

In mutation mode (`supportsMutation: true`), React mutates host nodes in place (`commitUpdate`, `removeChild`). In persistence mode (`supportsPersistence: true`), host nodes are immutable and React clones parent containers with updated children (`cloneInstance`).
</details>

<details>
<summary>3. Why should a secondary renderer set isPrimaryRenderer: false?</summary>

When a custom renderer (e.g., Canvas or Three.js) is mounted inside a `react-dom` app, `react-dom` is the primary renderer managing React's shared internal dispatcher and Context. Setting `isPrimaryRenderer: false` prevents dispatcher collisions.
</details>

<details>
<summary>4. Why do Canvas renderers redraw in resetAfterCommit instead of commitUpdate?</summary>

A single React commit may update 50 nodes. Redrawing inside `commitUpdate` would clear and repaint the canvas 50 times. `resetAfterCommit` runs once after all mutations finish.
</details>

<details>
<summary>5. How did commitUpdate change in React 19's reconciler?</summary>

React 19 removed `prepareUpdate` (which previously precomputed an `updatePayload` during render) and now passes `(instance, type, prevProps, nextProps)` directly to `commitUpdate` during commit.
</details>

<details>
<summary>6. Do standard hooks like useState and useEffect work inside a custom renderer?</summary>

Yes. Hooks are implemented inside `react-reconciler` on Fiber nodes, completely independent of the host platform.
</details>

<details>
<summary>7. How do you make a custom Canvas renderer accessible?</summary>

Canvas pixels are invisible to screen readers. Mirror interactive elements into hidden/fallback DOM inside `<canvas>` or sync an ARIA-live status region and keyboard focus manager in `model/`.
</details>

<details>
<summary>8. When should you NOT use a custom reconciler?</summary>

When standard SVG, HTML, or an existing library (`@react-three/fiber`, `ink`) already solves your problem, or when 60fps imperative particle animations would suffer from Fiber reconciliation overhead on every frame.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a &lt;circle&gt; Node to drawNode</summary>

Extend `drawNode` to render `<circle x={...} y={...} r={...} fill={...} />`.

```ts
if (node.type === "circle") {
  const { x = 50, y = 50, r = 20, fill = "blue" } = node.props as Record<string, number & string>;
  ctx.beginPath();
  ctx.arc(Number(x), Number(y), Number(r), 0, Math.PI * 2);
  ctx.fillStyle = String(fill);
  ctx.fill();
}
```
</details>

<details>
<summary>Exercise 2 (Easy): TypeScript IntrinsicElements for Custom JSX</summary>

Declare JSX types for `<rect>` and `<circle>` in `React.JSX.IntrinsicElements`.

```ts
declare module "react" {
  namespace JSX {
    interface IntrinsicElements {
      rect: { x: number; y: number; w: number; h: number; fill?: string };
      circle: { x: number; y: number; r: number; fill?: string };
    }
  }
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a String-Output Testing Renderer</summary>

Implement `createInstance` and `resetAfterCommit` for a miniature renderer that serializes JSX to an XML string for snapshot testing.

```ts
type XmlNode = { type: string; text?: string; children: XmlNode[] };
function serialize(node: XmlNode): string {
  if (node.type === "TEXT") return node.text ?? "";
  return `<${node.type}>${node.children.map(serialize).join("")}</${node.type}>`;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Hit-Testing Bridge in domain/</summary>

Write a pure function `hitTestRect(nodes, x, y)` that returns the topmost matching node's `onClick` handler.

```ts
import type { CanvasNode } from "./canvasHostConfig";

export function hitTestRect(nodes: readonly CanvasNode[], px: number, py: number): CanvasNode | null {
  for (let i = nodes.length - 1; i >= 0; i--) {
    const n = nodes[i];
    if (n.type === "rect") {
      const { x = 0, y = 0, w = 0, h = 0 } = n.props as Record<string, number>;
      if (px >= x && px <= x + w && py >= y && py <= y + h) return n;
    }
  }
  return null;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Safe Unmount Wrapper with StrictMode Compatibility</summary>

Ensure `CanvasHostView` survives React 19 StrictMode's double callback ref invocation without leaking containers.

```tsx
import { useCallback, type ReactNode } from "react";
import { mountCanvasTree } from "../../../shared/renderer/canvasRenderer";

export function StrictSafeCanvasHost({ scene }: { scene: ReactNode }) {
  const ref = useCallback(
    (canvas: HTMLCanvasElement | null) => {
      if (!canvas) return;
      const unmount = mountCanvasTree(scene, canvas);
      return () => unmount();
    },
    [scene]
  );
  return <canvas ref={ref} width={300} height={150} />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Dirty-Flag Optimization for resetAfterCommit</summary>

Track a `needsRedraw` boolean on `CanvasRoot` in `commitUpdate` and `appendChildToContainer` so `resetAfterCommit` skips `clearRect` when only non-visual Fiber nodes updated.

```ts
// Inside hostConfig:
// prepareForCommit(container) { container.dirty = false; return null; }
// commitUpdate(instance, _t, _p, nextProps) { instance.props = nextProps; /* mark root dirty */ }
// resetAfterCommit(container) { if (container.dirty) container.onDraw(container); }
```
</details>

---

**Navigation:** [← Previous: 03 — Internationalization](./03-internationalization.md) | [Module Index](./README.md) | [Next: 05 — Flight Protocol & Server DOM →](./05-flight-protocol-server-dom.md)
