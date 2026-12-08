# Bundlers Compared: Vite 8, Rspack, Turbopack, and CRA Deprecation

- **Topic**: `00-setup`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8 unifies dev and production bundling on Rolldown (Rust), while Rspack and Turbopack target Webpack-compatible and Next.js-native Rust pipelines respectively. Create React App (CRA) is deprecated and unmaintained.

---

## 1. Concept Overview

A frontend bundler resolves an application's module graph (TSX, CSS, static assets), runs transforms (TypeScript, React Compiler 1.0, Tailwind CSS v4), and emits cache-busted chunks for browsers.

The React ecosystem has moved from Node.js-bound Webpack/CRA setups to **Native ESM + Rust engines**:

1. **Vite 8 (Rolldown)**: Serves unbundled Native ES Modules in development and bundles production assets with **Rolldown** (a Rust port of Rollup), eliminating dev/prod bundler drift.
2. **Rspack**: A Rust-native, Webpack-API-compatible bundler from ByteDance—ideal for migrating massive legacy Webpack monorepos without rewriting custom loaders.
3. **Turbopack**: Vercel's incremental Rust bundler built into Next.js App Router with fine-grained function-level caching.
4. **Create React App (CRA)**: Officially deprecated. Relies on unmaintained Webpack 5 + Babel scripts with slow cold starts and no React 19/Compiler integration.

```mermaid
flowchart LR
  subgraph Legacy["Legacy Webpack / CRA"]
    W1["Parse Full Graph in JS"] --> W2["Bundle in Memory"] --> W3["Serve (Slow Cold Start)"]
  end
  subgraph Modern["Vite 8 (Rolldown)"]
    V1["Browser Requests Entry ESM"] --> V2["On-Demand File Transform"] --> V3["Instant Dev + Rolldown Prod"]
  end
```

In our layered architecture (`ui/`, `model/`, `state/`, `api/`, `domain/`), bundler config lives at the app shell root (`vite.config.ts`). Keeping `domain/` framework-free and `ui/` free of data-fetching imports enables clean route-level code splitting and dead-code elimination.

---

## 2. Key Mechanics & Architecture

### Bundler Comparison Matrix

| Dimension | Vite 8.4 (Rolldown) | Rspack | Turbopack | Legacy CRA / Webpack 5 |
| :--- | :--- | :--- | :--- | :--- |
| **Core Engine** | Rust (`Rolldown` + `Oxc`) | Rust (`SWC` + Rspack) | Rust (Turbo engine) | JavaScript (Node.js) |
| **Dev Server Model** | Native ESM on-demand | Rust-bundled dev server | Incremental Rust graph | Full JS in-memory bundle |
| **Prod Bundler** | **Rolldown** (unified) | Rspack | Turbopack | Webpack 5 |
| **HMR Latency** | ~10–40ms | ~20–70ms | ~15–50ms | 1–5s+ in large apps |
| **Config Style** | `vite.config.ts` | Webpack-compatible config | `next.config.ts` | Ejected Webpack / CRACO |
| **Best Fit** | SPAs, libraries, Vite SSR | Legacy Webpack migrations | Next.js full-stack apps | None (migrate off CRA) |

### Technical Characteristics Table

| Characteristic | Behavior in Vite 8 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Build-time module resolution, JSX/TSX compilation, and React Compiler 1.0 AST transforms before browser execution. |
| **Batching Semantics** | Dev server pre-bundles CJS dependencies once; HMR batches module graph invalidations over WebSocket. |
| **StrictMode Behavior** | Bundlers preserve `<StrictMode>` in `dev` (`import.meta.env.DEV === true`) and tree-shake dev-only checks in `build`. |
| **React Compiler Impact** | Vite's `@vitejs/plugin-react` runs `babel-plugin-react-compiler` (or Oxc/SWC pipeline) during transform to auto-memoize components. |

---

## 3. Real-World Code Examples

