# Floating UI: High-Precision Positioning for Tooltips, Popovers & Menus

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@floating-ui/react` (~3.5 KB core) is the modern successor to Popper.js and powers Radix UI positioning; React Compiler 1.0 memoizes interaction prop getters (`getReferenceProps`, `getFloatingProps`).

---

## 1. Concept Overview

Positioning floating UI—tooltips, popovers, context menus, and inline selection toolbars—relative to an anchor element requires solving viewport collisions, scroll tracking, and dynamic arrows:
- **`offset(8)`**: Adds gap spacing between anchor and floating element.
- **`flip()`**: Inverts placement (`bottom` → `top`) when hitting a viewport boundary.
- **`shift({ padding: 8 })`**: Slides along the cross-axis to prevent horizontal clipping.
- **`arrow({ element })`**: Computes exact coordinates for a pointing `<FloatingArrow>`.
- **`autoUpdate`**: Keeps floating elements locked to their anchor during scroll and resize.

**`@floating-ui/react`** provides both this composable middleware pipeline (`useFloating`) and accessible interaction hooks (`useHover`, `useFocus`, `useClick`, `useDismiss`, `useRole`). In our layered architecture, floating primitives belong in **`shared/ui/`** or **`ui/`** (handling purely visual open/hover state locally, or receiving controlled `open` / `onOpenChange` props from `model/`).

```text
  Anchor Element (refs.setReference) ──▶ useFloating({ middleware: [offset, flip, shift, arrow] })
                                                │
                                                ▼
                                     <FloatingPortal> + style={floatingStyles}
```

---

## 2. Key Mechanics & Architecture

### Core Hooks in `@floating-ui/react`

1. **`useFloating({ open, onOpenChange, placement, whileElementsMounted: autoUpdate, middleware })`**: Computes `{ refs, floatingStyles, context }`.
2. **`useInteractions([useHover, useFocus, useDismiss, useRole])`**: Merges ARIA attributes and event handlers into `getReferenceProps()` and `getFloatingProps()`.
3. **`<FloatingPortal>`**: Renders the floating node at `document.body` to escape ancestor `overflow: hidden`.
4. **Virtual References (`refs.setPositionReference`)**: Anchors a context menu or text-selection toolbar to `{ getBoundingClientRect: () => DOMRect }` without a DOM anchor element.

### Technical Characteristics Table

| Characteristic | Behavior in `@floating-ui/react` + React 19 |
| :--- | :--- |
| **Execution Phase** | Layout measurements run via `autoUpdate` (`ResizeObserver` + scroll listeners) in effect/layout phase. |
| **Batching Semantics** | `onOpenChange` transitions batch cleanly in React 19. |
| **StrictMode Behavior** | `whileElementsMounted: autoUpdate` automatically invokes its cleanup on StrictMode unmount. |
| **React Compiler Impact** | Compiler 1.0 stabilizes `middleware` arrays and `getReferenceProps` outputs. |

---

## 3. Real-World Code Examples

### Basic: Accessible Hover/Focus Tooltip (`shared/ui/`)

```tsx
// src/shared/ui/Tooltip.tsx
import { useState, type ReactNode } from "react";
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
} from "@floating-ui/react";

export interface TooltipProps {
  text: string;
  children: ReactNode;
}

export function Tooltip({ text, children }: TooltipProps) {
  const [isOpen, setIsOpen] = useState(false);

  const { refs, floatingStyles, context } = useFloating({
    open: isOpen,
    onOpenChange: setIsOpen,
    placement: "top",
    whileElementsMounted: autoUpdate,
    middleware: [offset(6), flip(), shift({ padding: 8 })],
  });

  const { getReferenceProps, getFloatingProps } = useInteractions([
    useHover(context, { delay: { open: 200, close: 100 } }),
    useFocus(context),
    useDismiss(context),
    useRole(context, { role: "tooltip" }),
  ]);

  return (
    <>
      <span ref={refs.setReference} {...getReferenceProps()} className="inline-block">
        {children}
      </span>
      <FloatingPortal>
        {isOpen && (
          <div
            ref={refs.setFloating}
            style={floatingStyles}
            {...getFloatingProps()}
            className="pointer-events-none z-50 rounded bg-foreground px-2.5 py-1 text-xs font-medium text-background shadow-md"
          >
            {text}
          </div>
        )}
      </FloatingPortal>
    </>
  );
}
```

### Realistic: Controlled Popover with `<FloatingArrow>` (`shared/ui/`)

Accept `open` / `onOpenChange` from `model/` or manage local visual toggle, while keeping business filter state outside `shared/ui/`:

```tsx
// src/shared/ui/AnchoredPopover.tsx
import { useRef, useState, type ReactNode } from "react";
import {
  arrow,
  autoUpdate,
  flip,
  FloatingArrow,
  FloatingPortal,
  offset,
  shift,
  useClick,
  useDismiss,
  useFloating,
  useInteractions,
  useRole,
} from "@floating-ui/react";

