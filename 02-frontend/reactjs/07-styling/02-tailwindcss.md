# Tailwind CSS

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Tailwind CSS v4 (`@tailwindcss/vite`)
- **Bundle / compiler notes**: Tailwind CSS v4 uses the Rust-based Oxide engine via `@tailwindcss/vite` to scan source files and emit only used utilities into a static `.css` bundle with zero JS runtime.

---

## 1. Concept Overview

Tailwind CSS is a **utility-first** CSS framework: instead of authoring custom class names in separate `.css` files, you compose single-purpose classes (`flex`, `px-4`, `text-sm`, `hover:bg-blue-700`) directly in `ui/` JSX.

In a layered React architecture:
- Tailwind utilities live strictly inside **`shared/ui/`** and **`features/<feature>/ui/`**.
- **`domain/`**, **`api/`**, **`state/`**, and **`model/`** never construct Tailwind class strings or import `cn`. Instead, `domain/`/`model/` pass semantic states (e.g., `tone: "success" | "danger"`), and `ui/` maps those states to complete utility strings.

```text
Vite 8 + @tailwindcss/vite:
Source TSX (ui/) ──► Oxide Scanner (Rust) ──► Emits ONLY used utilities ──► Static CSS (0 KB JS)
```

### When to Use
- Product applications, dashboards, and design systems built on primitives like shadcn/ui (`../09-ui-components/00-shadcn-ui.md`).
- Teams wanting rapid iteration, a constrained design scale, and zero dead CSS.

### When NOT to Use
- Teams strongly committed to separating `.css` files from `.tsx` markup (use [CSS Modules](./01-css-modules.md)).

---

## 2. Key Mechanics & Architecture

### Vite 8 + Tailwind v4 Setup
```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.21 260);
  --color-brand-600: oklch(0.55 0.24 260);
  --font-display: "Inter", sans-serif;
}
```

- **State & Context Variants**: Stack prefixes like `hover:`, `focus-visible:`, `disabled:`, `dark:`, `md:`, `motion-reduce:`, `aria-expanded:`, `data-[state=open]:`, `group-hover:`, and `has-[:checked]:`.
- **Arbitrary Values & CSS Vars**: Escape the scale with brackets (`w-[22rem]`, `grid-cols-[1fr_auto]`) or bind dynamic CSS variables directly (`w-(--bar-width)`).
- **Components, Not `@apply`**: Avoid `@apply` for component reuse—extract a React component in `shared/ui/` instead.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Build-time AST/byte scanning by Oxide; runtime only toggles static `className` strings. |
| **Batching Semantics** | Multiple `className` changes in one render commit together in a single DOM update. |
| **StrictMode Behavior** | Zero runtime style injection; double renders in dev StrictMode have no side effects. |
| **React Compiler Impact** | Static `className` strings and `cn(...)` calls with primitive props are cleanly memoized by React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Shared `Button` Primitive with `cn`
```tsx
// src/shared/ui/Button.tsx
import type { ComponentProps } from "react";
import { cn } from "@/shared/utils/cn";

export function Button({ className, ref, ...props }: ComponentProps<"button">) {
  return (
    <button
      ref={ref}
      className={cn(
        "inline-flex items-center justify-center rounded-md bg-brand-500 px-4 py-2 text-sm font-medium text-white",
        "hover:bg-brand-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-brand-500",
        "disabled:pointer-events-none disabled:opacity-50",
        className
      )}
      {...props}
    />
  );
}
```

Output:
```html
<button class="inline-flex items-center justify-center rounded-md bg-brand-500 px-4 py-2 text-sm font-medium text-white ...">
  Save
</button>
```

### Example 2: Realistic — Layered Feature View (`domain/` + `ui/`)
`domain/` defines the semantic status; `ui/` maps it via a static lookup table so Tailwind's scanner sees every full class name.

```ts
// src/features/orders/domain/orderStatus.ts
export type OrderStatus = "pending" | "shipped" | "cancelled";
```

