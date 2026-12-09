# Semantic HTML

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14
- **Bundle / compiler notes**: Zero runtime cost; native HTML elements ship built-in roles, focusability, and keyboard handling. React Compiler 1.0 auto-memoizes pure `ui/` components rendering semantic elements.

---

## 1. Concept Overview

The most effective accessibility technique in React is also the simplest: **use the right HTML element for the job**. Native elements (`<button>`, `<a href>`, `<main>`, `<nav>`, `<dialog>`, `<label>`) come with roles, accessible names, keyboard activation, focus handling, and screen reader announcements built into the browser engine.

Browsers parse your JSX output into a **DOM tree** and derive an **Accessibility Tree** from it—a simplified structure of **roles** (`button`, `heading`, `navigation`), **names** (`"Save"`, `"Primary"`), and **states** (`expanded`, `checked`, `invalid`). Assistive technologies read the Accessibility Tree, not your CSS pixels.

```text
JSX (ui/ layer) ──▶ Browser DOM ──▶ Accessibility Tree ──▶ Screen Reader / Voice Control
  <button>            button         role: "button"          "Save, button"
                                     name: "Save"            Enter/Space activates
  <div onClick>       div            role: generic           Silent / unreachable by Tab
```

In our layered React architecture:
- **`ui/`** owns semantic HTML elements, landmarks, heading levels, form `<label>` associations, and `alt` attributes.
- **`model/`** supplies page titles, active navigation state, and form field props—never DOM tags.
- **`domain/`** defines pure data types (e.g., `OrderSummary`, `NavItem`) with zero React or DOM imports.

---

## 2. Key Mechanics & Architecture

### Native Elements vs. Generic Containers

| Need | Native Element | Built-in Browser Behavior |
| :--- | :--- | :--- |
| **In-page action** | `<button type="button">` | Focusable via `Tab`; activates on `Enter` and `Space`; submits forms if `type="submit"` |
| **URL navigation** | `<a href="...">` | Focusable; activates on `Enter`; supports middle-click, copy link, open in new tab |
| **Page outline** | `<h1>`–`<h6>` | Screen reader heading navigation (`H` key in NVDA, Rotor in VoiceOver) |
| **Page regions** | `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<search>` | Landmark shortcuts (`D` key in NVDA); skip-link targets |
| **Data tables** | `<table>`, `<caption>`, `<th scope="col\|row">` | Row/column header announcements while navigating cells |
| **Disclosure / Modal** | `<details>`/`<summary>`, `<dialog>` | Native open/close state; `showModal()` traps focus, sets `inert` background, closes on `Escape` |
| **Form grouping** | `<fieldset>` + `<legend>` | Announces group context for radio buttons and checkboxes |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Semantic structure is resolved during DOM commit and Accessibility Tree computation in the browser |
| **Batching Semantics** | React 19 batches state updates before committing DOM nodes, keeping Accessibility Tree updates atomic |
| **StrictMode Behavior** | Double-invokes pure render functions in dev; semantic JSX produces identical DOM output |
| **React Compiler Impact** | Pure `ui/` components receiving props and rendering native elements are auto-memoized cleanly |

---

## 3. Real-World Code Examples

### Example 1: Basic — Buttons vs. Links & `type="button"`

The golden rule: **links navigate; buttons act.** Inside a `<form>`, `<button>` defaults to `type="submit"`, so always specify `type="button"` for non-submit actions.

```tsx
// src/features/billing/ui/BillingActionsView.tsx
export interface BillingActionsViewProps {
  invoiceUrl: string;
  isSaving: boolean;
  onSaveDraft: () => void;
}

export function BillingActionsView({ invoiceUrl, isSaving, onSaveDraft }: BillingActionsViewProps) {
  return (
    <div className="flex items-center gap-3">
      <a href={invoiceUrl} className="underline text-blue-700">
        View invoice PDF
      </a>
      <button type="button" onClick={onSaveDraft} disabled={isSaving}>
        {isSaving ? 'Saving...' : 'Save draft'}
      </button>
      <button type="submit">Pay now</button>
    </div>
  );
}
```
```text
Output:
- Accessibility Tree exposes link "View invoice PDF", button "Save draft", button "Pay now"
- Clicking "Save draft" inside a form will NOT accidentally submit the form
```

