# Focus Management and `inert`

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Native `inert` HTML attribute + `element.focus({ preventScroll })` require 0 KB of third-party focus-trap libraries; React 19 natively supports boolean `inert={true}` in JSX.

---

## 1. Concept Overview

When a modal, drawer, or full-screen overlay opens, keyboard and screen-reader users must not accidentally `Tab` into the dimmed page behind it—and when the overlay closes, focus must return to the exact button that opened it.

Historically, React apps relied on brittle JavaScript `Tab`-key interceptors to trap focus. Modern browsers—and **React 19**—support the native **`inert`** HTML attribute (`<main inert={isModalOpen}>`). Setting `inert` makes an entire DOM subtree non-focusable, non-clickable, and hidden from the accessibility tree in one declarative attribute!

```text
isOpen: false ──▶ Trigger Button focused ──▶ <main inert={false}>
       │
   click / open
       ▼
isOpen: true  ──▶ save activeElement in ref ──▶ <main inert={true}> + focus dialog
       │
   close / Esc
       ▼
isOpen: false ──▶ <main inert={false}> ──▶ restoreFocusRef.current?.focus()
```

In our layered architecture:
- `shared/dom-hooks/useFocusReturn.ts` saves `document.activeElement` when `isOpen` becomes `true` and restores focus when `isOpen` becomes `false`.
- `shared/dom-hooks/useFocusVisible.ts` or `useFocusWithin.ts` tracks focus state cleanly without polluting `ui/`.
- `ui/` components accept `inert={isBackgroundInert}` and `ref` (React 19 native `ref` prop!) as pure props.

---

## 2. Key Mechanics & Architecture

- **React 19 boolean `inert` support**: In React 17/18, passing `inert={true}` rendered `inert="true"` or warned; React 19 treats `inert` as a proper boolean DOM property (`inert=""` when `true`, omitted when `false`).
- **Focus restoration timing**: Save `previousFocusRef.current = document.activeElement as HTMLElement | null` when opening, and restore inside `useEffect` cleanup (or when `isOpen` transitions `true -> false`)—checking `.isConnected` so you don't call `.focus()` on a detached node.
- **Native `<dialog>.showModal()` vs `inert`**: Native `<dialog>.showModal()` puts the dialog in the top layer and makes the rest of the document inert automatically; for custom React portals/drawers, `inert={isOpen}` on the app shell achieves the same protection.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `inert` attribute updates in Commit; `focus()` runs in `useEffect` after DOM commit |
| **Batching Semantics** | Opening/closing state batches with `inert` DOM update in the same commit |
| **StrictMode Behavior** | Double-mount in dev must not lose `previousFocusRef` or leave focus stranded |
| **React Compiler Impact** | Auto-memoizes focus callbacks; keep `ref` reads inside `useEffect`/handlers |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useFocusReturn.ts`)

```ts
// shared/dom-hooks/useFocusReturn.ts
import { useEffect, useRef, type RefObject } from 'react';

export function useFocusReturn(
  isOpen: boolean,
  targetRef: RefObject<HTMLElement | null>,
): void {
  const triggerRef = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (typeof document === 'undefined') return;
    if (isOpen) {
      triggerRef.current =
        document.activeElement instanceof HTMLElement ? document.activeElement : null;
      targetRef.current?.focus({ preventScroll: true });
      return () => {
        const prev = triggerRef.current;
        if (prev && prev.isConnected) {
          prev.focus({ preventScroll: true });
        }
      };
    }
  }, [isOpen, targetRef]);
}
```
Output:
```text
isOpen: false -> true: captures <button>Open</button>, focuses <div role="dialog" tabIndex={-1}>
isOpen: true -> false: restores focus to <button>Open</button>
```

### Example 2: Production / Real-World Integration (App Shell `inert` + Pure `ui/` Drawer)

```tsx
// features/drawer/ui/DrawerPanel.tsx — Pure UI (React 19 native ref prop, props only)
import type { RefObject } from 'react';

interface DrawerPanelProps {
  panelRef: RefObject<HTMLDivElement | null>;
  isOpen: boolean;
  title: string;
  onClose: () => void;
  children: React.ReactNode;
}

export function DrawerPanel({
  panelRef,
  isOpen,
  title,
  onClose,
  children,
}: DrawerPanelProps) {
  if (!isOpen) return null;
  return (
    <div
      ref={panelRef}
      role="dialog"
      aria-modal="true"
      aria-label={title}
      tabIndex={-1}
      className="fixed inset-y-0 right-0 w-80 bg-white p-6 shadow-xl outline-none"
    >
      <div className="mb-4 flex items-center justify-between">
        <h2 className="text-lg font-semibold">{title}</h2>
        <button type="button" onClick={onClose} aria-label="Close drawer">
          ✕
        </button>
      </div>
      {children}
    </div>
  );
}
```

```tsx
// features/drawer/model/DrawerShellContainer.tsx
import { useRef, useState } from 'react';
import { useFocusReturn } from '../../../shared/dom-hooks/useFocusReturn';
import { DrawerPanel } from '../ui/DrawerPanel';

