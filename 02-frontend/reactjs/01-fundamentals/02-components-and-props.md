# Components and Props

- **Topic**: `01-fundamentals`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19 passes `ref` as a regular prop (eliminating `forwardRef` wrapper overhead); React Compiler 1.0 auto-memoizes components and prop callbacks when render purity rules are followed.

> **Prerequisites:** [`01-jsx.md`](./01-jsx.md)

---

## 1. Concept Overview

A **component** is a capitalized JavaScript function that accepts a single `props` object and returns JSX (or `null`). **Props** are read-only inputs passed from parent to child, establishing React's **one-way data flow**.

In our layered architecture, **presentational components (`ui/`)** receive plain props and emit callback events (`onSave`, `onSelect`), while **view-models (`model/`)** own state, refs, and business orchestration:

```mermaid
flowchart TB
  M["model/useProfileViewModel.ts (owns state, refs, handlers)"] -- "plain props + ref + callbacks" --> U["ui/ProfileCardView.tsx (pure presentational)"]
  U -- "onEdit(id) event" --> M
```

---

## 2. Key Mechanics & Architecture

1. **Top-level definitions only**: Always define components at module top level—never nested inside another component, or every parent render creates a brand-new function identity and destroys child state.
2. **Destructured props with ES6 defaults**: Use parameter destructuring (`{ excited = false }`) instead of legacy `defaultProps`.
3. **Props are immutable**: Never mutate `props` or nested objects passed through `props`.
4. **React 19 `ref` as a regular prop**: Function components accept `ref` directly in their props object (`{ label, ref }`). `forwardRef` is legacy in React 19.
5. **Legacy APIs to avoid**:
   - `forwardRef(...)` → **Legacy** in React 19 (pass `ref` as a normal prop).
   - `Component.propTypes` → **Removed/Ignored** in React 19 (use TypeScript interfaces).
   - `Component.defaultProps` on function components → **Removed** in React 19 (use ES6 default parameter values).

### Technical Characteristics Table

| Characteristic | Behavior in React 19 |
| :--- | :--- |
| **Execution Phase** | Components execute during the **Render Phase** as pure functions of `(props, state)`. |
| **Batching Semantics** | Parent prop updates and child re-renders caused by callback props batch into a single commit. |
| **StrictMode Behavior** | Double-invokes component bodies in dev to catch prop mutations or external variable writes. |
| **React Compiler Impact** | Pure components with immutable props are auto-memoized by React Compiler 1.0 without `React.memo`. |

---

## 3. Real-World Code Examples

### Basic: Props, Destructuring Defaults, and Event Callbacks

```tsx
// ui/GreetingView.tsx — pure UI, ES6 default instead of legacy defaultProps
export interface GreetingViewProps {
  name: string;
  excited?: boolean;
  onAcknowledge: () => void;
}

export function GreetingView({
  name,
  excited = false,
  onAcknowledge,
}: GreetingViewProps) {
  return (
    <section>
      <h1>
        Hello, {name}
        {excited ? '!' : '.'}
      </h1>
      <button type="button" onClick={onAcknowledge}>
        Got it
      </button>
    </section>
  );
}
```

### Modern React 19: `ref` as a Regular Prop (No `forwardRef`)

```tsx
// ui/TextInputView.tsx — React 19 accepts `ref` directly in props
import type { Ref } from 'react';

export interface TextInputViewProps {
  id: string;
  label: string;
  value: string;
  onChange: (next: string) => void;
  ref?: Ref<HTMLInputElement>;
}

export function TextInputView({
  id,
  label,
  value,
  onChange,
  ref,
}: TextInputViewProps) {
  return (
    <div className="field">
      <label htmlFor={id}>{label}</label>
      <input
        ref={ref}
        id={id}
        type="text"
        value={value}
        onChange={(e) => onChange(e.target.value)}
      />
    </div>
  );
}
```

### Realistic Layered Example: View-Model Passing `ref` and Props to `ui/`

```ts
// model/useSearchBoxViewModel.ts
import { useRef, useState } from 'react';

export function useSearchBoxViewModel() {
  const [query, setQuery] = useState('');
  const inputRef = useRef<HTMLInputElement>(null);

  function clearAndFocus() {
    setQuery('');
    inputRef.current?.focus();
  }

  return {
    state: { query },
    refs: { inputRef },
    actions: { setQuery, clearAndFocus },
  };
}
```

```tsx
// model/SearchBoxContainer.tsx — thin container
import { useSearchBoxViewModel } from './useSearchBoxViewModel';
import { TextInputView } from '../ui/TextInputView';

export function SearchBoxContainer() {
  const { state, refs, actions } = useSearchBoxViewModel();
  return (
    <div>
      <TextInputView
        id="search"
        label="Search"
        value={state.query}
        onChange={actions.setQuery}
        ref={refs.inputRef}
      />
      <button type="button" onClick={actions.clearAndFocus}>
        Clear &amp; Focus
      </button>
    </div>
  );
}
```

