# Children and Composition

- **Topic**: `01-fundamentals`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Passing JSX elements through `children` and named slot props allows React Compiler 1.0 to skip re-rendering unchanged slot subtrees even when the wrapper re-renders.

> **Prerequisites:** [`02-components-and-props.md`](./02-components-and-props.md)

---

## 1. Concept Overview

**Composition** is React's primary mechanism for reusing UI structure and behavior. Instead of class inheritance or giant configuration objects, you build general **frame** components that accept arbitrary content via the special `children` prop or **named slot props** (`header`, `sidebar`, `footer`).

In our layered architecture, composition lets `ui/` layout shells stay completely unaware of `domain/` or `model/` data:

```text
App / Container (model/)
 ├── <PageLayoutView
 │      sidebar={<FilterSidebarContainer />}   <-- pre-built element slot
 │      footer={<PaginationContainer />}
 │   >
 │      <ProductTableContainer />              <-- children slot
 │   </PageLayoutView>
```

---

## 2. Key Mechanics & Architecture

1. **`children` prop**: Everything placed between `<Card>...</Card>` opening and closing tags is passed as `props.children` (typed as `ReactNode` in TypeScript).
2. **Named slots**: Because JSX elements are plain JavaScript values, you can pass multiple distinct regions as props (`left`, `right`, `actions`).
3. **Specialization**: Create specific variants (`ConfirmDialogView`) by rendering a general component (`DialogView`) with fixed props rather than subclassing.
4. **Prop-drilling elimination**: Passing pre-built elements into slots lets intermediate layout components forward UI without knowing about underlying props or state.
5. **Avoid `React.Children` & `cloneElement`**: Legacy `React.Children` and `cloneElement` create fragile implicit coupling. Prefer explicit props, slots, or Context (see [`../05-component-design/01-composition-patterns.md`](../05-component-design/01-composition-patterns.md)).

### Technical Characteristics Table

| Characteristic | Behavior in React 19 |
| :--- | :--- |
| **Execution Phase** | Slot JSX elements are created by the **caller** during the caller's Render Phase and passed as props. |
| **Batching Semantics** | If a wrapper component's local state changes, pre-built `children` passed from an unchanged parent keep the same element reference and skip re-rendering. |
| **StrictMode Behavior** | Wrapper and slotted children both double-render in dev StrictMode when their owning component renders. |
| **React Compiler Impact** | Compiler memoizes JSX slot values at the call site, making slot composition naturally fast. |

---

## 3. Real-World Code Examples

### Basic: Containment with `children` and Optional `footer` Slot

```tsx
// ui/CardView.tsx — pure layout primitive
import type { ReactNode } from 'react';

export interface CardViewProps {
  title: string;
  footer?: ReactNode;
  children: ReactNode;
}

export function CardView({ title, footer, children }: CardViewProps) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
      {footer ? <footer className="card-footer">{footer}</footer> : null}
    </section>
  );
}
```

### Realistic: Multi-Slot Layout Avoiding Prop Drilling

```tsx
// ui/SplitPaneView.tsx — knows nothing about `user` or `filters`
import type { ReactNode } from 'react';

export interface SplitPaneViewProps {
  sidebar: ReactNode;
  children: ReactNode;
}

export function SplitPaneView({ sidebar, children }: SplitPaneViewProps) {
  return (
    <div className="split-pane">
      <aside className="split-sidebar">{sidebar}</aside>
      <main className="split-main">{children}</main>
    </div>
  );
}
```

### Specialization: Specific Dialog Built from General Dialog

```tsx
// ui/DialogView.tsx
import type { ReactNode } from 'react';

export interface DialogViewProps {
  title: string;
  description: string;
  actions: ReactNode;
}

export function DialogView({ title, description, actions }: DialogViewProps) {
  return (
    <div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
      <h2 id="dialog-title">{title}</h2>
      <p>{description}</p>
      <div className="dialog-actions">{actions}</div>
    </div>
  );
}

// ui/DeleteConfirmDialogView.tsx — specialization via composition
export function DeleteConfirmDialogView({
  itemName,
  onConfirm,
  onCancel,
}: {
  itemName: string;
  onConfirm: () => void;
  onCancel: () => void;
}) {
  return (
    <DialogView
      title="Delete item?"
      description={`This will permanently remove "${itemName}".`}
      actions={
        <>
          <button type="button" onClick={onCancel}>
            Cancel
          </button>
          <button type="button" onClick={onConfirm}>
            Delete
          </button>
        </>
      }
    />
  );
}
```

### Edge Case & Failure Mode: Forgetting `{children}` or Using `cloneElement`

