# Popover API, `<dialog>`, and Anchor Positioning

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Native `<dialog>`, `popover="auto"`, and CSS Anchor Positioning (`anchor-name`, `position-anchor`) eliminate heavy portal/z-index/popper libraries (0 KB JS overhead). React 19 natively supports `popover` and `popoverTarget` JSX props.

---

## 1. Concept Overview

For years, React UIs needed `createPortal`, `z-index: 9999` wars, outside-click listeners, and `Floating UI` just to render a dropdown menu, tooltip, or modal dialog. Modern browsers now provide three native **Top Layer** and positioning primitives:
1. **`<dialog>` (`showModal()` / `close()`)**: Renders modals in the browser's **Top Layer** (above every `z-index` and `overflow: hidden`), handles `Escape` light-dismissal, adds `::backdrop`, and automatically makes the rest of the document inert.
2. **Popover API (`popover="auto" | "manual"`, `showPopover()`, `onToggle`)**: Renders non-modal popovers, menus, and tooltips in the Top Layer with automatic light-dismiss (clicking outside or pressing `Escape` closes it, and opening one `popover="auto"` closes others).
3. **CSS Anchor Positioning (`anchor-name`, `position-anchor`, `position-area`)**: Positions a popover relative to its trigger in pure CSS without `getBoundingClientRect()` JS measurements or scroll listeners.

```text
React State (isOpen) ──▶ useEffect ──▶ dialogRef.current.showModal() / close()
                                              │
User presses Escape / Backdrop ──▶ onCancel / onClose ──▶ syncs isOpen = false in model/
```

In our layered architecture:
- `shared/dom-hooks/useDialogControl.ts` and `usePopoverToggle.ts` synchronize React boolean state with imperative `showModal()`/`close()` and native `toggle`/`close` events (StrictMode-safe).
- `ui/` renders pure `<dialog ref={dialogRef} onClose={onClose}>` or `<div popover="auto">` with props only.

---

## 2. Key Mechanics & Architecture

- **Never toggle `<dialog open={isOpen}>` for modals**: Passing the `open` HTML attribute renders a *non-modal* dialog without `::backdrop`, without Top Layer promotion, and without `Escape` / `inert` behavior. You **must** call `dialog.showModal()` inside `useEffect`.
- **Syncing `Escape` dismissal back to React**: When a user presses `Escape` on a modal `<dialog>`, the browser closes the dialog natively and fires a `close` event (and `cancel` before closing). Always pass `onClose={onRequestClose}` so React state stays synchronized!
- **Popover `onToggle`**: React 19 supports `onToggle={(e) => onOpenChange(e.newState === 'open')}` on elements with `popover="auto"`, keeping React state aligned with light-dismissal.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `showModal()` / `close()` called in `useEffect` after `<dialog>` commits |
| **Batching Semantics** | Native `close` and `toggle` events batch React 19 state updates |
| **StrictMode Behavior** | Double-mount calls `showModal()` -> `close()` -> `showModal()`; guard `if (!el.open) el.showModal()` |
| **React Compiler Impact** | Auto-memoizes `onClose` and `onToggle` callbacks |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useDialogModal.ts`)

```ts
// shared/dom-hooks/useDialogModal.ts
import { useEffect, type RefObject } from 'react';

export function useDialogModal(
  dialogRef: RefObject<HTMLDialogElement | null>,
  isOpen: boolean,
): void {
  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;

    if (isOpen) {
      if (!dialog.open && typeof dialog.showModal === 'function') {
        dialog.showModal();
      }
    } else if (dialog.open && typeof dialog.close === 'function') {
      dialog.close();
    }

    return () => {
      if (dialog.open && typeof dialog.close === 'function') {
        dialog.close();
      }
    };
  }, [dialogRef, isOpen]);
}
```
Output:
```text
isOpen: true -> dialog.showModal() promotes <dialog> to Top Layer
StrictMode cleanup -> dialog.close(); remount -> dialog.showModal() cleanly
isOpen: false -> dialog.close()
```

### Example 2: Production / Real-World Integration (Pure `ui/` Modal + `model/` Container)

```tsx
// features/confirm/ui/ConfirmDialogView.tsx — Pure UI (React 19 ref prop, props in, events out)
import type { RefObject } from 'react';

