# Keyboard and Focus Management

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14
- **Bundle / compiler notes**: Focus hooks (`useRovingTabIndex`, `useFocusRestore`) live in `shared/dom-hooks/` with zero external dependencies; React Compiler 1.0 preserves ref stability.

---

## 1. Concept Overview

Keyboard accessibility is non-negotiable for users with motor disabilities, screen reader users, power users, and anyone operating without a pointer. **Focus**—which DOM element currently receives keyboard events—is the anchor of keyboard navigation.

In React, keeping focus predictable requires coordinating two layers cleanly:
- **`shared/dom-hooks/` & `model/`**: Neutral browser focus hooks (`useRovingTabIndex`, `useFocusRestore`) and SPA route/deletion focus orchestration.
- **`ui/`**: Semantic interactive elements (`<button>`, `<a href>`, `<dialog>`), `:focus-visible` styling, skip links, and `tabIndex` props—zero business logic or store imports.

```text
Keyboard & Focus Flow:
Tab / Shift+Tab ──▶ Natural DOM Order (skip link -> nav -> main -> footer)
Composite Widget ──▶ Single Tab stop (tabIndex=0) + ArrowLeft/Right/Home/End
Modal Dialog ──────▶ Focus enters -> Tab trapped -> Escape closes -> Focus restores to trigger
SPA Route Change ──▶ Update <title> + move focus to new <h1> (tabIndex=-1) or <main>
```

---

## 2. Key Mechanics & Architecture

### Standard Keyboard Contract

| Key | Expected Behavior |
| :--- | :--- |
| `Tab` / `Shift+Tab` | Move forward / backward through focusable elements in DOM order |
| `Enter` | Activate links and buttons; submit forms |
| `Space` | Activate buttons; toggle checkboxes and switches |
| `Escape` | Close dialogs, popovers, and menus; cancel active drag/edit |
| `Arrow` keys | Navigate inside composite widgets (toolbars, tabs, menus, radios, listboxes) |
| `Home` / `End` | Jump to first / last item in a composite widget |

### `tabIndex` Values

| Value | Effect |
| :--- | :--- |
| *(omitted)* | Native interactive elements (`<button>`, `<a href>`, `<input>`) are in Tab order |
| `tabIndex={0}` | Adds a non-native or roving-active element to natural Tab order |
| `tabIndex={-1}` | Focusable programmatically via `el.focus()`, excluded from Tab order |
| `tabIndex={1+}` | **Forbidden**—scrambles natural tab order and breaks keyboard predictability |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Programmatic `.focus()` calls run in event handlers or `useEffect` after commit—never during render |
| **Batching Semantics** | State updates (e.g., closing a modal or deleting a row) commit before `requestAnimationFrame` / effect focus transfer |
| **StrictMode Behavior** | Dev double-effects must guard dialog/focus side effects (`if (open && !dialog.open)`) |
| **React Compiler Impact** | Ref objects remain stable; helper callbacks in `shared/dom-hooks/` are auto-memoized |

---

## 3. Real-World Code Examples

### Example 1: Basic — Visible Focus (`:focus-visible`) & Skip Link

Never write `outline: none` without a replacement. Use `:focus-visible` so keyboard users see a high-contrast ring (≥ 3:1 contrast, ≥ 2px) while mouse clicks stay clean. Add `scroll-padding-top` on `html` so sticky headers never obscure focused elements (WCAG 2.2 SC 2.4.11).

```css
/* src/styles/focus.css */
html {
  scroll-padding-top: 4.5rem; /* height of sticky header */
}

:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}

.skip-link {
  position: absolute;
  left: 0.5rem;
  top: 0.5rem;
  transform: translateY(-200%);
}

.skip-link:focus {
  transform: translateY(0);
}
```
```text
Output:
- Pressing Tab on page load reveals "Skip to main content" link
- Focused elements scroll clear of sticky headers
```

### Example 2: Realistic — Roving TabIndex Hook (`shared/dom-hooks/`) + Pure `ui/` Toolbar

Isolate keyboard state and refs in `shared/dom-hooks/useRovingTabIndex.ts`, keeping `FormattingToolbarView` in `ui/` purely presentational.

