# Concurrent Rendering

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 18+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Concurrent scheduling is built into `react-dom` and `scheduler` in React 19. React Compiler 1.0 assumes render purity; impure renders break both concurrent interruption and compiler auto-memoization.

---

## 1. Concept Overview

"Concurrent React" sounds like multithreading, but **JavaScript is still single-threaded**. What changed in React 18 and matured through React 19.3 is that React can **pause, resume, restart, or abandon a render in progress** instead of running every render synchronously to completion.

Before concurrent rendering, once React started rendering a 5,000-row list, the main thread stayed blocked until the entire tree finished. Keystrokes, clicks, and paint frames had to wait:

```text
Blocking:    [───────────── render list (200 ms) ─────────────]  input frozen
Concurrent:  [render slice][yield][render slice][yield]…
                              ▲ browser handles input / paints here
             urgent update arrives ──► abandon in-progress slice, render urgent first
```

In our layered architecture:
- **`domain/`** holds pure data transformations (sorting, filtering, calculations) that must remain side-effect free.
- **`api/`** and **`state/`** manage async server data and external stores (using `useSyncExternalStore` to prevent tearing).
- **`model/`** schedules non-urgent transitions (`startTransition`, `useDeferredValue`) and coordinates `Suspense`.
- **`ui/`** stays purely presentational (props in, events out) and strictly pure during render.

---

## 2. Key Mechanics & Architecture

Concurrent rendering is **opt-in per update**, not a global mode. Calling `createRoot` enables the concurrent scheduler, but updates remain urgent (synchronous-feeling) unless you mark them as non-urgent with `startTransition`, `useDeferredValue`, or `Suspense`.

| Priority Class | Examples | Scheduling Behavior |
|---|---|---|
| **Urgent (Sync / Discrete)** | Typing in an `<input>`, clicking a button, hover states | Rendered immediately; never interrupted by transitions |
| **Non-Urgent (Transition)** | Filtering a large table, switching heavy tabs, route navigation | Time-sliced (~5 ms yields); interrupted and restarted if urgent work arrives |

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Render phase is interruptible and may execute multiple times; Commit phase is synchronous and atomic. |
| **Batching Semantics** | Automatic batching across all contexts (React events, `setTimeout`, `Promise`, native listeners). Use `flushSync` only as a rare escape hatch. |
| **StrictMode Behavior** | Double-invokes component render bodies and pure initializers in development to expose impure renders before concurrent interruption does. |
| **React Compiler Impact** | React Compiler 1.0 caches render outputs based on static data-flow analysis; side effects or prop mutations during render cause subtle stale-cache bugs. |

---

## 3. Real-World Code Examples

### Example 1: Basic Concurrent Root & Automatic Batching

In React 19, legacy `ReactDOM.render` is removed; `createRoot` is universal and batches updates even inside async callbacks.

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

```tsx
// Automatic batching in async callbacks (1 render, not 2)
setTimeout(() => {
  setCount((c) => c + 1);
  setFlag((f) => !f);
}, 1000);
```

### Example 2: Pure `domain/` + `model/` + `ui/` Filter Architecture

Keeping heavy filtering pure in `domain/` lets `model/` schedule it concurrently while `ui/` stays pure.

```ts
// src/features/catalog/domain/filterItems.ts
export interface CatalogItem {
  readonly id: string;
  readonly name: string;
  readonly category: string;
}

export function filterCatalog(
  items: readonly CatalogItem[],
  query: string
): readonly CatalogItem[] {
  const normalized = query.trim().toLowerCase();
  if (!normalized) return items;
  return items.filter((item) => item.name.toLowerCase().includes(normalized));
}
```

```ts
// src/features/catalog/model/useCatalogViewModel.ts
import { useState, useTransition } from "react";
import { filterCatalog, type CatalogItem } from "../domain/filterItems";

export function useCatalogViewModel(allItems: readonly CatalogItem[]) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState<readonly CatalogItem[]>(allItems);
  const [isPending, startTransition] = useTransition();

  function handleQueryChange(nextQuery: string) {
    setQuery(nextQuery); // Urgent: input stays instant
    startTransition(() => {
      setFiltered(filterCatalog(allItems, nextQuery)); // Interruptible
    });
  }

  return { query, filtered, isPending, onQueryChange: handleQueryChange };
}
```

