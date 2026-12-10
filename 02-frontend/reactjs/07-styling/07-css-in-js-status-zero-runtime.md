# CSS-in-JS: The Zero-Runtime Revolution & Modern Styling Landscape

- **Topic**: `07-styling`
- **React version**: React 19+ (RSC Era)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Tailwind CSS v4
- **Bundle / compiler notes**: Analyzes why runtime CSS-in-JS (Emotion, styled-components) fails in React Server Components and why modern React standardizes on zero-runtime compile-time engines (Tailwind v4, Vanilla Extract, StyleX, Panda CSS).

---

## 1. Concept Overview

From 2016 to 2021, **Runtime CSS-in-JS** libraries (`styled-components`, Emotion) popularized colocated component styles and prop-driven rules. However, modern React (**React Server Components**, **Streaming SSR**, and **Concurrent Rendering**) broke that model:
1. **RSC Incompatibility**: Server Components execute on the server with no client JS runtime, hooks, or Context to inject `<style>` tags.
2. **Runtime CPU & Bundle Overhead**: Parsing template strings, hashing rules, and mutating `<head>` during render adds 15–25 KB of JS and hurts INP/TTI.
3. **Layout Thrashing**: Injecting `<style>` tags mid-render forces browser style/layout invalidation.

The modern ecosystem uses **Zero-Runtime (Compile-Time) Engines** that extract static `.css` files at build time, leaving **0 bytes of styling runtime JS** in `ui/` components.

```text
Runtime CSS-in-JS:   Render ──► Parse CSS in JS ──► Inject <style> (❌ Fails in RSC, CPU cost)
Zero-Runtime Engine: Build  ──► Extract static .css ──► Render plain className (✅ 0 KB JS, RSC-safe)
```

---

## 2. Key Mechanics & Architecture

### Zero-Runtime Landscape

| Library | Engine Model | Type Safety | Dynamic Props | RSC Support |
| :--- | :--- | :---: | :--- | :---: |
| **Tailwind CSS v4** | Oxide Rust utility compiler | IntelliSense | CSS vars (`bg-(--c)`) | 100% |
| **Vanilla Extract** | `.css.ts` build-time TS | 100% Static TS | `assignInlineVars` | 100% |
| **Meta StyleX** | Compile-time atomic CSS | 100% Static TS | Conditional style arrays | 100% |
| **Panda CSS** | Build-time AST + recipes | 100% Static TS | Tokens & recipes | 100% |
| **Emotion / styled-comp** | Runtime JS `<style>` injection | Basic | `props => ...` | **0% (Fails)** |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Zero-runtime tools compile at build time; runtime CSS-in-JS runs during `useInsertionEffect` / render. |
| **Batching Semantics** | Static `className` props batch in React's commit phase without `<style>` DOM mutations. |
| **StrictMode Behavior** | Compile-time engines are pure; runtime CSS-in-JS risks orphaned `<style>` tags on aborted concurrent renders. |
| **React Compiler Impact** | Static class strings and `stylex.props(...)` compile cleanly without de-optimizing memoization. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Vanilla Extract (`.css.ts` + `ui/`)
```ts
// src/shared/ui/Card.css.ts (evaluated ONLY at build time)
import { style } from "@vanilla-extract/css";

export const cardStyle = style({
  padding: "24px",
  backgroundColor: "var(--surface, #ffffff)",
  borderRadius: "12px",
  border: "1px solid var(--border, #e4e4e7)",
});
```

```tsx
// src/shared/ui/VanillaCard.tsx
import type { ReactNode } from "react";
import { cardStyle } from "./Card.css";

export function VanillaCard({ title, children }: { title: string; children: ReactNode }) {
  return (
    <div className={cardStyle}>
      <h3 className="mb-2 text-lg font-bold">{title}</h3>
      {children}
    </div>
  );
}
```

Output:
```html
<div class="Card_cardStyle__1x9f8"><h3 class="mb-2 text-lg font-bold">Summary</h3></div>
```

### Example 2: Realistic — Meta StyleX Atomic CSS
```tsx
// src/shared/ui/StyleXButton.tsx
import type { ReactNode } from "react";
import * as stylex from "@stylexjs/stylex";

const styles = stylex.create({
  button: { padding: "8px 16px", borderRadius: "8px", fontWeight: 600, border: "none", cursor: "pointer" },
  primary: { backgroundColor: "#2563eb", color: "#ffffff" },
  danger: { backgroundColor: "#dc2626", color: "#ffffff" },
  disabled: { opacity: 0.5, cursor: "not-allowed" },
});

export function StyleXButton({
  variant = "primary",
  disabled = false,
  children,
}: {
  variant?: "primary" | "danger";
  disabled?: boolean;
  children: ReactNode;
}) {
  return (
    <button
      type="button"
      disabled={disabled}
      {...stylex.props(styles.button, styles[variant], disabled && styles.disabled)}
    >
      {children}
    </button>
  );
}
```

### Example 3: Edge Case — Dynamic Props via CSS Custom Properties
Zero-runtime systems replace `${props => props.color}` with CSS custom properties:

