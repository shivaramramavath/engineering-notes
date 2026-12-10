# shadcn/ui, Radix UI & Headless Primitives Cheatsheet

> **Version baseline:** Radix UI (`@radix-ui/*`) | `class-variance-authority` | `react-aria-components` | `sonner` v2.0.8 | **Layer:** `shared/ui/` & `ui/` (props-only)

---

## 1. Class Variance Authority (CVA) + `cn()` (`shared/ui/`)

```tsx
import { cva, type VariantProps } from 'class-variance-authority';
import type { ComponentProps } from 'react';
import { cn } from '../utils/cn';

export const badgeVariants = cva(
  'inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold transition-colors',
  {
    variants: {
      variant: {
        default: 'bg-slate-900 text-white hover:bg-slate-800',
        secondary: 'bg-slate-100 text-slate-900 hover:bg-slate-200',
        destructive: 'bg-rose-600 text-white hover:bg-rose-700',
        outline: 'border border-slate-200 text-slate-800',
      },
    },
    defaultVariants: { variant: 'default' },
  }
);

export interface BadgeProps extends ComponentProps<'span'>, VariantProps<typeof badgeVariants> {}

export function Badge({ className, variant, ...props }: BadgeProps) {
  return <span className={cn(badgeVariants({ variant }), className)} {...props} />;
}
```

---

## 2. `asChild` (`Slot`) Composition & React 19 `ref` Prop

```tsx
import { Slot } from '@radix-ui/react-slot';
import type { ComponentProps } from 'react';

interface ActionButtonProps extends ComponentProps<'button'> {
  asChild?: boolean;
}

// React 19 passes `ref` directly in props—no `forwardRef` needed!
export function ActionButton({ asChild = false, ref, className, ...props }: ActionButtonProps) {
  const Comp = asChild ? Slot : 'button';
  return <Comp ref={ref} className={cn('rounded-lg px-4 py-2 font-medium', className)} {...props} />;
}

// Usage: renders an <a> tag with ActionButton styles & ref forwarding
// <ActionButton asChild><a href="/docs">Read Docs</a></ActionButton>
```

---

## 3. Accessible Dialog (`@radix-ui/react-dialog`) as Pure `ui/` Component

Notice `ConfirmModal` accepts only plain props (`isOpen`, `onOpenChange`, `onConfirm`)—zero store or API imports.

```tsx
import * as Dialog from '@radix-ui/react-dialog';

interface ConfirmModalProps {
  isOpen: boolean;
  title: string;
  description: string;
  onOpenChange: (open: boolean) => void;
  onConfirm: () => void;
}

export function ConfirmModal({ isOpen, title, description, onOpenChange, onConfirm }: ConfirmModalProps) {
  return (
    <Dialog.Root open={isOpen} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 backdrop-blur-xs" />
        <Dialog.Content className="fixed left-1/2 top-1/2 w-full max-w-md -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl">
          <Dialog.Title className="text-lg font-bold">{title}</Dialog.Title>
          <Dialog.Description className="mt-2 text-sm text-slate-600">{description}</Dialog.Description>
          <div className="mt-6 flex justify-end gap-3">
            <Dialog.Close asChild>
              <button type="button" className="rounded-md border px-3 py-1.5 text-sm">Cancel</button>
            </Dialog.Close>
            <button type="button" onClick={onConfirm} className="rounded-md bg-rose-600 px-3 py-1.5 text-sm text-white">
              Confirm
            </button>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

---

## 4. Headless UI Ecosystem Map

| Library | Role | Layer |
| :--- | :--- | :--- |
| **Radix UI** (`@radix-ui/*`) | Accessible Dialog, Popover, Select, DropdownMenu (`asChild`) | `shared/ui/` / `ui/` |
| **React Aria Components** | Adobe's accessible headless primitives (strong i18n/keyboard) | `shared/ui/` / `ui/` |
| **Floating UI** (`@floating-ui/react`) | Popover/tooltip positioning & collision flipping | `shared/ui/` |
| **Vaul** / **cmdk** | Accessible mobile drawer / Command palette (`Cmd+K`) | `ui/` |
| **Sonner** (`v2.0.8`) | `<Toaster />` in `ui/`; `toast()` called via `Notifier` interface in `model/` | `ui/` + `shared/` |

---

**Navigation:** [← Previous: Tailwind CSS v4](./07-tailwind.md) | [Module Index](./README.md) | [Next: Testing (Vitest + RTL) →](./09-testing.md)