```tsx
// src/features/catalog/ui/CatalogView.tsx (UI ONLY — zero domain/model imports)
export interface CatalogViewProps {
  query: string;
  items: readonly { id: string; name: string }[];
  isPending: boolean;
  onQueryChange: (next: string) => void;
}

export function CatalogView({ query, items, isPending, onQueryChange }: CatalogViewProps) {
  return (
    <section aria-busy={isPending}>
      <input
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        placeholder="Filter catalog..."
      />
      <ul style={{ opacity: isPending ? 0.6 : 1 }}>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

### Example 3: Failure Mode & Fix — Impure Render Under Interruption

If a render mutates props or triggers analytics, an interrupted render fires side effects for UI that never commits.

```tsx
// BAD: Mutates input array and fires analytics during render
function BadList({ items }: { items: { id: string; score: number }[] }) {
  analytics.track("list_viewed"); // Fires multiple times or on abandoned renders
  items.sort((a, b) => b.score - a.score); // Mutates prop array!
  return <ul>{items.map((i) => <li key={i.id}>{i.score}</li>)}</ul>;
}

// GOOD: Pure copy in domain/ or model/, side effects in useEffect/handlers
function GoodList({ sortedItems }: { sortedItems: readonly { id: string; score: number }[] }) {
  return <ul>{sortedItems.map((i) => <li key={i.id}>{i.score}</li>)}</ul>;
}
```

### Example 4: Preventing Tearing with `useSyncExternalStore`

When reading a mutable external store during a paused render, `useSyncExternalStore` detects mid-render mutations and forces a consistent snapshot.

```ts
// src/features/clock/state/clockStore.ts
type Listener = () => void;
let now = Date.now();
const listeners = new Set<Listener>();

export const clockStore = {
  subscribe(listener: Listener) {
    listeners.add(listener);
    return () => listeners.delete(listener);
  },
  getSnapshot() {
    return now;
  },
  tick(next: number) {
    now = next;
    listeners.forEach((l) => l());
  },
};
```

```ts
// src/features/clock/model/useClockViewModel.ts
import { useSyncExternalStore } from "react";
import { clockStore } from "../state/clockStore";

export function useClockViewModel() {
  const timestamp = useSyncExternalStore(
    clockStore.subscribe,
    clockStore.getSnapshot,
    clockStore.getSnapshot
  );
  return { formattedTime: new Date(timestamp).toISOString() };
}
```

### Example 5: Modern React 19 — `flushSync` Escape Hatch for DOM Measurements

Only use `flushSync` when an imperative DOM measurement or browser API requires the DOM to reflect state immediately.

```tsx
import { flushSync } from "react-dom";

function addAndScroll(listEl: HTMLElement | null, appendItem: () => void) {
  flushSync(() => {
    appendItem();
  });
  listEl?.scrollTo({ top: listEl.scrollHeight, behavior: "smooth" });
}
```

```text
Output (StrictMode dev check on pure vs impure render):
Impure render count before commit: 2 (analytics.track fired twice!)
Pure render + useEffect commit: analytics.track fired 1 time after commit.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Mutating props or external variables during render | Interrupted renders re-run or discard work, corrupting shared data | Keep render 100% pure; clone before sorting in `domain/` |
| Calling `analytics.track()` in component body | Fires on aborted concurrent renders and StrictMode double-renders | Trigger analytics in event handlers or `useEffect` (post-commit) |
| Mirroring external stores via `useState` + `useEffect` | Store can mutate between render slices, causing visual tearing | Use `useSyncExternalStore` (or Zustand v5, which uses it natively) |
| Wrapping a controlled `<input>` value update in `startTransition` | Defers the keystroke itself, making typing feel broken | Keep input `value` urgent; defer only derived heavy results |
| Importing `useTransition` / `useSyncExternalStore` directly in `ui/` | Couples presentational JSX to scheduling and store subscriptions | Orchestrate in `model/use*ViewModel.ts`; pass props to `ui/` |
| Reaching for `flushSync` to "fix" stale state | Forces synchronous layout/render and destroys concurrent responsiveness | Read latest state via updater functions `setCount(c => c + 1)` |

