# Scaling Large Applications

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 (Rolldown) + TypeScript 7.0 (`tsgo`) project references dramatically reduce monorepo build and typecheck times; React Compiler 1.0 eliminates manual memoization debt across large component trees.

---

## 1. Concept Overview

An application built by three engineers in six months behaves nothing like one maintained by forty engineers for five years. **Scaling a frontend** is primarily about **keeping change safe, fast, and independent** as the codebase, team count, and product complexity grow.

> **Don't scale prematurely.** Most apps never need micro-frontends or a 10-package monorepo. Adopt each scaling mechanism in response to a **specific, felt bottleneck**.

```text
Stage 1: Small app                   ──▶ Keep ui/ pure, no fetch() in JSX
Stage 2: Growing single app          ──▶ features/* + shared/ + ESLint & depcruise boundaries
Stage 3: Multi-team single app       ──▶ CODEOWNERS, generators, ADRs, CI affected checks
Stage 4: Multiple apps sharing UI    ──▶ Monorepo (pnpm workspaces + Turborepo + packages/ui)
Stage 5: Independent org deploys     ──▶ Separate apps or micro-frontends (only if org demands it)
```

---

## 2. Key Mechanics & Architecture

### Dimensions of Scale

| Dimension | Felt Pain | Architectural Lever |
| :--- | :--- | :--- |
| **Codebase Size** | Slow typecheck/tests, tangled imports | 6-layer feature boundaries, TS project references, `dependency-cruiser` |
| **Team Size** | Merge conflicts, "who owns this?" | `CODEOWNERS`, feature ownership, automated lint/format |
| **Number of Teams** | Blocked releases, coordination tax | Public `index.ts` contracts, feature flags, trunk-based development |
| **Runtime Size** | Heavy initial JS bundle | Per-route lazy splitting, CI bundle budgets, `shared/ui` tree-shaking |
| **Time / Longevity** | Stalled React/router upgrades, lost context | ADRs, incremental strangler-fig migrations, codemods |

### Technical Characteristics Table

| Characteristic | Behavior at Scale (React 19.3 + Vite 8.4) |
| :--- | :--- |
| **Execution Phase** | Boundary enforcement (`eslint`, `depcruise`), typechecking (`tsgo`), and Turborepo task caching run at build/CI time—zero runtime cost. |
| **Batching Semantics** | Keeping server state in TanStack Query and UI state in feature-scoped `state/` prevents global store cascades. |
| **StrictMode Behavior** | StrictMode catches impure renders early across large teams before they compound into race conditions. |
| **React Compiler Impact** | React Compiler 1.0 removes the need for teams to police `useMemo`/`useCallback` in PR reviews, provided `ui/` stays pure. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Explicit Team Ownership with `CODEOWNERS`

```text
# .github/CODEOWNERS
/src/features/billing/      @acme/payments-team
/src/features/projects/     @acme/core-team
/src/shared/ui/             @acme/design-system-team
/src/shared/lib/api/        @acme/platform-team
/.github/workflows/         @acme/platform-team
```

### 3.2 Realistic: Monorepo Layout (`pnpm` + `Turborepo`)

When multiple apps (customer web, internal admin) share a design system and typed API contracts, extract `shared/` into workspace packages:

```text
repo/
├── apps/
│   ├── web/                  # Main customer SPA (Vite 8.4 + React 19.3)
│   └── admin/                # Internal operations app
├── packages/
│   ├── ui/                   # Pure props-only design system primitives
│   ├── api-contracts/        # Shared Zod schemas & OpenAPI-generated types
│   └── config-eslint/        # Shared ESLint 10 flat config + boundary rules
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "typecheck": { "dependsOn": ["^typecheck"] },
    "lint": {},
    "test": { "dependsOn": ["^build"] },
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] }
  }
}
```

### 3.3 Edge Case: Architecture Decision Records (ADRs)

An ADR captures **why** a costly-to-reverse decision was made so new hires don't re-litigate it every six months:

