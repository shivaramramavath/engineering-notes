# Module 24: Engineering Cheatsheets (`24-cheatsheets`)

> Ultra-dense, battle-tested quick reference cards aligned with **React 19.3**, **React Compiler 1.0**, **TypeScript 7.0**, **Vitest 5.1**, and the 6-layer architecture (`ui / model / state / api / domain / shared`).

---

## Cheatsheet Catalog

| Cheatsheet | Focus & Late-2026 Highlights |
| :--- | :--- |
| **[00-react.md](./00-react.md)** | React 19.3 `ref` prop, `<Context value={...}>`, `<Activity>`, `<ViewTransition>`, portals, error boundaries, `ui/` rules |
| **[01-hooks.md](./01-hooks.md)** | Core hooks, `useEffectEvent`, `use()`, `useActionState`, `useOptimistic`, `useSyncExternalStore`, React Compiler 1.0 |
| **[02-typescript-react.md](./02-typescript-react.md)** | TypeScript 7.0 React typing: props, events, `ComponentProps`, discriminated unions, generics, VM contracts |
| **[03-react-router.md](./03-react-router.md)** | Unified `react-router` v8 loaders/actions, navigation hooks, `nuqs` v2.10 URL state, TanStack Router v1 compare |
| **[04-tanstack-query.md](./04-tanstack-query.md)** | TanStack Query v5.108 `queryOptions()`, key factories, `useSuspenseQuery`, `gcTime`, optimistic mutations |
| **[05-forms-rhf-zod.md](./05-forms-rhf-zod.md)** | React Hook Form v7.93 (`model/`) + Zod v4.6 (`domain/`) + pure `ui/` inputs, `useController`, `useActionState` |
| **[06-zustand.md](./06-zustand.md)** | Zustand v5.1 stores (`state/`), `useShallow` requirement, `persist`/`devtools`, client-vs-server state boundary |
| **[07-tailwind.md](./07-tailwind.md)** | Tailwind CSS v4 CSS-first `@theme`, `@utility`, container queries, `cn()` (`clsx` + `tailwind-merge`), v3->v4 table |
| **[08-shadcn-ui.md](./08-shadcn-ui.md)** | Radix UI primitives, `asChild` `Slot`, CVA variants, React Aria, Sonner v2, pure `ui/` dialog pattern |
| **[09-testing.md](./09-testing.md)** | Per-layer test matrix, Vitest 5.1, RTL v16 query priority, props-only `ui/` tests, `renderHook` `model/` tests, MSW v2 |
| **[10-layered-architecture-and-viewmodels.md](./10-layered-architecture-and-viewmodels.md)** | 6-layer directory rules, forbidden imports, `ApiClient`/`Storage` interfaces, ESLint 10 + `dependency-cruiser` |
| **[11-browser-apis-and-motion.md](./11-browser-apis-and-motion.md)** | `useSyncExternalStore`, `IntersectionObserver`, `ResizeObserver`, `BroadcastChannel`, `motion/react` v15 & reduced motion |