```tsx
import type { CSSProperties } from "react";

export function StatusBar({ progress, accentColor }: { progress: number; accentColor: string }) {
  return (
    <div className="h-3 w-full overflow-hidden rounded-full bg-zinc-100">
      <div
        style={{ "--pct": `${progress}%`, "--accent": accentColor } as CSSProperties}
        className="h-full w-(--pct) bg-(--accent) transition-[width] duration-300"
      />
    </div>
  );
}
```

### Example 4: Failure Mode & Fix — Runtime CSS-in-JS in a Server Component
```tsx
// ❌ BAD: styled-components relies on client Context & DOM <style> injection
import styled from "styled-components";
const Box = styled.div`padding: 20px;`; // Fails in React Server Components

// ✅ GOOD: Zero-runtime utility or CSS Module works on both Server and Client
export function BoxView({ children }: { children: React.ReactNode }) {
  return <div className="p-5">{children}</div>;
}
```

### Example 5: Modern React 19 — Layered Tailwind v4 + `cn` UI Primitive
```tsx
import type { ReactNode } from "react";
import { cn } from "@/shared/utils/cn";

export function StatusBadge({
  tone = "neutral",
  className,
  children,
}: {
  tone?: "neutral" | "success" | "warning";
  className?: string;
  children: ReactNode;
}) {
  const toneMap = {
    neutral: "bg-zinc-100 text-zinc-800",
    success: "bg-emerald-100 text-emerald-800",
    warning: "bg-amber-100 text-amber-800",
  } as const;

  return (
    <span className={cn("inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold", toneMap[tone], className)}>
      {children}
    </span>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using Emotion/styled-components in RSC** | Requires client Context and DOM `<style>` injection. | Use Tailwind v4, Vanilla Extract, StyleX, or CSS Modules. |
| **Defining `styled.div` inside a component** | Re-creates component identity on every render, remounting DOM. | Always declare styled/stylex definitions at module top level. |
| **Shipping runtime CSS parsers to mobile** | Adds 15–25 KB JS and runtime style serialization cost. | Compile styles at build time into static `.css`. |
| **String interpolation in Tailwind (`bg-${c}`)** | Oxide cannot detect runtime-constructed class names. | Use static lookup maps or CSS vars (`bg-(--c)`). |
| **Raw string concatenation for overrides** | Stylesheet order overrides caller classes unpredictably. | Use `cn()` (`clsx` + `tailwind-merge`). |
| **Coupling `model/` to styling libraries** | Leaks UI dependencies into business/view-model layers. | Keep all styling libraries strictly in `ui/` / `shared/ui/`. |

---

## 5. React Internals: Beneath the Abstraction

React 18 introduced `useInsertionEffect` specifically so runtime CSS-in-JS libraries could inject `<style>` tags synchronously *before* `useLayoutEffect` measured DOM geometry—mitigating layout thrashing. Even with `useInsertionEffect`, runtime CSS-in-JS cannot execute inside Server Components and still incurs JS parsing overhead, which is why the React team recommends compile-time CSS.

---

## 6. Performance, Bundling & React Compiler

- **Bundle savings**: Removing Emotion/styled-components eliminates 15–25 KB gzipped of JS runtime.
- **Atomic CSS plateau**: Both StyleX and Tailwind v4 reuse atomic classes across components, so CSS bundle growth plateaus as an app scales.
- **React Compiler 1.0**: Static class strings allow React Compiler to skip unnecessary JSX allocations.

---

## 7. Accessibility (a11y) & Usability

- Static `.css` files load before first paint, preventing Flash of Unstyled Content (FOUC) and honoring `@media (forced-colors: active)` and `@media print` natively.

---

## 8. Testing & Verification Patterns

```tsx
// src/shared/ui/StatusBadge.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { StatusBadge } from "./StatusBadge";