export function DrawerShellContainer({ children }: { children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);
  const panelRef = useRef<HTMLDivElement | null>(null);
  useFocusReturn(isOpen, panelRef);

  return (
    <>
      <main inert={isOpen}>
        <button type="button" onClick={() => setIsOpen(true)}>
          Open Settings
        </button>
        {children}
      </main>
      <DrawerPanel
        panelRef={panelRef}
        isOpen={isOpen}
        title="Settings"
        onClose={() => setIsOpen(false)}
      >
        <button type="button">Save preferences</button>
      </DrawerPanel>
    </>
  );
}
```
Output:
```html
<main inert="">
  <button type="button">Open Settings</button>
</main>
<div role="dialog" aria-modal="true" aria-label="Settings" tabindex="-1">...</div>
```

### Example 3: Edge Case / Complex Scenario (Roving `tabIndex` for Toolbars/Lists)

For horizontal toolbars or radio groups, only the active item has `tabIndex={0}` while siblings have `tabIndex={-1}`, and `ArrowLeft`/`ArrowRight` moves focus programmatically:

```ts
// shared/dom-hooks/useRovingIndex.ts
import { useCallback, useState } from 'react';

export function useRovingIndex(count: number) {
  const [activeIndex, setActiveIndex] = useState(0);

  const onKeyDown = useCallback(
    (key: string) => {
      if (count <= 0) return;
      if (key === 'ArrowRight' || key === 'ArrowDown') {
        setActiveIndex((i) => (i + 1) % count);
      } else if (key === 'ArrowLeft' || key === 'ArrowUp') {
        setActiveIndex((i) => (i - 1 + count) % count);
      } else if (key === 'Home') {
        setActiveIndex(0);
      } else if (key === 'End') {
        setActiveIndex(count - 1);
      }
    },
    [count],
  );

  return { activeIndex, setActiveIndex, onKeyDown };
}
```
Output:
```text
activeIndex: 0 -> ArrowRight -> activeIndex: 1 (item[1] gets tabIndex={0} and .focus())
```

### Example 4: Failure Mode / Pitfall & Remediation

Putting `inert={isOpen}` on a wrapper that *contains* the modal itself makes the modal's own Close button unclickable and unfocusable!

```tsx
// BAD: Modal is inside the inert container -> user is locked out!
<div inert={isOpen}>
  <MainContent />
  {isOpen && <DrawerPanel />}
</div>

// GOOD: Put inert only on sibling background content (or render modal in a Portal)
<>
  <main inert={isOpen}><MainContent /></main>
  {isOpen && <DrawerPanel />}
</>
```
Output:
```text
BAD: Close button inside DrawerPanel cannot receive focus or clicks!
GOOD: Background <main> is inert; DrawerPanel remains fully interactive.
```

### Example 5: Idiomatic Modern React 19 Pattern (React 19 `inert` Boolean + Native `ref` Prop)

In React 19, `<main inert={isOpen}>` works natively without `inert={isOpen ? '' : undefined}` workarounds, and `DrawerPanel` accepts `ref` or `panelRef` as a plain prop without `forwardRef`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `.focus()` during render | DOM node may not exist yet and violates render purity | Call `.focus()` inside `useEffect` or event handlers |
| Putting `inert` on an ancestor of the open modal | Makes the modal itself inert and unreachable | Apply `inert` only to sibling background containers |
| Using `autoFocus` everywhere without restoring focus on close | Leaves focus on `<body>` when modal closes | Use `useFocusReturn` to return focus to the trigger |
| Calling `prev.focus()` without checking `prev.isConnected` | If trigger unmounted (e.g. deleted row), focus fails silently | Check `prev.isConnected`; fall back to a landmark heading if detached |
| Relying on `inert={isOpen ? '' : undefined}` string hacks in React 19 | Legacy React 17/18 workaround no longer needed | Use clean boolean `inert={isOpen}` in React 19+ |
| Hardcoding `document.querySelector` focus traps inside `ui/` | Couples `ui/` to global DOM queries | Keep focus hooks in `shared/dom-hooks/` and wire in `model/` |

---

## 5. React Internals: Beneath the Abstraction

In React 19's `react-dom` host config (`setInitialDOMProperties` / `diffProperties`), `inert` is handled as a boolean property (`domElement.inert = Boolean(value)`). When `isOpen` flips to `true`, React commits `main.inert = true` synchronously in the Mutation sub-phase of Commit, then `useEffect` runs after paint to move focus into the dialog. Because `main` is already `inert`, screen readers immediately exclude the background tree from their virtual cursor.

---

## 6. Performance, Bundling & React Compiler

- **Zero bundle cost**: Native `inert` replaces multi-kilobyte `focus-trap` / `aria-hidden` DOM-walking libraries.
- **No layout thrash**: `focus({ preventScroll: true })` avoids unexpected page jumps when focusing off-screen containers.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.4.3 Focus Order**: Moving focus into an opened dialog (`tabIndex={-1}`) and returning it to the trigger on close preserves logical focus order.
- **Visible focus rings**: Never use `outline: none` without a `focus-visible:ring-2` replacement on interactive elements inside dialogs.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { DrawerPanel } from './DrawerPanel';

describe('DrawerPanel', () => {
  it('renders dialog semantics when open', () => {
    render(
      <DrawerPanel panelRef={{ current: null }} isOpen={true} title="Settings" onClose={vi.fn()}>
        <p>Body</p>
      </DrawerPanel>,
    );
    expect(screen.getByRole('dialog', { name: 'Settings' })).toHaveAttribute('aria-modal', 'true');
  });
});
```

