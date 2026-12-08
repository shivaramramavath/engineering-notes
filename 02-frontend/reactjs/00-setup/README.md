# Module 00: Setup and Modern Tooling

## Syllabus & Topic Overview

Module 00 establishes the modern React 19.3 production baseline: ESNext foundations, pnpm/npm package management, Vite 8.4 (Rolldown), feature-based layered structure, React DevTools profiling, TypeScript 7.0 strict mode, ESLint 10.16 flat config, React 17 -> 18 -> 19.3 migration, StrictMode purity, monorepos, automated architecture boundary enforcement, and a complete 6-layer feature starter template.

### Concept Notes Index

| # | Topic | Summary |
| :--- | :--- | :--- |
| 00 | [00-javascript-for-react.md](./00-javascript-for-react.md) | Essential ESNext features for React: destructuring, rest/spread, closures, async/await, optional chaining, and nullish coalescing. |
| 01 | [01-node-and-npm.md](./01-node-and-npm.md) | Node.js LTS runtime, npm/pnpm package resolution, lockfiles, semantic versioning, and scripts. |
| 02 | [02-vite.md](./02-vite.md) | Deep dive into Vite 8: native ESM dev server, Rolldown production builds, `tsconfigPaths`, and plugins. |
| 03 | [03-project-structure.md](./03-project-structure.md) | Feature-based 6-layer structure (`ui/`, `model/`, `state/`, `api/`, `domain/`, `shared/`), path aliases (`@/`), and asset organization. |
| 04 | [04-react-devtools.md](./04-react-devtools.md) | Mastering React DevTools: inspecting Fiber trees, props/state live inspection, and flamegraph profiling. |
| 05 | [05-typescript-and-linting-setup.md](./05-typescript-and-linting-setup.md) | Strict TypeScript 7.0 compiler options, ESLint 10 flat config with `eslint-plugin-react-hooks` and React Compiler 1.0 rules. |
| 06 | [06-react-versions-and-upgrade-guide.md](./06-react-versions-and-upgrade-guide.md) | Complete upgrade roadmap from React 17 -> 18 -> 19.3: Actions, `useActionState`, `use()`, `ref` prop, `<Activity>`, `useEffectEvent`, and `<ViewTransition>`. |
| 07 | [07-bundlers-compared-vite-rspack-turbopack.md](./07-bundlers-compared-vite-rspack-turbopack.md) | Architectural comparison of Vite 8 (Rolldown), Rspack, Turbopack, and CRA deprecation. |
| 08 | [08-strict-mode-and-dev-behaviours.md](./08-strict-mode-and-dev-behaviours.md) | StrictMode double invocation, effect unmount/remount simulation, component purity, and cleanup verification. |
| 09 | [09-monorepo-setup-for-react.md](./09-monorepo-setup-for-react.md) | pnpm Workspaces, Turborepo 2 pipelines, shared UI packages, and single React instance invariants. |
| 10 | [10-enforcing-architecture-boundaries.md](./10-enforcing-architecture-boundaries.md) | Automated layer enforcement with ESLint 10 `no-restricted-imports`, `dependency-cruiser`, and negative boundary tests. |
| 11 | [11-project-template-for-layered-features.md](./11-project-template-for-layered-features.md) | Complete 6-layer starter blueprint (`ui/`, `model/`, `state/`, `api/` interface + fake, `domain/`, `shared/`) with per-layer tests. |

---

## Learning Outcomes & Core Takeaways

- **Vite 8 & TypeScript 7.0 Mastery**: Configure ultra-fast native ESM development, Rolldown production builds, and strict `tsconfig.json` defaults.
- **React 19.3 Readiness**: Adopt `ref` as a regular prop, Actions (`useActionState`), `use()`, `<Activity>`, `useEffectEvent`, and `<ViewTransition>` while migrating off deprecated React 17/18 APIs.
- **StrictMode Fluency**: Write pure render functions and symmetric `useEffect` cleanups that thrive under double-invocation checks.
- **Enforced Layered Architecture**: Separate `ui/`, `model/`, `state/`, `api/`, `domain/`, and `shared/` and enforce boundaries automatically in CI with ESLint 10 and `dependency-cruiser`.
