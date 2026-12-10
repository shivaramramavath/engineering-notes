# ReactJS Learning Roadmaps (`ROADMAP.md`)

> Structured engineering learning pathways with realistic time commitments, prerequisites, layered architecture milestones (`ui/` $\to$ `shared/` only), and verified reference projects.

---

## 1. Track Pathways Overview

```text
[ Path 1: Modern React 19 Core ] ───────> [ Path 2: Production State, Forms & APIs ]
                 │                                            │
                 ▼                                            ▼
[ Path 3: TypeScript, UI & Motion v15 ] ─> [ Path 4: Browser APIs, Internals & Architecture ]
                 │                                            │
                 └──────────────────────┬─────────────────────┘
                                        ▼
                         [ Path 5: Interview Mastery ]
```

---

## Path 1: Modern React 19 Core (Foundational)
- **Goal**: Master modern declarative UI programming with React 19.3, Vite 8, TypeScript 7, and pure render semantics.
- **Estimated Time**: 25–35 Hours
- **Modules**:
  1. [`00-setup`](./00-setup/README.md): Vite 8 setup, TypeScript 7 strict mode, ESLint 10 + React Compiler rules, boundary linting, layered feature templates.
  2. [`01-fundamentals`](./01-fundamentals/README.md): Thinking in React, JSX compilation, component purity, reconciliation keys, events, basic forms.
  3. [`02-state-and-rendering`](./02-state-and-rendering/README.md): Render vs commit phases, state batching, Immer, StrictMode double-rendering, state colocation.
  4. [`03-hooks`](./03-hooks/README.md): Core hooks (`useState` to `useInsertionEffect`), `useEffectEvent`, `useSyncExternalStore`, `use()`, and React 19 Action hooks (`useActionState`, `useOptimistic`, `useFormStatus`).
- **Architecture Milestone**: Separate pure JSX rendering from state/side-effect hooks before introducing external libraries.
- **Milestone Project**: [Project 01: Todo Application with Persistence](./22-projects/01-todo-with-persistence.md).

---

## Path 2: Production State, Forms & APIs (Job-Ready Frontend)
- **Goal**: Build scalable, network-resilient applications with strict client/server state separation, React Hook Form v7, TanStack Query v5, and Zustand v5.
- **Estimated Time**: 45–60 Hours
- **Modules**:
  1. [`06-forms`](./06-forms/README.md) *(RHF Deep Dive)*: Controlled vs uncontrolled inputs, React 19 Form Actions, Zod v4 schemas in `domain/`, and React Hook Form v7 (`register`, `useController`, `formState` Proxy, `useWatch`, `useFieldArray`, async validation, autosave/drafts, and RHF + TanStack Query mutations in a view-model).
  2. [`07-styling`](./07-styling/README.md) & [`08-accessibility`](./08-accessibility/README.md): Tailwind CSS v4 (`@theme`), CSS Modules, semantic HTML, ARIA, Radix/React Aria, WCAG 2.2.
  3. [`10-routing`](./10-routing/README.md): React Router v8 (Library vs Framework mode), TanStack Router v1 type-safe routes, `nuqs` URL state.
  4. [`11-api-integration`](./11-api-integration/README.md): Typed `ApiClient` interfaces, Fetch/Axios adapters, OAuth/OIDC SPA flows, SSE streaming.
  5. [`12-server-state`](./12-server-state/README.md) *(TanStack Query v5 Deep Dive)*: Query key factories, `queryOptions` reuse, `useSuspenseQuery`, `gcTime` vs `staleTime`, optimistic updates, `placeholderData`, `AbortSignal` cancellation, offline `networkMode` persistence, and v4 $\to$ v5 migration.
  6. [`13-state-management`](./13-state-management/README.md) *(Zustand v5 Deep Dive)*: `useShallow` selectors, slices pattern, middleware (`persist`, `devtools`, `immer`), stores behind interfaces, per-request SSR/test stores, and avoiding server-data duplication.
- **Architecture Milestone**: Enforce `domain/` (Zod + pure rules) $\to$ `api/` (`ApiClient` + `queryOptions`) $\to$ `state/` (Zustand/`nuqs`) $\to$ `model/` (`use*ViewModel`) $\to$ `ui/` (props in, events out).
- **Milestone Projects**:
  - [Project 04: Movie Explorer with TanStack Query & MSW](./22-projects/04-movie-explorer.md)
  - [Project 17: Form-Heavy App with RHF Wizard & Autosave](./22-projects/17-form-heavy-app-with-rhf-wizard-and-autosave.md)
  - [Project 19: Offline-Capable Notes with Query Persistence & Zustand](./22-projects/19-offline-capable-notes-with-query-persistence-and-zustand.md)

---

