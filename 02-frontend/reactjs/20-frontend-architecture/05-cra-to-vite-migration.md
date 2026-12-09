# Migrating from Create React App (CRA) to Vite 8 & React 19

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 uses **Rolldown** (Rust-powered unified bundler) for both dev pre-bundling and production builds, replacing legacy Webpack 4/5 (`react-scripts`) and eliminating 1,200+ transitive dependencies.

---

## 1. Concept Overview

**Create React App (CRA)** was formally deprecated by the React team in 2023. Its underlying `react-scripts` package relies on legacy Webpack configurations that struggle with React 19, modern CSS (`@tailwindcss/vite` v4), and ESM-first libraries—resulting in 60-second cold starts and sluggish HMR.

**Vite 8.4 + Vitest 5.1 + React 19.3** is the modern industry standard:
- **Instant Dev Server**: Native browser ES Modules (ESM) serve only the modules required for the active route.
- **Unified Config**: `vite.config.ts` powers dev, production builds (Rolldown), and Vitest 5.1 unit/component tests without duplicate Babel/Jest configs.
- **Architectural Alignment**: Migrating to Vite is the ideal moment to introduce ESLint 10 flat config and the 6-layer feature structure (`ui/`, `model/`, `state/`, `api/`, `domain/`, `shared/`).

```mermaid
flowchart LR
    subgraph Legacy["Legacy CRA (react-scripts)"]
        C1["public/index.html (%PUBLIC_URL%)"]
        C2["process.env.REACT_APP_*"]
        C3["Webpack + Babel + Jest"]
    end
    subgraph Modern["Modern Vite 8.4 + React 19.3"]
        V1["./index.html + <script type='module'>"]
        V2["import.meta.env.VITE_*"]
        V3["Vite 8.4 (Rolldown) + Vitest 5.1"]
    end
    Legacy --> Modern
```

---

## 2. Key Mechanics & Architecture

### CRA vs. Vite 8.4 Mapping

| Concern | Legacy CRA (`react-scripts`) | Modern Vite 8.4 + React 19.3 |
| :--- | :--- | :--- |
| **HTML Entry** | `public/index.html` (`%PUBLIC_URL%`) | Root `./index.html` with `<script type="module" src="/src/main.tsx">` |
| **Env Variables** | `process.env.REACT_APP_*` | `import.meta.env.VITE_*` (validated via Zod in `shared/config/env.ts`) |
| **JSX Transform** | Babel + `react-scripts` | `@vitejs/plugin-react` (with optional `babel-plugin-react-compiler`) |
| **SVG Components** | Built-in `ReactComponent` | `vite-plugin-svgr` |
| **Test Runner** | Jest + `setupTests.js` | Vitest 5.1 + `@testing-library/react` v16 |
| **Linter** | `eslint-config-react-app` (`.eslintrc`) | ESLint 10 flat config (`eslint.config.js`) + `eslint-plugin-react-hooks` v7 |

### Technical Characteristics Table

| Characteristic | Behavior in Vite 8.4 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Dev server transforms modules on demand via native ESM; production builds bundle and tree-shake via Rolldown. |
| **Batching Semantics** | Upgrading from React 17 `ReactDOM.render` to React 19 `createRoot` enables automatic batching everywhere. |
| **StrictMode Behavior** | React 19 `<StrictMode>` surfaces impure effects and missing cleanup during local Vite dev. |
| **React Compiler Impact** | Enabling `babel-plugin-react-compiler` inside `@vitejs/plugin-react` auto-memoizes pure `ui/` components at build time. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Updating `package.json`

```json
{
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview",
    "lint": "eslint src",
    "test": "vitest run"
  },
  "dependencies": {
    "react": "^19.3.0",
    "react-dom": "^19.3.0"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "^6.6.0",
    "@testing-library/react": "^16.3.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^4.5.0",
    "eslint": "^10.16.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "jsdom": "^26.1.0",
    "typescript": "^7.0.2",
    "vite": "^8.4.1",
    "vite-plugin-svgr": "^4.3.0",
    "vitest": "^5.1.2"
  }
}
```

### 3.2 Realistic: Root `index.html` and `vite.config.ts`

Move `public/index.html` to `./index.html`, strip `%PUBLIC_URL%`, and add the module entry script:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Enterprise Portal</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import svgr from 'vite-plugin-svgr';
import path from 'node:path';

