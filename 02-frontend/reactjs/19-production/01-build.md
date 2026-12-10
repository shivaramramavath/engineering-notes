# Production Builds (Vite 8.4 & Rolldown)

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 uses Rolldown (Rust) for unified bundling, tree-shaking, and chunk splitting; React Compiler 1.0 runs at transform time to emit auto-memoized JSX and callbacks.

---

## 1. Concept Overview

Source files—TypeScript, JSX, Tailwind CSS v4, and hundreds of ESM modules—are not what browsers run in production. A **production build** compiles, bundles, tree-shakes, minifies, and content-hashes your application into static files inside `dist/`.

Because `vite` (dev server) serves unbundled native ESM while `vite build` bundles with Rolldown and switches React to production mode, bugs can appear *only* in production (missing `base` paths, broken dynamic chunks, or stripped dev checks). Always verify `dist/` with `vite preview` and E2E tests before shipping.

```mermaid
flowchart LR
    Src["src/ (TSX + React Compiler 1.0)"] --> TSC["tsc -b (Typecheck)"]
    TSC --> Vite["vite build (Rolldown)"]
    Vite --> Dist["dist/ (Hashed JS/CSS + index.html)"]
    Vite --> Maps["*.js.map (sourcemap: 'hidden')"]
    Maps --> Telemetry["Upload to TelemetryPort / Sentry, then delete"]
```

---

## 2. Key Mechanics & Architecture

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "eslint ."
  }
}
```

Vite **strips types** via Rolldown/Oxc without type-checking; chaining `tsc -b && vite build` ensures type errors fail the build. During `vite build`:
1. React Compiler 1.0 transforms components/hooks for automatic memoization.
2. Rolldown resolves the module graph, splits dynamic `import()` routes into lazy chunks, and tree-shakes unused exports.
3. CSS (including Tailwind v4) and JS are minified and content-hashed (`assets/index-a1b2c3d4.js`).
4. `public/` files are copied untouched (not hashed), while imported assets are hashed or inlined under `assetsInlineLimit`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Offline build-time (`tsc -b && vite build`); zero runtime overhead in the browser |
| **Batching Semantics** | Production React build removes dev-only warnings and uses optimized fiber reconciliation |
| **StrictMode Behavior** | `<StrictMode>` double-invocations are stripped in production builds automatically |
| **React Compiler Impact** | Compiler 1.0 emits memoization cache slots (`useMemoCache`) directly into built JS chunks |

---

## 3. Real-World Code Examples

### Basic: Production `vite.config.ts` with Hidden Source Maps & Subpath `base`

```ts
// vite.config.ts
import { execSync } from "node:child_process";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

const commitSha = process.env.GITHUB_SHA ?? execSync("git rev-parse --short HEAD").toString().trim();

export default defineConfig({
  base: "/",
  plugins: [react({ babel: { plugins: ["babel-plugin-react-compiler"] } })],
  define: {
    __APP_VERSION__: JSON.stringify(commitSha),
  },
  build: {
    outDir: "dist",
    target: "es2022",
    sourcemap: "hidden",
    chunkSizeWarningLimit: 500,
    assetsInlineLimit: 4096,
  },
});
```

### Realistic: Layered Version Stamping (`domain/` + `model/` + `ui/`)

```ts
// src/features/release/domain/releaseInfo.ts (pure TS)
export interface ReleaseInfo {
  readonly version: string;
  readonly mode: string;
}

export function formatReleaseLabel(info: ReleaseInfo): string {
  return `v${info.version} (${info.mode})`;
}
```

```ts
// src/features/release/model/useReleaseInfoViewModel.ts
import { formatReleaseLabel } from "../domain/releaseInfo";

export function useReleaseInfoViewModel() {
  const label = formatReleaseLabel({
    version: __APP_VERSION__,
    mode: import.meta.env.MODE,
  });
  return { label };
}
```

```tsx
// src/features/release/ui/VersionBadgeView.tsx (strictly presentational)
export interface VersionBadgeViewProps {
  readonly label: string;
}

export function VersionBadgeView({ label }: VersionBadgeViewProps) {
  return (
    <span className="text-xs text-slate-500" aria-label="Application version">
      {label}
    </span>
  );
}
```

### Edge Case: Subpath Deployment (`base` + Router `basename`)

```ts
// If deployed to https://example.com/portal/, set base: "/portal/" in vite.config.ts
import { createBrowserRouter } from "react-router";