interface ConfirmDialogViewProps {
  dialogRef: RefObject<HTMLDialogElement | null>;
  title: string;
  description: string;
  onConfirm: () => void;
  onClose: () => void;
}

export function ConfirmDialogView({
  dialogRef,
  title,
  description,
  onConfirm,
  onClose,
}: ConfirmDialogViewProps) {
  return (
    <dialog
      ref={dialogRef}
      onClose={onClose}
      aria-labelledby="confirm-title"
      className="rounded-lg p-6 shadow-2xl backdrop:bg-slate-900/50"
    >
      <h2 id="confirm-title" className="text-lg font-semibold">
        {title}
      </h2>
      <p className="mt-2 text-sm text-slate-600">{description}</p>
      <div className="mt-4 flex justify-end gap-2">
        <button type="button" onClick={onClose} className="rounded border px-3 py-1.5 text-sm">
          Cancel
        </button>
        <button
          type="button"
          onClick={onConfirm}
          className="rounded bg-red-600 px-3 py-1.5 text-sm text-white"
        >
          Confirm
        </button>
      </div>
    </dialog>
  );
}
```

```tsx
// features/confirm/model/ConfirmDialogContainer.tsx
import { useRef } from 'react';
import { useDialogModal } from '../../../shared/dom-hooks/useDialogModal';
import { ConfirmDialogView } from '../ui/ConfirmDialogView';

export function ConfirmDialogContainer({
  isOpen,
  onConfirm,
  onClose,
}: {
  isOpen: boolean;
  onConfirm: () => void;
  onClose: () => void;
}) {
  const dialogRef = useRef<HTMLDialogElement | null>(null);
  useDialogModal(dialogRef, isOpen);

  return (
    <ConfirmDialogView
      dialogRef={dialogRef}
      title="Delete project?"
      description="This action cannot be undone."
      onConfirm={onConfirm}
      onClose={onClose}
    />
  );
}
```
Output:
```html
<dialog aria-labelledby="confirm-title" open="">
  <h2 id="confirm-title">Delete project?</h2>
  <p>This action cannot be undone.</p>
  ...
</dialog>
```

### Example 3: Edge Case / Complex Scenario (Popover API + CSS Anchor Positioning)

```tsx
// features/menu/ui/AnchoredActionMenu.tsx — Pure UI using native Popover + CSS Anchor Positioning
import { useId } from 'react';

interface AnchoredActionMenuProps {
  label: string;
  items: readonly { id: string; text: string }[];
  onSelect: (id: string) => void;
}

export function AnchoredActionMenu({ label, items, onSelect }: AnchoredActionMenuProps) {
  const menuId = useId();
  const anchorName = `--anchor-${menuId.replace(/:/g, '')}`;

  return (
    <div>
      <button
        type="button"
        popoverTarget={menuId}
        style={{ anchorName } as React.CSSProperties}
        className="rounded border px-3 py-1.5 text-sm"
      >
        {label}
      </button>
      <div
        id={menuId}
        popover="auto"
        style={{ positionAnchor: anchorName, positionArea: 'bottom span-right' } as React.CSSProperties}
        className="m-0 mt-1 rounded border bg-white p-1 shadow-lg"
      >
        {items.map((item) => (
          <button
            key={item.id}
            type="button"
            popoverTarget={menuId}
            popoverTargetAction="hide"
            onClick={() => onSelect(item.id)}
            className="block w-full rounded px-3 py-1.5 text-left text-sm hover:bg-slate-100"
          >
            {item.text}
          </button>
        ))}
      </div>
    </div>
  );
}
```
Output:
```text
Clicking trigger opens popover in Top Layer anchored below button; clicking outside or pressing Esc light-dismisses automatically.
```

### Example 4: Failure Mode / Pitfall & Remediation

Using `<dialog open={isOpen}>` instead of `showModal()` silently skips Top Layer, `::backdrop`, `Escape` handling, and background inertness—and calling `showModal()` when `dialog.open` is already `true` throws `InvalidStateError`:

```tsx
// BAD: Declarative open prop = non-modal dialog, no backdrop, no Esc, no Top Layer!
<dialog open={isOpen}>...</dialog>

