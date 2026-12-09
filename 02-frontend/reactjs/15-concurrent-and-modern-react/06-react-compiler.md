# React Compiler 1.0

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 19+ (Compiler 1.0 Stable; supports React 17/18 via `react-compiler-runtime`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `babel-plugin-react-compiler` runs at build time with minimal runtime overhead (`react/compiler-runtime` in React 19). Compiler diagnostics are built into `eslint-plugin-react-hooks` (`^7.1.1+`); standalone `eslint-plugin-react-compiler` is deprecated.

---

## 1. Concept Overview

**React Compiler 1.0** is a build-time optimizing compiler that **automatically memoizes your components, values, and JSX**. Instead of manually wrapping expressions in `useMemo`, callbacks in `useCallback`, and components in `memo()`, you write plain, idiomatic React and the compiler inserts fine-grained memoization wherever it proves safety via static data-flow and mutability analysis.

```text
Plain TSX/TS  ──►  React Compiler 1.0 (Babel/HIR pass)  ──►  Fine-grained memo cache ($[0], $[1]…)
                   ├─ Checks Rules of React & purity
                   └─ Skips unsafe components (surfaced by eslint-plugin-react-hooks)
```

In our layered architecture:
- **`domain/`** pure functions are safe and fast to call inside `model/` or `ui/` transforms.
- **`model/`** hooks return stable `{ state, actions }` objects and callbacks automatically without manual `useCallback` clutter.
- **`ui/`** presentational components skip unnecessary re-renders automatically when their props haven't changed—even when paired with `useDeferredValue`.

---

## 2. Key Mechanics & Architecture

1. **Fine-Grained Value & JSX Memoization**: Unlike `React.memo` (which only caches the whole component output), the compiler memoizes individual expressions, callbacks, and JSX elements inside a component—even **after early returns or inside conditionals**.
2. **ESLint Integration**: In ESLint 10 flat config (`eslint.config.js`), `eslint-plugin-react-hooks` (`^7.1.1`) includes the React Compiler rules in its `recommended` preset. Any Rules-of-React violation (mutating props, reading `ref.current` during render) is flagged directly in your editor.
3. **Incremental Adoption**: Use `compilationMode: "annotation"` with `"use memo"` to opt in per component, or `"use no memo"` as a temporary escape hatch to opt out a legacy component while fixing violations.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Build-time AST -> HIR (High-level Intermediate Representation) -> memo-cache codegen; zero extra runtime diffing. |
| **Batching Semantics** | Caches values in a per-Fiber `useMemoCache` slot array (`$[i]`) keyed by `Object.is` dependency checks. |
| **StrictMode Behavior** | Double-renders in dev still verify purity; compiled components skip redundant work when inputs match. |
| **React Compiler Impact** | Replaces ~90% of manual `useMemo`, `useCallback`, and `memo()` usage; preserves existing manual hooks safely. |

---

## 3. Real-World Code Examples

### Example 1: Vite 8 + ESLint 10 Setup

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [["babel-plugin-react-compiler", {}]],
      },
    }),
  ],
});
```

```js
// eslint.config.js (ESLint 10 Flat Config)
import reactHooks from "eslint-plugin-react-hooks";

export default [
  reactHooks.configs.flat.recommended,
];
```

### Example 2: Plain Layered Code Auto-Memoized (`domain/` + `model/` + `ui/`)

```ts
// src/features/tasks/domain/filterTasks.ts
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly done: boolean;
}

export function filterTasks(tasks: readonly Task[], showDone: boolean): readonly Task[] {
  return showDone ? tasks : tasks.filter((t) => !t.done);
}
```

```ts
// src/features/tasks/model/useTasksViewModel.ts
import { useState } from "react";
import { filterTasks, type Task } from "../domain/filterTasks";

