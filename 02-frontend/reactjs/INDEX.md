# Global Curriculum & Topic Index (`INDEX.md`)

> Complete index of all 26 modules (`00`–`25`), `21-specializations/animation/` (19 Motion v15 notes), `21-specializations/react-flow/` (5 notes), `25-browser-apis-in-react/` (25 notes), `22-projects/` (19 projects), `23-interview/` (16 guides), `24-cheatsheets/` (12 cards), and `_libraries/` (43 cards).

---

## 1. Core & Advanced Modules (`00`–`25`)

| # | Module | Overview |
| :---: | :--- | :--- |
| **00** | [`00-setup`](./00-setup/README.md) | JS for React, Node/npm, Vite 8, project structure, DevTools, TS 7 + ESLint 10, React 19 upgrade, bundlers, StrictMode, monorepos, boundary enforcement, layered feature templates |
| **01** | [`01-fundamentals`](./01-fundamentals/README.md) | Thinking in React, JSX, components & props, children & composition, conditional rendering, lists & keys, events, basic forms, JSX transform, component purity |
| **02** | [`02-state-and-rendering`](./02-state-and-rendering/README.md) | State snapshots, batching, state structure & lifting, rendering, lifecycle, preservation & reset, colocation & derived state, Immer, render vs commit, StrictMode double-rendering |
| **03** | [`03-hooks`](./03-hooks/README.md) | Hook rules, `useState`, `useEffect`, you might not need an effect, `useRef`, `useContext`, `useReducer`, `useMemo`/`useCallback`, `useLayoutEffect`, custom hooks, recipes, `useId`, `useSyncExternalStore`, `useImperativeHandle`, `useInsertionEffect`, `useOptimistic`, `useActionState`, `useFormStatus`, `use()`, `useEffectEvent` |
| **04** | [`04-typescript-with-react`](./04-typescript-with-react/README.md) | Typing components & props, events, hooks, generics, utility types, advanced typing, typing `ref` as a prop in React 19, polymorphic components |
| **05** | [`05-component-design`](./05-component-design/README.md) | API design, composition, compound components, legacy patterns, headless/render props, `asChild` slots, state reducer, hooks as services, `ui/`-only components, view-model hooks, fat-component refactoring, dependency inversion, testing each layer, layer anti-patterns |
| **06** | [`06-forms`](./06-forms/README.md) | Controlled/uncontrolled, validation, RHF v7 deep dive (`register`, `useController`, `formState`, `useWatch`, `useFieldArray`, async validation, defaults/reset, dirty/unsaved guard, form context vs prop passing, `ui/`-only fields, autosave/drafts, RHF + TanStack Query in VM, a11y, testing, perf), React 19 Form Actions, TanStack Form, Zod v4 |
| **07** | [`07-styling`](./07-styling/README.md) | CSS essentials, CSS Modules, Tailwind CSS, responsive design, theming/dark mode, styling compared, Tailwind v4 (`@theme`), zero-runtime CSS-in-JS |
| **08** | [`08-accessibility`](./08-accessibility/README.md) | Semantic HTML, ARIA, keyboard & focus management, screen readers, checklist, Radix & React Aria, Playwright a11y testing |
| **09** | [`09-ui-components`](./09-ui-components/README.md) | shadcn/ui, variants, dialogs/modals, dropdowns, tabs, command palette, form controls, data tables, toasts, design system, TanStack Table v8, Dnd-kit, Floating UI |
| **10** | [`10-routing`](./10-routing/README.md) | React Router, nested routes/layouts, dynamic routes, navigation, route protection, route data loading, search/filter URL state, React Router Library vs Framework, TanStack Router v1 |
| **11** | [`11-api-integration`](./11-api-integration/README.md) | Fetch, Axios, `ApiClient` interfaces, authentication, refresh token flow, error handling, realtime, GraphQL & tRPC, SSE & streaming, OAuth/OIDC SPA flows |
| **12** | [`12-server-state`](./12-server-state/README.md) | Server vs client state, fetching, loading/error, TanStack Query v5 deep dive (caching, mutations, optimistic updates, pagination/infinite, `useSuspenseQuery`, SSR hydration, key factories, `queryOptions`, `select`, `placeholderData`, dependent/parallel, invalidation vs `setQueryData`, prefetching, retries, `AbortSignal`, polling, offline `networkMode`, DevTools, testing, layering, anti-patterns, v4 $\to$ v5 migration, global cache events, RTK/SWR comparison) |
| **13** | [`13-state-management`](./13-state-management/README.md) | Choosing state management, Context patterns, reducer + Context, Zustand v5 deep dive (typing stores, `useShallow` selectors, actions, derived state, slices, middleware, async actions, outside React, SSR/test stores, resetting/testing, `Storage` interface, stores behind interfaces, cross-tab sync, UI-only stores), Redux Toolkit, Jotai, XState, Signals |
| **14** | [`14-performance`](./14-performance/README.md) | Profiling & measuring, rendering perf, memoization, code splitting & lazy loading, virtualization, bundle optimization, network perf, React Compiler 1.0 in practice, Web Workers |
| **15** | [`15-concurrent-and-modern-react`](./15-concurrent-and-modern-react/README.md) | Concurrent rendering, transitions, `useDeferredValue`, Suspense, error boundaries, React 19 features, React Compiler, Server Components & SSR, View Transitions API |
| **16** | [`16-advanced-react`](./16-advanced-react/README.md) | Portals, refs & imperative handles, external stores, i18n, custom renderers/reconciler, Flight protocol, micro-frontends & Module Federation |
| **17** | [`17-react-internals`](./17-react-internals/README.md) | Fiber architecture, reconciliation, how hooks work, scheduler & lanes, event system, compiler transforms internals |
| **18** | [`18-testing-and-debugging`](./18-testing-and-debugging/README.md) | Testing fundamentals, Vitest 5, component testing with RTL, hook testing, mocking & MSW, integration testing, Playwright E2E, debugging, Vitest Browser Mode |
| **19** | [`19-production`](./19-production/README.md) | Environment variables, build, deployment, Docker, CI/CD, security, error monitoring, performance monitoring, production checklist, CSP & XSS hardening |
| **20** | [`20-frontend-architecture`](./20-frontend-architecture/README.md) | Feature-based architecture, 6-layer architecture, API architecture, error-handling architecture, scaling large apps, CRA to Vite migration, ESLint + `dependency-cruiser` boundaries, Storybook for `ui/`-only components |
| **21** | [`21-specializations`](./21-specializations/README.md) | Motion v15 (19 notes), React Flow (5 notes), Recharts/visx, Leaflet/MapLibre, TipTap/Lexical, PWA, CRDTs/Yjs, AI streaming UIs, React Three Fiber |
| **22** | [`22-projects`](./22-projects/README.md) | 19 full production reference applications with layered architecture, boundary lints, tests, and real verification logs |
| **23** | [`23-interview`](./23-interview/README.md) | 16 comprehensive interview guides (fundamentals, RHF, Browser APIs, Motion, layered architecture, system design & machine coding) |
| **24** | [`24-cheatsheets`](./24-cheatsheets/README.md) | 12 rapid engineering reference cards |
| **25** | [`25-browser-apis-in-react`](./25-browser-apis-in-react/README.md) | 25 deep-dive notes on Browser APIs modeled as external systems |

