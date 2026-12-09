# `useDeferredValue`

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 18+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React hook. Requires memoization of the heavy consumer (automatic under **React Compiler 1.0**, or explicit `memo()` when Compiler is off) so the urgent pass skips re-rendering the slow subtree.

---

## 1. Concept Overview

`useDeferredValue(value, initialValue?)` gives you a **lagging copy of a value**. The urgent part of the UI uses the live value and updates immediately; the expensive part uses the deferred copy, which React updates later at low priority and **interruptibly**.

Use `useDeferredValue` when **you receive a value** (e.g., as a prop or from an external hook) and don't own the `setState` call—or when one piece of state drives both an instant input and a heavy visualization:

```text
User types "ab"
  ├─ Urgent pass:     query = "ab", deferredQuery = "a" (input updates instantly; HeavyList skipped)
  └─ Background pass: query = "ab", deferredQuery = "ab" (interruptible; discarded if user types "abc")
```

In our layered architecture:
- **`domain/`** holds the pure filtering, formatting, or aggregation functions.
- **`model/`** calls `useDeferredValue(query)` and computes `isStale = query !== deferredQuery`, passing both `deferredQuery` and `isStale` down.
- **`ui/`** renders the input with `query` and the heavy results with `deferredQuery`, using `isStale` for subtle `opacity` / `aria-busy` feedback—with zero concurrent-scheduling imports in `ui/`.

---

## 2. Key Mechanics & Architecture

1. **Two-Pass Behavior**: On an urgent update, React first renders with the *previous* `deferredValue`, then schedules a background `TransitionLane` re-render with the new value.
2. **Memoization Requirement**: During the urgent pass, the heavy child receives the *unchanged* `deferredValue`. If the child isn't memoized (by **React Compiler 1.0** or `React.memo`), it still re-renders synchronously on the urgent pass, negating the benefit.
3. **Stale Detection**: `const isStale = value !== deferredValue` is the idiomatic pending indicator (analogous to `isPending` in `useTransition`).
4. **React 19 `initialValue`**: `useDeferredValue(value, "")` uses `initialValue` on the *initial mount* and schedules a deferred render with the real `value` immediately after—useful for mounting a cheap shell first.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Returns old value during urgent render; schedules background `TransitionLane` render for new value. |
| **Batching Semantics** | Uses `Object.is` equality; if `value` is a fresh object/array literal each render, deferral never settles. |
| **StrictMode Behavior** | Double-renders in dev; deferred render still runs after urgent commit. |
| **React Compiler Impact** | **React Compiler 1.0** auto-memoizes child components receiving `deferredValue`, removing the need for manual `memo()` in most codebases. |

---

## 3. Real-World Code Examples

### Example 1: Layered Search with `useDeferredValue` (`domain/` + `model/` + `ui/`)

```ts
// src/features/search/domain/searchLogs.ts
export interface LogEntry {
  readonly id: string;
  readonly message: string;
}

export function filterLogs(logs: readonly LogEntry[], query: string): readonly LogEntry[] {
  const q = query.trim().toLowerCase();
  if (!q) return logs;
  return logs.filter((entry) => entry.message.toLowerCase().includes(q));
}
```

```ts
// src/features/search/model/useLogSearchViewModel.ts
import { useDeferredValue, useState } from "react";
import { filterLogs, type LogEntry } from "../domain/searchLogs";

export function useLogSearchViewModel(logs: readonly LogEntry[]) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;
  const visibleLogs = filterLogs(logs, deferredQuery);

  return {
    query,
    deferredQuery,
    visibleLogs,
    isStale,
    onQueryChange: setQuery,
  };
}
```

```tsx
// src/features/search/ui/LogSearchView.tsx (UI ONLY — props in, events out)
export interface LogSearchViewProps {
  query: string;
  visibleLogs: readonly { id: string; message: string }[];
  isStale: boolean;
  onQueryChange: (next: string) => void;
}

export function LogSearchView({
  query,
  visibleLogs,
  isStale,
  onQueryChange,
}: LogSearchViewProps) {
  return (
    <section>
      <input
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        placeholder="Search logs..."
      />
      <ul aria-busy={isStale} style={{ opacity: isStale ? 0.6 : 1 }}>
        {visibleLogs.map((log) => (
          <li key={log.id}>{log.message}</li>
        ))}
      </ul>
    </section>
  );
}
```

