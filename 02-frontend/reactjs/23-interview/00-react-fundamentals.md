# React Fundamentals — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes pure render expressions; modern `react/jsx-runtime` eliminates `React` default imports and optimizes element allocation.

> In-depth technical interview questions, reconciliation internals, security guarantees, and React 19.3 fundamentals covering JSX transformation, `$$typeof`, $O(n)$ diffing, key stability, `ref` as a prop, and pure `ui/` component boundaries.

---

## Question 1: What actually happens during JSX compilation in React 19, and how does the modern JSX transform differ from legacy `React.createElement`?

### The Core Answer
In legacy React (pre-17), JSX expressions like `<div className="box">Hello</div>` compiled to:

```js
React.createElement('div', { className: 'box' }, 'Hello');
```

This required `import React from 'react'` in every file, allocated a `props` object with `key`/`ref` mixed in, and passed children as variadic arguments.

In modern React (and React 19), JSX compiles to `jsx` / `jsxs` from `react/jsx-runtime` (or `jsxDEV` in development from `react/jsx-dev-runtime`):

```js
import { jsx as _jsx } from 'react/jsx-runtime';

_jsx('div', { className: 'box', children: 'Hello' }, 'unique-key');
```

### Critical Architectural Nuances
1. **Key Extraction Separation**: `key` is passed as the **third parameter** `_jsx(type, props, key)` instead of living inside `props`. React does not have to clone or strip `key` out of `props` at runtime.
2. **Prop Object Shape & `ref` Handling**: In React 19, `ref` is no longer stripped into a separate element property for function components—it lives on `props.ref` just like any other prop.
3. **Automatic Import Injection**: Vite 8 (Rolldown/Oxc/esbuild) and SWC inject `react/jsx-runtime` automatically, enabling tree-shaking without importing the full `React` namespace.

```text
[ JSX Syntax ] ──(Modern Transform)──▶ _jsx(Component, { id: 1, ref }, "unique-key")
                                                    │
                                                    ▼
                                         [ ReactElement Object ]
                                         {
                                           $$typeof: Symbol(react.transitional.element),
                                           type,
                                           key,
                                           props: { id: 1, ref }
                                         }
```

---

## Question 2: Why does React use `Symbol.for('react.transitional.element')` (or `Symbol.for('react.element')`) in `$$typeof`?

### The Core Answer
The `$$typeof` property is a **security boundary** protecting React applications against **Cross-Site Scripting (XSS)** via arbitrary JSON injection.

### Attack Vector Explained
Suppose an API returns user-controlled JSON and a buggy component renders an untrusted object directly as a child:

```json
{
  "title": {
    "type": "div",
    "props": {
      "dangerouslySetInnerHTML": {
        "__html": "<img src=x onerror=stealCookies() />"
      }
    }
  }
}
```

If React only checked `typeof obj === 'object' && 'type' in obj && 'props' in obj`, an attacker could inject a fake React element through a database or REST/GraphQL payload.

### The Defense
JSON cannot represent JavaScript `Symbol` primitives (`JSON.stringify` drops symbols; `JSON.parse` cannot construct them). React validates:

```ts
const REACT_ELEMENT_TYPE = Symbol.for('react.transitional.element');

if (element.$$typeof !== REACT_ELEMENT_TYPE) {
  throw new Error('Objects are not valid as a React child');
}
```

Because `Symbol.for(...)` cannot be forged over JSON, arbitrary server payloads are rejected before reaching the DOM. (Note: if a browser lacks `Symbol` support, older React versions fell back to `0xeac7`, though all modern React 19 targets support `Symbol` natively.)

---

## Question 3: How does React's Reconciliation Algorithm (Diffing) achieve $O(n)$ complexity instead of $O(n^3)$?

### The Core Answer
The general minimum tree-edit distance problem between two arbitrary trees is $O(n^3)$ (for 1,000 nodes, $\approx 10^9$ operations—catastrophic for a 16.6ms frame budget). React achieves linear $O(n)$ diffing via **two heuristic assumptions**:

1. **Different Element Types Produce Different Trees**:
   If a root element changes from `<div>` to `<span>` (or `<UserCard>` to `<AdminCard>`), React does not diff attributes or children. It unmounts the old Fiber subtree (running all cleanup effects and resetting DOM state) and mounts the new subtree from scratch.
2. **Keys Identify Stable Identity Across Siblings**:
   In lists, `key` props give React a stable identity map across renders. React detects insertions, deletions, and reorders in a single linear pass using a `Map<Key, Fiber>` during the second pass of `reconcileChildrenArray`.

### Senior Follow-Up: What happens when a component is defined *inside* another component?
Defining `function Child() { ... }` inside `Parent` creates a **new function reference on every render**. React sees `prevType !== nextType`, unmounts `Child` completely, destroys its DOM nodes/focus/state, and remounts it on every parent render. Always define components at module scope.

---

## Question 4: What are the failure modes of using array indices as `key` props?

### Failure Scenarios
1. **Uncontrolled Input & State Corruption**:
   If `['Apple', 'Banana', 'Cherry']` renders rows with uncontrolled `<input />` or local `useState`, and `'Apple'` is removed from index `0`:
   - `'Banana'` moves to index `0`, `'Cherry'` moves to index `1`.
   - React matches old Fiber `key="0"` (`'Apple'`) with new element `key="0"` (`'Banana'`).
   - `'Banana'` inherits `'Apple'`'s typed text, checkbox state, or animation state.