// GOOD: Use useDialogModal (checks !dialog.open before calling showModal()) + onClose sync
<dialog ref={dialogRef} onClose={onClose}>...</dialog>
```
Output:
```text
BAD: Renders inline without backdrop; Escape key does nothing; Tab escapes to page behind.
GOOD: True Top Layer modal with ::backdrop, Escape dismissal, and automatic focus return.
```

### Example 5: Idiomatic Modern React 19 Pattern (React 19 `popover` + `onToggle` + `<form method="dialog">`)

In React 19, native `<form method="dialog">` inside `<dialog>` closes the dialog on submit without `e.preventDefault()`, setting `dialog.returnValue` to the clicked submit button's `value` (`"confirm"` vs `"cancel"`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `<dialog open={isOpen}>` for modals | `open` attribute creates a non-modal dialog without Top Layer | Always call `dialog.showModal()` via `useDialogModal` |
| Calling `dialog.showModal()` without checking `!dialog.open` | Throws `InvalidStateError` if already open (e.g. StrictMode) | Guard `if (!dialog.open) dialog.showModal()` |
| Forgetting `onClose` on `<dialog>` | Pressing `Escape` closes the DOM dialog while React `isOpen` stays `true` | Bind `onClose={onRequestClose}` to sync React state |
| Using `z-index: 99999` hacks for dropdowns inside `overflow: hidden` cards | Traditional CSS stacking contexts clip positioned menus | Use `popover="auto"` to promote the menu to the browser Top Layer |
| Passing `useId()` raw colons (`:r1:`) as CSS `--anchor-name` | Colons in `--anchor-:r1:` are invalid CSS ident syntax unless escaped | Strip colons (`id.replace(/:/g, '')`) for `anchorName` |
| Hardcoding `dialog.showModal()` inside a `ui/` click handler without state | Desyncs parent `model/` state from DOM state | Control `isOpen` in `model/` and sync via `useDialogModal` |

---

## 5. React Internals: Beneath the Abstraction

Top Layer elements (`showModal()` and `popover="auto"`) are rendered by the browser outside the normal DOM stacking context—similar to an automatic `createPortal`, except the React Fiber tree stays right where you declared it! React 19's `react-dom` recognizes `popover`, `popoverTarget`, `popoverTargetAction`, and `onToggle` natively on intrinsic elements without custom attribute warnings.

---

## 6. Performance, Bundling & React Compiler

- **Zero portal & positioning JS**: Replacing `Floating UI` + `react-focus-lock` with `popover="auto"` + CSS Anchor Positioning saves 15–25 KB gzipped and removes scroll/resize JS listeners.
- **Fallback note**: For older browsers lacking CSS Anchor Positioning (`CSS.supports('anchor-name', '--a')`), `@floating-ui/react` remains a clean progressive enhancement.

---

## 7. Accessibility (a11y) & Usability

- **`<dialog>` built-in a11y**: `showModal()` automatically exposes `role="dialog"` + `aria-modal="true"`, traps focus within the dialog + browser chrome, and restores focus to the trigger when closed.
- **Backdrop click-to-close**: Native `<dialog>` does *not* close on backdrop click by default. If desired, check `if (e.target === dialogRef.current) onClose()` in `onClick` (making sure inner content wraps in a `<div>` with padding).

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

Note: jsdom historically has partial `<dialog>` support, so guard `typeof dialog.showModal === 'function'` in `useDialogModal` or mock `HTMLDialogElement.prototype.showModal` in Vitest setup:

```ts
// test/setup.ts or per-test
HTMLDialogElement.prototype.showModal ??= function () {
  this.setAttribute('open', '');
};
HTMLDialogElement.prototype.close ??= function () {
  this.removeAttribute('open');
  this.dispatchEvent(new Event('close'));
};
```

### Playwright Chromium Verification

In Playwright, real Chromium supports Top Layer `<dialog>`, `::backdrop`, `popover="auto"`, and CSS Anchor Positioning natively: click the trigger, assert `await expect(page.getByRole('dialog')).toBeVisible()`, press `Escape`, and verify the dialog closes and React `isOpen` resets to `false`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Required `createPortal` + manual focus traps + `z-index` management | `<dialog>` had spotty cross-browser support |
| **React 18** | `<dialog>` universal in browsers; `popover` needed `as any` TS casts | Needed type augmentation for `popover` / `popoverTarget` |
| **React 19 (19.3)** | Native JSX support for `popover`, `popoverTarget`, `onToggle`, and `ref` props | Replace custom portal dropdowns with native `<dialog>` and `popover="auto"` |

---

## 10. Security & Hardening

- **Top Layer spoofing**: Browsers allow Top Layer elements to cover the entire viewport; never render untrusted third-party HTML inside a `<dialog>` or `popover` that could mimic browser auth prompts.

---

## 11. Real-World Case Study

A card-grid dashboard had clipped action menus inside `overflow-hidden` cards. Switching the menu from `position: absolute` to `popover="auto"` + CSS Anchor Positioning (`anchor-name` / `position-area`) fixed clipping across every card immediately, removed 18 KB of positioning JS, and eliminated `z-index` conflicts with sticky headers.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between <code>&lt;dialog open&gt;</code> and <code>dialog.showModal()</code>?</summary>
<code>&lt;dialog open&gt;</code> renders a non-modal inline dialog with no Top Layer promotion, no <code>::backdrop</code>, no <code>Escape</code> dismissal, and no background inertness. <code>showModal()</code> activates all four modal behaviors.
</details>

<details>
<summary>2. Why must you attach <code>onClose</code> to a controlled <code>&lt;dialog&gt;</code> in React?</summary>
Pressing <code>Escape</code> closes the native modal dialog directly in the DOM. Without <code>onClose</code> updating React's <code>isOpen</code> state, React still thinks the dialog is open and won't re-open it on the next click.
</details>

<details>
<summary>3. What is the browser Top Layer and why does it eliminate <code>z-index</code> wars?</summary>
The Top Layer is a dedicated rendering layer above the root document stacking context. Elements promoted via <code>showModal()</code> or <code>popover</code> always paint above any <code>z-index</code> or <code>overflow: hidden</code> ancestor.
</details>

<details>
<summary>4. How does <code>popover="auto"</code> differ from <code>popover="manual"</code>?</summary>
<code>popover="auto"</code> light-dismisses when clicking outside or pressing <code>Escape</code> and automatically closes other open auto-popovers. <code>popover="manual"</code> stays open until explicitly closed (useful for persistent toasts).
</details>

<details>
<summary>5. Why does <code>useDialogModal</code> check <code>!dialog.open</code> before calling <code>showModal()</code>?</summary>
Calling <code>showModal()</code> on an already-open <code>&lt;dialog&gt;</code> throws an <code>InvalidStateError</code> DOMException, which can happen during React StrictMode double-mounts or rapid prop changes.
</details>

<details>
<summary>6. Why must colons be stripped from React's <code>useId()</code> when generating CSS <code>anchor-name</code>?</summary>
<code>useId()</code> returns strings like <code>:r0:</code>. Unescaped colons inside a CSS dashed-ident (<code>--anchor-:r0:</code>) are invalid CSS syntax and cause the browser to ignore the anchor.
</details>

<details>
<summary>7. How do you implement backdrop click-to-close on a native <code>&lt;dialog&gt;</code>?</summary>
Put padding on an inner wrapper <code>&lt;div&gt;</code> and zero padding on <code>&lt;dialog&gt;</code>; then in <code>&lt;dialog onClick&gt;</code>, close if <code>e.target === e.currentTarget</code>.
</details>

<details>
<summary>8. How do you test <code>&lt;dialog&gt;</code> hooks in Vitest jsdom?</summary>
Polyfill <code>HTMLDialogElement.prototype.showModal</code> and <code>close</code> in your Vitest setup (or guard <code>typeof dialog.showModal === 'function'</code>), and run full Top Layer + <code>Escape</code> tests in Playwright.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add Backdrop Click-to-Close to <code>ConfirmDialogView</code></summary>

Update `ConfirmDialogView` so clicking the `::backdrop` (outside the inner panel) calls `onClose`.

```tsx
<dialog ref={dialogRef} onClose={onClose} onClick={(e) => { if (e.target === e.currentTarget) onClose(); }} className="p-0">
  <div className="p-6">{/* modal content */}</div>