### Example 1: Minimal Vite 8 + React 19.3 + Tailwind v4 Config (Basic)

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    tsconfigPaths: true, // Native tsconfig path alias resolution in Vite 8
  },
  build: {
    target: 'esnext',
    sourcemap: true,
  },
});
```

Output:

```text
VITE v8.4.x ready in ~90 ms; native tsconfigPaths resolves @/ aliases without extra plugins.
```

### Example 2: Equivalent Rspack Configuration for Webpack Migrations (Realistic)

```js
// rspack.config.mjs
import { defineConfig } from '@rspack/cli';
import rspack from '@rspack/core';

export default defineConfig({
  entry: './src/main.tsx',
  resolve: { extensions: ['.ts', '.tsx', '.js'] },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: {
          loader: 'builtin:swc-loader',
          options: {
            jsc: {
              parser: { syntax: 'typescript', tsx: true },
              transform: { react: { runtime: 'automatic' } },
            },
          },
        },
      },
    ],
  },
  plugins: [new rspack.HtmlRspackPlugin({ template: './index.html' })],
});
```

Output:

```text
Rspack compiles TypeScript + React automatic JSX in Rust with Webpack-compatible plugin hooks.
```

### Example 3: Environment Adapter (`api/` Boundary, Not `ui/`) (Realistic)

```ts
// src/shared/config/env.ts
export interface AppEnv {
  apiBaseUrl: string;
  mode: string;
}

export function readAppEnv(metaEnv: Record<string, string | boolean | undefined> = import.meta.env): AppEnv {
  const rawUrl = typeof metaEnv.VITE_API_URL === 'string' ? metaEnv.VITE_API_URL : '/api';
  const mode = typeof metaEnv.MODE === 'string' ? metaEnv.MODE : 'development';
  return { apiBaseUrl: rawUrl, mode };
}
```

Output:

```text
readAppEnv({ VITE_API_URL: 'https://api.example.com', MODE: 'production' })
// => { apiBaseUrl: 'https://api.example.com', mode: 'production' }
```

### Example 4: Failure Mode & Fix — `process.env` in Vite Browser Code

```ts
// BAD: Crashes in Vite browser builds with "ReferenceError: process is not defined"
// const url = process.env.REACT_APP_API_URL;

// GOOD: Use Vite's statically replaced import.meta.env with VITE_ prefix
export const API_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8000';
```

Output:

```text
Vite statically replaces import.meta.env.VITE_API_URL at build time with zero Node polyfills.
```

### Example 5: Route-Level Lazy Chunking with Layered Container (Modern React 19)

```tsx
// src/app/Routes.tsx (app/ composition layer)
import { lazy, Suspense } from 'react';

const AnalyticsContainer = lazy(() =>
  import('../features/analytics/model/AnalyticsContainer').then((m) => ({
    default: m.AnalyticsContainer,
  }))
);

export function AppRoutes() {
  return (
    <Suspense fallback={<div role="status" aria-busy="true">Loading analytics...</div>}>
      <AnalyticsContainer />
    </Suspense>
  );
}
```

Output:

```text
Rolldown emits a separate AnalyticsContainer-[hash].js chunk loaded only when rendered.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `process.env.REACT_APP_*` in Vite | Vite does not polyfill Node's `process` in browser bundles | Use `import.meta.env.VITE_*` behind a typed `shared/config/env.ts` helper |
| Importing `import.meta.env` directly inside `ui/` | Couples presentational components to bundler globals | Pass config values down via props from `model/` or `app/` |
| Starting new SPAs with Create React App | CRA is deprecated, unmaintained, and lacks React 19/Compiler support | Scaffold with `npm create vite@latest` using React + TypeScript |
| Over-splitting `manualChunks` per small package | Creates HTTP request waterfalls and slows first paint | Group stable vendor frameworks (`react`, `react-dom`) into cohesive chunks |
| Using `require()` in Vite ESM modules | Browser native ESM has no synchronous `require` | Use static `import` or dynamic `import()` |
| Omitting `base` on subpath deployments | Asset URLs resolve to `/` instead of `/subpath/` and 404 | Configure `base: '/subpath/'` in `vite.config.ts` |

