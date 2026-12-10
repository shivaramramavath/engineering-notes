# Module 22: Reference Projects (`22-projects`)

> Complete, production-grade reference applications designed to bridge theoretical concepts with real-world architectural mastery. Projects `09`–`19` demonstrate the strict **6-layer feature architecture** (`domain/`, `api/`, `state/`, `model/`, `ui/`, `shared/`) enforced with ESLint 10 flat config and `dependency-cruiser` 18.9.

---

## 1. Project Catalog & Architectural Matrix

| # | Project Name | Slug | State Architecture | UI / Primitives | Key Concepts Demonstrated |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **01** | [Todo with Persistence](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/01-todo-with-persistence.md) | `todo-with-persistence` | React 19 Actions + `useOptimistic` | Tailwind CSS v4 | Form actions, multi-tab local storage sync, inline editing, keyboard a11y |
| **02** | [Kanban Board DnD](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/02-kanban-board-dnd.md) | `kanban-board-dnd` | Zustand v5 + `@dnd-kit` | Tailwind CSS v4 | Multi-column drag and drop, collision detection, keyboard navigation, state history |
| **03** | [Expense Tracker Dashboard](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/03-expense-tracker-dashboard.md) | `expense-tracker-dashboard` | Context API + Recharts | Recharts + Zod | Data visualization, category breakdowns, financial ledger calculations, schema validation |
| **04** | [Movie Explorer TMDB](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/04-movie-explorer.md) | `movie-explorer` | TanStack Query v5 (`useInfiniteQuery`) | Tailwind + TMDB | Infinite scrolling sentinel, debounced search, genre filters, backdrop image portals |
| **05** | [E-Commerce Storefront](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/05-e-commerce-storefront.md) | `e-commerce-storefront` | Zustand v5 (Persist) | Radix UI Sheet | Sliding shopping cart drawer, voucher discounts, inventory quantity steppers |
| **06** | [Markdown Blog](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/06-blog-with-markdown.md) | `blog-with-markdown` | Scroll Spy + Unified AST | Tailwind Typography | AST markdown compilation, code block copy triggers, dynamic Table of Contents |
| **07** | [Enterprise Admin Dashboard](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/07-admin-dashboard.md) | `admin-dashboard` | TanStack Table v8 | Radix UI + Tailwind | High-throughput headless data grid, multi-column sorting, RBAC permission guards |
| **08** | [Realtime Chat Workspace](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/08-realtime-chat.md) | `realtime-chat` | WebSocket + `useOptimistic` | Tailwind CSS v4 | Reconnecting sockets, presence tracking, live typing bubbles, pinned auto-scroll |
| **09** | [Offline Notes PWA](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/09-notes-pwa-offline.md) | `notes-pwa-offline` | `NoteStorage` (Dexie) + Zustand v5 | Tailwind CSS v4 | 6-layer PWA, `useSyncExternalStore` online detection, LWW conflict resolution |
| **10** | [Dynamic Form Builder](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/10-form-builder.md) | `form-builder` | Zustand v5 + RHF v7.93 + Zod v4 | `@dnd-kit` + Tailwind | Pure Zod v4 schema compiler in `domain/`, RHF in `model/`, pure `ui/` preview |
| **11** | [AI Chat Interface](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/11-ai-chat-ui-streaming.md) | `ai-chat-ui-streaming` | `ChatStreamClient` + Zustand v5 | Tailwind + Lucide | `AsyncIterable` SSE streaming, `AbortController`, Zod-validated Generative UI widgets |
| **12** | [Design System Primitives](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/12-design-system-storybook.md) | `design-system-storybook` | Radix + CVA + `ThemeStorage` | Storybook 8.6+ | React 19 native `ref` prop (zero `forwardRef`), `asChild` Slot, CVA variants |
| **13** | [Interactive Node Graph](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/13-flow-editor-react-flow.md) | `flow-editor-react-flow` | `@xyflow/react` + Zustand v5 | React Flow Styles | Pure DAG cycle detection in `domain/`, typed `NodeProps`, `FlowStorage` inversion |
| **14** | [Virtualized Social Feed](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/14-social-feed-infinite-scroll.md) | `social-feed-infinite-scroll` | TanStack Query v5 + `useOptimistic` | `@tanstack/react-virtual` | 10k-item DOM virtualization, `useInfiniteQuery`, optimistic likes in `model/` |
| **15** | [Tech Job Search Portal](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/15-job-board-search-filters.md) | `job-board-search-filters` | `nuqs` v2.10 + TanStack Query v5 | React Router v8.5 | Type-safe URL state in `state/`, `keepPreviousData`, pure facet matching in `domain/` |
| **16** | [Infinite Feed with Intersection Observer](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/16-infinite-feed-with-intersection-observer.md) | `infinite-feed-with-intersection-observer` | TanStack Query v5 + Zustand v5 | `react-intersection-observer` v11 | Neutral `shared/dom-hooks` sentinel, `sentinelRef` prop, cursor deduplication |
| **17** | [Multi-Step Wizard with RHF & Autosave](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/17-form-heavy-app-with-rhf-wizard-and-autosave.md) | `form-heavy-app-with-rhf-wizard-and-autosave` | RHF v7.93 + Zustand v5 + `DraftStorage` | Tailwind CSS v4 | Per-step Zod v4 schemas, debounced autosave, pure `ui/` step forms |
| **18** | [UI Kit with Motion & Storybook](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/18-ui-kit-with-motion-and-storybook.md) | `ui-kit-with-motion-and-storybook` | Stateless Primitives + Zustand v5 | `motion/react` v15 + Radix | `AnimatePresence` + Radix Dialog, `reducedMotion` domain rules, Storybook CSF3 |
| **19** | [Offline-Capable Notes (Query + Zustand)](file:///E:/Learning/engineering-notes/02-frontend/reactjs/22-projects/19-offline-capable-notes-with-query-persistence-and-zustand.md) | `offline-capable-notes-with-query-persistence-and-zustand` | TanStack Query v5 + Zustand `persist` | Tailwind CSS v4 | `QueryCacheStorage` persistence, compacted mutation outbox, `useSyncExternalStore` |

---

## 2. Progressive Learning Pathways

### Pathway A: Modern UI Architecture & Design Systems
- Start with **01-todo-with-persistence** (React 19 Actions) ➔ **12-design-system-storybook** (React 19 `ref` & CVA) ➔ **18-ui-kit-with-motion-and-storybook** (`motion/react` v15 & Radix) ➔ **17-form-heavy-app-with-rhf-wizard-and-autosave** (RHF + Zod v4 + Autosave).

### Pathway B: Server State, Offline & Realtime Data
- Start with **16-infinite-feed-with-intersection-observer** (`useInfiniteQuery` + sentinel) ➔ **15-job-board-search-filters** (`nuqs` URL state) ➔ **11-ai-chat-ui-streaming** (`AsyncIterable` SSE & Generative UI) ➔ **09-notes-pwa-offline** & **19-offline-capable-notes-with-query-persistence-and-zustand** (Offline sync & outbox).

### Pathway C: Complex Canvas, Virtualization & Interactions
- Start with **02-kanban-board-dnd** (`@dnd-kit`) ➔ **10-form-builder** (Dynamic Zod v4 compiler) ➔ **13-flow-editor-react-flow** (DAG validation) ➔ **14-social-feed-infinite-scroll** (TanStack Virtual + `useOptimistic`).

---

## 3. Engineering Quality Guidelines

Every reference project in `09`–`19` complies with the following production criteria:
1. **Strict 6-Layer Architecture**: `domain/` (pure TS/Zod v4), `api/` (`ApiClient`/`Storage` interfaces + fakes), `state/` (Zustand v5 / `nuqs`), `model/` (ViewModels + thin containers), `ui/` (props in, events out), `shared/`.
2. **Automated Boundary Enforcement**: ESLint 10 flat config (`no-restricted-imports`) + `dependency-cruiser` 18.9 rules + negative boundary tests.
3. **React 19.3 & Ecosystem Alignment**: Native `ref` props (zero `forwardRef`), `motion/react` v15, `gcTime`, Zod v4, TypeScript 7.0 strict mode, Vite 8.4, Vitest 5.1.
4. **Accessible Foundations**: Full ARIA markup, keyboard navigation support, reduced-motion fallbacks, and semantic HTML elements.