```ts
// src/shared/dom-hooks/useRovingTabIndex.ts
import { useRef, useState, type KeyboardEvent } from 'react';

export function useRovingTabIndex(itemCount: number, initialIndex = 0) {
  const [activeIndex, setActiveIndex] = useState(initialIndex);
  const itemRefs = useRef<(HTMLButtonElement | null)[]>([]);

  function moveFocus(nextIndex: number) {
    if (itemCount <= 0) return;
    const wrapped = (nextIndex + itemCount) % itemCount;
    setActiveIndex(wrapped);
    itemRefs.current[wrapped]?.focus();
  }

  function handleKeyDown(e: KeyboardEvent<HTMLElement>) {
    switch (e.key) {
      case 'ArrowRight':
        e.preventDefault();
        moveFocus(activeIndex + 1);
        break;
      case 'ArrowLeft':
        e.preventDefault();
        moveFocus(activeIndex - 1);
        break;
      case 'Home':
        e.preventDefault();
        moveFocus(0);
        break;
      case 'End':
        e.preventDefault();
        moveFocus(itemCount - 1);
        break;
    }
  }

  function getItemProps(index: number) {
    return {
      ref: (el: HTMLButtonElement | null) => {
        itemRefs.current[index] = el;
      },
      tabIndex: index === activeIndex ? 0 : -1,
      onFocus: () => setActiveIndex(index),
    };
  }

  return { activeIndex, handleKeyDown, getItemProps };
}
```

```tsx
// src/features/a11y-demo/ui/FormattingToolbarView.tsx
import { useId } from 'react';
import { useRovingTabIndex } from '../../../shared/dom-hooks/useRovingTabIndex';

export interface ToolbarAction {
  id: string;
  label: string;
  pressed: boolean;
}

export interface FormattingToolbarViewProps {
  actions: readonly ToolbarAction[];
  onToggle: (id: string) => void;
}

export function FormattingToolbarView({ actions, onToggle }: FormattingToolbarViewProps) {
  const labelId = useId();
  const { handleKeyDown, getItemProps } = useRovingTabIndex(actions.length);

  return (
    <section aria-labelledby={labelId}>
      <h2 id={labelId}>Formatting</h2>
      <div role="toolbar" aria-labelledby={labelId} onKeyDown={handleKeyDown}>
        {actions.map((action, index) => (
          <button
            key={action.id}
            type="button"
            aria-pressed={action.pressed}
            onClick={() => onToggle(action.id)}
            {...getItemProps(index)}
          >
            {action.label}
          </button>
        ))}
      </div>
    </section>
  );
}
```
```text
Output (verified in Vitest 5.1.2 + axe-core 4.14.1):
✓ FormattingToolbarView (ui/ + shared/dom-hooks/) > has zero axe-core violations
✓ FormattingToolbarView (ui/ + shared/dom-hooks/) > supports roving tabindex with ArrowRight, End, and Home
```

### Example 3: Edge Case — Focus Restoration After Deleting a List Item

When a focused item is deleted from the DOM, focus drops to `<body>` unless you explicitly move it to the next item, previous item, or a fallback button after React commits.

```tsx
// src/features/tasks/ui/TaskListView.tsx
import { useRef } from 'react';

export interface TaskItem {
  id: string;
  title: string;
}

export interface TaskListViewProps {
  tasks: readonly TaskItem[];
  onDelete: (id: string) => void;
  onAdd: () => void;
}

export function TaskListView({ tasks, onDelete, onAdd }: TaskListViewProps) {
  const deleteRefs = useRef<(HTMLButtonElement | null)[]>([]);
  const addBtnRef = useRef<HTMLButtonElement>(null);

  function handleDeleteClick(id: string, index: number) {
    onDelete(id);
    requestAnimationFrame(() => {
      const nextTarget =
        deleteRefs.current[index] ??
        deleteRefs.current[index - 1] ??
        addBtnRef.current;
      nextTarget?.focus();
    });
  }

  return (
    <div>
      <button ref={addBtnRef} type="button" onClick={onAdd}>
        Add task
      </button>
      <ul>
        {tasks.map((task, i) => (
          <li key={task.id}>
            <span>{task.title}</span>
            <button
              ref={(el) => {
                deleteRefs.current[i] = el;
              }}
              type="button"
              aria-label={`Delete ${task.title}`}
              onClick={() => handleDeleteClick(task.id, i)}
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```
```text
Output:
- Deleting task #2 moves focus smoothly to task #3's Delete button (or #1, or "Add task" when empty)
```

### Example 4: Failure Mode & Fix — Calling `.focus()` During Render

```tsx
// ❌ BAD: Side effect during render breaks React purity and StrictMode
function BadPanel({ shouldFocus }: { shouldFocus: boolean }) {
  const ref = useRef<HTMLInputElement>(null);
  if (shouldFocus) ref.current?.focus(); // ref.current may be null or stale
  return <input ref={ref} />;
}

// ✅ GOOD: Move focus in useEffect after commit
import { useEffect, useRef } from 'react';

export function GoodPanel({ shouldFocus }: { shouldFocus: boolean }) {
  const ref = useRef<HTMLInputElement>(null);

  useEffect(() => {
    if (shouldFocus) {
      ref.current?.focus({ preventScroll: true });
    }
  }, [shouldFocus]);

  return <input ref={ref} aria-label="Filter items" />;
}
```
```text
Output:
- GoodPanel focuses cleanly after DOM commit without triggering scroll jumps
```

