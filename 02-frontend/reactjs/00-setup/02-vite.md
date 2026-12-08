# Vite

- **Topic**: `00-setup`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 uses **Rolldown** (Rust) as its unified dev/build bundler with native `tsconfigPaths` support, tree-shaking, and React Compiler 1.0 integration.

---

## 1. Concept Overview

Vite is the build tool and dev server for modern single-page React applications. In development, Vite serves source files over native ES modules (no full upfront bundle), giving instant startup and sub-second **Hot Module Replacement (HMR)**. For production, Vite 8.4 uses **Rolldown** to bundle, tree-shake, minify, and code-split your layered architecture into `dist/`.

```mermaid
flowchart LR
    A["src/ (ESM + TSX)"] -->|vite dev| B["Native ESM Dev Server + HMR"]
    A -->|vite build| C["Rolldown Bundler + React Compiler 1.0"]
    C --> D["dist/ (Chunked + Tree-Shaken JS/CSS)"]
```

In our layered setup (`shared/` + `features/<feature>/{domain,api,state,model,ui}`), Vite resolves path aliases cleanly so `model/` can import `@/features/cart/api` while `ui/` imports only `@/shared/ui`—and Rolldown tree-shakes unused exports across layers.

---

## 2. Key Mechanics & Architecture

### Why Vite 8.4

1. **Native ESM Dev Server**: Only transforms and serves the modules requested by the current route, so startup stays fast even in large feature-based codebases.
2. **Fast Refresh (HMR)**: Edits to `ui/` components update in place while preserving local React state.
3. **Rolldown Unified Bundler (Vite 8)**: Replaces the older esbuild + Rollup split with a single Rust-based bundler, unifying dev pre-bundling and production builds.
4. **Native `tsconfigPaths`**: Vite 8 supports resolving `tsconfig.json` `paths` (e.g., `@/*`) natively via `resolve.tsconfigPaths: true` without extra plugins.
5. **Typed Environment Variables**: Only variables prefixed with `VITE_` are exposed on `import.meta.env` to client code.

### Technical Characteristics Table

| Dimension | Vite 8.4 Behavior |
| :--- | :--- |
| **Execution Phase** | Runs in Node.js at **dev-server / build time**; outputs browser-ready ES modules in `dist/`. |
| **Batching Semantics** | Dev server batches module graph invalidations during HMR; production Rolldown chunks shared vendor/feature code automatically. |
| **StrictMode Behavior** | Vite injects React Fast Refresh runtime in dev; works seamlessly with `<StrictMode>` double-renders. |
| **React Compiler Impact** | `@vitejs/plugin-react` runs `babel-plugin-react-compiler` during transform so `ui/` and `model/` hooks are auto-memoized at build time. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Creating a Vite + React 19 + TypeScript Project

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

Daily commands:

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start local dev server (`http://localhost:5173`) with HMR |
| `npm run build` | Run type-check (`tsc -b`) and build optimized assets to `dist/` |
| `npm run preview` | Serve `dist/` locally to verify production behavior |

### 3.2 Realistic: `vite.config.ts` with Layered Feature Aliases & React Compiler

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: ["babel-plugin-react-compiler"],
      },
    }),
  ],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  server: {
    port: 5173,
    proxy: {
      "/api": {
        target: "http://localhost:3000",
        changeOrigin: true,
      },
    },
  },
});
```

And how layered feature folders use `@/` cleanly:

```text
src/
├── shared/
│   ├── ui/Button.tsx
│   └── dom-hooks/useMediaQuery.ts
└── features/
    └── products/
        ├── domain/productRules.ts      # pure TS
        ├── api/productApi.ts           # ApiClient + queryOptions
        ├── state/filterStore.ts        # Zustand client UI state
        ├── model/useProductsVM.ts      # composes state + api + domain
        └── ui/ProductList.tsx          # imports ONLY @/shared/ui/*
```

### 3.3 Edge Case: Environment Variables (`import.meta.env`)

```ts
// src/features/products/api/envConfig.ts
// Only VITE_* variables are embedded into the client bundle
export const getApiBaseUrl = (): string => {
  const url = import.meta.env.VITE_API_URL;
  if (!url) {
    throw new Error("Missing VITE_API_URL environment variable");
  }
  return url;
};
```

See [Environment Variables](../19-production/00-environment-variables.md) for `.env` precedence and typing `ImportMetaEnv`.

### 3.4 Failure Mode & Fix: Missing TypeScript Alias Sync

```text
# Failure: Adding @/* in vite.config.ts without tsconfig.json causes:
# TS2307: Cannot find module '@/shared/ui/Button' or its corresponding type declarations.
```

Fix: Keep `paths` in `tsconfig.app.json` (or `tsconfig.json`) synchronized with `vite.config.ts`, or enable Vite 8's native `resolve: { tsconfigPaths: true }`.

### 3.5 Modern React 19: Lazy Route Code-Splitting with Vite

```tsx
// src/app/routes.tsx — Route-level code splitting in Vite
import { lazy, Suspense } from "react";

