# Enforcing Boundaries with ESLint & Dependency Cruiser

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, ESLint 10.16, `dependency-cruiser` 18.9, Vitest 5.1
- **Bundle / compiler notes**: Boundary enforcement runs statically at lint/CI time with zero runtime bundle overhead; preventing `ui/` from importing data/store libraries keeps Storybook and Vite lazy chunks lean.

---

## 1. Concept Overview

An architecture documented only in a wiki or enforced only by PR review comments decays within months. Under deadline pressure, someone imports `useQuery` or a Zustand store inside a `ui/` component, and within a year your "layered" codebase is a tangled monolith again.

**Automated boundary enforcement** turns architectural rules into fast, objective build failures using two complementary tools:
1. **ESLint 10 (`no-restricted-imports`)**: Instant red squiggles in the editor (per-file import rules).
2. **`dependency-cruiser` 18.9 (`.dependency-cruiser.cjs`)**: Whole-graph static analysis in CI (transitive cycles, cross-feature internals, `shared/` → `features/` leaks, and `ui/` → `model|state|api|domain` violations).

```mermaid
flowchart LR
    Code["Developer edits ui/BadProjectCard.tsx"]
    ESLint["ESLint 10 (no-restricted-imports)"]
    DepCruise["dependency-cruiser 18.9 (Graph Rules)"]
    Pass["0 errors -> Clean Layered PR"]
    Fail["Exit Code 1 -> Merge Blocked"]

    Code --> ESLint
    Code --> DepCruise
    ESLint -->|Violates ui/ or domain/ rule| Fail
    DepCruise -->|Violates graph or cycle rule| Fail
    ESLint -->|Clean| Pass
    DepCruise -->|Clean| Pass
```

---

## 2. Key Mechanics & Architecture

### ESLint vs. `dependency-cruiser`: Complementary Strengths

| Capability | ESLint 10 (`no-restricted-imports`) | `dependency-cruiser` 18.9 |
| :--- | :--- | :--- |
| **Feedback Speed** | Real-time in IDE (<100ms per file) | CI / pre-push graph check (~1–2s) |
| **Package Bans** | Excellent (`@tanstack/react-query`, `zustand`, `react-hook-form`, `react-router`) | Supported (`to.path: ^node_modules/...`) |
| **Cross-Layer Rules** | Glob patterns (`**/api/**`, `**/state/**`) | Regex path matching + transitive reachability |
| **Circular Dependencies** | Limited | Native `circular: true` detection across the entire graph |
| **Visual Graphs** | No | Generates SVG/DOT/Mermaid dependency graphs |

### Technical Characteristics Table

| Characteristic | Behavior in ESLint 10.16 + `dependency-cruiser` 18.9 |
| :--- | :--- |
| **Execution Phase** | Static AST / module-resolution analysis before bundling or test execution. |
| **Batching Semantics** | N/A (build/lint-time tooling; zero runtime execution). |
| **StrictMode Behavior** | N/A (runs independently of React runtime). |
| **React Compiler Impact** | Works alongside `eslint-plugin-react-hooks` v7 (which includes React Compiler diagnostics in ESLint 10 flat config). |

---

## 3. Real-World Code Examples

### 3.1 Basic: ESLint 10 Flat Config (`eslint.config.js`)

ESLint 10 dropped legacy `.eslintrc.*` files in favor of `eslint.config.js`:

```js
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  { ignores: ['dist', 'node_modules'] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ['**/*.{ts,tsx}'],
    plugins: { 'react-hooks': reactHooks },
    rules: { ...reactHooks.configs.recommended.rules },
  },
  // 1. UI components MUST NOT import data, stores, forms, routers, or business rules
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
              message:
                'UI components cannot import api/, state/, model/, or domain/ business rules. Pass props from a view-model hook in model/.',
            },
          ],
          paths: [
            { name: '@tanstack/react-query', message: 'UI components cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI components cannot read or write Zustand stores.' },
            { name: 'react-hook-form', message: 'UI components cannot call React Hook Form hooks.' },
            { name: 'react-router', message: 'UI components cannot call router hooks.' },
            { name: '@tanstack/react-router', message: 'UI components cannot call router hooks.' },
          ],
        },
      ],
    },
  },
  // 2. domain/ must remain pure, framework-free TypeScript
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [
            { name: 'react', message: 'domain/ must be pure framework-free TypeScript.' },
            { name: 'react-dom', message: 'domain/ must be pure framework-free TypeScript.' },
          ],
        },
      ],
    },
  },
);
```

