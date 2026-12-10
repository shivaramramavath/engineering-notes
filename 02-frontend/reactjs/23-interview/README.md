# Module 23: Technical Interview Preparation & Deep Dives (`23-interview`)

> Comprehensive, staff-level technical interview preparation updated for **React 19.3, React Compiler 1.0, TanStack Query v5.108, React Hook Form v7.93, Zustand v5.1, Motion v15, React Router v8.5, TypeScript 7.0, Vite 8.4, and Vitest 5.1**—with strict `ui/` / `model/` / `state/` / `api/` / `domain/` layer separation across all code answers and challenges.

---

## 1. Interview Prep Index

| Note | Focus Area | Key Architectural Concepts Covered |
| :--- | :--- | :--- |
| **[00-react-fundamentals.md](./00-react-fundamentals.md)** | Core Fundamentals | Modern `_jsx` runtime, `$$typeof` XSS security, $O(n)$ diffing, index-as-key bugs, `ref` prop, Fragment Refs, pure `ui/` |
| **[01-hooks.md](./01-hooks.md)** | Hooks & Closures | Fiber hook linked list, stale closures, `useEffectEvent`, `use()`, `useActionState`, `<Activity>`, `shared/dom-hooks` vs `model/` |
| **[02-rendering-and-internals.md](./02-rendering-and-internals.md)** | Reconciler Internals | Fiber vs Stack reconciler, double buffering, 31-bit Lanes, React Compiler 1.0 HIR/SSA/`_c()`, `<ViewTransition>` |
| **[03-state-management.md](./03-state-management.md)** | State Paradigms | Context cascades vs Zustand v5 `useShallow`, RTK auditability, Jotai atoms, State Ownership Matrix (`ui/` vs `state/` vs `api/`) |
| **[04-performance.md](./04-performance.md)** | Profiling & INP | React 19.2 Performance Tracks, INP fixes (`useDeferredValue`, `@tanstack/react-virtual`, Workers), Compiler bailouts, heap snapshots |
| **[05-typescript-react.md](./05-typescript-react.md)** | Type Safety | Radix `asChild` Slot + React 19 `ref`, discriminated unions, generic `ui/` tables, React 19 types, `domain/` Zod v4 inference |
| **[06-react-router.md](./06-react-router.md)** | Routing Architecture | `react-router` v8 Library vs Framework Mode, parallel loaders, `ensureQueryData` + TanStack Query, keeping router hooks out of `ui/` |
| **[07-tanstack-query.md](./07-tanstack-query.md)** | Server State | `staleTime` vs `gcTime`, `queryOptions` + key factories in `api/`, optimistic rollbacks, `useSuspenseQuery`, `keepPreviousData` |
| **[08-testing.md](./08-testing.md)** | Testing Strategies | Behavioral queries, Vitest 5.1 Browser Mode vs jsdom, per-layer testing (`domain/`/`model/`/`ui/`), React 19 async transitions, `axe` |
| **[09-accessibility.md](./09-accessibility.md)** | Accessibility (a11y) | Roving TabIndex, ARIA live `polite` vs `assertive`, focus trapping & restoration, form error a11y, WCAG 2.2 |
| **[10-architecture.md](./10-architecture.md)** | Enterprise Scaling | Feature-Sliced Design, 6-layer feature boundaries, Dependency Inversion, ESLint 10 + `dependency-cruiser`, Micro-Frontend trade-offs |
| **[11-frontend-system-design.md](./11-frontend-system-design.md)** | System Design | Collaborative editor (Yjs CRDT vs OT), infinite virtualized feed, offline outbox + `BroadcastChannel`, RADIO rubric |
| **[12-coding-challenges.md](./12-coding-challenges.md)** | Live Machine Coding | Layered Accessible Combobox (`model/` + `ui/`), stale-safe `useUndoRedo`, `AsyncQueue`, `domain/` virtual window math |
| **[13-rhf-and-forms-qa.md](./13-rhf-and-forms-qa.md)** | RHF & Forms | `register` vs `Controller`, `formState` Proxy, `useFieldArray` stable IDs, Zod v4 `domain/` schemas, RHF + TanStack Query view-models |
| **[14-browser-apis-and-motion-qa.md](./14-browser-apis-and-motion-qa.md)** | Browser APIs & Motion | `useSyncExternalStore` stores, `IntersectionObserver`/`ResizeObserver` ref cleanups, `BroadcastChannel`, Motion v15 `AnimatePresence`, `reducedMotion` |
| **[15-layered-architecture-and-viewmodels-qa.md](./15-layered-architecture-and-viewmodels-qa.md)** | Layered ViewModels | Fat-component refactoring (`domain/`/`api/`/`state/`/`model/`/`ui/`), Dependency Inversion, ESLint/dependency-cruiser enforcement, per-layer testing |

---

## 2. Senior Interview Preparation Strategy

### For Architectural & System Design Rounds
1. Anchor your answers around **unidirectional data flow**, **strict `ui/` / `model/` / `state/` / `api/` / `domain/` boundaries**, and **clear state ownership**.
2. Quantify performance: Discuss **Interaction to Next Paint (INP)** budgets (<200ms) and explain how React 19 Concurrent Features (`startTransition`, `useOptimistic`, React Compiler 1.0) maintain main-thread responsiveness.

### For Live Machine Coding Rounds
1. **Separate `model/` from `ui/` early**: Even in a 45-minute coding round, keeping state/keyboard logic in a custom `use*ViewModel` hook and rendering in a pure `ui/` component makes edge cases and testing trivial.
2. **Accessibility First**: Use semantic HTML, WAI-ARIA roles (`role="combobox"`, `aria-activedescendant`), and keyboard navigation before styling.