describe("StatusBadge", () => {
  it("applies success variant and resolves className overrides", () => {
    render(<StatusBadge tone="success" className="bg-emerald-200">Done</StatusBadge>);
    const badge = screen.getByText("Done");
    expect(badge).toHaveClass("bg-emerald-200");
    expect(badge).not.toHaveClass("bg-emerald-100");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Runtime CSS-in-JS (`styled-components` v5, Emotion) was mainstream. | Plan gradual migration via shared CSS variables. |
| **React 18** | Added `useInsertionEffect` workaround; RSC highlighted runtime limits. | Adopt zero-runtime engines for new features. |
| **React 19** | Zero-runtime CSS (Tailwind v4, StyleX, Vanilla Extract, CSS Modules) is standard. | Migrate legacy runtime CSS-in-JS off critical paths. |

---

## 10. Security & Hardening

1. **CSS Injection Prevention**: Static tokens and compile-time extraction prevent untrusted props from injecting arbitrary CSS rules.
2. **Strict CSP**: Zero-runtime `.css` bundles allow `style-src 'self'` without `'unsafe-inline'`.

---

## 11. Real-World Case Study

Meta migrated Facebook.com from runtime CSS-in-JS to **StyleX**:
- Eliminated hundreds of milliseconds of client JS style-object parsing on initial load.
- Atomic CSS deduplication caused overall CSS size to plateau and improved initial page render speed by ~40%.

---

## 12. Interview Q&A

<details>
<summary>1. Why is runtime CSS-in-JS incompatible with React Server Components?</summary>

Server Components execute only on the server and serialize UI without client JS execution, Context, or DOM access—so runtime libraries cannot evaluate style functions or inject `<style>` tags into `<head>`.
</details>

<details>
<summary>2. What is a zero-runtime styling engine?</summary>

A tool (Tailwind v4, Vanilla Extract, StyleX, Panda CSS) that extracts and compiles styles at build time into static `.css` files, shipping 0 bytes of styling engine JS to the browser.
</details>

<details>
<summary>3. Why did React 18 introduce `useInsertionEffect`?</summary>

As an escape hatch for runtime CSS-in-JS libraries to inject `<style>` tags synchronously before `useLayoutEffect` reads layout measurements, avoiding repeated layout thrashing.
</details>

<details>
<summary>4. How do zero-runtime systems handle dynamic prop values?</summary>

Through CSS custom properties (`style={{ "--accent": color }}`) paired with static CSS rules (`bg-(--accent)` or Vanilla Extract's `assignInlineVars`).
</details>

<details>
<summary>5. Compare Tailwind v4, Vanilla Extract, and StyleX.</summary>

Tailwind v4 is utility-first via CSS `@theme` and Rust Oxide; Vanilla Extract authors type-safe styles in `.css.ts` files; StyleX compiles colocated JS style objects into deterministic atomic CSS.
</details>

<details>
<summary>6. What is Atomic CSS, and why does its bundle size plateau?</summary>

Atomic CSS creates one small class per property-value pair (e.g., `.p-4`). As new components reuse existing pairs, the stylesheet stops growing linearly with component count.
</details>

<details>
<summary>7. How does zero-runtime styling improve Content Security Policy (CSP)?</summary>

Because styles live in external static `.css` files rather than dynamically injected `<style>` tags, apps can enforce strict `style-src 'self'` without `'unsafe-inline'`.
</details>

<details>
<summary>8. How should a legacy Emotion codebase migrate to Tailwind v4 or CSS Modules?</summary>

Export existing theme tokens as `:root` CSS custom properties, isolate legacy styles in `@layer`, build new `ui/` components with zero-runtime CSS, and convert old components incrementally.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Dynamic CSS Variable Status Dot</summary>

```tsx
import type { CSSProperties } from "react";

export function StatusDot({ color }: { color: string }) {
  return (
    <span
      style={{ "--dot": color } as CSSProperties}
      className="inline-block size-2.5 rounded-full bg-(--dot)"
    />
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): `cn` Class Merger</summary>

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```
</details>

<details>
<summary>Exercise 3 (Medium): StyleX Variant Button</summary>

```tsx
import type { ReactNode } from "react";
import * as stylex from "@stylexjs/stylex";

const styles = stylex.create({
  base: { padding: "8px 16px", borderRadius: "6px", fontWeight: 600 },
  primary: { backgroundColor: "#2563eb", color: "#ffffff" },
  secondary: { backgroundColor: "#e4e4e7", color: "#18181b" },
});

export function Button({ variant, children }: { variant: "primary" | "secondary"; children: ReactNode }) {
  return <button {...stylex.props(styles.base, styles[variant])}>{children}</button>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Vanilla Extract Theme Contract</summary>

```ts
import { createThemeContract, createTheme } from "@vanilla-extract/css";

export const vars = createThemeContract({ color: { brand: null, background: null } });
export const lightTheme = createTheme(vars, { color: { brand: "#4f46e5", background: "#ffffff" } });
```
</details>

<details>
<summary>Exercise 5 (Hard): Zero-Runtime Dynamic Grid</summary>

```tsx
import type { CSSProperties, ReactNode } from "react";

export function DynamicGrid({ cols, children }: { cols: number; children: ReactNode }) {
  return (
    <div style={{ "--cols": String(cols) } as CSSProperties} className="grid w-full grid-cols-(--cols) gap-4">
      {children}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Emotion to Tailwind v4 Refactor</summary>

```tsx
// Before (Runtime Emotion):
// const Pill = styled.span<{ active: boolean }>`padding: 4px 10px; background: ${p => p.active ? '#2563eb' : '#e4e7eb'};`;

// After (Zero-Runtime Tailwind v4 + cn):
import { cn } from "@/shared/utils/cn";

export function Pill({ active, label }: { active: boolean; label: string }) {
  return (
    <span className={cn("rounded-full px-2.5 py-1 text-xs font-medium", active ? "bg-blue-600 text-white" : "bg-zinc-200 text-zinc-800")}>
      {label}
    </span>
  );
}
```
</details>

---

**Navigation:** [← Previous: Tailwind CSS v4 Changes & Theming](./06-tailwind-v4-changes-and-theming.md) | [Module Index](./README.md) | Next: —