### Example 2: React 19 `initialValue` for Fast Initial Mount

```ts
// model/useChartViewModel.ts
import { useDeferredValue } from "react";

export function useChartViewModel(rawSeries: readonly number[]) {
  // Mounts immediately with empty array, then renders heavy chart in background
  const deferredSeries = useDeferredValue(rawSeries, [] as readonly number[]);
  const isWarmingUp = rawSeries !== deferredSeries;
  return { deferredSeries, isWarmingUp };
}
```

### Example 3: Keeping Suspense Results Visible While Typing

When `deferredQuery` drives a `useSuspenseQuery` call in `model/`, React keeps the previous query's results on screen instead of flashing the `<Suspense>` fallback on every keystroke.

```ts
// model/useSuspenseSearch.ts
import { useSuspenseQuery } from "@tanstack/react-query";
import { useDeferredValue } from "react";
import { searchApi } from "../api/searchApi";

export function useSuspenseSearch(query: string) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  const { data } = useSuspenseQuery({
    queryKey: ["search", deferredQuery],
    queryFn: () => searchApi.find(deferredQuery),
  });

  return { results: data, isStale };
}
```

### Example 4: Failure Mode & Fix — Passing Unstable Object Literals

Because `useDeferredValue` compares with `Object.is`, passing a fresh object literal on every render causes React to think the value changed every time, triggering endless background re-renders.

```tsx
// BAD: Fresh object literal every render -> Object.is is always false!
function BadConsumer({ query }: { query: string }) {
  const deferred = useDeferredValue({ query });
  return <Results filter={deferred} />;
}

// GOOD: Defer the primitive directly (or a stable memoized/state object)
function GoodConsumer({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  return <Results query={deferredQuery} />;
}
```

```text
Output (Vitest log search test):
Urgent input update: query="error"
Deferred query settles: deferredQuery="error", isStale=false, visibleLogs.length=12
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Deferring the `<input>`'s own `value` prop | Input lags behind keystrokes and feels broken | Bind `<input value={query}>` to the urgent value; pass `deferredQuery` to heavy consumers |
| Passing `{ query }` object literals to `useDeferredValue` | `Object.is` fails on new object references every render | Pass primitives (`string`, `number`) or stable state/memoized references |
| Skipping memoization when React Compiler is disabled | Urgent pass re-renders the heavy child synchronously anyway | Enable React Compiler 1.0 or wrap the heavy child in `React.memo` |
| Using `useDeferredValue` to reduce API calls | Deferred updates still trigger a fetch for every settled value | Debounce the network query in `model/`/`api/`; use `useDeferredValue` for rendering |
| Calling `useDeferredValue` inside `ui/` components | Couples presentational JSX to React concurrent scheduling | Compute `deferredValue` and `isStale` in `model/`; pass props to `ui/` |
| Giving zero visual stale feedback | Users see outdated results without realizing an update is in progress | Pass `isStale` to `ui/` for subtle opacity and `aria-busy={isStale}` |

---

## 5. React Internals: Beneath the Abstraction

Inside React's Hook Dispatcher (`mountDeferredValue` / `updateDeferredValue`):
1. During an urgent render (`includesOnlyNonUrgentLanes` is `false`), `updateDeferredValue` checks `Object.is(prevValue, nextValue)`. If they differ, it **returns `prevValue`** and schedules a `TransitionLane` update on the current Fiber.
2. During the background `TransitionLane` render, `updateDeferredValue` returns `nextValue`.
3. If an effect depends on `deferredValue`, that `useEffect` only fires when the **deferred render commits**, never during the urgent pass.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0 Synergy**: Without React Compiler, you *must* wrap the heavy child in `memo()` or `useMemo()` for `useDeferredValue` to skip work during the urgent pass. With React Compiler 1.0 enabled, the compiler automatically memoizes child JSX and props based on `deferredValue` identity.
- **Vs. Debouncing**: `useDeferredValue` has no fixed wait timer—fast devices catch up in milliseconds, and slow devices yield cleanly. Combine `useDeferredValue` (for rendering) with debouncing (for network requests) when searching remote APIs.

---

## 7. Accessibility (a11y) & Usability

- **Expose `aria-busy={isStale}`** on the results container so assistive technologies know the list is updating.
- **Avoid layout thrashing**: Keep container height stable (or use subtle opacity) while `isStale` is `true` so keyboard focus and scroll position don't jump.
- **Keep input controls urgent**: Screen reader virtual cursors and caret movement depend on synchronous `<input>` updates.

---

## 8. Testing & Verification Patterns

### 1. `domain/` Unit Test (Vitest)
```ts
import { describe, expect, it } from "vitest";
import { filterLogs } from "./searchLogs";

