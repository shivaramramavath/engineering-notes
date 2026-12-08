# Monorepo Setup for React Applications

- **Topic**: `00-setup`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, pnpm + Turborepo 2
- **Bundle / compiler notes**: Vite 8 resolves internal workspace TypeScript/TSX sources directly via `exports` + `tsconfigPaths`, giving instant cross-package HMR while preserving a single React runtime instance.

---

## 1. Concept Overview

A **monorepo** houses multiple React apps and shared internal packages in one version-controlled repository. For React teams, **pnpm Workspaces** (content-addressable deduplication + `workspace:*` linking) paired with **Turborepo 2** (task DAG orchestration + local/remote caching) solves three scaling problems:
1. **Shared Design Systems**: `@acme/ui` is consumed by `@acme/web` and `@acme/admin` without publishing to npm on every change.
2. **Consistent Tooling**: One root ESLint 10 flat config and shared `tsconfig.base.json` keep TypeScript 7.0 strictness uniform.
3. **Atomic Cross-Package Changes**: Updating a domain schema or UI primitive and all its consumers happens in a single tested PR.

```mermaid
flowchart TB
  Web["apps/web (Vite 8 + React 19.3)"] --> UI["packages/ui (shared/ui only)"]
  Admin["apps/admin (Vite 8 + React 19.3)"] --> UI
  Web --> Domain["packages/domain (pure TS + Zod)"]
  Admin --> Domain
  UI -.->|peerDependency| React["Single react@19.3 instance"]
```

In our layered architecture, monorepo packages mirror the same dependency rules: `packages/ui` contains only presentational `shared/ui` primitives (no `api/`, `state/`, or `domain/` business rules), and `packages/domain` remains pure framework-free TypeScript.

---

## 2. Key Mechanics & Architecture

### Workspace Linking & Single React Instance Invariant
- **`workspace:*`**: Tells pnpm to symlink the local workspace package directly instead of fetching from npm.
- **Peer Dependencies**: Shared React packages (`packages/ui`) MUST declare `react` and `react-dom` under `peerDependencies` (never `dependencies`) so only one copy of React's internal hook dispatcher (`ReactCurrentDispatcher`) exists at runtime.

### Technical Characteristics Table

| Characteristic | Behavior in pnpm + Turborepo + Vite 8 |
| :--- | :--- |
| **Execution Phase** | Turborepo resolves the package task DAG (`^build`) before invoking Vite 8 / `tsc` / Vitest per workspace. |
| **Batching Semantics** | Turborepo runs independent package tasks in parallel across CPU cores and replays cached outputs on unchanged inputs. |
| **StrictMode Behavior** | Apps wrap root mounts in `<StrictMode>`; shared UI packages inherit dev checks automatically. |
| **React Compiler Impact** | Each Vite 8 app compiles imported TSX from `packages/ui` through its React Compiler pipeline. |

---

## 3. Real-World Code Examples

### Example 1: Workspace & Turborepo Configs (Basic)

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "typecheck": { "dependsOn": ["^build"], "outputs": [] },
    "lint": { "outputs": [] },
    "test": { "dependsOn": ["^build"], "outputs": ["coverage/**"] },
    "dev": { "cache": false, "persistent": true }
  }
}
```

Output:

```text
turbo run typecheck lint test executes across all workspaces in topological order with output caching.
```

### Example 2: Shared UI Package Manifest (`packages/ui/package.json`) (Realistic)

```json
{
  "name": "@acme/ui",
  "version": "0.0.1",
  "private": true,
  "type": "module",
  "exports": {
    "./button": "./src/Button.tsx"
  },
  "peerDependencies": {
    "react": "^19.3.0",
    "react-dom": "^19.3.0"
  },
  "devDependencies": {
    "@types/react": "^19.3.0",
    "typescript": "^7.0.0"
  }
}
```

Output:

```text
Vite 8 imports @acme/ui/button directly from ./src/Button.tsx with instant HMR and a single React instance.
```

### Example 3: Shared Presentational Component (`packages/ui/src/Button.tsx`)

```tsx
// packages/ui/src/Button.tsx (UI layer only — props in, events out)
import type { ButtonHTMLAttributes, Ref } from 'react';