```markdown
# ADR 0007: Enforce 6-Layer Feature Boundaries with ESLint & Dependency Cruiser

- **Status**: Accepted (2026-11-10)
- **Context**: `ui/` components were importing `useQuery` and Zustand directly, breaking Storybook and slowing tests.
- **Decision**: Separate every feature into `domain/`, `api/`, `state/`, `model/`, and `ui/`. Enforce with ESLint 10 `no-restricted-imports` and `.dependency-cruiser.cjs`.
- **Consequences**:
  - (+) `ui/` tests run with zero providers; `domain/` tests run without jsdom.
  - (-) Requires a `model/` view-model hook per screen.
```

### 3.4 Failure Mode & Fix: Micro-Frontends Adopted for Technical Decoupling

**Failure Mode:** A 15-person team splits one app into 5 Module Federation micro-frontends just to "decouple the code". They immediately hit duplicate React bundles, version drift, broken cross-app routing, and 5× CI pipeline maintenance.

**Fix:** Micro-frontends solve an **organizational** problem (autonomous teams requiring independent production deploys), not a code-organization problem. Use a **modular monolith** (6-layer feature folders + `index.ts` public APIs + `dependency-cruiser` + monorepo packages) until independent deploys are genuinely required.

### 3.5 Modern React 19: Trunk-Based Development with Feature Flags

At scale, long-lived feature branches cause painful merge conflicts. Ship incomplete features merged behind typed feature flags evaluated in `model/`:

