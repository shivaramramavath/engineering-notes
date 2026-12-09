# Bundle Optimization

- **Topic**: `14-performance`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4 (Rolldown), TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 uses **Rolldown** (Rust-based unified bundler) for fast tree-shaking and chunking; Tailwind CSS v4 (`@tailwindcss/vite`) automatically scans and ships only used utility classes.

---

## 1. Concept Overview

Every kilobyte of JavaScript shipped to the browser must be **downloaded, parsed, compiled, and executed**. On mid-range mobile devices, JavaScript parse and execution time often dominates download time, hurting both **LCP** and **INP**. While [code splitting](./03-code-splitting-and-lazy-loading.md) defers chunks, **bundle optimization** eliminates unnecessary bytes altogether.

```text
1. Analyze first       rollup-plugin-visualizer treemap (find the 30–60% giant blocks)
2. Ship less JS        ESM named imports, lighter alternatives, native Web APIs
3. Enable tree-shaking ES modules, "sideEffects": false, avoid barrel-file bloat
4. Optimize non-JS     AVIF/WebP images, subset WOFF2 fonts, Tailwind v4 CSS
5. Enforce a budget    CI size checks on every PR
```

In a layered architecture, keeping `domain/` pure TypeScript (e.g., native `Intl` formatters or `zod/mini` instead of heavy runtime libraries) keeps core business logic tiny and tree-shakeable.

---

## 2. Key Mechanics & Architecture

### Analyzing Before Optimizing

Never guess what is inflating your bundle—visualize the production build:

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    react(),
    visualizer({ filename: "stats.html", gzipSize: true, brotliSize: true, template: "treemap" }),
  ],
  build: {
    target: "es2022",
    chunkSizeWarningLimit: 350,
  },
});
```

Look for three things in `stats.html`:
1. **Giant rectangles**: One forgotten date, icon, or charting library often accounts for half the bundle.
2. **Duplicate package versions**: Run `npm ls <pkg>` and `npm dedupe`.
3. **Chunk placement**: Heavy features accidentally imported statically into the entry chunk.

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Build-time static analysis (ESM `import`/`export` graph, dead-code elimination, minification). |
| **Batching Semantics** | N/A (build-time artifact generation); runtime impact is faster script parse/eval before React mounts. |
| **StrictMode Behavior** | `<StrictMode>` is tree-shaken or minimal in production builds (`NODE_ENV === "production"`). |
| **React Compiler Impact** | React Compiler 1.0 adds small inline `_c()` cache checks at build time; pairing it with tree-shaking removes unused manual memoization helpers. |

---

## 3. Real-World Code Examples

### Replacing Heavy Dependencies with Native Web APIs (`domain/` & `shared/utils/`)

| Heavy Dependency | Lighter / Native Replacement |
| :--- | :--- |
| `moment` (non-tree-shakeable) | Native `Intl.DateTimeFormat` / `Intl.RelativeTimeFormat`, or `date-fns` |
| `import _ from "lodash"` | `import { debounce } from "lodash-es"` or a 10-line helper |
| `uuid` | Native `crypto.randomUUID()` |
| `axios` for basic JSON calls | Native `fetch` + typed `ApiClient` wrapper in `api/` |
| Full icon pack namespace import | Named ESM imports (`import { Search } from "lucide-react"`) |

```ts
// src/shared/utils/formatters.ts (Zero external bytes — uses native Intl)
const currencyFmt = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

const dateFmt = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
});

export const formatCurrency = (amount: number): string => currencyFmt.format(amount);
export const formatDate = (date: Date): string => dateFmt.format(date);
```

### Guarding Dev-Only Tooling

```tsx
// src/app/DevToolsGate.tsx
import { lazy, Suspense } from "react";

const ReactQueryDevtools = import.meta.env.DEV
  ? lazy(() =>
      import("@tanstack/react-query-devtools").then((m) => ({
        default: m.ReactQueryDevtools,
      }))
    )
  : () => null;

export function DevToolsGate() {
  if (!import.meta.env.DEV) return null;
  return (
    <Suspense fallback={null}>
      <ReactQueryDevtools initialIsOpen={false} />
    </Suspense>
  );
}
```

### Optimizing LCP Images in `ui/`

```tsx
// src/features/marketing/ui/HeroBanner.tsx (UI ONLY)
export interface HeroBannerProps {
  title: string;
  alt: string;
}