### Focus Return Test in Vitest

Render `DrawerShellContainer`, focus `Open Settings`, click it, assert `document.activeElement` is the dialog (`role="dialog"`) and `<main>` has `inert`, then click `Close drawer` and assert `document.activeElement` is back on `Open Settings`.

### Playwright Chromium Verification

In Playwright, open the drawer, press `Tab` repeatedly (`page.keyboard.press('Tab')`), and assert `document.activeElement` never enters `<main>` while `inert` is active, then close and assert `await expect(openBtn).toBeFocused()`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `inert` not supported as boolean prop; required `inert={val ? '' : undefined}` | Remove string coercion workarounds when upgrading to React 19 |
| **React 18** | StrictMode double-effects exposed focus-restoration bugs if trigger ref wasn't re-captured | Ensure `useFocusReturn` captures `activeElement` cleanly |
| **React 19 (19.3)** | Native boolean `inert={true}` + native `ref` prop without `forwardRef` | Pass `inert={isOpen}` directly on `<main>` |

---

## 10. Security & Hardening

- **Clickjacking / Hidden UI**: `inert` blocks pointer events, `focus()`, and `find-in-page` inside the inert subtree, preventing accidental clicks on obscured controls behind a confirmation modal.

---

## 11. Real-World Case Study

A SaaS dashboard replaced a 14 KB third-party focus-trap + `aria-hidden` library with React 19's native `inert={isDrawerOpen}` on `<main>` and a 20-line `useFocusReturn` hook in `shared/dom-hooks/`. Bundle size dropped by 14 KB, `Tab` wrapping into browser chrome worked naturally, and Playwright focus-loop tests passed across Chromium and WebKit.

---

## 12. Interview Q&A

<details>
<summary>1. What does the HTML <code>inert</code> attribute do?</summary>
It makes an entire DOM subtree non-interactive: elements cannot be clicked, focused via Tab, selected, or discovered by screen readers—all declaratively without manual <code>tabIndex="-1"</code> or <code>aria-hidden</code> walking.
</details>

<details>
<summary>2. How did React 19 change <code>inert</code> support compared to React 18?</summary>
React 19 treats <code>inert</code> as a native boolean property (<code>inert={isOpen}</code>), whereas React 18 coerced booleans into <code>inert="true"</code> strings unless you passed <code>'' : undefined</code>.
</details>

<details>
<summary>3. Why should <code>focus()</code> be called with <code>{ preventScroll: true }</code>?</summary>
Without <code>preventScroll: true</code>, focusing an element near the bottom or top of a page forces the browser to scroll unexpectedly, causing jarring jumps during modal transitions.
</details>

<details>
<summary>4. What happens if the trigger button was removed from the DOM before the modal closes?</summary>
Calling <code>prev.focus()</code> on a detached node does nothing, dropping focus to <code>&lt;body&gt;</code>. Check <code>prev.isConnected</code> first and fall back to a safe container heading if disconnected.
</details>

<details>
<summary>5. Why is putting <code>inert={isOpen}</code> on the parent of both the page and the modal a critical bug?</summary>
Because <code>inert</code> cascades to all descendants—making the modal itself unclickable and unfocusable. Always place <code>inert</code> only on sibling background landmarks (or render the modal in a Portal outside the inert root).
</details>