```ts
// features/billing/model/useBillingViewModel.ts
export function useBillingViewModel(flags: { enableAnnualToggle: boolean }) {
  return {
    showAnnualToggle: flags.enableAnnualToggle,
    // ...
  };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Micro-frontends for a single small/medium org | Confusing organizational autonomy with module decoupling | Use a modular monolith with enforced feature boundaries |
| Enforcing architecture only via PR review comments | Humans miss imports under deadline pressure | Automate with ESLint 10, `dependency-cruiser`, and CI checks |
| Creating 15 tiny monorepo packages that always change together | Over-fragmented package boundaries slow down releases | Keep cohesive features in one app; extract packages only for multi-app reuse |
| Half-finished migrations with no owner or deadline | Two competing patterns coexist indefinitely | Timebox migrations, track legacy count in CI, and use `warn` → `error` lint |
| Tolerating a 2% flaky test rate across 1,000 tests | CI fails on nearly every PR, eroding trust | Quarantine/fix flaky tests immediately; keep `ui/` and `domain/` tests deterministic |
| Big-bang rewrites ("stop the world for 6 months") | Rewrites re-introduce old bugs while product work stalls | Use the strangler-fig pattern behind tests and route/feature boundaries |

---

## 5. React Internals: Beneath the Abstraction

1. **Bundle Graph & Chunk Isolation**: Vite 8.4 (Rolldown) builds a static module dependency graph. Strict `features/*/index.ts` boundaries prevent accidental transitive imports from pulling heavy admin/chart dependencies into the public customer route chunk.
2. **React Compiler 1.0 Across Teams**: In large codebases, manual `useMemo` / `useCallback` dependencies frequently rot during refactors, causing either stale closures or broken memoization. React Compiler 1.0 compiles reactive scopes deterministically at build time.

---

## 6. Performance, Bundling & React Compiler

- **Affected-Only CI**: In Turborepo monorepos, `turbo run test lint typecheck --affected` skips unchanged packages, keeping PR feedback under 2 minutes even as total lines of code grow 10×.
- **Bundle Budgets in CI**: Enforce chunk size thresholds in CI so a single dependency addition (e.g., an un-tree-shaken icon pack) fails the PR before reaching production.
- **TypeScript 7.0 (`tsgo`)**: Enable `isolatedModules`, `skipLibCheck`, and project references so IDE responsiveness and CI typechecking scale linearly.

---

## 7. Accessibility (a11y) & Usability

- **Centralized Design System (`packages/ui` or `src/shared/ui`)**: Fixing keyboard focus trapping, `Escape` handling, or contrast in one shared `<Dialog />` fixes accessibility across every team's features simultaneously.
- **Automated PR Gate**: Run `axe-core` / Playwright accessibility assertions in CI on shared primitives so regressions cannot merge.

---

## 8. Testing & Verification Patterns

- **Pyramid Ratios at Scale**:
  - **70% Fast Unit & Component Tests**: Pure `domain/` tests (zero DOM) + props-only `ui/` tests (zero providers) + `model/` `renderHook` tests with in-memory fakes.
  - **20% Integration Tests**: Feature container + MSW + `QueryClientProvider`.
  - **10% E2E Smoke Tests**: Playwright critical user journeys (login, checkout, core CRUD).
- **Parallelism & Sharding**: Run Vitest worker pools locally and shard Playwright suites across CI runners.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Era | Scaling Bottleneck | Modern Solution (2026) |
| :--- | :--- | :--- |
| **2018–2021** | Monolithic Webpack + Redux + CRA | Feature folders + TanStack Query |
| **2022–2024** | Manual `memo`/`useCallback`, slow ESLint `.eslintrc` | Vite 5/6 + ESLint flat config + Turborepo |
| **2025–2026** | Multi-app typecheck & bundle scale | React 19.3 + Compiler 1.0 + Vite 8.4 (Rolldown) + TS 7.0 + `dependency-cruiser` 18.9 |

---

## 10. Security & Hardening

- **Dependency Governance**: Every new npm package affects the whole bundle and supply-chain surface. Require platform/security review for new dependencies and run `npm audit` / lockfile integrity checks in CI.
- **Branch Protection + `CODEOWNERS`**: Require passing `typecheck`, `lint`, `depcruise`, and `test` checks plus owner approval for `shared/lib/api/` and auth modules.

---

## 11. Real-World Case Study

**Scenario:** A 50-engineer e-commerce platform had 28-minute CI runs, frequent regressions in checkout, and zero clear ownership.

1. **Enforced 6-Layer Boundaries**: Added ESLint `no-restricted-imports` and `.dependency-cruiser.cjs` across `features/*`.
2. **Extracted `packages/ui`**: Moved 35 design-system primitives into a Turborepo workspace package with Storybook and `axe-core` checks.
3. **Enabled Affected-Only CI**: Switched CI to `turbo run test lint typecheck --affected` and Vitest sharding.
4. **Outcome**: Median PR CI time dropped from 28 minutes to 4.5 minutes, and cross-feature regression bugs fell significantly.

---

## 12. Interview Q&A

<details>
<summary>1. When should a team adopt a monorepo vs. keeping a single-package modular monolith?</summary>

Stay a single-package modular monolith as long as you have one deployable app—strong feature folders + ESLint/`dependency-cruiser` boundaries give you clean isolation with zero workspace overhead. Adopt a monorepo when you have **multiple apps** sharing a design system or API contracts, or when CI needs affected-only caching across packages.

</details>

<details>
<summary>2. What is the real reason to adopt micro-frontends, and why are they usually the wrong default?</summary>

Micro-frontends solve an **organizational** need: multiple autonomous teams that must build and deploy independently without coordinating releases. They add heavy costs (duplicate dependencies, runtime composition complexity, version drift, harder E2E testing). A modular monolith solves code decoupling at a fraction of the cost.

</details>

<details>
<summary>3. How do CODEOWNERS and automated boundary checks complement each other?</summary>

`CODEOWNERS` routes PRs to the domain experts who understand the feature's business rules, while ESLint and `dependency-cruiser` mechanically block forbidden cross-layer or cross-feature imports before human review even starts.

</details>

<details>
<summary>4. How does the Strangler Fig pattern work for frontend migrations?</summary>

Build the new pattern (e.g., Vite + 6-layer feature) alongside the legacy code, route new screens or migrated features to it incrementally, enforce "new code uses new pattern" via lint rules, and delete the legacy code only after all usages are migrated.

</details>

<details>
<summary>5. What is an Architecture Decision Record (ADR), and when should you write one?</summary>

An ADR is a short markdown file in the repo documenting a technical decision, its context, alternatives considered, and consequences. Write one for decisions that are costly to reverse (state management, routing, API client architecture, monorepo tooling) so context survives team turnover.

</details>

<details>
<summary>6. Why do barrel files (index.ts) hurt test and dev performance at scale?</summary>

Re-exporting dozens of modules from a single `index.ts` forces Vite's dev server and Vitest to resolve and transform the entire subgraph even when a test only imports one function. Keep feature `index.ts` public APIs small and never nest barrels.

</details>

<details>
<summary>7. How do you prevent a shared/ folder from becoming a bottleneck at scale?</summary>

Assign a clear owning team (`CODEOWNERS`), document a fast contribution path, enforce the "Rule of Three" before promoting feature code to `shared/`, and keep `shared/ui/` strictly props-only and domain-agnostic.

</details>

<details>
<summary>8. How do feature flags enable safer scaling across large teams?</summary>

Feature flags decouple **deployment** from **release**. Teams merge small, incremental PRs to `main` daily (trunk-based development) behind a flag, avoiding merge hell on long-lived branches and enabling instant kill-switches in production.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a CODEOWNERS File for a Layered Repo</summary>

Write `CODEOWNERS` rules assigning `/src/features/payments/` to `@org/payments`, `/src/shared/ui/` to `@org/design-system`, and `/eslint.config.js` to `@org/frontend-platform`.

**Solution:**
```text
/src/features/payments/  @org/payments
/src/shared/ui/          @org/design-system
/eslint.config.js        @org/frontend-platform
```

</details>

<details>
<summary>Exercise 2 (Easy): Draft a Minimal ADR</summary>

Write a 15-line ADR for adopting `nuqs` for URL filter state in `features/*/state/`.

**Solution:**
```markdown
# ADR 0012: Use nuqs for Shareable Filter State
Status: Accepted (2026-12-01)
Context: Filter state in Zustand was lost on page reload and couldn't be shared via URL.
Decision: Store shareable list filters in URL search params via `nuqs` inside `state/`.
Consequences:
+ Bookmarkable, shareable URLs with type-safe parsing.
- Ephemeral UI state (modal open) stays in local state or Zustand.
```

</details>

<details>
<summary>Exercise 3 (Medium): Configure a Turborepo Pipeline for Boundary Checks</summary>

Add `depcruise` and `typecheck` tasks to `turbo.json` so `lint` and `depcruise` run in parallel while `build` waits for upstream packages.

**Solution:**
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "typecheck": { "dependsOn": ["^typecheck"] },
    "lint": {},
    "depcruise": {},
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] }
  }
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Design a Feature Scaffolding Checklist</summary>

List the exact files a CLI generator (`plop` or Node script) should create when scaffolding `npx gen-feature orders`.

**Solution:**
1. `src/features/orders/domain/order.ts` + `order.test.ts`
2. `src/features/orders/api/orders-client.ts` (`OrdersApiClient`, `HttpOrdersApiClient`, `InMemoryOrdersApiClient`, `orderQueries`)
3. `src/features/orders/state/orders-filter.store.ts`
4. `src/features/orders/model/useOrdersViewModel.ts` + `OrdersPageContainer.tsx` + `useOrdersViewModel.test.tsx`
5. `src/features/orders/ui/OrdersListView.tsx` + `OrdersListView.test.tsx` + `OrdersListView.stories.tsx`
6. `src/features/orders/index.ts`

</details>

<details>
<summary>Exercise 5 (Hard): Plan a Strangler-Fig Upgrade Without Blocking Feature PRs</summary>

A legacy app has 80 components importing `axios` directly. Design a 3-phase migration to `ApiClient` interfaces without halting product work.

**Solution:**
1. **Guardrail**: Add ESLint `no-restricted-imports` for `axios` set to `error` on `src/features/**` and `warn` on `src/legacy/**`.
2. **Adapter**: Implement `Http*ApiClient` per feature as features are touched, leaving legacy screens untouched behind route boundaries.
3. **Measure & Finish**: Track remaining `axios` imports in CI weekly; once 0 remain, remove `axios` from `package.json` and flip the lint rule to global `error`.

</details>

<details>
<summary>Exercise 6 (Hard): Diagnose a Bundle Bloat Regression</summary>

A lazy route chunk (`ProjectsRoute`) jumped from 18 kB to 240 kB after a PR. Name two architectural causes and how to verify them.

**Solution:**
1. **Barrel leak**: `ProjectsRoute` imported a symbol from `@/features/admin` whose `index.ts` re-exported a heavy charting library.
2. **Broken `shared/` boundary**: `shared/ui/` imported a feature-specific module, pulling that feature into every chunk.
Verify with `npx vite build` + bundle visualizer (`rollup-plugin-visualizer`) and `npx depcruise src --config .dependency-cruiser.cjs`.

</details>

---

**Navigation:** [← Previous: Error Handling Architecture](./03-error-handling-architecture.md) | [Module Index](./README.md) | [Next: CRA to Vite Migration →](./05-cra-to-vite-migration.md)
