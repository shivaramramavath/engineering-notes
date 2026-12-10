# CVA + clsx + tailwind-merge (`class-variance-authority`, `clsx`, `tailwind-merge`)

- **Category**: Styling / UI Primitives
- **Package**: `class-variance-authority`, `clsx`, `tailwind-merge`
- **Version tested**: `cva 0.7.x` | `clsx 2.1.x` | `tailwind-merge 3.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/ui/` | `shared/utils/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

Together, these three tiny utilities form the standard variant-styling foundation for Tailwind CSS design systems (including shadcn/ui):
- `clsx`: Conditionally joins class strings, objects, and arrays (`clsx('btn', isActive && 'btn-active')`).
- `tailwind-merge`: Resolves conflicting Tailwind utility classes deterministically so the *last* class wins (`twMerge('px-4 px-2')` → `'px-2'`).
- `class-variance-authority` (`cva`): Declares typed component variants (`variant`, `size`, `compoundVariants`, `defaultVariants`) and exports `VariantProps<typeof ...>`.

**Use them when:**
- Building reusable `shared/ui/` primitives (`Button`, `Badge`, `Alert`, `Card`) that accept `className` overrides from consumers.
- Enforcing strict TypeScript autocomplete for design-system variant props.

**Do NOT use them when:**
- Styling a one-off layout element with static Tailwind classes — plain `className="flex items-center gap-2"` needs zero helper calls.
- Using CSS Modules exclusively (where `clsx` alone suffices and `tailwind-merge` is unnecessary).

---

## 2. Installation & Setup

```bash
npm install class-variance-authority clsx tailwind-merge
```

Create a single `cn()` helper in `src/shared/utils/cn.ts` (note: `tailwind-merge` v3 supports Tailwind v4 utility groups out of the box):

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

`cva` and `cn` live purely in `shared/ui/` and `ui/`. In React 19, `ref` is passed as a regular prop—no `forwardRef` wrapper needed.

```tsx
// src/shared/ui/Button.tsx — UI only (no api/, state/, or model/ imports)
import { cva, type VariantProps } from 'class-variance-authority';
import type { ComponentProps } from 'react';
import { cn } from '@/shared/utils/cn';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-blue-600 text-white hover:bg-blue-700',
        outline: 'border border-slate-300 bg-white text-slate-900 hover:bg-slate-50',
        ghost: 'text-slate-700 hover:bg-slate-100',
      },
      size: {
        sm: 'h-8 px-3 text-xs',
        md: 'h-10 px-4 text-sm',
        lg: 'h-11 px-6 text-base',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  },
);

export type ButtonProps = ComponentProps<'button'> &
  VariantProps<typeof buttonVariants>;

export function Button({
  variant,
  size,
  className,
  type = 'button',
  ...props
}: ButtonProps) {
  return (
    <button
      type={type}
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `cn(...inputs)` | Combines `clsx` + `twMerge` | `shared/utils/` | Always place consumer `className` last |
| `cva(base, config)` | Defines variant class builder | `shared/ui/` / `ui/` | Supports `variants`, `compoundVariants`, `defaultVariants` |
| `VariantProps<typeof fn>` | Extracts TS union types for variant props | `shared/ui/` / `ui/` | Keeps component props in sync with `cva` config |
| `twMerge(...)` | Deduplicates conflicting Tailwind classes | `shared/utils/` | Handles spacing, colors, font sizes, and modifiers |
| `clsx(...)` | Conditional class concatenation | `shared/utils/` | Ignores `false`, `null`, `undefined` |

---

## 5. Gotchas & Common Mistakes

- **Wrapping every `cva` variant in `forwardRef`:** Legacy React 18 pattern. In React 19, `ComponentProps<'button'>` already includes `ref?: Ref<HTMLButtonElement>`, so pass `ref` directly.
- **Using `clsx` without `twMerge` on `shared/ui/` primitives:** `<Button className="bg-red-600" />` fails unpredictably if both `bg-blue-600` and `bg-red-600` remain in the `class` string; CSS cascade order—not prop order—decides which wins.
- **Putting business status logic inside `cva` variants:** Keep `cva` variants visual (`intent: 'danger' | 'neutral'`), not domain-coupled (`invoiceStatus: 'overdue'`). Map domain status to visual intent in `model/` or a thin feature wrapper.

---

## 6. Layer Fit & Replaceability

`cva`, `clsx`, and `tailwind-merge` are strictly `shared/utils/` and `shared/ui/`/`ui/` utilities. Because `cn()` is wrapped in `shared/utils/cn.ts`, changing Tailwind merge configuration (such as custom theme tokens) happens in one file.

---

## 7. Official Links & Further Reading

- [Official Docs (`cva.style`)](https://cva.style/docs)
- [Official Repo (`tailwind-merge`)](https://github.com/dcastil/tailwind-merge)
- Deep dive in this track: [Component Variants](../09-ui-components/01-component-variants.md) and [shadcn/ui](../09-ui-components/00-shadcn-ui.md)