---

## 5. React Internals: Beneath the Abstraction

### React Fast Refresh & Fiber State Preservation
1. `@vitejs/plugin-react` instruments each exported React component with `$RefreshReg$` and `$RefreshSig$` (hashing the component's hook call order).
2. On file save, Vite pushes the updated ESM module over WebSocket.
3. React Fast Refresh compares the new `$RefreshSig$` against the mounted Fiber's hook signature:
   - **Same hook signature**: React updates the component's render function in-place and re-renders while preserving `fiber.memoizedState` (`useState`, `useRef` values).
   - **Changed hook signature**: React discards and remounts the subtree so hook linked-list indices cannot corrupt.

---

## 6. Performance, Bundling & React Compiler

- **Rolldown Unification**: Vite 8 replaces Rollup + esbuild splitting with Rust-native Rolldown, cutting production build times dramatically while keeping Rollup plugin compatibility.
- **React Compiler 1.0**: Runs during the bundler's JS/TSX transform phase, emitting memoized Fiber cache checks (`useMemoCache`) so UI re-renders skip unchanged JSX subtrees automatically.
- **Tree-Shaking**: Side-effect-free ES modules in `domain/` and `shared/utils/` are dead-code eliminated by Rolldown static analysis.

---

## 7. Accessibility (a11y) & Usability

- Always provide an accessible `<Suspense fallback={...}>` with `role="status"` and `aria-busy="true"` when lazy-loading bundler chunks so screen readers announce loading transitions.
- Avoid layout shift (CLS) by sizing skeleton fallbacks to match the lazy chunk's container.

---

## 8. Testing & Verification Patterns

```ts
// src/shared/config/env.test.ts
import { describe, it, expect } from 'vitest';
import { readAppEnv } from './env';

describe('readAppEnv', () => {
  it('reads VITE_API_URL and MODE when provided', () => {
    const env = readAppEnv({ VITE_API_URL: 'https://api.acme.dev', MODE: 'production' });
    expect(env).toEqual({ apiBaseUrl: 'https://api.acme.dev', mode: 'production' });
  });

  it('falls back to /api when VITE_API_URL is absent', () => {
    const env = readAppEnv({});
    expect(env.apiBaseUrl).toBe('/api');
  });
});
```

---

## 9. Version History & Migration

| Era | Bundler Baseline | Migration Notes |
| :--- | :--- | :--- |
| **2016–2021** | Create React App / Webpack 4–5 | Monolithic JS bundling; migrate off CRA to Vite 8 or Next.js/Turbopack. |
| **2021–2025** | Vite 2–6 (esbuild + Rollup) | Native ESM dev server; Rollup production builds. |
| **2026+** | **Vite 8.4 (Rolldown)** / Rspack / Turbopack | Unified Rust bundling (`Rolldown`), native `tsconfigPaths`, Vite 8 strict file-serving defaults. |

---

## 10. Security & Hardening

- **Never store secrets in `VITE_*` variables**: Every `import.meta.env.VITE_*` value is inlined into client JS and readable in browser DevTools.
- **Vite 8 File-Serving Hardening**: Keep `server.fs.strict: true` (default) in `vite.config.ts` so the dev server never exposes files outside the workspace root.

---

## 11. Real-World Case Study

An engineering team maintaining a 200k-LOC Webpack 5 / CRA-ejected portal faced 65-second cold starts and broken React 19 upgrades. Because they had 25 custom Webpack loaders, they migrated first to **Rspack** in 2 sprints (cutting cold starts to 3.8s), then extracted greenfield micro-apps onto **Vite 8 (Rolldown)** with `tsconfigPaths: true` and React Compiler 1.0 enabled.

---

## 12. Interview Q&A

<details>
<summary>1. Why did Create React App (CRA) get deprecated?</summary>
CRA coupled React apps to an opaque, unmaintained Webpack 5 + Babel setup with slow cold starts, no native ESM dev server, and no built-in support for modern React 19/SSR/Compiler workflows. The React team recommends Vite for SPAs or full-stack frameworks like Next.js/React Router.
</details>

<details>
<summary>2. What changed in Vite 8 compared to Vite 6?</summary>
Vite 8 adopts <strong>Rolldown</strong> (Rust-based Rollup replacement) to unify development pre-bundling and production bundling in one fast Rust engine, and includes native <code>resolve.tsconfigPaths</code> support.
</details>

<details>
<summary>3. Why is Vite's dev server faster than Webpack's?</summary>
Webpack bundles the entire dependency graph before serving. Vite serves source files as Native ES Modules on demand, transforming only the modules requested by the current route.
</details>

<details>
<summary>4. When should a team choose Rspack over Vite?</summary>
Choose Rspack when migrating a large legacy Webpack codebase that relies heavily on custom Webpack loaders and plugins that would be too expensive to rewrite for Vite/Rolldown.
</details>

<details>
<summary>5. What is Turbopack?</summary>
Turbopack is Vercel's incremental Rust bundler integrated into Next.js, using function-level memoization to recompute only changed graph nodes.
</details>

<details>
<summary>6. How does React Fast Refresh preserve component state on edit?</summary>
It hashes each component's hook signature. If only JSX or render logic changes, Fast Refresh updates the component in-place and preserves Fiber <code>memoizedState</code>; if hook order changes, it safely remounts.
</details>

<details>
<summary>7. Why does Vite require a VITE_ prefix on client environment variables?</summary>
To prevent accidentally bundling server secrets (like <code>DATABASE_URL</code> or <code>AWS_SECRET_KEY</code>) from <code>.env</code> files into public browser JavaScript.
</details>

<details>
<summary>8. How do you code-split a layered feature without coupling ui/ to the router?</summary>
Lazy-load the feature's thin container in <code>model/FeatureContainer.tsx</code> from the app router/shell using <code>React.lazy()</code> and <code>&lt;Suspense&gt;</code>, keeping <code>ui/</code> purely presentational.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Vite 8 Config with tsconfigPaths</summary>

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: { tsconfigPaths: true },
  server: { port: 5173 },
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Typed Vite Environment Declarations</summary>

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_APP_ENV: 'local' | 'staging' | 'production';
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Vendor Chunk Splitting in Vite 8</summary>

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    rolldownOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules/react') || id.includes('node_modules/react-dom')) {
            return 'react-vendor';
          }
        },
      },
    },
  },
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Accessible Lazy Chunk Boundary</summary>