const ProductsContainer = lazy(() =>
  import("@/features/products/model/ProductsContainer").then((m) => ({
    default: m.ProductsContainer,
  })),
);

export function AppRoutes() {
  return (
    <Suspense fallback={<p>Loading products…</p>}>
      <ProductsContainer />
    </Suspense>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `process.env.REACT_APP_*` in Vite | CRA/Webpack convention; `process.env` is undefined in browser ESM | Use `import.meta.env.VITE_*` |
| Storing API secrets in `VITE_SECRET_KEY` | All `VITE_*` variables are inlined into public client JS | Keep secrets on the backend; proxy `/api` via `server.proxy` or BFF |
| Skipping `npm run preview` before deploy | Dev server serves unminified ESM; production Rolldown bundling & `NODE_ENV=production` can expose issues | Always test `npm run build && npm run preview` |
| Defining `@/` alias in `vite.config.ts` only | Vite resolves it at runtime, but `tsc` and IDE fail type-checking | Match `paths` in `tsconfig.json` or set `resolve.tsconfigPaths: true` |
| Editing files inside `dist/` | `dist/` is wiped and regenerated on every `vite build` | Edit `src/` or `public/` only |
| Importing `features/*/api` inside `ui/` using `@/` alias | Path aliases make cross-layer imports easy to hide | Enforce ESLint `no-restricted-imports` on `**/ui/**` |

---

## 5. React Internals: Beneath the Abstraction

- **Fast Refresh vs Full Reload**: `@vitejs/plugin-react` wraps each component module with React Refresh registration. When you edit a `ui/` component file, React preserves hook state (`useState`, `useRef`) across the edit. However, if a file exports **non-component values** (e.g., a domain constant or Zustand store alongside a component), Fast Refresh falls back to a full module reload—another reason to keep `domain/`, `state/`, and `ui/` in separate files!
- **Rolldown Chunking**: During `vite build`, Rolldown builds a module dependency graph starting from `index.html` → `src/main.tsx`, splitting dynamic `import()` boundaries into separate async chunks.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Enabling `babel-plugin-react-compiler` in `vite.config.ts` automatically memoizes component JSX and hook callbacks at compile time, reducing unnecessary re-renders without manual `useMemo`/`useCallback` clutter.
- **Asset Handling**: Files imported from `src/assets/` are content-hashed (`logo-a1b2c3.svg`) for long-term immutable caching; small assets are inlined as data URIs.
- **No Barrel-File Bloat**: Avoid re-exporting entire `features/products/index.ts` barrels that pull `api/` and `ui/` into the same chunk when only `domain/` types are needed.

---

## 7. Accessibility (a11y) & Usability

- Always wrap `lazy()` route chunks in `<Suspense fallback={...}>` with a meaningful loading indicator (`role="status"` or `aria-busy="true"`) so screen-reader users know content is loading.
- Set a descriptive `<title>` in `index.html` (and update per-route with React 19 native `<title>` tags).

---

## 8. Testing & Verification Patterns

Vitest 5.1 shares Vite 8.4's configuration and aliases automatically:

```ts
// vitest.config.ts
import { defineConfig, mergeConfig } from "vitest/config";
import viteConfig from "./vite.config";

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: "jsdom",
      setupFiles: ["./src/test-setup.ts"],
    },
  }),
);
```

Because `vitest.config.ts` merges `vite.config.ts`, `@/` path aliases and React transforms work identically in `vitest run` and `vite dev`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Tooling Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + CRA (Webpack)** | Slow cold starts, `REACT_APP_*` env vars | Migrate to Vite; replace `process.env.REACT_APP_` with `import.meta.env.VITE_` |
| **React 18 + Vite 4–6** | esbuild (dev) + Rollup (build) | Standardize on `createRoot` and ESM `vite.config.ts` |
| **React 19.3 + Vite 8.4** | Rolldown unified bundler, native `tsconfigPaths`, React Compiler 1.0 | Remove `vite-tsconfig-paths` plugin if using `resolve.tsconfigPaths: true`; add `babel-plugin-react-compiler` |

---

## 10. Security & Hardening

- **Vite 8 Strict File Serving**: Vite 8 enforces strict `server.fs` boundaries by default so dev servers do not leak files outside the project root.
- **No Secrets in `VITE_*`**: Never place private API tokens, database URLs, or signing keys in `.env` with a `VITE_` prefix.
- **Proxy Over Exposed Credentials**: Use `server.proxy` in dev and a backend-for-frontend (BFF) in production so auth cookies stay `HttpOnly`.

---

## 11. Real-World Case Study

A SaaS dashboard migrated from Create React App (Webpack) to Vite 8.4 with layered feature folders (`shared/` + `features/*/{domain,api,state,model,ui}`). Cold dev server startup dropped from ~28 seconds to under 400 ms, and separating `state/` stores from `ui/` components fixed broken Fast Refresh reloads (state was previously lost on every JSX edit because stores and components shared a file).

---

## 12. Interview Q&A

<details>
<summary>1. Why is Vite's dev server so much faster than traditional bundlers like Webpack?</summary>

Vite serves source files over native browser ES modules and transforms files on demand as the browser requests them, instead of bundling the entire application graph before starting the server.

</details>

<details>
<summary>2. What changed in Vite 8 compared to earlier Vite versions?</summary>

Vite 8 replaces the separate esbuild (dev) and Rollup (production) pipelines with **Rolldown**, a unified Rust-based bundler, and adds native `resolve.tsconfigPaths` support plus stricter file-serving defaults.

</details>

<details>
<summary>3. Why does Fast Refresh sometimes perform a full page reload instead of preserving state?</summary>

Fast Refresh only preserves state when a module exports React components. Exporting non-component values (like Zustand stores, domain constants, or helper functions) from the same file as a component forces a full reload.

</details>

<details>
<summary>4. Why must `VITE_` prefix client environment variables, and what is the security rule?</summary>

Vite only exposes `VITE_*` variables to `import.meta.env` to prevent accidentally leaking server-side secrets (like `DATABASE_URL` or `AWS_SECRET_KEY`). Anything with `VITE_` is bundled into public JS and visible to any user.

</details>

<details>
<summary>5. Why should you always run `npm run preview` before deploying?</summary>

`vite dev` serves unbundled ESM in development mode, whereas `vite build` runs Rolldown minification, tree-shaking, chunk splitting, and `NODE_ENV=production` React builds. `vite preview` lets you test the exact production output locally.

</details>

<details>
<summary>6. How do you configure `server.proxy` and why is it useful?</summary>

In `vite.config.ts`, `server.proxy: { "/api": "http://localhost:3000" }` forwards `/api` requests from the Vite dev server to your local backend, avoiding CORS errors during development.

</details>

<details>
<summary>7. How does React Compiler 1.0 integrate with Vite?</summary>

You add `babel-plugin-react-compiler` inside `@vitejs/plugin-react`'s `babel.plugins` array in `vite.config.ts`. Vite runs the compiler during module transformation.

</details>

<details>
<summary>8. How does Vitest reuse Vite's configuration?</summary>

Vitest uses Vite's plugin pipeline and `vite.config.ts` (directly or via `mergeConfig`), so path aliases (`@/`), JSX transforms, and environment settings stay consistent between dev, build, and tests.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a Dev API Proxy in `vite.config.ts`</summary>

Configure Vite so `/api` proxies to `http://localhost:4000` with `changeOrigin: true`:

```ts
// Solution
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      "/api": {
        target: "http://localhost:4000",
        changeOrigin: true,
      },
    },
  },
});
```

</details>

<details>
<summary>Exercise 2 (Easy): Read a Typed `VITE_` Environment Variable</summary>

Define `VITE_APP_NAME` in `src/vite-env.d.ts` and read it safely:

```ts
// src/vite-env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_NAME: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}

// Usage
export const appName = import.meta.env.VITE_APP_NAME ?? "React App";
```

</details>

<details>
<summary>Exercise 3 (Medium): Enable React Compiler 1.0 in `vite.config.ts`</summary>

Update `vite.config.ts` to enable `babel-plugin-react-compiler` and native `tsconfigPaths`:

```ts
// Solution
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: ["babel-plugin-react-compiler"],
      },
    }),
  ],
  resolve: {
    tsconfigPaths: true,
  },
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Split a Mixed File for Fast Refresh & Layer Hygiene</summary>

A file `ProductCard.tsx` exports both `export const TAX_RATE = 0.08` and `export function ProductCard()`. Split it into layered files:

```ts
// features/products/domain/pricing.ts
export const TAX_RATE = 0.08;
export const withTax = (price: number): number => price * (1 + TAX_RATE);
```

```tsx
// features/products/ui/ProductCard.tsx
interface ProductCardProps {
  name: string;
  formattedTotal: string;
}

export function ProductCard({ name, formattedTotal }: ProductCardProps) {
  return (
    <article>
      <h3>{name}</h3>
      <p>{formattedTotal}</p>
    </article>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Configure Vitest to Share `vite.config.ts`</summary>

Write `vitest.config.ts` that merges `vite.config.ts` and sets `jsdom` + `setupFiles`:

```ts
// Solution
import { defineConfig, mergeConfig } from "vitest/config";
import viteConfig from "./vite.config";

export default mergeConfig(
  viteConfig,
  defineConfig({
    test: {
      environment: "jsdom",
      globals: false,
      setupFiles: ["./src/test-setup.ts"],
    },
  }),
);
```

</details>

<details>
<summary>Exercise 6 (Hard): Manual Vendor Chunking in Rolldown (`vite build`)</summary>

Configure `build.rolldownOptions.output.manualChunks` so `react` and `react-dom` build into a `react-vendor` chunk:

```ts
// Solution (vite.config.ts excerpt)
export default defineConfig({
  build: {
    rolldownOptions: {
      output: {
        manualChunks(id) {
          if (id.includes("node_modules/react/") || id.includes("node_modules/react-dom/")) {
            return "react-vendor";
          }
        },
      },
    },
  },
});
```

</details>

---

**Navigation:** [← Previous: Node.js and npm](./01-node-and-npm.md) | [Module Index](./README.md) | [Next: Project Structure →](./03-project-structure.md)