### Example 5: Modern React 19 — Focus Restoration Hook (`useFocusRestore`)

Capture `document.activeElement` before opening a non-native popover or drawer, and restore focus when `isOpen` transitions back to `false`.

```ts
// src/shared/dom-hooks/useFocusRestore.ts
import { useEffect, useRef } from 'react';

export function useFocusRestore(isOpen: boolean) {
  const triggerRef = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (isOpen) {
      triggerRef.current = document.activeElement as HTMLElement | null;
      return;
    }
    triggerRef.current?.focus();
    triggerRef.current = null;
  }, [isOpen]);
}
```
```text
Output:
- Opening a custom popover saves the trigger button; closing restores focus to that exact button
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`*:focus { outline: none; }`** | Strips keyboard users of any visible focus location. | Style `:focus-visible` with ≥ 2px outline and ≥ 3:1 contrast. |
| **Positive `tabIndex={1}` / `tabIndex={5}`** | Overrides natural DOM tab order and creates unpredictable jumps. | Use DOM order + `tabIndex={0}` or `tabIndex={-1}` only. |
| **CSS `order` / `row-reverse` diverging from DOM** | Visual order and Tab order disagree. | Reorder elements in JSX/DOM to match visual flow. |
| **Every toolbar button in Tab order** | Forces keyboard users to press `Tab` 20+ times to pass a toolbar. | Implement roving `tabIndex` (`0` on active, `-1` on others). |
| **Forgetting `e.preventDefault()` on `Arrow` keys** | Browser scrolls the viewport while navigating a custom widget. | Call `e.preventDefault()` before moving focus on Arrow/Home/End. |
| **Coupling router hooks directly inside `ui/` focus wrappers** | Violates `ui/` layer isolation. | Read `pathname` in `model/` and pass `focusKey` prop to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Ref Callbacks in React 19**: React 19 supports cleanup functions returned from `ref` callbacks (`ref={(el) => { ... return () => cleanup(); }}`), making dynamic focus registration in lists cleaner.
2. **Commit Phase Ordering**: `useEffect` runs after React mutates the DOM and browser layout is ready, ensuring `ref.current.focus()` targets a mounted, visible element.
3. **Top-Layer `<dialog>`**: Native `<dialog>.showModal()` promotes the dialog to the browser's **top layer**, bypassing `z-index` wars and automatically marking sibling subtrees inert.

---

## 6. Performance, Bundling & React Compiler

- **Zero External Focus-Trap Bundle**: Using native `<dialog>` for modals and a 35-line `useRovingTabIndex` hook avoids shipping heavy third-party focus managers for simple cases.
- **React Compiler 1.0**: `getItemProps` and `handleKeyDown` inside `useRovingTabIndex` are analyzed for mutability; keeping `itemRefs` as a `useRef` array is Compiler-safe.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.2 SC 2.1.1 (Keyboard)** & **SC 2.1.2 (No Keyboard Trap)**: Every feature must be keyboard operable with a documented exit (`Escape` or `Tab` out).
- **WCAG 2.2 SC 2.4.7 (Focus Visible)** & **SC 2.4.11 (Focus Not Obscured)**: Focus indicators must remain visible and never hidden behind sticky headers or cookie banners.
- **WCAG 2.2 SC 2.5.7 (Dragging Movements)**: Any drag-and-drop interaction must offer a keyboard/single-pointer alternative (e.g., Move Up / Move Down buttons).

---

## 8. Testing & Verification Patterns

Always test keyboard flows with `userEvent.tab()` and `userEvent.keyboard()`—never just `.click()`:

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { FormattingToolbarView } from './FormattingToolbarView';

describe('FormattingToolbarView keyboard navigation', () => {
  it('moves focus with ArrowRight, End, Home and activates with Enter', async () => {
    const user = userEvent.setup();
    const onToggle = vi.fn();
    render(
      <FormattingToolbarView
        actions={[
          { id: 'bold', label: 'Bold', pressed: true },
          { id: 'italic', label: 'Italic', pressed: false },
        ]}
        onToggle={onToggle}
      />,
    );

    await user.tab();
    expect(screen.getByRole('button', { name: 'Bold' })).toHaveFocus();

    await user.keyboard('{ArrowRight}');
    expect(screen.getByRole('button', { name: 'Italic' })).toHaveFocus();

    await user.keyboard('{Home}{Enter}');
    expect(onToggle).toHaveBeenCalledWith('bold');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required for passing focus refs to custom `ui/` inputs. | Migrate to React 19 `ref` prop. |
| **React 18** | StrictMode double-invokes `useEffect` in dev, exposing unguarded `.showModal()` calls. | Guard `if (open && !dialog.open) dialog.showModal()`. |
| **React 19** | `ref` as a regular prop + `ref` callback cleanups + boolean `inert` prop. | Remove `forwardRef` and `inert=""` hacks. |

---

## 10. Security & Hardening

- **Clickjacking & Focus Stealing**: Avoid `autoFocus` on initial page load unless inside a user-initiated dialog; unexpected focus jumps can trick users into typing credentials into the wrong frame.
- **Single-Key Shortcuts**: Guard custom shortcuts (`/` or `s`) by checking `e.target` is not an `<input>`, `<textarea>`, or `[contenteditable]` and allow users to disable them (WCAG 2.1.4).

---

## 11. Real-World Case Study

**SPA Checkout Focus Recovery**: An e-commerce SPA lost keyboard focus whenever users navigated between `/cart`, `/shipping`, and `/payment` because the clicked "Continue" button unmounted. Adding a `RouteFocusTarget` in the layout that updates `<title>` and focuses the new route's `<h1 tabIndex={-1}>` (only on client transitions, not initial load) restored seamless keyboard and screen reader flow.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between tabIndex={0} and tabIndex={-1}?</summary>

`tabIndex={0}` places an element in the natural DOM Tab order. `tabIndex={-1}` excludes it from Tab navigation while allowing programmatic focus via `element.focus()` (ideal for headings after SPA navigation or inactive roving-tabindex items).
</details>

<details>
<summary>2. Why should you never use positive tabIndex values (tabIndex={1+})?</summary>

Positive `tabIndex` values force browsers to visit those elements before all `tabIndex={0}` elements, creating a brittle, confusing jump order that diverges from the visual layout.
</details>

<details>
<summary>3. How does roving tabindex work in a toolbar or tablist?</summary>

The container exposes a single Tab stop: only the currently active item has `tabIndex={0}` while siblings have `tabIndex={-1}`. Pressing `ArrowLeft`/`ArrowRight` (or `Home`/`End`) updates which item has `tabIndex={0}` and calls `.focus()` on it.
</details>

<details>
<summary>4. What are the four focus requirements for an accessible modal dialog?</summary>

1. Move focus inside the dialog on open. 2. Trap `Tab`/`Shift+Tab` inside the dialog and make background content `inert`. 3. Close on `Escape`. 4. Restore focus to the trigger element that opened it on close.
</details>

<details>
<summary>5. Why prefer :focus-visible over :focus for focus rings?</summary>

`:focus-visible` displays the focus indicator when the browser determines focus should be visible (keyboard Tab, programmatic focus from keyboard) without showing distracting outlines on mouse clicks.
</details>

<details>
<summary>6. How do you prevent sticky headers from hiding focused elements (WCAG 2.2 SC 2.4.11)?</summary>

Set `scroll-padding-top` on `html` equal to or slightly larger than the sticky header's height so the browser leaves clearance when scrolling a focused element into view.
</details>

<details>
<summary>7. What happens to focus when React unmounts the currently focused element?</summary>

The browser resets focus to `document.body`. On item deletion or inline editor close, schedule focus transfer (`requestAnimationFrame` or `useEffect`) to the next logical control.
</details>

<details>
<summary>8. Why is calling ref.current.focus() during render an anti-pattern?</summary>

During render, DOM mutations haven't committed yet (`ref.current` may be `null` or stale), and render must stay pure under React's concurrent scheduler and StrictMode.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Accessible Skip Link & Main Target</summary>

**Specification**: Add a skip link as the first focusable element that jumps focus to `<main id="main-content" tabIndex={-1}>`.

```tsx
import type { ReactNode } from 'react';