### 3.2 Realistic: `.dependency-cruiser.cjs`

```js
// .dependency-cruiser.cjs
/** @type {import('dependency-cruiser').IConfiguration} */
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-depend-on-logic-or-data',
      severity: 'error',
      from: { path: '/ui/' },
      to: { path: '/(model|state|api|domain)/' },
    },
    {
      name: 'domain-must-be-framework-free',
      severity: 'error',
      from: { path: '/domain/' },
      to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' },
    },
    {
      name: 'shared-must-not-depend-on-features',
      severity: 'error',
      from: { path: '^src/shared/' },
      to: { path: '^src/features/' },
    },
    {
      name: 'no-circular-dependencies',
      severity: 'error',
      from: {},
      to: { circular: true },
    },
  ],
  options: {
    doNotFollow: { path: 'node_modules' },
  },
};
```

### 3.3 Edge Case: Negative Test — Deliberate Boundary Violation Caught!

To prove our guardrails actually work, create a deliberate violation in `ui/BadProjectCard.tsx`:

```tsx
// src/features/arch-projects/ui/BadProjectCard.tsx (DELIBERATE VIOLATION)
import { useQuery } from '@tanstack/react-query';
import { createProjectQueries, HttpProjectsApiClient } from '../api/projects-client';

const client = new HttpProjectsApiClient('/api');

export function BadProjectCard() {
  const { data } = useQuery(createProjectQueries(client).list());
  return <div>{data?.length ?? 0}</div>;
}
```

Running ESLint and `dependency-cruiser` in `E:\Learning\rr-scratch-workspace` produces:

```text
Output (real observed ESLint + dependency-cruiser failure):
E:\Learning\rr-scratch-workspace\src\features\arch-projects\ui\BadProjectCard.tsx
  1:1  error  '@tanstack/react-query' import is restricted from being used. UI components cannot call TanStack Query                                                                                                no-restricted-imports
  2:1  error  '../api/projects-client' import is restricted from being used by a pattern. UI components cannot import api/, state/, model/, or domain/ business rules. Pass props from a view-model hook in model/  no-restricted-imports

✖ 2 problems (2 errors, 0 warnings)
EXIT_ESLINT=1

  error ui-must-not-depend-on-logic-or-data: src/features/arch-projects/ui/BadProjectCard.tsx → src/features/arch-projects/api/projects-client.ts

x 1 dependency violations (1 errors, 0 warnings). 14 modules, 20 dependencies cruised.
EXIT_DEPCRUISE=1
```

### 3.4 Failure Mode & Fix: Allowing Type-Only Imports vs. Runtime Imports

**Failure Mode:** A `ui/` component only needs a TypeScript `interface` (`ProjectRowItem`), or ESLint blocks an `import type` statement if you didn't separate view types into `ui/`.

**Fix:** Define `ui/` prop interfaces (`ProjectRowItem`, `ProjectListViewProps`) directly inside `ui/`, and map domain entities into those view shapes inside `model/use*ViewModel.ts`. That way `ui/` has zero imports from `domain/`—not even type-only imports.

### 3.5 Modern CI Pipeline Integration

```json
// package.json
{
  "scripts": {
    "lint": "eslint src",
    "depcruise": "depcruise src --config .dependency-cruiser.cjs",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  }
}
```

