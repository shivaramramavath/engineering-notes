# Signals vs. React State: Architectural Comparison

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 closes much of the component-render gap via build-time auto-memoization without changing React's `UI = f(state)` snapshot model.

---

## 1. Concept Overview

Modern frontend frameworks split into two reactive paradigms:
1. **Coarse-Grained Virtual DOM (React 19)**: Components are pure functions of state and props (`UI = f(state)`). Updating state re-runs the component function, diffs the Virtual DOM, and commits minimal DOM mutations.
2. **Fine-Grained Reactivity / Signals (Solid.js, Preact Signals, Svelte 5 Runes, Angular Signals)**: State lives in reactive `.value` cells (`signal`). Reading a signal inside an effect or text binding subscribes *that exact DOM node or computation*—**the enclosing component function never re-runs.**

```mermaid
flowchart TD
    subgraph ReactVDOM["React 19 Coarse-Grained VDOM + Compiler"]
        RS["setState(next)"] --> Fiber["Re-run Component Fiber"]
        Fiber --> Diff["Reconcile VDOM (Compiler skips unchanged subtrees)"]
        Diff --> Commit["Commit DOM Mutations"]
    end

    subgraph SignalsModel["Fine-Grained Signals Model"]
        Sig["count.value = next"] --> Graph["Reactive Observer Graph"]
        Graph -->|"Bypasses component re-run"| DOM["Mutate DOM TextNode directly"]
    end
```

In our layered architecture:
- React's `UI = f(state)` model aligns naturally with **`model/` → `ui/`** (passing plain snapshot values as props).
- When 60Hz+ telemetry (canvas drag, audio meters, live charts) outpaces React's VDOM commit cycle, isolate high-frequency subscriptions in **`state/` / `shared/dom-hooks/`** (refs, `useSyncExternalStore`, or `motion/react` `MotionValue`) rather than bypassing React's Fiber scheduler with raw DOM-mutating signals inside `ui/`.

---

## 2. Key Mechanics & Architecture

### Why React Didn't Adopt Signals as Its Primary Paradigm

| Criterion | React 19 + React Compiler 1.0 | Fine-Grained Signals (`@preact/signals-react`) |
| :--- | :--- | :--- |
| **Mental Model** | Immutable snapshots (`UI = f(state)`) | Mutable reactive wrappers (`.value`) |
| **Component Execution** | Re-runs on state change (memoized by Compiler) | Runs once on mount; bindings update directly |
| **Concurrent Rendering** | Native (`useTransition`, Suspense, interruptible renders) | Direct DOM mutations conflict with paused/aborted renders (tearing risk) |
| **Tooling / Ecosystem** | Standard React hooks & DevTools | Requires Babel transform or `.value` discipline |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | React state updates schedule Fiber lanes (Render → Commit); Signals mutate subscribers synchronously or via microtask queues outside Fiber. |
| **Batching Semantics** | React 19 batches all `setState` calls automatically; Signals require `batch(() => { ... })` to coalesce multi-signal writes. |
| **StrictMode Behavior** | React double-invokes component bodies in dev; direct signal mutations inside render violate React's purity rules. |
| **React Compiler Impact** | Eliminates manual `useMemo`/`useCallback` and skips re-rendering unchanged JSX children—narrowing the performance gap with Signals. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): React 19 Snapshot State vs Signal Cell

In React, updating `count` re-executes the component function; with Signals, `count.value++` updates the subscriber directly:

```tsx
// ui/ReactCounterView.tsx — pure React 19 UI (props in, events out)
type CounterViewProps = { count: number; onIncrement: () => void };

export function ReactCounterView({ count, onIncrement }: CounterViewProps) {
  return (
    <div>
      <span>Count: {count}</span>
      <button type="button" onClick={onIncrement}>Increment</button>
    </div>
  );
}
```

### Example 2 (Realistic): Solving 60Hz Telemetry in Idiomatic React (Layered `state/` + `model/` + `ui/`)

Instead of pulling `@preact/signals-react` into `ui/` (which breaks `ui/` purity and risks concurrent tearing), isolate high-frequency updates in an external store (`state/`) and subscribe only at the leaf `model/`:

```ts
// features/telemetry/state/fpsStore.ts — zero-allocation external subscriber
type Listener = () => void;

let currentFps = 60;
const listeners = new Set<Listener>();

export const fpsStore = {
  getSnapshot: () => currentFps,
  subscribe: (listener: Listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener);
  },
  pushSample: (fps: number) => {
    if (fps === currentFps) return;
    currentFps = fps;
    listeners.forEach((l) => l());
  },
};
```

```ts
// features/telemetry/model/useFpsViewModel.ts
import { useSyncExternalStore } from "react";
import { fpsStore } from "../state/fpsStore";

export function useFpsViewModel() {
  const fps = useSyncExternalStore(fpsStore.subscribe, fpsStore.getSnapshot, () => 60);
  return { fps };
}
```

```tsx
// features/telemetry/ui/FpsBadge.tsx — pure UI, zero store or signal imports
export function FpsBadge({ fps }: { fps: number }) {
  return <output aria-label="Frames per second">{fps} FPS</output>;
}
```

### Example 3 (Edge Case & Failure Mode): Concurrent Tearing with Unmanaged Signals

```tsx
// FAILURE MODE: mutating a global signal inside a non-React timer while a Suspense/Transition
// render is paused can leave half the UI showing old state and half showing new DOM text!
// Avoid passing raw signal objects into ui/ JSX in Concurrent React 19 apps.

// FIX: for 60fps animations in ui/, use motion/react MotionValues or imperative canvas refs
// inside shared/dom-hooks, which are designed for off-React-render animation frames.
```

```text
Output:
- React 19 useSyncExternalStore leaf: only FpsBadge re-renders on sample change; parent layout renders 0 times
- fpsStore.pushSample(59) => listeners notified synchronously, committed consistently by React 19
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Passing raw Signals into `ui/` JSX** | Couples `ui/` to `@preact/signals-react` and bypasses React's concurrent commit phase. | Pass plain snapshot props from `model/` (`useSyncExternalStore` / Zustand / Jotai) to `ui/`. |
| **Forgetting `batch()` in signal-based code** | Updating two signals sequentially runs derived effects twice with inconsistent intermediate state. | Wrap multi-signal updates in `batch(() => { ... })`, or rely on React 19 automatic batching. |
| **Reaching for Signals before profiling React** | Prematurely introduces a second reactivity paradigm for normal 1–10Hz UI updates. | Profile with React DevTools; enable React Compiler 1.0; use leaf subscriptions first. |
| **Using React `useState` for 60fps mouse-drag coordinates** | Re-renders the entire dragged subtree 60 times/second. | Use `useRef` + `requestAnimationFrame` in `shared/dom-hooks/` or `motion/react` `MotionValue`. |
| **Mutating external store state during Render Phase** | Violates React's pure-render rule and fails StrictMode double-invocation. | Mutate only in event handlers, effects, or external callbacks. |
| **Expecting TC39 Signals to replace React hooks soon** | TC39 Signals is a Stage 1 standardization effort for low-level primitives, not a React API. | Build on React 19 + Compiler 1.0 + `useSyncExternalStore`. |

---

## 5. React Internals: Beneath the Abstraction

Why does React stick to `UI = f(state)`?
- **Interruptible Work**: React's Fiber scheduler can pause a low-priority `startTransition` render when the user types in an input, discard the work-in-progress Fiber tree, and restart.
- **No Tearing Guarantee**: Because JSX is evaluated from a consistent snapshot during Render and applied atomically in Commit, two components never disagree on the current state.
- **React Compiler 1.0**: Instead of runtime proxy/signal tracking, React Compiler performs **compile-time static data-flow analysis** (HIR), inserting fine-grained memoization caches (`useMemoCache`) so unchanged branches skip execution automatically.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Eliminates the vast majority of wasted VDOM diffing in real-world apps while keeping 0 KB runtime signal overhead.
- **When Fine-Grained Bypasses Win**: Canvas editors, WebGL HUDs, audio visualizers, and 100Hz+ order books—where even a lightweight VDOM diff per frame adds GC pressure. For those, update a `<canvas>` or DOM `ref` directly in `requestAnimationFrame`.

---

## 7. Accessibility (a11y) & Usability

- **Never spam `aria-live` at 60Hz**: If telemetry updates 60 times/second (`FpsBadge`), do **not** put `aria-live="polite"` on the fast-updating node—screen readers will queue hundreds of announcements. Throttle announcements or expose a summary snapshot on demand.
- **Reduced Motion**: Respect `prefers-reduced-motion` when driving 60fps imperative or `motion/react` animations.

---

## 8. Testing & Verification Patterns

Test `fpsStore` (`state/`) directly and `FpsBadge` (`ui/`) with plain props:

```ts
// features/telemetry/state/fpsStore.test.ts
import { describe, expect, it, vi } from "vitest";
import { fpsStore } from "./fpsStore";

