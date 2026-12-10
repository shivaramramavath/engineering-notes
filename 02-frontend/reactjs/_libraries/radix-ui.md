# Radix UI Primitives (`@radix-ui/react-*`)

- **Category**: UI Primitives
- **Package**: `@radix-ui/react-dialog`, `@radix-ui/react-slot`, `@radix-ui/react-dropdown-menu`, etc.
- **Version tested**: `1.1+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

Radix UI provides unstyled, WAI-ARIA compliant, composable UI primitives for React. Each primitive handles focus trapping, keyboard navigation, Escape/outside-click dismissal, screen-reader announcements, and portal mounting, while leaving 100% of styling to you (Tailwind CSS v4 or CSS Modules).

**Use `@radix-ui/*` when:**
- You are building custom-styled design-system primitives (dialogs, popovers, dropdown menus, tabs, selects, tooltips) that require strict keyboard and screen-reader accessibility.
- You use `shadcn/ui`, which wraps Radix primitives with Tailwind v4 + CVA.

**Do NOT use `@radix-ui/*` when:**
- Native HTML elements (`<dialog>`, `<details>/<summary>`, `<button>`) already meet your visual and behavioral requirements with zero JS overhead.
- You want an all-in-one styled component library out of the box without writing Tailwind classes.

---

## 2. Installation & Setup

Install only the primitives you need:

```bash
npm install @radix-ui/react-dialog @radix-ui/react-slot
```

No Vite or TypeScript special config is required. Note that in React 19, `ref` is passed as a regular prop, so custom wrapper components around Radix `asChild` slots no longer need `React.forwardRef`.

---

## 3. Minimal Layered Example

Keep state/actions in `model/` and Radix UI primitives strictly inside `shared/ui/` and feature `ui/`:

```tsx
// shared/ui/Button.tsx
// React 19: ref is a regular prop — no forwardRef needed
import { Slot } from '@radix-ui/react-slot';
import type { ComponentPropsWithRef } from 'react';

export interface ButtonProps extends ComponentPropsWithRef<'button'> {
  asChild?: boolean;
}

export function Button({ asChild = false, className = '', ref, ...props }: ButtonProps) {
  const Comp = asChild ? Slot : 'button';
  return (
    <Comp
      ref={ref}
      className={`rounded-md bg-blue-600 px-4 py-2 text-sm font-medium text-white hover:bg-blue-700 ${className}`}
      {...props}
    />
  );
}
```

```ts
// features/account/model/useDeleteAccountViewModel.ts
import { useState } from 'react';

export function useDeleteAccountViewModel(onConfirmDelete: () => Promise<void>) {
  const [isOpen, setIsOpen] = useState(false);
  const [isDeleting, setIsDeleting] = useState(false);

  async function handleConfirm() {
    setIsDeleting(true);
    try {
      await onConfirmDelete();
      setIsOpen(false);
    } finally {
      setIsDeleting(false);
    }
  }

  return {
    isOpen,
    isDeleting,
    onOpenChange: setIsOpen,
    onConfirm: handleConfirm,
  };
}
```

```tsx
// features/account/ui/DeleteAccountDialog.tsx
// Presentational UI ONLY — controlled via props
import * as Dialog from '@radix-ui/react-dialog';
import { Button } from '../../../shared/ui/Button';

export interface DeleteAccountDialogProps {
  isOpen: boolean;
  isDeleting: boolean;
  onOpenChange: (open: boolean) => void;
  onConfirm: () => void;
}

export function DeleteAccountDialog({
  isOpen,
  isDeleting,
  onOpenChange,
  onConfirm,
}: DeleteAccountDialogProps) {
  return (
    <Dialog.Root open={isOpen} onOpenChange={onOpenChange}>
      <Dialog.Trigger asChild>
        <Button type="button">Delete Account</Button>
      </Dialog.Trigger>

      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs" />
        <Dialog.Content className="fixed top-1/2 left-1/2 z-50 w-full max-w-md -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl">
          <Dialog.Title className="text-lg font-bold text-slate-900">
            Confirm Account Deletion
          </Dialog.Title>
          <Dialog.Description className="mt-2 text-sm text-slate-600">
            This action cannot be undone.
          </Dialog.Description>
          <div className="mt-6 flex justify-end gap-2">
            <Dialog.Close asChild>
              <button type="button" className="rounded border px-3 py-1.5 text-sm">
                Cancel
              </button>
            </Dialog.Close>
            <button
              type="button"
              disabled={isDeleting}
              onClick={onConfirm}
              className="rounded bg-red-600 px-3 py-1.5 text-sm text-white disabled:opacity-50"
            >
              {isDeleting ? 'Deleting...' : 'Delete'}
            </button>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Dialog.Root>` / `Trigger` / `Content` | Accessible modal with focus trap | `ui/` | Supports controlled `open` + `onOpenChange` |
| `<Dialog.Portal>` | Renders overlay/content into `document.body` | `ui/` | Prevents clipping by parent `overflow: hidden` |
| `<Dialog.Title>` | Accessible dialog heading | `ui/` | Required for screen readers (`aria-labelledby`) |
| `asChild` / `<Slot>` | Merges props onto single child element | `shared/ui/` | Child must accept `ref` and spread `...props` |
| `data-state="open \| closed"` | CSS state hook attribute | `ui/` | Style open/closed transitions in Tailwind via `data-[state=open]:*` |

---

## 5. Gotchas & Common Mistakes

- **Omitting `<Dialog.Title>`:** Fails accessibility audits and logs a Radix console warning. Always include `<Dialog.Title>` (visually hidden if needed).
- **Passing multiple children to `asChild` / `<Slot>`:** `<Slot>` expects a single React element child; multiple children throw `React.Children.only`.
- **Mounting `<Dialog.Content>` outside `<Dialog.Portal>`:** Traps the modal inside parent stacking contexts or `overflow: hidden` containers.
- **Unconditionally blocking `Escape`:** Traps keyboard users inside modals, violating WCAG 2.1.2.

---

## 6. Layer Fit & Replaceability

Radix UI belongs strictly in **`shared/ui/`** and **`ui/`**. Never import Radix primitives inside `domain/`, `api/`, `state/`, or `model/`. Wrapping Radix inside `shared/ui/` design-system primitives (e.g. `Button`, `Modal`, `Select`) means you can swap Radix for React Aria Components or Base UI later by updating `shared/ui/` without touching any feature module.

---

## 7. Official Links & Further Reading

- [Official Docs (radix-ui.com)](https://www.radix-ui.com/primitives/docs/overview/introduction)
- Deep dive in this track: [Accessibility](../08-accessibility/README.md) & [UI Components](../09-ui-components/README.md)