```tsx
// ❌ Failure Mode: `children` accepted in signature but never rendered — content silently disappears
function BrokenWrapper({ title }: { title: string; children: React.ReactNode }) {
  return <section><h2>{title}</h2></section>;
}

// ✅ Fix: explicitly render `{children}` where content belongs
export function WorkingWrapper({
  title,
  children,
}: {
  title: string;
  children: React.ReactNode;
}) {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Forgetting to render `{children}`** | Passed JSX silently vanishes with no runtime error. | Always place `{children}` in the JSX output. |
| **Prop-boolean explosion (`showHeader`, `headerText`, `headerIcon`)** | Trying to configure every variation via flat props. | Accept a `header?: ReactNode` slot instead. |
| **Using `React.Children.map` / `cloneElement`** | Implicitly injects props into children; breaks with wrapper components or Fragments. | Pass explicit props, render props, or Context. |
| **Prop drilling `user` through 5 layout wrappers** | Intermediate layouts carry props they never read. | Compose `<Layout header={<UserMenu user={user} />} />` at the container level. |
| **Putting `useQuery` inside a layout wrapper** | Couples reusable `ui/` shells to `api/` data fetching. | Keep `ui/` wrappers pure and pass container slots from `model/`. |
| **Using class inheritance (`class AdminCard extends Card`)** | Rigid hierarchy; not idiomatic in React. | Compose `<Card>` inside `<AdminCard>` with props. |

---

## 5. React Internals: Beneath the Abstraction

When `Parent` renders `<Wrapper><ExpensiveChild /></Wrapper>`, `Parent` creates the `<ExpensiveChild />` element object and passes it as `props.children` to `Wrapper`. If `Wrapper` calls `setState` internally (e.g., toggling a collapsible panel), React re-renders `Wrapper`, sees that `props.children` is the **exact same object reference** from `Parent`, and bails out of re-rendering `<ExpensiveChild />` automatically.

---

## 6. Performance, Bundling & React Compiler

- **Natural bailout via `children`**: Moving state down into a small wrapper that renders `{children}` prevents expensive child trees from re-rendering when the wrapper's state changes.
- **No `cloneElement` overhead**: Avoiding `React.Children` utilities keeps bundles smaller and enables React Compiler 1.0 to reason cleanly about prop dependencies.

---

## 7. Accessibility (a11y) & Usability

- Use semantic HTML landmarks inside layout components (`<main>`, `<aside>`, `<nav>`, `<footer>`) so screen reader users can jump between composed regions.
- In composed dialogs (`DialogView`), link `aria-labelledby` to the heading ID and `role="dialog" aria-modal="true"`.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { CardView } from './ui/CardView';
import { DeleteConfirmDialogView } from './ui/DeleteConfirmDialogView';

describe('Composition views', () => {
  it('CardView renders title, children, and footer slot', () => {
    render(
      <CardView title="Summary" footer={<span>Updated today</span>}>
        <p>Main content</p>
      </CardView>,
    );
    expect(screen.getByRole('heading', { name: 'Summary' })).toBeInTheDocument();
    expect(screen.getByText('Main content')).toBeInTheDocument();
    expect(screen.getByText('Updated today')).toBeInTheDocument();
  });

  it('DeleteConfirmDialogView triggers onConfirm', async () => {
    const user = userEvent.setup();
    const onConfirm = vi.fn();
    render(
      <DeleteConfirmDialogView itemName="Report.pdf" onConfirm={onConfirm} onCancel={() => {}} />,
    );
    await user.click(screen.getByRole('button', { name: 'Delete' }));
    expect(onConfirm).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Implicit `children` included in `React.FC`. | Components accepted `children` without declaring it. |
| **React 18** | `React.FC` removed implicit `children`. | Declare `children: ReactNode` (or `children?: ReactNode`) explicitly in prop interfaces. |
| **React 19** | `React.Children` & `cloneElement` marked legacy in docs; slots & Context preferred. | Replace `cloneElement` patterns with explicit slot props or compound components. |

---

## 10. Security & Hardening

- **Type `children` as `ReactNode`**: Never pass raw untrusted HTML strings into `dangerouslySetInnerHTML` inside a wrapper; rendering `{children}` safely displays React elements and escaped text.
- **Avoid implicit prop injection**: Dropping `cloneElement` ensures wrappers cannot accidentally overwrite security-sensitive props (`href`, `onClick`) on unknown child elements.

---

## 11. Real-World Case Study

**Untangling a 14-Prop `Modal` Component:** A SaaS app's `Modal.tsx` had grown to 14 props (`primaryButtonText`, `onPrimary`, `secondaryButtonText`, `showCloseIcon`, `headerBadge`, `subtitle`...). Every new feature added more boolean flags. Replacing those 14 props with 3 slots (`title: string`, `actions: ReactNode`, `children: ReactNode`) cut `ModalView.tsx` in half and let feature `model/` containers compose custom forms, confirm buttons, and footers without touching the shared modal primitive.

---

## 12. Interview Q&A

<details>
<summary>1. What is the `children` prop in React?</summary>
`children` is a special prop automatically populated with whatever JSX content is nested between a component's opening and closing tags.
</details>

<details>
<summary>2. When should you use named slot props instead of `children`?</summary>
Use `children` for a component's primary content area, and named props (like `sidebar`, `header`, or `footer`) when a component has multiple distinct layout regions.
</details>

<details>
<summary>3. How does composition eliminate prop drilling without Context?</summary>
Instead of passing data through intermediate layout components, the parent constructs the leaf element (`<Avatar user={user} />`) and passes the finished element down as a slot prop.
</details>

<details>
<summary>4. Why does React prefer composition over class inheritance?</summary>
Composition via props and `children` provides full flexibility for content, behavior, and styling without brittle inheritance hierarchies, while keeping components as simple functions.
</details>

<details>
<summary>5. Why is `React.cloneElement` discouraged in modern React?</summary>
`cloneElement` creates hidden coupling by mutating/injecting props into direct children—it breaks if a child is wrapped in a Fragment or helper component. Explicit slots or Context are clearer and type-safe. See [`../05-component-design/02-compound-components.md`](../05-component-design/02-compound-components.md).
</details>

<details>
<summary>6. What TypeScript type should you use for `children` in React 19?</summary>
Use `ReactNode` (from `'react'`) for general renderable content, as it covers JSX elements, strings, numbers, arrays, `null`, and `undefined`.
</details>

<details>
<summary>7. Why does wrapping a slow component in a stateful `{children}` wrapper prevent unnecessary re-renders?</summary>
Because `children` is created by the parent, its element object reference doesn't change when the wrapper's own state updates, so React skips re-rendering the child subtree.
</details>

<details>
<summary>8. How do you specialize a general component in React?</summary>
Render the general component inside a more specific component that supplies fixed props or slots (e.g., `DeleteConfirmDialogView` rendering `DialogView`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `PanelView` Wrapper</summary>
Create a `PanelView` component that renders a bordered `<section>` with a `heading` prop and `children`.

```tsx
import type { ReactNode } from 'react';