---

## 2. Specializations (`21-specializations/`)

### Animation with Motion v15 (`21-specializations/animation/` — 19 Notes)
- [Animation Module Index](./21-specializations/animation/README.md)
- [00: Motion Overview & Package Names](./21-specializations/animation/00-motion-overview-and-package-names.md)
- [01: Motion Components Basics](./21-specializations/animation/01-motion-components-basics.md)
- [02: Springs, Tweens & Physics](./21-specializations/animation/02-springs-tweens-and-physics.md)
- [03: Variants & Orchestration](./21-specializations/animation/03-variants-and-orchestration.md)
- [04: Layout Animations & Shared Layout (`LayoutGroup`)](./21-specializations/animation/04-layout-animations-and-shared-layout.md)
- [05: `AnimatePresence` & Exit Animations](./21-specializations/animation/05-animatepresence-and-exit-animations.md)
- [06: Gestures (Hover, Tap, Drag)](./21-specializations/animation/06-gestures-hover-tap-drag.md)
- [07: Scroll-Linked Animation & `useInView`](./21-specializations/animation/07-scroll-linked-animation-and-useinview.md)
- [08: Imperative Animation with `useAnimate`](./21-specializations/animation/08-imperative-animation-with-useanimate.md)
- [09: Motion Values & Transforms](./21-specializations/animation/09-motion-values-and-transforms.md)
- [10: SVG & Path Animation](./21-specializations/animation/10-svg-and-path-animation.md)
- [11: `Reorder` & Lists](./21-specializations/animation/11-reorder-and-lists.md)
- [12: Page Transitions vs the View Transitions API](./21-specializations/animation/12-page-transitions-vs-the-view-transitions-api.md)
- [13: Performance, GPU & Layout Thrash](./21-specializations/animation/13-performance-gpu-and-layout-thrash.md)
- [14: Accessibility & Reduced Motion (`MotionConfig`)](./21-specializations/animation/14-accessibility-and-reduced-motion.md)
- [15: Motion in `ui/`-Only Components](./21-specializations/animation/15-motion-in-ui-only-components.md)
- [16: Animation State Machines](./21-specializations/animation/16-animation-state-machines.md)
- [17: Testing Animations](./21-specializations/animation/17-testing-animations.md)
- [18: CSS vs Motion vs AutoAnimate vs GSAP](./21-specializations/animation/18-css-vs-motion-vs-auto-animate-vs-gsap.md)

