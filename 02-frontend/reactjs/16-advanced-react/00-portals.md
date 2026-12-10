# Portals

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (Portals since React 16+; `<dialog>` top-layer & `ref` prop in React 19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `createPortal` lives in `react-dom`; React Compiler 1.0 memoizes portal children like any other JSX subtree without breaking event bubbling or context lookup.

---

## 1. Concept Overview

A **portal** lets a component render its children into a **different DOM node** outside its parent's DOM hierarchy, while remaining in the **exact same position in the React Fiber tree**.

```text
React Fiber Tree                       Browser DOM
<App>                                  <body>
 └─ <Card> (overflow: hidden)           ├─ <div id="root">
     └─ <ModalContainer>                │    └─ <div class="card"> … </div>
         └─ createPortal(…)  ──────────►└─ <div id="portal-root">
                                             └─ <div role="dialog"> … </div>
```

**Why before how:** CSS rules frequently trap overlays inside their parent's box:
- `overflow: hidden` clips dropdowns and tooltips that extend past card boundaries.
- **Stacking contexts** (`z-index` + `position`, `transform`, `opacity < 1`, `filter`, `isolation: isolate`) trap `z-index: 9999` behind sibling panels.
- `transform` or `filter` on an ancestor turns that ancestor into the containing block for `position: fixed`, breaking viewport-relative positioning.

**Where it sits in the 6-layer architecture:** `createPortal` is a DOM-placement primitive used inside `shared/ui/` (design-system overlay primitives like `ModalPortal`, `Popover`) or `ui/` shells. Business rules (`domain/`), view-models (`model/`), and data fetching (`api/`) never know whether a view renders inline or through a portal.

---

## 2. Key Mechanics & Architecture

`createPortal(children, domNode, key?)` returns a React Portal node (`REACT_PORTAL_TYPE`). During the **render phase**, React reconciles `children` as a child of the calling Fiber; during the **commit phase**, `react-dom` appends those host DOM nodes into `domNode` instead of the parent Fiber's DOM element.

```tsx
import { createPortal } from "react-dom";

// Renders `children` into `domNode` while preserving React Context & event bubbling
createPortal(children, domNode, optionalKey);
```

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Portal element created during **render**; host nodes inserted into `domNode` during **commit (mutation)** |
| **Batching Semantics** | State updates inside portaled children share the exact same React 19 automatic batching & lane priority |
| **StrictMode Behavior** | Double-invokes component render and mount/cleanup effects on portaled children in development |
| **React Compiler Impact** | Compiler 1.0 caches `children` JSX passed to `createPortal` just like regular JSX props |

### What Portals Preserve vs. What Changes

| Aspect | Follows React Tree | Follows DOM Tree |
| :--- | :--- | :--- |
| **Props, State & Context** | Yes — reads providers from React ancestors | No |
| **Synthetic Events** | Yes — `onClick` bubbles up the **React** tree | Native DOM listeners follow DOM |
| **CSS Inheritance & Selectors** | No | Yes — inherits fonts, colors, CSS variables from `domNode` |
| **Stacking & `overflow`** | No | Yes — escapes ancestor `overflow` and stacking contexts |

---

## 3. Real-World Code Examples

### 3.1 Basic: Escaping `overflow: hidden` with a Dedicated Portal Container

```tsx
// shared/ui/Portal.tsx — pure UI primitive, props in only
import { useEffect, useState, type ReactNode } from "react";
import { createPortal } from "react-dom";

export interface PortalProps {
  children: ReactNode;
  containerId?: string;
}

export function Portal({ children, containerId = "portal-root" }: PortalProps) {
  const [mountNode, setMountNode] = useState<HTMLElement | null>(null);

  useEffect(() => {
    const target = document.getElementById(containerId) ?? document.body;
    setMountNode(target);
  }, [containerId]);

  if (!mountNode) return null;
  return createPortal(children, mountNode);
}
```

### 3.2 Realistic: Layered Confirm Dialog (`domain/` + `model/` + `ui/`)

```ts
// features/billing/domain/cancelSubscription.ts — pure TypeScript, zero React
export interface CancelReason {
  readonly code: "too_expensive" | "missing_feature" | "other";
  readonly label: string;
}

export function canConfirmCancellation(reason: CancelReason | null): boolean {
  return reason !== null;
}
```

```tsx
// features/billing/ui/CancelDialogView.tsx — strictly presentational (props in, events out)
import type { ReactNode } from "react";
import { Portal } from "../../../shared/ui/Portal";

export interface CancelDialogViewProps {
  isOpen: boolean;
  canConfirm: boolean;
  isSubmitting: boolean;
  onConfirm: () => void;
  onClose: () => void;
  children?: ReactNode;
}

export function CancelDialogView({
  isOpen,
  canConfirm,
  isSubmitting,
  onConfirm,
  onClose,
  children,
}: CancelDialogViewProps) {
  if (!isOpen) return null;

  return (
    <Portal>
      <div
        className="fixed inset-0 z-50 grid place-items-center bg-black/50"
        onClick={onClose}
      >
        <div
          role="dialog"
          aria-modal="true"
          aria-labelledby="cancel-dialog-title"
          className="w-full max-w-md rounded-lg bg-white p-6 shadow-xl"
          onClick={(e) => e.stopPropagation()} // Block React-tree bubbling to backdrop/cards
        >
          <h2 id="cancel-dialog-title" className="text-lg font-semibold">
            Cancel Subscription
          </h2>
          <div className="mt-3">{children}</div>
          <div className="mt-6 flex justify-end gap-2">
            <button type="button" onClick={onClose}>Keep Plan</button>
            <button type="button" disabled={!canConfirm || isSubmitting} onClick={onConfirm}>
              {isSubmitting ? "Cancelling..." : "Confirm Cancel"}
            </button>
          </div>
        </div>
      </div>
    </Portal>
  );
}
```

### 3.3 Edge Case: Event Bubbling Through the React Tree

```tsx
// Clicking the portaled button STILL triggers Parent's onClick unless stopped!
function ClickableCard({ onOpen }: { onOpen: () => void }) {
  return (
    <div onClick={() => console.log("Card clicked!")}>
      <CancelDialogView isOpen onConfirm={() => {}} onClose={() => {}} canConfirm isSubmitting={false}>
        <button type="button" onClick={onOpen}>Inside Portal</button>
      </CancelDialogView>
    </div>
  );
}
```

```text
Output:
(Clicking "Inside Portal" without e.stopPropagation() at the dialog wrapper):
Card clicked!
```

### 3.4 Failure Mode & Fix: SSR `document` Crash & Hydration Mismatch

```tsx
// ✗ Failure: crashes in SSR ("ReferenceError: document is not defined")
function BrokenModal({ children }: { children: React.ReactNode }) {
  return createPortal(children, document.body);
}

// ✓ Fix: defer portal mount until after hydration (see Portal.tsx above)
// Or use native <dialog> with showModal(), which renders in the browser Top Layer without a portal.
```

### 3.5 Modern React 19: Native `<dialog>` Top Layer + `ref` Prop

```tsx
// shared/ui/TopLayerDialog.tsx — React 19 native ref prop (no forwardRef)
import { useEffect, useRef, type ReactNode, type Ref } from "react";

export interface TopLayerDialogProps {
  open: boolean;
  onClose: () => void;
  title: string;
  children: ReactNode;
  ref?: Ref<HTMLDialogElement>;
}

export function TopLayerDialog({ open, onClose, title, children, ref }: TopLayerDialogProps) {
  const internalRef = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = internalRef.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog
      ref={(node) => {
        internalRef.current = node;
        if (typeof ref === "function") return ref(node);
        if (ref) ref.current = node;
      }}
      aria-label={title}
      onClose={onClose}
      className="rounded-lg p-6 backdrop:bg-black/50"
    >
      {children}
    </dialog>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Hand-rolling focus trap & scroll lock in a custom portal** | Missing `inert`, focus restoration, and `Escape` handling violates WCAG 2.2 | Use native `<dialog>.showModal()`, Popover API, or Radix/React Aria |
| **Ignoring React event bubbling across portals** | Synthetic events bubble along the **Fiber tree**, not the DOM tree | Call `e.stopPropagation()` on the portal root container |
| **Calling `createPortal(..., document.body)` unconditionally** | `document` is undefined during SSR and causes hydration mismatches | Mount portal target inside `useEffect` (`mounted` state) |
| **Putting theme CSS variables only on `#root`** | Portals under `<body>` do not inherit CSS from `#root` | Define CSS variables / `.dark` class on `<html>` or `<body>` |
| **Importing `useQuery` or Zustand inside `ModalView`** | Violates `ui/` layer purity; couples overlay markup to data fetching | Keep `ui/` props-only; compose state/API in `model/` container |
| **Leaving closed portal children mounted with `display: none`** | Leaks event listeners, timers, and DOM nodes | Return `null` when closed or use `<Activity mode="hidden">` intentionally |

---

## 5. React Internals: Beneath the Abstraction

When `createPortal(children, containerInfo)` executes, React creates a `ReactPortal` object (`$$typeof: Symbol(react.portal)`). During `reconcileChildren`, the reconciler creates a **HostPortal Fiber** (`tag = 4`) whose `stateNode` holds `containerInfo` (the target DOM node).

- **Render phase (`beginWork`)**: Traverses `HostPortal.child` normally, so `Context` providers above the portal remain on the Fiber `return` chain.
- **Commit phase (`commitMutationEffects`)**: When inserting a host node, `getHostParentFiber` stops at `HostPortal` and appends DOM children to `HostPortal.stateNode.containerInfo` instead of the React parent's DOM node.
- **Event delegation**: Because React attaches listeners at `#root` and walks the Fiber `return` pointer (not DOM `parentNode`), clicks inside a portal still bubble to React ancestors. Note: if the portal target (`#portal-root`) sits *outside* `#root`, React 17+ attaches a secondary event listener to the portal container itself so events still reach React!

---

## 6. Performance, Bundling & React Compiler

- **Zero extra bundle weight**: `createPortal` is ~30 lines inside `react-dom` (already in your bundle).
- **React Compiler 1.0**: Auto-memoizes `children` passed into `createPortal`. Avoid passing unstable inline objects/closures into `Portal` if `Portal` itself is unmemoized—Compiler 1.0 handles this automatically when enabled.
- **Tree-shaking**: Prefer native `<dialog>` or Popover API for simple modals/popovers to eliminate third-party positioning JS (`@floating-ui/react`) when anchoring is unnecessary.

---

## 7. Accessibility (a11y) & Usability

- **Focus management**: When a portaled dialog opens, move focus inside it; when it closes, **restore focus** to the trigger button.
- **Inert background**: Set `inert` on `#root` (or use `aria-modal="true"` + focus trap, or native `dialog.showModal()` which makes the rest of the page inert automatically).
- **Keyboard**: Support `Escape` to close and `Tab` / `Shift+Tab` cycling inside the dialog (WCAG 2.2 SC 2.1.2 No Keyboard Trap).
- **Screen reader DOM order**: Because portaled nodes append to `<body>`, screen readers browsing by DOM order encounter them at the end of the page; `aria-modal="true"` ensures virtual cursor stays inside the open dialog.

---

## 8. Testing & Verification Patterns

Because portaled nodes render into `document.body` (outside RTL's `container`), always query via `screen`:

```tsx
// features/billing/ui/CancelDialogView.test.tsx — UI props-only test (zero providers)
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { CancelDialogView } from "./CancelDialogView";

describe("CancelDialogView", () => {
  it("renders dialog in document.body and stops backdrop propagation", async () => {
    const user = userEvent.setup();
    const onClose = vi.fn();
    const onConfirm = vi.fn();

    render(
      <CancelDialogView isOpen canConfirm isSubmitting={false} onConfirm={onConfirm} onClose={onClose}>
        <p>Reason selected</p>
      </CancelDialogView>
    );

    const dialog = screen.getByRole("dialog", { name: /cancel subscription/i });
    expect(dialog).toBeInTheDocument();

    await user.click(screen.getByRole("button", { name: /confirm cancel/i }));
    expect(onConfirm).toHaveBeenCalledTimes(1);
    expect(onClose).not.toHaveBeenCalled();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Event listeners moved from `document` to `#root` + portal containers | `e.stopPropagation()` inside portals now stops bubbling to `document` listeners |
| **React 18** | Concurrent rendering + `createRoot` hydration for portals | Defer portal rendering until `useEffect` mount to avoid hydration mismatches |
| **React 19.3** | Native `<dialog>` / Popover support, `ref` prop, callback ref cleanups | Replace `forwardRef` wrappers around portal triggers with regular `ref` props |

---

## 10. Security & Hardening

- **Clickjacking & z-index spoofing**: Never allow untrusted third-party embeds to portal into your top-level `#portal-root` where they could overlay auth/payment buttons.
- **HTML injection**: Never pass unsanitized user HTML into `dangerouslySetInnerHTML` inside portaled tooltips/popovers; render React JSX text nodes.
- **Open-redirect links**: Validate any `href` passed inside a portaled menu/dialog against an allowlist (`https://` or relative `/`).

---

## 11. Real-World Case Study

In a multi-panel SaaS analytics dashboard, every widget card uses `overflow: hidden` and `contain: layout` for GPU-accelerated drag-and-drop. Inline row action menus were clipped by card borders, and tooltips were buried under adjacent chart layers.

**Layered Fix:**
1. **`shared/ui/Portal.tsx`**: Centralized portal wrapper mounting into `<div id="portal-root">` with theme CSS variables on `:root`.
2. **`features/dashboard/ui/WidgetMenuView.tsx`**: Pure presentational menu rendering inside `<Portal>` with `e.stopPropagation()` so clicking menu items does not trigger card selection.
3. **`features/dashboard/model/useWidgetMenuViewModel.ts`**: Manages `isOpen`, coordinates positioning state, and dispatches `api/` mutations cleanly without leaking `createPortal` into business logic.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does createPortal solve that CSS z-index alone cannot?</summary>

`z-index` only orders elements within the same **stacking context**. If an ancestor has `overflow: hidden`, `transform`, `filter`, `opacity < 1`, or `isolation: isolate`, child elements are clipped or trapped in that stacking context regardless of `z-index: 99999`. `createPortal` moves the DOM node to `<body>` or `#portal-root`, escaping those ancestor constraints.
</details>

<details>
<summary>2. How do React events behave inside a portal?</summary>

React synthetic events bubble through the **React Fiber tree**, not the DOM tree. Even though a modal's DOM node lives under `<body>`, clicking a button inside it triggers `onClick` handlers on React parent components. Use `e.stopPropagation()` on the portal wrapper if parent click handlers should not fire.
</details>

<details>
<summary>3. Does React Context work across a portal boundary?</summary>

Yes. Because `createPortal` keeps the child at its original position in the React Fiber tree, `useContext` and `use(Context)` read the nearest Provider above the component that called `createPortal`.
</details>

<details>
<summary>4. Why do CSS variables or dark-mode classes on #root fail inside portals?</summary>

CSS inheritance follows the **DOM tree**, not the React tree. A portal mounted under `<body>` is a sibling of `#root`, not a descendant. Fix this by placing theme classes and CSS custom properties on `<html>` (`:root`) or `<body>`, or by portaling into a container inside the themed element.
</details>

<details>
<summary>5. How do you safely use portals with Server-Side Rendering (SSR)?</summary>

`document` does not exist on the server, and portals cannot be serialized into the initial HTML at a different DOM location without causing a hydration mismatch. Defer `createPortal` until after client mount using `useEffect` (`const [mounted, setMounted] = useState(false)`), or use native `<dialog>`.
</details>

<details>
<summary>6. Why does React Testing Library's container.querySelector fail to find portaled elements?</summary>

`render()` returns a `container` (`<div>`) where the component's non-portaled DOM lives, whereas `createPortal` appends nodes to `document.body` or `#portal-root`. Always use `screen.getByRole(...)`, which queries `document.body`.
</details>

<details>
<summary>7. When should you prefer native &lt;dialog&gt; over createPortal?</summary>

When building modal dialogs that don't require complex third-party anchor positioning. `dialog.showModal()` places the element in the browser's **Top Layer** (above all `z-index` stacking contexts), traps focus, handles `Escape`, and makes background content `inert` natively with zero portal boilerplate.
</details>

<details>
<summary>8. What happens in React Internals when a portal's target container is outside #root?</summary>

In React 17+, `createPortal` attaches React's delegated event listeners onto the portal's `containerInfo` DOM node as well, ensuring events inside a portal outside `#root` are still captured and dispatched up the React Fiber tree.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Render a Toast Notification via Portal</summary>

Build a `ToastPortal` UI component that renders a status message (`role="status"`) into `document.body` only when `message` is non-null.

```tsx
import { useEffect, useState } from "react";
import { createPortal } from "react-dom";

export function ToastPortal({ message }: { message: string | null }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);

  if (!mounted || !message) return null;
  return createPortal(
    <div role="status" aria-live="polite" className="fixed bottom-4 right-4 rounded bg-slate-900 px-4 py-2 text-white">
      {message}
    </div>,
    document.body
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Prevent Portal Event Bubbling to a Card</summary>

Fix a clickable card that accidentally navigates when the user clicks a button inside its portaled confirmation dialog.

```tsx
export function CardWithPortal({ onCardClick, onConfirm }: { onCardClick: () => void; onConfirm: () => void }) {
  return (
    <div onClick={onCardClick}>
      <span>Order #42</span>
      {createPortal(
        <div role="dialog" onClick={(e) => e.stopPropagation()}>
          <button type="button" onClick={onConfirm}>Confirm</button>
        </div>,
        document.body
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Portal into a Custom Theme Container</summary>

Create a `ScopedPortal` component that accepts a `containerRef: RefObject<HTMLElement | null>` so portaled tooltips inherit scoped CSS variables from a specific layout panel.

```tsx
import { useEffect, useState, type ReactNode, type RefObject } from "react";
import { createPortal } from "react-dom";

export function ScopedPortal({
  containerRef,
  children,
}: {
  containerRef: RefObject<HTMLElement | null>;
  children: ReactNode;
}) {
  const [target, setTarget] = useState<HTMLElement | null>(null);
  useEffect(() => setTarget(containerRef.current), [containerRef]);
  return target ? createPortal(children, target) : null;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Escape-Key & Focus Restoration Hook for Portaled Modal</summary>

Write a neutral `shared/dom-hooks/useDialogFocus.ts` hook that saves `document.activeElement` on open and restores it on close.

```ts
import { useEffect, type RefObject } from "react";

export function useDialogFocus(isOpen: boolean, dialogRef: RefObject<HTMLElement | null>, onClose: () => void) {
  useEffect(() => {
    if (!isOpen) return;
    const previousFocus = document.activeElement as HTMLElement | null;
    dialogRef.current?.focus();

    const onKeyDown = (e: KeyboardEvent) => {
      if (e.key === "Escape") onClose();
    };
    document.addEventListener("keydown", onKeyDown);

    return () => {
      document.removeEventListener("keydown", onKeyDown);
      previousFocus?.focus();
    };
  }, [isOpen, dialogRef, onClose]);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Dropdown Menu with Click-Outside & Portal</summary>

Separate a dropdown's open/close state (`model/`), click-outside detection (`shared/dom-hooks/`), and portaled menu markup (`ui/`).

```tsx
// ui/DropdownMenuView.tsx — pure UI, zero hooks from state/api/model
import type { Ref } from "react";
import { Portal } from "../../../shared/ui/Portal";

export interface DropdownMenuViewProps {
  isOpen: boolean;
  items: readonly { id: string; label: string }[];
  menuRef: Ref<HTMLUListElement>;
  onToggle: () => void;
  onSelect: (id: string) => void;
}

export function DropdownMenuView({ isOpen, items, menuRef, onToggle, onSelect }: DropdownMenuViewProps) {
  return (
    <>
      <button type="button" aria-expanded={isOpen} aria-haspopup="menu" onClick={onToggle}>
        Actions
      </button>
      {isOpen && (
        <Portal>
          <ul ref={menuRef} role="menu" onClick={(e) => e.stopPropagation()} className="fixed rounded border bg-white p-1 shadow">
            {items.map((item) => (
              <li key={item.id} role="menuitem">
                <button type="button" onClick={() => onSelect(item.id)}>{item.label}</button>
              </li>
            ))}
          </ul>
        </Portal>
      )}
    </>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Native &lt;dialog&gt; Wrapper with React 19 Callback Ref Cleanup</summary>

Implement a `NativeModal` using React 19's callback ref cleanup to wire `cancel` events cleanly without extra `useEffect` boilerplate.

```tsx
import type { ReactNode } from "react";

export function NativeModal({ open, onClose, children }: { open: boolean; onClose: () => void; children: ReactNode }) {
  return (
    <dialog
      ref={(node) => {
        if (!node) return;
        if (open && !node.open) node.showModal();
        if (!open && node.open) node.close();
        const handleCancel = (e: Event) => {
          e.preventDefault();
          onClose();
        };
        node.addEventListener("cancel", handleCancel);
        return () => node.removeEventListener("cancel", handleCancel);
      }}
      className="rounded-xl p-6 backdrop:bg-black/40"
    >
      {children}
    </dialog>
  );
}
```
</details>

---

**Navigation:** [← Previous: —](./README.md) | [Module Index](./README.md) | [Next: 01 — Refs and Imperative Handles →](./01-refs-and-imperative-handles.md)
