# useMemo and useCallback

- **Topic**: `03-hooks`
- **React version**: React 16.8+ (Escape-hatch role under React Compiler 1.0 in React 19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React dispatcher hooks; React Compiler 1.0 auto-memoizes values, callbacks, and JSX at build time, reducing manual `useMemo`/`useCallback` to explicit escape hatches.

---

## 1. Concept Overview

`useMemo` caches the **result of a calculation** between renders; `useCallback` caches a **function identity**. Both are optimization and referential-stability tools, never correctness mechanisms—React may discard cached values during development or memory pressure, so your code must behave identically without them.

With **React Compiler 1.0** enabled, the build-time compiler automatically memoizes derived values, event handlers, and JSX blocks via static data-flow analysis. Manual `useMemo` and `useCallback` remain relevant in two situations:
1. **Escape hatches** when you need guaranteed referential stability across specific dependencies (for example, stabilizing an effect dependency or a third-party non-compiled consumer) or when a specific component opts out (`"use no memo"`).
2. **Codebases without React Compiler** (legacy Vite/Rollup setups or gradual adoption).

```mermaid
flowchart LR
    D["domain/ (pure filter/calc)"] --> M["model/ useViewModel (useMemo / useCallback)"]
    M -->|"stable props & handlers"| U["ui/ Presentational View (memo optional)"]
    C["React Compiler 1.0"] -.->|"auto-memoizes at build time"| M
    C -.->|"auto-memoizes JSX"| U
```

In our layered architecture:
- **`domain/`** holds pure functions (`filterProducts`, `calculateTotals`) with zero React imports.
- **`model/`** (`use*ViewModel`) is where `useMemo` and `useCallback` live if manual memoization is needed.
- **`ui/`** receives plain data and callbacks via props—never importing `api/`, `state/`, or `model/`.

---

## 2. Key Mechanics & Architecture

```ts
const cachedValue = useMemo(() => compute(a, b), [a, b]);
const cachedFn = useCallback((arg: string) => submit(a, arg), [a]);
// Note: useCallback(fn, deps) is equivalent to useMemo(() => fn, deps)
```

On the first render, React executes `compute` (or stores `fn`) and saves the result on the component's Hook node. On subsequent renders, React compares each dependency in `deps` with its previous value using `Object.is`. If all dependencies are `Object.is`-equal, React returns the cached reference without re-running `compute`.

### Technical Characteristics Table

| Property | `useMemo` | `useCallback` |
| :--- | :--- | :--- |
| **Execution Phase** | Render phase (synchronous) | Render phase (returns function reference; does not invoke `fn`) |
| **Batching Semantics** | Re-evaluates only during renders triggered by state/prop/context updates | Returns new function identity only when `Object.is` fails on `deps` |
| **StrictMode Behavior** | Calls `compute` **twice** in dev to catch impure side effects | Evaluates inline function creation twice in dev; returns same identity if deps match |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes pure expressions; manual `useMemo` is preserved as an explicit boundary | Compiler 1.0 auto-memoizes callbacks; manual `useCallback` only needed for non-compiled escape hatches |

---

## 3. Real-World Code Examples

### Example 1: Layered `domain/` + `model/` + `ui/` Product Filter

Keep the pure filtering logic in `domain/`, memoize inside `model/` when needed, and keep `ui/` strictly presentational.

```ts
// domain/productFilter.ts (Pure TypeScript — zero React imports)
export interface Product {
  readonly id: string;
  readonly name: string;
  readonly priceCents: number;
}

export function filterProducts(products: readonly Product[], query: string): Product[] {
  const normalized = query.trim().toLowerCase();
  if (!normalized) return [...products];
  return products.filter((p) => p.name.toLowerCase().includes(normalized));
}
```

```ts
// model/useProductFilterViewModel.ts
import { useState, useMemo, useCallback } from 'react';
import { filterProducts, type Product } from '../domain/productFilter';

export function useProductFilterViewModel(products: readonly Product[], onSelectId: (id: string) => void) {
  const [query, setQuery] = useState('');

  // Manual escape hatch when Compiler is off or `products` is large (10k+ items)
  const visibleProducts = useMemo(() => filterProducts(products, query), [products, query]);
  const handleSelect = useCallback((id: string) => onSelectId(id), [onSelectId]);
  const clearQuery = useCallback(() => setQuery(''), []);

  return { query, setQuery, visibleProducts, handleSelect, clearQuery };
}
```

```tsx
// ui/ProductListView.tsx (Purely presentational — props in, events out)
import { memo } from 'react';
import type { Product } from '../domain/productFilter';

interface ProductListViewProps {
  query: string;
  products: readonly Product[];
  onQueryChange: (next: string) => void;
  onSelect: (id: string) => void;
  onClear: () => void;
}

export const ProductListView = memo(function ProductListView({
  query,
  products,
  onQueryChange,
  onSelect,
  onClear,
}: ProductListViewProps) {
  return (
    <section className="space-y-3">
      <div className="flex gap-2">
        <input
          value={query}
          onChange={(e) => onQueryChange(e.target.value)}
          placeholder="Filter products..."
          aria-label="Filter products"
        />
        <button type="button" onClick={onClear}>Clear</button>
      </div>
      <ul>
        {products.map((p) => (
          <li key={p.id}>
            <button type="button" onClick={() => onSelect(p.id)}>{p.name}</button>
          </li>
        ))}
      </ul>
    </section>
  );
});
```

### Example 2: Failure Mode — Inline Object Defeating `React.memo` and Effect Stability

```tsx
// ❌ BAD: New object literal every render defeats memoization and re-runs effects
function BadChartContainer({ tenantId }: { tenantId: string }) {
  const config = { tenantId, currency: 'USD' }; // New reference every render!
  return <MemoizedChart config={config} />;
}

// ✅ GOOD: Either memoize `config` or pass primitive props directly
function GoodChartContainer({ tenantId }: { tenantId: string }) {
  const config = useMemo(() => ({ tenantId, currency: 'USD' }), [tenantId]);
  return <MemoizedChart config={config} />;
}
```

### Example 3: React Compiler 1.0 vs Manual Escape Hatch

With React Compiler 1.0 active, the compiler transforms ordinary code automatically—manual `useMemo`/`useCallback` is redundant for standard UI:

```tsx
// With React Compiler 1.0 enabled, this is auto-memoized at build time:
function CompilerOptimizedFilter({ products, query }: { products: Product[]; query: string }) {
  const visible = filterProducts(products, query); // Compiler caches based on [products, query]
  return <ProductGrid items={visible} />;          // JSX element also memoized
}
```

When you **still** reach for manual `useMemo`/`useCallback` under React Compiler 1.0:
- A third-party non-compiled library checks `Object.is` on a callback or options object across renders and you want an explicit, documented contract.
- A component opts out with `"use no memo"` while debugging a mutating third-party library.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`useCallback` passed to a non-`memo` child** | Without `React.memo` or React Compiler, the child re-renders whenever its parent does regardless of prop identity. | Omit `useCallback`, or enable React Compiler 1.0 / wrap leaf in `memo`. |
| **Putting business calculations inside `ui/` with `useMemo`** | Violates layer separation; couples presentational JSX to domain rules. | Move pure calculations to `domain/` and memoize (if measured) in `model/`. |
| **Missing dependencies to "prevent re-running"** | Stale closures capture outdated state/props and cause subtle data bugs. | Satisfy `eslint-plugin-react-hooks` (`exhaustive-deps`) or restructure the effect. |
| **Memoizing cheap primitives (`useMemo(() => a + b, [a, b])`)** | Dependency comparison and closure allocation cost more than adding two numbers. | Compute cheap derived values directly during render. |
| **Relying on `useMemo` for correctness** | React may discard memoized caches (e.g., offscreen/StrictMode/memory). | Keep `useMemo` callbacks pure and treat caching strictly as an optimization. |
| **Memoizing values that depend on fresh inline objects** | `const opts = { a }; useMemo(() => calc(opts), [opts])` misses on every single render. | Depend on primitive fields (`[a]`) or memoize `opts` upstream. |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`, each `useMemo` / `useCallback` call allocates a hook node on the Fiber's `memoizedState` linked list storing a `[value, deps]` tuple:
1. On **mount**, React executes `nextCreate()` (for `useMemo`) or stores `callback` (for `useCallback`) and writes `[value, deps]` to `hook.memoizedState`.
2. On **update**, `areHookInputsEqual(nextDeps, prevDeps)` loops through `deps` comparing each slot with `Object.is`.
3. If all slots match, React returns `prevState[0]` immediately; otherwise it recomputes and overwrites `hook.memoizedState`.
4. **React Compiler 1.0** compiles components into a High-level Intermediate Representation (HIR), tracks value mutability and reactive scopes, and emits compiler-managed memo slots (`useMemoCache(N)`) at build time—avoiding runtime closure allocations for dependency arrays.

---

## 6. Performance, Bundling & React Compiler

- **Measure before memoizing**: Use React DevTools Profiler or `performance.now()` before adding manual `useMemo`. Only memoize computations consistently exceeding ~1 ms or stabilizing heavy subtrees.
- **Structural alternatives first**: Moving state down into smaller `model/`/`ui/` slices and passing JSX via `children` eliminates re-renders without any memoization overhead ([`../14-performance/02-memoization.md`](../14-performance/02-memoization.md)).
- **React Compiler 1.0**: Replaces most hand-written `useMemo`, `useCallback`, and `React.memo` boilerplate ([`../15-concurrent-and-modern-react/06-react-compiler.md`](../15-concurrent-and-modern-react/06-react-compiler.md)). `eslint-plugin-react-hooks` v7+ includes Compiler diagnostics directly.

---

## 7. Accessibility (a11y) & Usability

Memoization does not directly alter ARIA semantics, but it **protects keyboard and screen-reader responsiveness**:
- Expensive synchronous filtering on every keystroke blocks the main thread, delaying focus movement and screen-reader announcements (`aria-live`).
- Memoizing heavy list derivations (or pairing with `useDeferredValue`) keeps typing latency under 16 ms so assistive technologies receive timely updates.
- Never let stale memoized callbacks break accessible state transitions (e.g., an `onEscape` handler capturing an old `isOpen = false`).

---

## 8. Testing & Verification Patterns

Test `domain/` functions with plain Vitest unit tests, `model/` view-models with `renderHook` (verifying referential stability when deps don't change), and `ui/` components with props only:

```tsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useProductFilterViewModel } from './useProductFilterViewModel';