```text
Output (clean layered arch-projects feature):
✔ no dependency violations found (13 modules, 18 dependencies cruised)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `.eslintrc.json` with ESLint 10 | ESLint 10 removed legacy `.eslintrc.*` support | Use `eslint.config.js` flat config |
| Silencing `no-restricted-imports` with `eslint-disable-next-line` everywhere | Defeats architectural boundaries | Fix the import by moving orchestration to `model/` |
| Never running a negative test on boundary rules | Broken globs silently pass 0 violations | Test one deliberate violation when setting up rules |
| Forgetting `shared/` → `features/` rule | `shared/` slowly couples to `features/auth` | Add `shared-must-not-depend-on-features` in `.dependency-cruiser.cjs` |
| Enabling `error` globally on day one of a legacy migration | Blocks all PRs immediately | Use `warn` on `src/legacy/**` and `error` on `src/features/**` |
| Relying on `no-restricted-imports` alone without cycle checks | ESLint doesn't catch multi-hop `A → B → C → A` cycles | Pair ESLint with `dependency-cruiser` `circular: true` |

---

## 5. React Internals: Beneath the Abstraction

1. **ESLint AST Traversal**: ESLint parses each `.ts`/`.tsx` file into an ESTree AST and inspects `ImportDeclaration` nodes against `patterns` and `paths`—catching violations in milliseconds without resolving `node_modules`.
2. **Dependency Cruiser Resolution**: `dependency-cruiser` resolves TypeScript paths (`tsconfig.json`), ESM/CJS edges, and dynamic `import()` calls across the entire project graph, enabling transitive and circular dependency checks that single-file linters cannot see.

---

## 6. Performance, Bundling & React Compiler

- **Faster CI**: Running `eslint src` and `depcruise src` in parallel takes ~1–3 seconds and catches architectural regressions before expensive Playwright E2E suites run.
- **Cleaner Code Splitting**: Preventing `shared/` → `features/` and cross-feature internal imports guarantees Vite 8.4's Rolldown chunker can split routes cleanly.

---

## 7. Accessibility (a11y) & Usability

- **Consistent Accessible Primitives**: When `eslint` and `depcruise` keep `ui/` strictly presentational and `shared/` feature-agnostic, teams naturally compose accessible primitives from `shared/ui/` (e.g., `Dialog`, `Button`, `ErrorStateView`) instead of duplicating raw `<div onClick>` elements inside feature containers.

---

## 8. Testing & Verification Patterns

Always verify boundary rules with both positive and negative checks:
1. **Positive Check**: `npx eslint src && npx depcruise src --config .dependency-cruiser.cjs` exits `0` on valid layered features.
2. **Negative Check**: Temporarily introduce a forbidden import (or run a dedicated fixture test in CI) and assert both `eslint` and `depcruise` exit non-zero (`1`).

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Tooling Era | Config Format | Key Notes |
| :--- | :--- | :--- |
| **ESLint 8** | `.eslintrc.cjs` | Legacy config format; required `eslint-plugin-react-compiler` separately |
| **ESLint 9** | `eslint.config.js` introduced | Flat config default; `.eslintrc` deprecated |
| **ESLint 10.16 + `depcruise` 18.9 (2026)** | Flat config only (`eslint.config.js`) + `eslint-plugin-react-hooks` v7 | Compiler rules merged into `react-hooks`; pair with `dependency-cruiser` 18.9 |

---

## 10. Security & Hardening

- **Preventing Accidental Client Leaks**: Add `no-restricted-imports` rules banning server-only packages (`fs`, `node:crypto`, database clients) or secret config files from `src/features/**/ui/**` and client entry points.
- **Strict TypeScript + Lint Gates**: Require `tsc --noEmit`, `eslint`, and `depcruise` as required status checks in GitHub branch protection.

---

## 11. Real-World Case Study

**Scenario:** A 25-developer SaaS team adopted the 6-layer architecture on paper, but within two months 19 `ui/` components had quietly imported `useQuery` and Zustand stores.

1. **Added `eslint.config.js` rules** banning `@tanstack/react-query`, `zustand`, `react-hook-form`, and `**/api/**` inside `**/ui/**`.
2. **Added `.dependency-cruiser.cjs`** blocking `ui → model|state|api|domain`, `domain → react`, and circular dependencies.
3. **Outcome**: Zero new boundary violations merged after CI enforcement went live, and refactoring the 19 legacy files became measurable and finite.

---

## 12. Interview Q&A

<details>
<summary>1. Why use both ESLint no-restricted-imports and dependency-cruiser instead of just one?</summary>

ESLint gives instant per-file IDE feedback and easily bans specific npm packages (`zustand`, `@tanstack/react-query`) inside `ui/`. `dependency-cruiser` builds the full module graph, catching circular dependencies (`A → B → C → A`), `shared/` → `features/` leaks, and cross-feature internal imports.

</details>

<details>
<summary>2. What changed in ESLint 10 regarding configuration files?</summary>

ESLint 10 removed `.eslintrc.*` completely; only flat config (`eslint.config.js` / `eslint.config.mjs`) is supported.

</details>

<details>
<summary>3. Why should ui/ components be blocked from importing react-router or @tanstack/react-router?</summary>

Router hooks (`useNavigate`, `useParams`) couple a presentational component to a specific routing library and require `<MemoryRouter>` wrappers in every unit test and Storybook story. Keep navigation callbacks (`onSelectProject`) as plain props passed from `model/`.

</details>

<details>
<summary>4. How do you test that your ESLint and dependency-cruiser rules actually work?</summary>

Run a **negative test**: create a temporary `ui/BadCard.tsx` importing `useQuery` or `../api/*`, verify both `eslint` and `depcruise` exit with code `1` and report the expected error messages, then remove the file (or keep an isolated fixture checked by a test script).

</details>

<details>
<summary>5. How do you roll out strict boundary rules on an existing messy codebase?</summary>

Configure the rules at `'error'` for newly created `src/features/**` directories and `'warn'` (or an ignore list) for `src/legacy/**`. Track the warning count in CI and burn it down incrementally.

</details>

<details>
<summary>6. Why must domain/ be blocked from importing react and react-dom?</summary>

`domain/` holds pure business rules, Zod schemas, and mappers. Keeping it framework-free guarantees it runs in milliseconds in Vitest without jsdom, works in Node/Web Workers, and survives React major upgrades untouched.

</details>

<details>
<summary>7. How can you prevent features from importing another feature's internal files?</summary>

Add a `dependency-cruiser` rule (or ESLint pattern) forbidding imports matching `^src/features/([^/]+)/(?!index\.ts)` from outside that same feature, forcing cross-feature imports through `index.ts` or route composition.

</details>

<details>
<summary>8. What is the difference between ESLint patterns and paths in no-restricted-imports?</summary>

`paths` matches exact module specifiers (like `'zustand'` or `'react-hook-form'`). `patterns` uses glob/regex matching (like `'**/api/**'` or `'@/features/*/*'`) to block entire directories or subpaths.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Ban Zustand in ui/ via ESLint Flat Config</summary>