```tsx
// src/features/orders/ui/OrderBadge.tsx
import type { OrderStatus } from "../domain/orderStatus";

const STATUS_STYLES: Record<OrderStatus, string> = {
  pending: "bg-amber-100 text-amber-800",
  shipped: "bg-emerald-100 text-emerald-800",
  cancelled: "bg-red-100 text-red-800",
};

export function OrderBadge({ status }: { status: OrderStatus }) {
  return (
    <span className={`inline-flex rounded-full px-2.5 py-0.5 text-xs font-medium ${STATUS_STYLES[status]}`}>
      {status}
    </span>
  );
}
```

### Example 3: Edge Case — `group`, `data-[state=*]`, and Runtime CSS Vars
```tsx
import type { CSSProperties } from "react";

export function UploadRow({ name, percent, open }: { name: string; percent: number; open: boolean }) {
  return (
    <div
      data-state={open ? "open" : "closed"}
      className="group rounded-lg border p-3 data-[state=open]:bg-zinc-50"
    >
      <div className="flex items-center justify-between">
        <span className="text-sm font-medium text-zinc-700 group-hover:text-zinc-950">{name}</span>
        <span className="text-xs text-zinc-500">{percent}%</span>
      </div>
      <div className="mt-2 h-1.5 w-full overflow-hidden rounded-full bg-zinc-200">
        <div
          className="h-full w-(--pct) bg-brand-500 transition-[width] duration-200"
          style={{ "--pct": `${Math.max(0, Math.min(100, percent))}%` } as CSSProperties}
        />
      </div>
    </div>
  );
}
```

### Example 4: Failure Mode & Fix — Dynamic String Interpolation
Tailwind's Oxide scanner does **not** execute JavaScript; it scans for complete static tokens.

```tsx
// ❌ BAD: Oxide never sees "text-red-600" or "text-emerald-600"
function BadAlert({ color }: { color: "red" | "emerald" }) {
  return <p className={`text-${color}-600`}>Alert</p>;
}

// ✅ GOOD: Complete class strings in a static map
const TONE_TEXT = {
  danger: "text-red-600",
  success: "text-emerald-600",
} as const;

export function AlertText({ tone, children }: { tone: keyof typeof TONE_TEXT; children: string }) {
  return <p className={TONE_TEXT[tone]}>{children}</p>;
}
```

### Example 5: Modern React 19 — `cn` Conflict Resolution with Ref Prop
Concatenating `className` without `tailwind-merge` causes stylesheet-order bugs when a caller passes `"px-8"` to override `"px-4"`. Using `cn` (`clsx` + `twMerge`) resolves conflicts deterministically.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Template-string class assembly (`bg-${c}-500`)** | Oxide scanner cannot detect runtime-concatenated tokens. | Use a static lookup map of complete class names. |
| **Using `@apply` to recreate component classes** | Reintroduces CSS naming indirection and bloats output CSS. | Extract a React component in `shared/ui/` or `ui/`. |
| **Concatenating `className` without `twMerge`** | CSS stylesheet order overrides caller utilities unpredictably. | Wrap class composition in `cn(...)` (`clsx` + `tailwind-merge`). |
| **Returning Tailwind strings from `model/` or `domain/`** | Violates layer boundaries; couples logic to styling framework. | Return semantic enums (`"danger"`) from `model/`/`domain/`; map in `ui/`. |
| **Using `outline-none` without `focus-visible:`** | Removes keyboard focus visibility for accessibility. | Always pair with `focus-visible:ring-2` or `focus-visible:outline-2`. |
| **Using v3 `tailwind.config.js` with `@tailwindcss/vite`** | v4 ignores JS config by default and uses CSS `@theme`. | Configure tokens in CSS `@theme` (see [06-tailwind-v4-changes-and-theming.md](./06-tailwind-v4-changes-and-theming.md)). |

---

