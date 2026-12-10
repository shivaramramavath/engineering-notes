# CSS Essentials

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Static `.css` files are bundled and minified by Vite 8 (Rolldown + Lightning CSS) with zero JS runtime cost; React Compiler 1.0 auto-memoizes JSX elements receiving static `className` strings.

---

## 1. Concept Overview

Regardless of whether a React application uses plain stylesheets, CSS Modules, Tailwind CSS v4, or a zero-runtime compiler, every styling system compiles down to standard CSS. Most "my React styles are broken" bugs are actually CSS cascade, box-model, or stacking-context bugs.

In a layered React architecture:
- **`shared/ui/`** and **`features/<feature>/ui/`** own all CSS classes, layout primitives, and visual tokens.
- **`model/`**, **`state/`**, **`api/`**, and **`domain/`** never import stylesheets or compute raw CSS strings—they pass semantic state (e.g., `status: "error"`, `progress: 75`) as props to `ui/`.

```text
Cascade Resolution Order (highest priority first):
1. !important declarations (avoid)
2. Origin & @layer order (reset < base < components < utilities)
3. Specificity (inline style > #id > .class/:pseudo/[attr] > element)
4. Source order (last declared rule wins)
```

### When to Use Plain CSS vs Scoped Approaches
- **Use global CSS** for resets, `@layer` declarations, and `:root` design tokens (custom properties).
- **Do not use global CSS** for component-specific rules; use [CSS Modules](./01-css-modules.md) or [Tailwind CSS v4](./02-tailwindcss.md) so class names cannot collide.

---

## 2. Key Mechanics & Architecture

