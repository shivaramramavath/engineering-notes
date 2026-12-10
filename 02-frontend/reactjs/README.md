# React Engineering Curriculum

> **A Comprehensive, Production-Grade Engineering Track for Modern React 19+**  
> Covers React 19.3 internals, Concurrent Rendering, React Compiler 1.0, strict 6-layer feature architecture (`ui/` $\to$ `shared/` only), TypeScript 7, Browser APIs, Motion v15, state architectures, accessibility, and production systems design.

---

## Track Overview

This track provides complete, foundational-to-expert coverage of modern React application engineering. It enforces strict separation of concerns (`domain/`, `api/`, `state/`, `model/`, `ui/`, `shared/`), rigorous TypeScript types, real Vitest/Playwright verification, and elimination of outdated legacy patterns (such as `forwardRef`, Create React App, `useFormState`, `cacheTime`, and fat components mixing fetching with JSX).

### Key Architectural & Ecosystem Standards
- **Baseline Runtime**: **React 19.3+** (tested with **Vite 8.4**, **TypeScript 7.0**, **Vitest 5.1**, **ESLint 10**, and **Tailwind CSS v4**).
- **React Compiler 1.0**: Build-time auto-memoization via static data-flow analysis, with diagnostics integrated into `eslint-plugin-react-hooks` v7.
- **Modern Idioms**: Actions (`useActionState`, `useFormStatus`, `useOptimistic`), `use(Promise | Context)`, `<Activity>`, `useEffectEvent`, `<ViewTransition>`, native `<title>`/`<meta>`/`<link>` metadata hoisting, and `ref` as a regular prop.
- **Strict Layered Architecture**: Defined in **[RR_ARCHITECTURE_RULES.md](./RR_ARCHITECTURE_RULES.md)** — `ui/` components are strictly presentational (props in, events out) and may only import from `shared/`. Business rules (`domain/`), HTTP/query adapters (`api/`), client stores (`state/`), and view-model hooks (`model/`) are isolated and boundary-linted.
- **Routing**: React Router v8 (unified `react-router` Library vs Framework mode) and TanStack Router v1.
- **Data Fetching & Forms**: TanStack Query v5 (`queryOptions`, `useSuspenseQuery`, `gcTime`), React Hook Form v7 (`register`, `useController`), TanStack Form v1, and Zod v4.
- **Accessibility**: WCAG 2.2 compliant patterns using Radix UI primitives, React Aria Components, and Playwright/axe verification.

### Track Navigation & Governance Docs
- **[ROADMAP.md](./ROADMAP.md)** — Structured learning tracks, prerequisites, and layered milestone projects.
- **[INDEX.md](./INDEX.md)** — Exhaustive alphabetical index of all 26 modules, specializations, projects, interview guides, cheatsheets, and 43 library cards.
- **[GLOSSARY.md](./GLOSSARY.md)** — Core definitions for React 19.3+, React Compiler, TanStack Query v5, Zustand v5, Motion v15, and layered architecture terms.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — Markdown-only policy, `RR_TEMPLATE_CHECKLIST.md`, boundary lint rules, and scratch workspace verification.
- **[RR_ARCHITECTURE_RULES.md](./RR_ARCHITECTURE_RULES.md)** — Canonical 6-layer feature architecture (`domain/`, `api/`, `state/`, `model/`, `ui/`, `shared/`) and dependency inversion rules.
- **[RR_TEMPLATE_CHECKLIST.md](./RR_TEMPLATE_CHECKLIST.md)** — Exact 13-section concept, project, and library templates.
- **[RR_FACTS.md](./RR_FACTS.md)** — Verified December 2026 ecosystem versions, breaking changes, and maintenance status.

---

## Curriculum Structure (26 Modules + Projects, Interview, Cheatsheets & Libraries)