export function HeroBanner({ title, alt }: HeroBannerProps) {
  return (
    <section>
      <h1>{title}</h1>
      <img
        src="/hero-800.avif"
        srcSet="/hero-400.avif 400w, /hero-800.avif 800w, /hero-1600.avif 1600w"
        sizes="(min-width: 768px) 50vw, 100vw"
        width={1600}
        height={900}
        fetchPriority="high"
        alt={alt}
      />
    </section>
  );
}
```

```text
Output (Vite production build verification):
`import.meta.env.DEV` branches are statically replaced with `false` and dead-code eliminated by Rolldown.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Default/namespace imports (`import _ from "lodash"`)** | Pulls the entire library into the bundle; prevents tree-shaking. | Use ESM builds (`lodash-es`) with named imports or native APIs. |
| **Deep barrel files (`index.ts` re-exporting everything)** | Can force bundlers to retain modules with top-level side effects. | Import directly from specific feature files or mark `"sideEffects": false`. |
| **CommonJS (`require`) dependencies** | CommonJS cannot be statically tree-shaken. | Prefer ESM-first packages; check `stats.html` after installing. |
| **Lazy-loading the LCP hero image (`loading="lazy"`)** | Delays discovery and fetching of the most important above-the-fold image. | Omit `loading="lazy"` on the LCP image and set `fetchPriority="high"`. |
| **Dynamic Tailwind class concatenation (`` `bg-${color}-500` ``)** | Tailwind's static scanner misses dynamic strings, dropping styles or forcing safelists. | Map variants to complete static class strings. |
| **Shipping public source maps** | Exposes proprietary source code in production DevTools. | Upload source maps privately to error monitoring; disable public `.map` serving. |

---

## 5. React Internals: Beneath the Abstraction

- **Production React Build**: Setting `NODE_ENV=production` (automatic in `vite build`) strips React's dev warnings, prop/key checks, and `<Profiler>` internals, dramatically shrinking `react-dom` and speeding up Fiber traversal.
- **Zod v4 Tree-Shaking**: When using Zod v4 in `domain/`, `zod/mini` provides a functional tree-shakeable API for bundle-sensitive client apps.

---

## 6. Performance, Bundling & React Compiler

- **Rolldown in Vite 8.4**: Unifies dev/build module resolution and performs fast scope-hoisting and tree-shaking.
- **Brotli + Long-Term Chunk Caching**: Serve `.js`/`.css` assets with `content-encoding: br` and `Cache-Control: public, max-age=31536000, immutable` so stable vendor chunks stay cached across app deploys.
- **Fonts**: Self-host subsetted **WOFF2** fonts with `font-display: swap` and preload only 1–2 critical font weights (prefer variable fonts).

---

## 7. Accessibility (a11y) & Usability

- **Reserve Media Dimensions**: Always include `width` and `height` (or CSS `aspect-ratio`) on `<img>` and `<video>` elements so layout does not jump (CLS ≤ 0.1) for keyboard and screen-reader users.
- **Reduced Motion**: Prefer lightweight CSS transitions (`transform`, `opacity`) respecting `@media (prefers-reduced-motion: reduce)` instead of shipping heavy JS animation engines for simple fades.

---

## 8. Testing & Verification Patterns

```ts
// src/shared/utils/formatters.test.ts
import { describe, expect, it } from "vitest";
import { formatCurrency } from "./formatters";

describe("formatCurrency", () => {
  it("formats USD amounts using native Intl", () => {
    expect(formatCurrency(1299.5)).toBe("$1,299.50");
  });
});
```

Verify bundle constraints in CI:

