# Styling Approaches Compared

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Tailwind CSS v4
- **Bundle / compiler notes**: Zero-runtime approaches (Tailwind v4, CSS Modules, Vanilla Extract, StyleX) emit static `.css` with 0 KB runtime JS and full React Server Component compatibility; `cn` (`clsx` + `tailwind-merge`) belongs strictly in `shared/utils/` / `ui/`.

---

## 1. Concept Overview

No single styling tool fits every React project. Each trades off authoring speed, runtime cost, scoping, type safety, and React Server Component (RSC) compatibility.

In a layered React architecture, **every styling approach is confined to `ui/` and `shared/ui/`**:
- `domain/`, `api/`, `state/`, and `model/` remain 100% styling-agnostic.
- Shared class helpers (`cn` combining `clsx` + `tailwind-merge`) and variant recipes (`cva`) are used exclusively in `ui/` / `shared/ui/`.

```text
Decision Flow:
Need RSC / Zero Runtime?
  ├── Yes ──► Utility-first? ──► Tailwind CSS v4 + cn + cva
  │       ├── Standard CSS?  ──► CSS Modules + CSS Variables
  │       └── Strict TS DS?  ──► Vanilla Extract / StyleX
  └── Legacy Webpack SPA?    ──► Existing Emotion / styled-components (plan migration)
```

---

## 2. Key Mechanics & Architecture

### Side-by-Side Comparison

| Dimension | Global CSS | CSS Modules | Tailwind CSS v4 | Zero-Runtime CSS-in-JS | Runtime CSS-in-JS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Scoping** | Manual (BEM) | Automatic (hashed) | Automatic (utilities) | Automatic (hashed/atomic) | Automatic |
| **JS Runtime Cost** | 0 KB | 0 KB | 0 KB | 0 KB | ~15–25 KB |
| **RSC Compatible** | Yes | Yes | Yes | Yes | **No** |
| **Type Safety** | None | Via TS plugin | IntelliSense | 100% TypeScript | Via props |
| **Theming** | CSS vars | CSS vars | `@theme` + CSS vars | Typed contracts / vars | JS ThemeProvider |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Zero-runtime tools resolve styles at build time; runtime CSS-in-JS injects `<style>` during render/insertion. |
| **Batching Semantics** | Static `className` updates batch in React's commit phase without DOM `<style>` mutations. |
| **StrictMode Behavior** | Zero-runtime approaches are idempotent; runtime CSS-in-JS risks style leaks on aborted concurrent renders. |
| **React Compiler Impact** | Static classes and `cva(...)` variant lookups memoize cleanly under React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Example 1: Basic — The Canonical `cn` Helper (`clsx` + `tailwind-merge`)
```ts
// src/shared/utils/cn.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

```tsx
// src/shared/ui/Card.tsx
import type { ComponentProps } from "react";
import { cn } from "@/shared/utils/cn";

export function Card({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn("rounded-lg border border-border bg-background p-4 shadow-sm", className)}
      {...props}
    />
  );
}
```

Output:
```tsx
<Card className="p-8" />
// twMerge("... p-4 shadow-sm", "p-8") -> "... shadow-sm p-8" (p-4 stripped!)
```

### Example 2: Realistic — Typed Variants with `cva` (`class-variance-authority`)
```tsx
// src/shared/ui/Button.tsx
import type { ComponentProps } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/shared/utils/cn";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-2 disabled:opacity-50",
  {
    variants: {
      variant: {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-zinc-100 text-zinc-900 hover:bg-zinc-200",
        ghost: "hover:bg-zinc-100",
      },
      size: {
        sm: "h-8 px-3 text-sm",
        md: "h-10 px-4 text-sm",
        lg: "h-12 px-6 text-base",
      },
    },
    defaultVariants: { variant: "primary", size: "md" },
  }
);

export type ButtonProps = ComponentProps<"button"> & VariantProps<typeof buttonVariants>;

export function Button({ variant, size, className, ref, ...props }: ButtonProps) {
  return <button ref={ref} className={cn(buttonVariants({ variant, size }), className)} {...props} />;
}
```

### Example 3: Edge Case — Mixing Approaches Safely with `@layer`
When migrating or embedding a third-party widget stylesheet, declare `@layer` order in your entry CSS so utilities predictably override third-party defaults without `!important`.

```css
@layer third-party, components, utilities;
@import "third-party-widget/styles.css" layer(third-party);
```

### Example 4: Failure Mode & Fix — Using `tailwind-merge` on CSS Modules or Returning Classes from `model/`
```tsx
// ❌ BAD 1: twMerge is Tailwind-specific; unnecessary overhead on CSS Modules
twMerge(styles.card, isActive && styles.active);

