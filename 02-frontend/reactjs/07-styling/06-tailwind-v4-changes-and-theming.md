# Tailwind CSS v4: Architecture, Oxide Engine & CSS-First Theming

- **Topic**: `07-styling`
- **React version**: React 19+ (Tailwind CSS v4.x)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, `@tailwindcss/vite`
- **Bundle / compiler notes**: Eliminates `tailwind.config.js` and PostCSS in favor of native CSS `@theme` blocks and `@tailwindcss/vite`, powered by the Rust-based Oxide engine.

---

## 1. Concept Overview

Tailwind CSS v4 replaces the JavaScript-first v3 architecture (`tailwind.config.js` + `postcss.config.js` + `@tailwind` directives) with a **CSS-First Architecture** powered by **Oxide** (Rust/Lightning CSS):
- **Zero JS Config**: Design tokens live in CSS via `@theme { ... }` and emit native CSS custom properties.
- **Single Import**: `@import "tailwindcss";` replaces `@tailwind base/components/utilities;`.
- **First-Party Vite Plugin**: `@tailwindcss/vite` integrates directly into Vite 8's Rolldown pipeline without PostCSS.
- **OKLCH Color Space**: Perceptually uniform default palette for predictable contrast and smoother gradients.
- **Native Container Queries**: `@container`, `@sm:`, and `@md:` are built into core with zero plugins.

```text
Tailwind v3: tailwind.config.js ──► PostCSS ──► @tailwind directives ──► Output CSS
Tailwind v4: index.css (@import "tailwindcss"; @theme { ... }) ──► @tailwindcss/vite (Oxide) ──► Output CSS
```

In a layered React architecture, `@theme` and utility classes live strictly in `src/index.css`, `shared/ui/`, and `features/<feature>/ui/`, while theme state and `data-theme` synchronization live in `state/` and `model/`.

---

## 2. Key Mechanics & Architecture

### Vite 8 + Tailwind v4 Configuration
```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Build-time Rust Oxide scan via `@tailwindcss/vite` `transform` hook; zero runtime JS. |
| **Batching Semantics** | CSS custom properties in `@theme` update via standard DOM/CSS cascade without React re-renders. |
| **StrictMode Behavior** | Pure static CSS utilities have zero side effects across StrictMode double renders. |
| **React Compiler Impact** | Static utility `className` strings and CSS-var bindings (`bg-(--brand)`) memoize cleanly in React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Example 1: Basic — CSS-First `@theme` Tokens & OKLCH Utilities
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand: oklch(0.623 0.214 259.815);
  --color-brand-hover: oklch(0.546 0.245 262.881);
  --font-display: "Inter", sans-serif;
  --radius-card: 16px;
}
```

```tsx
// src/shared/ui/HeroCard.tsx (ui/ layer)
export function HeroCard() {
  return (
    <div className="max-w-sm rounded-(--radius-card) border border-zinc-200 bg-white p-6 shadow-lg">
      <h2 className="mb-2 font-display text-xl font-bold text-zinc-900">
        CSS-First Theming
      </h2>
      <p className="mb-4 text-sm text-zinc-600">
        Tailwind v4 emits native CSS custom properties from @theme blocks.
      </p>
      <button
        type="button"
        className="w-full rounded-lg bg-brand py-2 text-sm font-semibold text-white transition-colors hover:bg-brand-hover"
      >
        Get Started
      </button>
    </div>
  );
}
```

Output:
```html
<div class="max-w-sm rounded-(--radius-card) border border-zinc-200 bg-white p-6 shadow-lg">
  <h2 class="mb-2 font-display text-xl font-bold text-zinc-900">CSS-First Theming</h2>
  <button type="button" class="w-full rounded-lg bg-brand ...">Get Started</button>
</div>
```

### Example 2: Realistic — Layered Dark Mode (`state/` + `model/` + `ui/`)
Theme state lives in `model/`/`state/`, while `ui/` stays purely presentational.