### Edge Case & Failure Mode: Nested Component Definition

```tsx
// ❌ Failure Mode: Defining Child inside Parent resets Child's state on every Parent render
function BadParent({ title }: { title: string }) {
  function NestedChild() {
    return <input defaultValue="typed text" />; // remounted on every BadParent render!
  }
  return (
    <div>
      <h2>{title}</h2>
      <NestedChild />
    </div>
  );
}

// ✅ Fix: Define components at module top level
function StableChild() {
  return <input defaultValue="typed text" />;
}

export function GoodParent({ title }: { title: string }) {
  return (
    <div>
      <h2>{title}</h2>
      <StableChild />
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `forwardRef` in new React 19 code** | Unnecessary wrapper; `ref` is now a standard prop. | Accept `ref?: Ref<HTMLElement>` directly in props. |
| **Using `propTypes` or `defaultProps`** | Removed in React 19 function components; silent no-ops. | Use TypeScript interfaces + ES6 destructuring defaults. |
| **Defining components inside components** | Creates a new function reference each render, unmounting children. | Declare all components at module top level. |
| **Mutating prop objects (`user.name = 'x'`)** | Violates one-way data flow and breaks memoization/StrictMode. | Pass callbacks (`onRename`) up to the state owner. |
| **Calling `<Greeting />` as `Greeting()`** | Bypasses React Fiber tracking; hooks inside `Greeting` belong to the caller. | Always render with JSX (`<Greeting />`). |
| **Passing `store` or `queryClient` in `ui/`** | Couples `ui/` components to infrastructure layers. | Pass plain data props and callbacks from `model/`. |

---

## 5. React Internals: Beneath the Abstraction

When React renders `<TextInputView id="q" ref={inputRef} />`, it creates a Fiber node with `fiber.type = TextInputView` and `fiber.pendingProps = { id: "q", ref: inputRef }`. In React 19, `ref` is no longer stripped off `props` by `jsx-runtime`—it stays in `props` just like `id` or `label`, and host elements (`<input ref={ref} />`) attach the DOM node during the Commit Phase.

---

## 6. Performance, Bundling & React Compiler

- **Compiler auto-memoization**: React Compiler 1.0 tracks prop reads and automatically skips re-rendering child JSX when props have not changed.
- **No `forwardRef` wrapper cost**: Removing `forwardRef` shrinks bundle size slightly and eliminates an extra Fiber wrapper node in React DevTools.
- **Callback props**: Inline arrow functions (`onClick={() => onSelect(item.id)}`) are safe when React Compiler 1.0 is active; otherwise, stabilize hot-list callbacks in `model/`.

---

## 7. Accessibility (a11y) & Usability

- Pass explicit `aria-label` or `id`/`label` props to reusable `ui/` form controls so every instance is accessible.
- Use `ref` props in `model/` only for imperative accessibility needs like focus management after clearing or opening a dialog.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { TextInputView } from './ui/TextInputView';

describe('TextInputView', () => {
  it('supports React 19 ref prop and emits onChange', async () => {
    const user = userEvent.setup();
    const ref = { current: null as HTMLInputElement | null };
    const onChange = vi.fn();

    render(
      <TextInputView id="q" label="Search" value="" onChange={onChange} ref={ref} />,
    );

    expect(ref.current).toBeInstanceOf(HTMLInputElement);
    await user.type(screen.getByLabelText('Search'), 'r');
    expect(onChange).toHaveBeenCalledWith('r');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef`, `propTypes`, and `defaultProps` widely used. | No breaking changes to props. |
| **React 18** | `defaultProps` on function components warned in dev; `PropsWithChildren` tightened. | Migrate defaults to ES6 parameter destructuring. |
| **React 19** | `ref` is a normal prop; `forwardRef` deprecated; `propTypes` & `defaultProps` removed. | Run official `react-19` codemod to unwrap `forwardRef` and convert `defaultProps`. |

---

## 10. Security & Hardening

- **Read-only props**: Treating props as immutable prevents accidental cross-component data corruption.
- **Safe prop interfaces**: Avoid `Record<string, unknown>` catch-all props on `ui/` primitives; explicit TypeScript interfaces prevent unintended attributes (like `dangerouslySetInnerHTML`) from slipping through spreads.

---

## 11. Real-World Case Study

**Migrating a 40-Component Design System to React 19:** A shared UI kit had 40 inputs wrapped in `forwardRef` with `defaultProps` and `PropTypes`. Upgrading to React 19 broke `defaultProps` fallbacks and cluttered DevTools with `ForwardRef(...)` wrappers. Replacing `forwardRef` with `ref?: Ref<...>` props, `defaultProps` with ES6 defaults, and `PropTypes` with strict TypeScript interfaces simplified every component by 10–15 lines and improved type inference across `model/` containers.

---

## 12. Interview Q&A