export default defineConfig({
  plugins: [react(), svgr()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 3000,
  },
  build: {
    outDir: 'build', // Optional: keep 'build' if CI expects CRA's output folder
    sourcemap: true,
  },
});
```

### 3.3 Edge Case: Validated Environment Variables (`import.meta.env`)

Replace `process.env.REACT_APP_*` with `import.meta.env.VITE_*`, parsed once with Zod in `shared/config/env.ts` so missing variables fail fast at startup:

```ts
// src/shared/config/env.ts
import { z } from 'zod';

const EnvSchema = z.object({
  VITE_API_URL: z.string().url(),
  VITE_APP_ENV: z.enum(['development', 'staging', 'production']).default('development'),
});

export const env = EnvSchema.parse(import.meta.env);
```

### 3.4 Failure Mode & Fix: `process is not defined` in Browser

**Failure Mode:** After removing `react-scripts`, a third-party utility or legacy file references `process.env.NODE_ENV` or `process.env.REACT_APP_API_URL`, throwing `Uncaught ReferenceError: process is not defined` at runtime.

**Fix:** Search the codebase for `process.env` (`rg "process\.env" src`), replace `REACT_APP_*` with `import.meta.env.VITE_*` (or `env` from `shared/config/env.ts`), and replace `process.env.NODE_ENV === 'production'` with `import.meta.env.PROD`.

### 3.5 Modern React 19: Entry Point (`createRoot`) & `vitest.config.ts`

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { App } from './app/App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

```ts
// vitest.config.ts
import { defineConfig, mergeConfig } from 'vitest/config';
import viteConfig from './vite.config';

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: 'jsdom',
      setupFiles: ['./src/test-setup.ts'],
    },
  }),
);
```

```text
Output (verified in E:\Learning\rr-scratch-workspace):
 RUN  v5.1.2 E:/Learning/rr-scratch-workspace

 ✓ src/features/arch-projects/arch-projects.test.tsx (3 tests) 290ms

 Test Files  1 passed (1)
      Tests  3 passed (3)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Leaving `index.html` inside `public/` | Vite serves `public/` as static assets, not the entry | Move `index.html` to project root with `<script type="module">` |
| Polyfilling `process` globally in `vite.config.ts` | Masks legacy `process.env` leaks in browser code | Migrate all `process.env.REACT_APP_*` to `import.meta.env.VITE_*` |
| Mixing `.js` files containing JSX without renaming | Vite's strict ESM resolver expects `.jsx`/`.tsx` for JSX | Rename JSX-containing files from `.js` to `.tsx`/`.jsx` |
| Keeping `jest.fn()` and `jest.mock()` imports | Vitest uses `vi.fn()` and `vi.mock()` | Codemod `jest.` → `vi.` and import from `'vitest'` |
| Reading `import.meta.env` inside `ui/` components | Couples presentation to build-time globals | Parse env once in `shared/config/env.ts`; inject via `model/` |
| Keeping `forwardRef` and `ReactDOM.render` in React 19 | `ReactDOM.render` was removed in React 19; `forwardRef` is legacy | Use `createRoot` and accept `ref` directly as a prop |

---

## 5. React Internals: Beneath the Abstraction

1. **Native ESM vs. Bundled CommonJS**: CRA bundled every module into one Webpack memory bundle before serving. Vite 8.4 serves individual ES modules over HTTP in dev and uses Rolldown for production chunking, meaning circular imports and missing file extensions surface immediately.
2. **React 19 Root & Compiler Readiness**: Upgrading from CRA (often stuck on React 17/18) to React 19.3 enables `createRoot` concurrent rendering, `onUncaughtError` root hooks, and React Compiler 1.0 build-time memoization via `@vitejs/plugin-react`.

---

## 6. Performance, Bundling & React Compiler

- **Cold Start & HMR**: Removing `react-scripts` typically cuts dev startup from 30–90 seconds down to sub-second native ESM serving.
- **Vitest 5.1 Speed**: Sharing `vite.config.ts` with Vitest avoids spinning up Babel/ts-jest, running `domain/` and `ui/` tests in milliseconds.
- **Deterministic Chunks**: Vite 8.4's Rolldown engine produces clean manual/lazy route chunks aligned with `features/*`.

---

