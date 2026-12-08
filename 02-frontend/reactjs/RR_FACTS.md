# React Rewrite Baseline Facts & Versions (`RR_FACTS.md`)

> **Verified:** December 2026 (late-2026 ecosystem baseline)  
> **Purpose:** Single source of truth for React, React Compiler, Ecosystem Libraries, Tooling versions, Breaking Changes, and Maintenance Status across `02-frontend/reactjs/`.

---

## 1. Core React & Compiler Baseline

| Package / Feature | Current Stable | Key APIs & Changes | Deprecations / Legacy |
| :--- | :--- | :--- | :--- |
| **`react` / `react-dom`** | **React 19.3** (19.0 GA Dec 2024 -> 19.1 -> 19.2 -> 19.3) | **19.0:** Actions (`<form action>`, `useActionState`, `useFormStatus`, `useOptimistic`), `use(Promise \| Context)`, `ref` as a regular prop, `<Context value={...}>`, native document metadata (`<title>`, `<meta>`, `<link precedence>`), `preload`/`preinit`.<br>**19.1:** `captureOwnerStack` dev introspection.<br>**19.2:** `<Activity>` (keep hidden subtree state alive), `useEffectEvent` (stable non-reactive effect callbacks), Performance Tracks.<br>**19.3:** Stable `<ViewTransition>`, Fragment Refs. | `forwardRef` (use `ref` prop), `propTypes`, `defaultProps` on function components, string refs, legacy Context, `useFormState` (use `useActionState`), `<Context.Provider>` (optional/legacy). |
| **React Compiler** | **1.0 (Stable)** | Build-time auto-memoization of JSX, values, and callbacks via static data-flow/mutability analysis. Compiler diagnostics merged into `eslint-plugin-react-hooks` recommended preset. | Standalone `eslint-plugin-react-compiler` is deprecated/merged into `eslint-plugin-react-hooks`. Manual `useMemo`/`useCallback` only needed as escape hatches or when Compiler is off. |

**Sources:** `react.dev` (React 19 & Compiler 1.0 release notes), `infoq.com`, `npmjs.com`

---

## 2. Build, TypeScript, Linting & Testing Toolchain

| Tool | Package | Verified Stable | Key Notes |
| :--- | :--- | :--- | :--- |
| **Vite** | `vite` | `^8.4.1` | Rolldown (Rust) unified bundler, native `tsconfigPaths`, strict file-serving security. |
| **TypeScript** | `typescript` | `^7.0.2` | Go-powered compiler (`tsgo`) infrastructure, strict mode default. |
| **Vitest** | `vitest` | `^5.1.2` | Vite 8 integration, Browser Mode, strict un-awaited async assertion checks. |
| **Testing Library** | `@testing-library/react` | `^16.x` | Async `act()` + React 19 transitions & Actions support. |
| **ESLint** | `eslint` | `^10.16.0` | Flat Config (`eslint.config.js`) only; `.eslintrc.*` dropped. |
| **React Hooks Lint** | `eslint-plugin-react-hooks` | `^7.1.1` | ESLint 10 support + React Compiler rules built-in. |
| **Playwright** | `playwright` / `@playwright/test` | Current | Real-browser verification (Chromium) for Browser APIs & E2E flows. |

**Sources:** `npmjs.com`, `vite.dev`, `eslint.org`

---

## 3. Core Ecosystem Libraries (Verified Versions & Breaking Changes)