```bash
npm run build
npx depcheck
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Tooling Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **CRA / Webpack 4 (React 17)** | Slow builds; manual `craco` config for analyzer/tree-shaking | Migrate to Vite 8.4 (Rolldown) for native ESM tree-shaking. |
| **Vite 4–6 (React 18)** | Rollup + esbuild dual pipeline | Standardize on ESM dependencies and `rollup-plugin-visualizer`. |
| **Vite 8.4 (React 19.3)** | Rolldown unified Rust bundler + React Compiler 1.0 + Tailwind v4 | Faster builds, native `tsconfigPaths`, and smaller zero-runtime styling. |

---

## 10. Security & Hardening

- **Audit Third-Party Scripts**: Analytics, chat widgets, and tag managers often outweigh your own bundle and execute arbitrary JS on your origin. Load non-essential scripts with `defer`/`async`, audit regularly, and enforce a strict CSP.
- **Dependency Hygiene**: Fewer third-party packages means a smaller supply-chain attack surface (`npm audit`, `npx depcheck`).

---

## 11. Real-World Case Study

**Scenario**: A checkout page had a 480 KB gzipped initial JS bundle and poor mobile LCP.
- **Audit**: `rollup-plugin-visualizer` showed `moment` (+ all locales), full `lodash`, and `react-icons` barrels inside the entry chunk.
- **Fix**: Replaced `moment` with native `Intl.DateTimeFormat`, swapped `lodash` for `lodash-es` named imports, switched to named `lucide-react` icons, and set a 200 KB gzipped CI budget.

---

## 12. Interview Q&A

<details>
<summary>1. What conditions are required for tree-shaking to work effectively?</summary>

Code must use ES module `import`/`export` syntax (not CommonJS `require`), imports should be named rather than dynamic namespace lookups, packages should declare `"sideEffects": false` in `package.json`, and modules must avoid top-level side effects.
</details>

<details>
<summary>2. How do you find out what is actually making your Vite bundle large?</summary>

Install `rollup-plugin-visualizer`, generate `stats.html` with `gzipSize: true` and `brotliSize: true` during `vite build`, and inspect the treemap for oversized libraries, duplicate versions, or misplaced chunks.
</details>

<details>
<summary>3. Why do barrel files (`index.ts`) sometimes hurt bundle size?</summary>

If a barrel file re-exports dozens of modules and any of them have top-level side effects (or lack `"sideEffects": false`), importing a single symbol can pull the entire barrel graph into the bundle.
</details>

<details>
<summary>4. Why is JavaScript byte-for-byte more expensive than an image of the same size?</summary>

An image is decoded off the main thread, whereas every kilobyte of JavaScript must be downloaded, parsed, compiled, and executed on the main thread—directly blocking interactivity (INP) on slower mobile CPUs.
</details>

<details>
<summary>5. How should you load the LCP hero image vs. below-the-fold images?</summary>

Never lazy-load the LCP image; give it `fetchPriority="high"`, responsive `srcSet`/`sizes`, modern AVIF/WebP formats, and explicit `width`/`height`. Use `loading="lazy"` for below-the-fold images.
</details>

<details>
<summary>6. How does `import.meta.env.DEV` prevent dev tools from shipping to production?</summary>

Vite statically replaces `import.meta.env.DEV` with `false` during `vite build`, allowing the minifier/tree-shaker to eliminate the unreachable `if (false)` branch and its imports.
</details>

<details>
<summary>7. Why should you check `npm ls <pkg>` during bundle audits?</summary>

Version mismatches between dependencies can install two copies of a large library (e.g., two versions of `date-fns` or `zod`), silently doubling its bundle footprint.
</details>

<details>
<summary>8. What is the difference between gzip and Brotli compression?</summary>

Brotli (`br`) typically achieves ~15–25% smaller payloads than gzip on text assets (JS, CSS, HTML, JSON) and is supported by all modern browsers over HTTPS.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace `lodash` Default Import with Native/ESM</summary>

Rewrite a file importing `import _ from "lodash"` for `uniq` to use native `Set` with zero dependencies.

```ts
// Solution
export function uniqueIds(ids: readonly string[]): string[] {
  return [...new Set(ids)];
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add Explicit Dimensions & Priority to a Hero Image</summary>

Fix a hero `<img>` causing CLS and slow LCP.

```tsx
// Solution
<img
  src="/banner.webp"
  width={1200}
  height={630}
  fetchPriority="high"
  alt="Product overview"
/>
```
</details>

<details>
<summary>Exercise 3 (Medium): Configure `rollup-plugin-visualizer` in `vite.config.ts`</summary>

Add the visualizer plugin only when `ANALYZE=true` is set in the environment.

```ts
// Solution
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    react(),
    process.env.ANALYZE === "true" &&
      visualizer({ filename: "stats.html", gzipSize: true, brotliSize: true }),
  ].filter(Boolean),
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Replace `moment` Relative Time with `Intl.RelativeTimeFormat`</summary>

Write a zero-dependency helper formatting day offsets.

```ts
// Solution
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });

export function formatDaysAgo(days: number): string {
  return rtf.format(-Math.abs(days), "day");
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Detect Duplicate Package Versions & Unused Deps</summary>

Write a short npm script checklist to audit duplicates and dead dependencies in CI:
```json
{
  "scripts": {
    "audit:bundle": "vite build && npx depcheck && npm ls react-dom"
  }
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Barrel Import to Direct Module Imports</summary>

Show how changing `import { StatusBadge } from "@/shared/ui"` to `@/shared/ui/StatusBadge` avoids pulling unrelated heavy widgets when `"sideEffects"` is not configured.

```ts
// Solution
// Before: import { StatusBadge } from "../ui"; // may pull ChartWidget if barrel has side effects
import { StatusBadge } from "../ui/StatusBadge";
```
</details>

---

**Navigation:** [← Previous: 04 — Virtualization](./04-virtualization.md) | [Module Index](./README.md) | [Next: 06 — Network Performance →](./06-network-performance.md)
