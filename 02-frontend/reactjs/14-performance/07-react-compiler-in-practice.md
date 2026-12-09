# The React Compiler in Practice

- **Topic**: `14-performance`
- **React version**: React 19+ (React Compiler 1.0 Stable)
- **Tested with**: React 19.3, React Compiler 1.0, Vite 8.4, TypeScript 7.0, ESLint 10 (`eslint-plugin-react-hooks` ^7.1.1), Vitest 5.1
- **Bundle / compiler notes**: `babel-plugin-react-compiler` transforms pure components and hooks at build time into fine-grained `_c()` cache slots; compiler diagnostics are merged into `eslint-plugin-react-hooks` (`^7.1.1`).

---

## 1. Concept Overview

For years, React developers manually sprinkled `React.memo`, `useMemo`, and `useCallback` to prevent unnecessary re-renders—an approach that is verbose, error-prone, and fragile (one unmemoized prop breaks downstream `memo` wrappers). **React Compiler 1.0** is a build-time optimizing compiler that statically analyzes your components and hooks, discovers reactive scopes, and automatically emits fine-grained memoization cache slots (`_c()`).

```mermaid
flowchart LR
    Src["Idiomatic React TSX"] --> AST["AST Parser"]
    AST --> HIR["HIR + Control Flow Graph"]
    HIR --> SSA["SSA + Alias Analysis"]
    SSA --> Scopes["Reactive Scopes"]
    Scopes --> Out["Emitted JS with _c(N) Cache Slots"]
```

In our layered architecture:
- **`domain/`** is pure TypeScript (untouched by React Compiler, easy to keep immutable).
- **`model/`** hooks and **`ui/`** presentational components are compiled automatically when they follow the **Rules of React**—no defensive `useCallback`/`useMemo` clutter needed.

---

## 2. Key Mechanics & Architecture

### Setup: Vite 8.4 + ESLint 10

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [["babel-plugin-react-compiler", { target: "19" }]],
      },
    }),
  ],
});
```

```js
// eslint.config.js (ESLint 10 Flat Config — compiler rules are built into react-hooks v7+)
import reactHooks from "eslint-plugin-react-hooks";

export default [
  reactHooks.configs.flat.recommended,
];
```

*(Note: Standalone `eslint-plugin-react-compiler` is deprecated and merged into `eslint-plugin-react-hooks` ^7.1.1.)*

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Analysis and `_c()` codegen happen at **build time**; cache comparisons (`if ($[0] !== dep)`) run during **render**. |
| **Batching Semantics** | Preserves React 19 batching and concurrent transitions; caches survive interrupted renders safely. |
| **StrictMode Behavior** | Dev `<StrictMode>` double-renders expose prop/state mutations that would otherwise cause compiler bailouts or stale caches. |
| **React Compiler Impact** | Auto-memoizes values, callbacks, and JSX subtrees at **statement granularity**; existing manual `useMemo`/`useCallback` remain backward-compatible. |

---

## 3. Real-World Code Examples

### Source vs. Compiled Output

**What you write (`ui/` presentational component — zero manual `memo`/`useCallback`):**

```tsx
// src/features/orders/ui/OrderSummary.tsx
export interface OrderItem {
  id: string;
  name: string;
  price: number;
}

export interface OrderSummaryProps {
  items: readonly OrderItem[];
  discount: number;
  onCheckout: (total: number) => void;
}

export function OrderSummary({ items, discount, onCheckout }: OrderSummaryProps) {
  const subtotal = items.reduce((acc, item) => acc + item.price, 0);
  const total = Math.max(0, subtotal - discount);

  return (
    <section className="p-4 border rounded">
      <h3>Order Total: ${total.toFixed(2)}</h3>
      <button type="button" onClick={() => onCheckout(total)}>
        Pay Now
      </button>
    </section>
  );
}
```

**Conceptual compiled output (`_c()` cache slots):**

```js
function OrderSummary(t0) {
  const $ = _c(6);
  const { items, discount, onCheckout } = t0;
  let t1;
  if ($[0] !== items) {
    t1 = items.reduce((acc, item) => acc + item.price, 0);
    $[0] = items;
    $[1] = t1;
  } else {
    t1 = $[1];
  }
  // `total`, `onClick` closure, and JSX subtree are cached in $[2]..$[5]
}
```

### Opting Out Intentionally with `"use no memo"`

```tsx
// src/features/canvas/ui/LegacyCanvasView.tsx
import { useEffect, useRef } from "react";

