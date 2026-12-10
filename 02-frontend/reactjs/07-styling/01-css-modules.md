# CSS Modules

- **Topic**: `07-styling`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero JS runtime; Vite 8 scopes `*.module.css` class names at build time via Lightning CSS / PostCSS Modules and tree-shakes unused exports in production builds.

---

## 1. Concept Overview

CSS Modules are standard `.css` files named `*.module.css` whose class names and `@keyframes` are **automatically hashed and scoped** at build time. Importing `./Button.module.css` gives your `ui/` component an object mapping local names (`styles.button`) to globally unique class strings (`.Button_button__x7d2a`).

In a layered React architecture:
- `*.module.css` files live strictly alongside components in **`shared/ui/`** or **`features/<feature>/ui/`**.
- `model/`, `state/`, `api/`, and `domain/` never import CSS Modules.
- Dynamic values flow from `model/` as plain props (e.g., `variant`, `percent`) and are bound in `ui/` via class maps or CSS custom properties.

```text
Button.module.css (.button) ──► Vite 8 Build ──► .Button_button__x7d2a (Static CSS)
                                        │
Button.tsx (ui/ layer) ─────────────────┘──► <button className={styles.button}>
```

### When to Use
- Teams that prefer authoring standard CSS with zero utility-class vocabulary.
- Shared component libraries or React Server Component apps needing zero-runtime, framework-agnostic scoping.

### When NOT to Use
- Projects already standardized on Tailwind CSS v4 (mixing two component styling systems increases specificity friction).

---

## 2. Key Mechanics & Architecture

- **Local by default**: `.root`, `.title`, `.button` are hashed per file—short, semantic names never collide across features.
- **Element selectors still leak**: Bare element selectors (`p { margin: 0; }`) remain global! Always anchor them under a local class: `.root p { margin: 0; }`.
- **Escape hatch (`:global`)**: Use `:global(.third-party-class)` sparingly when styling markup rendered by external widgets.
- **Composition (`composes`)**: Allows one local class to inherit another (`composes: base;`), though many teams prefer CSS custom properties + `clsx` for simpler debugging.
- **TypeScript integration**: Vite's `vite/client` types type `*.module.css` as `Record<string, string>`. Use `typescript-plugin-css-modules` in your IDE or `typed-css-modules` in CI to catch typos at compile time.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Build-time class hashing; runtime simply passes static string tokens to `className`. |
| **Batching Semantics** | Standard React `className` attribute updates batched in the commit phase. |
| **StrictMode Behavior** | Zero side effects; static stylesheet imports are idempotent across double renders. |
| **React Compiler Impact** | `styles.button` is a module-level constant string; React Compiler auto-memoizes JSX cleanly. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Scoped Button with Variants & `className` Forwarding
```css
/* src/shared/ui/Button.module.css */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 0;
  border-radius: 0.375rem;
  font-weight: 600;
  cursor: pointer;
}

.button:focus-visible {
  outline: 2px solid var(--color-focus, #2563eb);
  outline-offset: 2px;
}

.primary { background: var(--color-primary, #2563eb); color: #ffffff; }
.secondary { background: transparent; border: 1px solid currentColor; }
.sm { padding: 0.25rem 0.625rem; font-size: 0.875rem; }
.md { padding: 0.5rem 1rem; font-size: 1rem; }
```

```tsx
// src/shared/ui/Button.tsx
import type { ComponentProps } from "react";
import clsx from "clsx";
import styles from "./Button.module.css";

export type ButtonProps = ComponentProps<"button"> & {
  variant?: "primary" | "secondary";
  size?: "sm" | "md";
};

export function Button({
  variant = "primary",
  size = "md",
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={clsx(styles.button, styles[variant], styles[size], className)}
      {...props}
    />
  );
}
```

Output:
```html
<button class="Button_button__a1b2c Button_primary__d3e4f Button_md__g5h6i">Save</button>
```