export interface AnchoredPopoverProps {
  trigger: ReactNode;
  children: ReactNode;
}

export function AnchoredPopover({ trigger, children }: AnchoredPopoverProps) {
  const [isOpen, setIsOpen] = useState(false);
  const arrowRef = useRef<SVGSVGElement>(null);

  const { refs, floatingStyles, context } = useFloating({
    open: isOpen,
    onOpenChange: setIsOpen,
    placement: "bottom-start",
    whileElementsMounted: autoUpdate,
    middleware: [
      offset(10),
      flip(),
      shift({ padding: 8 }),
      arrow({ element: arrowRef }),
    ],
  });

  const { getReferenceProps, getFloatingProps } = useInteractions([
    useClick(context),
    useDismiss(context),
    useRole(context, { role: "dialog" }),
  ]);

  return (
    <>
      <span ref={refs.setReference} {...getReferenceProps()} className="inline-block">
        {trigger}
      </span>
      <FloatingPortal>
        {isOpen && (
          <div
            ref={refs.setFloating}
            style={floatingStyles}
            {...getFloatingProps()}
            className="z-50 rounded-lg border bg-popover p-4 text-popover-foreground shadow-lg"
          >
            <FloatingArrow ref={arrowRef} context={context} className="fill-popover" />
            {children}
          </div>
        )}
      </FloatingPortal>
    </>
  );
}
```

### Edge Case: Virtual Reference for Right-Click Context Menus

Anchor a floating menu to pointer coordinates `(clientX, clientY)` using `refs.setPositionReference`:

```ts
function handleContextMenu(
  e: React.MouseEvent,
  setPositionReference: (el: { getBoundingClientRect: () => DOMRect }) => void,
  setOpen: (open: boolean) => void,
) {
  e.preventDefault();
  const { clientX, clientY } = e;
  setPositionReference({
    getBoundingClientRect: () => new DOMRect(clientX, clientY, 0, 0),
  });
  setOpen(true);
}
```

### Failure Mode & Fix: Missing `whileElementsMounted: autoUpdate`

```tsx
// Failure: Without autoUpdate, scrolling the page leaves the floating popover
// stranded at its initial coordinates!
useFloating({ open: isOpen, onOpenChange: setIsOpen });

// Fix: Pass whileElementsMounted: autoUpdate so scroll/resize listeners stay active while open.
useFloating({ open: isOpen, onOpenChange: setIsOpen, whileElementsMounted: autoUpdate });
```

```text
Failure (no autoUpdate):  User scrolls 200px -> Popover stays frozen in mid-air!
Fixed   (autoUpdate):     User scrolls 200px -> Popover tracks anchor frame-by-frame
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Omitting `whileElementsMounted: autoUpdate` | Popover freezes in place when container scrolls or window resizes | Always pass `whileElementsMounted: autoUpdate` |
| Placing `arrow()` *before* `flip()` and `shift()` in `middleware` | Arrow computes coordinates before final flipped/shifted placement | Always put `arrow({ element })` **last** (or after `flip`/`shift`) |
| Rendering floating element inside `overflow: hidden` parent without `<FloatingPortal>` | Parent clips the popover or tooltip | Wrap floating markup in `<FloatingPortal>` |
| Attaching `useHover` to a disabled `<button disabled>` | Disabled buttons do not fire pointer events in browsers | Wrap or use `aria-disabled="true"` so keyboard/hover tooltips still trigger |
| Calling `useFloating` for a centered full-screen modal | Overkill; modals don't anchor to triggers | Use CSS `fixed inset-0` or Radix `Dialog` ([02-dialogs-and-modals](./02-dialogs-and-modals.md)) |
| Importing business stores (`zustand`) inside `shared/ui/AnchoredPopover.tsx` | Couples positioning primitive to feature state | Keep `shared/ui/` props-only; pass content via `children` |

---

## 5. React Internals: Beneath the Abstraction

`whileElementsMounted: autoUpdate` attaches `ResizeObserver` and scroll listeners only during the window when both `refs.reference.current` and `refs.floating.current` are mounted in the DOM. When `isOpen` flips to `false`, Floating UI immediately invokes the returned cleanup function, preventing memory leaks and idle observer overhead.

---

## 6. Performance, Bundling & React Compiler

