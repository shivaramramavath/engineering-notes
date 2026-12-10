# Component Variants

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `class-variance-authority` (`cva`) is ~1 KB minified+gzipped with zero React dependency; React Compiler 1.0 auto-memoizes variant class resolution when `variant`, `size`, and `className` props are stable.

---

## 1. Concept Overview

A single UI primitive often has multiple visual dimensions: a `Button` has `variant` (`default`, `outline`, `destructive`), `size` (`sm`, `md`, `lg`), and state (`disabled`, `loading`). Writing nested template-literal ternaries quickly becomes unreadable, untyped, and prone to Tailwind class collisions.

**`class-variance-authority` (`cva`)** solves this by turning visual states into a declarative configuration object with automatic TypeScript inference (`VariantProps<typeof variants>`). Combined with `cn()` (`clsx` + `tailwind-merge`) and Radix `Slot` (`asChild`), it gives `shared/ui/` primitives a clean, predictable styling API.

```text
  Props ({ variant, size, className })
       │
       ▼
  cva(base, { variants, compoundVariants, defaultVariants })
       │
       ▼
  cn(variantClasses, className)   ◀── tailwind-merge resolves conflicts (last wins)
       │
       ▼
  <button ref={ref} className={...} />  (or <Slot.Root> when asChild=true)
```

In our layered architecture, **variants represent appearance only** in `shared/ui/` or `ui/`. Business meaning (e.g., mapping `"overdue"` invoice status to `variant="destructive"`) belongs in `domain/` or `model/`, never inside `cva`.

---

## 2. Key Mechanics & Architecture

### Core `cva` Anatomy

1. **Base classes**: Always applied regardless of variant.
2. **`variants`**: Named dimensions (`variant`, `size`, `tone`) mapping finite keys to static Tailwind strings.
3. **`compoundVariants`**: Extra classes applied only when multiple variant conditions match simultaneously.
4. **`defaultVariants`**: Fallback keys when props are `undefined`.

### Technical Characteristics Table

| Characteristic | Behavior in `cva` + React 19 |
| :--- | :--- |
| **Execution Phase** | Pure function executed during React render; produces a deterministic class string before commit. |
| **Batching Semantics** | Variant prop changes from batched parent state updates recompute once per commit. |
| **StrictMode Behavior** | Completely pure and idempotent under React 19 StrictMode double-renders. |
| **React Compiler Impact** | Compiler 1.0 caches the `cn(badgeVariants({ variant, size }), className)` string between renders when inputs match. |

---

## 3. Real-World Code Examples

### Basic: `Badge` with `cva` & React 19 `ref` Prop (`shared/ui/`)

```tsx
// src/shared/ui/Badge.tsx
import type { ComponentProps } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

export const badgeVariants = cva(
  "inline-flex items-center rounded-md px-2 py-0.5 text-xs font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground",
        secondary: "bg-secondary text-secondary-foreground",
        outline: "border border-border text-foreground",
        destructive: "bg-destructive text-white",
      },
      size: {
        sm: "text-xs px-2 py-0.5",
        lg: "text-sm px-3 py-1",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "sm",
    },
  },
);

export type BadgeProps = ComponentProps<"span"> & VariantProps<typeof badgeVariants>;

export function Badge({ className, variant, size, ref, ...props }: BadgeProps) {
  return (
    <span
      ref={ref}
      className={cn(badgeVariants({ variant, size }), className)}
      {...props}
    />
  );
}
```

### Realistic: Compound Variants & Polymorphic `asChild` (`shared/ui/`)

Use `compoundVariants` sparingly for combinations that require distinct styling, and `Slot.Root` (`radix-ui`) for polymorphic rendering.

```tsx
// src/shared/ui/Callout.tsx
import type { ComponentProps } from "react";
import { Slot } from "radix-ui";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

export const calloutVariants = cva("rounded-lg border p-4 text-sm", {
  variants: {
    tone: {
      info: "border-border",
      danger: "border-destructive/50",
    },
    emphasis: {
      subtle: "",
      strong: "font-semibold",
    },
  },
  compoundVariants: [
    { tone: "danger", emphasis: "strong", class: "bg-destructive text-white" },
    { tone: "danger", emphasis: "subtle", class: "bg-destructive/10 text-destructive" },
  ],
  defaultVariants: { tone: "info", emphasis: "subtle" },
});

export type CalloutProps = ComponentProps<"div"> &
  VariantProps<typeof calloutVariants> & { asChild?: boolean };

export function Callout({
  tone,
  emphasis,
  asChild = false,
  className,
  ref,
  ...props
}: CalloutProps) {
  const Comp = asChild ? Slot.Root : "div";
  return (
    <Comp
      ref={ref}
      className={cn(calloutVariants({ tone, emphasis }), className)}
      {...props}
    />
  );
}
```