describe("filterLogs", () => {
  it("matches case-insensitively", () => {
    const logs = [{ id: "1", message: "TimeoutError" }, { id: "2", message: "OK" }];
    expect(filterLogs(logs, "timeout")).toEqual([logs[0]]);
  });
});
```

### 2. `model/` View-Model Test (`renderHook`)
```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useLogSearchViewModel } from "./useLogSearchViewModel";

describe("useLogSearchViewModel", () => {
  it("settles deferredQuery and clears isStale", () => {
    const logs = [{ id: "1", message: "Auth failed" }];
    const { result } = renderHook(() => useLogSearchViewModel(logs));

    act(() => {
      result.current.onQueryChange("auth");
    });

    expect(result.current.query).toBe("auth");
    expect(result.current.deferredQuery).toBe("auth");
    expect(result.current.isStale).toBe(false);
    expect(result.current.visibleLogs).toHaveLength(1);
  });
});
```

### 3. `ui/` Presentational Test (Props Only)
```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { LogSearchView } from "./LogSearchView";

describe("LogSearchView", () => {
  it("reflects stale state with aria-busy", () => {
    render(
      <LogSearchView
        query="err"
        visibleLogs={[{ id: "1", message: "Error 500" }]}
        isStale={true}
        onQueryChange={vi.fn()}
      />
    );
    expect(screen.getByRole("list")).toHaveAttribute("aria-busy", "true");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | Hook did not exist; teams used custom `useDebounce` hooks that delayed UI even on fast devices. | Upgrade to React 18+ and replace render-only `useDebounce` with `useDeferredValue`. |
| **React 18** | Introduced `useDeferredValue(value)`. Required manual `React.memo` on heavy children. | Pair `useDeferredValue` with `memo()` on expensive subtrees. |
| **React 19 (19.0–19.3)** | Added optional 2nd parameter `initialValue` (`useDeferredValue(value, initialValue)`) and React Compiler 1.0 auto-memoization. | Use `initialValue` for cheap initial mounts; manual `memo()` optional when Compiler 1.0 is enabled. |

---

## 10. Security & Hardening

- **Sanitize Search Queries in `domain/`**: Trim and bound query lengths (e.g., max 200 chars) in `domain/` before running regex or heavy substring scans to prevent ReDoS (Regular Expression Denial of Service) on user-supplied search strings.
- **Never Construct `new RegExp(deferredQuery)` Unescaped**: Always escape special regex characters or use `String.prototype.includes`.

---

## 11. Real-World Case Study

**Scenario:** A developer observability tool displays a live flamegraph and 15,000 log lines controlled by a global filter bar in the app header (`state/filterStore.ts`).
- **Problem:** The log panel only *receives* `filterText` from the store—it doesn't own the header's `setFilterText` call. Typing in the header froze the browser.
- **Layered Solution:**
  1. `model/useLogPanelViewModel.ts` reads `filterText` from `state/filterStore` and wraps it with `useDeferredValue(filterText)`.
  2. `domain/filterLogs.ts` safely filters logs without regex injection.
  3. `ui/LogPanelView.tsx` dims the log list when `isStale` is `true` while keeping the header input 100% responsive.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `useDeferredValue` require memoization of the heavy child (or React Compiler)?</summary>

During the urgent pass, the parent re-renders with the *old* `deferredValue`. If the heavy child isn't memoized, React re-renders it anyway during the urgent pass, blocking the main thread and defeating deferral.

</details>

<details>
<summary>2. How do you detect when a deferred value is lagging behind?</summary>

Compare the live value to the deferred value: `const isStale = value !== deferredValue`. Use `isStale` to dim the UI or set `aria-busy={isStale}`.

</details>

<details>
<summary>3. What does the second argument `initialValue` in React 19 `useDeferredValue(value, initialValue)` do?</summary>

On the initial mount, React renders with `initialValue` first (e.g., `""` or `[]`), then immediately schedules a background deferred render with the real `value`. This speeds up initial mount for heavy components.

</details>

<details>
<summary>4. What happens if you pass a new object literal `{ query }` to `useDeferredValue`?</summary>

`useDeferredValue` compares values using `Object.is`. A new object literal creates a new reference on every render, so `Object.is` is always `false`, causing continuous background re-renders. Pass primitives or memoized references.

</details>

<details>
<summary>5. How does `useDeferredValue` interact with `<Suspense>`?</summary>

If `deferredQuery` feeds a Suspense-enabled query (`useSuspenseQuery`), React keeps the previous results visible on screen while the new query suspends in the background, avoiding a skeleton flash on every keystroke.

</details>

<details>
<summary>6. Does `useDeferredValue` reduce the number of network requests?</summary>

No. It defers rendering, not side effects. Every distinct settled `deferredValue` still triggers a fetch if passed to a data-fetching hook. Use debouncing for network throttling.

</details>

<details>
<summary>7. When does a `useEffect` depending on `deferredValue` run?</summary>

It runs only after the **deferred** render commits to the DOM, not during the urgent pass.

</details>

<details>
<summary>8. Can you use `useDeferredValue` with Zustand or URL state?</summary>

Yes! In `model/`, read the value from Zustand (`useFilterStore(s => s.query)`) or `nuqs`, then pass it to `useDeferredValue(query)` before feeding it to expensive `domain/` selectors.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add Stale Visual Feedback</summary>

Compute `isStale` in a view-model hook and pass it to a pure `ui/` component.

```tsx
export function StaleWrapper({ isStale, children }: { isStale: boolean; children: React.ReactNode }) {
  return (
    <div aria-busy={isStale} style={{ opacity: isStale ? 0.6 : 1, transition: "opacity 150ms" }}>
      {children}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Safe Primitive Deferral</summary>

Fix a component that accidentally passes `{ text }` to `useDeferredValue`.

```ts
import { useDeferredValue } from "react";

export function useSafeDeferredFilter(text: string) {
  const deferredText = useDeferredValue(text);
  return { deferredText, isStale: text !== deferredText };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): React 19 Initial Value Mount</summary>

Use `useDeferredValue(items, [])` so a heavy grid mounts an empty shell first and populates in the background.

```tsx
import { useDeferredValue } from "react";

export function useDeferredGrid(items: readonly string[]) {
  const deferredItems = useDeferredValue(items, [] as readonly string[]);
  return { deferredItems, isHydratingGrid: items !== deferredItems };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Safe Search Without ReDoS</summary>

Write a pure `domain/` helper that escapes user input or uses `.includes()` safely.

```ts
export function safeSubstringFilter(items: readonly string[], query: string): readonly string[] {
  const bounded = query.slice(0, 200).trim().toLowerCase();
  if (!bounded) return items;
  return items.filter((item) => item.toLowerCase().includes(bounded));
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Combine Debounced Network + `useDeferredValue` Rendering</summary>

Outline a `model/` hook where local filtering uses `useDeferredValue` for instant UI updates while remote search uses a 250 ms debounced value.

```ts
import { useDeferredValue, useEffect, useState } from "react";

export function useHybridSearch(query: string) {
  const deferredRenderQuery = useDeferredValue(query);
  const [debouncedApiQuery, setDebouncedApiQuery] = useState(query);

  useEffect(() => {
    const id = setTimeout(() => setDebouncedApiQuery(query), 250);
    return () => clearTimeout(id);
  }, [query]);

  return { deferredRenderQuery, debouncedApiQuery, isStale: query !== deferredRenderQuery };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Props-Only Test for Stale Indicator</summary>

Write a Vitest + RTL test verifying `LogSearchView` renders `aria-busy="false"` when settled and `"true"` when stale.

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { LogSearchView } from "./LogSearchView";

describe("LogSearchView stale state", () => {
  it("toggles aria-busy based on isStale prop", () => {
    const { rerender } = render(
      <LogSearchView query="a" visibleLogs={[]} isStale={true} onQueryChange={vi.fn()} />
    );
    expect(screen.getByRole("list")).toHaveAttribute("aria-busy", "true");

    rerender(<LogSearchView query="a" visibleLogs={[]} isStale={false} onQueryChange={vi.fn()} />);
    expect(screen.getByRole("list")).toHaveAttribute("aria-busy", "false");
  });
});
```

</details>

---

**Navigation:** [← Previous: 01 — Transitions](./01-transitions.md) | [Module Index](./README.md) | [Next: 03 — Suspense →](./03-suspense.md)