### React Flow (`21-specializations/react-flow/` — 5 Notes)
- [React Flow Module Index](./21-specializations/react-flow/README.md)
- [00: Nodes & Edges](./21-specializations/react-flow/00-nodes-and-edges.md)
- [01: Custom Nodes & Edges](./21-specializations/react-flow/01-custom-nodes-and-edges.md)
- [02: Node State](./21-specializations/react-flow/02-node-state.md)
- [03: Connection Validation](./21-specializations/react-flow/03-connection-validation.md)
- [04: Drag & Drop](./21-specializations/react-flow/04-drag-and-drop.md)

### Additional Specializations (`21-specializations/`)
- [05: Data Visualization (Recharts & visx)](./21-specializations/05-data-visualization-recharts-visx.md)
- [06: Maps with Leaflet & MapLibre](./21-specializations/06-maps-with-leaflet-maplibre.md)
- [07: Rich Text (TipTap & Lexical)](./21-specializations/07-rich-text-tiptap-lexical.md)
- [08: PWA & Offline-First](./21-specializations/08-pwa-and-offline-first.md)
- [09: Realtime Collaboration (CRDT & Yjs)](./21-specializations/09-realtime-collaboration-crdt-yjs.md)
- [10: AI Chat UIs & Streaming](./21-specializations/10-ai-chat-uis-streaming.md)
- [11: Canvas & React Three Fiber Overview](./21-specializations/11-canvas-three-fiber-overview.md)

---

## 3. Browser APIs in React (`25-browser-apis-in-react/` — 25 Notes)