export const router = createBrowserRouter(routes, {
  basename: import.meta.env.BASE_URL,
});
```

### Failure Mode & Fix: Public Source Maps Exposing Source Code

```text
# Bad: sourcemap: true emits //# sourceMappingURL=index-a1b2c3d4.js.map
# Fix: sourcemap: "hidden" -> upload .map files to error monitoring, then delete from dist/
rm -f dist/assets/*.map
```

### Modern React 19: Preloading Critical Assets

```tsx
// React 19 native resource preloading in root shell
import { preinit, preload } from "react-dom";

export function preloadCriticalFonts() {
  preload("/fonts/inter-var.woff2", { as: "font", type: "font/woff2", crossOrigin: "anonymous" });
  preinit("/styles/critical.css", { as: "style" });
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Running `vite build` without `tsc -b` | Vite transpiles TS without type-checking | Chain `tsc -b && vite build` in `package.json` |
| Using `npm install` in CI/Docker | Mutates lockfile; non-reproducible builds | Always use `npm ci` with a committed lockfile |
| Setting `sourcemap: true` in prod | Publishes readable original source to everyone | Use `sourcemap: "hidden"`, upload to monitor, delete `.map` |
| Using `vite preview` in production | Lacks compression, security headers, and scale | Serve `dist/` via CDN, static host, or Nginx |
| Hardcoding `/` when hosted at `/app/` | Assets 404 on subpath deployments | Set `base: "/app/"` and `basename: import.meta.env.BASE_URL` |
| Importing `__APP_VERSION__` in `ui/` | Couples presentational view to build globals | Format in `domain/`/`model/` and pass `label` prop to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

In production (`NODE_ENV=production`), `react-dom` disables development-only Fiber checks: `debugSource`, component stack warnings, prop-type shims, and `<StrictMode>` double-renders are eliminated. React Compiler 1.0 lowers JSX and hook data-flow into HIR (High-level Intermediate Representation) and inserts `c = _c(N)` memoization arrays inside component functions, shrinking runtime re-render work without manual `useMemo`.

---

## 6. Performance, Bundling & React Compiler

- **Rolldown speed & tree-shaking**: Vite 8.4's Rust-based Rolldown bundler unifies dev/prod resolution and aggressively drops unused exports from barrel files when `sideEffects: false` is respected.
- **Chunk budgets**: Monitor `chunkSizeWarningLimit` and split heavy routes via `React.lazy()` (see [Code Splitting](../14-performance/03-code-splitting-and-lazy-loading.md) and [Bundle Optimization](../14-performance/05-bundle-optimization.md)).
- **Verify output**: Inspect `dist/` for leaked secrets (`grep -r "sk_live" dist/`) and confirm no `.map` files remain after upload.

---

## 7. Accessibility (a11y) & Usability

- Ensure `VersionBadgeView` uses readable contrast (`>= 4.5:1`) and an `aria-label` so support staff and screen-reader users can read the deployed build SHA.
- Never let chunk-loading failures leave users on a blank screen—pair lazy routes with a recoverable Error Boundary (see [06 — Error Monitoring & Logging](./06-error-monitoring-and-logging.md)).

---

## 8. Testing & Verification Patterns

```ts
// src/features/release/domain/releaseInfo.test.ts
import { describe, expect, it } from "vitest";
import { formatReleaseLabel } from "./releaseInfo";

describe("formatReleaseLabel", () => {
  it("formats version and mode cleanly", () => {
    expect(formatReleaseLabel({ version: "a1b2c3d", mode: "production" })).toBe("va1b2c3d (production)");
  });
});
```

```bash
# Post-build verification commands
npm run build
ls dist/assets/*.map 2>$null   # should return nothing after sourcemap cleanup
npm run preview                # verify deep links & lazy chunks locally
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Webpack 4/5 + CRA (`react-scripts build`) | Migrate to Vite 8.4 + `tsc -b && vite build` |
| **React 18** | Vite 4–6 (Rollup) + manual `useMemo`/`useCallback` | Upgrade to Vite 8.4 (Rolldown); remove legacy Rollup hacks |
| **React 19** | React Compiler 1.0 auto-memoization + `preload`/`preinit` | Enable `babel-plugin-react-compiler` and drop redundant `useMemo` |

---

## 10. Security & Hardening

- **Hidden Source Maps**: `sourcemap: "hidden"` gives readable stack traces in your telemetry tool without exposing proprietary code or comments to browsers.
- **Reproducibility**: Pin Node via `.nvmrc` across local, CI, and Docker; commit `package-lock.json` and run `npm ci`.
- **Secret Scan**: Run a post-build grep on `dist/` in CI to guarantee zero private keys entered the bundle.

---

## 11. Real-World Case Study

A fintech team shipped a Vite build where `tsc` was only run in IDE editors. A refactoring mismatch in an API DTO slipped past `vite build` (which only strips types) and crashed in production. Chaining `tsc -b && vite build` and enforcing `sourcemap: "hidden"` + commit-SHA version stamping in `VersionBadgeView` eliminated untyped builds and cut incident triage time in half.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `vite build` succeed even when TypeScript errors exist?</summary>

Vite transpiles TypeScript to JavaScript by stripping type annotations; it does not run the TypeScript type-checker. You must run `tsc -b` before `vite build`.
</details>

<details>
<summary>2. What is the difference between `sourcemap: true` and `sourcemap: "hidden"`?</summary>

`true` emits `.map` files and adds `//# sourceMappingURL=...` comments so browsers download them. `"hidden"` emits `.map` files without the comment so you can upload them to Sentry and delete them from `dist/`.
</details>

<details>
<summary>3. How do `public/` assets differ from imported assets in Vite?</summary>

Imported assets are processed, content-hashed, and eligible for immutable caching and inlining. `public/` files are copied verbatim without hashes and keep fixed URLs.
</details>

<details>
<summary>4. Why should you never use `npm install` in CI or Docker builds?</summary>

`npm install` can update dependencies and modify `package-lock.json`, breaking reproducibility. `npm ci` installs exact lockfile versions and fails if `package.json` and the lockfile are out of sync.
</details>

<details>
<summary>5. What causes a blank page with 404s on every JS file after deploying a Vite app?</summary>

A mismatched `base` path in `vite.config.ts` when deploying under a subpath (e.g., `/app/` instead of `/`). Both Vite's `base` and the router's `basename` must match.
</details>

<details>
<summary>6. Why is `vite preview` unsuitable as a production server?</summary>

`vite preview` is a local verification server without production-grade caching headers, TLS termination, security headers, or horizontal scaling.
</details>

<details>
<summary>7. How does React Compiler 1.0 affect production bundles?</summary>

It analyzes component and hook data flow at build time and inserts automatic memoization, reducing runtime re-renders without requiring manual `useMemo`/`useCallback`.
</details>

<details>
<summary>8. Why stamp builds with the Git commit SHA instead of only `package.json` version?</summary>

`package.json` versions often stay static across multiple deploys. The commit SHA uniquely identifies the exact code in every build for error monitoring and rollbacks.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure `package.json` scripts for type-checked builds</summary>

```json
{
  "scripts": {
    "typecheck": "tsc -b --noEmit",
    "build": "tsc -b && vite build",
    "preview": "vite preview --port 4173"
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Configure `vite.config.ts` for `/portal/` subpath deployment</summary>

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  base: "/portal/",
  plugins: [react()],
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Create a layered `VersionBadgeView` and `useReleaseInfoViewModel`</summary>

```tsx
// domain/release.ts
export const formatVersion = (sha: string, env: string) => `${sha.slice(0, 7)}-${env}`;

// ui/VersionBadgeView.tsx
export function VersionBadgeView({ versionText }: { readonly versionText: string }) {
  return <footer className="text-xs text-neutral-500">Build: {versionText}</footer>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a post-build Node script to verify no `.map` files remain in `dist/`</summary>

```ts
import { readdirSync } from "node:fs";
import { join } from "node:path";

const assets = readdirSync(join(process.cwd(), "dist", "assets"));
const maps = assets.filter((f) => f.endsWith(".map"));
if (maps.length > 0) {
  throw new Error(`Public source maps found in dist/assets: ${maps.join(", ")}`);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Configure React Compiler 1.0 with Vite 8.4 and conditional `__APP_VERSION__`</summary>

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig(({ mode }) => ({
  plugins: [react({ babel: { plugins: ["babel-plugin-react-compiler"] } })],
  define: {
    __APP_VERSION__: JSON.stringify(process.env.GITHUB_SHA ?? `local-${mode}`),
  },
  build: { sourcemap: "hidden", target: "es2022" },
}));
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest unit test verifying `formatReleaseLabel` handles short SHAs</summary>

```ts
import { describe, expect, it } from "vitest";
import { formatReleaseLabel } from "./releaseInfo";

describe("formatReleaseLabel", () => {
  it("formats commit SHA and environment", () => {
    expect(formatReleaseLabel({ version: "9f8e7d6", mode: "staging" })).toBe("v9f8e7d (staging)");
  });
});
```
</details>

---

**Navigation:** [← Previous: 00 — Environment Variables](./00-environment-variables.md) | [Module Index](./README.md) | [Next: 02 — Deployment →](./02-deployment.md)