export function useTasksViewModel(tasks: readonly Task[]) {
  const [showDone, setShowDone] = useState(false);
  // Compiler 1.0 auto-memoizes `visibleTasks` and `toggleShowDone`
  const visibleTasks = filterTasks(tasks, showDone);
  const toggleShowDone = () => setShowDone((prev) => !prev);

  return { showDone, visibleTasks, toggleShowDone };
}
```

```tsx
// src/features/tasks/ui/TaskListView.tsx (UI ONLY — zero manual memo())
export interface TaskListViewProps {
  visibleTasks: readonly { id: string; title: string }[];
  showDone: boolean;
  onToggleShowDone: () => void;
}

export function TaskListView({
  visibleTasks,
  showDone,
  onToggleShowDone,
}: TaskListViewProps) {
  return (
    <section>
      <button type="button" onClick={onToggleShowDone}>
        {showDone ? "Hide completed" : "Show completed"}
      </button>
      <ul>
        {visibleTasks.map((t) => (
          <li key={t.id}>{t.title}</li>
        ))}
      </ul>
    </section>
  );
}
```

### Example 3: Incremental Opt-In / Opt-Out Directives

```tsx
function HeavyChart({ points }: { points: readonly number[] }) {
  "use memo"; // Opt-in when compilationMode: "annotation"
  return <svg>{/* ... */}</svg>;
}

function LegacyWidget({ data }: { data: { items: string[] } }) {
  "use no memo"; // Temporary escape hatch while refactoring impure mutation
  return <div>{data.items.length}</div>;
}
```

### Example 4: Failure Mode & Fix — Mutating Props Breaks Compilation

```tsx
// BAD: Mutates prop array -> eslint-plugin-react-hooks flags it, compiler skips component
function BadSortedList({ items }: { items: string[] }) {
  items.sort();
  return <ul>{items.map((x) => <li key={x}>{x}</li>)}</ul>;
}

// GOOD: Pure copy via toSorted() -> compiler safely memoizes output
function GoodSortedList({ items }: { items: readonly string[] }) {
  const sorted = items.toSorted();
  return <ul>{sorted.map((x) => <li key={x}>{x}</li>)}</ul>;
}
```

```text
Output (React DevTools & ESLint check):
BadSortedList  -> ESLint react-hooks/immutability error; DevTools shows NO "Memo ✨" badge
GoodSortedList -> ESLint 0 errors; DevTools shows "Memo ✨" badge
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Installing deprecated `eslint-plugin-react-compiler` | Merged into `eslint-plugin-react-hooks` (`^7.1.1+`) | Use `eslint-plugin-react-hooks` flat recommended config |
| Mutating props, state, or hook return values during render | Violates Rules of React; compiler skips optimization or produces stale UI | Use immutable methods (`toSorted()`, spread) in `domain/` |
| Reading or writing `ref.current` during render | Refs are mutable escape hatches outside React's data flow | Access `ref.current` only inside event handlers or `useEffect` |
| Leaving `"use no memo"` permanently across the codebase | Disables compiler optimization indefinitely | Treat `"use no memo"` as a temporary migration marker and fix the root cause |
| Assuming Compiler fixes O(n) 10,000-row lists or Context cascades | Compiler only skips *unnecessary* re-renders when inputs are unchanged | Use virtualization (`@tanstack/react-virtual`) and colocate/split Context |
| Putting `babel-plugin-react-compiler` after other Babel transforms | Compiler must analyze original React/JSX semantics first | Always place `babel-plugin-react-compiler` **first** in Babel plugins |

---

## 5. React Internals: Beneath the Abstraction