## 5. React Internals: Beneath the Abstraction

Tailwind has **zero React runtime integration**:
1. During Vite dev/build, `@tailwindcss/vite` runs Oxide over `.tsx` and `.html` files, extracting candidate tokens.
2. Oxide generates minimal atomic CSS rules ordered inside `@layer theme, base, components, utilities`.
3. React simply passes the resulting string to `element.className` during the commit phase.

---

## 6. Performance, Bundling & React Compiler

- **Plateauing CSS size**: Atomic utilities are reused across hundreds of components, keeping production CSS small (often < 15 KB gzipped).
- **Zero JS overhead**: Unlike runtime CSS-in-JS, Tailwind ships 0 bytes of style engine JS.
- **React Compiler 1.0**: Pure `ui/` components with static `STATUS_STYLES[status]` lookups are easily memoized.

---

## 7. Accessibility (a11y) & Usability

- Use **`focus-visible:`** rings on all interactive controls.
- Use **`sr-only`** for visually hidden labels (`<span className="sr-only">Close dialog</span>`).
- Use **`motion-reduce:transition-none`** to honor `prefers-reduced-motion`.
- Verify **color contrast** (4.5:1 body text)—palette utilities like `text-zinc-400` on `bg-white` fail WCAG AA.

---

## 8. Testing & Verification Patterns

Test `ui/` components with props-only `@testing-library/react` assertions (zero providers).

```tsx
// src/features/orders/ui/OrderBadge.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { OrderBadge } from "./OrderBadge";

describe("OrderBadge", () => {
  it("renders semantic styling for shipped orders", () => {
    render(<OrderBadge status="shipped" />);
    const badge = screen.getByText("shipped");
    expect(badge).toHaveClass("bg-emerald-100", "text-emerald-800");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | Typically paired with Tailwind v3 (`postcss` + `tailwind.config.js`). | Use `forwardRef` for reusable `shared/ui/` primitives. |
| **React 19** | Paired with Tailwind v4 (`@tailwindcss/vite` + `@theme`) and `ref` prop. | Remove `forwardRef`; migrate v3 configs with `npx @tailwindcss/upgrade`. |

---

## 10. Security & Hardening

1. **Untrusted class strings**: Never pass raw user-controlled strings into `className` or `cn(...)`.
2. **CSP compliance**: `@tailwindcss/vite` emits static `.css` files, supporting strict `style-src 'self'` CSP headers.

---

## 11. Real-World Case Study

A multi-team e-commerce storefront replaced 18,000 lines of hand-written SCSS with Tailwind CSS v4 + `cva` + `cn`:
- CSS bundle size dropped from 142 KB to **14 KB** gzipped.
- Eliminated cascade regressions because every `ui/` component owned its atomic utilities and `cn()` resolved overrides cleanly.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `className={`bg-${color}-500`}` fail in Tailwind CSS?</summary>

Tailwind scans source files statically for complete class strings at build time—it does not execute JavaScript. Dynamically interpolated strings are never emitted into the CSS bundle. Use a static object mapping keys to full class strings.
</details>

<details>
<summary>2. Why should you avoid `@apply` in React applications?</summary>

`@apply` recreates CSS class naming indirection, duplicates utility declarations across custom classes, and defeats dead-CSS elimination. In React, extract a reusable component instead.
</details>

<details>
<summary>3. Why is `tailwind-merge` needed alongside `clsx`?</summary>

`clsx` only joins strings conditionally; if both `"px-4"` and `"px-8"` are present, CSS stylesheet order—not string order—decides which wins. `tailwind-merge` (`twMerge`) strips the overridden conflicting utility so `"px-8"` reliably wins.
</details>

<details>
<summary>4. How do you handle truly dynamic runtime values (e.g., percentage width) in Tailwind v4?</summary>

Pass the dynamic value as a CSS custom property (`style={{ "--pct": `${n}%` }}`) and reference it with Tailwind v4's variable utility syntax (`w-(--pct)`).
</details>

<details>
<summary>5. How do `group` and `peer` variants work?</summary>

Mark a parent with `group` and style children with `group-hover:...`; mark a preceding sibling with `peer` and style a following sibling with `peer-checked:...` or `peer-focus:...`.
</details>

<details>
<summary>6. How does Tailwind v4 integrate with Vite 8?</summary>

Install `tailwindcss` and `@tailwindcss/vite`, add `tailwindcss()` to `vite.config.ts`, and put `@import "tailwindcss";` in your entry CSS—no `postcss.config.js` or `tailwind.config.js` required.
</details>

<details>
<summary>7. Where should `cn()` and Tailwind classes live in a layered architecture?</summary>

Strictly in `shared/ui/` and `features/<feature>/ui/`. `domain/`, `api/`, `state/`, and `model/` must remain framework-agnostic and styling-free.
</details>

<details>
<summary>8. How do you style third-party headless primitives (like Radix or React Aria) in Tailwind?</summary>

Use Tailwind's `data-[state=open]:...` and `aria-expanded:...` variants, which target the semantic state attributes exposed by headless primitives.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Static Variant Lookup Map</summary>

```tsx
const BADGE_VARIANTS = {
  info: "bg-blue-100 text-blue-800",
  warning: "bg-amber-100 text-amber-800",
} as const;