- [Module 25 Index](./25-browser-apis-in-react/README.md)
- [00: Browser APIs & the External System Model](./25-browser-apis-in-react/00-browser-apis-and-the-external-system-model.md)
- [01: `IntersectionObserver`](./25-browser-apis-in-react/01-intersection-observer.md)
- [02: `react-intersection-observer` Library](./25-browser-apis-in-react/02-react-intersection-observer-library.md)
- [03: `ResizeObserver`](./25-browser-apis-in-react/03-resize-observer.md)
- [04: `MutationObserver` Use Cases](./25-browser-apis-in-react/04-mutation-observer-use-cases.md)
- [05: `matchMedia` & User Preference Hooks](./25-browser-apis-in-react/05-matchmedia-and-user-preference-hooks.md)
- [06: Page Visibility & Window Focus](./25-browser-apis-in-react/06-page-visibility-and-window-focus.md)
- [07: Online/Offline & Network Information](./25-browser-apis-in-react/07-online-offline-and-network-information.md)
- [08: Storage Hooks with `useSyncExternalStore`](./25-browser-apis-in-react/08-storage-hooks-with-usesyncexternalstore.md)
- [09: `BroadcastChannel` & Multi-Tab Sync](./25-browser-apis-in-react/09-broadcastchannel-and-multi-tab-sync.md)
- [10: Clipboard & Web Share](./25-browser-apis-in-react/10-clipboard-and-web-share.md)
- [11: Geolocation & the Permissions API](./25-browser-apis-in-react/11-geolocation-and-the-permissions-api.md)
- [12: Notifications & Push Overview](./25-browser-apis-in-react/12-notifications-and-push-overview.md)
- [13: Fullscreen & Pointer Lock](./25-browser-apis-in-react/13-fullscreen-and-pointer-lock.md)
- [14: Idle Callbacks & Scheduler APIs](./25-browser-apis-in-react/14-idle-callbacks-and-scheduler-apis.md)
- [15: Web Workers & `OffscreenCanvas` in React](./25-browser-apis-in-react/15-web-workers-and-offscreencanvas-in-react.md)
- [16: File API, Drag-and-Drop & `react-dropzone`](./25-browser-apis-in-react/16-file-api-drag-and-drop-and-react-dropzone.md)
- [17: History, URL State & `nuqs`](./25-browser-apis-in-react/17-history-url-state-and-nuqs.md)
- [18: Pointer Events & Gesture Hooks](./25-browser-apis-in-react/18-pointer-events-and-gesture-hooks.md)
- [19: Keyboard Shortcuts & Hotkeys](./25-browser-apis-in-react/19-keyboard-shortcuts-and-hotkeys.md)
- [20: Focus Management & `inert`](./25-browser-apis-in-react/20-focus-management-and-inert.md)
- [21: Popover, `<dialog>` & Anchor Positioning](./25-browser-apis-in-react/21-popover-dialog-and-anchor-positioning.md)
- [22: Scroll & Resize Performance](./25-browser-apis-in-react/22-scroll-and-resize-performance.md)
- [23: Writing a Browser Hook Checklist](./25-browser-apis-in-react/23-writing-a-browser-hook-checklist.md)
- [24: Testing Browser API Hooks](./25-browser-apis-in-react/24-testing-browser-api-hooks.md)

---

## 4. Production Reference Projects (`22-projects/` — 19 Projects)

- [Projects Overview](./22-projects/README.md)
1. [01: Todo with Persistence](./22-projects/01-todo-with-persistence.md)
2. [02: Kanban Board (DnD)](./22-projects/02-kanban-board-dnd.md)
3. [03: Expense Tracker Dashboard](./22-projects/03-expense-tracker-dashboard.md)
4. [04: Movie Explorer](./22-projects/04-movie-explorer.md)
5. [05: E-Commerce Storefront](./22-projects/05-e-commerce-storefront.md)
6. [06: Blog with Markdown](./22-projects/06-blog-with-markdown.md)
7. [07: Admin Dashboard](./22-projects/07-admin-dashboard.md)
8. [08: Realtime Chat](./22-projects/08-realtime-chat.md)
9. [09: Notes PWA Offline](./22-projects/09-notes-pwa-offline.md)
10. [10: Form Builder](./22-projects/10-form-builder.md)
11. [11: AI Chat UI Streaming](./22-projects/11-ai-chat-ui-streaming.md)
12. [12: Design System & Storybook](./22-projects/12-design-system-storybook.md)
13. [13: Flow Editor (React Flow)](./22-projects/13-flow-editor-react-flow.md)
14. [14: Social Feed Infinite Scroll](./22-projects/14-social-feed-infinite-scroll.md)
15. [15: Job Board Search Filters](./22-projects/15-job-board-search-filters.md)
16. [16: Infinite Feed with IntersectionObserver](./22-projects/16-infinite-feed-with-intersection-observer.md)
17. [17: Form-Heavy App with RHF Wizard & Autosave](./22-projects/17-form-heavy-app-with-rhf-wizard-and-autosave.md)
18. [18: UI Kit with Motion v15 & Storybook](./22-projects/18-ui-kit-with-motion-and-storybook.md)
19. [19: Offline-Capable Notes with Query Persistence & Zustand](./22-projects/19-offline-capable-notes-with-query-persistence-and-zustand.md)

---

## 5. Interview Guides (`23-interview/` — 16 Guides)