describe("fpsStore", () => {
  it("notifies subscribers only when fps changes", () => {
    const listener = vi.fn();
    const unsub = fpsStore.subscribe(listener);

    fpsStore.pushSample(58);
    fpsStore.pushSample(58); // duplicate ignored
    expect(listener).toHaveBeenCalledTimes(1);
    expect(fpsStore.getSnapshot()).toBe(58);

    unsub();
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `React.memo` / `useMemo` required to limit VDOM re-renders | Signal-style libraries gained traction to avoid manual memoization. |
| **React 18** | Concurrent rendering + `useSyncExternalStore` | External stores must use `useSyncExternalStore` to avoid concurrent tearing. |
| **React 19 + Compiler 1.0** | Build-time auto-memoization (`useMemoCache`) | Removes manual memoization tax while preserving concurrent `UI = f(state)` guarantees. |

---

## 10. Security & Hardening

- **Validate external telemetry streams**: Never feed raw WebSocket payloads directly into DOM text or `innerHTML` via imperative refs; sanitize/validate numbers with Zod or `Number.isFinite` in `domain/`/`state/` before rendering.

---

## 11. Real-World Case Study

**Scenario**: A crypto trading terminal rendered a 50-row order book updating 20 times/second. Putting the entire order book array in React Context froze the UI.

**Solution**:
1. Replaced Context with an external `orderBookStore` (`state/`) using `useSyncExternalStore` per row ID.
2. Each row's `model/useOrderRowViewModel(id)` subscribed only to its own price/size tuple.
3. `ui/OrderRow.tsx` stayed a pure presentational component, achieving smooth 60fps updates without introducing Signals or breaking React 19 concurrent transitions.

---

## 12. Interview Q&A

<details>
<summary>1. What is the core architectural difference between React state and Signals?</summary>
React uses coarse-grained snapshot rendering (`UI = f(state)`): state updates re-run component functions and diff a Virtual DOM. Signals use fine-grained reactivity: mutating `sig.value` notifies only the exact DOM text nodes or computations that read that signal, skipping component re-execution.
</details>

<details>
<summary>2. Why has the React team chosen not to adopt Signals as React's primary model?</summary>
Signals mutate DOM nodes directly outside React's Fiber scheduler, which conflicts with Concurrent React features (`useTransition`, Suspense, interruptible renders) and risks visual tearing. React instead solved unnecessary re-renders at build time with **React Compiler 1.0**.
</details>

<details>
<summary>3. What is "tearing" in concurrent UI rendering?</summary>
Tearing occurs when different parts of the screen render inconsistent snapshots of the same external mutable state during a paused or interrupted concurrent render. `useSyncExternalStore` prevents tearing in React 18/19.
</details>

<details>
<summary>4. How does React Compiler 1.0 compare to Signals?</summary>
Signals achieve fine-grained updates at *runtime* via observer graphs and `.value` wrappers. React Compiler achieves fine-grained skipping at *build time* by analyzing data flow and auto-memoizing values and JSX without changing how developers write React.
</details>

<details>
<summary>5. When is it appropriate to bypass React state for 60Hz+ updates?</summary>
For continuous animations, drag gestures, canvas/WebGL rendering, or high-frequency telemetry. Use `useRef` + `requestAnimationFrame`, `motion/react` `MotionValue`, or leaf `useSyncExternalStore` subscriptions instead of top-level `useState`.
</details>

<details>
<summary>6. What is the TC39 Signals proposal?</summary>
An early-stage (Stage 1) JavaScript standardization effort to define a common low-level reactive primitive (`Signal.State`, `Signal.Computed`) so frameworks and libraries can interoperate, though React continues to center on Fiber + Compiler.
</details>

<details>
<summary>7. Why is putting aria-live="polite" on a 60Hz updating signal/store a bad idea?</summary>
Screen readers queue announcements on every DOM text mutation. Updating an `aria-live` region 60 times per second floods assistive technology with stale, unreadable speech.
</details>

<details>
<summary>8. How do you test a useSyncExternalStore-backed telemetry view-model?</summary>
Unit-test the external store (`pushSample`, `getSnapshot`, `subscribe`) directly in Vitest without React, and test the `ui/` component with plain props (`<FpsBadge fps={60} />`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Identify whether React state or a ref is better for 3 scenarios</summary>

Choose between `useState` and `useRef` for: (a) form submit disabled state, (b) current mouse X/Y during drag, (c) active tab index.

**Solution:**
- (a) `useState` (or `useActionState`) — drives disabled button UI.
- (b) `useRef` (or `MotionValue`) — 60Hz updates shouldn't re-render the tree.
- (c) `useState` (or URL state) — discrete UI state change.

</details>

<details>
<summary>Exercise 2 (Easy): Add duplicate-value suppression to an external store</summary>

Prevent `pushSample` from notifying listeners if `next === current`.

**Solution:**
```ts
function pushSample(next: number) {
  if (Object.is(next, current)) return;
  current = next;
  listeners.forEach((l) => l());
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a leaf useSyncExternalStore hook in model/</summary>

Subscribe to `fpsStore` in `model/useFpsViewModel.ts` with an SSR-safe server snapshot.

**Solution:**
```ts
import { useSyncExternalStore } from "react";
import { fpsStore } from "../state/fpsStore";

export function useFpsViewModel() {
  const fps = useSyncExternalStore(fpsStore.subscribe, fpsStore.getSnapshot, () => 60);
  return { fps };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Build a batched multi-update helper for an external store</summary>

Update both `x` and `y` coordinates in a single notification to React subscribers.

**Solution:**
```ts
let coords = { x: 0, y: 0 };
const listeners = new Set<() => void>();

export const pointerStore = {
  getSnapshot: () => coords,
  subscribe: (l: () => void) => (listeners.add(l), () => listeners.delete(l)),
  setPosition: (x: number, y: number) => {
    coords = { x, y }; // Single atomic replacement -> 1 notification
    listeners.forEach((l) => l());
  },
};
```

</details>

<details>
<summary>Exercise 5 (Hard): Render 60fps progress imperatively via ref without re-renders</summary>

Write a `shared/dom-hooks/useImperativeProgress` hook that updates a progress bar's `style.transform` via `ref` without calling `setState`.

**Solution:**
```ts
import { useCallback, useRef } from "react";

export function useImperativeProgress() {
  const barRef = useRef<HTMLDivElement | null>(null);
  const setProgress = useCallback((ratio: number) => {
    if (!barRef.current) return;
    const clamped = Math.max(0, Math.min(1, ratio));
    barRef.current.style.transform = `scaleX(${clamped})`;
  }, []);
  return { barRef, setProgress };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest test verifying zero duplicate notifications</summary>

Test `pointerStore.setPosition` and verify unsubscribed listeners are not called.

**Solution:**
```ts
import { expect, it, vi } from "vitest";
import { pointerStore } from "./pointerStore";

it("notifies only active subscribers", () => {
  const spy = vi.fn();
  const unsub = pointerStore.subscribe(spy);
  pointerStore.setPosition(10, 20);
  expect(spy).toHaveBeenCalledTimes(1);
  unsub();
  pointerStore.setPosition(30, 40);
  expect(spy).toHaveBeenCalledTimes(1);
});
```

</details>

---

**Navigation:** [← Previous: 06 — State Machines & Statecharts with XState v5](./06-xstate-and-state-machines.md) | [Module Index](./README.md) | [Next: 08 — Creating and Typing Stores →](./08-creating-and-typing-stores.md)