export function InfoBadge({ variant, label }: { variant: keyof typeof BADGE_VARIANTS; label: string }) {
  return <span className={`rounded px-2 py-0.5 text-xs font-medium ${BADGE_VARIANTS[variant]}`}>{label}</span>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Accessible Icon Button with `sr-only`</summary>

```tsx
export function CloseButton({ onClose }: { onClose: () => void }) {
  return (
    <button
      type="button"
      onClick={onClose}
      className="rounded-md p-2 text-zinc-600 hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-blue-600"
    >
      <span aria-hidden="true">×</span>
      <span className="sr-only">Close panel</span>
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): `cn`-Powered Card Accepting Caller Overrides</summary>

```tsx
import type { ComponentProps } from "react";
import { cn } from "@/shared/utils/cn";

export function Panel({ className, ...props }: ComponentProps<"section">) {
  return <section className={cn("rounded-xl border border-zinc-200 bg-white p-4 shadow-sm", className)} {...props} />;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `group-hover` Navigation Link</summary>

```tsx
export function NavItem({ label, href }: { label: string; href: string }) {
  return (
    <a href={href} className="group flex items-center justify-between rounded-lg px-3 py-2 hover:bg-zinc-100">
      <span className="text-sm font-medium text-zinc-700 group-hover:text-zinc-950">{label}</span>
      <span aria-hidden="true" className="text-zinc-400 transition-transform group-hover:translate-x-0.5">→</span>
    </a>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Dynamic CSS Variable Bar in Tailwind v4</summary>

```tsx
import type { CSSProperties } from "react";

export function QuotaBar({ percent }: { percent: number }) {
  const clamped = Math.max(0, Math.min(100, percent));
  return (
    <div className="h-2 w-full overflow-hidden rounded-full bg-zinc-200">
      <div
        className="h-full w-(--w) bg-emerald-600 motion-safe:transition-[width] motion-safe:duration-300"
        style={{ "--w": `${clamped}%` } as CSSProperties}
      />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Feature Card with Vitest Verification</summary>

```tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { OrderBadge } from "./OrderBadge";

describe("OrderBadge", () => {
  it("applies complete static classes for cancelled orders", () => {
    render(<OrderBadge status="cancelled" />);
    expect(screen.getByText("cancelled")).toHaveClass("bg-red-100", "text-red-800");
  });
});
```
</details>

---

**Navigation:** [← Previous: CSS Modules](./01-css-modules.md) | [Module Index](./README.md) | [Next: Responsive Design →](./03-responsive-design.md)