```tsx
import { lazy, Suspense } from 'react';

const SettingsContainer = lazy(() => import('./SettingsContainer'));

export function SettingsRoute() {
  return (
    <Suspense fallback={<p role="status" aria-busy="true">Loading settings...</p>}>
      <SettingsContainer />
    </Suspense>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Custom Vite HTML Build Metadata Plugin</summary>

```ts
import type { Plugin } from 'vite';

export function buildMetaPlugin(commitSha: string): Plugin {
  return {
    name: 'build-meta-plugin',
    transformIndexHtml(html) {
      return html.replace(
        '</head>',
        `  <meta name="x-commit-sha" content="${commitSha}" />\n</head>`
      );
    },
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Migrating CRA Env Helper to Vite</summary>

```ts
export function getEnvVar(
  viteKey: `VITE_${string}`,
  fallback: string,
  env: Record<string, unknown> = import.meta.env
): string {
  const val = env[viteKey];
  return typeof val === 'string' && val.length > 0 ? val : fallback;
}
```
</details>

---

**Navigation:** [← Previous: React Versions and Upgrade Guide](./06-react-versions-and-upgrade-guide.md) | [Module Index](./README.md) | [Next: StrictMode and Development Behaviours →](./08-strict-mode-and-dev-behaviours.md)