## 7. Accessibility (a11y) & Usability

- **Native Document Metadata in React 19**: After migrating off CRA, you can often remove `react-helmet` (which had React 19 peer dependency issues) and render `<title>` and `<meta>` directly inside route components using React 19's built-in head hoisting.
- **Skip Links & Landmarks in Root `index.html`**: Keep `index.html` minimal (`<div id="root"></div>`) and render accessible landmarks (`<header>`, `<main>`, `<footer>`) inside React components.

---

## 8. Testing & Verification Patterns

1. **Pre-Migration Baseline**: Record passing Jest test count and production `build/` output size before touching `package.json`.
2. **Post-Migration Verification**:
   - `npx tsc --noEmit` (0 type errors)
   - `npx eslint src` (ESLint 10 flat config passes)
   - `npx vitest run` (all migrated unit/component tests pass)
   - `npx vite build && npx vite preview` (verify production bundle loads with zero `process is not defined` console errors).

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Milestone | Key Change | Action During Migration |
| :--- | :--- | :--- |
| **React 17 → 18** | `ReactDOM.render` deprecated | Switch to `createRoot` in `src/main.tsx` |
| **React 18 → 19.3** | `ReactDOM.render` removed, `ref` prop, `useActionState` | Replace `ReactDOM.render`, remove `forwardRef` in `shared/ui/` |
| **CRA → Vite 8.4** | `react-scripts` removed; `vite` + `vitest` 5.1 | Move `index.html`, rename `REACT_APP_*` → `VITE_*`, migrate Jest → Vitest |

---

## 10. Security & Hardening

- **Never Expose Secrets with `VITE_`**: Just like `REACT_APP_*`, any `VITE_*` variable is embedded into client JS bundles. Never prefix API secrets or private tokens with `VITE_`.
- **Vite 8.4 Strict File Serving**: Vite's dev server restricts serving files outside the workspace root by default (`server.fs.strict: true`), preventing accidental local file leaks during development.

---

## 11. Real-World Case Study

**Scenario:** A 90k-LOC enterprise HR portal on CRA 5 (`react-scripts` 5.0.1) + React 18 had 75-second dev cold starts, 11-minute CI test runs on Jest, and could not upgrade to React 19 or Tailwind v4.

1. **Step 1**: Uninstalled `react-scripts`, installed `vite@^8.4.1`, `@vitejs/plugin-react`, `vitest@^5.1.2`, and `eslint@^10.16.0`.
2. **Step 2**: Moved `index.html` to root, renamed 18 `REACT_APP_*` variables to `VITE_*` behind a Zod `env.ts` parser, and renamed 42 `.js` JSX files to `.tsx`.
3. **Step 3**: Codemodded `jest.fn` / `jest.mock` to `vi.fn` / `vi.mock`.
4. **Outcome**: Dev cold start dropped from 75s to <1s, CI test runtime dropped from 11m to 1m 40s, and the team immediately enabled React 19.3 + ESLint 10 boundary enforcement.

---

## 12. Interview Q&A

<details>
<summary>1. Why is Create React App (CRA) no longer recommended for React 19 apps?</summary>

CRA (`react-scripts`) was deprecated in 2023 and is unmaintained. It relies on legacy Webpack/Babel pipelines that do not support React 19, Tailwind v4, or modern ESM tooling out of the box, and suffers from slow cold starts because it bundles the entire app before serving.

</details>

<details>
<summary>2. Why must index.html move from public/ to the project root in Vite?</summary>

In CRA, Webpack injects script tags into `public/index.html` at build time. In Vite, root `index.html` *is* the application entry point: Vite reads `<script type="module" src="/src/main.tsx">` directly to resolve the native ESM module graph.

</details>

<details>
<summary>3. How do environment variables change when migrating from CRA to Vite?</summary>

CRA exposed `REACT_APP_*` via `process.env`. Vite exposes `VITE_*` via the standard `import.meta.env` object. In both tools, client-prefixed variables are embedded in the public JS bundle and must never hold secrets.

</details>

<details>
<summary>4. What is the advantage of Vitest 5.1 over Jest when migrating to Vite?</summary>

Vitest reuses `vite.config.ts` (aliases, plugins, TypeScript transforms) directly, eliminating duplicate `babel.config.js` / `jest.config.js` maintenance and running tests dramatically faster via Vite's module graph.

