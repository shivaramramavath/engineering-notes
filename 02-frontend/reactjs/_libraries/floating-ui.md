# Floating UI (`@floating-ui/react`)

- **Category**: UI Primitives / Browser APIs
- **Package**: `@floating-ui/react`
- **Version tested**: `0.27.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

`@floating-ui/react` (successor to Popper.js) is a low-level positioning and interaction engine for tooltips, popovers, dropdowns, and comboboxes. It computes collision-aware coordinates (`offset`, `flip`, `shift`, `size`), tracks scroll/resize via `autoUpdate`, and provides ARIA interaction hooks (`useHover`, `useFocus`, `useClick`, `useDismiss`, `useRole`, `FloatingFocusManager`).

**Use it when:**
- Building custom tooltips, anchored popovers, or autocomplete menus in `shared/ui/` where you need full control over positioning and keyboard interactions.

**Do NOT use it when:**
- You want pre-assembled accessible Dialog/Menu/Popover primitives — use `@radix-ui/*` or `react-aria-components` (which handle positioning internally).
- Native HTML `popover` + CSS Anchor Positioning meets your browser support matrix without JS positioning.

---

## 2. Installation & Setup

```bash
npm install @floating-ui/react
```

- For positioning-only without interaction hooks, `@floating-ui/react-dom` is smaller.
- Always render floating elements in `<FloatingPortal>` when inside `overflow: hidden` containers.

---

## 3. Minimal Layered Example

Keep Floating UI inside `shared/ui/` primitives (e.g., `Tooltip`, `Popover`) that take plain props.

```tsx
// src/shared/ui/Tooltip.tsx — UI only (no api/, state/, or model/ imports)
import {
  autoUpdate,
  flip,
  FloatingPortal,
  offset,
  shift,
  useDismiss,
  useFloating,
  useFocus,
  useHover,
  useInteractions,
  useRole,
} from '@floating-ui/react';
import { useState, type ReactNode } from 'react';

export interface TooltipProps {
  content: string;
  children: ReactNode;
}

export function Tooltip({ content, children }: TooltipProps) {
  const [open, setOpen] = useState(false);

  const { refs, floatingStyles, context } = useFloating({
    open,
    onOpenChange: setOpen,
    placement: 'top',
    whileElementsMounted: autoUpdate,
    middleware: [offset(6), flip(), shift({ padding: 8 })],
  });

  const hover = useHover(context, { move: false });
  const focus = useFocus(context);
  const dismiss = useDismiss(context);
  const role = useRole(context, { role: 'tooltip' });

  const { getReferenceProps, getFloatingProps } = useInteractions([
    hover,
    focus,
    dismiss,
    role,
  ]);

  return (
    <>
      <span ref={refs.setReference} {...getReferenceProps()} className="inline-flex">
        {children}
      </span>
      {open && (
        <FloatingPortal>
          <div
            ref={refs.setFloating}
            style={floatingStyles}
            {...getFloatingProps()}
            className="z-50 rounded bg-slate-900 px-2.5 py-1 text-xs text-white shadow"
          >
            {content}
          </div>
        </FloatingPortal>
      )}
    </>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useFloating(opts)` | Core positioning hook | `shared/ui/` | Pass `whileElementsMounted: autoUpdate` |
| `offset` / `flip` / `shift` | Positioning middleware | `shared/ui/` | Order matters: `offset` first, then `flip`, then `shift` |
| `useHover` / `useClick` / `useDismiss` | Accessible trigger/dismiss hooks | `shared/ui/` | Compose via `useInteractions([...])` |
| `<FloatingPortal>` | Portals floating element to `document.body` | `shared/ui/` | Prevents clipping inside `overflow: hidden` |
| `<FloatingFocusManager>` | Focus trap/return for popovers & dialogs | `shared/ui/` | Essential for non-tooltip interactive popovers |

---

## 5. Gotchas & Common Mistakes

- **Omitting `whileElementsMounted: autoUpdate`:** Without `autoUpdate`, scrolling or resizing leaves the floating element stranded at its initial coordinates.
- **Wrapping `children` in a `<span>` for interactive triggers without forwarding ref/props:** For button triggers, prefer spreading `getReferenceProps()` onto the interactive `<button>` directly so keyboard focus works cleanly.
- **Forgetting `<FloatingFocusManager>` on interactive popovers:** Screen-reader and keyboard users will tab *behind* the popover instead of into its controls.

---

## 6. Layer Fit & Replaceability

`@floating-ui/react` belongs exclusively in `shared/ui/` and `ui/`. Feature components consume `<Tooltip>` or `<Popover>` without knowing Floating UI exists, allowing future migration to native CSS Anchor Positioning in one place.

---

## 7. Official Links & Further Reading

- [Official Docs (`floating-ui.com`)](https://floating-ui.com/docs/react)
- Deep dive in this track: [Floating UI Popovers](../09-ui-components/12-floating-ui-popovers.md) and [Popover, Dialog & Anchor Positioning](../25-browser-apis-in-react/21-popover-dialog-and-anchor-positioning.md)
