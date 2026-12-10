# React Compiler Transforms & HIR Internals

- **Topic**: `17-react-internals`
- **React version**: React 19+ (React Compiler 1.0 Stable; React 19.3 baseline)
- **Tested with**: React 19.3, React Compiler 1.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `babel-plugin-react-compiler` (1.0) emits `_c(size)` calls from `react/compiler-runtime`; compiler diagnostics are merged into `eslint-plugin-react-hooks` v7.1+ (standalone `eslint-plugin-react-compiler` is deprecated).

---

## 1. Concept Overview

Traditional JS transpilers (Babel, SWC, TypeScript) perform **syntactic transforms**: they lower JSX or modern syntax into older JS without understanding dataflow or mutability. **React Compiler 1.0** is a **semantic optimizing compiler** that understands both JavaScript mutability semantics and the Rules of React.

Its pipeline transforms raw TSX into High-level Intermediate Representation (**HIR**), analyzes variable lifetimes via Static Single Assignment (**SSA**) and **Alias Graphs**, partitions statements into **Reactive Scopes**, and emits fine-grained memoization guards backed by a flat Fiber cache array (`_c(size)`).

```mermaid
flowchart TD
    Source["React TSX / JSX Source"] --> AST["Babel / SWC AST Parser"]
    AST --> Validate["Rules of React Check (Bailout if impure)"]
    Validate --> HIR["Lower to HIR (Control Flow Graph of Basic Blocks)"]
    HIR --> SSA["SSA Lowering (x_0, x_1, Phi nodes)"]
    SSA --> Alias["Alias & Mutability Graph"]
    Alias --> Scopes["Infer & Align Reactive Scopes"]
    Scopes --> Codegen["Emit _c(size) Cache Slots & Guards"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Pure `ui/` components are ideal compiler targets**: Because `ui/` takes plain props and returns JSX without side effects, React Compiler 1.0 can cache every sub-expression and JSX element in `_c()`.
- **`domain/` functions stay framework-free**: Pure TypeScript helpers are compiled normally (or inlined/memoized at call sites inside `model/` and `ui/`).

---

## 2. Key Mechanics & Architecture

### The Four Compiler Stages

1. **Lowering to HIR (Control Flow Graph)**: Converts nested AST expressions (ternaries, `switch`, loops) into flat **Basic Blocks** connected by explicit control-flow edges.
2. **Static Single Assignment (SSA)**: Assigns every variable write a unique version (`x_0`, `x_1`) and inserts `Phi(x_0, x_1)` nodes at control-flow merge points so every value's exact origin is unambiguous.
3. **Alias Analysis & Mutability Graph**: Tracks which identifiers alias the same heap allocation. If an object created in Scope A is mutated in Scope B, those scopes merge—or if a frozen prop/hook return value is mutated, the compiler triggers a **bailout**.
4. **Reactive Scope Construction & Codegen**: Groups reactive instructions into **Reactive Scopes** guarded by `if ($[i] !== dep)` checks stored in `const $ = _c(size)` on the component's Fiber (`fiber.memoCache`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Analysis & codegen run at **build time**; `_c(size)` slot checks run during the **Render phase** (`beginWork`). |
| **Batching Semantics** | Orthogonal to batching; cached JSX references allow `beginWork` to bail out of child diffing after batched updates. |
| **StrictMode Behavior** | Compiler-generated `_c()` caches are idempotent; StrictMode double-renders still test render purity and bailout safety. |
| **React Compiler Impact** | Eliminates most manual `useMemo`, `useCallback`, and `React.memo` boilerplate while using a flat array instead of linked-list Hook nodes. |

---

## 3. Real-World Code Examples

### Example 1: Source `ui/` Component → Emitted `_c()` Cache Slots

```tsx
// ui/ProductSummaryCard.tsx — Strictly presentational
export interface ProductSummaryCardProps {
  title: string;
  price: number;
  tags: readonly string[];
}

