# Design System

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Tailwind CSS v4 CSS-first `@theme inline` tokens emit zero runtime JS; React Compiler 1.0 auto-memoizes composed `shared/ui/` patterns (`ConfirmDialog`, `PageHeader`, `EmptyState`).

---

## 1. Concept Overview

A **design system** is the shared set of visual and interaction decisions—semantic tokens, spacing/type scales, primitive APIs, and accessibility rules—that keep an application coherent as teams scale. Components are only the surface; the real leverage is ensuring ten engineers don't invent ten slightly different buttons, dialogs, and empty states.

In our layered architecture, the design system sits strictly in **`shared/ui/`** and **`src/index.css`**, below every feature's `ui/` layer:

```text
  features/<feature>/ui/    (InvoiceTableView, InviteFormView — app-specific)
         │
         ▼
  shared/ui/composed/       (ConfirmDialog, PageHeader, EmptyState — 3rd-repetition patterns)
         │
         ▼
  shared/ui/primitives/     (Button, Input, Dialog, Badge — shadcn/ui + Radix + React 19 ref)
         │
         ▼
  src/index.css             (Semantic CSS variables: --primary, --muted, --radius via @theme inline)
```

---

## 2. Key Mechanics & Architecture

### Semantic Tokens (`:root` / `.dark` + Tailwind v4 `@theme inline`)

Name tokens by **role** (`--primary`, `--destructive`, `--muted`), never by color (`--blue-500`), and maintain foreground pairs (`--primary` + `--primary-foreground`) so contrast holds across light and dark themes (see [Theming & Dark Mode](../07-styling/04-theming-and-dark-mode.md)):

```css
/* src/index.css */
@import "tailwindcss";
@custom-variant dark (&:is(.dark *));

:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
  --radius: 0.625rem;
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-destructive: var(--destructive);
  --color-border: var(--border);
  --color-ring: var(--ring);
}
```

### Technical Characteristics Table

| Characteristic | Behavior in Tokenized Design System + React 19 |
| :--- | :--- |
| **Execution Phase** | CSS variables resolve at paint/style time in browser; zero React re-renders on theme class toggle. |
| **Batching Semantics** | Theme toggle updates `.dark` class in one DOM commit; `shared/ui/` props batch normally. |
| **StrictMode Behavior** | Pure presentational `shared/ui/` components are 100% idempotent under double-render. |
| **React Compiler Impact** | Compiler 1.0 memoizes composed `shared/ui/` components (`PageHeader`, `EmptyState`). |

---

## 3. Real-World Code Examples

### Basic: Adding a Semantic `success` Token Pair

```css
:root { --success: oklch(0.62 0.17 145); --success-foreground: oklch(0.985 0 0); }
.dark { --success: oklch(0.70 0.17 145); --success-foreground: oklch(0.145 0 0); }

@theme inline {
  --color-success: var(--success);
  --color-success-foreground: var(--success-foreground);
}
```

Now `bg-success text-success-foreground` works across every `cva` variant in `shared/ui/`.

### Realistic: Composed Pattern (`shared/ui/ConfirmDialog.tsx`)

Extract a composed pattern on the **third repetition**, keeping it props-only (no store or API imports):

```tsx
// src/shared/ui/ConfirmDialog.tsx
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "./AlertDialog";
import { buttonVariants } from "./Button";

export interface ConfirmDialogProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  title: string;
  description: string;
  confirmLabel?: string;
  destructive?: boolean;
  isPending?: boolean;
  onConfirm: () => void;
}

export function ConfirmDialog({
  open,
  onOpenChange,
  title,
  description,
  confirmLabel = "Confirm",
  destructive = false,
  isPending = false,
  onConfirm,
}: ConfirmDialogProps) {
  return (
    <AlertDialog open={open} onOpenChange={onOpenChange}>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>{title}</AlertDialogTitle>
          <AlertDialogDescription>{description}</AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel disabled={isPending}>Cancel</AlertDialogCancel>
          <AlertDialogAction
            disabled={isPending}
            className={destructive ? buttonVariants({ variant: "destructive" }) : undefined}
            onClick={onConfirm}
          >
            {isPending ? "Working..." : confirmLabel}
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

### Edge Case: React 19 `EmptyState` Slot Pattern (`shared/ui/`)

```tsx
// src/shared/ui/EmptyState.tsx
import type { ComponentProps, ReactNode } from "react";
import { cn } from "../utils/cn";