<details>
<summary>1. How did `ref` handling change in React 19?</summary>
In React 19, `ref` is passed as a regular prop to function components (`function Input({ ref })`), making `forwardRef` unnecessary for new code.
</details>

<details>
<summary>2. What happened to `propTypes` and `defaultProps` in React 19?</summary>
Both `propTypes` and `defaultProps` on function components were removed in React 19. Use TypeScript interfaces for static type checking and ES6 default parameter values for defaults.
</details>

<details>
<summary>3. Why should you never define a component inside another component?</summary>
Each render of the outer component creates a new function reference for the inner component. React sees a different component type, unmounts the previous instance, and destroys all its state and DOM nodes.
</details>

<details>
<summary>4. What is the difference between props and state?</summary>
Props are read-only inputs owned and passed by a parent; state is mutable data owned and updated by the component itself (or its `model/` hook). See [`../02-state-and-rendering/00-state-and-snapshots.md`](../02-state-and-rendering/00-state-and-snapshots.md).
</details>

<details>
<summary>5. Why is calling a component as `MyComponent()` an anti-pattern?</summary>
Calling it directly executes its body inside the parent's Fiber rather than giving it its own Fiber node, which breaks hook ordering when conditionally called and hides it from React DevTools.
</details>

<details>
<summary>6. What does "components must be pure during render" mean?</summary>
Given the same props and state, a component must return the same JSX without mutating external variables, props, or triggering side effects like `fetch` during render.
</details>

<details>
<summary>7. How do child components send data back up to parents?</summary>
Through inverse data flow: the parent passes a callback prop (e.g., `onSelect(id)`), and the child invokes it inside an event handler.
</details>

<details>
<summary>8. How do you type props in TypeScript for React 19?</summary>
Define an explicit `interface ComponentProps` (or `type`), destructure with ES6 defaults, and include `ref?: Ref<HTMLElement>` if DOM access is needed. See [`../04-typescript-with-react/00-typing-components-and-props.md`](../04-typescript-with-react/00-typing-components-and-props.md).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace Legacy `defaultProps`</summary>
Convert a component using `Badge.defaultProps = { tone: 'neutral' }` to React 19 ES6 defaults.

```tsx
export function BadgeView({
  label,
  tone = 'neutral',
}: {
  label: string;
  tone?: 'neutral' | 'success';
}) {
  return <span className={`badge-${tone}`}>{label}</span>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Pass Non-String Props</summary>
Render a `UserCardView` passing a number `score`, boolean `verified`, and `onSelect` callback.

```tsx
export function UserCardView({
  name,
  score,
  verified,
  onSelect,
}: {
  name: string;
  score: number;
  verified: boolean;
  onSelect: () => void;
}) {
  return (
    <button type="button" onClick={onSelect}>
      {name} ({score}) {verified ? '✓' : ''}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Refactor `forwardRef` to React 19 `ref` Prop</summary>
Remove `forwardRef` from a custom `<SelectView>` component.

```tsx
import type { Ref } from 'react';

export function SelectView({
  options,
  value,
  onChange,
  ref,
}: {
  options: readonly string[];
  value: string;
  onChange: (next: string) => void;
  ref?: Ref<HTMLSelectElement>;
}) {
  return (
    <select ref={ref} value={value} onChange={(e) => onChange(e.target.value)}>
      {options.map((opt) => (
        <option key={opt} value={opt}>
          {opt}
        </option>
      ))}
    </select>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix Impure Render Counter</summary>
Eliminate a module-level `let count = 0` mutation inside a component by accepting `index` as a prop.

```tsx
export function GuestRowView({ guestNumber, name }: { guestNumber: number; name: string }) {
  return (
    <li>
      Guest #{guestNumber}: {name}
    </li>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Extract Nested Component to Top Level</summary>
Fix a form where `<FieldError />` is defined inside `<SignupForm />` and loses animation/focus state on keystrokes.

```tsx
function FieldErrorView({ message }: { message: string | null }) {
  return message ? <p role="alert">{message}</p> : null;
}

export function SignupFormView({
  email,
  error,
  onEmailChange,
}: {
  email: string;
  error: string | null;
  onEmailChange: (next: string) => void;
}) {
  return (
    <div>
      <input value={email} onChange={(e) => onEmailChange(e.target.value)} />
      <FieldErrorView message={error} />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Build a View-Model + Pure UI Focus Flow</summary>
Create `useFocusActionViewModel` in `model/` that focuses a `TextInputView` via React 19 `ref` prop when `focus()` is called.

```ts
import { useRef } from 'react';

export function useFocusActionViewModel() {
  const inputRef = useRef<HTMLInputElement>(null);
  return {
    inputRef,
    focusInput: () => inputRef.current?.focus(),
  };
}
```
</details>

---

**Navigation:** [← Previous: JSX](./01-jsx.md) | [Module Index](./README.md) | [Next: Children and Composition →](./03-children-and-composition.md)
