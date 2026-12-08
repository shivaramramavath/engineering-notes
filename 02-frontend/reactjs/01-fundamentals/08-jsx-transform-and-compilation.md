# JSX Transform and Compilation

- **Topic**: `01-fundamentals`
- **React version**: React 19+ (automatic transform introduced in React 17, modernized in React 19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Uses the automatic JSX transform (`react/jsx-runtime` and `react/jsx-dev-runtime`); React Compiler 1.0 hoists static JSX subtrees and auto-memoizes dynamic `_jsx` allocations.

---

## 1. Concept Overview

**JSX (JavaScript XML)** is a syntax extension for JavaScript that lets you write declarative UI trees alongside TypeScript logic. Browsers **cannot execute JSX natively**—build tools (Vite 8/Rolldown, SWC, Babel, or TypeScript `tsgo`) transform JSX into standard JavaScript function calls before execution.

The JSX transform evolved through two eras:
1. **Classic Transform (React 16 and earlier)**: Compiled JSX to `React.createElement(type, props, ...children)`, forcing every file with JSX to include `import React from 'react'`.
2. **Modern Automatic Transform (React 17, 18, and 19)**: Compiles JSX to `_jsx` / `_jsxs` imported automatically from `react/jsx-runtime` (or `react/jsx-dev-runtime` in development), eliminating manual `React` imports.

```mermaid
flowchart LR
  UI["ui/ UserBadge.tsx (JSX)"] --> Compiler["Vite 8 / TypeScript (jsx: react-jsx)"]
  Compiler --> Runtime["_jsx / _jsxs from react/jsx-runtime"]
  Runtime --> Element["Immutable React Element ($$typeof Symbol)"]
  Domain["domain/ Pure TS (.ts)"] -. "Zero JSX / Zero react imports" .-> Bundle["Plain JS Functions"]
```

In our layered architecture:
- **`ui/`** (and thin `model/` container wrappers) are the **only** layers that contain `.tsx` JSX and emit `react/jsx-runtime` calls.
- **`domain/`**, **`api/`**, and **`state/`** remain plain `.ts` modules with zero JSX transform overhead.

---

## 2. Key Mechanics & Architecture

### Classic vs Modern JSX Compilation Matrix

| Feature | Classic Transform (`React.createElement`) | Modern Automatic Transform (`jsx / jsxs`) |
| :--- | :--- | :--- |
| **Compiler Function** | `React.createElement(type, props, ...children)` | `_jsx(type, props, key)` and `_jsxs(type, props, key)` |
| **Manual Import** | `import React from 'react'` required | **None** (compiler injects runtime import automatically) |
| **Runtime Module** | `react` | `react/jsx-runtime` (prod) or `react/jsx-dev-runtime` (dev) |
| **Static Children** | Variadic args: `createElement('div', null, c1, c2)` | Array in props: `_jsxs('div', { children: [c1, c2] })` |
| **Key Extraction** | Passed inside `props`, stripped at runtime | Passed as a dedicated 3rd argument |
| **Dev Metadata** | Runtime warnings inside `createElement` | `_jsxDEV` attaches source file/line/column metadata |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | JSX transforms at **build/compile time**; `_jsx()` executes during **Render** to produce plain element objects |
| **Batching Semantics** | Element creation is synchronous and side-effect-free; reconciliation batches resulting Fiber updates |
| **StrictMode Behavior** | `_jsxDEV` enables owner stack & key-spread warnings in development |
| **React Compiler Impact** | Compiler 1.0 hoists constant JSX elements to module scope and caches dynamic `_jsx` allocations in memo slots |

---

## 3. Real-World Code Examples

### Example 1: Component Compilation Output (`ui/`)
```tsx
// Source: ui/UserBadge.tsx
export function UserBadge({ name, role }: { name: string; role: string }) {
  return (
    <div className="badge">
      <span>{name}</span>
      <span className="role">{role}</span>
    </div>
  );
}
```
Compiled JavaScript (automatic transform):
```ts
import { jsx as _jsx, jsxs as _jsxs } from 'react/jsx-runtime';

export function UserBadge({ name, role }: { name: string; role: string }) {
  return _jsxs('div', {
    className: 'badge',
    children: [
      _jsx('span', { children: name }),
      _jsx('span', { className: 'role', children: role }),
    ],
  });
}
```
Notice `_jsx` is used for single/no children, while `_jsxs` is used when multiple static sibling children appear as a tuple.

### Example 2: Key Extraction in Dynamic Lists
```tsx
// Source JSX
const items = ['Alpha', 'Beta'];
export const list = (
  <ul>
    {items.map((item) => (
      <li key={item}>{item}</li>
    ))}
  </ul>
);
```
Compiled JavaScript:
```ts
import { jsx as _jsx } from 'react/jsx-runtime';

const items = ['Alpha', 'Beta'];
export const list = _jsx('ul', {
  children: items.map((item) => _jsx('li', { children: item }, item)),
});
```
`key` is extracted into the 3rd argument so React never has to clone `props` to strip `key` out.

### Example 3: Inspecting the Resulting React Element Object
```tsx
import { jsx as _jsx } from 'react/jsx-runtime';

const element = _jsx('button', {
  className: 'btn',
  children: 'Click Me',
});

console.log('Element Type:', typeof element);
console.log('$$typeof:', element.$$typeof.toString());
console.log('type:', element.type);
console.log('props:', element.props);
```
Output:
```text
Element Type: object
$$typeof: Symbol(react.transitional.element)
type: button
props: { className: 'btn', children: 'Click Me' }
```

### Example 4: Failure Mode & Fix — `$$typeof` XSS Protection Against Forged JSON
```ts
// Attacker injects a JSON payload shaped like a React element
const fakeElementFromJSON = JSON.parse(
  '{"type":"div","props":{"dangerouslySetInnerHTML":{"__html":"<img src=x onerror=alert(1)>"}}}',
);

// JSON.parse cannot produce Symbol values, so $$typeof is missing
console.log('Has $$typeof Symbol?', typeof fakeElementFromJSON.$$typeof === 'symbol');
```
Output:
```text
Has $$typeof Symbol? false
```
React rejects any element-like object lacking the internal `REACT_ELEMENT_TYPE` Symbol, neutralizing JSON-injection XSS attacks.

### Example 5: Fragment Compilation & Layered `domain/` Separation
```tsx
// Source JSX
export function HeaderBlock() {
  return (
    <>
      <h1>Dashboard</h1>
      <p>Live metrics</p>
    </>
  );
}
```
Compiled JavaScript:
```ts
import { Fragment as _Fragment, jsx as _jsx, jsxs as _jsxs } from 'react/jsx-runtime';

export function HeaderBlock() {
  return _jsxs(_Fragment, {
    children: [
      _jsx('h1', { children: 'Dashboard' }),
      _jsx('p', { children: 'Live metrics' }),
    ],
  });
}
```
Meanwhile, `domain/` files stay `.ts` (never `.tsx`), ensuring zero `react/jsx-runtime` imports leak into business rules.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Writing `import React from 'react'` in every JSX file | Outdated React 16 habit; triggers unused-import lint errors | Omit `import React`; use `"jsx": "react-jsx"` in `tsconfig.json` |
| Spreading `key`: `<div {...props} key={id} />` when `props` has `key` | React 19 warns/errors when `key` is spread alongside JSX `key` | Extract `key` before spreading (`const { key, ...rest } = props`) |
| Lowercase custom component: `<myCard />` | Compiler treats lowercase tags as HTML string `"myCard"` | Always PascalCase custom components (`<MyCard />`) |
| Calling `MyComponent(props)` directly as a function | Bypasses Fiber node creation, hooks state, and error boundaries | Always render via JSX (`<MyComponent {...props} />`) |
| Mutating `element.props` directly | React element objects are immutable/frozen in dev | Pass new props from parent or compose children cleanly |
| Putting `.tsx` JSX helpers inside `domain/` | Violates layer boundary: couples pure business logic to React runtime | Keep `domain/` as pure `.ts`; map view-models to JSX in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

### Why React 19 Uses `Symbol.for('react.transitional.element')`
Every object returned by `_jsx()` is tagged with `$$typeof`:
- In React 18, this was `Symbol.for('react.element')`.
- In React 19, React transitioned to `Symbol.for('react.transitional.element')` as part of internal element/ref-prop unification (moving `ref` from a special top-level field into `props.ref`).
- Because `Symbol` values cannot be represented in JSON, an untrusted JSON payload from a compromised API or database can never forge a valid React element.

---

## 6. Performance, Bundling & React Compiler

- **Smaller bundles & faster allocation**: `_jsx(type, props, key)` avoids `Object.assign`/argument-slicing overhead from `React.createElement`.
- **Static JSX hoisting**: React Compiler 1.0 lifts constant JSX (like `<span className="dot" />`) into cached slots or module constants so zero new element objects are allocated on re-renders.
- **Tree-shaking**: Keeping `domain/`, `api/`, and `state/` in `.ts` files ensures non-UI unit tests and workers never pull `react/jsx-runtime` into their module graph.

---

## 7. Accessibility (a11y) & Usability

- **Attribute casing rules in JSX**: Standard DOM attributes use camelCase (`tabIndex`, `className`, `htmlFor`, `readOnly`), whereas **`aria-*`** and **`data-*`** attributes preserve hyphenated kebab-case (`aria-label`, `aria-describedby`, `data-testid`) so assistive technologies and DOM APIs receive exact attribute names.

---

## 8. Testing & Verification Patterns

```tsx
// ui/UserBadge.test.tsx (Props-only UI test)
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { UserBadge } from './UserBadge';

describe('UserBadge', () => {
  it('renders compiled JSX markup with expected classes', () => {
    render(<UserBadge name="Alice" role="Admin" />);

    expect(screen.getByText('Alice')).toBeInTheDocument();
    expect(screen.getByText('Admin')).toHaveClass('role');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Introduced automatic JSX transform (`react/jsx-runtime`) | Set `"jsx": "react-jsx"` in `tsconfig.json`; remove unused `import React` |
| **React 18** | Automatic transform adopted as default across Vite/Babel/SWC | Same runtime contract; `key` spread warnings tightened |
| **React 19** | `$$typeof` updated to `react.transitional.element`; `ref` is now a regular prop inside `props` | Remove `forwardRef`; never spread `key` inside `{...props}` |

---

## 10. Security & Hardening

- **Never bypass JSX element creation**: Never construct raw element objects manually or use `eval()` to deserialize UI from strings.
- **Avoid `dangerouslySetInnerHTML`**: JSX escapes text children automatically by default. Only render sanitized HTML (e.g. DOMPurify in `domain/`/`shared/`) when rich HTML is explicitly required.

---

## 11. Real-World Case Study

### Migrating an Enterprise Monorepo to `react-jsx` + React 19
A 12-package enterprise monorepo had mixed `"jsx": "react"` and `"jsx": "react-jsx"` configs, causing duplicate `React` namespace imports and failing `forwardRef` cleanup.
- **Action**: Standardized every `tsconfig.json` to `"jsx": "react-jsx"`, ran `npx react-codemod update-react-imports`, and added an ESLint rule banning `.tsx` files outside `ui/` and `model/` containers.
- **Outcome**: Removed over 10,000 redundant `import React` lines, eliminated `forwardRef` wrappers in `ui/`, and enabled React Compiler 1.0 across all UI packages.

---

## 12. Interview Q&A

<details>
<summary>1. What does JSX compile to in modern React 19?</summary>
JSX compiles to calls to <code>_jsx(type, props, key)</code> or <code>_jsxs(type, props, key)</code> imported automatically from <code>react/jsx-runtime</code> (or <code>_jsxDEV</code> from <code>react/jsx-dev-runtime</code> in development), rather than <code>React.createElement</code>.
</details>

<details>
<summary>2. Why did React introduce the automatic JSX transform?</summary>
To eliminate the need for <code>import React from 'react'</code> in every JSX file, reduce bundle and object-allocation overhead by passing children inside <code>props</code>, and pass <code>key</code> as a separate 3rd parameter.
</details>

<details>
<summary>3. What is the difference between _jsx and _jsxs?</summary>
<code>_jsx</code> is emitted for elements with 0 or 1 child, while <code>_jsxs</code> is emitted when an element has static multiple children (passed as an array), signaling to the reconciler that the children array is a static tuple.
</details>

<details>
<summary>4. Why must custom React components start with an uppercase letter?</summary>
The JSX compiler treats lowercase tag names (<code>&lt;div /&gt;</code>) as HTML string types (<code>_jsx("div", ...)</code>) and uppercase names (<code>&lt;Button /&gt;</code>) as JavaScript identifier references (<code>_jsx(Button, ...)</code>).
</details>

<details>
<summary>5. What is $$typeof on a React element and how does it prevent XSS?</summary>
<code>$$typeof</code> is a Symbol (<code>Symbol.for('react.transitional.element')</code> in React 19). Because JSON cannot serialize Symbols, malicious JSON payloads from an API cannot forge valid React elements.
</details>

<details>
<summary>6. How do you configure TypeScript for the modern JSX transform?</summary>
Set <code>"jsx": "react-jsx"</code> in <code>tsconfig.json</code> <code>compilerOptions</code> (Vite handles dev vs prod runtime automatically).
</details>

<details>
<summary>7. Why is calling MyComponent(props) directly an anti-pattern?</summary>
Calling a component as a plain function executes its hooks inside the <em>parent's</em> Fiber node instead of allocating its own Fiber, breaking hook order, state isolation, memoization, and error boundaries.
</details>

<details>
<summary>8. How does JSX render booleans, null, undefined, and 0?</summary>
<code>false</code>, <code>true</code>, <code>null</code>, and <code>undefined</code> render nothing. However, the number <code>0</code> is rendered as the text <code>"0"</code>, which is why <code>{count &gt; 0 &amp;&amp; &lt;Badge /&gt;}</code> is safer than <code>{count &amp;&amp; &lt;Badge /&gt;}</code>.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Manual `_jsx` Element Construction</summary>

Construct a valid React element manually using `_jsx` from `react/jsx-runtime`.

```tsx
import { jsx as _jsx } from 'react/jsx-runtime';

export function ManualAlert() {
  return _jsx('div', {
    role: 'alert',
    className: 'alert',
    children: 'Manual JSX runtime element',
  });
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Dynamic Capitalized Tag Component</summary>

Write a component that accepts a tag name prop `as` (`'h1' | 'h2' | 'p' | 'div'`) and renders it using JSX capitalization rules.

```tsx
export function DynamicText({
  as: Tag = 'div',
  text,
}: {
  as?: 'h1' | 'h2' | 'p' | 'div';
  text: string;
}) {
  return <Tag className="dynamic-text">{text}</Tag>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Validating React Element Identity</summary>

Write a type guard `isReactElement` using `isValidElement` from `'react'`.

```tsx
import { isValidElement, type ReactElement } from 'react';

export function isReactElement(value: unknown): value is ReactElement {
  return isValidElement(value);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix the `0` Conditional Rendering Bug</summary>

Fix `{messages.length && <Badge />}` so it renders nothing when `messages.length === 0`.

```tsx
export function InboxBadge({ count }: { count: number }) {
  return (
    <div>
      <span>Inbox</span>
      {count > 0 && <span className="badge">{count}</span>}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Detect Classic vs Modern JSX Output</summary>

Write a pure `domain/` helper that inspects compiled JS code and classifies its JSX runtime.

```ts
export function detectJsxRuntime(sourceCode: string): 'modern' | 'classic' | 'none' {
  if (sourceCode.includes('react/jsx-runtime') || sourceCode.includes('_jsx(')) {
    return 'modern';
  }
  if (sourceCode.includes('React.createElement')) {
    return 'classic';
  }
  return 'none';
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Nested Tag Wrapper Without `dangerouslySetInnerHTML`</summary>

Build a pure helper that wraps `ReactNode` content in a sequence of semantic tags safely using JSX.

```tsx
import type { ReactNode } from 'react';

export function wrapInTags(
  content: ReactNode,
  tags: ReadonlyArray<'strong' | 'em' | 'span'>,
): ReactNode {
  return tags.reduceRight<ReactNode>((acc, Tag) => <Tag>{acc}</Tag>, content);
}
```
</details>

---

**Navigation:** [← Previous: Forms Basics](./07-forms-basics.md) | [Module Index](./README.md) | [Next: Component Purity and Side Effects →](./09-component-purity-and-side-effects.md)