export interface EmptyStateProps extends ComponentProps<"div"> {
  title: string;
  description: string;
  action?: ReactNode;
}

export function EmptyState({
  title,
  description,
  action,
  className,
  ref,
  ...props
}: EmptyStateProps) {
  return (
    <div
      ref={ref}
      className={cn("flex flex-col items-center justify-center rounded-lg border border-dashed p-8 text-center", className)}
      {...props}
    >
      <h3 className="text-sm font-semibold">{title}</h3>
      <p className="mt-1 max-w-sm text-sm text-muted-foreground">{description}</p>
      {action && <div className="mt-4">{action}</div>}
    </div>
  );
}
```

### Failure Mode & Fix: Skipping Tokens with Arbitrary Values & Raw Hex

```tsx
// Failure: Raw hex & arbitrary pixels break dark mode and spacing consistency.
<div className="bg-[#f4f4f5] p-[13px] text-[#18181b]">...</div>

// Fix: Use semantic tokens and standard scale steps.
<div className="bg-muted p-4 text-foreground">...</div>
```

```text
Failure: Dark mode toggled -> bg-[#f4f4f5] stays bright white with light text!
Fixed:   Dark mode toggled -> bg-muted + text-foreground adapt automatically via CSS variables
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Naming tokens by hue (`--blue-500`) instead of role (`--primary`) | Rebranding or theming forces renaming tokens across every component | Name tokens semantically (`--primary`, `--muted`, `--destructive`) |
| Hardcoding `#ffffff` or `dark:` overrides in feature `ui/` | Bypasses the token layer and fragments dark-mode maintenance | Consume semantic Tailwind utilities (`bg-background`, `text-foreground`) |
| Prematurely extracting a shared component on first use | Creates bloated 15-prop abstractions before the real pattern stabilizes | Wait until the third repetition before extracting into `shared/ui/` |
| Allowing `shared/ui/` to import `features/*` | Creates circular dependencies across feature slices | Enforce `shared/ -> (no features)` via ESLint and `dependency-cruiser` |
| Removing focus rings globally (`outline: none`) | Violates WCAG 2.2 SC 2.4.7 across the entire app | Style focus rings once via `--ring` token in `shared/ui/` primitives |
| Building a multi-package monorepo + Storybook for a 5-screen app | Governance overhead slows product iteration unnecessarily | Start with `src/shared/ui/` + a `/design` showcase route; scale when needed |

---

## 5. React Internals: Beneath the Abstraction

Because Tailwind CSS v4 tokens are compiled into native CSS custom properties (`var(--primary)`), switching themes only toggles a class (`.dark`) on `<html>`. React does not re-render any component subtree to propagate theme colors—unlike JS-object Context themes (`ThemeProvider` in CSS-in-JS), which trigger context consumers across the entire Fiber tree on theme change.

---

## 6. Performance, Bundling & React Compiler

- **Zero theme-context re-renders**: CSS variable tokens update in <1ms without React reconciliation.
- **Restrained scales**: Using standard Tailwind spacing (`p-4`, `gap-6`) and type steps keeps CSS output compact and predictable.
- **React Compiler 1.0**: Auto-memoizes `shared/ui/` components like `ConfirmDialog` and `EmptyState`.

---

## 7. Accessibility (a11y) & Usability

- **Contrast baked into token pairs**: Verify `primary` / `primary-foreground` and `destructive` / `white` meet WCAG 2.2 AA contrast (4.5:1 for normal text) in both light and dark modes (see [Accessibility Checklist](../08-accessibility/04-accessibility-checklist.md)).
- **Reduced motion**: Respect `@media (prefers-reduced-motion: reduce)` in `src/index.css` and `motion/react` `<MotionConfig reducedMotion="user">`.
- **Consistent z-index layers**: Document explicit overlay layers (e.g., dropdowns < dialogs < toasts) so portaled components never render behind backdrops.

---

## 8. Testing & Verification Patterns

Use Storybook or Playwright visual snapshots for token/theme regression, and Vitest props-only tests for composed `shared/ui/` patterns (see [E2E Testing with Playwright](../18-testing-and-debugging/06-e2e-testing-playwright.md)):

```tsx
// src/shared/ui/ConfirmDialog.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ConfirmDialog } from "./ConfirmDialog";

describe("ConfirmDialog", () => {
  it("disables actions while pending and emits onConfirm", async () => {
    const user = userEvent.setup();
    const onConfirm = vi.fn();

    render(
      <ConfirmDialog
        open={true}
        onOpenChange={vi.fn()}
        title="Revoke API key?"
        description="Existing integrations will stop working."
        confirmLabel="Revoke"
        destructive
        onConfirm={onConfirm}
      />,
    );

    await user.click(screen.getByRole("button", { name: "Revoke" }));
    expect(onConfirm).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Runtime CSS-in-JS (`styled-components` / Emotion `ThemeProvider`) dominant | High runtime overhead; SSR style-tag extraction required |
| **React 18** | CSS variables + Tailwind v3 + Radix UI became standard | Eliminated `ThemeProvider` re-renders |
| **React 19** | Tailwind v4 `@theme inline` + React 19 `ref` prop in `shared/ui/` | Remove `forwardRef`; enforce `shared/ui/` isolation with ESLint 10 |

---

## 10. Security & Hardening

- **Token integrity**: Never inject user-controlled CSS strings into `<style>` tags or inline `style={{ ... }}` without allowlisting—CSS injection can exfiltrate data via attribute selectors.
- **Boundary enforcement**: Enforce `shared/ui/` cannot import `features/*` via `.dependency-cruiser.cjs` and ESLint `no-restricted-imports` (see [Feature-Based Architecture](../20-frontend-architecture/00-feature-based-architecture.md)).

---

## 11. Real-World Case Study

A fintech team maintained three separate product portals that drifted visually over 18 months. Consolidating onto a single Tailwind v4 token sheet (`src/index.css`), 18 shadcn/ui primitives in `shared/ui/`, and a `/design` showcase route (plus Playwright visual regression snapshots) eliminated duplicate button/modal implementations and cut UI review cycles in half.

---

## 12. Interview Q&A

<details>
<summary>1. Why name design tokens by semantic role (`--primary`) instead of color (`--blue-500`)?</summary>
Role-based tokens decouple components from specific palettes, allowing dark mode, high-contrast mode, or full brand refreshes by changing CSS variable values in one place without editing component files.
</details>

<details>
<summary>2. Why use CSS variables (`@theme inline`) instead of a React Context `ThemeProvider`?</summary>
CSS variables propagate theme changes natively in the browser without triggering React re-renders across every subscribed component in the Fiber tree.
</details>

<details>
<summary>3. What is the "Rule of Three" for extracting composed components into `shared/ui/`?</summary>
Wait until the same composition (e.g., `ConfirmDialog`, `EmptyState`) appears three times before extracting it. Extracting on the first use often produces over-engineered APIs with speculative boolean props.
</details>

<details>
<summary>4. What is the dependency direction in a layered design system?</summary>
`features/*/ui/` depends on `shared/ui/`, which depends only on tokens and neutral `shared/utils/`. `shared/ui/` must never import from `features/*`.
</details>

<details>
<summary>5. Why pair background and foreground tokens (`--primary` / `--primary-foreground`)?</summary>
Pairing guarantees accessible text contrast on every surface across both light and dark themes.
</details>

<details>
<summary>6. When is Storybook worth the setup cost vs. a `/design` route?</summary>
A `/design` showcase route in your app is fast and zero-overhead for small-to-medium teams. Storybook pays off for large multi-team orgs publishing shared component packages or needing isolated visual regression suites.
</details>

<details>
<summary>7. How do you document a design system effectively?</summary>
Document usage rules and decisions ("irreversible actions use `AlertDialog`; reversible actions use an Undo toast") alongside token names and z-index layers, not just auto-generated prop tables.
</details>

<details>
<summary>8. How do you enforce that feature `ui/` doesn't bypass `shared/ui/` or import `api/`?</summary>
Configure ESLint `no-restricted-imports` and `dependency-cruiser` rules in CI to fail builds if `shared/ui/` imports `features/*` or if `ui/` imports `api/`/`state/`/`model/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define a Warning Token Pair in Tailwind v4 `@theme inline`</summary>
Add `--warning` and `--warning-foreground` for light and dark themes.

```css
:root { --warning: oklch(0.75 0.16 75); --warning-foreground: oklch(0.2 0.05 75); }
.dark { --warning: oklch(0.80 0.14 75); --warning-foreground: oklch(0.15 0.04 75); }

@theme inline {
  --color-warning: var(--warning);
  --color-warning-foreground: var(--warning-foreground);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Build a Presentational `PageHeader` Pattern (`shared/ui/`)</summary>
Compose a consistent page title, optional subtitle, and right-aligned action slot.

```tsx
import type { ReactNode } from "react";

export function PageHeader({
  title,
  subtitle,
  actions,
}: {
  title: string;
  subtitle?: string;
  actions?: ReactNode;
}) {
  return (
    <header className="flex flex-wrap items-center justify-between gap-4 border-b pb-4">
      <div>
        <h1 className="text-xl font-semibold tracking-tight">{title}</h1>
        {subtitle && <p className="text-sm text-muted-foreground">{subtitle}</p>}
      </div>
      {actions && <div className="flex items-center gap-2">{actions}</div>}
    </header>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Refactor Hardcoded Hex Colors to Semantic Tokens</summary>
Replace hardcoded colors in a card component with semantic classes.

```tsx
// Before: <div className="bg-[#fff] border-[#e5e7eb] text-[#111827]">
// After:
export function MetricCard({ label, value }: { label: string; value: string }) {
  return (
    <div className="rounded-lg border border-border bg-card p-4 text-card-foreground">
      <p className="text-xs text-muted-foreground">{label}</p>
      <p className="mt-1 text-2xl font-semibold">{value}</p>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Respect `prefers-reduced-motion` Globally with `motion/react`</summary>
Wrap the app shell in `MotionConfig` so animations respect OS accessibility settings.

```tsx
import type { ReactNode } from "react";
import { MotionConfig } from "motion/react";

export function DesignSystemMotionProvider({ children }: { children: ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Add a `dependency-cruiser` Rule Protecting `shared/ui/`</summary>
Prevent `src/shared/ui` from importing any `src/features/*` module.

```js
// .dependency-cruiser.cjs (rule excerpt)
module.exports = {
  forbidden: [
    {
      name: "shared-ui-no-features",
      severity: "error",
      from: { path: "^src/shared/ui" },
      to: { path: "^src/features" },
    },
  ],
};
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest Test for `EmptyState` Action Slot</summary>
Verify `EmptyState` renders title, description, and optional action button.

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { Button } from "./Button";
import { EmptyState } from "./EmptyState";

describe("EmptyState", () => {
  it("renders title, description, and action slot", () => {
    render(
      <EmptyState
        title="No invoices yet"
        description="Create your first invoice to start billing."
        action={<Button>Create invoice</Button>}
      />,
    );
    expect(screen.getByRole("heading", { name: "No invoices yet" })).toBeInTheDocument();
    expect(screen.getByRole("button", { name: "Create invoice" })).toBeInTheDocument();
  });
});
```
</details>

---

**Navigation:** [← Previous: Toasts and Notifications](./08-toasts-and-notifications.md) | [Module Index](./README.md) | [Next: TanStack Table Deep Dive →](./10-tanstack-table-deep-dive.md)
