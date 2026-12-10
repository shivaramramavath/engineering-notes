# shadcn/ui

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero runtime library overhead beyond copied primitives (`radix-ui` / `@radix-ui/*`, `clsx`, `tailwind-merge`, `class-variance-authority`); React Compiler 1.0 auto-memoizes `cn(...)` class merges and event wrappers in presentational `ui/` components.

---

## 1. Concept Overview

**shadcn/ui** is not a traditional `node_modules` component library. It is a **code-distribution model and CLI** that copies accessible, styled components directly into your repository's `shared/ui/` (or `components/ui/`) directory. Once copied, you own the source code: you can edit styles, add variants, or refactor props without fighting theme overrides or waiting for upstream releases.

Under the hood, each generated component composes four building blocks:
1. **Headless primitives** ([Radix UI](https://www.radix-ui.com/) or [React Aria Components](https://react-spectrum.adobe.com/react-aria/)) for WAI-ARIA roles, keyboard navigation, and focus management.
2. **Tailwind CSS v4** (`@import "tailwindcss";` + `@theme` CSS variables) for zero-runtime utility styling.
3. **`class-variance-authority` (`cva`)** for type-safe variant APIs.
4. **`cn()`** (`clsx` + `tailwind-merge`) for deterministic class overrides.

```text
  feature/model/ (useProfileViewModel) ──props + callbacks──▶ shared/ui/Button (copied by shadcn CLI)
                                                                  │
                                                                  ├── Radix Slot / Primitive (a11y + ref)
                                                                  ├── cva() (variant classes)
                                                                  └── cn() (clsx + tailwind-merge)
```

In our layered architecture, shadcn/ui components belong strictly in `shared/ui/` (or feature `ui/`). They accept **props in, events out**, never import `api/`, `state/`, or `model/`, and use React 19's native `ref` prop instead of `forwardRef`.

---

## 2. Key Mechanics & Architecture

### Traditional Library vs. shadcn/ui Ownership Model

| Dimension | Traditional UI Library (MUI / Chakra) | shadcn/ui (Copied Source) |
| :--- | :--- | :--- |
| **Where code lives** | `node_modules/` (compiled) | Your repo (`src/shared/ui/`) |
| **Customization** | Theme tokens, `sx`, CSS specificity wars | Direct TypeScript/JSX file edits |
| **Upgrades** | `npm update` | CLI diff/overwrite + `git diff` merge |
| **Bundle impact** | Library runtime + tree-shaking | Only copied components + Radix primitives |
| **React 19 compatibility** | Wait for maintainer release | Edit `forwardRef` → `ref` prop immediately |

### Setup with Vite 8 + Tailwind CSS v4 + TypeScript

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install tailwindcss @tailwindcss/vite clsx tailwind-merge class-variance-authority radix-ui lucide-react
npx shadcn@latest init
npx shadcn@latest add button dialog
```

Configure `src/index.css` with Tailwind v4 CSS-first tokens:

```css
@import "tailwindcss";

@theme {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
}
```

### Technical Characteristics Table

| Characteristic | Behavior in shadcn/ui + React 19 |
| :--- | :--- |
| **Execution Phase** | Render phase computes `cn(variants({ ... }), className)`; Radix/DOM refs attach in commit phase. |
| **Batching Semantics** | Event handlers (`onClick`, `onOpenChange`) batch parent state updates automatically in React 19. |
| **StrictMode Behavior** | Safe under double-invocation; generated components are pure functions of props + Radix context. |
| **React Compiler Impact** | Compiler 1.0 memoizes `cn(...)` results and JSX elements when props (`variant`, `size`, `className`) are unchanged. |

---

## 3. Real-World Code Examples

### Basic: `cn()` Utility & React 19 `Button` Primitive (`shared/ui/`)

Modern React 19 removes `React.forwardRef`: `ref` is passed as a standard prop in `React.ComponentProps<"button">`.

```ts
// src/shared/utils/cn.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
// src/shared/ui/Button.tsx
import type { ComponentProps } from "react";
import { Slot } from "radix-ui";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

export const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        outline: "border border-input bg-background hover:bg-accent",
        destructive: "bg-destructive text-white hover:bg-destructive/90",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 px-3 text-xs",
        icon: "size-9",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  },
);

export type ButtonProps = ComponentProps<"button"> &
  VariantProps<typeof buttonVariants> & {
    asChild?: boolean;
  };