| Library | Package | Verified Version | Status | Architecture Layer & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **TanStack Query** | `@tanstack/react-query` | `v5.108.x` | Active | `api/` + `model/` only. v5 requires single object `{ queryKey, queryFn }`, removed `suspense: true` in `useQuery` (use `useSuspenseQuery` with guaranteed `data: T`), `gcTime` replaces `cacheTime`, `placeholderData: keepPreviousData`. |
| **React Hook Form** | `react-hook-form` | `v7.93.x` | Active | `model/` only (UI receives plain props or `register` attrs / `Controller` props via VM; Zod schemas live in `domain/`). Uncontrolled by default, `formState` Proxy subscriptions. |
| **Zustand** | `zustand` | `v5.1.x` | Active | `state/` + `model/` only. v5 uses `useSyncExternalStore` natively, requires `useShallow` from `zustand/react/shallow` for object/array selectors to prevent infinite re-renders, dropped React <18 support. |
| **Zod** | `zod` | `v4.6.7` | Active | `domain/` only. Zod v4 brings `z.compile()`, ~14x faster string parsing, `zod/mini` tree-shaking, unified `error` option. |
| **React Router** | `react-router` | `v8.5.3` | Active | `model/` / `app/` only. Unified `react-router` package (Library Mode + Framework Mode), requires React 19.2.7+, Node 22.22+. |
| **TanStack Router** | `@tanstack/react-router` | `v1.171.x` | Active | `model/` / `app/` only. Type-safe file-based routing, Zod search params, `ensureQueryData` loader integration. |
| **Motion** *(formerly Framer Motion)* | `motion` | `v15.0.x` | Active | `ui/` only (presentational animation props). Recommended import: `import { motion, AnimatePresence } from "motion/react"`. (`framer-motion` still aliases to it, prefer `motion/react`). |
| **TanStack Form** | `@tanstack/react-form` | `v1.x` | Active | `model/` only. Headless framework-agnostic type-safe form state (v1 stable; v2 alpha underway). |
| **TanStack Virtual** | `@tanstack/react-virtual` | `v3.14.x` | Active | `ui/` / `shared/` hook. Cold-mount perf, end-anchored chat virtualization. |
| **react-intersection-observer** | `react-intersection-observer` | `v11.0.1` | Active | `shared/dom-hooks` / `ui/` sentinel. Ground-up observer lifecycle rewrite for React 17–19. |
| **nuqs** | `nuqs` | `v2.10.3` | Active | `state/` / `model/` URL state. Type-safe search params with debouncing and router adapters. |
| **Sonner** | `sonner` | `v2.0.8` | Active | `ui/` `<Toaster />` + `shared/` Notifier adapter interface. |
| **React Error Boundary** | `react-error-boundary` | Active | Active | `ui/` / `app/` declarative error boundaries with `useTransition` support. |
| **React Aria Components** | `react-aria-components` | Active | Active | `ui/` / `shared/` accessible headless UI primitives (Adobe). |
| **Radix UI** | `@radix-ui/*` | Active | Active | `ui/` / `shared/` accessible primitives (`asChild` Slot). |
| **Floating UI** | `@floating-ui/react` | Active | Active | `ui/` / `shared/dom-hooks` positioning engine. |
| **Vaul** | `vaul` | Active | Active | `ui/` accessible drawer primitive. |
| **cmdk** | `cmdk` | Stable / Low-Activity | Mature | `ui/` command palette core (feature-complete, used by shadcn/ui). |
| **react-dropzone** | `react-dropzone` | Active | Active | `ui/` / `model/` accessible HTML5 drag-and-drop file input. |
| **Embla Carousel** | `embla-carousel-react` | Active | Active | `ui/` headless carousel engine. |
| **use-debounce** | `use-debounce` | Stable | Mature | `model/` / `shared/` value & callback debouncing. |
| **usehooks-ts** | `usehooks-ts` | Active | Active | `shared/dom-hooks` TypeScript utility hooks. |
| **react-resize-detector** | `react-resize-detector` | Active | Active | `shared/dom-hooks` ResizeObserver hook (bundled types; do NOT install `@types/react-resize-detector`). |
| **react-helmet-async** | `react-helmet-async` | Maintained | Maintained | React 19 native `<title>`/`<meta>`/`<link>` replaces most SPA use cases; `react-helmet-async` updated for React 19 compatibility when legacy SSR/head management is needed. |
| **socket.io-react-hook** | `socket.io-react-hook` | **Stale / Unmaintained** | Caution | Prefer `socket.io-client` wrapped behind a typed `RealtimeClient` interface + custom `useSyncExternalStore` / `useEffect` hook in `api/`/`model/`. |
| **Tailwind CSS** | `tailwindcss` / `@tailwindcss/vite` | `v4.x` | Active | Rust/Lightning CSS engine, `@import "tailwindcss";` + `@theme`, zero-config content scanning. |

**Sources:** `npmjs.com`, `zod.dev`, `tanstack.com`, `reactrouter.com`, `nuqs.dev`, `embla-carousel.com`, `usehooks-ts.com`.