1. **HIR & SSA Form**: The compiler lowers Babel AST into a High-level Intermediate Representation (HIR) in Static Single Assignment (SSA) form, tracking every value's alias and mutability scope.
2. **Reactive Scopes**: Expressions that depend on reactive inputs (props, state, hook results) are grouped into reactive scopes.
3. **`useMemoCache` (`c(n)`)**: Each compiled component calls `const $ = _c(n)` (a lightweight hook storing an array on the Fiber's memoizedState). If `c0 !== a || c1 !== b`, it recomputes and updates `$[i]`; otherwise it returns the cached reference. See [Compiler Transforms Internals](../17-react-internals/05-compiler-transforms-internals.md).

---

## 6. Performance, Bundling & React Compiler

- **DevTools Verification**: Look for the **"Memo ✨"** badge next to component names in React DevTools and confirm skipped renders in the Profiler.
- **No Bundle Bloat**: Compiled output adds minimal slot checks (`if ($[0] !== x)`) and eliminates verbose `useMemo`/`useCallback` dependency arrays.
- **When Manual `useMemo`/`useCallback` Still Applies**: Keep manual hooks only when an external non-React library requires strict referential stability across compiler-skipped boundaries or when profiling proves a specific gap.

---

## 7. Accessibility (a11y) & Usability

- **Focus & Ref Safety**: Because React Compiler keeps callback and JSX identities stable, child components won't unnecessarily re-mount or lose focus during parent state updates.
- **Semantic Purity**: Pure presentational `ui/` components compile cleanly, ensuring ARIA state (`aria-expanded`, `aria-busy`) always stays in sync with props.

---

## 8. Testing & Verification Patterns

### 1. Verifying Compiled Component Behavior (Vitest + RTL)
Compiled components behave identically to uncompiled ones for pure code—test behavior and props, not internal memo cache slots.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { TaskListView } from "./TaskListView";

describe("TaskListView", () => {
  it("renders tasks and toggles completed filter", async () => {
    const onToggle = vi.fn();
    render(
      <TaskListView
        visibleTasks={[{ id: "1", title: "Enable Compiler 1.0" }]}
        showDone={false}
        onToggleShowDone={onToggle}
      />
    );
    expect(screen.getByText("Enable Compiler 1.0")).toBeInTheDocument();
    await userEvent.click(screen.getByRole("button", { name: "Show completed" }));
    expect(onToggle).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17 / 18** | Manual `memo()`, `useMemo()`, `useCallback()`; Compiler usable via `react-compiler-runtime` + `target: "18"`. | Fix `eslint-plugin-react-hooks` warnings before enabling Compiler. |
| **React 19.0–19.1** | Compiler RC / beta alongside `react/compiler-runtime`. | Adopt `babel-plugin-react-compiler` in Vite/Next.js. |
| **React 19.2–19.3** | **React Compiler 1.0 (Stable)**; ESLint rules merged into `eslint-plugin-react-hooks` `^7.1.1`. | Remove `eslint-plugin-react-compiler`; stop writing default `useMemo`/`useCallback`. |

---

## 10. Security & Hardening

- **No Eval / Dynamic Codegen**: React Compiler 1.0 is an ahead-of-time static Babel transform—it introduces zero `eval()` or runtime code generation, keeping strict CSP (`script-src 'self'`) intact.
- **Immutability Prevents Shared-State Bugs**: Enforcing immutability at lint/compile time prevents accidental cross-component mutation of user or session objects.

---

## 11. Real-World Case Study

**Scenario:** A 400-component enterprise CRM had `useMemo` and `useCallback` wrapped around nearly every variable, yet still suffered dropped frames because one un-memoized inline object prop broke `React.memo` on a data grid.
- **Layered Solution:**
  1. Enabled `eslint-plugin-react-hooks` `^7.1.1` flat config and fixed 14 prop-mutation violations in `ui/` and `model/`.
  2. Added `babel-plugin-react-compiler` (Compiler 1.0) in `vite.config.ts`.
  3. Verified `"Memo ✨"` badges in React DevTools Profiler—unnecessary grid row re-renders dropped to zero without manual `memo()` maintenance.

---

## 12. Interview Q&A

<details>
<summary>1. What does React Compiler 1.0 actually memoize?</summary>

It performs fine-grained, build-time memoization of values, callbacks, and JSX elements inside components and hooks—even inside conditionals or after early returns—using a per-Fiber `useMemoCache` (`_c(n)`).

</details>

<details>
<summary>2. Does React Compiler 1.0 replace `eslint-plugin-react-hooks`?</summary>

No—the compiler rules are **merged into** `eslint-plugin-react-hooks` (`^7.1.1+`), replacing the deprecated standalone `eslint-plugin-react-compiler` package.

</details>

<details>
<summary>3. What happens when a component violates the Rules of React?</summary>

The compiler safely **skips** optimizing that component (and ESLint flags the violation) rather than risking broken memoization.

</details>

<details>
<summary>4. Can you use React Compiler 1.0 on React 18?</summary>

Yes, by installing `react-compiler-runtime` and configuring `target: "18"` in the Babel plugin options, though React 19 includes the runtime natively.

</details>

<details>
<summary>5. How do `"use memo"` and `"use no memo"` differ?</summary>

`"use memo"` opts a specific component/hook into compilation when running in `compilationMode: "annotation"`. `"use no memo"` is a temporary opt-out escape hatch when all-in compilation hits a legacy violation.

</details>

<details>
<summary>6. Does React Compiler eliminate re-renders caused by changing React Context?</summary>

No. When a Context value changes, every consumer reading that Context still re-renders. Split contexts or use Zustand/state selectors in `model/` to avoid broad Context updates.

</details>

<details>
<summary>7. Should you delete all existing `useMemo` and `useCallback` calls immediately?</summary>

No. Existing manual memoization works fine alongside the compiler. Remove redundant ones gradually after verifying with ESLint and the Profiler.

</details>

<details>
<summary>8. How do you verify React Compiler is active on a component?</summary>

Open React DevTools—compiled components display a **"Memo ✨"** badge, and the Profiler shows them skipping renders when inputs haven't changed.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Prop Mutation for Compiler Safety</summary>

Rewrite `SortedTags` without mutating `tags`.

```tsx
export function SortedTags({ tags }: { tags: readonly string[] }) {
  const sorted = tags.toSorted((a, b) => a.localeCompare(b));
  return <ul>{sorted.map((t) => <li key={t}>{t}</li>)}</ul>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Remove Redundant Manual Memoization</summary>

Simplify a component that overuses `useMemo` and `useCallback` for React Compiler 1.0.

```tsx
export function PriceSummary({ prices, onCheckout }: { prices: readonly number[]; onCheckout: (total: number) => void }) {
  const total = prices.reduce((sum, p) => sum + p, 0);
  return <button onClick={() => onCheckout(total)}>Pay ${total}</button>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Fix a Render-Time `ref.current` Read</summary>

Move a render-time `ref.current` read into an effect or state so the compiler can optimize the component.

```tsx
import { useEffect, useRef, useState } from "react";

export function WidthBadge() {
  const boxRef = useRef<HTMLDivElement>(null);
  const [width, setWidth] = useState(0);

  useEffect(() => {
    if (boxRef.current) setWidth(boxRef.current.offsetWidth);
  }, []);

  return <div ref={boxRef}>Width: {width}px</div>;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Configure ESLint 10 + Vite 8 for Compiler 1.0</summary>

Write the minimal `vite.config.ts` plugin array with `babel-plugin-react-compiler` first.

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react({ babel: { plugins: [["babel-plugin-react-compiler", {}]] } })],
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Incremental Opt-Out with `"use no memo"`</summary>

Isolate a legacy mutating widget with `"use no memo"` while keeping its parent compiled.

```tsx
export function LegacyWrapper({ items }: { items: string[] }) {
  "use no memo";
  items.reverse();
  return <span>{items[0]}</span>;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify Compiler-Friendly `useDeferredValue` Consumer</summary>

Build a `ui/` list component that receives `deferredQuery` from `model/` with zero manual `React.memo`.

```tsx
export function DeferredResultsView({ items }: { items: readonly { id: string; label: string }[] }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.label}</li>
      ))}
    </ul>
  );
}
```

</details>

---

**Navigation:** [← Previous: 05 — React 19 Features](./05-react-19-features.md) | [Module Index](./README.md) | [Next: 07 — Server Components and SSR →](./07-server-components-and-ssr.md)