Write an ESLint 10 flat config block that errors whenever any file in `**/ui/**/*.{ts,tsx}` imports `zustand`.

**Solution:**
```js
{
  files: ['**/ui/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        paths: [
          { name: 'zustand', message: 'UI components cannot import Zustand stores.' },
        ],
      },
    ],
  },
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a dependency-cruiser Rule for shared/</summary>

Write a `.dependency-cruiser.cjs` rule forbidding `src/shared/` from importing anything inside `src/features/`.

**Solution:**
```js
{
  name: 'shared-must-not-depend-on-features',
  severity: 'error',
  from: { path: '^src/shared/' },
  to: { path: '^src/features/' },
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Block Cross-Feature Internal Imports</summary>

Write an ESLint `no-restricted-imports` pattern that blocks `@/features/<name>/<anything>` so callers must import from `@/features/<name>` (`index.ts`).

**Solution:**
```js
{
  files: ['src/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [
          {
            group: ['@/features/*/*'],
            message: 'Import features through their public API (@/features/<name>), not internals.',
          },
        ],
      },
    ],
  },
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Detect Circular Dependencies with dependency-cruiser</summary>

Add a rule in `.dependency-cruiser.cjs` that fails CI on any circular dependency in `src/`.

**Solution:**
```js
{
  name: 'no-circular-dependencies',
  severity: 'error',
  from: { path: '^src/' },
  to: { circular: true },
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Vitest Negative Test for Boundary Rules</summary>

Write a Vitest test (or Node script) that runs `eslint` on a temporary violating snippet via `ESLint` Node API and asserts `errorCount > 0`.

**Solution:**
```ts
import { ESLint } from 'eslint';
import { expect, it } from 'vitest';

it('flags TanStack Query import inside ui/ files', async () => {
  const eslint = new ESLint();
  const results = await eslint.lintText(
    `import { useQuery } from '@tanstack/react-query'; export const X = () => null;`,
    { filePath: 'src/features/demo/ui/BadCard.tsx' },
  );
  expect(results[0].errorCount).toBeGreaterThan(0);
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Generate a Visual Dependency Graph in CI</summary>

Write the `dependency-cruiser` CLI command to output an SVG dependency graph of `src/features/` for architecture reviews.

**Solution:**
```bash
npx depcruise src/features --config .dependency-cruiser.cjs --output-type dot | dot -T svg > docs/arch-graph.svg
```

</details>

---

**Navigation:** [← Previous: CRA to Vite Migration](./05-cra-to-vite-migration.md) | [Module Index](./README.md) | [Next: Storybook for UI-Only Components →](./07-storybook-for-ui-only-components.md)