export function ProductSummaryCard({ title, price, tags }: ProductSummaryCardProps) {
  const formattedPrice = `$${price.toFixed(2)}`;
  const badgeStyle = { color: price > 100 ? 'crimson' : 'seagreen' };

  return (
    <article style={badgeStyle}>
      <h3>{title}</h3>
      <span>{formattedPrice}</span>
      <ul>
        {tags.map((tag) => (
          <li key={tag}>{tag}</li>
        ))}
      </ul>
    </article>
  );
}
```

**Compiled Output (Conceptual Decompilation of Compiler 1.0 Output):**
```js
import { c as _c } from 'react/compiler-runtime';

export function ProductSummaryCard(t0) {
  const $ = _c(11);
  const { title, price, tags } = t0;

  let t1;
  if ($[0] !== price) {
    t1 = `$${price.toFixed(2)}`;
    $[0] = price;
    $[1] = t1;
  } else {
    t1 = $[1];
  }

  let t2;
  if ($[2] !== price) {
    t2 = { color: price > 100 ? 'crimson' : 'seagreen' };
    $[2] = price;
    $[3] = t2;
  } else {
    t2 = $[3];
  }

  let t3;
  if ($[4] !== tags) {
    t3 = tags.map((tag) => <li key={tag}>{tag}</li>);
    $[4] = tags;
    $[5] = t3;
  } else {
    t3 = $[5];
  }

  let t4;
  if ($[6] !== t2 || $[7] !== title || $[8] !== t1 || $[9] !== t3) {
    t4 = (
      <article style={t2}>
        <h3>{title}</h3>
        <span>{t1}</span>
        <ul>{t3}</ul>
      </article>
    );
    $[6] = t2;
    $[7] = title;
    $[8] = t1;
    $[9] = t3;
    $[10] = t4;
  } else {
    t4 = $[10];
  }

  return t4;
}
```

`Output:`
```text
Re-render with identical props -> all 4 guards evaluate false -> $[10] returned by reference -> O(1) child bailout.
Re-render with only `title` changed -> Scopes 1, 2, 3 reuse $[1], $[3], $[5]; only <article> JSX rebuilds.
```

### Example 2: SSA Lowering for Conditional Reassignment

```ts
// Original JS
let discount = 0;
if (isVip) {
  discount = 0.2;
}
const finalPrice = basePrice * (1 - discount);
```

```text
// Lowered HIR in SSA form:
bb0:
  discount_0 = 0
  if isVip goto bb1 else goto bb2
bb1:
  discount_1 = 0.2
  goto bb2
bb2:
  discount_2 = Phi(discount_0, discount_1)
  finalPrice_0 = basePrice * (1 - discount_2)
```

### Example 3: Failure Mode & Fix — Prop Alias Mutation Triggers Bailout

```tsx
// BAD: Mutating an alias of a frozen prop violates Rules of React -> Compiler bails out!
export function BrokenTagList({ tags }: { tags: string[] }) {
  const list = tags;
  list.push('featured'); // Alias graph detects mutation of frozen prop `tags`!
  return <ul>{list.map((t) => <li key={t}>{t}</li>)}</ul>;
}