export function LegacyCanvasView({ points }: { points: readonly number[] }) {
  "use no memo"; // Escapes compiler transformation for this function only

  const canvasRef = useRef<HTMLCanvasElement>(null);
  useEffect(() => {
    const ctx = canvasRef.current?.getContext("2d");
    if (!ctx) return;
    ctx.clearRect(0, 0, 300, 150);
    ctx.fillRect(0, 0, points.length * 10, 50);
  }, [points]);

  return <canvas ref={canvasRef} width={300} height={150} />;
}
```

```text
Output (React DevTools):
- OrderSummary displays the `Memo ✨` badge in the Components tree.
- LegacyCanvasView skips compilation and displays no `Memo ✨` badge.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Mutating props or arrays during render (`tags.sort()`)** | Violates compiler alias analysis and triggers a silent bailout. | Copy first (`[...tags].sort()` or `tags.toSorted()`). |
| **Using deprecated `eslint-plugin-react-compiler`** | Replaced by `eslint-plugin-react-hooks` v7+ recommended preset. | Use `eslint-plugin-react-hooks` flat config in ESLint 10. |
| **Reading/mutating `ref.current` during render** | Breaks render idempotency and confuses reactive scope inference. | Read/write `ref.current` only inside effects or event handlers. |
| **Overusing `"use no memo"`** | Disables auto-memoization instead of fixing the Rules of React bug. | Fix the mutation/impure render; reserve `"use no memo"` for rare legacy code. |
| **Writing `useMemo`/`useCallback` by habit everywhere** | Adds noise when React Compiler 1.0 already optimizes reactive scopes. | Write plain JS; keep manual `useMemo` only for profiled escape hatches. |
| **Expecting Compiler to fix 10,000-row DOM lag** | Compiler memoizes re-renders, not initial DOM node count. | Pair with `@tanstack/react-virtual` ([04](./04-virtualization.md)) for large lists. |

---

## 5. React Internals: Beneath the Abstraction

1. **HIR (High-Level Intermediate Representation)**: Lowers JSX and JS control flow (`if`, loops, early returns) into a Control Flow Graph of basic blocks.
2. **SSA (Static Single Assignment) & Alias Graph**: Tracks every variable version (`x_0`, `x_1`) and object aliasing to prove whether a value is mutated after creation.
3. **Reactive Scopes & `_c(N)`**: Groups interdependent statements into minimal cache blocks backed by an array stored on the Fiber node, avoiding hook linked-list allocations.

---

## 6. Performance, Bundling & React Compiler

- **Statement-Level Granularity**: Unlike `React.memo` (all-or-nothing component boundary), React Compiler 1.0 caches individual expressions and JSX elements inside a component.
- **Healthcheck**: Run `npx react-compiler-healthcheck` when adopting the compiler in an existing codebase to see how many components compile cleanly vs. bail out.

---

## 7. Accessibility (a11y) & Usability

- **Compiled Components Preserve Semantics**: `_c()` caching never strips ARIA attributes, `ref` props, or event handlers—it reuses the exact JSX element when dependencies haven't changed.
- **Focus Stability**: Because compiled callbacks keep stable identities across unrelated parent renders, child components using effects or custom focus handlers won't needlessly re-run.

---

## 8. Testing & Verification Patterns