---

## 5. React Internals: Beneath the Abstraction

React's Fiber reconciler maintains two trees: the **current** tree (on screen) and the **workInProgress** (WIP) tree (being built).

1. **Lanes**: Every update is assigned a bitmask priority **lane** (`SyncLane`, `InputContinuousLane`, `DefaultLane`, `TransitionLane`, `IdleLane`). See [Scheduler and Lanes](../17-react-internals/03-scheduler-and-lanes.md).
2. **Work Loop & Time Slicing**: During non-urgent renders (`TransitionLane`), `workLoopConcurrent()` checks `shouldYield()` after each Fiber unit of work (~5 ms frame budget). If the browser needs to paint or handle input, React yields to the host event loop.
3. **Interruption & Abandonment**: If a `SyncLane` update (like a keystroke) arrives while a `TransitionLane` WIP tree is half-built, React discards the WIP tree, commits the urgent update, and restarts the transition cleanly from the new base state.
4. **Atomic Commit**: Once a WIP tree finishes, the commit phase runs synchronously so the user never sees a half-rendered DOM.

---

## 6. Performance, Bundling & React Compiler

- **Responsiveness vs. Throughput**: Concurrent rendering does **not** make a 200 ms render faster—it slices it so urgent input isn't blocked. Always reduce unnecessary work first (virtualization, pagination, cheaper selectors).
- **React Compiler 1.0**: Automatically memoizes JSX subtrees and callbacks at build time. When a parent re-renders for an urgent keystroke, Compiler-memoized children receiving unchanged props skip re-rendering automatically, making `useDeferredValue` and transitions effective without manual `React.memo`.
- **Single-Thread Bound**: For CPU-heavy parsing (e.g., 50 MB CSV parsing or cryptography), move computation to a Web Worker rather than relying on time-slicing.

---

## 7. Accessibility (a11y) & Usability

- **Never delay focus or keyboard feedback**: Arrow-key navigation, `Escape` to close, and typing must always use urgent updates.
- **Communicate background work**: Expose `aria-busy={isPending}` on regions updating via transitions, and use subtle opacity or a polite `aria-live="polite"` status message for screen readers when results finish updating.
- **Respect `prefers-reduced-motion`**: Avoid jarring layout shifts when concurrent updates commit; pair transitions with subtle opacity or View Transitions guarded by reduced-motion media queries.

---

## 8. Testing & Verification Patterns

### 1. Pure `domain/` Unit Test (Vitest)
```ts
import { describe, expect, it } from "vitest";
import { filterCatalog } from "./filterItems";

describe("filterCatalog", () => {
  it("filters without mutating the source array", () => {
    const source = [
      { id: "1", name: "React Compiler", category: "core" },
      { id: "2", name: "Vite 8", category: "tooling" },
    ];
    const result = filterCatalog(source, "react");
    expect(result).toHaveLength(1);
    expect(source).toHaveLength(2);
  });
});
```

### 2. `model/` View-Model Test (`renderHook`)
```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useCatalogViewModel } from "./useCatalogViewModel";

describe("useCatalogViewModel", () => {
  it("updates query urgently and settles filtered items", () => {
    const items = [
      { id: "1", name: "Fiber", category: "internals" },
      { id: "2", name: "Suspense", category: "concurrent" },
    ];
    const { result } = renderHook(() => useCatalogViewModel(items));

    act(() => {
      result.current.onQueryChange("fiber");
    });

    expect(result.current.query).toBe("fiber");
    expect(result.current.filtered).toEqual([items[0]]);
  });
});
```

### 3. `ui/` Presentational Test (Props Only)
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CatalogView } from "./CatalogView";

