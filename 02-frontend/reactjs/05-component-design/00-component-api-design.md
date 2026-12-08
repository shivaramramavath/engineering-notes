# Component API Design

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes prop objects and callbacks; `ref` is a regular prop in React 19 (no `forwardRef` wrapper overhead).

---

## 1. Concept Overview

A component's props are its public API. A well-designed API makes valid usage obvious and invalid usage a compile-time error; a poorly designed one accumulates boolean flags for every edge case until callers cannot predict which combinations work.

In a layered React architecture, reusable primitives live in `shared/ui/` or a feature's `ui/` folder. They are **strictly presentational** (props in, events out) and never import `api/`, `state/`, `model/`, or `domain/` business rules.

```text
Caller / Model Layer (model/)
  │  Passes typed props + event callbacks
  ▼
Presentational Component (ui/ or shared/ui/)
  ├─ Simple values: variant, size, disabled (props)
  ├─ Structure & content: children / slots (composition)
  └─ Native element contract: ComponentProps<'button'> + ref + className
```

### When to Abstract
- **Rule of three**: Duplicate once, abstract on the third distinct use. Two similar cards may diverge in validation, layout, or data shape.
- **Abstract shared behavior, not coincidental markup**: Two forms with identical CSS but different domain rules are separate components.
- **Candidates for `shared/ui/`**: Buttons, inputs, dialogs, tabs, badges—primitives with stable interaction contracts and many callers.

---

## 2. Key Mechanics & Architecture

### Designing from the Caller Side
Write the JSX call site before implementing the component:
1. **Few required props, safe defaults**: `type="button"` on `<button>` prevents accidental `<form>` submissions.
2. **Semantic naming**: `variant="danger"`, not `redBackground`.
3. **String-literal unions over booleans**: `size?: 'sm' | 'md' | 'lg'` eliminates invalid states like `isSmall && isLarge`.
4. **Discriminated unions for coupled props**: Enforce `{ dismissible: true; onDismiss: () => void } | { dismissible?: false }` at compile time.
5. **Emit domain-meaningful values**: Prefer `onValueChange: (value: string) => void` over raw `ChangeEvent` when callers only need the value.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Prop destructuring, default assignment, and union narrowing run during Render. |
| **Batching Semantics** | `useControllableState` state updates batch automatically in React 19 events, timeouts, and promises. |
| **StrictMode Behavior** | Double-invokes component body and state initializers; pure prop mapping must be idempotent. |
| **React Compiler Impact** | Auto-memoizes derived `className` strings and inline event callbacks passed to children. |

---

## 3. Real-World Code Examples

### Example 1: Basic Native-Forwarding `Button` (`shared/ui/Button.tsx`)

```tsx
import type { ComponentProps } from 'react';

export interface ButtonProps extends ComponentProps<'button'> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
}

export function Button({
  variant = 'primary',
  size = 'md',
  className,
  type = 'button',
  ...rest
}: ButtonProps) {
  const classes = ['btn', `btn-${variant}`, `btn-${size}`, className].filter(Boolean).join(' ');
  return <button type={type} className={classes} {...rest} />;
}
```

### Example 2: Dual-Mode `useControllableState` (`model/`) & `Toggle` (`ui/`)

Interactive widgets (`Toggle`, `Tabs`, `Dialog`) support both **uncontrolled** (`defaultPressed`) and **controlled** (`pressed` + `onPressedChange`) modes:

```tsx
// model/useControllableState.ts
import { useCallback, useState } from 'react';

export function useControllableState<T>({
  value,
  defaultValue,
  onChange,
}: {
  value?: T;
  defaultValue: T;
  onChange?: (next: T) => void;
}) {
  const [internal, setInternal] = useState<T>(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? (value as T) : internal;

  const setValue = useCallback(
    (next: T) => {
      if (!isControlled) setInternal(next);
      onChange?.(next);
    },
    [isControlled, onChange]
  );

  return [current, setValue] as const;
}
```

```tsx
// ui/Toggle.tsx (purely presentational: receives resolved state or uses local visual hook)
import type { ReactNode } from 'react';

export interface ToggleViewProps {
  pressed: boolean;
  onToggle: () => void;
  children: ReactNode;
}

export function ToggleView({ pressed, onToggle, children }: ToggleViewProps) {
  return (
    <button type="button" aria-pressed={pressed} onClick={onToggle}>
      {children}
    </button>
  );
}
```

### Example 3: Edge Case — Discriminated Union for Icon-Only Accessibility