### Edge Case: Mapping Domain Status to UI Variant in `model/`

Never teach `Badge` about domain enums like `"past_due"` or `"trialing"`. Map domain status to presentation variants in `domain/` or `model/`.

```ts
// src/features/subscriptions/domain/statusPresentation.ts
export type SubscriptionStatus = "active" | "past_due" | "canceled";
export type BadgeTone = "default" | "destructive" | "outline";

const STATUS_TONE: Record<SubscriptionStatus, BadgeTone> = {
  active: "default",
  past_due: "destructive",
  canceled: "outline",
};

export function toBadgeTone(status: SubscriptionStatus): BadgeTone {
  return STATUS_TONE[status];
}
```

### Failure Mode & Fix: `cva` Without `twMerge`

```tsx
// Failure: cva() concatenates strings without resolving conflicts.
const raw = badgeVariants({ size: "lg" }) + " px-6";
// -> "inline-flex ... text-sm px-3 py-1 px-6" (both px-3 and px-6 present!)

// Fix: cn() removes conflicting px-3 so px-6 deterministically wins.
const merged = cn(badgeVariants({ size: "lg" }), "px-6");
```

```text
Output:
raw    -> "... text-sm px-3 py-1 px-6"
merged -> "... text-sm py-1 px-6"
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Boolean explosion (`isPrimary`, `isGhost`, `isLarge`) | Allows impossible states (`isPrimary && isGhost`) | Use a single discriminated `variant` / `size` prop via `cva` |
| Dynamic class interpolation (`` `bg-${tone}-500` ``) | Invisible to Tailwind v4 static CSS scanner | Enumerate complete static class strings inside `variants` |
| Encoding business logic in `cva` (`variant="overdue"`) | Couples `shared/ui/` primitive to a single feature domain | Name variants semantically (`default`, `destructive`) and map in `domain/` |
| Passing `className` inside `badgeVariants({ className })` without `cn()` | `cva`'s built-in `className` concatenates without `twMerge` | Wrap `badgeVariants({ variant, size })` inside `cn(..., className)` |
| Using `asChild` with a custom component that drops `ref` or `...props` | `Slot` cannot attach merged `className`, handlers, or `ref` | Ensure target child accepts and forwards `ref` and `...props` to a DOM element |
| Overusing `compoundVariants` for unrelated layouts | Signals two distinct components forced into one API | Split into separate presentational components |

---

## 5. React Internals: Beneath the Abstraction

`cva` itself is pure JavaScript string assembly—zero hooks, zero context, zero Fiber overhead. When combined with `asChild`, Radix `Slot.Root` clones the single child React element via `React.cloneElement` (merging `className` strings, chaining event handlers, and composing `ref` callbacks). In React 19, `ref` is read directly from `child.props.ref` without special-case `forwardRef` checks, and `Slot` returns a cleanup-aware ref callback when needed.

---

## 6. Performance, Bundling & React Compiler

- **Zero runtime CSS-in-JS**: Unlike `styled-components` or Emotion, `cva` injects no `<style>` tags at runtime and requires no React Context theme provider.
- **Exporting `*Variants` separately**: Exporting `buttonVariants` lets non-button elements (like React Router `<Link className={buttonVariants({ variant: "outline" })}>`) reuse styles without even mounting `Slot`.
- **React Compiler 1.0**: Automatically memoizes variant lookups and JSX trees in presentational components.

---

## 7. Accessibility (a11y) & Usability

- **Never use `variant` to fake semantics**: A `<div className={buttonVariants()}>` is not keyboard focusable and lacks `role="button"`. Use `<button>` or `<Button asChild><a href="...">`.
- **Color-only variants**: Never rely solely on `variant="destructive"` (red) vs `variant="default"` (green/blue) to communicate status—pair with clear text labels or icons (WCAG 2.2 SC 1.4.1 Use of Color).
- **Focus rings**: Keep `focus-visible:outline-2` in the `cva` base string so every variant inherits compliant focus indicators.

---

## 8. Testing & Verification Patterns

Test `cva` variants at two levels: pure `domain/` mapping tests and props-only `ui/` rendering tests.

```tsx
// src/shared/ui/Badge.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { Badge } from "./Badge";