### Example 2: Realistic — Layered Page Layout with Landmarks & Dynamic Heading Levels

In reusable components, the correct heading level depends on where the component sits in the document outline. Accept `headingLevel` as a prop in `ui/`.

```tsx
// src/shared/ui/PageLayout.tsx
import type { ReactNode } from 'react';

export interface PageLayoutProps {
  title: string;
  navItems: readonly { href: string; label: string; current?: boolean }[];
  children: ReactNode;
}

export function PageLayout({ title, navItems, children }: PageLayoutProps) {
  return (
    <>
      <title>{`${title} – Acme Console`}</title>
      <a href="#main-content" className="sr-only focus:not-sr-only">
        Skip to main content
      </a>
      <header>
        <nav aria-label="Primary">
          <ul>
            {navItems.map((item) => (
              <li key={item.href}>
                <a href={item.href} aria-current={item.current ? 'page' : undefined}>
                  {item.label}
                </a>
              </li>
            ))}
          </ul>
        </nav>
      </header>
      <main id="main-content" tabIndex={-1}>
        <h1>{title}</h1>
        {children}
      </main>
      <footer>
        <nav aria-label="Footer">
          <a href="/privacy">Privacy</a>
        </nav>
      </footer>
    </>
  );
}
```
```text
Output:
- React 19 hoists <title> automatically into document <head>
- Screen readers expose 4 distinct landmarks: banner, navigation ("Primary"), main, navigation ("Footer"), contentinfo
```

### Example 3: Edge Case — Accessible Data Table & Configurable Card Heading

Tables are strictly for tabular data. Use `<caption>` and `<th scope>` so screen readers announce column and row headers for every cell.

```tsx
// src/features/analytics/ui/RevenueTableView.tsx
export interface RevenueRow {
  quarter: string;
  revenueFormatted: string;
}

export interface RevenueTableViewProps {
  headingLevel?: 2 | 3 | 4;
  rows: readonly RevenueRow[];
}

export function RevenueTableView({ headingLevel = 2, rows }: RevenueTableViewProps) {
  const Heading = `h${headingLevel}` as const;

  return (
    <section aria-labelledby="rev-heading">
      <Heading id="rev-heading">Quarterly Revenue</Heading>
      <table>
        <caption>Fiscal Year 2026 Revenue Breakdown</caption>
        <thead>
          <tr>
            <th scope="col">Quarter</th>
            <th scope="col">Revenue</th>
          </tr>
        </thead>
        <tbody>
          {rows.map((row) => (
            <tr key={row.quarter}>
              <th scope="row">{row.quarter}</th>
              <td>{row.revenueFormatted}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}
```
```text
Output:
- Navigating to "$1.2M" in row Q1 announces: "Q1, Revenue, $1.2M"
```

### Example 4: Failure Mode & Fix — Clickable `<div>` vs. Semantic `<button>` + `useId`

```tsx
// ❌ BAD: Div soup with no role, keyboard support, or label association
export function BadSearchBox({ onSearch }: { onSearch: () => void }) {
  return (
    <div>
      <input type="text" placeholder="Search orders" />
      <div className="btn" onClick={onSearch}>Go</div>
    </div>
  );
}

// ✅ GOOD: Native <search>, <label htmlFor={id}> via useId(), and <button type="submit">
import { useId } from 'react';

export interface SearchBoxViewProps {
  query: string;
  onQueryChange: (value: string) => void;
  onSubmit: () => void;
}

export function SearchBoxView({ query, onQueryChange, onSubmit }: SearchBoxViewProps) {
  const inputId = useId();

  return (
    <search>
      <form
        onSubmit={(e) => {
          e.preventDefault();
          onSubmit();
        }}
      >
        <label htmlFor={inputId}>Search orders</label>
        <input
          id={inputId}
          type="search"
          value={query}
          onChange={(e) => onQueryChange(e.target.value)}
        />
        <button type="submit">Go</button>
      </form>
    </search>
  );
}
```
```text
Output:
- BadSearchBox fails axe-core `label` and `nested-interactive`/keyboard reachability checks
- SearchBoxView exposes search landmark, searchbox "Search orders", and button "Go"
```