describe('useProductFilterViewModel', () => {
  const products = [
    { id: '1', name: 'Keyboard', priceCents: 9900 },
    { id: '2', name: 'Mouse', priceCents: 4900 },
  ];

  it('keeps visibleProducts reference stable when unrelated renders occur', () => {
    const onSelect = () => {};
    const { result, rerender } = renderHook(() => useProductFilterViewModel(products, onSelect));
    const firstRef = result.current.visibleProducts;

    rerender();
    expect(result.current.visibleProducts).toBe(firstRef);

    act(() => result.current.setQuery('key'));
    expect(result.current.visibleProducts).toHaveLength(1);
    expect(result.current.visibleProducts[0].name).toBe('Keyboard');
  });
});
```

Expected assertion: `result.current.visibleProducts` preserves referential equality (`toBe(firstRef)`) across unrelated re-renders.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useMemo`, `useCallback`, and `React.memo` were the sole memoization primitives. | Audit `exhaustive-deps` warnings before upgrading. |
| **React 18** | Same APIs; StrictMode double-invokes `useMemo` callbacks in dev to surface impurity. | Remove side effects from `useMemo` factories. |
| **React 19 + Compiler 1.0** | React Compiler 1.0 auto-memoizes components, values, and callbacks at build time. | Keep existing `useMemo`/`useCallback` working; remove redundant ones gradually where Compiler 1.0 is enabled. |