// ✅ GOOD 1: Use clsx alone for CSS Modules
clsx(styles.card, isActive && styles.active);

// ❌ BAD 2: model/ hook returning Tailwind class strings
function useStatusViewModel(ok: boolean) {
  return { badgeClass: ok ? "bg-green-100" : "bg-red-100" }; // style leak in model/!
}

// ✅ GOOD 2: model/ returns semantic state; ui/ maps to classes
function useStatusViewModel(ok: boolean) {
  return { status: ok ? ("healthy" as const) : ("error" as const) };
}
```

### Example 5: Modern React 19 — Recommended Default Stack
For greenfield React 19 + Vite 8 applications:
1. **Tailwind CSS v4** (`@tailwindcss/vite` + `@theme`) for layout and design tokens.
2. **`cn`** (`clsx` + `tailwind-merge`) for conflict-free overrides.
3. **`cva`** for typed component variants in `shared/ui/`.
4. **Radix / React Aria / shadcn/ui** for accessible headless primitives.
5. **CSS custom properties** for truly dynamic runtime values.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Adopting runtime CSS-in-JS in new RSC apps** | Fails in Server Components and adds ~15–25 KB JS overhead. | Choose Tailwind v4, CSS Modules, or Vanilla Extract/StyleX. |
| **Mixing 3+ styling systems for ordinary UI** | Competing specificity and high onboarding cost. | Pick one primary system; share tokens via CSS variables. |
| **Concatenating Tailwind overrides without `twMerge`** | Stylesheet order—not string order—decides the winner. | Use `cn(baseClasses, className)` in `shared/ui/`. |
| **Storing theme objects only in JS** | Plain CSS cannot read them; forces React re-renders. | Express tokens as CSS custom properties on `:root`. |
| **Big-bang styling rewrites** | High regression risk and stalled product delivery. | Migrate incrementally behind shared CSS variable tokens. |
| **Putting `cva` / `cn` calls in `model/` or `domain/`** | Couples business logic to CSS class names. | Keep `cva` and `cn` strictly inside `ui/` and `shared/ui/`. |

---

## 5. React Internals: Beneath the Abstraction

Zero-runtime styling tools compile to static `.css` files parsed by the browser in parallel with JS. During React reconciliation, `ui/` components only pass string values to `className`—no `useInsertionEffect`, no runtime CSS serialization, and no `<style>` DOM mutations during render.

---

## 6. Performance, Bundling & React Compiler

- **Smaller bundles**: `clsx` is < 1 KB; `tailwind-merge` is ~7 KB gzipped and only runs on components using `cn`.
- **Tree-shaking**: Unused `cva` variants are static strings; Vite 8 + Oxide only emits utilities actually present in source.
- **React Compiler 1.0**: Pure `ui/` components using `cn(buttonVariants({ variant, size }), className)` remain fast and memoizable.

---

## 7. Accessibility (a11y) & Usability

- Neither Tailwind nor CSS Modules grants accessibility automatically—pair styling with semantic HTML and accessible headless primitives (`@radix-ui/*`, `react-aria-components`).
- Always include `focus-visible:` rings in `cva` base classes so every variant inherits keyboard focus indicators.

---

## 8. Testing & Verification Patterns

Test `cn` utility conflict resolution in Vitest and `ui/` variant rendering with `@testing-library/react`.

```tsx
// src/shared/utils/cn.test.ts
import { describe, it, expect } from "vitest";
import { cn } from "./cn";

describe("cn", () => {
  it("resolves conflicting Tailwind padding utilities", () => {
    expect(cn("px-4 py-2", false && "hidden", "px-8")).toBe("py-2 px-8");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Runtime CSS-in-JS (`styled-components`, Emotion) widely used. | Plan incremental migration to zero-runtime CSS. |
| **React 18** | Concurrent Mode exposed runtime CSS-in-JS overhead; `useInsertionEffect` added. | New projects shifted to Tailwind, CSS Modules, Vanilla Extract. |
| **React 19** | Zero-runtime + RSC compatibility is the ecosystem standard. | Use Tailwind v4 / CSS Modules / StyleX + `cn` + `cva`. |

---

## 10. Security & Hardening

1. **CSP**: Static CSS approaches eliminate `'unsafe-inline'` in `style-src` CSP policies.
2. **Safe `className` props**: Never pass unsanitized user input into `cn(...)` or `className`.

---

## 11. Real-World Case Study

A product team maintaining a legacy Emotion-based app with 200+ components migrated incrementally to Tailwind CSS v4 + `cva`:
- Exposed existing Emotion theme tokens as `:root` CSS custom properties first so old and new components matched pixel-for-pixel.
- Wrapped legacy CSS in `@layer legacy` and migrated page-by-page, cutting JS bundle size by 22 KB gzipped.

---

## 12. Interview Q&A

<details>
<summary>1. What does `cn(...inputs)` do, and why combine `clsx` with `tailwind-merge`?</summary>

`clsx` handles conditional class syntax (objects, arrays, falsy filtering), while `tailwind-merge` (`twMerge`) resolves conflicting Tailwind utility classes so later overrides (e.g., `"px-8"` over `"px-4"`) win deterministically.
</details>

<details>
<summary>2. Why should you NOT use `tailwind-merge` with CSS Modules?</summary>

CSS Modules generate hashed class names (`.Card_root__x1a2`), which `tailwind-merge` does not understand or deduplicate. Use `clsx` alone for CSS Modules.
</details>

<details>
<summary>3. What problem does `cva` (`class-variance-authority`) solve?</summary>

`cva` provides declarative, type-safe component variant definitions (`variant`, `size`, `defaultVariants`) and exports `VariantProps<typeof recipe>` so invalid variant values fail TypeScript compilation.
</details>

<details>
<summary>4. How do you migrate from a legacy styling system to Tailwind without a big-bang rewrite?</summary>

Share design tokens via `:root` CSS custom properties, isolate legacy CSS in an earlier `@layer`, build all new `ui/` components in Tailwind, and convert old components opportunistically.
</details>

<details>
<summary>5. Why do React Server Components favor zero-runtime styling?</summary>

Server Components run only on the server with no client JS context, hooks, or DOM `<style>` injection. Static CSS approaches (Tailwind, CSS Modules, Vanilla Extract) emit plain `className` strings that work out of the box.
</details>

<details>
<summary>6. When is the inline `style` prop still the right tool?</summary>

Only for genuinely dynamic runtime values computed from data (e.g., progress bar width, chart coordinates), ideally bound via CSS custom properties (`style={{ "--x": val }}`).
</details>

<details>
<summary>7. Why should `model/` hooks never return CSS or Tailwind class strings?</summary>

Returning class strings from `model/` couples business/view-model logic to a specific styling framework and prevents `ui/` from owning visual presentation. Return semantic states instead.
</details>

<details>
<summary>8. What is the difference between a component library (MUI) and copy-in primitives (shadcn/ui)?</summary>

Traditional libraries ship pre-styled, opinionated components as an npm dependency; copy-in kits (shadcn/ui) place accessible headless primitives + Tailwind styling directly in your `shared/ui/` for full ownership.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Implement `cn` Helper</summary>

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Conditional CSS Module Composition with `clsx`</summary>

```tsx
import clsx from "clsx";
import styles from "./Tab.module.css";

export function Tab({ active, label }: { active: boolean; label: string }) {
  return <button className={clsx(styles.tab, active && styles.active)}>{label}</button>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Typed `Badge` with `cva`</summary>

```tsx
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/shared/utils/cn";

const badge = cva("inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold", {
  variants: {
    tone: { neutral: "bg-zinc-100 text-zinc-800", success: "bg-emerald-100 text-emerald-800" },
  },
  defaultVariants: { tone: "neutral" },
});

export function Badge({ tone, className, children }: VariantProps<typeof badge> & { className?: string; children: string }) {
  return <span className={cn(badge({ tone }), className)}>{children}</span>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Vitest Conflict Resolution Test</summary>

```ts
import { describe, it, expect } from "vitest";
import { cn } from "./cn";

describe("cn overrides", () => {
  it("lets caller bg- and px- override defaults", () => {
    expect(cn("bg-blue-600 px-4", "bg-red-600 px-8")).toBe("bg-red-600 px-8");
  });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Refactoring `model/` Style Leak to Layered Architecture</summary>

```ts
// model/useBannerViewModel.ts (semantic only)
export function useBannerViewModel(hasError: boolean) {
  return { severity: hasError ? ("error" as const) : ("info" as const) };
}

// ui/BannerView.tsx (styling only)
const SEVERITY_CLASSES = { error: "bg-red-50 text-red-900", info: "bg-blue-50 text-blue-900" } as const;
export function BannerView({ severity, message }: { severity: "error" | "info"; message: string }) {
  return <div className={`rounded p-3 text-sm ${SEVERITY_CLASSES[severity]}`}>{message}</div>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Coexisting `@layer` Migration Setup</summary>

```css
@layer legacy, base, components, utilities;
@import "./legacy-app.css" layer(legacy);
@import "tailwindcss";
```
</details>

---

**Navigation:** [← Previous: Theming and Dark Mode](./04-theming-and-dark-mode.md) | [Module Index](./README.md) | [Next: Tailwind CSS v4 Changes & Theming →](./06-tailwind-v4-changes-and-theming.md)