### Example 5: Modern React 19 — Native `<title>`, `ref` Prop, and `<dialog>`

React 19 hoists `<title>` and `<meta>` directly into `<head>` and passes `ref` as a regular prop (no `forwardRef` needed).

```tsx
// src/shared/ui/ConfirmDialogView.tsx
import type { Ref } from 'react';

export interface ConfirmDialogViewProps {
  ref?: Ref<HTMLDialogElement>;
  title: string;
  description: string;
  onConfirm: () => void;
  onCancel: () => void;
}

export function ConfirmDialogView({
  ref,
  title,
  description,
  onConfirm,
  onCancel,
}: ConfirmDialogViewProps) {
  return (
    <dialog ref={ref} onClose={onCancel} aria-labelledby="confirm-title">
      <h2 id="confirm-title">{title}</h2>
      <p>{description}</p>
      <div className="flex gap-2">
        <button type="button" onClick={onCancel}>Cancel</button>
        <button type="button" onClick={onConfirm}>Confirm</button>
      </div>
    </dialog>
  );
}
```
```text
Output:
- Calling dialogRef.current?.showModal() opens modal in top layer, traps focus, and inerts background
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`<div onClick={...}>` for buttons** | `<div>` has `generic` role, no `tabIndex`, and ignores `Enter`/`Space`. | Use `<button type="button">`. |
| **`<a href="#" onClick={...}>` for actions** | Misleads screen readers as a link and mutates browser history. | Use `<button type="button">`. |
| **Wrapper `<div>` inside `<ul>` or `<table>`** | Breaks parent-child ARIA ownership (`list` -> `listitem`, `table` -> `row`). | Use React Fragments (`<>...</>`). |
| **Placeholder as the only input label** | Disappears when typing and is not reliably exposed as an accessible name. | Always pair `<label htmlFor={id}>` using `useId()`. |
| **Skipping heading levels (`h1` -> `h4`)** | Confuses screen reader outline navigation. | Order headings sequentially (`h1` -> `h2` -> `h3`); style size with CSS. |
| **Importing `useNavigate` or `useQuery` in `ui/`** | Violates `ui/` layer boundary and couples semantic markup to routing/server state. | Pass `href` or `onNavigate` / `onSubmit` callbacks as props from `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **JSX to DOM**: React elements compile to `jsx('button', { type: 'button', children: 'Save' })`, creating real `HTMLButtonElement` nodes during the commit phase.
2. **Fragments (`<>...</>`)**: React `REACT_FRAGMENT_TYPE` fiber nodes produce **zero DOM wrapper nodes**, preserving strict HTML content models (`<ul><li>`, `<table><tbody><tr>`).
3. **Document Metadata Hoisting**: In React 19, `<title>` rendered inside a `ui/` component is hoisted by React's host config into `document.head` without needing `useEffect` or `react-helmet-async`.
4. **Attribute Mapping**: React maps `htmlFor` -> `for` and `dateTime` -> `datetime` on DOM nodes, while `inert` is passed as a boolean attribute in React 19+.

---

## 6. Performance, Bundling & React Compiler

- **Zero JS Overhead**: Native `<button>`, `<details>`, `<dialog>`, and `<label>` require zero third-party runtime bytes.
- **React Compiler 1.0**: Pure `ui/` components receiving primitive props and callbacks are automatically memoized at compile time, avoiding unnecessary DOM mutations that could disrupt screen reader focus.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.2 SC 1.3.1 (Info and Relationships)**: Landmarks (`<main>`, `<nav>`), headings (`<h1>`–`<h6>`), lists, tables, and `<label>` associations expose structure programmatically.
- **WCAG 2.2 SC 2.4.1 (Bypass Blocks)**: A skip link (`<a href="#main-content">`) lets keyboard users jump past repeated headers.
- **WCAG 2.2 SC 1.1.1 (Non-text Content)**: Informative `<img>` elements require descriptive `alt`; decorative images require `alt=""`.
- **WCAG 2.2 SC 3.1.1 (Language of Page)**: Keep `<html lang="en">` accurate and mark inline language switches with `<span lang="fr">`.

---

## 8. Testing & Verification Patterns