```tsx
import type { ComponentProps, ReactNode } from 'react';

type IconButtonBase = Omit<ComponentProps<'button'>, 'children'>;

export type IconButtonProps = IconButtonBase &
  (
    | { children: ReactNode; 'aria-label'?: string }
    | { children?: undefined; 'aria-label': string }
  );

export function IconButton({ type = 'button', ...props }: IconButtonProps) {
  return <button type={type} {...props} />;
}
```

### Example 4: Failure Mode & Fix — Fat Component vs. Layered API

```tsx
// ❌ Failure Mode: Fat component mixing API fetch, store, and prop explosion
function LegacyUserAction({ userId, isDanger, isSmall, showConfirm }: any) {
  // Calls fetch(), reads Zustand, hardcodes business rules inside JSX
  return <button className={isDanger ? 'red' : 'blue'}>Delete {userId}</button>;
}

// ✅ Fix: Pure domain rule + view-model hook + presentational UI
// domain/userRules.ts
export function canDeleteUser(role: 'admin' | 'member'): boolean {
  return role === 'admin';
}

// ui/DeleteUserButton.tsx
export function DeleteUserButton({
  disabled,
  pending,
  onDelete,
}: {
  disabled: boolean;
  pending: boolean;
  onDelete: () => void;
}) {
  return (
    <Button variant="danger" size="sm" disabled={disabled || pending} onClick={onDelete}>
      {pending ? 'Deleting...' : 'Delete'}
    </Button>
  );
}
```

### Example 5: Modern React 19 — Direct `ref` Prop Without `forwardRef`

In React 19, `ref` is a standard prop included in `ComponentProps<'input'>`:

```tsx
import type { ComponentProps } from 'react';

export interface TextFieldProps extends ComponentProps<'input'> {
  label: string;
  error?: string;
}

export function TextField({ label, error, id, className, ref, ...rest }: TextFieldProps) {
  const inputId = id ?? label.toLowerCase().replace(/\s+/g, '-');
  return (
    <div className="field">
      <label htmlFor={inputId}>{label}</label>
      <input
        id={inputId}
        ref={ref}
        aria-invalid={Boolean(error)}
        className={['input', className].filter(Boolean).join(' ')}
        {...rest}
      />
      {error && <span role="alert">{error}</span>}
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Boolean prop explosion** (`isPrimary`, `isDanger`, `isSmall`) | $2^n$ states allow impossible combinations. | Use string-literal unions (`variant`, `size`). |
| **Importing `useQuery` or Zustand inside `shared/ui/`** | Violates `ui/` boundary; couples design system to app state. | Pass data and callbacks as props from `model/`. |
| **Wrapping every UI component in `forwardRef`** | Unnecessary boilerplate in React 19. | Accept `ref` directly via `ComponentProps<'tag'>`. |
| **Overriding `className` instead of merging** | `{...rest}` or hardcoded `className` clobbers caller styles. | Merge base classes + `className` and spread `...rest` last. |
| **Switching controlled ↔ uncontrolled** | Passing `undefined` then a string triggers state desync. | Keep `value` consistently defined or `undefined`; use `""`/`null` for empty. |
| **Default `<button>` without `type="button"`** | Native HTML defaults `<button>` inside `<form>` to `submit`. | Default `type = 'button'` in `Button`. |

---

## 5. React Internals: Beneath the Abstraction

When React reconciles `<Button variant="danger" ref={btnRef} />`:
1. **React 19 `ref` Handling**: Prior to React 19, `ref` was stripped from `props` during element creation (`jsx()`) and handled specially, requiring `forwardRef`. In React 19, `ref` is passed inside `pendingProps` on the Fiber node just like any other prop, simplifying Fiber reconciliation and TypeScript types.
2. **Prop Spreading & Reference Stability**: Spreading `{...rest}` creates a new props object at each call site. React's reconciler compares individual prop keys shallowly on host fibers (`button`, `input`), updating only changed DOM attributes during the commit phase.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes derived class strings and inline callbacks (`onClick={() => onDelete(id)}`), removing the need for manual `useCallback` wrappers in most UI components.
- **Tree-Shaking**: Named exports (`export function Button`) allow Vite 8 / Rolldown to drop unused variants or sibling primitives cleanly.
- **Prop Serialization**: Avoid passing huge inline config objects when simple JSX `children` suffice; JSX elements are lightweight immutable descriptors.

---

## 7. Accessibility (a11y) & Usability

- **Semantic HTML First**: Render `<button>` for actions and `<a href>` for navigation—never `<div onClick>` without keyboard/role parity.
- **Type-Enforced Labels**: Require `aria-label` when an icon button omits `children`.
- **Error Association**: Connect inputs to error messages using `aria-invalid` and `aria-describedby` or `role="alert"`.
- **WCAG 2.2 Focus Visible**: Never strip `:focus-visible` outlines in `shared/ui/` base styles.

---

## 8. Testing & Verification Patterns

Test `ui/` components with **props only** (zero providers, zero stores, zero network mocks):

```tsx
// ui/Button.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { Button } from './Button';