- **Tiny footprint**: `@floating-ui/react` is ~3.5 KB gzipped for core positioning, and middleware functions (`flip`, `shift`, `offset`) tree-shake cleanly.
- **Lazy listeners**: `autoUpdate` runs zero listeners when closed.
- **React Compiler 1.0**: Automatically memoizes `middleware` arrays and interaction hooks.

---

## 7. Accessibility (a11y) & Usability

- **`useRole(context, { role: "tooltip" })`** wires `aria-describedby` automatically; **`role: "dialog"`** wires `aria-controls` / `aria-expanded` for popovers.
- **`useDismiss(context)`** handles `Escape` key and outside pointer clicks consistently (WCAG 2.2 SC 1.4.13 Content on Hover or Focus—tooltips must be dismissible via `Esc` and hoverable when interactive).
- **Focus management**: Wrap interactive popover bodies in `<FloatingFocusManager context={context} modal={false}>` so `Tab` enters the popover and `Esc` returns focus to the trigger.

---

## 8. Testing & Verification Patterns

Test `Tooltip` hover/focus/Escape behavior in Vitest + Testing Library:

```tsx
// src/shared/ui/Tooltip.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it } from "vitest";
import { Tooltip } from "./Tooltip";

describe("Tooltip", () => {
  it("shows on focus and dismisses on Escape", async () => {
    const user = userEvent.setup();
    render(
      <Tooltip text="Export PNG">
        <button type="button">Export</button>
      </Tooltip>,
    );

    await user.tab();
    expect(await screen.findByRole("tooltip")).toHaveTextContent("Export PNG");

    await user.keyboard("{Escape}");
    expect(screen.queryByRole("tooltip")).not.toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Popper.js v2 (`react-popper`) common | Larger bundle; manual React ref wrapping |
| **React 18** | `@floating-ui/react` replaced Popper.js with middleware + `useInteractions` | Adopted internally by Radix UI Popper |
| **React 19** | `@floating-ui/react` fully compatible with React 19 `ref` props & StrictMode | Pass `refs.setReference` / `refs.setFloating` directly without `forwardRef` |

---

## 10. Security & Hardening

- **Safe portal content**: Render tooltip/popover text as JSX children, never `dangerouslySetInnerHTML`, to prevent XSS when displaying user-supplied labels.

---

## 11. Real-World Case Study

A rich-text document editor needed a floating formatting bar above highlighted text selections inside a scrollable container. Using `@floating-ui/react` with a virtual reference (`window.getSelection()?.getRangeAt(0).getBoundingClientRect()`), `offset(8)`, `flip()`, `shift()`, and `autoUpdate`, the toolbar stayed anchored accurately across viewport edges and scroll containers in ~40 lines of `ui/` code.

---

## 12. Interview Q&A

<details>
<summary>1. Why does middleware order matter in `useFloating`?</summary>
Middleware executes sequentially. `offset()` should run first, then `flip()` and `shift()` adjust the final placement, and `arrow()` must run after `flip()`/`shift()` so the arrow points accurately along the resolved edge.
</details>

<details>
<summary>2. What does `whileElementsMounted: autoUpdate` do?</summary>
It registers scroll and `ResizeObserver` listeners only while both the reference and floating elements are mounted, keeping coordinates synchronized during scrolling and resizing and cleaning up automatically on close.
</details>

<details>
<summary>3. How do you position a context menu at mouse click coordinates?</summary>
Call `refs.setPositionReference({ getBoundingClientRect: () => new DOMRect(e.clientX, e.clientY, 0, 0) })` inside `onContextMenu` after `e.preventDefault()`.
</details>

<details>
<summary>4. Why use `<FloatingPortal>`?</summary>
It portals the floating element to `document.body` so ancestor `overflow: hidden`, `transform`, or `z-index` contexts cannot clip or hide the popover.
</details>

<details>
<summary>5. What does `useInteractions` return and why is it needed?</summary>
It merges event handlers and ARIA props from `useHover`, `useFocus`, `useClick`, `useDismiss`, and `useRole` into `getReferenceProps()` and `getFloatingProps()` without handler collisions.
</details>

<details>
<summary>6. How do you satisfy WCAG 2.2 SC 1.4.13 (Content on Hover or Focus) for tooltips?</summary>
Ensure the tooltip opens on both hover (`useHover`) and keyboard focus (`useFocus`), and can be dismissed with `Escape` (`useDismiss`) without moving focus.
</details>

<details>
<summary>7. Why shouldn't tooltips be attached directly to `<button disabled>`?</summary>
Native `disabled` buttons suppress pointer and focus events, preventing `useHover` and `useFocus` from firing. Use `aria-disabled="true"` with custom click guarding or wrap in a focusable container when a tooltip is required.
</details>

<details>
<summary>8. When should you use Radix `Popover`/`Tooltip` vs. `@floating-ui/react` directly?</summary>
Use Radix `Popover`/`Tooltip` for standard UI triggers (less boilerplate); use `@floating-ui/react` directly when you need virtual references (text selections, canvas nodes, mouse coordinates) or custom `size()` middleware.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `Tooltip` with `offset(8)`, `flip()`, and `shift()`</summary>
Ensure the tooltip stays inside the viewport with 8px padding.

```tsx
const { refs, floatingStyles, context } = useFloating({
  open: isOpen,
  onOpenChange: setIsOpen,
  placement: "top",
  whileElementsMounted: autoUpdate,
  middleware: [offset(8), flip(), shift({ padding: 8 })],
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `useFocus` Alongside `useHover` for Keyboard Users</summary>
Combine both interaction hooks so `Tab` reveals the tooltip just like mouse hover.

```tsx
const { getReferenceProps, getFloatingProps } = useInteractions([
  useHover(context, { delay: { open: 150, close: 100 } }),
  useFocus(context),
  useDismiss(context),
  useRole(context, { role: "tooltip" }),
]);
```
</details>

<details>
<summary>Exercise 3 (Medium): Position a Virtual Context Menu at `(clientX, clientY)`</summary>
Anchor a floating menu to right-click coordinates.

```tsx
import { useState } from "react";
import { autoUpdate, flip, FloatingPortal, shift, useDismiss, useFloating, useInteractions } from "@floating-ui/react";

export function VirtualContextMenu() {
  const [open, setOpen] = useState(false);
  const { refs, floatingStyles, context } = useFloating({
    open,
    onOpenChange: setOpen,
    placement: "bottom-start",
    whileElementsMounted: autoUpdate,
    middleware: [flip(), shift({ padding: 8 })],
  });
  const { getFloatingProps } = useInteractions([useDismiss(context)]);

  return (
    <div
      onContextMenu={(e) => {
        e.preventDefault();
        const { clientX, clientY } = e;
        refs.setPositionReference({
          getBoundingClientRect: () => new DOMRect(clientX, clientY, 0, 0),
        });
        setOpen(true);
      }}
      className="rounded border p-8 text-sm"
    >
      Right-click anywhere here
      <FloatingPortal>
        {open && (
          <div ref={refs.setFloating} style={floatingStyles} {...getFloatingProps()} className="z-50 rounded border bg-popover p-2 shadow-md">
            Copy
          </div>
        )}
      </FloatingPortal>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Constrain Dropdown Height to Available Viewport Space (`size`)</summary>
Use Floating UI's `size` middleware so long popovers scroll internally instead of overflowing the viewport.

```ts
import { size } from "@floating-ui/react";

const maxHeightMiddleware = size({
  padding: 12,
  apply({ availableHeight, elements }) {
    Object.assign(elements.floating.style, {
      maxHeight: `${Math.max(120, availableHeight)}px`,
      overflowY: "auto",
    });
  },
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Add `<FloatingFocusManager>` for Interactive Popovers</summary>
Trap or manage non-modal focus inside an interactive popover and restore focus on close.

```tsx
import { FloatingFocusManager, FloatingPortal } from "@floating-ui/react";

// Inside AnchoredPopover when isOpen is true:
<FloatingPortal>
  <FloatingFocusManager context={context} modal={false}>
    <div ref={refs.setFloating} style={floatingStyles} {...getFloatingProps()}>
      {/* Interactive buttons/inputs */}
    </div>
  </FloatingFocusManager>
</FloatingPortal>
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `Tooltip` Keyboard Focus & `Escape` in Vitest</summary>
Verify `Tooltip` opens on `Tab` focus and closes on `Escape`.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it } from "vitest";
import { Tooltip } from "./Tooltip";

describe("Tooltip accessibility", () => {
  it("opens on focus and closes on Escape", async () => {
    const user = userEvent.setup();
    render(
      <Tooltip text="Save changes">
        <button type="button">Save</button>
      </Tooltip>,
    );
    await user.tab();
    expect(await screen.findByRole("tooltip")).toHaveTextContent("Save changes");
    await user.keyboard("{Escape}");
    expect(screen.queryByRole("tooltip")).not.toBeInTheDocument();
  });
});
```
</details>

---

**Navigation:** [← Previous: Drag and Drop (dnd-kit)](./11-drag-and-drop-dnd-kit.md) | [Module Index](./README.md) | Next: —