</dialog>
```
</details>

<details>
<summary>Exercise 2 (Easy): Sync Popover State with React 19 <code>onToggle</code></summary>

Create a controlled popover wrapper that logs `'open'` or `'closed'` via `onToggle`.

```tsx
<div
  id="info-pop"
  popover="auto"
  onToggle={(e) => onOpenChange(e.newState === 'open')}
>
  Details
</div>
```
</details>

<details>
<summary>Exercise 3 (Medium): Use <code>&lt;form method="dialog"&gt;</code> Return Values</summary>

Build a dialog form with `Cancel` (`value="cancel"`) and `Delete` (`value="delete"`) buttons and read `dialogRef.current?.returnValue` in `onClose`.

```tsx
<dialog
  ref={dialogRef}
  onClose={(e) => onResult(e.currentTarget.returnValue === 'delete')}
>
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="delete">Delete</button>
  </form>
</dialog>
```
</details>

<details>
<summary>Exercise 4 (Medium): Feature-Detect CSS Anchor Positioning</summary>

Write a pure SSR-safe helper `supportsAnchorPositioning()` for progressive enhancement.

```ts
export function supportsAnchorPositioning(): boolean {
  return typeof CSS !== 'undefined' && typeof CSS.supports === 'function' && CSS.supports('anchor-name', '--a');
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Imperative <code>useConfirmDialog</code> Promise Hook</summary>

Build a `model/` hook returning `{ confirm: () => Promise<boolean>, dialogProps }` that resolves `true`/`false` when the user confirms or presses `Escape`.

```ts
export function useConfirmDialog() {
  const resolverRef = useRef<((ok: boolean) => void) | null>(null);
  const [isOpen, setIsOpen] = useState(false);

  const confirm = useCallback(() => {
    setIsOpen(true);
    return new Promise<boolean>((resolve) => {
      resolverRef.current = resolve;
    });
  }, []);

  const settle = useCallback((ok: boolean) => {
    setIsOpen(false);
    resolverRef.current?.(ok);
    resolverRef.current = null;
  }, []);

  return { isOpen, confirm, onConfirm: () => settle(true), onClose: () => settle(false) };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Top-Layer & Popover Light-Dismiss Test</summary>

Write a Playwright test opening `AnchoredActionMenu`, clicking outside at `(0, 0)`, and asserting the menu hides automatically.

```ts
test('popover light-dismisses on outside click', async ({ page }) => {
  await page.goto('/menu');
  await page.getByRole('button', { name: /actions/i }).click();
  const item = page.getByRole('button', { name: /duplicate/i });
  await expect(item).toBeVisible();
  await page.mouse.click(5, 5);
  await expect(item).toBeHidden();
});
```
</details>

---

**Navigation:** [← Previous: Focus Management and `inert`](./20-focus-management-and-inert.md) | [Module Index](./README.md) | [Next: Scroll and Resize Performance →](./22-scroll-and-resize-performance.md)