---

## 10. Security & Hardening

- **No side effects or mutations in `useMemo`**: Mutating shared objects inside a `useMemo` factory can corrupt state across concurrent renders or leak tenant data if a cached reference is shared.
- **Avoid caching sensitive tokens in module-level closures**: `useMemo` is scoped to a Fiber instance and garbage-collected on unmount (`gcTime` does not apply); never hoist `useMemo` results into global caches without tenant isolation.

---

## 11. Real-World Case Study

**Scenario**: An analytics dashboard renders a 5,000-row ledger table alongside a live filter input and a ticking clock.
- **Before (Fat Component)**: The component computed `sortAndGroupLedger(rows, filter)` on every 1-second clock tick, freezing typing.
- **After (Layered)**:
  1. `domain/ledgerMath.ts` exports pure `sortAndGroupLedger(rows, filter)`.
  2. `model/useLedgerViewModel.ts` isolates the clock state into a separate `ClockView` or memoizes `groupedRows = useMemo(() => sortAndGroupLedger(rows, filter), [rows, filter])`.
  3. `ui/LedgerTableView.tsx` receives `groupedRows` and `onRowClick` as plain props.
  - Result: Keystroke latency dropped from ~48 ms to <4 ms, with zero domain logic in `ui/`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `useMemo` and `useCallback`?</summary>