```css
/* src/index.css */
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));

:root {
  color-scheme: light;
  --surface: oklch(1 0 0);
  --ink: oklch(0.15 0 0);
  --subtle: oklch(0.9 0 0);
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --surface: oklch(0.18 0.02 260);
  --ink: oklch(0.98 0 0);
  --subtle: oklch(0.28 0.02 260);
}

@theme inline {
  --color-surface: var(--surface);
  --color-ink: var(--ink);
  --color-subtle: var(--subtle);
}
```

```tsx
// src/features/telemetry/ui/TelemetryCard.tsx (pure ui/ — props in, events out)
export interface TelemetryCardProps {
  isDark: boolean;
  onToggleTheme: () => void;
}

export function TelemetryCard({ isDark, onToggleTheme }: TelemetryCardProps) {
  return (
    <div className="rounded-xl border border-subtle bg-surface p-6 text-ink shadow-md transition-colors">
      <div className="mb-4 flex items-center justify-between">
        <span className="text-sm font-bold">System Telemetry</span>
        <button
          type="button"
          onClick={onToggleTheme}
          className="rounded-md border border-subtle px-2.5 py-1 text-xs font-medium"
        >
          {isDark ? "Light" : "Dark"}
        </button>
      </div>
      <p className="text-xs opacity-70">
        Active Mode: <span className="font-mono font-bold">{isDark ? "DARK" : "LIGHT"}</span>
      </p>
    </div>
  );
}
```

### Example 3: Edge Case — Built-In `@container` Queries
```tsx
// src/features/compute/ui/NodeCard.tsx
export function NodeCard() {
  return (
    <div className="@container max-w-xl rounded-2xl border p-4">
      <div className="flex flex-col justify-between gap-4 @sm:flex-row @sm:items-center">
        <div>
          <h4 className="text-base font-bold text-zinc-900">Cloud Enterprise Node</h4>
          <p className="text-xs text-zinc-500">High-memory compute instance</p>
        </div>
        <button type="button" className="rounded bg-zinc-900 px-3 py-1.5 text-xs font-semibold text-white">
          Deploy
        </button>
      </div>
    </div>
  );
}
```

### Example 4: Failure Mode & Fix — Legacy v3 Config & PostCSS Leftovers
```text
❌ WRONG: Keeping tailwind.config.js + postcss.config.js alongside @tailwindcss/vite
   Result: Dual compilation passes or ignored JS theme tokens.

✅ FIX:
1. Delete tailwind.config.js and postcss.config.js.
2. Remove postcss / autoprefixer / @tailwindcss/container-queries from package.json.
3. Move custom tokens into @theme { ... } in src/index.css.
```

### Example 5: Modern React 19 — Dynamic Progress Bar via CSS Var Utility
`model/` supplies `percent`; `ui/` binds `--pct` to `w-(--pct)`.

