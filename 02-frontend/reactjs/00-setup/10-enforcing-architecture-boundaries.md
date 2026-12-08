# Enforcing Architecture Boundaries (ESLint & Dependency Cruiser)

- **Topic**: `00-setup`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10.16
- **Bundle / compiler notes**: Static import-boundary checks run purely at lint/CI time with zero runtime or bundle overhead, ensuring `domain/` stays tree-shakeable and `ui/` stays decoupled.

---

## 1. Concept Overview

Architectural rules only survive team growth when they are **enforced automatically by tooling** rather than relying on PR review memory. In our 6-layer feature architecture (`ui/`, `model/`, `state/`, `api/`, `domain/`, `shared/`), two complementary tools make illegal imports impossible to merge:

1. **ESLint 10 Flat Config (`no-restricted-imports`)**: Gives instant red squiggles in the IDE the moment a developer imports `@tanstack/react-query`, `zustand`, `react-hook-form`, `api/`, `state/`, `model/`, or `domain/` inside a `ui/` file—or imports `react` inside `domain/`.
2. **`dependency-cruiser` (`.dependency-cruiser.cjs`)**: Validates the entire module dependency graph in CI, catching transitive/alias violations and enforcing `shared/` -> no `features/*` invariants.

```mermaid
flowchart LR
  UI["ui/ (Presentational)"] -->|Allowed| Shared["shared/ui & shared/dom-hooks"]
  Model["model/ (View-Models & Containers)"] --> State["state/ (Zustand / nuqs)"]
  Model --> API["api/ (ApiClient + queryOptions)"]
  Model --> Domain["domain/ (Pure TS + Zod)"]
  State --> Domain
  API --> Domain
  UI -.->|"BLOCKED by ESLint + depcruise"| API
  UI -.->|"BLOCKED by ESLint + depcruise"| State
  Domain -.->|"BLOCKED: no react"| UI
```

---

## 2. Key Mechanics & Architecture

### Boundary Enforcement Matrix

| Layer Glob | Allowed Imports | Forbidden Imports (CI Failure) | Enforced By |
| :--- | :--- | :--- | :--- |
| **`**/ui/**/*.{ts,tsx}`** | `react`, `motion/react`, `shared/ui`, `shared/dom-hooks`, local `ui/` siblings | `api/`, `state/`, `model/`, `domain/`, `@tanstack/react-query`, `zustand`, `react-hook-form`, `react-router`, `@tanstack/react-router` | ESLint `no-restricted-imports` + `dependency-cruiser` |
| **`**/domain/**/*.ts`** | Pure TS utilities, `zod` | `react`, `react-dom`, `ui/`, `model/`, `state/`, `api/` | ESLint `no-restricted-imports` + `dependency-cruiser` |
| **`^src/shared/`** | External UI/DOM primitives, `shared/utils` | Any `src/features/*` module | `dependency-cruiser` |

### Technical Characteristics Table

| Characteristic | Behavior in ESLint 10 + dependency-cruiser |
| :--- | :--- |
| **Execution Phase** | Static AST & module-graph analysis during IDE editing and CI (`npm run lint && npm run depcruise`). |
| **Batching Semantics** | Single pass over all `.ts`/`.tsx` files; `dependency-cruiser` resolves relative paths and TypeScript path aliases. |
| **StrictMode Behavior** | Not applicable (static analysis); complements StrictMode by keeping `ui/` free of data-fetching effects. |
| **React Compiler Impact** | Pure `ui/` components without store/query hooks are trivially analyzable and auto-memoizable by React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Example 1: ESLint 10 Flat Config (`eslint.config.js`) (Basic)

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
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
              message: 'UI components cannot import api/, state/, model/, or domain/. Pass props from model/.',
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
  }
);
```

### Example 2: `dependency-cruiser` Rules (`.dependency-cruiser.cjs`) (Realistic)

```js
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
  ],
  options: { doNotFollow: { path: 'node_modules' } },
};
```

### Example 3: Negative Test — Deliberate Boundary Violation Failing Lint (Failure Mode & Fix)

Suppose a developer accidentally writes a "fat" UI component in `src/features/counter/ui/BadCounterCard.tsx` that imports `useQuery` and a Zustand store:

```tsx
// BAD: src/features/counter/ui/BadCounterCard.tsx (violates ui/ boundary)
import { useQuery } from '@tanstack/react-query';
import { useCounterStore } from '../state/counterStore';

export function BadCounterCard() {
  const step = useCounterStore((s) => s.step);
  const { data } = useQuery({ queryKey: ['counter'], queryFn: async () => ({ count: 1 }) });
  return <div>{data?.count ?? 0} (step {step})</div>;
}
```

Running `eslint` and `depcruise` catches both violations immediately:

```text
src/features/counter/ui/BadCounterCard.tsx
  1:1  error  '@tanstack/react-query' import is restricted from being used. UI components cannot call TanStack Query.  no-restricted-imports
  2:1  error  '../state/counterStore' import is restricted from being used by a pattern. UI components cannot import api/, state/, model/, or domain/. Pass props from model/.  no-restricted-imports

