# Memoization

- **Topic**: `14-performance`
- **React version**: React 19+ (React Compiler 1.0, `useEffectEvent` 19.2+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: With **React Compiler 1.0** enabled, manual `React.memo`, `useMemo`, and `useCallback` are **no longer the default**—the compiler auto-memoizes values, callbacks, and JSX. Use manual memoization only as a targeted escape hatch or in compiler-disabled codebases.

---

## 1. Concept Overview

Memoization caches a computation or reference so React does not redo work when inputs are unchanged. Historically, React offered three manual primitives:
- **`React.memo`**: skips re-rendering a component if shallow-compared props are identical (`Object.is`).
- **`useMemo`**: caches a computed value or object reference across renders.
- **`useCallback`**: caches a function reference across renders (`useMemo(() => fn, deps)`).

```text
React Compiler 1.0 ON (Default in modern React 19.3 + Vite 8):
  Write plain JS/TS ──► Compiler emits fine-grained `_c()` cache slots automatically
  Manual `useMemo`/`useCallback` ──► Only for profiled escape hatches or effect deps

React Compiler OFF (Legacy / opted-out files):
  Manual chain required: parent `useMemo` + `useCallback` ──► child `React.memo`
  (Break any single link and `React.memo` silently does nothing.)
```

In our layered architecture:
- **`domain/`** has pure, deterministic functions (no React hooks).
- **`model/`** is where targeted `useMemo` / `useCallback` escape hatches live if a profiler trace proves a calculation or reference needs explicit stabilization.
- **`ui/`** stays clean presentational JSX—never cluttering `ui/` components with defensive `useCallback` wrappers when React Compiler 1.0 handles them.

---

## 2. Key Mechanics & Architecture

### How Manual Memoization Works (When Used)

1. **`React.memo(Component)`**: Runs `Object.is(prevProp, nextProp)` for every prop. If any prop is a freshly created object/array/function/JSX element and the parent is **not** compiled by React Compiler, `React.memo` fails and re-renders anyway.
2. **`useMemo(() => compute(), [deps])`**: Reuses the cached result if all `deps` match by `Object.is`. React treats `useMemo` as a performance hint, not a semantic guarantee.
3. **`useCallback(fn, [deps])`**: Preserves the function identity so `React.memo` children or `useEffect` dependency arrays do not see a new function every render.

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | `useMemo` / `useCallback` execute during the **render phase**; `React.memo` comparison runs during reconciliation before entering the child render. |
| **Batching Semantics** | Memoization caches persist per Fiber node across batched and concurrent renders (though React may discard caches for off-screen/unmounted trees). |
| **StrictMode Behavior** | Dev `<StrictMode>` invokes `useMemo` factory functions twice to catch impure calculations; production runs once. |
| **React Compiler Impact** | React Compiler 1.0 replaces almost all manual `memo`/`useMemo`/`useCallback` with automatic statement-level reactive scopes (`_c()`), while remaining 100% backward-compatible with existing manual calls. |

---

## 3. Real-World Code Examples

### Modern React 19.3 + Compiler 1.0 (Idiomatic Default)

With React Compiler 1.0 enabled, clean layered code gets fine-grained memoization automatically without boilerplate:

```ts
// src/features/projects/domain/projectFilter.ts
export interface Project {
  id: string;
  name: string;
  archived: boolean;
}

export function getActiveProjects(projects: readonly Project[], query: string): Project[] {
  const q = query.trim().toLowerCase();
  return projects.filter((p) => !p.archived && p.name.toLowerCase().includes(q));
}
```

```tsx
// src/features/projects/ui/ProjectRow.tsx (UI ONLY — no manual memo needed with Compiler 1.0)
export interface ProjectRowProps {
  id: string;
  name: string;
  isSelected: boolean;
  onSelect: (id: string) => void;
}

export function ProjectRow({ id, name, isSelected, onSelect }: ProjectRowProps) {
  return (
    <li>
      <button
        type="button"
        aria-pressed={isSelected}
        onClick={() => onSelect(id)}
      >
        {name}
      </button>
    </li>
  );
}
```

### Targeted Manual Escape Hatch (When Compiler Is Off or Controlling Effect Deps)

When you must stabilize a value for a non-compiled third-party library or an explicit `useEffect` dependency:

```tsx
// src/features/projects/model/useProjectSelection.ts
import { useCallback, useMemo, useState } from "react";
import { getActiveProjects, type Project } from "../domain/projectFilter";

export function useProjectSelection(projects: readonly Project[], query: string) {
  const [selectedId, setSelectedId] = useState<string | null>(null);

  // Targeted escape hatch: only if profiling shows getActiveProjects > ~1ms on large lists
  const visibleProjects = useMemo(
    () => getActiveProjects(projects, query),
    [projects, query]
  );

  // Stable identity via functional/primitive state setter (zero deps needed)
  const selectProject = useCallback((id: string) => {
    setSelectedId(id);
  }, []);

  return { visibleProjects, selectedId, selectProject };
}
```

### Failure Mode: Stale Closure vs. `useEffectEvent` (React 19.2+)

```tsx
// ✗ Failure Mode: missing dependency causes stale `draft` inside callback
// const save = useCallback(() => api.save(draft), []);

// ✓ Modern React 19.2+: `useEffectEvent` reads latest state inside effects without re-running them
import { useEffect, useEffectEvent } from "react";

export function useAutoSaveEffect(draft: string, intervalMs: number, onSave: (d: string) => void) {
  const onTick = useEffectEvent(() => {
    onSave(draft);
  });

  useEffect(() => {
    const id = setInterval(onTick, intervalMs);
    return () => clearInterval(id);
  }, [intervalMs]); // `draft` and `onSave` do NOT reset the interval
}
```

```text
Output (Behavior):
Changing `draft` updates what `onTick` reads without tearing down or restarting `setInterval`.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Sprinkling `useCallback`/`useMemo` everywhere in Compiler 1.0 apps** | Adds noise and dependency bugs for zero extra benefit over Compiler 1.0. | Write idiomatic JS; let React Compiler 1.0 handle memoization. |
| **`React.memo` with inline object/JSX `children` (Compiler off)** | New object/element reference fails shallow `Object.is` check on every render. | Restructure with `children` slot, stabilize props, or enable React Compiler. |
| **Silencing `react-hooks/exhaustive-deps` warnings** | Creates stale closures that read outdated state or props. | Keep deps honest, use functional updaters, or use `useEffectEvent`. |
| **Treating `useMemo` as a semantic guarantee** | React may evict memoized caches in future concurrent/offscreen features. | Ensure code remains 100% correct if `useMemo` re-runs on every render. |
| **Deep equality in custom `memo(Comp, areEqual)`** | Deep-comparing large objects can cost more than rendering the component. | Pass primitive props or stable domain IDs instead. |
| **Putting `useMemo` around trivial math (`a + b`)** | Hook allocation + dependency comparison exceeds the calculation cost. | Compute trivial expressions inline. |

---

## 5. React Internals: Beneath the Abstraction

- **Hook Linked List**: Each `useMemo` / `useCallback` stores `[memoizedValue, deps]` on the component's Fiber `memoizedState` linked list and compares `deps` sequentially with `Object.is`.
- **Compiler `_c()` Slots**: React Compiler 1.0 skips hook linked-list overhead and dependency-array allocations by storing cached values in a flat array `const $ = _c(N)` on the Fiber, checking `if ($[0] !== dep)` directly.
- **Context Bypasses `React.memo`**: Even if a component is wrapped in `React.memo` and receives zero changing props, updating a Context it consumes via `use(MyContext)` / `useContext` still triggers a re-render.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes at sub-component granularity (reactive scopes), which is strictly *more* fine-grained than `React.memo` (whole-component boundary).
- **ESLint Integration**: Use `eslint-plugin-react-hooks` (`^7.1.1`) recommended preset, which includes React Compiler diagnostics (`useMemo`/`useCallback` dependency preservation and Rules of React checks).
- **Bundle Impact**: Removing hundreds of manual `useCallback`/`useMemo` calls shrinks source size slightly, while compiled `_c()` checks are tiny inline conditionals.

---

## 7. Accessibility (a11y) & Usability

- **Never Break Focus with Unstable Callbacks in Effects**: If an unstable callback is in a `useEffect` that manages `element.focus()` or traps focus, every parent render re-triggers focus jumping. Stabilize with `useEffectEvent` or `useCallback`.
- **Aria-Pressed / State Sync**: Ensure `React.memo` custom comparators never ignore accessibility props like `aria-pressed`, `aria-expanded`, or `disabled`, or assistive tech will announce stale state.

---

## 8. Testing & Verification Patterns

```ts
// src/features/projects/domain/projectFilter.test.ts
import { describe, expect, it } from "vitest";
import { getActiveProjects } from "./projectFilter";

describe("getActiveProjects", () => {
  it("excludes archived projects and matches query", () => {
    const projects = [
      { id: "1", name: "Alpha", archived: false },
      { id: "2", name: "Beta", archived: true },
    ];
    expect(getActiveProjects(projects, "a")).toEqual([{ id: "1", name: "Alpha", archived: false }]);
  });
});
```

```ts
// src/features/projects/model/useProjectSelection.test.ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useProjectSelection } from "./useProjectSelection";

describe("useProjectSelection", () => {
  it("keeps selectProject reference stable across selections", () => {
    const projects = [{ id: "1", name: "Alpha", archived: false }];
    const { result, rerender } = renderHook(
      ({ q }) => useProjectSelection(projects, q),
      { initialProps: { q: "" } }
    );
    const firstFn = result.current.selectProject;
    act(() => result.current.selectProject("1"));
    rerender({ q: "al" });
    expect(result.current.selectProject).toBe(firstFn);
    expect(result.current.selectedId).toBe("1");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `React.memo`, `useMemo`, `useCallback` required for render skipping | Fragile chains; `exhaustive-deps` lint rule was critical. |
| **React 18** | Same manual APIs; concurrent rendering could discard offscreen caches | Never rely on `useMemo` for one-time side effects or semantic state. |
| **React 19 (19.2–19.3)** | **React Compiler 1.0** auto-memoization; `useEffectEvent` (19.2+) | Stop writing defensive `useMemo`/`useCallback` by default; reserve for measured escape hatches. |

---

## 10. Security & Hardening

- **No Shared Mutable Caches**: Never store user-specific or sensitive values in module-level `Map` caches outside React's Fiber tree during SSR—they can leak across requests. `useMemo` and React Compiler `_c()` slots are scoped per Fiber instance.

---

## 11. Real-World Case Study

**Scenario**: A team migrating to React 19.3 + React Compiler 1.0 had 400+ manual `useCallback` wrappers in `ui/` components, some with suppressed `exhaustive-deps` warnings causing stale form submissions.
- **Fix**: Enabled `eslint-plugin-react-hooks` v7 compiler rules, removed defensive `useMemo`/`useCallback` from `ui/` components, fixed two prop-mutation bugs flagged by the linter, and kept `useMemo` only in one `model/` hook computing a large CSV aggregation.

---

## 12. Interview Q&A

<details>
<summary>1. How does React Compiler 1.0 change best practices around `useMemo` and `useCallback`?</summary>

With React Compiler 1.0 enabled, manual `useMemo`, `useCallback`, and `React.memo` are no longer the default. The compiler automatically memoizes values, callbacks, and JSX at statement granularity. Manual memoization is now a targeted escape hatch for measured bottlenecks or explicit effect dependency control.
</details>

<details>
<summary>2. Why does `React.memo` silently fail when a parent passes an inline object or callback (without Compiler)?</summary>

`React.memo` compares props shallowly with `Object.is`. Inline `{}` or `() => {}` creates a brand-new reference on every parent render, so `Object.is(prev, next)` returns `false` and the child still re-renders.
</details>

<details>
<summary>3. Why is `useCallback` useless on its own?</summary>

`useCallback` only preserves a function's reference identity. If the child is not wrapped in `React.memo` (or compiled) and the function is not in a dependency array, the child still re-renders and pays extra hook overhead for nothing.
</details>

<details>
<summary>4. What is the difference between `useMemo` and `useRef` for caching?</summary>

`useMemo` is an optimization hint whose cache React is free to discard, and it recomputes when dependencies change. `useRef` is a mutable container that persists for the component's entire lifetime and never triggers re-renders.
</details>

<details>
<summary>5. How do you solve stale closures without destabilizing an effect?</summary>

In React 19.2+, wrap the callback logic in `useEffectEvent` so it always reads the latest props/state without appearing in the `useEffect` dependency array.
</details>

<details>
<summary>6. Does `React.memo` prevent re-renders triggered by Context changes?</summary>

No. When a Context value changes, every component consuming that Context re-renders regardless of `React.memo`.
</details>

<details>
<summary>7. Why should custom `React.memo` comparators be used sparingly?</summary>

If you forget to compare a new prop (like `disabled` or `aria-label`), the UI becomes stale and buggy; and if the comparator does deep equality checks, it can be slower than rendering.
</details>

<details>
<summary>8. Can `useMemo` be used to run a side effect once on mount?</summary>

No. `useMemo` runs during render, can be invoked twice in `<StrictMode>`, and is not guaranteed to retain its cache. Use `useEffect` (or an event handler / loader) for side effects.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Remove Redundant `useCallback` in a Compiler-Enabled `ui/` Component</summary>

Clean up unnecessary manual memoization in a pure presentational button list.

```tsx
// Solution (Idiomatic React 19.3 + Compiler 1.0)
export function ActionBar({ ids, onTrigger }: { ids: readonly string[]; onTrigger: (id: string) => void }) {
  return (
    <div>
      {ids.map((id) => (
        <button key={id} type="button" onClick={() => onTrigger(id)}>
          Run {id}
        </button>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Stabilize a State Updater Callback</summary>

Write a `useCallback` handler that appends an item without depending on `items`.

```tsx
// Solution
const addItem = useCallback((item: string) => {
  setItems((prev) => [...prev, item]);
}, []);
```
</details>

<details>
<summary>Exercise 3 (Medium): Fix a Broken `React.memo` Chain (Compiler-Off Scenario)</summary>

Fix `Parent` and `Row` so clicking `Increment` does not re-render `Row`.

```tsx
// Solution
import { memo, useCallback, useState } from "react";

const Row = memo(function Row({ label, onClick }: { label: string; onClick: () => void }) {
  return <button type="button" onClick={onClick}>{label}</button>;
});

export function Parent() {
  const [count, setCount] = useState(0);
  const handleRowClick = useCallback(() => {}, []);
  return (
    <>
      <button type="button" onClick={() => setCount((c) => c + 1)}>{count}</button>
      <Row label="Static" onClick={handleRowClick} />
    </>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Replace a Stale-Closure Ref Hack with `useEffectEvent`</summary>

Refactor a polling `useEffect` to read the latest `endpoint` without restarting the timer.

```tsx
// Solution
import { useEffect, useEffectEvent } from "react";

export function usePoller(endpoint: string, intervalMs: number, onData: (d: unknown) => void) {
  const poll = useEffectEvent(async () => {
    const res = await fetch(endpoint);
    onData(await res.json());
  });

  useEffect(() => {
    const id = setInterval(poll, intervalMs);
    return () => clearInterval(id);
  }, [intervalMs]);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Targeted `useMemo` Escape Hatch in `model/`</summary>

Build a `useRankedItemsViewModel` hook that computes a sorted list only when `items` or `sortOrder` changes, ignoring unrelated `highlightId` updates.

```ts
// Solution
import { useMemo, useState } from "react";

export function useRankedItemsViewModel(items: readonly { id: string; score: number }[]) {
  const [sortOrder, setSortOrder] = useState<"asc" | "desc">("desc");
  const [highlightId, setHighlightId] = useState<string | null>(null);

  const ranked = useMemo(() => {
    return [...items].sort((a, b) => (sortOrder === "asc" ? a.score - b.score : b.score - a.score));
  }, [items, sortOrder]);

  return { ranked, sortOrder, setSortOrder, highlightId, setHighlightId };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest Stability Test for a View-Model Hook</summary>

Verify that `ranked` retains referential identity when `setHighlightId` is called.

```ts
// Solution
import { act, renderHook } from "@testing-library/react";
import { expect, it } from "vitest";
import { useRankedItemsViewModel } from "./useRankedItemsViewModel";

it("preserves ranked reference on highlightId change", () => {
  const items = [{ id: "a", score: 10 }, { id: "b", score: 20 }];
  const { result } = renderHook(() => useRankedItemsViewModel(items));
  const initialRanked = result.current.ranked;
  act(() => result.current.setHighlightId("a"));
  expect(result.current.ranked).toBe(initialRanked);
});
```
</details>

---

**Navigation:** [← Previous: 01 — Rendering Performance](./01-rendering-performance.md) | [Module Index](./README.md) | [Next: 03 — Code Splitting and Lazy Loading →](./03-code-splitting-and-lazy-loading.md)
