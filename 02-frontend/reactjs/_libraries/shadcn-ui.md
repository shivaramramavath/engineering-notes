# shadcn/ui (`shadcn` CLI + Radix UI + Tailwind v4)

- **Category**: UI Primitives & Design System
- **Package**: CLI-copied source (`shadcn`) built on `@radix-ui/*`, `class-variance-authority`, `clsx`, `tailwind-merge`
- **Version tested**: `shadcn@2.x` + Tailwind CSS `v4.x` + React `19.3` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/ui/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`shadcn/ui` is a copy-paste component architecture, **not** a runtime npm component dependency. Its CLI copies accessible Radix UI + Tailwind CSS v4 + Class Variance Authority (CVA) source files directly into your `shared/ui/` directory so you own, customize, and maintain every line.

**Use `shadcn/ui` when:**
- You want a customizable, accessible design system in `shared/ui/` without fighting third-party theme overrides.
- You already use Tailwind CSS v4 and Radix UI primitives.

**Do NOT use `shadcn/ui` when:**
- You want a pre-compiled, versioned npm design-system package managed by a separate platform team.
- You are tempted to place feature business logic, `useQuery`, or `useForm` inside `shared/ui/` components — keep `shared/ui/` strictly presentational.

---

## 2. Installation & Setup

Initialize in a Vite 8 + Tailwind v4 project:

```bash
npx shadcn@latest init
npx shadcn@latest add button dialog input
```

In `components.json`, point UI primitives to `src/shared/ui` (matching `RR_ARCHITECTURE_RULES.md`) and utilities to `src/shared/utils/cn.ts`:

```ts
// src/shared/utils/cn.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

---

## 3. Minimal Layered Example

In React 19, `ref` is a regular prop — **do not** wrap new `shared/ui/` components in `React.forwardRef`:

```tsx
// shared/ui/Button.tsx
// React 19: ref is a regular prop; zero feature imports
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import type { ComponentPropsWithRef } from 'react';
import { cn } from '../utils/cn';

export const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-8 px-3 text-xs',
        lg: 'h-11 px-8',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  },
);

export interface ButtonProps
  extends ComponentPropsWithRef<'button'>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

export function Button({
  className,
  variant,
  size,
  asChild = false,
  ref,
  ...props
}: ButtonProps) {
  const Comp = asChild ? Slot : 'button';
  return (
    <Comp
      ref={ref}
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  );
}
```

```tsx
// features/team/ui/InviteTriggerBar.tsx
// Presentational UI ONLY — composes shared/ui/Button via props
import { Button } from '../../../shared/ui/Button';

export interface InviteTriggerBarProps {
  pendingCount: number;
  onOpenInvite: () => void;
}

export function InviteTriggerBar({ pendingCount, onOpenInvite }: InviteTriggerBarProps) {
  return (
    <div className="flex items-center justify-between rounded-lg border p-4">
      <span className="text-sm text-slate-600">{pendingCount} pending invites</span>
      <Button type="button" variant="outline" onClick={onOpenInvite}>
        Invite Teammate
      </Button>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `cn(...inputs)` | Merges conditional + conflicting Tailwind classes | `shared/utils/` | Combines `clsx` + `tailwind-merge` |
| `cva(base, config)` | Typed variant matrix generator | `shared/ui/` | Pair with `VariantProps<typeof ...>` |
| `asChild` (`<Slot>`) | Polymorphic rendering without extra DOM nodes | `shared/ui/` | Merges props onto single child element |
| `npx shadcn@latest add` | Copies component source into your repo | CLI | Customize freely after copying |

---

## 5. Gotchas & Common Mistakes

- **Keeping legacy `React.forwardRef` in React 19:** Modern React 19 accepts `ref` as a standard prop (`ComponentPropsWithRef<'button'>`). Refactor copied templates to drop `forwardRef` and `displayName`.
- **Concatenating classes with template literals (`\`p-2 ${className}\``):** Conflicting Tailwind utilities (`p-4` vs `p-2`) are not deduplicated. Always use `cn()`.
- **Hardcoding hex colors instead of theme tokens:** Breaks dark mode and Tailwind v4 `@theme` CSS variables. Use semantic tokens (`bg-primary`, `text-muted-foreground`).
- **Importing `features/*` inside `shared/ui/`:** Violates dependency direction; `shared/ui/` must remain feature-agnostic.

---

## 6. Layer Fit & Replaceability

`shadcn/ui` components live in **`shared/ui/`** as your application's owned design system. Feature `ui/` components compose them via props and events, while `model/` owns forms, queries, and state. Because you own every file in `shared/ui/`, you can swap underlying primitives (e.g. replacing a Radix primitive with React Aria or native `<dialog>`) in one place without changing feature `ui/` or `model/`.

---

## 7. Official Links & Further Reading

- [Official Docs (ui.shadcn.com)](https://ui.shadcn.com/)
- Deep dive in this track: [UI Components](../09-ui-components/README.md) & [Tailwind CSS](./tailwind.md)