- [Interview Prep Index](./23-interview/README.md)
- [00: React Fundamentals](./23-interview/00-react-fundamentals.md)
- [01: Hooks](./23-interview/01-hooks.md)
- [02: Rendering & Internals](./23-interview/02-rendering-and-internals.md)
- [03: State Management](./23-interview/03-state-management.md)
- [04: Performance](./23-interview/04-performance.md)
- [05: TypeScript React](./23-interview/05-typescript-react.md)
- [06: React Router](./23-interview/06-react-router.md)
- [07: TanStack Query](./23-interview/07-tanstack-query.md)
- [08: Testing](./23-interview/08-testing.md)
- [09: Accessibility](./23-interview/09-accessibility.md)
- [10: Architecture](./23-interview/10-architecture.md)
- [11: Frontend System Design](./23-interview/11-frontend-system-design.md)
- [12: Coding Challenges](./23-interview/12-coding-challenges.md)
- [13: RHF & Forms Q&A](./23-interview/13-rhf-and-forms-qa.md)
- [14: Browser APIs & Motion Q&A](./23-interview/14-browser-apis-and-motion-qa.md)
- [15: Layered Architecture & View-Models Q&A](./23-interview/15-layered-architecture-and-viewmodels-qa.md)

---

## 6. Cheatsheets (`24-cheatsheets/` — 12 Cards)

- [Cheatsheets Index](./24-cheatsheets/README.md)
- [00: React 19](./24-cheatsheets/00-react.md)
- [01: Hooks](./24-cheatsheets/01-hooks.md)
- [02: TypeScript React](./24-cheatsheets/02-typescript-react.md)
- [03: React Router](./24-cheatsheets/03-react-router.md)
- [04: TanStack Query](./24-cheatsheets/04-tanstack-query.md)
- [05: Forms (RHF & Zod)](./24-cheatsheets/05-forms-rhf-zod.md)
- [06: Zustand](./24-cheatsheets/06-zustand.md)
- [07: Tailwind CSS v4](./24-cheatsheets/07-tailwind.md)
- [08: shadcn/ui](./24-cheatsheets/08-shadcn-ui.md)
- [09: Testing](./24-cheatsheets/09-testing.md)
- [10: Layered Architecture & View-Models](./24-cheatsheets/10-layered-architecture-and-viewmodels.md)
- [11: Browser APIs & Motion](./24-cheatsheets/11-browser-apis-and-motion.md)

---

## 7. Ecosystem Library Cards (`_libraries/` — 43 Cards)

- [AutoAnimate (`@formkit/auto-animate`)](./_libraries/auto-animate.md)
- [CVA, `clsx` & `tailwind-merge`](./_libraries/class-variance-authority-clsx-tailwind-merge.md)
- [`cmdk`](./_libraries/cmdk.md)
- [`date-fns`](./_libraries/date-fns.md)
- [`@dnd-kit`](./_libraries/dnd-kit.md)
- [Embla Carousel (`embla-carousel-react`)](./_libraries/embla-carousel.md)
- [Floating UI (`@floating-ui/react`)](./_libraries/floating-ui.md)
- [`framer-motion` (Legacy Alias Note)](./_libraries/framer-motion.md)
- [`@hookform/resolvers`](./_libraries/hookform-resolvers.md)
- [`i18next`](./_libraries/i18next.md)
- [Immer (`immer`)](./_libraries/immer.md)
- [Motion (`motion/react`)](./_libraries/motion.md)
- [MSW (`msw`)](./_libraries/msw.md)
- [`nuqs`](./_libraries/nuqs.md)
- [Radix UI (`@radix-ui/*`)](./_libraries/radix-ui.md)
- [React Aria Components (`react-aria-components`)](./_libraries/react-aria-components.md)
- [`react-day-picker`](./_libraries/react-day-picker.md)
- [`react-dropzone`](./_libraries/react-dropzone.md)
- [`react-error-boundary`](./_libraries/react-error-boundary.md)
- [`react-helmet-async`](./_libraries/react-helmet-async.md)
- [React Hook Form (`react-hook-form`)](./_libraries/react-hook-form.md)
- [`react-i18next`](./_libraries/react-i18next.md)
- [`react-intersection-observer`](./_libraries/react-intersection-observer.md)
- [`react-markdown`](./_libraries/react-markdown.md)
- [`react-resize-detector`](./_libraries/react-resize-detector.md)
- [React Router (`react-router`)](./_libraries/react-router.md)
- [Recharts (`recharts`)](./_libraries/recharts.md)
- [Redux Toolkit (`@reduxjs/toolkit`)](./_libraries/redux-toolkit.md)
- [`shadcn/ui`](./_libraries/shadcn-ui.md)
- [`socket.io-react-hook` (Stale Warning)](./_libraries/socket.io-react-hook.md)
- [Sonner (`sonner`)](./_libraries/sonner.md)
- [Storybook (`storybook`)](./_libraries/storybook.md)
- [Tailwind CSS (`tailwindcss`)](./_libraries/tailwind.md)
- [TanStack Form (`@tanstack/react-form`)](./_libraries/tanstack-form.md)
- [TanStack Query (`@tanstack/react-query`)](./_libraries/tanstack-query.md)
- [TanStack Table (`@tanstack/react-table`)](./_libraries/tanstack-table.md)
- [TanStack Virtual (`@tanstack/react-virtual`)](./_libraries/tanstack-virtual.md)
- [Testing Library (`@testing-library/react`)](./_libraries/testing-library.md)
- [`use-debounce`](./_libraries/use-debounce.md)
- [`usehooks-ts`](./_libraries/usehooks-ts.md)
- [Vaul (`vaul`)](./_libraries/vaul.md)
- [Zod (`zod`)](./_libraries/zod.md)
- [Zustand (`zustand`)](./_libraries/zustand.md)