```tsx
// src/features/orders/ui/OrderSummary.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { OrderSummary } from "./OrderSummary";

describe("OrderSummary", () => {
  it("computes total and invokes onCheckout", async () => {
    const user = userEvent.setup();
    const onCheckout = vi.fn();
    render(
      <OrderSummary
        items={[{ id: "1", name: "Book", price: 30 }]}
        discount={5}
        onCheckout={onCheckout}
      />
    );
    expect(screen.getByText(/Order Total: \$25\.00/)).toBeInTheDocument();
    await user.click(screen.getByRole("button", { name: /pay now/i }));
    expect(onCheckout).toHaveBeenCalledWith(25);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `React.memo` / `useMemo` / `useCallback` only | No compiler support. |
| **React 18** | Experimental React Compiler beta (required `react-compiler-runtime`) | Early adopters could test with runtime polyfill. |
| **React 19 (19.3)** | **React Compiler 1.0 Stable**; built-in runtime; ESLint rules in `react-hooks` v7+ | Enable `babel-plugin-react-compiler` (`target: "19"`) and `react-hooks` flat config. |

---

## 10. Security & Hardening

- **No `eval` or Dynamic Codegen**: Patterns like `eval()` or `with` trigger compiler bailouts and violate CSP (`unsafe-eval`). Keep components static and pure.
- **Immutability Prevents Shared-State Bugs**: Enforcing Rules of React eliminates accidental prop mutations that can corrupt state across siblings.

---

## 11. Real-World Case Study

**Scenario**: A team upgraded a Vite + React 18 app to React 19.3 and enabled React Compiler 1.0.
- **Migration**: Ran `npx react-compiler-healthcheck` and switched ESLint to `eslint-plugin-react-hooks` v7 flat config. Fixed 4 in-place `.sort()` mutations in `ui/` components and removed ~180 defensive `useCallback` wrappers.
- **Outcome**: React DevTools confirmed `Memo ✨` across the component tree, and Profiler traces showed unrelated parent state updates no longer cascaded into heavy sibling panels.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does React Compiler 1.0 solve?</summary>

It eliminates the manual, error-prone boilerplate of `React.memo`, `useMemo`, and `useCallback` by automatically memoizing values, callbacks, and JSX at build time whenever components follow the Rules of React.
</details>

<details>
<summary>2. How does React Compiler 1.0 memoize more granularly than `React.memo`?</summary>

`React.memo` wraps an entire component boundary and bails out only if *all* props are shallow-equal. React Compiler operates at statement/reactive-scope granularity via HIR/SSA, caching individual calculations and JSX sub-elements independently.
</details>

<details>
<summary>3. Where do React Compiler ESLint rules live now?</summary>

They are merged into `eslint-plugin-react-hooks` (`^7.1.1+`) recommended preset; the standalone `eslint-plugin-react-compiler` package is deprecated.
</details>

<details>
<summary>4. What happens when the compiler encounters a Rules of React violation?</summary>

Instead of breaking the build or emitting buggy memoization, the compiler safely **bails out** of optimizing that specific function and leaves it as standard uncompiled React code.
</details>

<details>
<summary>5. How do you opt a single component out of React Compiler 1.0?</summary>

Add `"use no memo";` as the first statement inside that component or hook function body.
</details>

<details>
<summary>6. Does React Compiler 1.0 break existing `useMemo` or `useCallback` calls?</summary>

No. It is backward-compatible and preserves or optimizes existing manual memoization hooks.
</details>

<details>
<summary>7. Why does mutating a prop array (`items.sort()`) break the compiler?</summary>

The compiler relies on SSA alias analysis assuming props and state are immutable during render. In-place mutation violates those invariants, causing a bailout.
</details>

<details>
<summary>8. How do you verify in the browser that a component was compiled?</summary>

Open React DevTools Components inspector—compiled components display a `Memo ✨` badge next to their name.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Prop Mutation Causing a Compiler Bailout</summary>

Fix `TagCloud` so it does not mutate `tags` during render.

```tsx
// Solution
export function TagCloud({ tags }: { tags: readonly string[] }) {
  const sorted = [...tags].sort();
  return <ul>{sorted.map((t) => <li key={t}>{t}</li>)}</ul>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Strip Redundant Manual Memoization</summary>

Simplify a component over-using `useMemo` and `useCallback` for React Compiler 1.0.

```tsx
// Solution
export function PriceTag({ price, taxRate, onSelect }: { price: number; taxRate: number; onSelect: (total: number) => void }) {
  const total = price * (1 + taxRate);
  return <button type="button" onClick={() => onSelect(total)}>${total.toFixed(2)}</button>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Configure Vite 8.4 + ESLint 10 for React Compiler 1.0</summary>

Write the minimal `vite.config.ts` and `eslint.config.js` snippets.

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react({ babel: { plugins: [["babel-plugin-react-compiler", { target: "19" }]] } })],
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Isolate an Imperative Escape Hatch with `"use no memo"`</summary>

Create a `LegacyWidget` component that opts out of compilation cleanly.

```tsx
// Solution
export function LegacyWidget({ label }: { label: string }) {
  "use no memo";
  return <div data-legacy="true">{label}</div>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Fix a `ref.current` Read During Render</summary>

Move a `ref.current` read out of render so React Compiler 1.0 can compile the component cleanly.

```tsx
// Solution
import { useEffect, useRef, useState } from "react";

export function RenderCounter() {
  const countRef = useRef(0);
  const [committedCount, setCommittedCount] = useState(0);

  useEffect(() => {
    countRef.current += 1;
    setCommittedCount(countRef.current);
  }, []);

  return <span>Mounted commits: {committedCount}</span>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Audit Strategy for Compiler Adoption</summary>

List the 4-step rollout checklist for enabling React Compiler 1.0 on an existing app:
1. Upgrade to `eslint-plugin-react-hooks` ^7.1.1 flat config and fix flagged Rules of React violations.
2. Run `npx react-compiler-healthcheck` to measure compile rate.
3. Enable `babel-plugin-react-compiler` in `vite.config.ts`.
4. Verify `Memo ✨` badges in React DevTools and compare Profiler traces on key interactions.
</details>

---

**Navigation:** [← Previous: 06 — Network Performance](./06-network-performance.md) | [Module Index](./README.md) | [Next: 08 — Web Workers with React →](./08-web-workers-with-react.md)