## Path 3: TypeScript React, Component Design & Motion v15
- **Goal**: Design enterprise component libraries, accessible headless primitives, and GPU-accelerated animations inside `ui/`-only boundaries.
- **Estimated Time**: 35–45 Hours
- **Modules**:
  1. [`04-typescript-with-react`](./04-typescript-with-react/README.md): Typing props, generics, polymorphic components, typing `ref` as a regular prop in React 19.
  2. [`05-component-design`](./05-component-design/README.md): `ui/`-only components, view-model hooks, step-by-step fat-component refactoring, dependency inversion for APIs/stores, compound components, `asChild` slots, state reducers.
  3. [`09-ui-components`](./09-ui-components/README.md): shadcn/ui, TanStack Table v8, Dnd-kit drag-and-drop, Floating UI popovers, command palettes.
  4. [`21-specializations/animation`](./21-specializations/animation/README.md) *(Motion v15)*: `motion/react` components, springs & physics, variants & orchestration, `LayoutGroup` / FLIP shared layout, `AnimatePresence`, gestures, scroll-linked animations, `useAnimate`, `MotionConfig` + `prefers-reduced-motion`, keeping animation strictly in `ui/`.
- **Architecture Milestone**: Zero business logic, zero store/query/router imports in `ui/` components; verify `ui/` tests run with plain props and zero providers.
- **Milestone Projects**:
  - [Project 02: Kanban Board with Drag-and-Drop](./22-projects/02-kanban-board-dnd.md)
  - [Project 18: UI Kit with Motion v15 & Storybook](./22-projects/18-ui-kit-with-motion-and-storybook.md)

---

## Path 4: Browser APIs, Internals, Performance & Architecture (Senior / Staff)
- **Goal**: Master browser platform integrations, Fiber internals, React Compiler 1.0, concurrent scheduling, and automated boundary enforcement.
- **Estimated Time**: 50–65 Hours
- **Modules**:
  1. [`25-browser-apis-in-react`](./25-browser-apis-in-react/README.md): Modeling Browser APIs as external systems (`IntersectionObserver`, `ResizeObserver`, `MutationObserver`, `matchMedia`, `BroadcastChannel`, `useSyncExternalStore` storage hooks, Clipboard/Share, Geolocation/Permissions, Web Workers, File API/`react-dropzone`, `nuqs` History/URL state, Popover/Dialog/Anchor positioning).
  2. [`14-performance`](./14-performance/README.md): React Compiler 1.0 in practice, React Profiler, virtualization, bundle splitting, Web Workers.
  3. [`15-concurrent-and-modern-react`](./15-concurrent-and-modern-react/README.md): Transitions, `useDeferredValue`, Suspense, `<Activity>`, `<ViewTransition>`, React 19 features, RSC concepts.
  4. [`16-advanced-react`](./16-advanced-react/README.md) & [`17-react-internals`](./17-react-internals/README.md): Fiber nodes, reconciliation, hook dispatcher, lane scheduler, compiler HIR transforms, Flight protocol, micro-frontends.
  5. [`18-testing-and-debugging`](./18-testing-and-debugging/README.md) & [`19-production`](./19-production/README.md): Vitest 5 Browser Mode, Testing Library, MSW, Playwright E2E, CSP/XSS hardening, Docker, Sentry.
  6. [`20-frontend-architecture`](./20-frontend-architecture/README.md): 6-layer feature architecture, API & error architecture, ESLint `no-restricted-imports` + `dependency-cruiser` boundary enforcement, Storybook for `ui/`-only components.
- **Architecture Milestone**: Automated CI boundary lints (`eslint` + `dependency-cruiser`) rejecting any `ui/` $\to$ `model/state/api/domain` import, plus real Playwright/Vitest verification logs.
- **Milestone Projects**:
  - [Project 07: Enterprise Admin Dashboard with RBAC & TanStack Table](./22-projects/07-admin-dashboard.md)
  - [Project 16: Infinite Feed with IntersectionObserver](./22-projects/16-infinite-feed-with-intersection-observer.md)

---

## Path 5: Frontend Interview Mastery
- **Goal**: Ace technical machine coding rounds, frontend system design, architecture boundary discussions, and output prediction.
- **Estimated Time**: 20–30 Hours
- **Modules**:
  1. [`23-interview`](./23-interview/README.md): 13 comprehensive guides covering fundamentals, hooks, internals, state management, performance, TypeScript, Router, TanStack Query, testing, accessibility, architecture, system design, and machine coding challenges.
  2. [`24-cheatsheets`](./24-cheatsheets/README.md): 10 rapid reference cards for React 19, hooks, TypeScript, Router, TanStack Query, RHF/Zod, Zustand, Tailwind, shadcn/ui, and testing.