---

## 8. Alphabetical Concept Quick-Jump (`00`–`20`)

- **Actions (React 19)**: [Form Actions](./06-forms/07-react-19-form-actions.md) | [React 19 Features](./15-concurrent-and-modern-react/05-react-19-features.md)
- **Architecture & Boundary Lints**: [Enforcing Architecture Boundaries](./00-setup/10-enforcing-architecture-boundaries.md) | [Layered Architecture](./20-frontend-architecture/01-layered-architecture.md) | [ESLint & `dependency-cruiser`](./20-frontend-architecture/06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md)
- **Dependency Inversion**: [Dependency Inversion for API & Stores](./05-component-design/11-dependency-inversion-for-api-and-stores.md) | [Stores Behind Interfaces](./13-state-management/19-stores-behind-interfaces.md)
- **Fat-Component Refactoring**: [Refactoring a Fat Component Step by Step](./05-component-design/10-refactoring-a-fat-component-step-by-step.md) | [Layer Anti-Patterns](./05-component-design/13-layer-anti-patterns.md)
- **Fiber, Lanes & Internals**: [Fiber Architecture](./17-react-internals/00-fiber-architecture.md) | [Reconciliation](./17-react-internals/01-reconciliation.md) | [Scheduler & Lanes](./17-react-internals/03-scheduler-and-lanes.md)
- **Presentational UI & View-Models**: [`ui/`-Only Components](./05-component-design/08-ui-only-components.md) | [View-Model Hooks](./05-component-design/09-view-model-hooks.md) | [Testing Each Layer](./05-component-design/12-testing-each-layer.md)
- **React Compiler 1.0**: [React Compiler in Practice](./14-performance/07-react-compiler-in-practice.md) | [Compiler Transforms Internals](./17-react-internals/05-compiler-transforms-internals.md)
- **React Hook Form v7**: [`register` in Depth](./06-forms/10-register-in-depth.md) | [`Controller` & `useController`](./06-forms/11-controller-and-usecontroller.md) | [`formState` Subscriptions](./06-forms/12-formstate-subscriptions-and-rerenders.md) | [RHF + TanStack Query in VM](./06-forms/21-rhf-with-tanstack-query-mutations-in-a-view-model.md)
- **TanStack Query v5**: [`queryOptions` & Type-Safe Reuse](./12-server-state/11-queryoptions-and-type-safe-reuse.md) | [`useSuspenseQuery`](./12-server-state/08-tanstack-query-v5-suspense.md) | [Migrating v4 to v5](./12-server-state/25-migrating-v4-to-v5.md)
- **`useEffectEvent` & `useSyncExternalStore`**: [`useEffectEvent`](./03-hooks/19-useEffectEvent.md) | [`useSyncExternalStore`](./03-hooks/12-useSyncExternalStore.md)
- **Zustand v5**: [Selectors & Re-render Control (`useShallow`)](./13-state-management/09-selectors-and-rerender-control.md) | [Slices Pattern](./13-state-management/12-slices-pattern.md) | [UI State Stores Done Right](./13-state-management/21-ui-state-stores-done-right.md)
