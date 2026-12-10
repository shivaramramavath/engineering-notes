# Vaul (`vaul`)

- **Category**: UI Primitives
- **Package**: `vaul`
- **Version tested**: `1.1.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

`vaul` is an unstyled, accessible drawer (bottom sheet / side sheet) primitive built on top of Radix Dialog. It adds iOS-style swipe-to-dismiss gestures, snap points, background scaling (`shouldScaleBackground`), and proper scroll-vs-drag conflict handling.

**Use it when:**
- Building mobile-friendly bottom sheets, filter drawers, or slide-over action sheets where swipe-to-dismiss improves ergonomics.

**Do NOT use it when:**
- Building a standard centered desktop modal dialog — use `@radix-ui/react-dialog` or native `<dialog>`.
- Implementing complex multi-column forms inside a drawer on desktop where a dedicated route or centered modal is clearer.

---

## 2. Installation & Setup

```bash
npm install vaul
```

- For `shouldScaleBackground`, add `vaul-drawer-wrapper=""` to your outer app layout container.

---

## 3. Minimal Layered Example

Keep `Drawer` inside `shared/ui/` or `ui/`, controlled via `open` and `onOpenChange` props from `model/` or local UI state.

```tsx
// src/shared/ui/BottomSheet.tsx — UI only (no api/, state/, or model/ imports)
import { Drawer } from 'vaul';
import type { ReactNode } from 'react';

export interface BottomSheetProps {
  open: boolean;
  title: string;
  onOpenChange: (open: boolean) => void;
  children: ReactNode;
}

export function BottomSheet({
  open,
  title,
  onOpenChange,
  children,
}: BottomSheetProps) {
  return (
    <Drawer.Root open={open} onOpenChange={onOpenChange}>
      <Drawer.Portal>
        <Drawer.Overlay className="fixed inset-0 z-40 bg-black/40" />
        <Drawer.Content className="fixed inset-x-0 bottom-0 z-50 mt-24 flex max-h-[85vh] flex-col rounded-t-2xl bg-white p-4 shadow-xl">
          <div className="mx-auto mb-4 h-1.5 w-12 shrink-0 rounded-full bg-slate-300" />
          <Drawer.Title className="text-base font-semibold text-slate-900">
            {title}
          </Drawer.Title>
          <div className="mt-3 overflow-y-auto">{children}</div>
        </Drawer.Content>
      </Drawer.Portal>
    </Drawer.Root>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Drawer.Root>` | Controlled/uncontrolled state root | `shared/ui/` | Supports `direction="bottom \| left \| right \| top"` |
| `<Drawer.Trigger>` | Opens drawer (supports `asChild`) | `shared/ui/` | Merges ARIA triggers onto child button |
| `<Drawer.Portal>` | Renders overlay/content in portal | `shared/ui/` | Prevents clipping inside `overflow: hidden` |
| `<Drawer.Content>` | Draggable sheet container | `shared/ui/` | Always include `<Drawer.Title>` for screen readers |
| `snapPoints` / `activeSnapPoint` | Multi-height sheet stops | `shared/ui/` | Accepts fractions (`[0.4, 0.9]`) or pixel strings |

---

## 5. Gotchas & Common Mistakes

- **Omitting `<Drawer.Title>`:** Triggers accessibility warnings because screen readers require a dialog title. Use `className="sr-only"` if visually hidden.
- **Placing scrollable lists without `overflow-y-auto`:** Inner scroll areas must have constrained height and `overflow-y-auto` so Vaul can distinguish inner scrolling from drag-to-dismiss.
- **Nesting Vaul drawers without `<Drawer.NestedRoot>`:** Standard nested `<Drawer.Root>` instances clash on pointer/backdrop state; use `<Drawer.NestedRoot>` for stacked sheets.

---

## 6. Layer Fit & Replaceability

`vaul` is purely a `shared/ui/` presentation primitive. Wrapping it in `<BottomSheet>` hides Vaul's compound API behind standard `{ open, onOpenChange, title, children }` props, making it interchangeable with a Radix Dialog or CSS sheet.

---

## 7. Official Links & Further Reading

- [Official Docs (`vaul.emilkowal.ski`)](https://vaul.emilkowal.ski/)
- Deep dive in this track: [Dialogs & Modals](../09-ui-components/02-dialogs-and-modals.md)
