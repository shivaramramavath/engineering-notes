# Accessibility (a11y) — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, WCAG 2.2 AA, `@radix-ui/*`, `vitest-axe`
- **Bundle / compiler notes**: All ARIA attributes, roving tabindex, and `motion/react` `reducedMotion` checks live strictly in `ui/` and `shared/ui/`.

> WAI-ARIA authoring practices, roving tabindex keyboard navigation, ARIA live regions (`polite` vs `assertive`), modal focus trapping & restoration, accessible form validation, and WCAG 2.2 compliance.

---

## Question 1: How do you implement the "Roving TabIndex" pattern for accessible composite widgets (tabs, menus, toolbars)?

### The Accessibility Problem
If every button in a 15-item toolbar has `tabIndex={0}`, keyboard users must press <kbd>Tab</kbd> 15 times to move past the toolbar. WAI-ARIA specifies **one tab stop** for the composite widget, with <kbd>ArrowLeft</kbd>/<kbd>ArrowRight</kbd> (or Up/Down) moving focus internally.

### The Roving TabIndex Pattern (Pure `ui/` Component)
```tsx
// ui/TabList.tsx (pure ui/ — props in, events out)
import { useRef } from 'react';

export interface TabItem {
  id: string;
  label: string;
}

export interface TabListProps {
  tabs: readonly TabItem[];
  activeIndex: number;
  onChange: (index: number) => void;
}

export function TabList({ tabs, activeIndex, onChange }: TabListProps) {
  const tabRefs = useRef<Array<HTMLButtonElement | null>>([]);

  const handleKeyDown = (e: React.KeyboardEvent, index: number) => {
    let nextIndex = index;
    if (e.key === 'ArrowRight') nextIndex = (index + 1) % tabs.length;
    if (e.key === 'ArrowLeft') nextIndex = (index - 1 + tabs.length) % tabs.length;
    if (e.key === 'Home') nextIndex = 0;
    if (e.key === 'End') nextIndex = tabs.length - 1;

    if (nextIndex !== index) {
      e.preventDefault();
      onChange(nextIndex);
      tabRefs.current[nextIndex]?.focus();
    }
  };

  return (
    <div role="tablist" aria-label="Settings sections" className="flex gap-2">
      {tabs.map((tab, idx) => (
        <button
          key={tab.id}
          ref={(el) => {
            tabRefs.current[idx] = el;
          }}
          type="button"
          role="tab"
          tabIndex={activeIndex === idx ? 0 : -1}
          aria-selected={activeIndex === idx}
          onClick={() => onChange(idx)}
          onKeyDown={(e) => handleKeyDown(e, idx)}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
}
```

Notice we also call `.focus()` on the newly activated tab—simply updating `tabIndex` without moving DOM focus leaves keyboard focus stranded on the old tab!

---

## Question 2: What are ARIA live regions, and when should you use `polite` versus `assertive`?

### The Concept
Screen readers announce DOM changes outside the focused element only if wrapped in an ARIA live region:
- **`aria-live="polite"`** (or `role="status"`): Waits until the user pauses typing or current speech finishes. Use for search result counts (`"12 results found"`), saved drafts, or non-critical toasts.
- **`aria-live="assertive"`** (or `role="alert"`): Interrupts current screen reader speech immediately. Reserve strictly for critical failures (session expiration, payment declined, form submission errors).

> **Gotcha**: Mount the live region container (`<div aria-live="polite" />`) **empty on initial render**, then inject text updates into it. Mounting a brand-new element that already has `aria-live="polite"` is inconsistently announced across screen readers.

---

## Question 3: How do you manage Focus Trapping and Focus Restoration in custom Modal Dialogs?

### Three Mandatory Dialog Behaviors
1. **Initial Focus**: Move focus into the dialog (first focusable element or the dialog heading `tabIndex={-1}`) on open.
2. **Focus Trap & `inert`**: Pressing <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> cycles only within the dialog; background content should be marked `inert` (native HTML `inert` attribute) so screen readers and pointer/keyboard users cannot escape behind the backdrop.
3. **Focus Restoration**: Capture `document.activeElement` before opening and call `.focus()` on that trigger element when the dialog closes (via <kbd>Escape</kbd> or button click).

*Production Tip*: Prefer native `<dialog>` (`.showModal()`) or battle-tested headless primitives like `@radix-ui/react-dialog` / `react-aria-components` in `shared/ui/` rather than hand-rolling focus traps.

---

## Question 4: How do you make form validation errors accessible to screen readers?

### Required Attributes on `ui/` Form Fields
1. **`id` + `<label htmlFor>`**: Explicit programmatic label association.
2. **`aria-invalid={Boolean(error)}`**: Signals invalid state to assistive tech.
3. **`aria-describedby={error ? errorId : undefined}`**: Connects the input to its error message so screen readers read the error immediately upon focusing the field.
4. **Summary Banner on Submit**: Focus an error summary or announce via `role="alert"` when submission fails.

---

## Question 5: What key WCAG 2.2 criteria affect modern React UI components?

1. **2.5.8 Target Size (Minimum)**: Interactive controls (icon buttons, pagination links) must be at least **24×24 CSS pixels** (or have equivalent spacing).
2. **2.4.11 Focus Not Obscured**: Sticky headers, cookie banners, or floating chat widgets must not completely cover the currently focused element when tabbing through the page.
3. **2.3.3 Animation from Interactions**: Respect `prefers-reduced-motion` (e.g., `<MotionConfig reducedMotion="user">` in `motion/react`).

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: When is `aria-label` silently ignored by screen readers?</summary>

On generic non-landmark elements (`<div>`, `<span>`) without an interactive or landmark `role`. Always use semantic elements (`<button>`, `<nav>`, `<main>`) or an explicit valid ARIA role.

</details>

<details>
<summary>Trap 2: Why should you never disable focus outlines with `outline: none` without a replacement?</summary>

Keyboard-only users lose all visual indication of where they are on the page (WCAG 2.4.7 Focus Visible failure). Use `:focus-visible` (`focus-visible:ring-2` in Tailwind) so mouse clicks stay clean while keyboard navigation remains crisp.

</details>

---

**Navigation:** [← Previous: Testing & Debugging](./08-testing.md) | [Module Index](./README.md) | [Next: Frontend Architecture →](./10-architecture.md)