`useMemo(fn, deps)` invokes `fn` during render and caches its **return value**. `useCallback(fn, deps)` caches the **function reference `fn` itself** without invoking it. `useCallback(fn, deps)` is literally equivalent to `useMemo(() => fn, deps)`.
</details>

<details>
<summary>2. Does React Compiler 1.0 make `useMemo` and `useCallback` obsolete?</summary>

For everyday application code, yes—React Compiler 1.0 automatically memoizes values, callbacks, and JSX at build time. However, `useMemo` and `useCallback` remain supported as explicit escape hatches when you need guaranteed referential stability for a non-compiled consumer, an effect dependency, or a `"use no memo"` opt-out boundary.
</details>

<details>
<summary>3. Why does `useCallback` do nothing if the child component isn't memoized?</summary>

In React, when a parent re-renders, it recursively re-renders all children by default regardless of whether props changed. A stable function identity only skips work if the child is wrapped in `React.memo` (or compiled by React Compiler) or if the function is listed in a hook's dependency array.
</details>

<details>
<summary>4. How does React compare dependencies in `useMemo` and `useCallback`?</summary>

React compares each element in the dependency array pairwise against the previous render's array using `Object.is`. Primitive values compare by value, while objects, arrays, and functions compare by reference.
</details>

<details>
<summary>5. Can you use `useMemo` to guarantee a value is only computed once (e.g., creating a singleton)?</summary>

No. React treats `useMemo` strictly as a performance optimization and reserves the right to discard cached values (for example, during Fast Refresh, offscreen memory reclamation, or Suspense). Use `useRef` (lazy-initialized) or a module/store outside React for guaranteed singletons.
</details>

<details>
<summary>6. What happens if you omit the dependency array in `useMemo`?</summary>

Unlike `useEffect`, omitting the dependency array in `useMemo(() => compute())` is a bug/no-op in practice (or TypeScript error, since `deps` is required in `@types/react`!): without a dependency array, React cannot compare previous inputs and recomputes on every render.
</details>

<details>
<summary>7. Why should `useMemo` callbacks be pure?</summary>

Because `useMemo` executes during the render phase, side effects (like `fetch`, `setState`, or mutating external objects) break Concurrent React's interruptible rendering and fail under `StrictMode`, which intentionally invokes `useMemo` factories twice in development.
</details>

<details>
<summary>8. Where should `useMemo` and `useCallback` live in a layered feature architecture?</summary>

In `model/` (view-model hooks like `useFeatureViewModel`), never in `domain/` (pure TypeScript with no React) and rarely in `ui/` (which should stay purely presentational).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Memoize a Pure `domain/` Price Summary in `model/`</summary>

Extract `calculateCartTotal` into pure TypeScript and memoize it in a view-model hook so unrelated UI state (`isPromoOpen`) doesn't recompute totals.

```tsx
import { useMemo, useState } from 'react';

interface CartItem { id: string; priceCents: number; qty: number }

function calculateCartTotal(items: readonly CartItem[]): number {
  return items.reduce((sum, item) => sum + item.priceCents * item.qty, 0);
}

export function useCartViewModel(items: readonly CartItem[]) {
  const [isPromoOpen, setIsPromoOpen] = useState(false);
  const totalCents = useMemo(() => calculateCartTotal(items), [items]);
  return { totalCents, isPromoOpen, togglePromo: () => setIsPromoOpen((v) => !v) };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Stabilize a Callback for a `memo` Child Row</summary>

Create a `MemoRow` component and pass a `useCallback` handler from the parent so typing in a sibling filter input does not re-render unchanged rows.

```tsx
import { memo, useCallback, useState } from 'react';