export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  ref?: Ref<HTMLButtonElement>;
  variant?: 'primary' | 'secondary';
}

export function Button({ ref, variant = 'primary', className = '', children, ...rest }: ButtonProps) {
  const styles = variant === 'primary' ? 'bg-blue-600 text-white' : 'bg-slate-200 text-slate-900';
  return (
    <button ref={ref} className={`rounded px-4 py-2 ${styles} ${className}`} {...rest}>
      {children}
    </button>
  );
}
```

Output:

```text
Button accepts React 19 ref prop and has zero imports from api/, state/, or domain/.
```

### Example 4: Failure Mode & Fix — Dual React Instance ("Invalid Hook Call")

```json
// BAD: packages/ui/package.json pins react in dependencies
// "dependencies": { "react": "19.2.0" }  <-- Causes dual React instances!

// GOOD: Always use peerDependencies in shared React packages
{
  "peerDependencies": {
    "react": "^19.3.0",
    "react-dom": "^19.3.0"
  }
}
```

Output:

```text
Eliminates "Error: Invalid hook call" caused by mismatched ReactCurrentDispatcher singletons.
```

### Example 5: Shared TypeScript 7.0 Base Config (`packages/tsconfig/base.json`)

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true
  }
}
```

Output:

```text
All apps and packages inherit strict TypeScript 7.0 defaults with zero config drift.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Putting `react` in `dependencies` of `packages/ui` | Installs two React copies, breaking hooks with "Invalid hook call" | Declare `react` and `react-dom` in `peerDependencies` |
| Letting `packages/ui` import `packages/domain` or `api/` | Couples design system primitives to app business logic | Keep `packages/ui` pure (`ui/` -> `shared` only) |
| Circular package imports (`@acme/a` <-> `@acme/b`) | Turborepo task DAG fails with circular dependency error | Extract shared types/contracts into `@acme/domain` |
| Omitting `"type": "module"` in workspace `package.json` | ESM bundlers and Node 22+ misinterpret `.js` exports as CommonJS | Set `"type": "module"` on every workspace package |
| Pre-building internal packages before every `dev` edit | Adds slow watch-compile lag to HMR | Export `./src/*.tsx` directly for Vite 8 internal packages |
| Missing `"private": true` on internal packages | Risks accidental publish of proprietary code to public npm | Set `"private": true` on all internal workspace manifests |

---

## 5. React Internals: Beneath the Abstraction

### Why Dual React Instances Break Hooks
React's `useState` and `useEffect` read a module-level singleton (`ReactSharedInternals.H` / `ReactCurrentDispatcher`) populated by `react-dom` during render. If `apps/web` renders with `node_modules/react` #1 while `packages/ui` imports `node_modules/react` #2, the dispatcher in copy #2 remains `null`, throwing `Cannot read properties of null (reading 'useState')` / `Invalid hook call`.

---

## 6. Performance, Bundling & React Compiler

- **Remote Caching**: Turborepo remote cache shares build/test/lint outputs across CI and developer machines, cutting PR verification from minutes to seconds.
- **Direct Source Exports**: Vite 8 compiles workspace TSX source on demand without a separate `tsc`/Rollup build step during local dev.

---

## 7. Accessibility (a11y) & Usability

- Centralizing interactive primitives (`Button`, `Dialog`, `TextField`) in `packages/ui` ensures WCAG 2.2 keyboard navigation, focus rings, and ARIA attributes are fixed once and inherited by every app.

---

## 8. Testing & Verification Patterns

```tsx
// packages/ui/src/Button.test.tsx (props-only UI test, zero providers)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { Button } from './Button';

describe('@acme/ui Button', () => {
  it('invokes onClick when clicked', async () => {
    const user = userEvent.setup();
    const onClick = vi.fn();
    render(<Button onClick={onClick}>Save</Button>);

    await user.click(screen.getByRole('button', { name: 'Save' }));
    expect(onClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration

| Era | Monorepo Stack | Migration Notes |
| :--- | :--- | :--- |
| **2017–2020** | Lerna + Yarn v1 | Slow hoisting, no task output caching. |
| **2021–2024** | pnpm Workspaces + Turborepo 1 | Content-addressable store + local/remote task cache. |
| **2025–2026+** | **pnpm + Turborepo 2 + Vite 8 + TS 7.0** | Direct TSX exports, `tsgo` speedups, React 19.3 single-instance enforcement. |

---

## 10. Security & Hardening

- **Private Package Protection**: Keep `"private": true` on all internal packages and configure `.npmrc` with `save-workspace-protocol=rolling` so internal names are never resolved from public npm (preventing dependency confusion attacks).

---

## 11. Real-World Case Study

A SaaS org consolidated 3 separate React repos (customer app, admin portal, docs) into a pnpm + Turborepo 2 monorepo with `packages/ui` and `packages/domain`. Shared `Button` and Zod validation updates dropped from 3 PRs + npm releases to 1 atomic PR, while pnpm's store cut CI `node_modules` disk usage by 75%.

---

## 12. Interview Q&A

<details>
<summary>1. What causes "Invalid hook call" in a React monorepo?</summary>
Multiple physical copies of <code>react</code> in <code>node_modules</code>. Declare <code>react</code> and <code>react-dom</code> as <code>peerDependencies</code> in shared packages so every package resolves to the app's single React instance.
</details>

<details>
<summary>2. How does pnpm store dependencies differently from npm?</summary>
pnpm stores one copy of every package version in a global content-addressable store and hard-links it into each workspace's <code>node_modules</code>, avoiding duplicate disk usage and phantom dependencies.
</details>

<details>
<summary>3. What does "dependsOn": ["^build"] mean in turbo.json?</summary>
The caret <code>^</code> tells Turborepo to run <code>build</code> on all upstream workspace dependencies before building the current package.
</details>

<details>
<summary>4. What is the workspace:* protocol?</summary>
It instructs pnpm to resolve the dependency strictly from the local monorepo workspace rather than fetching a version from the npm registry.
</details>

<details>
<summary>5. Why export raw ./src/*.tsx from internal UI packages in Vite 8?</summary>
Vite 8 compiles TSX on demand, so consuming apps get instant HMR across package boundaries without running a background build watcher for <code>packages/ui</code>.
</details>

<details>
<summary>6. How do you prevent circular dependencies between workspace packages?</summary>
Enforce a strict DAG: apps import feature/UI/domain packages; UI packages only import shared utilities; domain packages import nothing from React or UI.
</details>

<details>
<summary>7. What is Turborepo Remote Caching?</summary>
A shared artifact cache where CI and developers reuse build, lint, and test outputs by content hash instead of recomputing unchanged packages.
</details>

<details>
<summary>8. Why mark internal workspace packages "private": true?</summary>
It prevents accidental <code>npm publish</code> of proprietary source code and pairs with pnpm workspace resolution to block dependency confusion.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): pnpm Workspace Manifest</summary>

```yaml
packages:
  - "apps/*"
  - "packages/*"
```
</details>

<details>
<summary>Exercise 2 (Easy): Monorepo .gitignore</summary>

```text
node_modules/
.turbo/
dist/
coverage/
.env.local
```
</details>

<details>
<summary>Exercise 3 (Medium): Internal UI Package Manifest</summary>

```json
{
  "name": "@acme/ui",
  "private": true,
  "type": "module",
  "exports": { ".": "./src/index.ts" },
  "peerDependencies": { "react": "^19.3.0", "react-dom": "^19.3.0" }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Turborepo Pipeline Config</summary>

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "test": { "dependsOn": ["^build"], "outputs": [] },
    "dev": { "cache": false, "persistent": true }
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): TypeScript Project References</summary>

```json
{
  "extends": "../../packages/tsconfig/base.json",
  "compilerOptions": { "composite": true },
  "include": ["src"],
  "references": [{ "path": "../../packages/ui" }, { "path": "../../packages/domain" }]
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Root Package Orchestration Scripts</summary>

```json
{
  "name": "acme-monorepo",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "typecheck": "turbo run typecheck",
    "lint": "turbo run lint",
    "test": "turbo run test"
  }
}
```
</details>

---

**Navigation:** [← Previous: StrictMode and Development Behaviours](./08-strict-mode-and-dev-behaviours.md) | [Module Index](./README.md) | [Next: Enforcing Architecture Boundaries →](./10-enforcing-architecture-boundaries.md)