describe("CatalogView", () => {
  it("marks region busy when pending and forwards input changes", async () => {
    const onQueryChange = vi.fn();
    render(
      <CatalogView
        query="a"
        items={[{ id: "1", name: "Alpha" }]}
        isPending={true}
        onQueryChange={onQueryChange}
      />
    );
    expect(screen.getByRole("list").closest("section")).toHaveAttribute("aria-busy", "true");
    await userEvent.type(screen.getByRole("searchbox"), "b");
    expect(onQueryChange).toHaveBeenCalledWith("ab");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | Synchronous rendering via `ReactDOM.render`; batching only inside React event handlers. | Upgrade root to `createRoot`; expect stricter batching in promises/timeouts. |
| **React 18** | Introduced `createRoot`, automatic batching, `startTransition`, `useDeferredValue`, `useSyncExternalStore`. | Replace `ReactDOM.render` with `createRoot`; audit external stores for tearing. |
| **React 19 (19.0–19.3)** | Removed legacy `ReactDOM.render`; added async transitions, React Compiler 1.0, `<Activity>`, `<ViewTransition>`. | Remove legacy root APIs; adopt async transitions and verify render purity for Compiler 1.0. |

---

## 10. Security & Hardening

- **No Shared Mutable Singletons Across SSR Requests**: In SSR, module-level mutable state leaks data between concurrent user requests (cross-request data leakage). Keep request state scoped per request/render tree.
- **Validate External Store Snapshots**: Treat data from `localStorage`, `BroadcastChannel`, or `postMessage` read via `useSyncExternalStore` as untrusted—parse with Zod in `domain/` before rendering.
- **Prevent XSS in Dynamic Lists**: Never pass unvalidated HTML into `dangerouslySetInnerHTML` inside fast-updating concurrent lists.

---

## 11. Real-World Case Study

**Scenario:** A financial trading terminal renders a 10,000-row order book alongside a live search input and WebSocket ticker stream.
- **Problem:** Updating the ticker stream and filtering the table synchronously froze keystrokes for 180 ms per character.
- **Layered Solution:**
  1. `api/tickerSocket.ts` wraps the WebSocket behind a `TickerStore` interface.
  2. `state/tickerStore.ts` exposes `subscribe` and `getSnapshot` for `useSyncExternalStore` (preventing tearing across ticker cells).
  3. `domain/filterOrders.ts` performs pure case-insensitive filtering and sorting.
  4. `model/useOrderBookViewModel.ts` keeps the search input urgent and wraps table filtering in `startTransition`.
  5. `ui/OrderBookTable.tsx` receives plain props (`rows`, `isPending`, `query`, `onQueryChange`) with zero store or query imports.

---

## 12. Interview Q&A

<details>
<summary>1. Does Concurrent React use Web Workers or multiple OS threads?</summary>

No. JavaScript remains single-threaded on the main thread. Concurrent React uses **cooperative multitasking** (time-slicing in ~5 ms chunks) so the browser can handle input and paint frames between render slices.

</details>

<details>
<summary>2. Does upgrading to `createRoot` automatically make all slow renders interruptible?</summary>

No. `createRoot` enables concurrent capabilities, but updates remain urgent (non-interruptible) by default. You must opt in per update using `startTransition`, `useTransition`, `useDeferredValue`, or `Suspense`.

</details>

<details>
<summary>3. Why is render purity strictly required in Concurrent React?</summary>

Because React can start rendering a component, pause it, abandon it when an urgent update arrives, or render it multiple times before committing. Side effects or prop mutations during render will fire for abandoned renders or corrupt shared state.

</details>

<details>
<summary>4. What is "tearing" and how does React solve it?</summary>

Tearing occurs when a render pauses, an external mutable store changes, and the resumed render reads the new value—causing different parts of the same UI pass to show inconsistent data. `useSyncExternalStore` detects store mutations during render and forces a consistent synchronous re-render.

</details>

<details>
<summary>5. What is the difference between Render Phase and Commit Phase in Concurrent React?</summary>

The **Render Phase** computes the next Fiber tree (pure, interruptible, can be restarted or discarded). The **Commit Phase** applies DOM mutations and runs `useLayoutEffect`/`useEffect` (synchronous, atomic, never interrupted).

</details>

<details>
<summary>6. When should you use `flushSync`?</summary>

Only as a rare escape hatch when you need React to flush a state update to the DOM synchronously before the next line of JavaScript executes (e.g., measuring scroll height immediately after appending an item, or integrating with non-React DOM APIs).

</details>

<details>
<summary>7. How does StrictMode help with Concurrent React?</summary>

In development, `StrictMode` double-invokes component render functions, state updaters, and initializers. If your component produces different output or duplicates side effects under double-invocation, it violates render purity and will break under concurrent interruption.

</details>

<details>
<summary>8. Does Concurrent React reduce total CPU time?</summary>

No. Total CPU work is the same—or slightly higher if a transition is interrupted and restarted. Concurrent React improves **perceived responsiveness** by prioritizing urgent interactions over background rendering.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Spot and Fix Render Impurity</summary>

Refactor the impure `CounterBanner` component so it passes StrictMode and concurrent interruption safely.

```tsx
// Solution: Move side effect to useEffect and keep render pure
import { useEffect } from "react";

export function CounterBanner({ count, onTrack }: { count: number; onTrack: (n: number) => void }) {
  useEffect(() => {
    onTrack(count);
  }, [count, onTrack]);

  return <p role="status">Current count: {count}</p>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Verify Automatic Batching</summary>

Write a handler that schedules two state updates inside `queueMicrotask` and confirm React commits only once.

```tsx
import { useRef, useState } from "react";

export function BatchedMicrotaskDemo() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  const commits = useRef(0);
  commits.current += 1;

  function trigger() {
    queueMicrotask(() => {
      setA((v) => v + 1);
      setB((v) => v + 1);
    });
  }

  return <button onClick={trigger}>a={a}, b={b}, renders={commits.current}</button>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Tear-Free External Store Hook</summary>

Create a minimal `state/counterStore.ts` and `model/useCounterStore.ts` using `useSyncExternalStore` with a pure `ui/CounterDisplay.tsx`.

```ts
// state/counterStore.ts
let value = 0;
const listeners = new Set<() => void>();
export const counterStore = {
  subscribe: (fn: () => void) => (listeners.add(fn), () => listeners.delete(fn)),
  getSnapshot: () => value,
  inc: () => {
    value += 1;
    listeners.forEach((fn) => fn());
  },
};
```

```tsx
// ui/CounterDisplay.tsx
export function CounterDisplay({ value, onInc }: { value: number; onInc: () => void }) {
  return <button onClick={onInc}>Count: {value}</button>;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Separate Urgent Input from Non-Urgent Sorting</summary>

Implement `useSortableViewModel` in `model/` so changing the sort direction updates the button label immediately while sorting 3,000 rows happens inside `startTransition`.

```ts
import { useState, useTransition } from "react";

export function useSortableViewModel<T extends { score: number }>(rows: readonly T[]) {
  const [dir, setDir] = useState<"asc" | "desc">("desc");
  const [sorted, setSorted] = useState<readonly T[]>(rows);
  const [isPending, startTransition] = useTransition();

  function toggleDir() {
    const next = dir === "desc" ? "asc" : "desc";
    setDir(next);
    startTransition(() => {
      setSorted([...rows].sort((a, b) => (next === "asc" ? a.score - b.score : b.score - a.score)));
    });
  }

  return { dir, sorted, isPending, toggleDir };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Detect Abandoned Renders vs Committed Renders</summary>

Build a small harness that logs render attempts vs committed `useEffect` executions during rapid `startTransition` updates, proving abandoned renders never trigger effects.

```tsx
import { useEffect, useState, useTransition } from "react";

export function InterruptionHarness() {
  const [step, setStep] = useState(0);
  const [committed, setCommitted] = useState(0);
  const [, startTransition] = useTransition();

  useEffect(() => {
    setCommitted((c) => c + 1);
  }, [step]);

  return (
    <button
      onClick={() => {
        for (let i = 1; i <= 5; i++) {
          startTransition(() => setStep((s) => s + 1));
        }
      }}
    >
      Step: {step} | Effect commits: {committed}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Layered Architecture Audit</summary>

Identify and fix the layer violation: a `ui/OrderBook.tsx` component directly importing `useSyncExternalStore` and `filterOrders`.
- **Fix:** Move `useSyncExternalStore` and `filterOrders` into `model/useOrderBookViewModel.ts`. Pass `rows`, `query`, `isPending`, and `onQueryChange` as plain props to `ui/OrderBook.tsx` so `ui/` has zero imports from `domain/`, `state/`, `api/`, or `model/`.

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Transitions →](./01-transitions.md)