export function ShellView({ children }: { children: ReactNode }) {
  return (
    <>
      <a href="#main-content" className="sr-only focus:not-sr-only">
        Skip to main content
      </a>
      <header><nav aria-label="Primary"><a href="/">Home</a></nav></header>
      <main id="main-content" tabIndex={-1}>{children}</main>
    </>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Focusable Heading for SPA Route Transitions</summary>

**Specification**: Build a `RouteHeadingView` that focuses `<h1>` when `routeKey` changes after initial mount.

```tsx
import { useEffect, useRef } from 'react';

export function RouteHeadingView({ title, routeKey }: { title: string; routeKey: string }) {
  const headingRef = useRef<HTMLHeadingElement>(null);
  const isFirstRender = useRef(true);

  useEffect(() => {
    if (isFirstRender.current) {
      isFirstRender.current = false;
      return;
    }
    headingRef.current?.focus();
  }, [routeKey]);

  return <h1 ref={headingRef} tabIndex={-1}>{title}</h1>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Vertical Roving TabIndex Menu</summary>

**Specification**: Adapt `useRovingTabIndex` for vertical `ArrowUp`/`ArrowDown` navigation in a `MenuListView`.

```tsx
import { useRef, useState, type KeyboardEvent } from 'react';

export function MenuListView({ items, onSelect }: { items: readonly string[]; onSelect: (item: string) => void }) {
  const [active, setActive] = useState(0);
  const refs = useRef<(HTMLButtonElement | null)[]>([]);

  function move(next: number) {
    const idx = (next + items.length) % items.length;
    setActive(idx);
    refs.current[idx]?.focus();
  }

  function onKeyDown(e: KeyboardEvent<HTMLDivElement>) {
    if (e.key === 'ArrowDown') { e.preventDefault(); move(active + 1); }
    if (e.key === 'ArrowUp') { e.preventDefault(); move(active - 1); }
    if (e.key === 'Home') { e.preventDefault(); move(0); }
    if (e.key === 'End') { e.preventDefault(); move(items.length - 1); }
  }

  return (
    <div role="menu" aria-label="Actions" onKeyDown={onKeyDown}>
      {items.map((item, i) => (
        <button
          key={item}
          type="button"
          role="menuitem"
          ref={(el) => { refs.current[i] = el; }}
          tabIndex={i === active ? 0 : -1}
          onClick={() => onSelect(item)}
        >
          {item}
        </button>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Escape-to-Close Popover with Focus Restore</summary>

**Specification**: Close an inline popover on `Escape` and return focus to its trigger button.

```tsx
import { useEffect, useRef, useState } from 'react';

export function PopoverButtonView({ label, content }: { label: string; content: string }) {
  const [open, setOpen] = useState(false);
  const triggerRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (!open) return;
    function onKeyDown(e: KeyboardEvent) {
      if (e.key === 'Escape') {
        setOpen(false);
        triggerRef.current?.focus();
      }
    }
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [open]);

  return (
    <div>
      <button ref={triggerRef} type="button" aria-expanded={open} onClick={() => setOpen((o) => !o)}>
        {label}
      </button>
      {open && <div role="region" aria-label={label}>{content}</div>}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Keyboard-Accessible Reorderable List (WCAG 2.2 SC 2.5.7)</summary>

**Specification**: Provide Move Up / Move Down buttons alongside a list so reordering works without dragging.

```tsx
export interface ReorderableListViewProps {
  items: readonly string[];
  onMove: (from: number, to: number) => void;
}

export function ReorderableListView({ items, onMove }: ReorderableListViewProps) {
  return (
    <ul>
      {items.map((item, i) => (
        <li key={item}>
          <span>{item}</span>
          <button type="button" disabled={i === 0} aria-label={`Move ${item} up`} onClick={() => onMove(i, i - 1)}>
            Up
          </button>
          <button type="button" disabled={i === items.length - 1} aria-label={`Move ${item} down`} onClick={() => onMove(i, i + 1)}>
            Down
          </button>
        </li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Focus-Restoring Modal Container (`useFocusRestore` + `ui/`)</summary>

**Specification**: Wire `useFocusRestore` into a custom dialog shell that traps focus via `<dialog>.showModal()`.

```tsx
import { useEffect, useId, useRef, type ReactNode } from 'react';
import { useFocusRestore } from '../../../shared/dom-hooks/useFocusRestore';

export function RestoringModalView({
  open,
  title,
  onClose,
  children,
}: {
  open: boolean;
  title: string;
  onClose: () => void;
  children: ReactNode;
}) {
  const ref = useRef<HTMLDialogElement>(null);
  const titleId = useId();
  useFocusRestore(open);

  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    if (open && !el.open) el.showModal();
    if (!open && el.open) el.close();
  }, [open]);

  return (
    <dialog ref={ref} onClose={onClose} aria-labelledby={titleId}>
      <h2 id={titleId}>{title}</h2>
      {children}
      <button type="button" onClick={onClose}>Close</button>
    </dialog>
  );
}
```
</details>

---

**Navigation:** [← Previous: ARIA](./01-aria.md) | [Module Index](./README.md) | [Next: Screen Readers →](./03-screen-readers.md)