| Module | Title | Focus & Core Capabilities |
| :---: | :--- | :--- |
| **[00-setup](./00-setup/README.md)** | Setup & Modern Tooling | Vite 8, TypeScript 7, ESLint 10 + React Compiler rules, boundary linting, layered templates, monorepos. |
| **[01-fundamentals](./01-fundamentals/README.md)** | Core Fundamentals | Thinking in React, JSX compilation, component purity, reconciliation keys, events, basic forms. |
| **[02-state-and-rendering](./02-state-and-rendering/README.md)** | State & Render Mechanics | Render vs commit phases, StrictMode double-rendering, batching, state colocation, Immer. |
| **[03-hooks](./03-hooks/README.md)** | React Hooks In-Depth | Built-in hooks (`useState` to `useInsertionEffect`), `useEffectEvent`, `useSyncExternalStore`, `use()`, Action hooks. |
| **[04-typescript-with-react](./04-typescript-with-react/README.md)** | TypeScript Integration | Typing props/events/hooks, generics, polymorphic components, typing `ref` as a prop in React 19. |
| **[05-component-design](./05-component-design/README.md)** | Component Architecture | UI-only components, view-model hooks, fat-component refactoring, dependency inversion, headless/compound/slots. |
| **[06-forms](./06-forms/README.md)** | Forms & Validation | React Hook Form v7 deep dive (`register`, `useController`, `formState`, `useFieldArray`, autosave), React 19 Form Actions, TanStack Form, Zod v4. |
| **[07-styling](./07-styling/README.md)** | Modern Styling | Tailwind CSS v4 (`@tailwindcss/vite`, `@theme`), CSS Modules, responsive design, zero-runtime tokens. |
| **[08-accessibility](./08-accessibility/README.md)** | Web Accessibility (a11y) | Semantic HTML, ARIA, Radix primitives, React Aria, focus management, WCAG 2.2, Playwright a11y. |
| **[09-ui-components](./09-ui-components/README.md)** | Complex UI Components | shadcn/ui, TanStack Table v8, Dnd-kit, Floating UI, command palettes, design systems. |
| **[10-routing](./10-routing/README.md)** | Routing & Navigation | React Router v8 (Library vs Framework), TanStack Router v1 type-safe routes, `nuqs` URL state. |
| **[11-api-integration](./11-api-integration/README.md)** | API & Network Layer | Fetch/Axios clients, `ApiClient` interfaces, OAuth/OIDC SPA flows, SSE streaming, GraphQL, tRPC. |
| **[12-server-state](./12-server-state/README.md)** | Server State & Cache | TanStack Query v5 deep dive (`queryOptions`, key factories, `useSuspenseQuery`, `gcTime`, optimistic updates, offline persistence, v4 $\to$ v5 migration). |
| **[13-state-management](./13-state-management/README.md)** | Client State Management | Zustand v5 deep dive (`useShallow`, slices, middleware, stores behind interfaces, SSR/tests), Redux Toolkit, Jotai, XState, Signals. |
| **[14-performance](./14-performance/README.md)** | Performance & Profiling | React Compiler 1.0 in practice, React Profiler, virtualization, bundle splitting, Web Workers. |
| **[15-concurrent-and-modern-react](./15-concurrent-and-modern-react/README.md)** | Concurrent React | Transitions, `useDeferredValue`, Suspense, `<Activity>`, `<ViewTransition>`, React 19 features, RSC concepts. |
| **[16-advanced-react](./16-advanced-react/README.md)** | Advanced Systems | Portals, `useImperativeHandle`, external stores, i18n, custom renderers, Flight protocol, Micro-frontends. |
| **[17-react-internals](./17-react-internals/README.md)** | React Core Internals | Fiber node structure, reconciliation algorithms, hook dispatcher, lane scheduler, compiler HIR transforms. |
| **[18-testing-and-debugging](./18-testing-and-debugging/README.md)** | Testing & Debugging | Vitest 5 + Browser Mode, Testing Library, MSW network mocking, Playwright E2E, per-layer testing. |
| **[19-production](./19-production/README.md)** | Production Readiness | Docker containers, CI/CD pipelines, CSP/XSS security hardening, Sentry, performance monitoring. |
| **[20-frontend-architecture](./20-frontend-architecture/README.md)** | Architecture & Design | Feature-based & 6-layer architecture, API & error architecture, ESLint/dependency-cruiser boundaries, Storybook. |
| **[21-specializations](./21-specializations/README.md)** | Specialized Domains | Motion v15 animations (19 notes), React Flow node editors (5 notes), Recharts, maps, TipTap/Lexical, PWA, CRDTs, AI streaming UIs. |
| **[22-projects](./22-projects/README.md)** | Production Projects | 19 full production reference applications with layered architecture, boundary lints, tests, and verification logs. |
| **[23-interview](./23-interview/README.md)** | Interview Preparation | 13 comprehensive guides covering hooks, internals, state, architecture, machine coding, and staff frontend system design. |
| **[24-cheatsheets](./24-cheatsheets/README.md)** | Quick Reference Cards | 10 rapid reference cards for React 19, hooks, TypeScript, Router, TanStack Query, RHF/Zod, Zustand, Tailwind, shadcn/ui, and testing. |
| **[25-browser-apis-in-react](./25-browser-apis-in-react/README.md)** | Browser APIs in React | 25 deep-dive notes modeling Browser APIs as external systems (`IntersectionObserver`, `ResizeObserver`, `BroadcastChannel`, `useSyncExternalStore`, Workers, `nuqs`, Popover/Dialog). |
| **[_libraries](./_libraries/)** | Ecosystem Libraries | 43 concise library reference cards with layered examples (`TanStack`, `RHF`, `Zustand`, `Motion`, `Zod`, `nuqs`, `Radix`, `React Aria`, etc.). See [INDEX.md](./INDEX.md#ecosystem-library-cards-_libraries). |

---

## Cross-Repository Navigation

- **Next.js & Server Components**: [02-frontend/nextjs](../nextjs/README.md)
- **TypeScript Language Fundamentals**: [01-languages/typescript](../../01-languages/typescript/README.md)
- **JavaScript Core & Runtime**: [01-languages/javascript](../../01-languages/javascript/README.md)
- **CSS Architecture & Layout**: [02-frontend/css](../css/README.md)
- **HTML Semantics & Web Platform**: [02-frontend/html](../html/README.md)
- **Backend API Engineering**: [03-backend](../../03-backend/)
- **Project Patterns & Architecture**: [06-project-patterns](../../06-project-patterns/README.md)
- **SOLID Design Patterns**: [08-solid-design-patterns](../../08-solid-design-patterns/README.md)
- **AI Streaming UIs (in React)**: [21-specializations/10-ai-chat-uis-streaming.md](./21-specializations/10-ai-chat-uis-streaming.md) & [Project 11](./22-projects/11-ai-chat-ui-streaming.md)