const MemoRow = memo(function MemoRow({ id, label, onRemove }: { id: string; label: string; onRemove: (id: string) => void }) {
  return <button type="button" onClick={() => onRemove(id)}>Remove {label}</button>;
});

export function TagList({ initialTags }: { initialTags: { id: string; label: string }[] }) {
  const [tags, setTags] = useState(initialTags);
  const [note, setNote] = useState('');
  const handleRemove = useCallback((id: string) => {
    setTags((prev) => prev.filter((t) => t.id !== id));
  }, []);

  return (
    <div>
      <input value={note} onChange={(e) => setNote(e.target.value)} aria-label="Note" />
      {tags.map((t) => <MemoRow key={t.id} id={t.id} label={t.label} onRemove={handleRemove} />)}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Stabilize an Effect Options Object Without Stale Closures</summary>

Fix a chat subscription hook where passing an inline `{ serverUrl, roomId }` options object causes the WebSocket to reconnect on every parent render.

```tsx
import { useEffect, useMemo } from 'react';

export function useChatSubscription(serverUrl: string, roomId: string) {
  const options = useMemo(() => ({ serverUrl, roomId }), [serverUrl, roomId]);

  useEffect(() => {
    let active = true;
    // connect(options)
    return () => {
      active = false;
      void active;
    };
  }, [options]);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Refactor a Fat Component Using Structural Composition First</summary>

Eliminate `useMemo` completely by moving rapidly changing `scrollY` state into a small `ScrollTracker` wrapper and passing `<ExpensiveTree />` as `children`.

```tsx
import { useState, type ReactNode } from 'react';

function ScrollTracker({ children }: { children: ReactNode }) {
  const [scrollY, setScrollY] = useState(0);
  return (
    <div onScroll={(e) => setScrollY(e.currentTarget.scrollTop)}>
      <span>Scroll: {scrollY}</span>
      {children}
    </div>
  );
}

export function PageShell({ heavyContent }: { heavyContent: ReactNode }) {
  return <ScrollTracker>{heavyContent}</ScrollTracker>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Context Value Memoization Split (State vs Dispatch)</summary>

Split a context provider into `StateContext` and `DispatchContext` and memoize the state value so action-only consumers never re-render when state updates.

```tsx
import { createContext, useContext, useMemo, useReducer, type ReactNode } from 'react';

type Action = { type: 'inc' } | { type: 'dec' };
const CountStateCtx = createContext<number>(0);
const CountDispatchCtx = createContext<React.Dispatch<Action> | null>(null);

export function CounterProvider({ children }: { children: ReactNode }) {
  const [count, dispatch] = useReducer((s: number, a: Action) => (a.type === 'inc' ? s + 1 : s - 1), 0);
  const memoCount = useMemo(() => count, [count]);
  return (
    <CountDispatchCtx value={dispatch}>
      <CountStateCtx value={memoCount}>{children}</CountStateCtx>
    </CountDispatchCtx>
  );
}

export function useCountDispatch() {
  const ctx = useContext(CountDispatchCtx);
  if (!ctx) throw new Error('Missing CounterProvider');
  return ctx;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Measure and Benchmark Memoization Overhead with `performance.now()`</summary>

Write a Vitest benchmark/test verifying that `useMemo` skips recalculating an expensive `domain/` transform when unrelated state updates, while still recomputing when its input changes.

```tsx
import { renderHook, act } from '@testing-library/react';
import { useMemo, useState } from 'react';
import { vi } from 'vitest';

export function useMeasuredTransform(items: number[], expensiveFn: (xs: number[]) => number) {
  const [tick, setTick] = useState(0);
  const total = useMemo(() => expensiveFn(items), [items, expensiveFn]);
  return { total, tick, bumpTick: () => setTick((t) => t + 1) };
}

// In test:
// const spy = vi.fn((xs: number[]) => xs.reduce((a, b) => a + b, 0));
// const { result } = renderHook(() => useMeasuredTransform([1, 2, 3], spy));
// act(() => result.current.bumpTick());
// expect(spy).toHaveBeenCalledTimes(1);
```
</details>

---

**Navigation:** [← Previous: useReducer](./06-useReducer.md) | [Module Index](./README.md) | [Next: useLayoutEffect →](./08-useLayoutEffect.md)