describe('Button (props-only)', () => {
  it('merges variant, size, and custom className', async () => {
    const user = userEvent.setup();
    const onClick = vi.fn();
    render(
      <Button variant="danger" size="sm" className="extra" onClick={onClick}>
        Delete
      </Button>
    );
    const btn = screen.getByRole('button', { name: 'Delete' });
    expect(btn).toHaveAttribute('type', 'button');
    expect(btn.className).toContain('btn-danger btn-sm extra');
    await user.click(btn);
    expect(onClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required; `defaultProps` and `propTypes` common on functions. | Legacy patterns; `forwardRef` wraps components with extra Fiber nodes. |
| **React 18** | Automatic batching across async boundaries; `useId` introduced for accessible IDs. | Replace manual ID generators with `useId` in form field APIs. |
| **React 19** | `ref` is a regular prop; `propTypes` and `defaultProps` on functions removed. | Remove `forwardRef` wrappers; use TypeScript + ES6 parameter defaults. |

---

## 10. Security & Hardening

- **Safe Prop Spreading**: Never spread untrusted JSON from an API directly into `<div {...apiData} />`—an attacker-controlled payload could inject `dangerouslySetInnerHTML` or unexpected event handlers. Pick or validate allowed props explicitly.
- **URL Props**: If a component accepts `href`, validate protocols (`https:`, `mailto:`, relative `/`) in `domain/` or `shared/utils/` to block `javascript:` XSS URIs.

---

## 11. Real-World Case Study

An e-commerce checkout team replaced a 14-boolean `<ActionButton isPrimary isOutline isLoading isFullWidth iconLeft={...} />` with a layered design:
- `domain/checkoutRules.ts` computes `canSubmitOrder(cart, paymentMethod)`.
- `model/useCheckoutViewModel.ts` coordinates TanStack Query mutation state and returns `{ canSubmit, isPending, submitOrder }`.
- `ui/CheckoutActions.tsx` renders `<Button variant="primary" size="lg" disabled={!canSubmit || isPending} onClick={submitOrder}>Place Order</Button>`.

Result: zero impossible button states, 100% props-only UI tests, and instant reuse across desktop and mobile drawers.

---

## 12. Interview Q&A

<details>
<summary>1. When should you extract a shared reusable component?</summary>

Follow the **rule of three**: duplicate once, abstract on the third distinct use. Premature abstraction couples unrelated features and causes prop bloat when callers diverge.

</details>

<details>
<summary>2. Why prefer string-literal unions over multiple boolean props?</summary>

Four booleans create $2^4 = 16$ combinations, many invalid (e.g., `isSmall` and `isLarge` both `true`). A union (`size?: 'sm' | 'md' | 'lg'`) makes invalid states unrepresentable at compile time.

</details>

<details>
<summary>3. How does React 19 change ref forwarding in component APIs?</summary>

In React 19, `ref` is passed as a regular prop and included in `ComponentProps<'button'>`. You no longer need `React.forwardRef`, which removes wrapper boilerplate and cleans up DevTools trees.

</details>

<details>
<summary>4. What is the difference between controlled and uncontrolled component APIs?</summary>

Uncontrolled components own their state internally via `defaultValue` and notify parents optionally via `onChange`. Controlled components defer state ownership to the parent via `value` + `onChange`.

</details>

<details>
<summary>5. Why should `Button` default `type="button"`?</summary>

HTML `<button>` defaults to `type="submit"` inside a `<form>`. Defaulting `type="button"` prevents accidental form submissions when buttons trigger modals, toggles, or secondary actions.

</details>

<details>
<summary>6. Why must `ui/` components avoid importing TanStack Query or Zustand?</summary>

Importing data or store hooks into `ui/` couples presentation to infrastructure, forces test suites to mount providers, and blocks reuse across contexts. Keep `ui/` strictly props-in, events-out.

</details>

<details>
<summary>7. How can TypeScript enforce accessibility in a component API?</summary>

Use discriminated unions—for example, requiring `'aria-label': string` whenever `children` is omitted on an `IconButton`, turning missing accessible names into compile errors.

</details>

<details>
<summary>8. Why is spreading raw API objects onto DOM elements dangerous?</summary>

An untrusted object spread via `{...data}` can inject `dangerouslySetInnerHTML`, `onClick`, or arbitrary attributes. Always destructure known props or sanitize inputs before rendering.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace Boolean Explosion with Variants</summary>

Refactor a `Badge` component from `isSuccess`, `isWarning`, `isError` booleans into a `variant` union with `ComponentProps<'span'>` forwarding.

```tsx
import type { ComponentProps } from 'react';

export interface BadgeProps extends ComponentProps<'span'> {
  variant?: 'neutral' | 'success' | 'warning' | 'error';
}

export function Badge({ variant = 'neutral', className, ...rest }: BadgeProps) {
  const classes = ['badge', `badge-${variant}`, className].filter(Boolean).join(' ');
  return <span className={classes} {...rest} />;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible IconButton Union</summary>

Create an `IconButton` that compiles only if `children` or `aria-label` is provided.

```tsx
import type { ComponentProps, ReactNode } from 'react';

type Props = Omit<ComponentProps<'button'>, 'children'> &
  ({ children: ReactNode; 'aria-label'?: string } | { children?: undefined; 'aria-label': string });

export function IconButton({ type = 'button', ...props }: Props) {
  return <button type={type} {...props} />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Dual-Mode `AccordionItem` Using `useControllableState`</summary>

Build an `AccordionItem` supporting both `defaultOpen` and `open` + `onOpenChange`.

```tsx
import { useId, type ReactNode } from 'react';
import { useControllableState } from '../model/useControllableState';

export function AccordionItem({
  title,
  open,
  defaultOpen = false,
  onOpenChange,
  children,
}: {
  title: string;
  open?: boolean;
  defaultOpen?: boolean;
  onOpenChange?: (open: boolean) => void;
  children: ReactNode;
}) {
  const [isOpen, setIsOpen] = useControllableState({
    value: open,
    defaultValue: defaultOpen,
    onChange: onOpenChange,
  });
  const panelId = useId();

  return (
    <div>
      <button type="button" aria-expanded={isOpen} aria-controls={panelId} onClick={() => setIsOpen(!isOpen)}>
        {title}
      </button>
      <div id={panelId} hidden={!isOpen}>
        {children}
      </div>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Refactor a Fat Component into `domain/` + `ui/`</summary>

Extract discount calculation out of a fat `PriceTag` component into `domain/pricing.ts` and a pure `ui/PriceTagView.tsx`.

```ts
// domain/pricing.ts
export function formatDiscountedPrice(cents: number, discountPct: number): string {
  const finalCents = Math.round(cents * (1 - discountPct / 100));
  return `$${(finalCents / 100).toFixed(2)}`;
}
```

```tsx
// ui/PriceTagView.tsx
export function PriceTagView({ formattedPrice, hasDiscount }: { formattedPrice: string; hasDiscount: boolean }) {
  return (
    <span className={hasDiscount ? 'text-emerald-600 font-semibold' : 'text-zinc-900'}>
      {formattedPrice}
    </span>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Safe Prop Whitelisting Wrapper</summary>

Write a `SafeAnchor` component that rejects `javascript:` URLs while forwarding `ComponentProps<'a'>`.

```tsx
import type { ComponentProps } from 'react';

function isSafeHref(href?: string): boolean {
  if (!href) return false;
  return href.startsWith('/') || href.startsWith('https://') || href.startsWith('mailto:');
}

export function SafeAnchor({ href, rel, target, ...rest }: ComponentProps<'a'>) {
  const safeHref = isSafeHref(href) ? href : '#';
  const safeRel = target === '_blank' ? rel ?? 'noopener noreferrer' : rel;
  return <a href={safeHref} target={target} rel={safeRel} {...rest} />;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Props-Only + `ref` Verification Test in Vitest</summary>

Verify with Vitest and `@testing-library/react` that `TextField` forwards its React 19 `ref` prop directly to `<input>` without `forwardRef`.

```tsx
import { createRef } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { TextField } from './TextField';

describe('TextField ref forwarding', () => {
  it('attaches ref directly to the native input element', () => {
    const ref = createRef<HTMLInputElement>();
    render(<TextField label="Email" ref={ref} />);
    expect(ref.current).toBe(screen.getByLabelText('Email'));
    expect(ref.current?.tagName).toBe('INPUT');
  });
});
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Composition Patterns →](./01-composition-patterns.md)