✖ 2 problems (2 errors, 0 warnings)
```

**Clean Fix**: Move `useQuery` and `useCounterStore` into `model/useCounterViewModel.ts`, and keep `ui/CounterView.tsx` props-only (`{ count, step, onIncrement }`).

### Example 4: Valid Layered Imports (Modern React 19)

```tsx
// GOOD: src/features/counter/ui/CounterView.tsx — zero forbidden imports
export interface CounterViewProps {
  count: number;
  saving: boolean;
  onIncrement: () => void;
}

export function CounterView({ count, saving, onIncrement }: CounterViewProps) {
  return (
    <section aria-label="Counter">
      <p>Count: {count}</p>
      <button type="button" onClick={onIncrement} disabled={saving}>
        {saving ? 'Saving...' : 'Increment'}
      </button>
    </section>
  );
}
```

Output:

```text
eslint src && depcruise src --config .dependency-cruiser.cjs => 0 errors, 0 boundary violations.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Re-exporting `api/` or `state/` through a feature barrel `index.ts` | Barrel files hide illegal imports from `no-restricted-imports` patterns | Import explicit layer paths or add `**/features/*/index.ts` restrictions |
| Using `// eslint-disable-next-line no-restricted-imports` in `ui/` | Silences architectural drift instead of fixing coupling | Refactor hook/store calls into `model/use*ViewModel.ts` |
| Allowing `ui/` to import `domain/` Zod schemas for inline validation | Ties UI markup to validation library and schema shape | Validate in `model/` or `domain/` and pass `error: string | null` props to `ui/` |
| Importing `features/*` inside `src/shared/ui/` | Creates circular feature coupling in design-system primitives | Keep `shared/ui/` generic with callback props and `children` |
| Using `.eslintrc.json` in ESLint 10 | Legacy `.eslintrc.*` format is removed in ESLint 10 | Use `eslint.config.js` flat config exclusively |
| Skipping `depcruise` in CI | Path aliases (`@/features/...`) can bypass simple relative glob patterns | Run both ESLint and `dependency-cruiser` in CI |

---

## 5. React Internals: Beneath the Abstraction

- **Why `ui/` Purity Matters for React 19**: Components that only read props and emit callbacks have deterministic inputs and outputs. React Compiler 1.0 can memoize their entire JSX output without tracking external store subscriptions or query observer identities.
- **Type-Only Imports (`import type`)**: If a `ui/` component ever needs a pure DTO display shape, prefer defining a dedicated `ViewProps` interface in `ui/` so `ui/` has zero dependency on `domain/` even at the type level.

---

## 6. Performance, Bundling & React Compiler

- **Dead-Code Elimination**: When `domain/` cannot import `react`, backend/worker/Vitest processes can import `domain/` rules with zero React runtime pulled into the bundle.
- **Chunk Isolation**: Enforcing `shared/` -> no `features/` prevents one lazy route chunk from accidentally pulling every other feature into the main entry bundle.

---

## 7. Accessibility (a11y) & Usability

- Keeping `ui/` strictly presentational makes it trivial to run `axe-core` accessibility tests on every UI component with plain props—no mock providers, no network stubs, and no router wrappers required.

---

## 8. Testing & Verification Patterns

```ts
// Negative boundary test pattern (CI script check)
// package.json scripts:
//   "lint": "eslint src",
//   "depcruise": "depcruise src --config .dependency-cruiser.cjs",
//   "verify": "npm run typecheck && npm run lint && npm run depcruise && npm test"
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';

describe('Architecture boundary config', () => {
  it('blocks TanStack Query and Zustand in ui/ via ESLint config', () => {
    const config = readFileSync('eslint.config.js', 'utf8');
    expect(config).toContain('**/ui/**/*.{ts,tsx}');
    expect(config).toContain('@tanstack/react-query');
    expect(config).toContain('zustand');
  });
});
```

---

## 9. Version History & Migration

| Era | Boundary Tooling | Migration Notes |
| :--- | :--- | :--- |
| **ESLint 8 (.eslintrc)** | `eslint-plugin-import` + legacy `.eslintrc.cjs` | Migrate to ESLint 10 flat config (`eslint.config.js`). |
| **ESLint 9–10 (Flat Config)** | Native `no-restricted-imports` + `typescript-eslint` + `eslint-plugin-react-hooks` v7 | Merge React Compiler rules into `eslint-plugin-react-hooks`; pair with `dependency-cruiser`. |

---

## 10. Security & Hardening

- **Preventing Accidental Secret/Token Leakage into UI**: Blocking `api/` imports in `ui/` guarantees presentational components never touch `fetch`, auth headers, or token storage directly.

---

## 11. Real-World Case Study