// GOOD: Clone before transforming; keep props immutable
export function FixedTagList({ tags }: { tags: readonly string[] }) {
  const list = [...tags, 'featured'];
  return <ul>{list.map((t) => <li key={t}>{t}</li>)}</ul>;
}
```

### Example 4: Invariant Hoisting (Compile-Time Constant Extraction)

When values have zero reactive dependencies (no props, state, or hooks), the compiler hoists them to module scope:

```tsx
// Source
export function LegendView() {
  const labels = ['Low', 'Medium', 'High'];
  return <p>{labels.join(' / ')}</p>;
}
```

```js
// Compiled: zero _c() slots needed
const _hoisted = <p>{['Low', 'Medium', 'High'].join(' / ')}</p>;
export function LegendView() {
  return _hoisted;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Mutating props or hook return values (`props.items.sort()`)** | Alias Graph flags mutation of frozen values and bails out of compiling the component. | Copy first (`[...props.items].sort()` or `toSorted()`). |
| **Reading `Date.now()` or `Math.random()` during render** | Non-deterministic values break idempotence; cached JSX disagrees with fresh values. | Pass timestamps/IDs from `model/` state or `useEffect`. |
| **Writing to module-level variables during render** | Violates render purity; Compiler bails out and `eslint-plugin-react-hooks` reports an error. | Keep module constants immutable; store mutable state in `useState`/`useRef`. |
| **Relying on unstable callback identity to trigger `useEffect`** | Compiler 1.0 memoizes inline functions automatically, so identity no longer changes every render. | Trigger effects from explicit state values or `key` changes, not function references. |
| **Using standalone `eslint-plugin-react-compiler`** | Deprecated in favor of unified `eslint-plugin-react-hooks` v7.1+ recommended preset. | Use `eslint-plugin-react-hooks` in ESLint 10 flat config (`eslint.config.js`). |
| **Mixing business logic into `ui/` components** | Large monolithic components create huge merged Reactive Scopes that re-run too often. | Keep `ui/` small and presentational; isolate state/effects in `model/` view-models. |

---

## 5. React Internals: Beneath the Abstraction

1. **`fiber.memoCache` vs `fiber.memoizedState`**: Each `useMemo` call allocates a `Hook` object in a linked list (`next` pointers). React Compiler's `_c(size)` allocates a **single flat array** (`new Array(size)` initialized with a sentinel `Symbol.for('react.memo_cache_sentinel')`) stored on `fiber.memoCache`, cutting heap allocations and GC pressure.
2. **Scope Merging & Alignment**: Reactive Scopes must form a strict tree (nested, never interleaved). If Scope A allocates an object mutated in Scope B, the compiler merges A and B into one scope so no half-mutated reference can ever be cached.
3. **Three Bailout Categories**:
   - **Critical syntax**: `eval`, `with`, dynamic `arguments` manipulation.
   - **Rules of React violation**: Prop/state mutation, conditional hooks, reading/writing `ref.current` during render.
   - **Unsupported control flow**: Complex `try/catch/finally` or unanalyzable mutations across closures.

---

## 6. Performance, Bundling & React Compiler

- **Smaller components = tighter Reactive Scopes**: Keeping `ui/` components focused yields small, independent `if ($[i] !== dep)` guards instead of one coarse scope.
- **TypeScript strict mode helps**: Accurate types help the compiler distinguish immutable primitives from potentially mutable objects.
- **Bundle impact**: `react/compiler-runtime` (`_c`) adds < 0.5 KB min+gzip, while removing manual `useMemo`/`useCallback` dependency arrays often shrinks component bundle size overall.

---

## 7. Accessibility (a11y) & Usability

- **Stable event handlers & ARIA attributes**: Because Compiler 1.0 memoizes inline callbacks (`onKeyDown`, `onClick`) and JSX subtrees, focusable elements inside `ui/` lists avoid unnecessary prop churn and work seamlessly with `React.memo`-less virtualization.
- **Inspecting compiler behavior**: Use the [React Compiler Playground](https://playground.react.dev/) or React DevTools (which displays a `Memo ✨` badge next to compiled components) to verify optimization without guessing.

---

## 8. Testing & Verification Patterns

Test compiled `ui/` components with props-only Vitest tests—React Compiler preserves exact runtime semantics when Rules of React are followed:

```tsx
// ui/ProductSummaryCard.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { ProductSummaryCard } from './ProductSummaryCard';

describe('ProductSummaryCard', () => {
  it('renders formatted price and tags cleanly', () => {
    render(<ProductSummaryCard title="Desk" price={149.5} tags={['wood', 'office']} />);
    expect(screen.getByText('$149.50')).toBeInTheDocument();
    expect(screen.getByText('wood')).toBeInTheDocument();
    expect(screen.getByText('office')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useMemo`, `useCallback`, and `React.memo` required everywhere for referential stability. | No compiler support. |
| **React 18** | Experimental *React Forget* / Compiler RC; `react-compiler-runtime` polyfill package needed for 18. | Upgrade to React 19+ for built-in `react/compiler-runtime`. |
| **React 19 (19.3)** | **React Compiler 1.0 Stable**; built-in `react/compiler-runtime` (`_c`); diagnostics merged into `eslint-plugin-react-hooks` v7.1+. | Remove standalone `eslint-plugin-react-compiler`; delete redundant manual `useMemo`/`useCallback` gradually. |

---

## 10. Security & Hardening

- **Never use `eval` or `new Function()` in components**: Besides severe XSS/RCE risks, dynamic code evaluation forces an immediate Compiler bailout.
- **Strict ESLint enforcement**: Enable `eslint-plugin-react-hooks` recommended rules in CI so mutating props or reading `ref.current` during render fails lint before reaching production.

---

## 11. Real-World Case Study

**Scenario**: A SaaS analytics workspace had over 400 manual `useMemo` and `useCallback` calls across 60 dashboard components, yet still suffered re-render cascades because a single un-memoized `style={{ ... }}` object invalidated `React.memo` on a chart wrapper.

**Resolution**:
1. Enabled **React Compiler 1.0** via `babel-plugin-react-compiler` in Vite 8.4 and enabled `eslint-plugin-react-hooks` v7.1+ in `eslint.config.js`.
2. Fixed 3 flagged Rule-of-React violations (an in-place `.sort()` on a prop array and a `ref.current` read during render).
3. Removed 90% of manual `useMemo`/`useCallback` wrappers; React DevTools showed `Memo ✨` across all `ui/` components and chart re-renders dropped to zero when unrelated sidebar state changed.

---

## 12. Interview Q&A

<details>
<summary>1. How does React Compiler 1.0 differ from Babel or TypeScript transpilers?</summary>

Babel and TypeScript perform syntactic transforms without modeling dataflow or heap mutability. React Compiler 1.0 is a semantic optimizing compiler that lowers TSX to HIR/SSA, builds an Alias & Mutability Graph, and emits fine-grained `_c()` memoization scopes while enforcing Rules of React.
</details>

<details>
<summary>2. What is HIR and why does the compiler convert the AST into it?</summary>

High-level Intermediate Representation (HIR) is a Control Flow Graph of basic blocks. Converting nested AST syntax (ternaries, loops, reassignments) into flat basic blocks makes dataflow, mutability, and dependency analysis tractable and uniform.
</details>

<details>
<summary>3. How does Static Single Assignment (SSA) help the compiler?</summary>

In SSA form, every variable assignment creates a new version (`x_0`, `x_1`), with `Phi` nodes at control-flow merges. This lets the compiler trace the exact origin and dependencies of every value without ambiguity from variable reassignments.
</details>

<details>
<summary>4. What is the Alias Graph used for?</summary>

The Alias Graph tracks whether two variables reference the same object in memory. If `b = a` and `b.x = 1`, the compiler knows `a` was mutated too—preventing it from caching `a` prematurely or allowing illegal prop mutations.
</details>

<details>
<summary>5. How does `_c(size)` compare to `useMemo` internally?</summary>

`useMemo` allocates an individual linked-list `Hook` node on `fiber.memoizedState` for every call. `_c(size)` allocates a single flat fixed-size array on `fiber.memoCache`, indexed by integer offsets (`$[0]`, `$[1]`), reducing memory overhead and GC churn.
</details>

<details>
<summary>6. What causes the React Compiler to bail out of optimizing a component?</summary>

Critical unsupported syntax (`eval`, `with`), Rules of React violations (mutating props/state in place, conditional hooks, reading/writing refs during render, writing module globals during render), or unanalyzable control flow.
</details>

<details>
<summary>7. Does React Compiler 1.0 eliminate the Virtual DOM?</summary>

No. It optimizes React's Virtual DOM by caching created JSX elements in `_c()` slots. When inputs don't change, the component returns the exact same element object reference, allowing `beginWork` to bail out of diffing child subtrees in $O(1)$.
</details>

<details>
<summary>8. Which ESLint plugin should you use with React Compiler 1.0?</summary>

Use `eslint-plugin-react-hooks` (v7.1+ recommended preset in ESLint 10 flat config), which now includes all React Compiler diagnostics. The standalone `eslint-plugin-react-compiler` package is deprecated.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Predict Reactive Scopes</summary>

Identify the Reactive Scopes and their inputs for:
```tsx
function UserBadge({ name, role }: { name: string; role: string }) {
  const upper = name.toUpperCase();
  const label = `${upper} (${role})`;
  return <span title={role}>{label}</span>;
}
```

**Solution:**
- Scope 1 (`upper`): depends on `name`.
- Scope 2 (`label`): depends on `upper` and `role`.
- Scope 3 (`<span>` JSX): depends on `role` and `label`.
</details>

<details>
<summary>Exercise 2 (Easy): Fix a Prop Mutation Bailout</summary>

Fix this component so React Compiler 1.0 can optimize it:
```tsx
function SortedList({ items }: { items: string[] }) {
  items.sort();
  return <ul>{items.map((i) => <li key={i}>{i}</li>)}</ul>;
}
```

**Solution:**
```tsx
function SortedList({ items }: { items: readonly string[] }) {
  const sorted = items.toSorted();
  return <ul>{sorted.map((i) => <li key={i}>{i}</li>)}</ul>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Convert Imperative Code to SSA Form</summary>

Write the conceptual SSA basic blocks for:
```ts
let fee = 5;
if (express) {
  fee = fee + 10;
}
return total + fee;
```

**Solution:**
```text
bb0:
  fee_0 = 5
  if express goto bb1 else goto bb2
bb1:
  fee_1 = fee_0 + 10
  goto bb2
bb2:
  fee_2 = Phi(fee_0, fee_1)
  res_0 = total + fee_2
  return res_0
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix an Impure `ref.current` Read During Render</summary>

Refactor this component so it no longer violates Rules of React / Compiler checks:
```tsx
function BadFocusCount({ label }: { label: string }) {
  const renders = useRef(0);
  renders.current += 1;
  return <span>{label}: {renders.current}</span>;
}
```

**Solution:**
If the count is displayed in UI, store it in `useState` (or pass it as a prop from `model/`). If it's for telemetry only, increment `renders.current` inside `useEffect`, never during render.
</details>

<details>
<summary>Exercise 5 (Hard): Implement a Minimal `_c(size)` Cache Simulator</summary>

Write a pure TS function `createCompilerCache(size)` using a sentinel symbol to simulate how `_c(size)` distinguishes uninitialized slots from `undefined` values.

**Solution:**
```ts
const UNINITIALIZED = Symbol.for('react.memo_cache_sentinel');

export function createCompilerCache(size: number): unknown[] {
  return new Array(size).fill(UNINITIALIZED);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Explain Scope Merging on Shared Mutable Objects</summary>

Why does the compiler merge the two steps below into a single Reactive Scope instead of caching `arr` separately?
```tsx
function ChartData({ x, y }: { x: number; y: number }) {
  const points = [x];
  points.push(y);
  return <Plot points={points} />;
}
```

**Solution:**
Because `points` is mutated by `points.push(y)` after creation. If `points` were cached in Scope 1 (`[x]`) and `push(y)` ran in Scope 2 (`y` changed, `x` unchanged), `points` would be mutated repeatedly in place (`[x, y1, y2, ...]`). Merging creation and mutation into one Reactive Scope (`deps: [x, y]`) ensures a fresh, deterministic array is built whenever either `x` or `y` changes.
</details>

---

**Navigation:** [← Previous: 04 — Event System](./04-event-system.md) | [Module Index](./README.md) | Next: —