```tsx
import type { CSSProperties } from "react";

export interface MigrationProgressProps {
  percent: number;
  onStep: (delta: number) => void;
}

export function MigrationProgress({ percent, onStep }: MigrationProgressProps) {
  const safe = Math.max(0, Math.min(100, percent));
  return (
    <div className="max-w-sm space-y-3 rounded-xl border p-4">
      <div className="flex justify-between text-xs font-semibold">
        <span>Migration Progress</span>
        <span>{safe}%</span>
      </div>
      <div className="h-2.5 w-full overflow-hidden rounded-full bg-zinc-100">
        <div
          style={{ "--pct": `${safe}%` } as CSSProperties}
          className="h-full w-(--pct) bg-indigo-600 transition-[width] duration-300"
        />
      </div>
      <div className="flex gap-2">
        <button type="button" onClick={() => onStep(-10)} className="rounded border px-2 py-1 text-xs">-10%</button>
        <button type="button" onClick={() => onStep(10)} className="rounded border px-2 py-1 text-xs">+10%</button>
      </div>
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Keeping `tailwind.config.js` in v4** | v4 ignores JS config files by default. | Migrate tokens to CSS `@theme { ... }`. |
| **Using `@tailwind base;` directives** | Deprecated v3 syntax causes CSS build errors. | Use `@import "tailwindcss";`. |
| **Running PostCSS in Vite 8 projects** | Bypasses native `@tailwindcss/vite` speedups. | Use `tailwindcss()` from `@tailwindcss/vite`. |
| **Installing `@tailwindcss/container-queries`** | Container queries are built into Tailwind v4 core. | Use `@container` and `@sm:`/`@md:` directly. |
| **Using `@theme` instead of `@theme inline` for CSS-var aliases** | `@theme` expects static values; referencing `var(--x)` requires `@theme inline`. | Wrap dynamic theme aliases in `@theme inline { ... }`. |
| **Holding theme `useState` inside `ui/` cards** | Violates `ui/` layer separation. | Keep theme state in `state/` + `model/`, pass props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

1. `@tailwindcss/vite` hooks into Vite 8's Rolldown `transform` pipeline.
2. Oxide scans `.tsx` and `.html` files in parallel native threads, tokenizing utility candidates.
3. `@theme` variables emit directly into `:root` inside `@layer theme`, while utilities emit inside `@layer utilities`.
4. React receives plain static strings in `className` with zero runtime overhead.

---

## 6. Performance, Bundling & React Compiler

- **Build speed**: 5x–10x faster full production builds and sub-10ms HMR in Vite 8 compared to v3 + PostCSS.
- **Zero JS runtime**: All `@theme` tokens and utilities live in static, cacheable CSS.
- **React Compiler 1.0**: Static Tailwind class strings require zero manual `useMemo`.

---

## 7. Accessibility (a11y) & Usability

- **OKLCH perceptual uniformity**: Equal lightness (`L`) values across different hues produce consistent perceived contrast, making WCAG 2.2 AA/AAA palette engineering reliable.
- **Focus rings**: Pair interactive elements with `focus-visible:outline-2 focus-visible:outline-offset-2`.

---

## 8. Testing & Verification Patterns

```tsx
// src/shared/ui/HeroCard.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { HeroCard } from "./HeroCard";