2. **Exit Animation Breakage (`AnimatePresence`)**:
   Removing item `0` shifts indices down, so Motion's `AnimatePresence` thinks the *last* index was removed and animates the wrong row out.
3. **O(N) Patch Cascade on Prepend**:
   Prepending an item shifts every index (`0 -> 1`, `1 -> 2`), forcing React to re-render and patch every sibling instead of performing a single DOM `insertBefore`.

> **Rule of Thumb**: Index keys are *only* safe when the list is strictly static, never reordered, never filtered, and items have no internal state. Otherwise, use a stable domain ID (`item.id`).

---

## Question 5: How does React 19 eliminate `forwardRef` and `defaultProps`?

### `ref` as a Regular Prop
In React 18 and earlier, `ref` was a special reserved attribute stripped from `props`, requiring `forwardRef`:

```tsx
// Legacy React 18
const Input = React.forwardRef<HTMLInputElement, InputProps>((props, ref) => {
  return <input ref={ref} {...props} />;
});
```

In React 19, `ref` is passed directly in `props` on function components:

```tsx
// Modern React 19 (ui/TextInput.tsx — pure presentational component)
import type { ComponentProps } from 'react';

export interface TextInputProps extends ComponentProps<'input'> {
  label: string;
  errorMessage?: string;
}

export function TextInput({
  label,
  errorMessage,
  ref,
  id,
  ...inputProps
}: TextInputProps) {
  return (
    <div className="flex flex-col gap-1">
      <label htmlFor={id} className="text-sm font-medium">
        {label}
      </label>
      <input
        id={id}
        ref={ref}
        aria-invalid={Boolean(errorMessage)}
        {...inputProps}
      />
      {errorMessage ? (
        <p role="alert" className="text-xs text-red-600">
          {errorMessage}
        </p>
      ) : null}
    </div>
  );
}
```

### Removal of `defaultProps` on Function Components
React 19 removed `defaultProps` support for function components. Use ES6 default parameter destructuring instead, which is statically analyzable by TypeScript 7 and React Compiler 1.0:

```tsx
export function Badge({
  variant = 'neutral',
  children,
}: {
  variant?: 'neutral' | 'success' | 'danger';
  children: React.ReactNode;
}) {
  return <span data-variant={variant}>{children}</span>;
}
```

---

## Question 6: What are Fragment Refs and `<Context value={...}>` in React 19.3?

### `<Context value={...}>` Shorthand
React 19 allows rendering `<ThemeContext value={theme}>` directly instead of `<ThemeContext.Provider value={theme}>`. The `.Provider` property is legacy and slated for future deprecation.

### Fragment Refs (React 19.3)
Historically, `<Fragment>` (`<>...</>`) could not accept a `ref`, forcing developers to wrap sibling elements in an extra `<div>` just to measure bounding boxes, observe intersection, or manage focus. React 19.3 introduces **Fragment Refs**, allowing a `ref` on `<Fragment>` to expose a `FragmentInstance` handle for DOM operations (focus, scrollIntoView, `getClientRects`, `observeUsing`) across all child host nodes without polluting the DOM with wrapper elements.

---

## Question 7: Why must `ui/` components be pure functions of props, and how does React Compiler 1.0 depend on this?

### The Architectural & Compiler Contract
In our layered architecture (`ui/` → `shared/` only; `model/` → `state/`, `api/`, `domain/`):
- **Pure `ui/` components** take props in and emit callbacks out. They never import `useQuery`, Zustand stores, `react-hook-form`, or router hooks.
- **React Compiler 1.0** assumes components obey the **Rules of React**:
  1. Render functions are **idempotent** (same props/state/context produce the same JSX).
  2. Props and state are **immutable**—mutating an array or object prop during render breaks the compiler's reactive scope cache (`_c()`), causing stale UI.
  3. Side effects belong in event handlers or `useEffect`, never during render.

```tsx
// ✅ Pure ui/ component: Compiler 1.0 auto-memoizes JSX & handlers, zero layer leaks
export interface PriceTagProps {
  formattedTotal: string;
  onApplyDiscount: () => void;
}

export function PriceTag({ formattedTotal, onApplyDiscount }: PriceTagProps) {
  return (
    <div className="flex items-center gap-3">
      <span className="font-semibold">{formattedTotal}</span>
      <button type="button" onClick={onApplyDiscount}>
        Apply discount
      </button>
    </div>
  );
}
```

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Does returning `false` or `undefined` from a component render nothing, and what about `0`?</summary>

`false`, `null`, `undefined`, and `true` render nothing in JSX. However, the number `0` (and `NaN`) **renders as the text `"0"`** in the DOM! Always write `{items.length > 0 ? <List /> : null}` rather than `{items.length && <List />}`.

</details>

<details>
<summary>Trap 2: In React 19, do ref cleanup functions work the same way as `useEffect` cleanups?</summary>

Yes! React 19 added **cleanup functions for `ref` callbacks**. Returning a cleanup function `return () => observer.disconnect()` from a `ref={(node) => { ... }}` callback runs when the element unmounts or the ref changes, replacing the old `if (node === null)` null-check pattern.

</details>

---

**Navigation:** [← Module Index](./README.md) | [Module Index](./README.md) | [Next: Hooks & Closures →](./01-hooks.md)