### Box Model, Units & Modern Layout
- **Box sizing**: Always set `*, *::before, *::after { box-sizing: border-box; }` so `width` includes padding and borders.
- **Units**: Prefer `rem` for font sizes and spacing (respects user browser font settings), `100dvh` over `100vh` on mobile (accounts for collapsing toolbars), `ch` for readable line lengths (`max-width: 65ch`), and `fr` for Grid tracks.
- **Flexbox (1D)** vs **Grid (2D)**: Use Flexbox for content-driven rows/columns (toolbars, button groups) and add `min-width: 0` on flex children so long text truncates instead of overflowing. Use Grid for two-dimensional structure, e.g., `grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr))` for breakpoint-free responsive cards.
- **Stacking contexts**: `z-index` only compares elements within the same stacking context. Properties like `transform`, `opacity < 1`, and `filter` create new contexts—render overlays via Portals (`../16-advanced-react/00-portals.md`) with a named `--z-*` scale.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Browser style calculation & layout phase (outside React's render/commit phases); CSS custom properties update in the DOM during commit. |
| **Batching Semantics** | Multiple `className` or CSS variable updates in a single React render commit together in one browser style recalculation. |
| **StrictMode Behavior** | Pure CSS classes have zero side effects; double-invoked renders in dev StrictMode do not duplicate stylesheets. |
| **React Compiler Impact** | Static `className` strings are memoized automatically; avoid creating inline `style={{ ... }}` objects unless driving a dynamic CSS custom property. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Single-Class Specificity & CSS Custom Properties
Keep specificity flat `(0, 1, 0)` with single classes and pass dynamic values via CSS variables rather than inline layout rules.

```css
/* src/shared/ui/ProgressBar.css */
.progress-track {
  width: 100%;
  height: 0.5rem;
  border-radius: 9999px;
  background: var(--surface-muted, #e5e7eb);
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  width: var(--progress, 0%);
  background: var(--color-primary, #2563eb);
  transition: width 200ms ease;
}
```

```tsx
// src/shared/ui/ProgressBar.tsx (ui/ layer — props in, zero business logic)
import type { CSSProperties } from "react";
import "./ProgressBar.css";

export interface ProgressBarProps {
  percent: number;
  label: string;
}

export function ProgressBar({ percent, label }: ProgressBarProps) {
  const clamped = Math.max(0, Math.min(100, percent));
  return (
    <div
      className="progress-track"
      role="progressbar"
      aria-label={label}
      aria-valuenow={clamped}
      aria-valuemin={0}
      aria-valuemax={100}
    >
      <div
        className="progress-fill"
        style={{ "--progress": `${clamped}%` } as CSSProperties}
      />
    </div>
  );
}
```

Output:
```html
<div class="progress-track" role="progressbar" aria-label="Upload" aria-valuenow="65" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-fill" style="--progress: 65%;"></div>
</div>
```

### Example 2: Realistic — Layered Card Grid with `@layer` & Logical Properties
```css
/* src/index.css */
@layer reset, base, components, utilities;

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; line-height: 1.5; }
}

@layer components {
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
    gap: 1rem;
    padding-inline: 1rem;
  }
}
```

### Example 3: Edge Case — Flex Child Overflow & `position: sticky` Failure
A flex child with long unbroken text overflows its container unless `min-width: 0` is set. Similarly, `position: sticky` silently fails if any ancestor has `overflow: hidden` or `overflow: auto`.

```css
.toolbar-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.toolbar-title {
  flex: 1;
  min-width: 0; /* Allows flex item to shrink below intrinsic text width */
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

### Example 4: Failure Mode & Fix — Layer Violation & Inline Style Overuse
```tsx
// ❌ BAD: ui/ component derives business thresholds and hardcodes inline styles
function BadStatusPill({ latencyMs }: { latencyMs: number }) {
  const bg = latencyMs > 500 ? "#dc2626" : "#16a34a"; // business rule leaked into ui/
  return <span style={{ backgroundColor: bg, padding: "4px 8px" }}>{latencyMs}ms</span>;
}

// ✅ GOOD: domain/ computes status; ui/ maps semantic status to CSS class
// features/health/domain/latency.ts
export type LatencyStatus = "healthy" | "degraded";
export function classifyLatency(ms: number): LatencyStatus {
  return ms > 500 ? "degraded" : "healthy";
}

// features/health/ui/StatusPill.tsx
export function StatusPill({ ms, status }: { ms: number; status: LatencyStatus }) {
  return <span className={`pill pill--${status}`}>{ms}ms</span>;
}
```

### Example 5: Modern React 19 — Native `<link precedence>` & CSS Custom Properties
React 19 supports hoisting `<link rel="stylesheet" href="..." precedence="default" />` directly from components for deduplicated, ordered stylesheet loading without third-party head managers.

```tsx
export function PrintReportView({ title }: { title: string }) {
  return (
    <article className="report-shell">
      <link rel="stylesheet" href="/styles/print-report.css" precedence="medium" />
      <h1>{title}</h1>
    </article>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Fighting specificity with `!important` and `#id`** | High-specificity selectors cannot be overridden cleanly. | Use single `.class` selectors and `@layer` ordering. |
| **Putting business thresholds in `ui/` styles** | Leaks `domain/` rules into presentational components. | Compute semantic state (`"healthy" \| "degraded"`) in `domain/` or `model/`. |
| **Using `100vh` for full-height mobile layouts** | Browser address bar resizing causes layout jumps. | Use `100dvh` (dynamic viewport height). |
| **Flex children overflowing horizontally** | Default `min-width: auto` prevents shrinking below content size. | Add `min-width: 0` on the flex item. |
| **Using `style={{ ... }}` for hover or static rules** | Inline styles lack `:hover`, `@media`, and allocate objects per render. | Use CSS classes; reserve `style` for `--custom-prop` bindings. |
| **Stripping `:focus-visible` outlines** | `outline: none` without replacement breaks keyboard navigation. | Style `:focus-visible` with a high-contrast outline or ring. |

---

## 5. React Internals: Beneath the Abstraction

React's reconciler treats `className` and `style` as standard DOM attributes on host Fiber nodes (`HostComponent`). During the **commit phase** (`commitMutationEffects`), React diffs `memoizedProps` against `pendingProps`:
- `className` changes map directly to `element.className = nextValue`.
- `style` objects are diffed key-by-key; custom properties (`--*`) are applied via `element.style.setProperty(key, value)`.
- Passing a fresh `style={{ ... }}` object on every render forces React to iterate over its keys on every commit, whereas a static `className` string is a cheap reference equality check (`prev === next`) and is trivially memoized by React Compiler 1.0.

---

## 6. Performance, Bundling & React Compiler

- **Vite 8 + Lightning CSS**: Vite bundles imported `.css` files, resolves `@import`, and minifies declarations with Lightning CSS in Rust.
- **React Compiler 1.0**: Automatically caches JSX elements when props and `className` strings are unchanged, skipping re-creation of React elements.
- **Avoid layout thrashing**: Animating `transform` and `opacity` runs on the browser compositor thread; animating `width`, `height`, or `top` triggers layout recalculation.

---

## 7. Accessibility (a11y) & Usability

- **Never remove focus outlines** without a visible `:focus-visible` replacement (`outline: 2px solid var(--color-focus); outline-offset: 2px;`).
- **Contrast**: Maintain at least **4.5:1** for normal text and **3:1** for large text and UI borders (WCAG 2.2 AA).
- **Reduced motion**: Wrap transitions/animations with `@media (prefers-reduced-motion: reduce)`.
- **Respect user font settings**: Use `rem` for typography instead of fixed `px`.

---

## 8. Testing & Verification Patterns

Test `domain/` classification purely in TypeScript and `ui/` components with props-only `@testing-library/react` assertions (zero providers).

```tsx
// features/health/ui/StatusPill.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { StatusPill } from "./StatusPill";
import { classifyLatency } from "../domain/latency";

describe("classifyLatency & StatusPill", () => {
  it("classifies high latency in domain/", () => {
    expect(classifyLatency(600)).toBe("degraded");
    expect(classifyLatency(120)).toBe("healthy");
  });

  it("renders semantic class in ui/ from props", () => {
    render(<StatusPill ms={600} status="degraded" />);
    const pill = screen.getByText("600ms");
    expect(pill).toHaveClass("pill", "pill--degraded");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Required `className` (no `class`); manual `<head>` stylesheet tags. | Standard CSS / CSS Modules imports. |
| **React 18** | Concurrent rendering; `useInsertionEffect` added for runtime CSS-in-JS. | Prefer static CSS over runtime style injection. |
| **React 19** | Native `<link precedence>` stylesheet hoisting and CSS custom property support. | Remove `react-helmet` for stylesheet ordering; use React 19 `<link>`. |

---

## 10. Security & Hardening

1. **Sanitize dynamic CSS values**: Never pass unsanitized user input into `style={{ backgroundImage: ... }}` (`url("javascript:...")` or CSS injection). Validate hex/color formats in `domain/` before passing to `ui/`.
2. **Strict CSP**: External static `.css` files allow `style-src 'self'` without `'unsafe-inline'`.

---

## 11. Real-World Case Study

A SaaS analytics dashboard suffered from modal dialogs appearing behind sticky table headers (`z-index: 9999` wars) and horizontal page scrollbars on mobile.
- **Root Cause**: Table rows applied `transform: translateZ(0)`, creating dozens of accidental stacking contexts, and flex header titles lacked `min-width: 0`.
- **Fix**: Replaced ad-hoc `z-index` values with a 4-tier `--z-*` token scale, moved modals to a React Portal, added `min-width: 0` on flex titles, and standardized on `@layer` ordering. Zero layout regressions across 40+ views.

---

## 12. Interview Q&A

<details>
<summary>1. What is the CSS cascade resolution order?</summary>

1. Importance (`!important`), 2. Origin and `@layer` order, 3. Specificity (inline > ID > class/attribute/pseudo-class > element), 4. Source order (last rule wins).
</details>

<details>
<summary>2. Why does `z-index: 9999` sometimes fail to bring a modal above another element?</summary>

`z-index` only compares elements within the same **stacking context**. Ancestors with `transform`, `opacity < 1`, `filter`, or `isolation: isolate` create new stacking contexts that trap child `z-index` values. Render modals in a React Portal at `document.body`.
</details>

<details>
<summary>3. Why do flex children sometimes overflow their container despite `overflow: hidden`?</summary>

Flex items default to `min-width: auto`, meaning they refuse to shrink smaller than their intrinsic content width. Adding `min-width: 0` allows the flex item to shrink and truncate properly.
</details>

<details>
<summary>4. How do `@layer` rules help prevent specificity wars?</summary>

Cascade layers (`@layer reset, base, components, utilities;`) determine priority by layer order *before* selector specificity is compared. A single utility class in a later layer overrides a multi-class selector in an earlier layer.
</details>

<details>
<summary>5. Why should you pass dynamic values via CSS custom properties instead of inline `style` properties?</summary>

Custom properties (`style={{ "--progress": "60%" }}`) keep layout, pseudo-classes (`:hover`), transitions, and media queries inside CSS stylesheets while only passing the raw data value from React.
</details>

<details>
<summary>6. Why prefer `100dvh` over `100vh` for full-screen mobile layouts?</summary>

On mobile browsers, `100vh` is calculated against the largest possible viewport (with address bars hidden), causing content at the bottom to be clipped when toolbars are visible. `100dvh` dynamically adjusts as browser UI expands or collapses.
</details>

<details>
<summary>7. How does React 19 improve stylesheet loading compared to React 18?</summary>

React 19 natively supports `<link rel="stylesheet" href="..." precedence="..." />` inside components, deduplicating stylesheets, controlling cascade order, and suspending until critical stylesheets load.
</details>

<details>
<summary>8. What belongs in `ui/` vs `domain/` when styling status indicators?</summary>

`domain/` owns the business rule (e.g., `classifyLatency(ms): "healthy" | "degraded"`). `ui/` receives the semantic `status` prop and maps it to CSS classes or tokens—never embedding threshold math in JSX.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Predict & Fix Specificity Conflict</summary>

Given `.card .title { color: gray; }` and `.highlight { color: blue; }`, `.card .title` wins `(0, 2, 0)` over `(0, 1, 0)`. Fix it cleanly without `!important` using `@layer`:

```css
@layer components, utilities;
@layer components { .card .title { color: gray; } }
@layer utilities { .highlight { color: blue; } }
```
</details>

<details>
<summary>Exercise 2 (Easy): Truncating Flex Toolbar Item</summary>

```tsx
export function ToolbarTitle({ title }: { title: string }) {
  return (
    <div style={{ display: "flex", gap: "0.5rem", alignItems: "center" }}>
      <span style={{ flex: 1, minWidth: 0, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>
        {title}
      </span>
      <button type="button">Edit</button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Breakpoint-Free Responsive Grid</summary>

```css
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
  gap: 1rem;
}
```
```tsx
export function CardGrid({ items }: { items: { id: string; title: string }[] }) {
  return (
    <ul className="auto-grid">
      {items.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Dynamic CSS Variable Progress Bar</summary>

```tsx
import type { CSSProperties } from "react";

export function Meter({ value }: { value: number }) {
  const safe = Math.max(0, Math.min(100, value));
  return (
    <div className="meter-track">
      <div className="meter-fill" style={{ "--pct": `${safe}%` } as CSSProperties} />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Status Badge (Domain + UI)</summary>

```ts
// domain/quota.ts
export type QuotaTier = "ok" | "warning" | "critical";
export function getQuotaTier(used: number, limit: number): QuotaTier {
  const ratio = limit > 0 ? used / limit : 1;
  if (ratio >= 0.9) return "critical";
  if (ratio >= 0.75) return "warning";
  return "ok";
}
```
```tsx
// ui/QuotaBadge.tsx
import type { QuotaTier } from "../domain/quota";

export function QuotaBadge({ tier, label }: { tier: QuotaTier; label: string }) {
  return <span className={`quota-badge quota-badge--${tier}`}>{label}</span>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Sticky Header with Safe Z-Index Scale</summary>

```css
:root {
  --z-sticky: 20;
  --z-modal: 50;
}

.app-header {
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
  background: var(--surface, #ffffff);
}
```
Ensure no ancestor of `.app-header` sets `overflow: hidden` or `overflow: auto`.
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: CSS Modules →](./01-css-modules.md)