describe("HeroCard", () => {
  it("renders title and action button with Tailwind v4 classes", () => {
    render(<HeroCard />);
    expect(screen.getByText("CSS-First Theming")).toBeInTheDocument();
    expect(screen.getByRole("button", { name: "Get Started" })).toHaveClass("bg-brand");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | Tailwind v3 (`tailwind.config.js`, PostCSS, `@tailwind` directives). | Upgrade with `npx @tailwindcss/upgrade`. |
| **React 19** | Tailwind v4 (`@tailwindcss/vite`, `@theme`, OKLCH, native `@container`). | Remove PostCSS and JS config files. |

---

## 10. Security & Hardening

1. **Strict CSP**: External compiled `.css` requires zero `'unsafe-inline'` rules (`style-src 'self'`).
2. **Validate dynamic CSS vars**: Sanitize any user-derived color/width values in `domain/` before binding `style={{ "--var": val }}`.

---

## 11. Real-World Case Study

A 60-package React design-system monorepo migrated from Tailwind v3 to v4:
- Deleted 45 `tailwind.config.js` files and consolidated tokens into one shared `@theme` CSS package.
- CI build time dropped from 3m 42s to **28 seconds**, and CSS payload shrank by 18%.

---

## 12. Interview Q&A

<details>
<summary>1. What are the core architectural changes in Tailwind CSS v4?</summary>

CSS-first configuration via `@theme` (no `tailwind.config.js`), the Rust-based Oxide engine, a single `@import "tailwindcss";` directive, native `@tailwindcss/vite` integration, OKLCH default palettes, and built-in `@container` queries.
</details>

<details>
<summary>2. What is the difference between `@theme` and `@theme inline`?</summary>

`@theme` defines concrete design tokens and emits `:root` CSS variables directly. `@theme inline` tells Tailwind to inline references to existing runtime CSS variables (`--color-surface: var(--surface)`) so theme overrides on `[data-theme="dark"]` propagate dynamically.
</details>

<details>
<summary>3. Why does Tailwind v4 use OKLCH instead of sRGB hex by default?</summary>

OKLCH is perceptually uniform: lightness (`L`), chroma (`C`), and hue (`H`) are decoupled so colors with the same lightness value share consistent perceived brightness and contrast across hues.
</details>

<details>
<summary>4. How do you bind a React-computed value to a Tailwind v4 utility?</summary>

Set a CSS custom property via `style={{ "--pct": `${value}%` }}` and reference it with Tailwind v4's parenthesized variable syntax: `w-(--pct)` or `bg-(--brand)`.
</details>

<details>
<summary>5. Do you need `@tailwindcss/container-queries` in Tailwind v4?</summary>

No. Container queries are built into core (`@container` on the parent, `@sm:`, `@md:`, `@lg:` on children).
</details>

<details>
<summary>6. How do you configure `dark:` to respond to `[data-theme="dark"]` in v4?</summary>

Add `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));` in your main CSS file.
</details>

<details>
<summary>7. Does Tailwind v4 require PostCSS in a Vite 8 project?</summary>

No. Install `@tailwindcss/vite` and register `tailwindcss()` in `vite.config.ts`; `postcss.config.js` is not needed.
</details>

<details>
<summary>8. How do you migrate an existing Tailwind v3 codebase to v4?</summary>

Run `npx @tailwindcss/upgrade` to convert `tailwind.config.js` to `@theme`, replace `@tailwind` directives with `@import "tailwindcss";`, and switch Vite to `@tailwindcss/vite`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Custom Font & Radius in `@theme`</summary>

```css
@import "tailwindcss";
@theme {
  --font-brand: "Poppins", sans-serif;
  --radius-card: 20px;
}
```
```tsx
export function BrandBox({ children }: { children: React.ReactNode }) {
  return <div className="rounded-(--radius-card) border p-4 font-brand">{children}</div>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): OKLCH Brand Scale</summary>

```css
@theme {
  --color-primary-500: oklch(0.65 0.22 250);
  --color-primary-600: oklch(0.55 0.24 250);
  --color-primary-700: oklch(0.45 0.26 250);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Adaptive `@container` User Badge</summary>

```tsx
export function UserBadge({ name, role }: { name: string; role: string }) {
  return (
    <div className="@container max-w-sm rounded-xl border p-3">
      <div className="flex flex-col items-center gap-3 @sm:flex-row">
        <div className="flex size-10 items-center justify-center rounded-full bg-indigo-600 font-bold text-white">
          {name.charAt(0)}
        </div>
        <div className="text-center @sm:text-left">
          <p className="text-sm font-bold">{name}</p>
          <p className="text-xs text-zinc-500">{role}</p>
        </div>
      </div>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `@theme inline` Dark Mode Token Mapping</summary>

```css
:root { --surface: oklch(1 0 0); }
[data-theme="dark"] { --surface: oklch(0.16 0 0); }
@theme inline { --color-surface: var(--surface); }
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Multi-Tenant Brand Switcher (`model/` + `ui/`)</summary>

```tsx
// ui/TenantPreview.tsx (pure presentational)
import type { CSSProperties } from "react";

export type Tenant = "emerald" | "indigo" | "violet";
const TENANT_COLORS: Record<Tenant, string> = {
  emerald: "oklch(0.6 0.2 150)",
  indigo: "oklch(0.6 0.2 260)",
  violet: "oklch(0.6 0.2 300)",
};

export function TenantPreview({ tenant, onSelect }: { tenant: Tenant; onSelect: (t: Tenant) => void }) {
  return (
    <div style={{ "--brand": TENANT_COLORS[tenant] } as CSSProperties} className="max-w-sm space-y-4 rounded-2xl border p-6">
      <div className="flex gap-2">
        {(["emerald", "indigo", "violet"] as const).map((t) => (
          <button key={t} type="button" onClick={() => onSelect(t)} className="rounded border px-2 py-1 text-xs">
            {t}
          </button>
        ))}
      </div>
      <button type="button" className="w-full rounded bg-(--brand) py-2 text-xs font-bold text-white">
        Action ({tenant})
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Vite 8 + Tailwind v4 Upgrade Commands</summary>

```bash
npx @tailwindcss/upgrade
npm uninstall postcss autoprefixer @tailwindcss/container-queries
npm install tailwindcss @tailwindcss/vite
```
</details>

---

**Navigation:** [← Previous: Styling Approaches Compared](./05-styling-approaches-compared.md) | [Module Index](./README.md) | [Next: Zero-Runtime CSS-in-JS →](./07-css-in-js-status-zero-runtime.md)