export function PanelView({ heading, children }: { heading: string; children: ReactNode }) {
  return (
    <section className="panel">
      <h3>{heading}</h3>
      <div>{children}</div>
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add an Optional `actions` Slot</summary>
Extend `PanelView` with an optional `actions?: ReactNode` rendered in the header row.

```tsx
import type { ReactNode } from 'react';

export function ActionPanelView({
  heading,
  actions,
  children,
}: {
  heading: string;
  actions?: ReactNode;
  children: ReactNode;
}) {
  return (
    <section className="panel">
      <header className="panel-header">
        <h3>{heading}</h3>
        {actions ? <div>{actions}</div> : null}
      </header>
      <div>{children}</div>
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Eliminate Prop Drilling with Slots</summary>
Refactor `<AppShell user={user} />` (which drills `user` through `Header` → `Nav`) so `AppShellView` accepts a `navSlot: ReactNode` prop instead.

```tsx
import type { ReactNode } from 'react';

export function AppShellView({ navSlot, children }: { navSlot: ReactNode; children: ReactNode }) {
  return (
    <div>
      <header>{navSlot}</header>
      <main>{children}</main>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Specialize a `ButtonView` into `DangerButtonView`</summary>
Create `DangerButtonView` by composing a base `ButtonView` without duplicating styling logic.

```tsx
import type { ReactNode } from 'react';

function BaseButtonView({
  tone,
  onClick,
  children,
}: {
  tone: 'neutral' | 'danger';
  onClick: () => void;
  children: ReactNode;
}) {
  return (
    <button type="button" className={`btn-${tone}`} onClick={onClick}>
      {children}
    </button>
  );
}

export function DangerButtonView({ onClick, children }: { onClick: () => void; children: ReactNode }) {
  return (
    <BaseButtonView tone="danger" onClick={onClick}>
      {children}
    </BaseButtonView>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Isolate Scroll-Tracker State with `children`</summary>
Prevent an expensive `<ReportBody />` from re-rendering when a scroll-progress banner updates its local `isScrolled` state.

```tsx
import { useState, type ReactNode } from 'react';

export function ScrollFrameView({ children }: { children: ReactNode }) {
  const [isScrolled, setIsScrolled] = useState(false);
  return (
    <div onScroll={(e) => setIsScrolled(e.currentTarget.scrollTop > 20)}>
      <div className="banner">{isScrolled ? 'Scrolled' : 'Top'}</div>
      {children}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Replace `cloneElement` with Explicit Slot Props</summary>
Refactor a `Toolbar` that used `React.cloneElement` to inject `size="sm"` into children into an explicit `ToolbarView` + `ToolbarButtonView` composition.

```tsx
import type { ReactNode } from 'react';

export function ToolbarView({ children }: { children: ReactNode }) {
  return (
    <div role="toolbar" className="toolbar-sm">
      {children}
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Components and Props](./02-components-and-props.md) | [Module Index](./README.md) | [Next: Conditional Rendering →](./04-conditional-rendering.md)