</details>

<details>
<summary>5. Why shouldn't you polyfill global process.env in vite.config.ts as a permanent fix?</summary>

Polyfilling `process.env` hides legacy Node-coupled code and breaks tree-shaking of dead environment branches. Replacing `process.env` with `import.meta.env` (validated once in `shared/config/env.ts`) is cleaner and type-safe.

</details>

<details>
<summary>6. How do SVG imports differ between CRA and Vite?</summary>

CRA had built-in SVGR support (`import { ReactComponent as Logo } from './logo.svg'`). Vite treats `.svg` as a static URL by default; installing `vite-plugin-svgr` restores React component SVG imports cleanly.

</details>

<details>
<summary>7. What React 19 breaking changes commonly surface during a CRA-to-Vite + React 19 upgrade?</summary>

`ReactDOM.render` and `unmountComponentAtNode` are removed (use `createRoot`), `propTypes` and `defaultProps` on function components are removed, and `useFormState` was renamed to `useActionState`.

</details>

<details>
<summary>8. How do you ensure a CRA-to-Vite migration doesn't break production?</summary>

Run `tsc --noEmit`, `vitest run`, and `vite build && vite preview` locally and in staging, verify all `VITE_*` variables are present in CI/hosting dashboards, and test lazy route chunks and SVG assets in the built preview.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a CRA index.html to Vite</summary>

Update this CRA `public/index.html` snippet for Vite root `./index.html`:
```html
<link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
<div id="root"></div>
```

**Solution:**
```html
<link rel="icon" href="/favicon.ico" />
<div id="root"></div>
<script type="module" src="/src/main.tsx"></script>
```

</details>

<details>
<summary>Exercise 2 (Easy): Migrate a Jest Test to Vitest 5.1</summary>

Convert this Jest test to Vitest:
```tsx
const onSave = jest.fn();
expect(onSave).toHaveBeenCalledTimes(1);
```

**Solution:**
```tsx
import { expect, it, vi } from 'vitest';

it('calls onSave once', () => {
  const onSave = vi.fn();
  onSave();
  expect(onSave).toHaveBeenCalledTimes(1);
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Validate Vite Env Vars with Zod</summary>

Create `src/shared/config/env.ts` that parses `VITE_API_URL` (required URL) and `VITE_ENABLE_ANALYTICS` (boolean string `'true' | 'false'`, defaulting to `false`).

**Solution:**
```ts
import { z } from 'zod';

const EnvSchema = z.object({
  VITE_API_URL: z.string().url(),
  VITE_ENABLE_ANALYTICS: z
    .enum(['true', 'false'])
    .default('false')
    .transform((v) => v === 'true'),
});

export const env = EnvSchema.parse(import.meta.env);
```

</details>

<details>
<summary>Exercise 4 (Medium): Configure Path Aliases in Both Vite and TypeScript</summary>

Configure `@/` → `./src/` in `vite.config.ts` and `tsconfig.json`.

**Solution:**
```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'node:path';

export default defineConfig({
  plugins: [react()],
  resolve: { alias: { '@': path.resolve(__dirname, './src') } },
});
```
```json
// tsconfig.json (compilerOptions)
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Replace ReactDOM.render and forwardRef for React 19.3</summary>

Modernize a legacy `src/index.tsx` and `shared/ui/Input.tsx` from React 17/18 to React 19.3.

**Solution:**
```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { App } from './app/App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

// src/shared/ui/Input.tsx (ref as a regular prop in React 19)
import type { ComponentPropsWithRef } from 'react';

export function Input({ ref, ...props }: ComponentPropsWithRef<'input'>) {
  return <input ref={ref} {...props} />;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a CI Verification Script for Post-Migration</summary>

Write a `package.json` `"verify"` script that runs typechecking, ESLint 10, `dependency-cruiser`, Vitest 5.1, and Vite 8.4 production build sequentially.

**Solution:**
```json
{
  "scripts": {
    "verify": "tsc --noEmit && eslint src && depcruise src --config .dependency-cruiser.cjs && vitest run && vite build"
  }
}
```

</details>

---

**Navigation:** [← Previous: Scaling Large Applications](./04-scaling-large-applications.md) | [Module Index](./README.md) | [Next: Enforcing Boundaries with ESLint & Dependency Cruiser →](./06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md)
