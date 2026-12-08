# JSX

- **Topic**: `01-fundamentals`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8 compiles JSX via the automatic `react/jsx-runtime` transform (no `import React from 'react'` needed); React Compiler 1.0 optimizes static JSX subtrees at build time.

> **Prerequisites:** [`00-thinking-in-react.md`](./00-thinking-in-react.md), [`../00-setup/00-javascript-for-react.md`](../00-setup/00-javascript-for-react.md)

---

## 1. Concept Overview

**JSX (JavaScript XML)** is syntax sugar inside JavaScript/TypeScript that describes UI trees. It is neither HTML nor a string template—your build tool transforms every JSX tag into plain `jsx(...)` function calls that return lightweight React element objects.

In our layered architecture, JSX belongs strictly in `ui/` components (and thin 3-line `model/` containers). `domain/`, `api/`, and `state/` files remain pure TypeScript with zero JSX.

```text
JSX Source (<h1 className="title">Hi</h1>)
   │
   ▼  Vite 8 / TypeScript 7 (react-jsx transform)
jsx("h1", { className: "title", children: "Hi" })
   │
   ▼  Runtime
{ $$typeof: Symbol(react.transitional.element), type: "h1", props: { className: "title", children: "Hi" } }
```

---

## 2. Key Mechanics & Architecture

Because JSX compiles to JavaScript function calls, its rules follow JavaScript semantics:

1. **Single root expression**: A function can only return one value. Wrap sibling elements in a parent element or a Fragment (`<>...</>` or `<Fragment key={id}>`).
2. **Every tag must close**: Self-closing tags require `/>` (`<img />`, `<input />`).
3. **camelCase DOM properties**: JSX maps to DOM property names (`className`, `htmlFor`, `onClick`, `tabIndex`, `strokeWidth`), except `aria-*` and `data-*` which stay hyphenated.
4. **Curly braces `{}` evaluate expressions**: Use `{}` for text content or attribute values. Statements (`if`, `for`) are invalid inside `{}`.
5. **Capitalization determines element type**: Lowercase (`<button />`) compiles to a host DOM string `'button'`; uppercase (`<Button />`) compiles to a component reference `Button`.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 |
| :--- | :--- |
| **Execution Phase** | JSX expressions evaluate synchronously during the **Render Phase** to produce immutable element descriptors. |
| **Batching Semantics** | Creating JSX elements does not touch the DOM; React diffs and batches DOM writes in the Commit Phase. |
| **StrictMode Behavior** | JSX trees returned from components are re-evaluated twice in dev StrictMode to catch impure expressions. |
| **React Compiler Impact** | React Compiler 1.0 hoists or memoizes JSX elements whose prop dependencies have not changed across renders. |

---

## 3. Real-World Code Examples

### Basic: Fragments, Attributes, and Expressions

```tsx
// ui/ProfileHeaderView.tsx — pure presentational JSX
export interface ProfileHeaderViewProps {
  name: string;
  age: number;
  avatarUrl: string;
}

export function ProfileHeaderView({ name, age, avatarUrl }: ProfileHeaderViewProps) {
  return (
    <>
      <h1 className="profile-title">Hello, {name}</h1>
      <p>Next year: {age + 1}</p>
      <img src={avatarUrl} alt={`${name}'s avatar`} width={64} height={64} />
    </>
  );
}
```

### Realistic: Dynamic Inline Styles, Labels, and Explicit Prop Spreading

```tsx
// ui/AccentInputView.tsx
import type { InputHTMLAttributes } from 'react';

export interface AccentInputViewProps
  extends Omit<InputHTMLAttributes<HTMLInputElement>, 'id'> {
  id: string;
  label: string;
  accentColor: string;
}

export function AccentInputView({
  id,
  label,
  accentColor,
  ...inputProps
}: AccentInputViewProps) {
  return (
    <div className="field">
      <label htmlFor={id}>{label}</label>
      <input
        id={id}
        style={{ borderColor: accentColor, padding: 8 }}
        {...inputProps}
      />
    </div>
  );
}
```

### Edge Case: What JSX Renders vs. Skips

```tsx
export function RenderValuesDemo() {
  const zero = 0;
  const empty = '';
  const hidden = false;
  const nothing = null;

  return (
    <div>
      {/* Renders: "0" */}
      <span>{zero}</span>
      {/* Renders nothing for false, null, undefined, "" */}
      <span>{empty}{hidden}{nothing}</span>
    </div>
  );
}
```

### Failure Mode & Fix: Rendering Plain Objects

```tsx
// ❌ Failure Mode: throws "Objects are not valid as a React child"
// <p>{user}</p>