export function Button({
  className,
  variant,
  size,
  asChild = false,
  ref,
  ...props
}: ButtonProps) {
  const Comp = asChild ? Slot.Root : "button";
  return (
    <Comp
      ref={ref}
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  );
}
```

### Realistic: Layered Feature Composition (`domain/` + `model/` + `ui/`)

Never put data fetching or business rules inside a copied shadcn component. Keep `ui/` strictly presentational.

```ts
// src/features/billing/domain/invoice.ts
export interface InvoiceSummary {
  id: string;
  amountCents: number;
  status: "paid" | "overdue";
}

export function canRetryPayment(invoice: InvoiceSummary): boolean {
  return invoice.status === "overdue" && invoice.amountCents > 0;
}
```

```tsx
// src/features/billing/ui/InvoiceActionBar.tsx (Presentational UI only)
import { Button } from "../../../shared/ui/Button";

export interface InvoiceActionBarProps {
  invoiceId: string;
  canRetry: boolean;
  isRetrying: boolean;
  onRetry: (id: string) => void;
}

export function InvoiceActionBar({
  invoiceId,
  canRetry,
  isRetrying,
  onRetry,
}: InvoiceActionBarProps) {
  if (!canRetry) return null;
  return (
    <Button
      variant="destructive"
      size="sm"
      disabled={isRetrying}
      onClick={() => onRetry(invoiceId)}
    >
      {isRetrying ? "Retrying..." : "Retry Payment"}
    </Button>
  );
}
```

### Edge Case: `components.json` Alias Alignment

When moving generated files into `src/shared/ui/`, update `components.json` so `npx shadcn@latest add` targets your layered directories instead of creating a duplicate `src/components/ui/` folder:

```json
{
  "style": "new-york",
  "tailwind": { "css": "src/index.css", "cssVariables": true },
  "aliases": {
    "components": "@/shared",
    "ui": "@/shared/ui",
    "utils": "@/shared/utils/cn",
    "hooks": "@/shared/dom-hooks"
  }
}
```

### Failure Mode & Fix: Tailwind Class Conflict Without `twMerge`

```tsx
// Failure: string concatenation leaves both px-4 and px-8 in className;
// CSS source order decides the winner, not caller intent.
const badClass = `${"px-4 py-2"} ${"px-8"}`; // "px-4 py-2 px-8"

// Fix: cn() uses tailwind-merge to strip conflicting utilities.
const goodClass = cn("px-4 py-2", "px-8"); // "py-2 px-8"
```

```text
Output:
badClass  -> "px-4 py-2 px-8"
goodClass -> "py-2 px-8"
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useQuery` or Zustand inside `shared/ui/Button.tsx` | Violates `ui/` layer boundary; couples design-system primitive to server/client state | Keep `shared/ui/` props-only; inject data and callbacks from `model/` |
| Keeping `React.forwardRef` in React 19 components | Legacy React 17/18 pattern adds boilerplate and displayName noise | Accept `ref` directly in props via `ComponentProps<"button">` |
| Overwriting customized `ui/` files blindly with `--overwrite` | Replaces local design-system edits and accessibility fixes | Commit first, run `--overwrite`, and reconcile via `git diff` |
| Constructing dynamic Tailwind classes (`bg-${color}-500`) | Tailwind v4 static scanner cannot detect runtime string interpolation | Map finite states to static `cva` variant keys |
| Forgetting `className` last in `cn(variants(...), className)` | Variant defaults override caller layout classes (`mt-4`, `w-full`) | Always pass caller `className` as the final argument to `cn()` |
| Modifying Radix `Dialog`/`Select` keyboard handlers carelessly | Breaks WAI-ARIA focus restoration, roving tabindex, or `Esc` handling | Limit edits to styling/tokens; keep Radix behavior intact |

---

## 5. React Internals: Beneath the Abstraction

When `<Button asChild><a href="/billing">Billing</a></Button>` renders, `Slot.Root` from `radix-ui` inspects its single React element child (`<a>`), merges props (`className`, `style`, event handlers like `onClick`), and composes `ref` callbacks without inserting an extra wrapper DOM node. In React 19, `element.props.ref` is a normal prop rather than a special internal field, eliminating the `forwardRef` wrapper Fiber node in the React DevTools tree and reducing fiber allocation per primitive.

---

## 6. Performance, Bundling & React Compiler

- **Tree-shaking**: Copying only the components you use avoids shipping unused modals, date pickers, or data tables. Using unified `radix-ui` or scoped `@radix-ui/react-*` packages lets Vite 8 (Rolldown) tree-shake unused primitives.
- **Tailwind v4 CSS size**: Only utilities referenced as static strings in your source are emitted into the final CSS bundle.
- **React Compiler 1.0**: Automatically memoizes `cn(buttonVariants({ variant, size }), className)` and JSX output in `Button` without manual `useMemo`.

---

## 7. Accessibility (a11y) & Usability

- Radix primitives provide WAI-ARIA roles, `aria-disabled`, keyboard activation (`Enter`/`Space`), and focus-visible rings out of the box.
- Never replace `<button>` with `<div onClick={...}>`; use `<Button asChild><a href="...">` when navigating so screen readers and browser context menus treat links as links.
- Preserve `focus-visible:outline-2` or ring styles—removing focus outlines fails WCAG 2.2 SC 2.4.7 (Focus Visible) and SC 2.4.11 (Focus Not Obscured).

---

## 8. Testing & Verification Patterns

Test `shared/ui/` components in complete isolation with zero providers, routers, or query clients:

```tsx
// src/shared/ui/Button.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { createRef } from "react";
import { describe, expect, it, vi } from "vitest";
import { Button } from "./Button";

