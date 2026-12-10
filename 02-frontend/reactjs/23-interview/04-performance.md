# Performance & Profiling — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, React Compiler 1.0, `@tanstack/react-virtual` v3.14
- **Bundle / compiler notes**: React Compiler 1.0 eliminates most manual memoization; Vite 8 (Rolldown) optimizes chunk splitting and tree-shaking.

> Profiling render lifecycles with React 19.2 Performance Tracks, INP/LCP optimization, DOM virtualization, code-splitting, React Compiler bailout diagnosis, Web Workers, and memory leak heap snapshots.

---

## Question 1: How do you systematically diagnose and fix an Interaction to Next Paint (INP) regression caused by heavy React rendering?

### Diagnostic Process
1. **Chrome DevTools Performance Panel (4x–6x CPU throttling)**:
   - Inspect **Interactions** track and React 19.2 **Components / Scheduler Performance Tracks** for long tasks (>50ms) after `click` or `keydown`.
   - Break INP into its three components:
     - **Input Delay**: Main thread busy before event listener starts.
     - **Processing Duration**: Event handlers + React reconciliation/commit.
     - **Presentation Delay**: Browser layout, style recalculation, and paint.
2. **React Profiler**:
   - Inspect flame graphs and *"Why did this render?"* (props changed, hooks changed, parent re-rendered).

### Targeted Fixes
1. **Transition De-prioritization (`startTransition` / `useDeferredValue`)**:
   Keep urgent input updates (`SyncLane`) responsive while deferring expensive list filtering (`TransitionLane`) in `model/`:

   ```ts
   // model/useCatalogSearchViewModel.ts (model/ layer)
   import { useDeferredValue, useState } from 'react';
   import { filterCatalog } from '../domain/catalog';
   import type { CatalogItem } from '../domain/catalog';

   export function useCatalogSearchViewModel(items: CatalogItem[]) {
     const [query, setQuery] = useState('');
     const deferredQuery = useDeferredValue(query);
     const filtered = filterCatalog(items, deferredQuery);
     const isStale = query !== deferredQuery;

     return { query, setQuery, filtered, isStale };
   }
   ```

2. **DOM Virtualization (`@tanstack/react-virtual` v3.14)**:
   Cap rendered DOM nodes to the visible viewport + overscan instead of mounting 1,000+ rows.
3. **Offload CPU Work to a Web Worker**:
   Move heavy sorting, CSV parsing, or diffing off the main thread via Comlink or native `Worker`.

---

## Question 2: What are the primary causes of Memory Leaks in React SPAs, and how do you profile them?

### Top Memory Leak Culprits
1. **Uncleaned Listeners & Observers**: Missing `removeEventListener` or `observer.disconnect()` in `useEffect` / `ref` cleanup functions.
2. **Dangling Timers / WebSockets**: `setInterval` holding a closure over component state retains the Fiber tree and detached DOM nodes after unmount.
3. **Unbounded Module-Level Caches**: Global `Map` caches without LRU eviction or `WeakMap`.
4. **Undisposed Imperative Instances**: Failing to call `.dispose()` on Canvas/WebGL/Chart instances during cleanup.

### Heap Snapshot Profiling Workflow
1. Open Chrome DevTools → **Memory** → take **Snapshot 1** (Baseline).
2. Open/close the suspect modal or navigate routes 5–10 times.
3. Click **Collect garbage** (trash icon), then take **Snapshot 2**.
4. Switch view to **Objects allocated between Snapshot 1 and Snapshot 2** and filter for `Detached HTMLDivElement` or `FiberNode` to inspect the **Retainers** tree.

---

## Question 3: With React Compiler 1.0 enabled, what causes a component to "bail out" of auto-memoization, and how do you fix it?

### Common Compiler Bailouts
React Compiler 1.0 (verified via `eslint-plugin-react-hooks` v7 diagnostics) skips optimizing a component if it detects Rules of React violations:
1. **Mutating Props or State During Render**: e.g., `items.sort(...)` or `config.flag = true` instead of `[...items].sort(...)`.
2. **Reading/Writing `ref.current` During Render**: Refs are escape hatches for commit/event time; reading `ref.current` during render breaks idempotency.
3. **Try/Catch Around JSX or Unsupported Dynamic Patterns**: Reassigning variables across complex control flow that defeats SSA analysis.

### Verification
Run ESLint with `eslint-plugin-react-hooks` v7—compiler diagnostics surface directly as lint errors/warnings, and React DevTools displays a `Memo ✨` badge next to compiled components.

---

## Question 4: How do you optimize bundle size and route-level loading in Vite 8 + React 19?

### Layered Code-Splitting Strategy
1. **Route-Level `lazy()`**: Split heavy pages (Admin, Charts, Rich-Text Editor) via `React.lazy(() => import('./AdminPage'))` wrapped in `<Suspense>`.
2. **React 19 Resource Preloading (`preload` / `preinit`)**: Trigger `preload('/fonts/inter.woff2', { as: 'font' })` or prefetch route chunks on hover/intent.
3. **Tree-Shaking Discipline**:
   - Import `motion/react` (or `LazyMotion` + `domAnimation`) instead of pulling unused 3D/layout features.
   - Use `zod/mini` in `domain/` when bundle budget is ultra-tight.

---

## Question 5: How does component composition (`children` slot pattern) prevent re-render cascades even without memoization?

### Moving State Down vs Lifting Content Up
If a layout shell holds `scrollY` or `isHovered` state and renders `<ExpensiveChart />` directly as JSX, `<ExpensiveChart />` receives a new element object on every parent render. Passing it via `children` from a higher `model/` container keeps the `children` element reference identical:

```tsx
// ui/ScrollShell.tsx (pure ui/ — owns only visual scroll state)
export function ScrollShell({
  onScrollStateChange,
  children,
}: {
  onScrollStateChange?: (scrolled: boolean) => void;
  children: React.ReactNode;
}) {
  const [scrolled, setScrolled] = useState(false);

  return (
    <div
      data-scrolled={scrolled}
      onScroll={(e) => {
        const next = e.currentTarget.scrollTop > 20;
        setScrolled(next);
        onScrollStateChange?.(next);
      }}
    >
      {children}
    </div>
  );
}
```

When `scrolled` changes, `ScrollShell` re-renders, but `children` was created by the parent, so React bails out of re-rendering `children` automatically.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Does `React.memo` still help if a parent passes an inline object `style={{ color: 'red' }}` without React Compiler?</summary>

Without React Compiler, no—`{ color: 'red' }` creates a new reference every render, breaking `React.memo`'s shallow comparison. With React Compiler 1.0, the compiler hoists/caches `{ color: 'red' }` in `_c()`, preserving referential equality automatically.

</details>

<details>
<summary>Trap 2: Why can `useTransition` actually *increase* total CPU time if misused?</summary>

`startTransition` makes renders interruptible, which adds scheduler overhead and may restart work if interrupted repeatedly. Use it for genuinely expensive UI updates (filtering/tabs), not trivial state flips.

</details>

---

**Navigation:** [← Previous: State Management](./03-state-management.md) | [Module Index](./README.md) | [Next: TypeScript with React →](./05-typescript-react.md)
