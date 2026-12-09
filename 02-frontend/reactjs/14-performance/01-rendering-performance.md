# Rendering Performance

- **Topic**: `14-performance`
- **React version**: React 19+ (19.2+ `<Activity>`, Concurrent Transitions, React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 automatically memoizes JSX and callbacks, reducing wasted child re-renders; structural fixes (state colocation, composition, derived values) remain the cheapest, cleanest first line of defense.

---

## 1. Concept Overview

React re-renders components frequently, and that is usually fine: rendering is just calling JavaScript functions, and React only mutates the DOM for actual differences. Rendering becomes a performance problem only when a render is **slow** (heavy work per render) or **wasted and frequent** (large unvirtualized trees re-rendering on every keystroke).

```text
Fix order (cheapest & cleanest first):
1. Move state down (colocate) ──► 2. Lift content up (children) ──► 3. Derive, don't store
4. Keep identity stable (keys / module-level components) ──► 5. Do less work (virtualize / <Activity>)
6. Defer non-urgent updates (useTransition / useDeferredValue) ──► 7. Compiler / targeted memo
```

In our layered architecture:
- **`domain/`** owns pure filtering, sorting, and formatting functions (easy to benchmark and keep fast).
- **`model/`** owns state colocation, derived view-model values, and `useTransition` / `useDeferredValue` scheduling.
- **`ui/`** stays purely presentational (props in, events out) so it is trivial to compose with `children` slots.

---

## 2. Key Mechanics & Architecture

A component re-renders when:
1. **Its own state changes** (`useState`, `useReducer`, `useSyncExternalStore` selector).
2. **Its parent re-renders**, and by default all children re-render unless skipped by React Compiler 1.0, `React.memo`, or stable element references (`children`).
3. **A context value it reads changes** ([context patterns](../13-state-management/01-context-patterns-and-performance.md)).

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Render phase computes JSX/VDOM synchronously (or interruptibly in transitions); commit phase applies minimal DOM diffs. |
| **Batching Semantics** | React 18+ automatically batches all `setState` calls inside event handlers, promises, `setTimeout`, and native listeners into one render pass. |
| **StrictMode Behavior** | Development `<StrictMode>` double-invokes render bodies to expose impure renders (like mutating arrays in-place during render). |
| **React Compiler Impact** | React Compiler 1.0 caches JSX elements and derived values per reactive scope, skipping downstream child renders when props have not changed. |

---

## 3. Real-World Code Examples

### Progression: Colocating State & Composition Before Memoization

**Before (Anti-Pattern — page-level state re-renders heavy siblings):**

```tsx
// ✗ Bad: query lives at the top of the page, forcing Chart & Table to re-render on every keystroke
export function AnalyticsPageBad() {
  const [query, setQuery] = useState("");
  return (
    <main>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ExpensiveChart />
      <HugeTable />
    </main>
  );
}
```

**After (Layered — state colocated in `model/` + pure `ui/`):**

```ts
// src/features/analytics/domain/filterMetrics.ts
export interface MetricRow {
  id: string;
  label: string;
  value: number;
}

export function filterMetrics(rows: readonly MetricRow[], query: string): MetricRow[] {
  const normalized = query.trim().toLowerCase();
  if (!normalized) return [...rows];
  return rows.filter((row) => row.label.toLowerCase().includes(normalized));
}
```

```tsx
// src/features/analytics/ui/SearchInput.tsx (UI ONLY: props in, events out)
export interface SearchInputProps {
  value: string;
  onChange: (next: string) => void;
  isPending?: boolean;
}

export function SearchInput({ value, onChange, isPending = false }: SearchInputProps) {
  return (
    <label className="flex items-center gap-2">
      <span className="sr-only">Filter metrics</span>
      <input
        type="search"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Filter metrics..."
        aria-busy={isPending}
      />
    </label>
  );
}
```

```tsx
// src/features/analytics/model/useMetricSearchViewModel.ts
import { useDeferredValue, useState } from "react";
import { filterMetrics, type MetricRow } from "../domain/filterMetrics";

export function useMetricSearchViewModel(rows: readonly MetricRow[]) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const filteredRows = filterMetrics(rows, deferredQuery);
  const isStale = query !== deferredQuery;

  return { query, setQuery, filteredRows, isStale };
}
```

### Lifting Content Up (`children`)

When state *must* live in a wrapper (e.g., scroll position or hover state), pass expensive subtrees as `children` so the parent owns their element identity:

```tsx
// src/shared/ui/ScrollFrame.tsx
import { useState, type ReactNode } from "react";

export function ScrollFrame({ children }: { children: ReactNode }) {
  const [scrollTop, setScrollTop] = useState(0);
  return (
    <div onScroll={(e) => setScrollTop(e.currentTarget.scrollTop)} className="h-96 overflow-auto">
      <div aria-live="polite">Offset: {Math.round(scrollTop)}px</div>
      {children}
    </div>
  );
}
```

```text
Output (Profiler behavior):
Scrolling ScrollFrame updates `scrollTop` and re-renders ScrollFrame,
while `children` keeps the same React element reference and is skipped.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Defining components inside components** | Creates a new function reference every render, causing unmount + remount and losing all DOM/hook state. | Declare all components at module top level. |
| **Using array index or `Math.random()` as `key`** | Unstable keys break reconciliation on insert/reorder or force full remounts. | Use stable domain IDs (`key={row.id}`). |
| **Mirroring derived state with `useEffect` + `setState`** | Forces a redundant second render pass and risks out-of-sync UI. | Derive values directly during render in `model/` using `domain/` helpers. |
| **Mutating props/arrays in-place (`items.sort()`)** | Breaks React immutability and causes React Compiler 1.0 bailouts. | Copy first (`[...items].sort(...)` or `items.toSorted(...)`). |
| **Putting `useTransition` or `useQuery` inside `ui/`** | Violates layer boundaries and couples presentational views to scheduling/data. | Keep transitions and queries in `model/`; pass `isPending` boolean to `ui/`. |
| **High-frequency `setState` on `mousemove` / `scroll`** | Triggers 60–120 React commits/sec for purely visual feedback. | Use `requestAnimationFrame` throttling or a `ref` + CSS custom property. |

---

## 5. React Internals: Beneath the Abstraction

- **Reconciliation & Element Identity**: React compares `prevElement.type === nextElement.type` and `key`. If a wrapper renders `{children}`, `prevProps.children === nextProps.children` by reference, so React bails out of reconciling that subtree immediately.
- **Concurrent Lanes**: `useDeferredValue` and `startTransition` schedule updates on lower-priority **Transition Lanes** rather than the **Sync/Input Lane**. If the user types again, React interrupts the in-progress background render and restarts with the latest keystroke.
- **Hidden Subtrees with `<Activity>` (React 19.2+)**: `<Activity mode={isOpen ? "visible" : "hidden"}>` preserves component state and pre-renders low-priority hidden tabs without blocking visible UI.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes JSX subtrees and intermediate values, turning most "parent re-rendered" cascades into no-ops without manual `React.memo`.
- **When Compiler Cannot Help**: The compiler does **not** reduce DOM size (you still need virtualization for thousands of rows) and does **not** make a 100 ms `domain/` calculation fast (you still need `useDeferredValue`, server pagination, or a Web Worker).
- **CSS `content-visibility: auto`**: For long off-screen DOM sections that must stay mounted, `content-visibility: auto; contain-intrinsic-size: auto 120px;` lets the browser skip layout and paint work.

---

## 7. Accessibility (a11y) & Usability

- **Never Remount Focused Inputs**: Unstable keys or inner-defined components unmount `<input>` elements on every keystroke, kicking keyboard and screen-reader users out of focus.
- **Pending Feedback**: Expose `aria-busy={isStale}` or a subtle status indicator when `useDeferredValue` / `useTransition` is catching up so assistive tech users know results are updating.

---

## 8. Testing & Verification Patterns

```ts
// src/features/analytics/domain/filterMetrics.test.ts
import { describe, expect, it } from "vitest";
import { filterMetrics } from "./filterMetrics";

describe("filterMetrics", () => {
  it("filters case-insensitively without mutating input", () => {
    const input = [
      { id: "1", label: "CPU Usage", value: 42 },
      { id: "2", label: "Memory", value: 70 },
    ];
    expect(filterMetrics(input, "cpu")).toEqual([{ id: "1", label: "CPU Usage", value: 42 }]);
    expect(input).toHaveLength(2);
  });
});
```

```tsx
// src/features/analytics/ui/SearchInput.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { SearchInput } from "./SearchInput";

describe("SearchInput", () => {
  it("calls onChange with typed value", async () => {
    const user = userEvent.setup();
    const onChange = vi.fn();
    render(<SearchInput value="" onChange={onChange} />);
    await user.type(screen.getByRole("searchbox"), "a");
    expect(onChange).toHaveBeenCalledWith("a");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Batching only inside React event handlers | Async callbacks (`setTimeout`, `fetch`) triggered multiple unbatched renders. |
| **React 18** | Automatic batching everywhere; `useTransition` & `useDeferredValue` | Keep urgent input updates separate from expensive list renders. |
| **React 19 (19.2–19.3)** | `<Activity>` (19.2+), React Compiler 1.0 auto-memoization | Drop defensive `useEffect` derived-state sync and redundant `memo` wrappers. |

---

## 10. Security & Hardening

- **Safe Rendering**: Avoid `dangerouslySetInnerHTML` for "performance shortcuts" (e.g., injecting raw HTML strings for large tables); DOM sanitization overhead or XSS risks outweigh any gain—use virtualized JSX instead.
- **No Unbounded DOM Growth**: Render-bombing (rendering 50,000 user-supplied rows) can freeze the tab (client-side DoS); enforce pagination or virtualization in `model/`/`ui/`.

---

## 11. Real-World Case Study

**Scenario**: An e-commerce admin table stutters when toggling a sidebar filter drawer.
- **Root Cause**: Drawer `isOpen` state lived in `AdminPage`, re-rendering 800 table rows on open/close, and each row used an inline `RowBadge` component defined inside `AdminTable`.
- **Fix**: Moved `RowBadge` to module scope, moved `isOpen` into `FilterDrawer` (`model/`), and passed the table as `children` to the layout shell. Re-renders on drawer toggle dropped to only the drawer itself.

---

## 12. Interview Q&A

<details>
<summary>1. Why does passing `children` prevent a wrapper's state change from re-rendering its child tree?</summary>

The JSX `{children}` element is created in the *parent* component. When the wrapper's own state updates, the wrapper re-executes, but `props.children` is still the exact same object reference from the parent's last render, so React skips reconciling it.
</details>

<details>
<summary>2. What is the difference between a slow re-render and a wasted re-render?</summary>

A **wasted** re-render produces identical output (same DOM) when nothing relevant changed. A **slow** re-render takes noticeable CPU time (e.g., > 16 ms) due to heavy computation or huge DOM trees. Only wasted-and-slow or constant-and-large re-renders need optimization.
</details>

<details>
<summary>3. Why is defining a component inside another component a severe performance bug?</summary>

Each render creates a brand-new function reference (`prev.type !== next.type`), so React treats it as a completely different component type—unmounting the old DOM/state and remounting from scratch on every render.
</details>

<details>
<summary>4. When should you use `useDeferredValue` vs. `useTransition`?</summary>

Use `useTransition` when you control the `setState` call (e.g., switching tabs or filter buttons). Use `useDeferredValue` when you receive a value as a prop or from an input and want a derived view to lag behind urgent updates.
</details>

<details>
<summary>5. Why is `useEffect` + `setState` for derived data an anti-pattern?</summary>

It forces React to render with stale derived state, commit, run the effect, and immediately trigger a second render pass—doubling work and risking visual flicker. Derive values directly during render instead.
</details>

<details>
<summary>6. Does React Compiler 1.0 eliminate the need for `useTransition` or virtualization?</summary>

No. React Compiler 1.0 skips unchanged subtrees via memoization, but it cannot speed up an inherently expensive new calculation or shrink 10,000 DOM nodes.
</details>

<details>
<summary>7. How does React 19.2's `<Activity>` help rendering performance?</summary>

`<Activity mode="hidden">` hides a subtree while preserving its state and deprioritizing its updates, avoiding expensive unmount/remount cycles for tabs or off-screen panels.
</details>

<details>
<summary>8. How do you handle 60fps scroll or pointer-driven animations without choking React?</summary>

Keep high-frequency coordinates out of React `useState`; update a DOM `ref` style or CSS custom property inside `requestAnimationFrame`, or use CSS transitions / `motion/react` GPU-composited transforms (`transform`, `opacity`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Colocate Search State</summary>

Refactor a page where `query` state re-renders `<StaticReport />` on every keystroke by moving `query` into a dedicated `SearchPanel` component.

```tsx
// Solution
function SearchPanel({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState("");
  return (
    <input
      value={query}
      onChange={(e) => {
        setQuery(e.target.value);
        onSearch(e.target.value);
      }}
    />
  );
}

export function ReportPage() {
  return (
    <>
      <SearchPanel onSearch={() => {}} />
      <StaticReport />
    </>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Replace Derived `useEffect` State</summary>

Remove `useEffect` + `useState` for `total` and compute it during render.

```tsx
// Solution
export function CartSummary({ prices }: { prices: readonly number[] }) {
  const total = prices.reduce((sum, p) => sum + p, 0);
  return <output>Total: ${total.toFixed(2)}</output>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Lift Expensive Content via `children`</summary>

Create a `HoverHighlight` wrapper that tracks `isHovered` without re-rendering `<ExpensiveCatalog />`.

```tsx
// Solution
import { useState, type ReactNode } from "react";

export function HoverHighlight({ children }: { children: ReactNode }) {
  const [hovered, setHovered] = useState(false);
  return (
    <section
      onMouseEnter={() => setHovered(true)}
      onMouseLeave={() => setHovered(false)}
      className={hovered ? "ring-2 ring-blue-500" : ""}
    >
      {children}
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix Inner Component Remount Bug</summary>

Move `RowItem` out of `UserList` so input focus inside rows is preserved across parent renders.

```tsx
// Solution
function RowItem({ name }: { name: string }) {
  return (
    <li>
      <input defaultValue={name} aria-label={name} />
    </li>
  );
}

export function UserList({ users }: { users: readonly { id: string; name: string }[] }) {
  return (
    <ul>
      {users.map((u) => (
        <RowItem key={u.id} name={u.name} />
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Urgent Input + Deferred Filter in `model/`</summary>

Build a `useDeferredFilter` view-model hook that keeps typing urgent while deferring `domain/` filtering.

```ts
// Solution
import { useDeferredValue, useState } from "react";

export function useDeferredFilter<T>(items: readonly T[], predicate: (item: T, q: string) => boolean) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const results = items.filter((item) => predicate(item, deferredQuery));
  return { query, setQuery, results, isPending: query !== deferredQuery };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Tab Switch with `useTransition`</summary>

Keep `ui/TabBar.tsx` pure and manage `startTransition` inside `model/useTabViewModel.ts`.

```tsx
// Solution
import { useState, useTransition } from "react";

export function useTabViewModel(initialTab: string) {
  const [tab, setTab] = useState(initialTab);
  const [isPending, startTransition] = useTransition();
  const selectTab = (next: string) => startTransition(() => setTab(next));
  return { tab, isPending, selectTab };
}
```
</details>

---

**Navigation:** [← Previous: 00 — Profiling and Measuring](./00-profiling-and-measuring.md) | [Module Index](./README.md) | [Next: 02 — Memoization →](./02-memoization.md)