### Example 2: Realistic — Layered Feature Card (`domain/` + `ui/`)
`domain/` formats the status; `ui/` maps it to scoped CSS Module classes.

```ts
// src/features/billing/domain/invoice.ts
export type InvoiceState = "paid" | "overdue";
export function getInvoiceState(isPaid: boolean): InvoiceState {
  return isPaid ? "paid" : "overdue";
}
```

```css
/* src/features/billing/ui/InvoiceRow.module.css */
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--border, #e5e7eb);
}

.badge { padding: 0.125rem 0.5rem; border-radius: 9999px; font-size: 0.75rem; }
.paid { background: #dcfce7; color: #166534; }
.overdue { background: #fee2e2; color: #991b1b; }
```

```tsx
// src/features/billing/ui/InvoiceRow.tsx
import clsx from "clsx";
import type { InvoiceState } from "../domain/invoice";
import styles from "./InvoiceRow.module.css";

export interface InvoiceRowProps {
  title: string;
  state: InvoiceState;
}

export function InvoiceRow({ title, state }: InvoiceRowProps) {
  return (
    <div className={styles.row}>
      <span>{title}</span>
      <span className={clsx(styles.badge, styles[state])}>{state}</span>
    </div>
  );
}
```

### Example 3: Edge Case — Dynamic Runtime Values via CSS Variables
```tsx
import type { CSSProperties } from "react";
import styles from "./Meter.module.css";

type CSSVars = CSSProperties & Record<`--${string}`, string>;

export function Meter({ percent }: { percent: number }) {
  const vars: CSSVars = { "--value": `${Math.max(0, Math.min(100, percent))}%` };
  return <div className={styles.meter} style={vars} />;
}
```

### Example 4: Failure Mode & Fix — Bare Element Selectors & String `"undefined"`
```css
/* ❌ BAD: bare element selector leaks globally across the entire app */
p { margin: 0; }

/* ✅ GOOD: anchored inside a scoped local class */
.root p { margin: 0; }
```

```tsx
// ❌ BAD: if styles[`btn-${size}`] is missing, renders literal "undefined" class
<button className={`${styles.button} ${styles["btn-" + size]}`} />

// ✅ GOOD: clsx drops undefined/falsy values safely
<button className={clsx(styles.button, styles[size])} />
```

### Example 5: Modern React 19 — Ref Prop Forwarding with Scoped Input
React 19 passes `ref` as a regular prop—no `forwardRef` wrapper needed.

```tsx
import type { ComponentProps } from "react";
import clsx from "clsx";
import styles from "./TextField.module.css";

export function TextField({ className, ref, ...props }: ComponentProps<"input">) {
  return <input ref={ref} className={clsx(styles.input, className)} {...props} />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Bare element selectors (`p`, `button`) in `.module.css`** | CSS Modules only scope classes, IDs, and keyframes. | Anchor under a local class: `.root p { ... }`. |
| **Hyphenated class names with dot access** | `styles.primary-btn` is JS subtraction. | Use camelCase (`.primaryBtn`) or `styles["primary-btn"]`. |
| **Concatenating missing module keys** | `styles[unknown]` returns `undefined`, rendering `"undefined"`. | Use `clsx(...)` and typed variant unions. |
| **Reaching into child internals via `:global`** | Breaks encapsulation and couples parent to child DOM. | Forward a `className` prop on the child's root element. |
| **Importing `.module.css` inside `model/` or `domain/`** | Violates layer boundaries; couples logic to DOM styling. | Keep all CSS imports strictly in `ui/` and `shared/ui/`. |
| **Relying on import order for override specificity** | Equal-specificity conflicts depend on bundler CSS order. | Pass layout-only overrides via `className` or use `@layer`. |

---

## 5. React Internals: Beneath the Abstraction

CSS Modules are a **build-time** transform, not a React abstraction:
1. Vite's CSS pipeline parses `*.module.css`, generates deterministic hashed names (e.g., `_[name]_[local]__[hash]`), and emits a virtual JS module exporting the `{ localName: hashedName }` map.
2. React receives plain strings in `className` and sets `domNode.className` during the commit phase.
3. No React Context, hooks, or runtime `<style>` tag injection occurs.

---

## 6. Performance, Bundling & React Compiler

- **Code splitting**: When a route or feature is lazy-loaded via `React.lazy`, Vite splits its `*.module.css` into a matching async CSS chunk.
- **Zero JS overhead**: Only the tiny `{ key: "hashed" }` string map ships in JS; all rules live in cacheable `.css` files.
- **React Compiler 1.0**: Static `styles.button` references are treated as immutable constants, enabling full JSX memoization.

---

## 7. Accessibility (a11y) & Usability

- Define `:focus-visible` styles directly in every interactive component's `.module.css`.
- Pair CSS Module styling with semantic HTML (`<button>`, `<label>`) and `aria-*` attributes in `ui/`.
- Use `@media (prefers-reduced-motion: reduce)` inside `.module.css` for component animations.

---

## 8. Testing & Verification Patterns

In Vitest + JSDOM, Vite transforms `*.module.css` into identity or hashed class names (`styles.button` -> `"_button_..."` or `"button"`). Assert against `styles.*` keys or accessible roles rather than hardcoded hashes.

```tsx
// src/shared/ui/Button.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { Button } from "./Button";
import styles from "./Button.module.css";