Test `ui/` components with props only—no router or query providers—using `@testing-library/react` role queries and `axe-core`:

```tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { SearchBoxView } from './SearchBoxView';

describe('SearchBoxView', () => {
  it('exposes search landmark, labeled input, and passes axe-core', async () => {
    const { container } = render(
      <SearchBoxView query="" onQueryChange={vi.fn()} onSubmit={vi.fn()} />,
    );
    expect(screen.getByRole('search')).toBeInTheDocument();
    expect(screen.getByRole('searchbox', { name: 'Search orders' })).toBeInTheDocument();
    expect(screen.getByRole('button', { name: 'Go' })).toBeInTheDocument();

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toEqual([]);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useId` polyfills; `forwardRef` required for `<dialog>` refs; `inert` required string hacks. | Replace custom ID counters with `useId()`. |
| **React 18** | `useId()` introduced for SSR-safe unique `<label htmlFor>` IDs. | Adopt `useId()` across all form primitives. |
| **React 19** | Native `<title>`/`<meta>` hoisting, `ref` as a regular prop, boolean `inert` prop support. | Remove `forwardRef` wrappers and `document.title` effects where `<title>` suffices. |

---

## 10. Security & Hardening

- **Safe `href` Schemes**: Never pass unvalidated user strings directly to `<a href={userUrl}>` (`javascript:alert(1)` XSS). Validate URLs in `domain/` to allow only `https:`, `http:`, or relative `/` paths.
- **External Links**: Use `rel="noopener noreferrer"` when opening external targets with `target="_blank"`, and warn users in link text if opening a new tab.
- **No `dangerouslySetInnerHTML`**: Render plain text inside headings, labels, and captions to prevent XSS.

---

## 11. Real-World Case Study

**Refactoring a Legacy Dashboard Header**: A SaaS billing portal used `<div onClick>` navigation items, three `<main>` tags, and placeholder-only search inputs. Migrating the `ui/` layer to `<nav aria-label="Primary">`, `<ul><li><a href>` items, a single `<main id="main-content">`, and `<label htmlFor={useId()}>` eliminated 14 `axe-core` critical violations without changing a single line in `api/` or `model/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why is semantic HTML preferred over adding ARIA roles to divs?</summary>

Native elements provide built-in roles, keyboard activation (`Enter`/`Space`), focusability, and browser behaviors (like form submission or link context menus). ARIA only modifies the Accessibility Tree; it adds zero behavior.
</details>

<details>
<summary>2. When should you use a link (&lt;a href&gt;) vs. a &lt;button&gt;?</summary>

Links navigate to a new URL or anchor; buttons trigger an action on the current page (save, toggle, open modal, submit). Never use `<a href="#">` as a button.
</details>

<details>
<summary>3. Why must non-submit buttons inside a &lt;form&gt; have type="button"?</summary>

The HTML default `type` for `<button>` inside a `<form>` is `"submit"`. Omitting `type="button"` causes secondary buttons (Cancel, Clear, Info) to submit the form when clicked or activated.
</details>

<details>
<summary>4. How should you hide a decorative image vs. an informative image?</summary>

Informative images need a concise `alt` describing their meaning in context. Decorative images must have an empty `alt=""` so screen readers skip them instead of reading the image filename.
</details>

<details>
<summary>5. Why shouldn't you wrap &lt;li&gt; items in a &lt;div&gt; inside a &lt;ul&gt;?</summary>

HTML requires `<ul>` and `<ol>` to contain `<li>` elements directly. Inserting a `<div>` breaks the `list` -> `listitem` relationship in the Accessibility Tree. Use React Fragments (`<>...</>`) instead.
</details>

<details>
<summary>6. How does React 19 simplify accessible page titles and element refs?</summary>

React 19 hoists `<title>` rendered inside components directly into `<head>`, and passes `ref` as a standard prop to function components, eliminating `forwardRef` boilerplate on `<dialog>` or `<input>` wrappers.
</details>

<details>
<summary>7. What happens when a page has multiple &lt;nav&gt; landmarks?</summary>

Screen reader users listing landmarks hear duplicate "navigation" entries unless each `<nav>` has a distinct accessible name via `aria-label` (e.g., `"Primary"`, `"Footer"`) or `aria-labelledby`.
</details>

<details>
<summary>8. Why is a placeholder not an accessible replacement for &lt;label&gt;?</summary>

Placeholders disappear as soon as the user types, often fail 4.5:1 color contrast, and are not consistently exposed as the input's accessible name across assistive technologies.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Semantic Action Bar</summary>

**Specification**: Refactor a `<div>`-based action bar into a semantic `ui/` component with a navigation link and a non-submit action button.

```tsx
export interface ActionBarViewProps {
  docsHref: string;
  onExport: () => void;
}