describe("Badge variants", () => {
  it("applies default variant and allows className override", () => {
    render(
      <Badge variant="destructive" size="lg" className="px-6">
        Failed
      </Badge>,
    );
    const el = screen.getByText("Failed");
    expect(el.className).toContain("bg-destructive");
    expect(el.className).toContain("px-6");
    expect(el.className).not.toContain("px-3");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required on `cva` + `asChild` components | Verbose generic types with `ForwardRefExoticComponent` |
| **React 18** | Same `forwardRef` requirement; `cva` gained wide adoption via shadcn/ui | No breaking changes to `cva` |
| **React 19** | `ref` is a normal prop in `ComponentProps<"button">`; ref callbacks support cleanup | Remove `forwardRef`; destructure `ref` directly and pass to `<Comp ref={ref} />` |

---

## 10. Security & Hardening

- **Untrusted variant props**: In TypeScript, `VariantProps` restricts `variant` at compile time, but if props ever originate from unvalidated JSON/URL params, validate against a Zod enum in `domain/` before passing to `ui/` so invalid keys fall back safely to `defaultVariants`.
- **Safe `asChild` targets**: Never pass user-controlled HTML tags or unvalidated external URLs into `<Button asChild><a href={...}>`.

---

## 11. Real-World Case Study

An enterprise analytics dashboard initially had 14 boolean props on `<ActionButton>` (`isPrimary`, `isSmall`, `isDanger`, `isFullWidth`, `isIconOnly`). Developers frequently passed conflicting flags (`isPrimary isDanger`), causing unpredictable styles. Refactoring to a single `cva` config with `variant`, `size`, and `fullWidth` variants reduced component code by 45%, eliminated impossible prop combinations at compile time, and made `ui/` tests trivial.

---

## 12. Interview Q&A

<details>
<summary>1. Why prefer `cva` variants over multiple boolean props like `isPrimary` and `isOutline`?</summary>
Boolean props allow contradictory combinations (`isPrimary && isOutline`) and explode combinatorially. A `variant` union enforces mutually exclusive visual states at the TypeScript level.
</details>

<details>
<summary>2. What does `VariantProps<typeof buttonVariants>` extract?</summary>
It infers a TypeScript object type containing optional keys for every dimension in `variants` (e.g., `{ variant?: "default" | "outline" | null; size?: "sm" | "lg" | null }`), keeping props synchronized with the style config.
</details>

<details>
<summary>3. When should you use `compoundVariants`?</summary>
Only when a specific combination of two or more variants needs styles that neither variant applies individually—such as `tone: "danger"` + `emphasis: "strong"` switching from tinted background to solid fill.
</details>

<details>
<summary>4. Why wrap `cva(...)` in `cn(..., className)` instead of passing `className` directly to `cva`?</summary>
`cva` performs simple string concatenation, leaving conflicting Tailwind utilities in the DOM. `cn()` runs `tailwind-merge` so caller overrides cleanly strip conflicting base/variant utilities.
</details>

<details>
<summary>5. How does `asChild` work without adding an extra DOM wrapper?</summary>
Radix `Slot.Root` clones the single child element, merges `className`, `style`, event handlers, and `ref`, and renders that child directly instead of a wrapper `<button>` or `<div>`.
</details>

<details>
<summary>6. Why should `cva` variant names describe visual intent rather than business state?</summary>
Naming variants `destructive` or `outline` keeps `shared/ui/` reusable across domains. Mapping `"overdue"` or `"failed"` to `"destructive"` belongs in `domain/` or `model/`.
</details>

<details>
<summary>7. Can `cva` be used outside React components?</summary>
Yes. `cva()` returns a plain JavaScript function that outputs a class string, so it works in vanilla TypeScript, server templates, or directly inside React Router `<Link className={buttonVariants({ variant: "ghost" })}>`.
</details>

<details>
<summary>8. How does React 19 change typing a `cva` component that accepts `ref`?</summary>
`ComponentProps<"button">` in `@types/react` 19 already includes `ref?: Ref<HTMLButtonElement>`, so you can accept `ref` as a standard prop without `React.forwardRef`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a `Tag` Component with `tone` and `size` Variants</summary>
Implement `Tag` in `shared/ui/Tag.tsx` using `cva`, `cn`, and React 19 `ref`.

```tsx
import type { ComponentProps } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

const tagVariants = cva("inline-flex items-center rounded-full font-medium", {
  variants: {
    tone: {
      neutral: "bg-muted text-muted-foreground",
      info: "bg-blue-100 text-blue-900",
    },
    size: {
      sm: "px-2 py-0.5 text-xs",
      md: "px-3 py-1 text-sm",
    },
  },
  defaultVariants: { tone: "neutral", size: "sm" },
});

export function Tag({
  tone,
  size,
  className,
  ref,
  ...props
}: ComponentProps<"span"> & VariantProps<typeof tagVariants>) {
  return <span ref={ref} className={cn(tagVariants({ tone, size }), className)} {...props} />;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Style a React Router `Link` Using `buttonVariants`</summary>
Apply `buttonVariants` directly to `<Link>` without `Slot` or extra wrapper markup.

```tsx
import { Link } from "react-router";
import { buttonVariants } from "../shared/ui/Button";

export function BackToDashboardLink() {
  return (
    <Link to="/dashboard" className={buttonVariants({ variant: "outline", size: "sm" })}>
      Back to Dashboard
    </Link>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Add a `compoundVariants` Rule for `Banner`</summary>
Create a `Banner` where `tone: "warning"` + `solid: true` applies high-contrast amber styling.

```tsx
import type { ComponentProps } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

const bannerVariants = cva("rounded-md border p-3 text-sm", {
  variants: {
    tone: {
      neutral: "border-border",
      warning: "border-amber-500/50",
    },
    solid: {
      false: "bg-transparent",
      true: "",
    },
  },
  compoundVariants: [
    { tone: "warning", solid: true, class: "bg-amber-500 text-amber-950 border-amber-600" },
  ],
  defaultVariants: { tone: "neutral", solid: false },
});

export function Banner({
  tone,
  solid,
  className,
  ref,
  ...props
}: ComponentProps<"div"> & VariantProps<typeof bannerVariants>) {
  return (
    <div ref={ref} className={cn(bannerVariants({ tone, solid }), className)} {...props} />
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Separate Domain Status Mapping from `Badge` UI</summary>
Write a pure `domain/` mapper that converts `BuildStatus` (`"passed" | "failed" | "queued"`) into `Badge` props, keeping `Badge` domain-agnostic.

```ts
// domain/buildPresentation.ts
export type BuildStatus = "passed" | "failed" | "queued";

export function getBuildBadgeProps(status: BuildStatus) {
  switch (status) {
    case "passed":
      return { variant: "default" as const, label: "Passed" };
    case "failed":
      return { variant: "destructive" as const, label: "Failed" };
    case "queued":
      return { variant: "outline" as const, label: "Queued" };
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Build a Polymorphic `Surface` Primitive with `asChild` + `ref`</summary>
Create `Surface` that renders a `div` by default or merges into a child element (`section`, `article`, `a`) via `Slot.Root`.

```tsx
import type { ComponentProps } from "react";
import { Slot } from "radix-ui";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

const surfaceVariants = cva("rounded-xl border bg-card text-card-foreground", {
  variants: {
    elevation: { flat: "shadow-none", raised: "shadow-md" },
    padding: { none: "p-0", md: "p-6" },
  },
  defaultVariants: { elevation: "flat", padding: "md" },
});

export function Surface({
  asChild = false,
  elevation,
  padding,
  className,
  ref,
  ...props
}: ComponentProps<"div"> & VariantProps<typeof surfaceVariants> & { asChild?: boolean }) {
  const Comp = asChild ? Slot.Root : "div";
  return (
    <Comp
      ref={ref}
      className={cn(surfaceVariants({ elevation, padding }), className)}
      {...props}
    />
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `cva` Conflict Resolution & Ref Forwarding in Vitest</summary>
Verify `Callout` strips `p-4` when `p-8` is passed and attaches a React 19 `ref`.

```tsx
import { render, screen } from "@testing-library/react";
import { createRef } from "react";
import { describe, expect, it } from "vitest";
import { Callout } from "./Callout";

describe("Callout", () => {
  it("applies compoundVariant and overrides padding", () => {
    const ref = createRef<HTMLDivElement>();
    render(
      <Callout ref={ref} tone="danger" emphasis="strong" className="p-8">
        Critical error
      </Callout>,
    );
    const el = screen.getByText("Critical error");
    expect(ref.current).toBe(el);
    expect(el.className).toContain("bg-destructive");
    expect(el.className).toContain("p-8");
    expect(el.className).not.toContain("p-4");
  });
});
```
</details>

---

**Navigation:** [← Previous: shadcn/ui](./00-shadcn-ui.md) | [Module Index](./README.md) | [Next: Dialogs and Modals →](./02-dialogs-and-modals.md)