describe("Button (CSS Modules)", () => {
  it("applies variant and size module classes from props", () => {
    render(<Button variant="secondary" size="sm">Cancel</Button>);
    const btn = screen.getByRole("button", { name: "Cancel" });
    expect(btn).toHaveClass(styles.button, styles.secondary, styles.sm);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Worked with `forwardRef` for ref forwarding on styled inputs. | Standard `*.module.css` imports. |
| **React 18** | 100% compatible with Concurrent Mode and Streaming SSR. | Preferred over runtime CSS-in-JS. |
| **React 19** | `ref` is a regular prop; native `<link>` hoisting for shared base CSS. | Remove `forwardRef` wrappers in `shared/ui/` primitives. |

---

## 10. Security & Hardening

1. **Strict CSP**: CSS Modules compile to external `.css` files, supporting `style-src 'self'` without `'unsafe-inline'`.
2. **Typed CSS vars**: Constrain `CSSVars` keys to `` `--${string}` `` and validate dynamic values in `domain/` before passing to `style`.

---

## 11. Real-World Case Study

An enterprise banking portal migrated from global BEM stylesheets (42 KB of conflicting overrides) to **CSS Modules + CSS custom properties**:
- Deleted 1,200 lines of `!important` override rules.
- Route-level code splitting reduced initial CSS download by 58% because feature `.module.css` chunks loaded on demand.

---

## 12. Interview Q&A

<details>
<summary>1. How do CSS Modules prevent class name collisions?</summary>

At build time, the bundler hashes every local class name (e.g., `.title` -> `.Card_title__a8f2c`) and exports a mapping object to JS. Two components can both define `.title` without colliding.
</details>

<details>
<summary>2. Do CSS Modules scope bare element selectors like `p` or `h2`?</summary>

No. Only class names, IDs, and `@keyframes` names are scoped. Bare element selectors remain global unless nested under a local class (e.g., `.root p`).
</details>

<details>
<summary>3. How do you pass dynamic runtime values (like progress percentage) to a CSS Module?</summary>

Bind a CSS custom property via the `style` prop (`style={{ "--progress": "75%" }}`) and reference `var(--progress)` inside the `.module.css` file.
</details>

<details>
<summary>4. How should a parent component customize the layout of a child styled with CSS Modules?</summary>

The child should accept a `className` prop and merge it onto its root element (`clsx(styles.root, className)`). The parent passes layout classes (margins, grid placement) without using `:global` to target internal classes.
</details>

<details>
<summary>5. Why are CSS Modules compatible with React Server Components?</summary>

They have zero JavaScript runtime—class names are static strings resolved at build time, requiring no client-side hooks, Context, or DOM `<style>` injection.
</details>

<details>
<summary>6. What is the difference between `styles.btn` and `clsx(styles.btn, className)`?</summary>

`clsx` safely filters out `undefined`, `false`, and `null`, preventing `"undefined"` from being rendered as a literal class name when `className` or a conditional class is omitted.
</details>

<details>
<summary>7. How can you get TypeScript autocomplete and error checking for CSS Module keys?</summary>

Use `typescript-plugin-css-modules` in `tsconfig.json` for editor diagnostics, or generate `.d.ts` files with `typed-css-modules` in CI.
</details>

<details>
<summary>8. When would you choose CSS Modules over Tailwind CSS v4?</summary>

When a team prefers authoring traditional CSS files, needs zero utility-class learning curve, or wants strict separation between `.tsx` markup and `.css` rules.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Scoped Card Component</summary>

```css
/* Card.module.css */
.root { padding: 1rem; border: 1px solid var(--border, #e5e7eb); border-radius: 0.5rem; }
.title { margin: 0 0 0.5rem; font-size: 1.125rem; }
```
```tsx
import type { ReactNode } from "react";
import clsx from "clsx";
import styles from "./Card.module.css";

export function Card({ title, children, className }: { title: string; children: ReactNode; className?: string }) {
  return (
    <section className={clsx(styles.root, className)}>
      <h2 className={styles.title}>{title}</h2>
      {children}
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): CamelCase Variant Map</summary>

```tsx
import clsx from "clsx";
import styles from "./Alert.module.css";

export function Alert({ tone, message }: { tone: "info" | "danger"; message: string }) {
  return <div role="alert" className={clsx(styles.alert, styles[tone])}>{message}</div>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): React 19 Scoped Input with `ref` Prop</summary>

```tsx
import type { ComponentProps } from "react";
import clsx from "clsx";
import styles from "./Input.module.css";

export function Input({ invalid, className, ref, ...props }: ComponentProps<"input"> & { invalid?: boolean }) {
  return (
    <input
      ref={ref}
      aria-invalid={invalid || undefined}
      className={clsx(styles.input, invalid && styles.invalid, className)}
      {...props}
    />
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Dynamic CSS Variable Bar</summary>

```tsx
import type { CSSProperties } from "react";
import styles from "./Bar.module.css";

export function Bar({ ratio }: { ratio: number }) {
  const pct = `${Math.round(Math.max(0, Math.min(1, ratio)) * 100)}%`;
  return <div className={styles.bar} style={{ "--fill": pct } as CSSProperties} />;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Vitest Verification of CSS Module Variants</summary>

```tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { Alert } from "./Alert";
import styles from "./Alert.module.css";

describe("Alert", () => {
  it("applies danger class without leaking undefined", () => {
    render(<Alert tone="danger" message="Disk full" />);
    const alert = screen.getByRole("alert");
    expect(alert).toHaveClass(styles.alert, styles.danger);
    expect(alert.className).not.toContain("undefined");
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Feature Badge (`domain/` + `ui/`)</summary>

```ts
// domain/stock.ts
export type StockLevel = "inStock" | "lowStock" | "outOfStock";
export function getStockLevel(qty: number): StockLevel {
  if (qty <= 0) return "outOfStock";
  if (qty < 5) return "lowStock";
  return "inStock";
}
```
```tsx
// ui/StockTag.tsx
import clsx from "clsx";
import type { StockLevel } from "../domain/stock";
import styles from "./StockTag.module.css";

export function StockTag({ level }: { level: StockLevel }) {
  return <span className={clsx(styles.tag, styles[level])}>{level}</span>;
}
```
</details>

---

**Navigation:** [← Previous: CSS Essentials](./00-css-essentials.md) | [Module Index](./README.md) | [Next: Tailwind CSS →](./02-tailwindcss.md)
