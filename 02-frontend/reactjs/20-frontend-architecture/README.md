# 20 — Frontend Architecture & Scalable Codebases

Architecture is what makes a codebase easy to understand, easy to change, and resilient to organizational scale. This module covers structural patterns and engineering principles for large-scale React 19 applications: feature-based `ui/model/state/api/domain/shared` organization, strict layered dependency inversion, replaceable `ApiClient` contracts, error resilience, monorepo scaling, CRA-to-Vite 8.4 migration, automated boundary enforcement (ESLint 10 + `dependency-cruiser` 18.9), and zero-provider Storybook stories for `ui/` components.

---

## What You'll Be Able to Do After This Module

- **Organize by Feature Domains**: Structure features into 6 strict layers (`ui/`, `model/`, `state/`, `api/`, `domain/`) with narrow `index.ts` public APIs and domain-agnostic `shared/` primitives.
- **Enforce Layered Dependency Direction**: Separate pure TypeScript `domain/` rules, `api/` contracts, `state/` stores, `model/` view-models, and props-only `ui/` components via dependency inversion.
- **Architect Replaceable API Layers**: Define typed `ApiClient` interfaces with `Http*ApiClient`, MSW handlers, `InMemory*ApiClient` fakes, and TanStack Query v5 `queryOptions`.
- **Engineer Error Resilience**: Normalize failures into `AppError` at the boundary, route expected errors to `model/`/`ui/`, and contain unexpected crashes with tiered `<ErrorBoundary>` fallbacks.
- **Scale Across Teams & Monorepos**: Use `CODEOWNERS`, ADRs, trunk-based feature flags, and `pnpm` + Turborepo workspaces without premature micro-frontends.
- **Modernize Legacy Codebases**: Migrate deprecated Create React App (`react-scripts`) setups to Vite 8.4 (Rolldown), Vitest 5.1, and React 19.3.
- **Automate Architecture Guardrails**: Catch layer violations and circular dependencies in IDE and CI with ESLint 10 `no-restricted-imports` and `dependency-cruiser` 18.9.
- **Preview `ui/` in Storybook Without Providers**: Author CSF3 stories and `play` interaction tests for pure props-only `ui/` components with zero `QueryClientProvider` or router wrappers.

---

## Module Syllabus

| # | Note | Description | Key Architectural Pattern |
| :--- | :--- | :--- | :--- |
| 00 | [00-feature-based-architecture.md](./00-feature-based-architecture.md) | Feature-based `ui/model/state/api/domain/shared` folders, `index.ts` public APIs, Rule of Three | Feature Isolation |
| 01 | [01-layered-architecture.md](./01-layered-architecture.md) | Strict downward dependency direction, dependency inversion, fat component refactoring | Layered Separation |
| 02 | [02-api-architecture.md](./02-api-architecture.md) | `ApiClient` interface, real/MSW/in-memory adapters, `queryOptions`, Zod v4 boundary mapping | Replaceable Data Ports |
| 03 | [03-error-handling-architecture.md](./03-error-handling-architecture.md) | `AppError` normalization, expected vs. unexpected routing, tiered error boundaries | Error Resilience |
| 04 | [04-scaling-large-applications.md](./04-scaling-large-applications.md) | `CODEOWNERS`, ADRs, monorepos (Turborepo), modular monolith vs. micro-frontends | Enterprise Scaling |
| 05 | [05-cra-to-vite-migration.md](./05-cra-to-vite-migration.md) | Step-by-step migration from CRA to Vite 8.4 (Rolldown), Vitest 5.1, and React 19.3 | Tooling Modernization |
| 06 | [06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md](./06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md) | ESLint 10 `no-restricted-imports`, `.dependency-cruiser.cjs`, negative test verification | Automated Guardrails |
| 07 | [07-storybook-for-ui-only-components.md](./07-storybook-for-ui-only-components.md) | Zero-provider CSF3 stories and `play` interaction tests for pure `ui/` components | Isolated UI Catalog |

---

## Architecture Evolution Matrix

| Paradigm / Milestone | Folder Organization | Build & Lint Tooling | State & Data Fetching |
| :--- | :--- | :--- | :--- |
| **Legacy (2018–2021)** | Technical folders (`components/`, `reducers/`) | Create React App / Webpack + `.eslintrc` | Redux monolith + `useEffect` |
| **Intermediate (2022–2024)** | Feature folders (`features/*`) | Vite 4–6 + Jest/Vitest | Zustand + TanStack Query v4/v5 |
| **Modern Enterprise (2026)** | 6-layer features (`ui/model/state/api/domain`) + `shared/` | Vite 8.4 (Rolldown) + ESLint 10 + `dependency-cruiser` 18.9 + Vitest 5.1 | TanStack Query v5 + React 19.3 + React Compiler 1.0 |

---

## Boundary with Other Modules

- **Component Design Patterns**: Read [`05-component-design/`](../05-component-design/README.md) for headless UI and compound component patterns.
- **Server State Integration**: Read [`12-server-state/`](../12-server-state/README.md) for TanStack Query caching architecture.
- **Production & Security**: Read [`19-production/`](../19-production/README.md) for CI/CD pipelines, Dockerization, and CSP hardening.