// ✅ Fix: render primitive fields or mapped JSX elements
export function UserNameView({ user }: { user: { name: string; role: string } }) {
  return (
    <p>
      {user.name} ({user.role})
    </p>
  );
}
```

### Modern React 19: Document Metadata & Fragment Refs

React 19 natively hoists `<title>`, `<meta>`, and `<link>` tags rendered inside components to `<head>` without third-party wrappers:

```tsx
// ui/PageHeadView.tsx
export function PageHeadView({ title, description }: { title: string; description: string }) {
  return (
    <>
      <title>{title}</title>
      <meta name="description" content={description} />
    </>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `class=` or `for=` in JSX** | `class` and `for` are reserved JS keywords; DOM props use `className`/`htmlFor`. | Use `className` and `htmlFor`. |
| **Using `style="color: red"`** | React expects a style object, not a CSS string. | Pass `style={{ color: 'red' }}` or use CSS classes. |
| **Placing `if`/`for` inside `{}`** | `{}` only accepts JavaScript expressions, not statements. | Use ternaries, `&&` (with booleans), or compute variables before `return`. |
| **Rendering `<card />` lowercase** | Lowercase tags compile as unknown HTML strings instead of component functions. | Always capitalize component names (`<Card />`). |
| **Blindly spreading `{...props}`** | Leaks unknown DOM attributes or business props onto HTML elements. | Destructure known props and type rest props with `Omit<...>`. |
| **Putting JSX inside `domain/`** | Couples pure business logic to React runtime and breaks non-UI unit tests. | Return plain data/strings from `domain/`; render JSX only in `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

The modern automatic JSX transform (`jsx-runtime`) passes `children` inside the `props` object and separates `key` as a third argument (`jsx(type, props, key)`). React 19 marks elements with `Symbol.for('react.transitional.element')` to prevent forged JSON objects from being rendered as elements—protecting against XSS via JSON injection.

---

## 6. Performance, Bundling & React Compiler

- **Zero runtime overhead for Fragments**: `<>...</>` compiles to `jsx(Fragment, ...)` and emits zero wrapper DOM nodes.
- **Static JSX hoisting**: React Compiler 1.0 detects JSX elements with no reactive dependencies (e.g., `<SpinnerIcon />`) and caches them across renders automatically.
- **Bundle size**: Prefer CSS classes over large inline `style={{ ... }}` objects in hot lists to reduce object allocations per render.

---

## 7. Accessibility (a11y) & Usability

- Always pair `<label htmlFor={id}>` with `<input id={id} />`; `for` silently fails to associate labels in React.
- Keep `aria-*` and `data-*` attributes hyphenated (`aria-label`, `aria-expanded`, `data-testid`).
- Provide meaningful `alt` text on `<img>` elements (or `alt=""` for purely decorative icons).

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { ProfileHeaderView } from './ui/ProfileHeaderView';

describe('ProfileHeaderView', () => {
  it('escapes HTML-like strings and renders computed age', () => {
    render(
      <ProfileHeaderView
        name="<script>alert(1)</script>"
        age={35}
        avatarUrl="/ada.png"
      />,
    );
    expect(screen.getByRole('heading')).toHaveTextContent('Hello, <script>alert(1)</script>');
    expect(screen.getByText('Next year: 36')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Introduced `react/jsx-runtime` automatic transform. | Removed requirement to `import React from 'react'` in every JSX file. |
| **React 18** | Stricter TypeScript `ReactNode` & `PropsWithChildren` types. | Explicit `children?: ReactNode` required in component prop interfaces. |
| **React 19** | Native `<title>`/`<meta>` hoisting, `react.transitional.element` symbol. | Drop `react-helmet-async` for basic SPA `<head>` metadata; JSX spread no longer passes `key` via `props`. |

---

## 10. Security & Hardening

- **Automatic text escaping**: Rendering `{userInput}` escapes `<`, `>`, `&`, and quotes, preventing reflected XSS in text nodes.
- **URL attribute hazard**: React does **not** block `javascript:` URLs in `<a href={url}>`. Always validate URL protocols (`https:` / `http:` / `/`) in `domain/` before passing `href` to `ui/` (see [`../19-production/05-security.md`](../19-production/05-security.md)).
- **`dangerouslySetInnerHTML`**: Bypasses escaping; only use with a sanitizer like DOMPurify when rendering trusted/sanitized HTML.

---

## 11. Real-World Case Study

**Fixing `javascript:` XSS & `0` Leaks in a Notification Feed:** A social feed rendered `{item.link}` directly into `<a href={item.link}>` and used `{unreadCount && <Badge />}`. A malicious profile link executed `javascript:...` on click, and zero unread items displayed `"0"` next to the bell icon. Adding a `sanitizeHref` validator in `domain/links.ts` and enforcing boolean JSX conditions (`unreadCount > 0`) in `ui/` resolved both issues cleanly.

---

## 12. Interview Q&A

<details>
<summary>1. What does JSX compile to in modern React?</summary>
It compiles via `react/jsx-runtime` into `jsx(type, props, key)` calls that return plain JavaScript element objects describing the UI.
</details>

<details>
<summary>2. Why must a component return a single root element?</summary>
Because JSX compiles to a function call (`jsx(...)`), and a JavaScript function can only return one expression. Fragments (`<>...</>`) group siblings without adding extra DOM nodes.
</details>

<details>
<summary>3. Why does React use `className` and `htmlFor` instead of `class` and `for`?</summary>
`class` and `for` are reserved JavaScript keywords, and JSX attributes map to DOM element properties (`element.className`, `label.htmlFor`).
</details>

<details>
<summary>4. What happens if you render `0`, `false`, `null`, or `{}` in JSX?</summary>
`false`, `null`, and `undefined` render nothing; `0` renders the text `"0"`; plain objects throw an "Objects are not valid as a React child" error.
</details>

<details>
<summary>5. How does React distinguish `<button />` from `<Button />`?</summary>
Lowercase names compile as string tags (`jsx("button", ...)`), representing host DOM elements; uppercase names compile as variable references (`jsx(Button, ...)`), representing React components.
</details>

<details>
<summary>6. Does JSX prevent all XSS attacks automatically?</summary>
JSX escapes text content, preventing HTML tag injection in `{text}`, but it does not sanitize `javascript:` URLs in `href`/`src` or HTML passed to `dangerouslySetInnerHTML`.
</details>

<details>
<summary>7. When do you need `<Fragment key={...}>` instead of `<>...</>`?</summary>
The shorthand `<>...</>` cannot accept any attributes. When returning grouped elements inside a `.map()`, use `<Fragment key={id}>` imported from `'react'`.
</details>

<details>
<summary>8. Why should TypeScript files with JSX use `.tsx` instead of `.ts`?</summary>
TypeScript's angle-bracket type assertion syntax conflicts with JSX tags in `.ts` files; `.tsx` enables JSX parsing and `react-jsx` type checking. See [`../04-typescript-with-react/00-typing-components-and-props.md`](../04-typescript-with-react/00-typing-components-and-props.md).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix Invalid JSX Markup</summary>
Convert `<div class="box"><label for="email">Email</label><input id="email" type="email"></div>` to valid JSX.

```tsx
export function EmailFieldView() {
  return (
    <div className="box">
      <label htmlFor="email">Email</label>
      <input id="email" type="email" />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Return Siblings Without Extra DOM Nodes</summary>
Return an `<h1>` and `<p>` from a component using a Fragment.

```tsx
export function BannerView({ title, subtitle }: { title: string; subtitle: string }) {
  return (
    <>
      <h1>{title}</h1>
      <p>{subtitle}</p>
    </>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Safe URL Helper in `domain/` + Link in `ui/`</summary>
Write a pure URL validator in `domain/` that rejects `javascript:` URLs, and render it in `ui/`.

```ts
// domain/safeUrl.ts
export function toSafeHttpUrl(raw: string): string | null {
  try {
    const parsed = new URL(raw);
    return parsed.protocol === 'https:' || parsed.protocol === 'http:' ? parsed.href : null;
  } catch {
    return null;
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Dynamic Inline Style + Accessible Label</summary>
Create a `ProgressBarView` accepting `percent` (0–100) and `color` using `role="progressbar"` and `aria-valuenow`.

```tsx
export function ProgressBarView({ percent, color }: { percent: number; color: string }) {
  return (
    <div
      role="progressbar"
      aria-valuemin={0}
      aria-valuemax={100}
      aria-valuenow={percent}
      style={{ width: `${percent}%`, backgroundColor: color, height: 8 }}
    />
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Controlled Prop Spreading with `Omit`</summary>
Build a `ButtonView` that forwards native button attributes while enforcing `variant` and preventing callers from overriding `type` accidentally unless specified.

```tsx
import type { ButtonHTMLAttributes } from 'react';

export interface ButtonViewProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant: 'primary' | 'ghost';
}

export function ButtonView({ variant, className = '', type = 'button', ...rest }: ButtonViewProps) {
  return <button type={type} className={`btn btn-${variant} ${className}`} {...rest} />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Keyed Fragment List</summary>
Render a definition list (`<dl>`) of term/description pairs without wrapping each pair in a `<div>`.

```tsx
import { Fragment } from 'react';

export function GlossaryListView({
  entries,
}: {
  entries: readonly { id: string; term: string; definition: string }[];
}) {
  return (
    <dl>
      {entries.map((entry) => (
        <Fragment key={entry.id}>
          <dt>{entry.term}</dt>
          <dd>{entry.definition}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```
</details>

---

**Navigation:** [← Previous: Thinking in React](./00-thinking-in-react.md) | [Module Index](./README.md) | [Next: Components and Props →](./02-components-and-props.md)