<details>
<summary>6. How does <code>useFocusReturn</code> behave in React 19 StrictMode?</summary>
On mount with <code>isOpen: true</code>, it captures <code>activeElement</code> and focuses the dialog; StrictMode cleanup restores focus, and the remount re-focuses the dialog cleanly.
</details>

<details>
<summary>7. When do you still need roving <code>tabIndex</code> if <code>inert</code> exists?</summary>
<code>inert</code> disables an entire inactive region (like a background page behind a modal). Roving <code>tabIndex</code> manages Arrow-key focus movement *inside* an active composite widget like a toolbar, tablist, or menu.
</details>

<details>
<summary>8. How do you verify <code>inert</code> focus isolation in Playwright?</summary>
Open the modal, press <code>Tab</code> multiple times, and evaluate <code>document.activeElement?.closest('[inert]') === null</code> to prove focus never escapes into the inert background.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add <code>preventScroll</code> Focus Helper</summary>

Write a safe helper `focusSafely(el: HTMLElement | null)` that checks `el?.isConnected` before calling `focus({ preventScroll: true })`.

```ts
export function focusSafely(el: HTMLElement | null): void {
  if (el && el.isConnected) {
    el.focus({ preventScroll: true });
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Test <code>inert</code> Attribute in Vitest</summary>

Write a Testing Library test verifying `<main>` receives `inert` when `isOpen` is true and loses it on close.

```tsx
it('sets inert on main when drawer opens', () => {
  render(<DrawerShellContainer><div>Content</div></DrawerShellContainer>);
  const main = screen.getByRole('main');
  expect(main).not.toHaveAttribute('inert');
  fireEvent.click(screen.getByRole('button', { name: /open settings/i }));
  expect(main).toHaveAttribute('inert');
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Fallback Focus Target When Trigger Unmounts</summary>

Extend `useFocusReturn` with an optional `fallbackRef` so if `triggerRef.current.isConnected` is `false` on close, focus moves to `fallbackRef.current`.

```ts
return () => {
  if (triggerRef.current?.isConnected) {
    triggerRef.current.focus({ preventScroll: true });
  } else {
    fallbackRef?.current?.focus({ preventScroll: true });
  }
};
```
</details>

<details>
<summary>Exercise 4 (Medium): Build a Pure Roving-TabIndex Toolbar</summary>

Create a pure `ui/` `<Toolbar items={...} activeIndex={...} onKeyDown={...} />` where only `index === activeIndex` has `tabIndex={0}`.

```tsx
export function Toolbar({
  items,
  activeIndex,
  onSelect,
  onKeyDown,
}: {
  items: readonly string[];
  activeIndex: number;
  onSelect: (idx: number) => void;
  onKeyDown: (key: string) => void;
}) {
  return (
    <div role="toolbar" onKeyDown={(e) => onKeyDown(e.key)} className="flex gap-2">
      {items.map((label, i) => (
        <button
          key={label}
          type="button"
          tabIndex={i === activeIndex ? 0 : -1}
          onClick={() => onSelect(i)}
        >
          {label}
        </button>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Multi-Modal Stack Manager</summary>

Build a `model/` modal-stack hook where opening Modal B on top of Modal A keeps Modal A `inert` until Modal B closes, then restores focus to Modal A's trigger.

```ts
// Maintain stack: string[] of open modal IDs.
// A modal is top-most (non-inert) iff stack[stack.length - 1] === modalId.
// Background <main> is inert iff stack.length > 0.
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Tab-Cycle Focus Isolation Test</summary>

Write a Playwright test that opens the drawer, tabs 5 times, asserts focus stays inside `[role="dialog"]`, presses Close, and asserts `Open Settings` is focused.

```ts
test('isolates tab focus with inert and restores focus on close', async ({ page }) => {
  await page.goto('/drawer');
  const openBtn = page.getByRole('button', { name: /open settings/i });
  await openBtn.click();
  for (let i = 0; i < 5; i++) {
    await page.keyboard.press('Tab');
    const inMain = await page.evaluate(() => Boolean(document.activeElement?.closest('main')));
    expect(inMain).toBe(false);
  }
  await page.getByRole('button', { name: /close drawer/i }).click();
  await expect(openBtn).toBeFocused();
});
```
</details>

---

**Navigation:** [← Previous: Keyboard Shortcuts and Hotkeys](./19-keyboard-shortcuts-and-hotkeys.md) | [Module Index](./README.md) | [Next: Popover API, `<dialog>`, and Anchor Positioning →](./21-popover-dialog-and-anchor-positioning.md)