describe("Button", () => {
  it("merges custom className and forwards React 19 ref", async () => {
    const user = userEvent.setup();
    const onClick = vi.fn();
    const ref = createRef<HTMLButtonElement>();

    render(
      <Button ref={ref} variant="outline" className="px-8" onClick={onClick}>
        Save
      </Button>,
    );

    const btn = screen.getByRole("button", { name: "Save" });
    expect(ref.current).toBe(btn);
    expect(btn.className).toContain("px-8");

    await user.click(btn);
    expect(onClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `React.forwardRef` required for all `shared/ui/` primitives; `defaultProps` common | Legacy pattern; causes nested `ForwardRef(...)` wrappers in DevTools |
| **React 18** | Automatic batching + `useId()` adopted by Radix UI for deterministic ARIA IDs | `forwardRef` still required for ref forwarding |
| **React 19** | `ref` is a standard prop; `RefObject` cleanup functions supported; `useActionState` for form buttons | Run `npx codemod react/19/replace-forward-ref` or remove `forwardRef` from `shared/ui/` files |

---

## 10. Security & Hardening

- **Safe prop spreading**: Spreading `...props` onto `<button>` can pass unintended `dangerouslySetInnerHTML` if callers pass untrusted objects. Type props strictly with `ComponentProps<"button">` and never forward unvalidated JSON from an API directly into component props.
- **Link safety with `asChild`**: When using `<Button asChild><a href={url}>`, validate `url` in `domain/` to reject `javascript:` or `data:` schemes (allow only `https:`, `http:`, or relative `/` paths).

---

## 11. Real-World Case Study

A SaaS team migrated from an external UI library to shadcn/ui inside `src/shared/ui/` while enforcing `eslint-plugin-react-hooks` + `no-restricted-imports`. When a brand refresh changed button radii and focus rings across 40 screens, the team updated `buttonVariants` in one file (`src/shared/ui/Button.tsx`), ran `vitest run` on all props-only UI tests, and shipped zero regressions—without touching any `model/` or `domain/` code.

---

## 12. Interview Q&A

<details>
<summary>1. Why does shadcn/ui copy source files instead of publishing an npm package?</summary>
Copying source gives teams full ownership over markup, Tailwind classes, and React 19 ref/prop signatures without fighting library theme overrides or waiting for upstream patches. The trade-off is owning future merges manually via `git diff`.
</details>

<details>
<summary>2. What problem does `cn()` solve that `clsx` alone cannot?</summary>
`clsx` handles conditional class joining, but leaves conflicting Tailwind utilities (e.g., `px-4` and `px-8`) in the DOM where CSS stylesheet order wins. `cn()` wraps `clsx` with `tailwind-merge` so later utility classes deterministically override earlier ones.
</details>

<details>
<summary>3. How does React 19 simplify shadcn/ui component definitions?</summary>
React 19 passes `ref` as a regular prop, removing `React.forwardRef` boilerplate and `displayName` assignments from `Button`, `Input`, and `DialogContent`.
</details>

<details>
<summary>4. What is the `asChild` pattern and why use it?</summary>
`asChild` delegates rendering to Radix `Slot`, merging button classes, ARIA props, and refs onto a single child element (such as React Router's `<Link>`). This avoids invalid nested interactive HTML like `<button><a>...</a></button>`.
</details>

<details>
<summary>5. Where do shadcn/ui components belong in a layered React architecture?</summary>
Strictly in `shared/ui/` (or feature `ui/`). They must remain presentational (props in, events out) and never import `api/`, `state/`, `model/`, TanStack Query, or Zustand.
</details>

<details>
<summary>6. How do you safely upgrade a customized shadcn/ui component?</summary>
Commit local changes, run `npx shadcn@latest add <component> --overwrite`, and inspect `git diff` to selectively accept upstream accessibility or bug fixes while keeping your design-system tokens and variants.
</details>

<details>
<summary>7. Why should `className` always be passed last to `cn()`?</summary>
`tailwind-merge` resolves conflicts left-to-right; passing caller `className` last guarantees call-site layout or spacing overrides take precedence over `cva` defaults.
</details>

<details>
<summary>8. Why do dynamic Tailwind strings like ``bg-${tone}-500`` fail in production?</summary>
Tailwind CSS v4 statically scans source files for complete utility names. Dynamically interpolated strings are not emitted in the CSS bundle; use explicit `cva` variant keys instead.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a React 19 `Badge` Primitive Without `forwardRef`</summary>
Create `Badge` in `shared/ui/Badge.tsx` accepting `variant` (`default | secondary | outline`), `className`, and `ref` via `ComponentProps<"span">`.

```tsx
import type { ComponentProps } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "../utils/cn";

const badgeVariants = cva(
  "inline-flex items-center rounded-md px-2 py-0.5 text-xs font-medium",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground",
        secondary: "bg-secondary text-secondary-foreground",
        outline: "border border-border text-foreground",
      },
    },
    defaultVariants: { variant: "default" },
  },
);

type BadgeProps = ComponentProps<"span"> & VariantProps<typeof badgeVariants>;

export function Badge({ className, variant, ref, ...props }: BadgeProps) {
  return (
    <span ref={ref} className={cn(badgeVariants({ variant }), className)} {...props} />
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Configure `components.json` for Feature-Sliced `shared/ui/`</summary>
Update `components.json` so `npx shadcn@latest add` places components in `src/shared/ui` and imports `cn` from `@/shared/utils/cn`.

```json
{
  "style": "new-york",
  "tailwind": { "css": "src/index.css", "cssVariables": true },
  "aliases": {
    "components": "@/shared",
    "ui": "@/shared/ui",
    "utils": "@/shared/utils/cn",
    "hooks": "@/shared/dom-hooks"
  }
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Refactor a Fat Card Component into Layered `domain/` + `ui/`</summary>
Extract status-badge formatting out of a fat component into `domain/` so `ui/` only renders props.

```ts
// domain/projectStatus.ts
export type ProjectStatus = "active" | "paused";
export function getStatusLabel(status: ProjectStatus): string {
  return status === "active" ? "Active" : "Paused";
}
```

```tsx
// ui/ProjectBadge.tsx
import { Badge } from "../../../shared/ui/Badge";

export function ProjectBadge({ label, isActive }: { label: string; isActive: boolean }) {
  return <Badge variant={isActive ? "default" : "outline"}>{label}</Badge>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Render a Link Styled as a Destructive Button via `asChild`</summary>
Compose `Button` with `asChild` and validate external URLs in `domain/`.

```tsx
import { Button } from "../shared/ui/Button";

export function SafeExternalAction({ href, label }: { href: string; label: string }) {
  const safeHref = href.startsWith("https://") ? href : "#";
  return (
    <Button asChild variant="outline" size="sm">
      <a href={safeHref} rel="noopener noreferrer" target="_blank">
        {label}
      </a>
    </Button>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Props-Only Vitest Test Verifying `twMerge` Override</summary>
Test that `Button` removes conflicting `px-4` when `px-10` is passed via `className`.

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { Button } from "./Button";

describe("Button class override", () => {
  it("replaces default horizontal padding with caller px-10", () => {
    render(<Button className="px-10">Submit</Button>);
    const btn = screen.getByRole("button", { name: "Submit" });
    expect(btn.className).toContain("px-10");
    expect(btn.className).not.toContain("px-4");
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Enforce `shared/ui/` Import Boundaries with ESLint 10</summary>
Add a `no-restricted-imports` rule in `eslint.config.js` blocking `zustand` and `@tanstack/react-query` inside `src/shared/ui/**`.

```js
export default [
  {
    files: ["src/shared/ui/**/*.{ts,tsx}"],
    rules: {
      "no-restricted-imports": [
        "error",
        {
          paths: ["zustand", "@tanstack/react-query", "react-hook-form"],
          patterns: ["**/features/*/api/**", "**/features/*/state/**"],
        },
      ],
    },
  },
];
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Component Variants →](./01-component-variants.md)
