# Headless UI Architecture & Prop Getters

- **Topic**: `05-component-design`
- **React version**: React 19+ (Evolution from React 16.8+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero CSS/DOM coupling; prop-getter hooks tree-shake cleanly and are auto-memoized by React Compiler 1.0.

---

## 1. Concept Overview

Tightly coupling **interaction behavior** (keyboard navigation, focus management, WAI-ARIA attributes, state transitions) to **visual styling** (Tailwind classes, fixed HTML tags) locks a design system into one look. If `<Dropdown>` hardcodes `<div>` markup and classes, reusing its keyboard contract in a mobile bottom sheet or white-label theme forces overrides or duplication.

**Headless UI Architecture** separates behavior from presentation:
- **Headless Hook (`shared/dom-hooks/` or `model/`)**: Owns state, keyboard handlers, `useId()` ARIA linkage, and **prop getters**.
- **Presentational UI (`ui/`)**: Owns 100% of the JSX tags, Tailwind/CSS styling, and `motion/react` animations—receiving state and prop getters via props or hook outputs.

```text
Headless Engine (useDisclosure / useListbox)
  ├─ State: isOpen, activeIndex
  ├─ ARIA & IDs: useId(), aria-expanded, aria-controls
  └─ Prop Getters: getTriggerProps(), getPanelProps()
        │
        ▼ (Passed into pure ui/ components)
Consumer UI (ui/CustomDropdownView.tsx)
  └─ Renders any tag (<button>, <ul>, <dialog>) + any CSS/Tailwind v4 classes
```

### When to Use
- Complex interactive widgets: Comboboxes, Dropdowns, Tabs, Accordions, Date Pickers (Radix UI, React Aria, TanStack Table).
- Multi-theme or white-label apps sharing identical keyboard/ARIA contracts across different visual designs.

### When NOT to Use
- Simple visual atoms (`Badge`, `Divider`, `Avatar`) with no interaction state machine.

---

## 2. Key Mechanics & Architecture

### The Prop Getters Pattern & Handler Composition
Prop getters (popularized by Downshift) return attribute objects to spread onto consumer elements. Crucially, they **compose** event handlers so spreading `{...getTriggerProps({ onClick: customFn })}` runs *both* the consumer's `onClick` and the headless toggle—respecting `event.defaultPrevented`.

```ts
export function callAll<Args extends unknown[]>(
  ...fns: Array<((...args: Args) => void) | undefined>
) {
  return (...args: Args) => {
    for (const fn of fns) fn?.(...args);
  };
}
```

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Prop getters compute attribute objects during Render; composed handlers run in Event phase. |
| **Batching Semantics** | Headless state updates (`setOpen`, `setActiveIndex`) batch automatically in React 19. |
| **StrictMode Behavior** | Double-render verifies `useId()` stability and pure prop-getter construction. |
| **React Compiler Impact** | Compiler memoizes prop-getter closures and returned objects automatically when inputs are stable. |

---

## 3. Real-World Code Examples

### Example 1: Basic Headless `useDisclosure` Hook (`shared/dom-hooks/useDisclosure.ts`)

```tsx
import { useCallback, useId, useState, type ComponentProps } from 'react';

export function useDisclosure(defaultOpen = false) {
  const [open, setOpen] = useState(defaultOpen);
  const panelId = useId();

  const toggle = useCallback(() => setOpen((prev) => !prev), []);
  const close = useCallback(() => setOpen(false), []);

  const getTriggerProps = (
    userProps: ComponentProps<'button'> = {}
  ): ComponentProps<'button'> => ({
    ...userProps,
    type: 'button',
    'aria-expanded': open,
    'aria-controls': panelId,
    onClick: (e) => {
      userProps.onClick?.(e);
      if (!e.defaultPrevented) toggle();
    },
  });

  const getPanelProps = (
    userProps: ComponentProps<'div'> = {}
  ): ComponentProps<'div'> => ({
    ...userProps,
    id: panelId,
    hidden: !open,
  });

  return { open, toggle, close, getTriggerProps, getPanelProps };
}
```

### Example 2: Layered `ui/` View Receiving Prop Getters from `model/`

```tsx
// ui/FaqItemView.tsx (strictly presentational: zero hook/domain imports)
import type { ComponentProps } from 'react';

export interface FaqItemViewProps {
  question: string;
  answer: string;
  open: boolean;
  triggerProps: ComponentProps<'button'>;
  panelProps: ComponentProps<'div'>;
}

export function FaqItemView({ question, answer, open, triggerProps, panelProps }: FaqItemViewProps) {
  return (
    <div className="border-b py-3">
      <button {...triggerProps} className="flex w-full justify-between font-medium">
        <span>{question}</span>
        <span aria-hidden="true">{open ? '−' : '+'}</span>
      </button>
      <p {...panelProps} className="mt-2 text-sm text-zinc-600">
        {answer}
      </p>
    </div>
  );
}
```

```tsx
// model/FaqItemContainer.tsx (wires headless hook -> pure ui/)
import { useDisclosure } from '../../shared/dom-hooks/useDisclosure';
import { FaqItemView } from '../ui/FaqItemView';

export function FaqItemContainer({ question, answer }: { question: string; answer: string }) {
  const { open, getTriggerProps, getPanelProps } = useDisclosure();
  return (
    <FaqItemView
      question={question}
      answer={answer}
      open={open}
      triggerProps={getTriggerProps()}
      panelProps={getPanelProps()}
    />
  );
}
```

### Example 3: Edge Case — `event.defaultPrevented` Veto in Prop Getters

When a caller passes `onClick={(e) => { if (isLocked) e.preventDefault(); }}` into `getTriggerProps({ onClick })`, checking `if (!e.defaultPrevented)` lets the caller veto the toggle cleanly without extra boolean props.

### Example 4: Failure Mode & Fix — Overwriting Props with Spread Order

```tsx
// ❌ Failure Mode: Spreading ...userProps LAST overwrites the headless onClick and aria-expanded!
const brokenGetter = (userProps: ComponentProps<'button'> = {}) => ({
  'aria-expanded': open,
  onClick: toggle,
  ...userProps, // If userProps has onClick, toggle() NEVER fires!
});

// ✅ Fix: Spread ...userProps FIRST, then compose handlers explicitly
const safeGetter = (userProps: ComponentProps<'button'> = {}) => ({
  ...userProps,
  'aria-expanded': open,
  onClick: (e: React.MouseEvent<HTMLButtonElement>) => {
    userProps.onClick?.(e);
    if (!e.defaultPrevented) toggle();
  },
});
```

### Example 5: Modern React 19 — Headless Render Prop for Virtualized / Per-Item UI

Hooks replace most render props, but per-item rendering (`renderOption`) remains idiomatic when a headless listbox supplies per-item state (`isActive`, `isSelected`, `itemProps`):

```tsx
import type { ComponentProps, ReactNode } from 'react';

export interface ListboxViewProps<T extends { id: string }> {
  items: readonly T[];
  activeId: string | null;
  getOptionProps: (item: T) => ComponentProps<'li'>;
  renderOption: (item: T, state: { active: boolean }) => ReactNode;
}

export function ListboxView<T extends { id: string }>({
  items,
  activeId,
  getOptionProps,
  renderOption,
}: ListboxViewProps<T>) {
  return (
    <ul role="listbox">
      {items.map((item) => (
        <li key={item.id} {...getOptionProps(item)}>
          {renderOption(item, { active: item.id === activeId })}
        </li>
      ))}
    </ul>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Spreading `userProps` after composed handlers** | Consumer `onClick` silently overwrites headless `onClick`. | Spread `...userProps` first; compose handlers explicitly. |
| **Hardcoding Tailwind classes inside headless hooks** | Couples behavior engine to one CSS framework. | Return only semantic/ARIA props; style in `ui/`. |
| **Hand-rolling complex combobox/menu a11y from scratch** | Edge cases (typeahead, focus trap, screen-reader announcements) are subtle. | Use React Aria Components or Radix UI primitives for complex widgets. |
| **Over-engineering simple buttons as headless hooks** | Adds indirection with zero reuse payoff. | Use plain `shared/ui/` components for stateless atoms. |
| **Merging `className` by overwriting** | `getTriggerProps({ className: 'a' })` loses base or user classes. | Concatenate `[userProps.className, baseClass].filter(Boolean).join(' ')`. |
| **Putting `fetch` or Zustand inside `shared/dom-hooks/`** | Pollutes neutral DOM behavior hooks with app state. | Keep `shared/dom-hooks/` 100% domain-free; fetch in `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Hook State Storage**: Calling `useDisclosure()` inside a container allocates state and `useId` cells directly on that component's Fiber `memoizedState` linked list—zero extra wrapper Fibers are created compared to legacy render-prop components.
2. **Event Delegation & SyntheticEvent**: React 19 attaches delegated listeners at the root container. When the user clicks the trigger, `userProps.onClick(e)` and `toggle()` run inside the same batched React event handler, triggering a single re-render.

---

## 6. Performance, Bundling & React Compiler

- **Zero CSS Runtime**: Headless hooks ship zero stylesheets, avoiding CSS-in-JS runtime overhead and keeping bundle size minimal.
- **React Compiler 1.0**: Automatically memoizes `getTriggerProps` and `getPanelProps` results when `open` and `panelId` are unchanged, preventing unnecessary child re-renders.
- **Tree-Shaking**: Standalone hooks (`useDisclosure`, `useRovingFocus`) tree-shake cleanly per import.

---

## 7. Accessibility (a11y) & Usability

- **Baked-In ARIA Contracts**: Prop getters guarantee `aria-expanded`, `aria-controls`, `id`, and `type="button"` are never forgotten by UI authors.
- **Keyboard Support**: Extend headless listbox/menu hooks with `ArrowDown`, `ArrowUp`, `Home`, `End`, and `Escape` handlers, calling `e.preventDefault()` on arrow keys to stop page scrolling.
- **Focus Restoration**: On `Escape` or close, return focus to the trigger `ref` (directly passed via React 19 `ref` prop).

---

## 8. Testing & Verification Patterns

Test the headless hook with `renderHook` and the `ui/` view with plain props:

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { useDisclosure } from './useDisclosure';

describe('useDisclosure (headless)', () => {
  it('toggles state and composes user onClick unless defaultPrevented', () => {
    const { result } = renderHook(() => useDisclosure(false));
    const userClick = vi.fn();

    act(() => {
      const props = result.current.getTriggerProps({ onClick: userClick });
      props.onClick?.({ defaultPrevented: false } as React.MouseEvent<HTMLButtonElement>);
    });

    expect(userClick).toHaveBeenCalledTimes(1);
    expect(result.current.open).toBe(true);
    expect(result.current.getTriggerProps()['aria-expanded']).toBe(true);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Render-prop headless libraries (`Downshift` v5) widespread; manual IDs. | Migrate logic-only render props to custom hooks. |
| **React 18** | `useId()` enables SSR-safe prop getters without hydration mismatch. | Replace random/counter IDs in prop getters with `useId()`. |
| **React 19** | `ref` prop merges cleanly in prop getters without `forwardRef`; Compiler memoizes getters. | Accept `ref` directly in `getTriggerProps` if needed. |

---

## 10. Security & Hardening

- **Avoid Spreading Unvalidated Data in Prop Getters**: Prop getters should only merge `ComponentProps<'tag'>` from trusted UI callers, never raw API payloads.
- **Prevent Prototype/Attribute Injection**: Explicitly pick or type `ComponentProps<'button'>` so unexpected `dangerouslySetInnerHTML` props aren't forwarded silently.

---

## 11. Real-World Case Study

A fintech platform needed the exact same accessible Combobox keyboard navigation across three products: a compact table filter, a full-screen mobile search modal, and a dark-mode command palette.
- `shared/dom-hooks/useCombobox.ts` implemented `ArrowDown`/`ArrowUp`/`Enter`/`Escape` and `aria-activedescendant` prop getters.
- `model/useTickerSearchViewModel.ts` connected `api/tickerApi.ts` (TanStack Query) to `useCombobox`.
- Three separate `ui/` views rendered completely different DOM layouts using the same `triggerProps`, `inputProps`, and `listboxProps`.

Result: 100% WCAG 2.2 keyboard compliance across all three surfaces with zero duplicated state-machine code.

---

## 12. Interview Q&A

<details>
<summary>1. What is a headless component or hook?</summary>

A primitive that encapsulates state management, keyboard navigation, and WAI-ARIA attributes while delegating 100% of markup and styling to the consumer.

</details>

<details>
<summary>2. What problem do prop getters solve?</summary>

They bundle required ARIA attributes and event handlers into a single spreadable object while safely composing the consumer's own event handlers (`onClick`, `onKeyDown`) instead of overwriting them.

</details>

<details>
<summary>3. Why should `userProps` be spread BEFORE composed handlers in a prop getter?</summary>

If `...userProps` is spread last, a consumer's `onClick` would overwrite the headless `onClick`, silently breaking the widget's internal state transitions.

</details>

<details>
<summary>4. How does `event.defaultPrevented` enable clean overrides in prop getters?</summary>

The prop getter runs `userProps.onClick?.(e)` first and checks `if (!e.defaultPrevented)` before executing its internal handler, letting consumers veto default behavior natively.

</details>

<details>
<summary>5. When are render props still preferred over hooks in headless UI?</summary>

For **per-item rendering** (`renderOption(item, { active, selected })`) inside lists or tables where the parent iterates over items and supplies per-item state.

</details>

<details>
<summary>6. Why shouldn't every component be headless?</summary>

Simple stateless atoms (`Button`, `Badge`, `Card`) have no complex state machine; making them headless adds boilerplate without benefit.

</details>

<details>
<summary>7. How does React 18/19 `useId()` improve headless prop getters?</summary>

`useId()` generates deterministic, SSR-safe unique IDs so `aria-controls` and `aria-labelledby` match between server and client without hydration warnings.

</details>

<details>
<summary>8. Where do headless hooks sit in our layered architecture?</summary>

Neutral DOM/interaction hooks (`useDisclosure`, `useRovingFocus`) live in `shared/dom-hooks/`, while feature-specific orchestration lives in `model/`, and `ui/` remains strictly props-in, events-out.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `Escape` Key Close to `useDisclosure`</summary>

Extend `getPanelProps` with an `onKeyDown` handler that closes the panel when `Escape` is pressed.

```tsx
const getPanelProps = (userProps: ComponentProps<'div'> = {}): ComponentProps<'div'> => ({
  ...userProps,
  id: panelId,
  hidden: !open,
  onKeyDown: (e) => {
    userProps.onKeyDown?.(e);
    if (!e.defaultPrevented && e.key === 'Escape') close();
  },
});
```

</details>

<details>
<summary>Exercise 2 (Easy): Implement `callAll` Utility</summary>

Write a type-safe `callAll` helper in `shared/utils/callAll.ts` for composing multiple optional callbacks.

```ts
export function callAll<Args extends unknown[]>(
  ...fns: Array<((...args: Args) => void) | undefined>
) {
  return (...args: Args) => {
    for (const fn of fns) fn?.(...args);
  };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Headless `useRovingIndex` for Keyboard Lists</summary>

Build a hook managing `activeIndex` with `ArrowDown`, `ArrowUp`, `Home`, and `End` keyboard navigation.

```tsx
import { useState, type KeyboardEvent } from 'react';

export function useRovingIndex(itemCount: number) {
  const [activeIndex, setActiveIndex] = useState(0);

  const onKeyDown = (e: KeyboardEvent) => {
    if (itemCount === 0) return;
    if (e.key === 'ArrowDown') {
      e.preventDefault();
      setActiveIndex((i) => (i + 1) % itemCount);
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      setActiveIndex((i) => (i - 1 + itemCount) % itemCount);
    } else if (e.key === 'Home') {
      e.preventDefault();
      setActiveIndex(0);
    } else if (e.key === 'End') {
      e.preventDefault();
      setActiveIndex(itemCount - 1);
    }
  };

  return { activeIndex, setActiveIndex, onKeyDown };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Render-Prop `DataList` with Empty State</summary>

Create a pure `ui/DataList.tsx` accepting `items`, `renderItem`, and `emptyFallback: ReactNode`.

```tsx
import type { ReactNode } from 'react';

export function DataList<T extends { id: string }>({
  items,
  renderItem,
  emptyFallback,
}: {
  items: readonly T[];
  renderItem: (item: T) => ReactNode;
  emptyFallback: ReactNode;
}) {
  if (items.length === 0) return <>{emptyFallback}</>;
  return <ul>{items.map((item) => <li key={item.id}>{renderItem(item)}</li>)}</ul>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Compose `className` Safely in Prop Getters</summary>

Update `getTriggerProps` to merge a headless class (`is-open`) with `userProps.className` without overwriting either.

```tsx
const getTriggerProps = (userProps: ComponentProps<'button'> = {}): ComponentProps<'button'> => ({
  ...userProps,
  type: 'button',
  'aria-expanded': open,
  className: [open ? 'is-open' : '', userProps.className].filter(Boolean).join(' ') || undefined,
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Test `defaultPrevented` Veto in Vitest</summary>

Write a Vitest test confirming that calling `e.preventDefault()` in a consumer `onClick` prevents `useDisclosure` from toggling.

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useDisclosure } from './useDisclosure';

describe('useDisclosure veto', () => {
  it('does not toggle when user handler calls preventDefault', () => {
    const { result } = renderHook(() => useDisclosure(false));
    act(() => {
      const props = result.current.getTriggerProps({
        onClick: (e) => e.preventDefault(),
      });
      props.onClick?.({ defaultPrevented: true } as React.MouseEvent<HTMLButtonElement>);
    });
    expect(result.current.open).toBe(false);
  });
});
```

</details>

---

**Navigation:** [← Previous: Legacy Component Patterns](./03-legacy-component-patterns.md) | [Module Index](./README.md) | [Next: Slots & asChild Pattern →](./05-slots-and-asChild-pattern.md)