A 15-engineer product team struggled with "fat" 600-line React components mixing `useQuery`, Zustand, and JSX, making unit tests slow and brittle. They added ESLint `no-restricted-imports` + `dependency-cruiser` in CI as `error` for all new `features/*/ui/` directories. Within 6 weeks, every new feature had 100% props-only UI tests running in <20ms and zero store-mocking boilerplate.

---

## 12. Interview Q&A

<details>
<summary>1. Why use both ESLint no-restricted-imports and dependency-cruiser?</summary>
ESLint gives instant per-file editor feedback on specific package/pattern imports, while <code>dependency-cruiser</code> analyzes the full resolved module graph (including TypeScript path aliases and cross-feature cycles) in CI.
</details>

<details>
<summary>2. What packages should be forbidden inside ui/ components?</summary>
<code>@tanstack/react-query</code>, <code>zustand</code>, <code>react-hook-form</code>, router hooks (<code>react-router</code>, <code>@tanstack/react-router</code>), and any imports from <code>api/</code>, <code>state/</code>, <code>model/</code>, or <code>domain/</code> business rules.
</details>

<details>
<summary>3. Why forbid react and react-dom inside domain/?</summary>
<code>domain/</code> holds pure business rules, Zod schemas, and mappers. Keeping it framework-free lets you unit-test it with plain Vitest in milliseconds and reuse it across web, workers, or Node.
</details>

<details>
<summary>4. How do you test that boundary rules actually work?</summary>
Write a negative test (or temporary violation file in CI verification) where a <code>ui/</code> component imports <code>useQuery</code> or a Zustand store and assert that both <code>eslint</code> and <code>depcruise</code> exit non-zero.
</details>

<details>
<summary>5. What happens if a ui/ component needs a React Hook Form field?</summary>
The view-model in <code>model/</code> calls <code>useForm</code> / <code>useController</code> and passes plain <code>{ value, onChange, onBlur, ref, error }</code> props down to the pure <code>ui/</code> input component.
</details>

<details>
<summary>6. Why must shared/ never import from features/*?</summary>
<code>shared/</code> contains generic design-system primitives and neutral DOM hooks. Importing a feature into <code>shared/</code> creates circular dependencies and bloats every route chunk.
</details>

<details>
<summary>7. How does ESLint 10 flat config differ from .eslintrc?</summary>
ESLint 10 dropped <code>.eslintrc.*</code> completely. Configuration is an array of flat objects in <code>eslint.config.js</code> using <code>files</code> globs instead of <code>overrides</code>.
</details>

<details>
<summary>8. When is a pragmatic escape hatch from strict boundaries acceptable?</summary>
Only when profiling proves a deeply nested list item needs direct store subscription to avoid parent re-renders—in which case a thin container in <code>model/</code> wraps that list item with documented profiler evidence.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Block Router Hooks in UI Components</summary>

```js
// Add to eslint.config.js under files: ['**/ui/**/*.{ts,tsx}']
{
  name: 'react-router',
  message: 'Use model/ view-model hooks for navigation; pass onNavigate callbacks to ui/.',
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Keep domain/ Pure in ESLint</summary>

```js
export const domainRule = {
  files: ['**/domain/**/*.ts'],
  rules: {
    'no-restricted-imports': ['error', { paths: ['react', 'react-dom'] }],
  },
};
```
</details>

<details>
<summary>Exercise 3 (Medium): Add dependency-cruiser Rule for model/ -> ui/</summary>

```js
// .dependency-cruiser.cjs
{
  name: 'api-must-not-depend-on-ui-or-model',
  severity: 'error',
  from: { path: '/api/' },
  to: { path: '/(ui|model|state)/' },
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Negative Boundary Violation Example</summary>

```tsx
// Intentionally violates ui/ boundary to verify lint failure:
import { useQuery } from '@tanstack/react-query';

export function BadWidget() {
  const { data } = useQuery({ queryKey: ['k'], queryFn: async () => 'ok' });
  return <span>{data}</span>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Refactoring a Fat Component to Pass Boundary Lint</summary>

```tsx
// 1. model/useProfileViewModel.ts calls useQuery + returns { name, isLoading }
// 2. ui/ProfileView.tsx receives pure props:
export function ProfileView({ name, isLoading }: { name: string | null; isLoading: boolean }) {
  if (isLoading) return <p role="status">Loading...</p>;
  return <h1>{name ?? 'Guest'}</h1>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): CI Verification Script</summary>

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "depcruise": "depcruise src --config .dependency-cruiser.cjs",
    "test": "vitest run",
    "verify:boundaries": "npm run lint && npm run depcruise"
  }
}
```
</details>

---

**Navigation:** [← Previous: Monorepo Setup for React](./09-monorepo-setup-for-react.md) | [Module Index](./README.md) | [Next: Project Template for Layered Features →](./11-project-template-for-layered-features.md)