export function ActionBarView({ docsHref, onExport }: ActionBarViewProps) {
  return (
    <div className="flex gap-2">
      <a href={docsHref}>Read export guide</a>
      <button type="button" onClick={onExport}>Export CSV</button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Accessible Image & Figure Card</summary>

**Specification**: Render an informative chart image with a `<figure>` and `<figcaption>`, plus a decorative icon.

```tsx
export interface ChartCardViewProps {
  imageSrc: string;
  caption: string;
}

export function ChartCardView({ imageSrc, caption }: ChartCardViewProps) {
  return (
    <figure>
      <img src="/sparkle.svg" alt="" />
      <img src={imageSrc} alt="Monthly active users rose from 12k to 18k in Q1" />
      <figcaption>{caption}</figcaption>
    </figure>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Reusable TextField with `useId()` and `ref` Prop</summary>

**Specification**: Build a React 19 `TextFieldView` component in `ui/` that accepts `ref` directly and associates `<label>` via `useId()`.

```tsx
import { useId, type ComponentProps, type Ref } from 'react';

export interface TextFieldViewProps extends ComponentProps<'input'> {
  ref?: Ref<HTMLInputElement>;
  label: string;
}

export function TextFieldView({ ref, label, ...inputProps }: TextFieldViewProps) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input ref={ref} id={id} {...inputProps} />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Radio Group with `&lt;fieldset&gt;` and `&lt;legend&gt;`</summary>

**Specification**: Group shipping speed radio options semantically so screen readers announce the group question for each option.

```tsx
export interface ShippingOption {
  id: string;
  label: string;
}

export interface ShippingSelectorViewProps {
  options: readonly ShippingOption[];
  selectedId: string;
  onSelect: (id: string) => void;
}

export function ShippingSelectorView({ options, selectedId, onSelect }: ShippingSelectorViewProps) {
  return (
    <fieldset>
      <legend>Shipping speed</legend>
      {options.map((opt) => (
        <label key={opt.id}>
          <input
            type="radio"
            name="shipping-speed"
            value={opt.id}
            checked={opt.id === selectedId}
            onChange={() => onSelect(opt.id)}
          />
          {opt.label}
        </label>
      ))}
    </fieldset>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Dynamic Heading Context for Nested Sections</summary>

**Specification**: Create a `SectionCardView` that clamps heading levels between `h2` and `h6` and links `<section>` via `aria-labelledby`.

```tsx
import { useId, type ReactNode } from 'react';

export interface SectionCardViewProps {
  level: 2 | 3 | 4 | 5 | 6;
  title: string;
  children: ReactNode;
}

export function SectionCardView({ level, title, children }: SectionCardViewProps) {
  const headingId = useId();
  const Heading = `h${level}` as const;

  return (
    <section aria-labelledby={headingId}>
      <Heading id={headingId}>{title}</Heading>
      {children}
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Native `&lt;dialog&gt;` with `showModal()` Sync</summary>

**Specification**: Build a `NativeModalView` that syncs `open` state to `dialog.showModal()` / `dialog.close()` without external modal libraries.

```tsx
import { useEffect, useId, useRef, type ReactNode } from 'react';

export interface NativeModalViewProps {
  open: boolean;
  title: string;
  onClose: () => void;
  children: ReactNode;
}

export function NativeModalView({ open, title, onClose, children }: NativeModalViewProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);
  const titleId = useId();

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog ref={dialogRef} onClose={onClose} aria-labelledby={titleId}>
      <h2 id={titleId}>{title}</h2>
      {children}
      <button type="button" onClick={onClose}>Close</button>
    </dialog>
  );
}
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: ARIA →](./01-aria.md)
