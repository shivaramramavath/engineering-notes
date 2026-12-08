# Composition Patterns

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Composition avoids prop-drilling and keeps `ui/` components decoupled from `model/` and `state/`; React Compiler 1.0 preserves JSX element stability automatically.

---

## 1. Concept Overview

Composition builds complex UIs by **combining small, focused components** rather than packing configuration props into a monolith. Instead of a `<Card>` deciding every header icon, badge, and footer button via props, the caller supplies those elements through `children` and named slots.

In our layered architecture, **lifting content up** is the primary defense against prop drilling and layer leaks: `model/` or page containers assemble feature-connected subtrees and pass finished React elements into pure `ui/` layout shells.

```text
Configuration (Rigid):
<Card title="Pro" badge="Popular" footerLabel="Buy" onFooterClick={buy} />

Composition (Inversion of Control):
<Card>
  <CardHeader>Pro <Badge>Popular</Badge></CardHeader>
  <CardBody>$9/mo</CardBody>
  <CardFooter><Button onClick={buy}>Buy</Button></CardFooter>
</Card>
```

### When to Use
- **Named slot props**: Fixed, distinct layout regions (`header`, `sidebar`, `children`).
- **Lifting elements up**: Avoiding prop drilling through intermediate `ui/` shells without reaching for Context.
- **Specialization by wrapping**: Creating domain-specific buttons (`SaveButton`, `DangerButton`) from a `shared/ui/` primitive.

---

## 2. Key Mechanics & Architecture

### Inversion of Control (IoC)
When a `ui/` layout component accepts `ReactNode` slots instead of raw data, it has **zero dependency** on `domain/` types or `model/` hooks. The parent container owns the wiring; the shell owns only spacing, landmarks, and responsive layout.

### Avoiding `cloneElement` and `Children.map`
Legacy tutorials often inject props into `children` using `Children.map(children, child => cloneElement(child, ...))`. This breaks whenever a caller wraps a child in a `<div>`, a React Fragment (`<>...</>`), or a helper component. Prefer:
1. **Explicit props** or **named slots**
2. **React Context** (see [`02-compound-components.md`](./02-compound-components.md))
3. **Prop getters / render props** (see [`04-headless-and-render-props.md`](./04-headless-and-render-props.md))

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Parent creates child React elements during its Render; shell places them in its JSX tree. |
| **Batching Semantics** | State updates inside slotted children only re-render the owner of that state, not the layout shell. |
| **StrictMode Behavior** | Double-renders element creation cleanly as long as slot renderers are pure. |
| **React Compiler Impact** | Compiler memoizes JSX slot elements when their inputs are unchanged, skipping child re-renders. |

---

## 3. Real-World Code Examples

### Example 1: Named Slot Props in a Pure `ui/` Shell

```tsx
// ui/PageShell.tsx (strictly presentational: zero model/state/api imports)
import type { ReactNode } from 'react';

export interface PageShellProps {
  header: ReactNode;
  sidebar?: ReactNode;
  children: ReactNode;
}

export function PageShell({ header, sidebar, children }: PageShellProps) {
  return (
    <div className="page-grid">
      <header className="page-header">{header}</header>
      {sidebar && <aside className="page-sidebar">{sidebar}</aside>}
      <main className="page-main">{children}</main>
    </div>
  );
}
```

### Example 2: Lifting Content Up to Avoid Prop Drilling

```tsx
// model/AppContainer.tsx (thin container wiring model -> pure ui/)
import { PageShell } from '../ui/PageShell';
import { TopNav } from '../ui/TopNav';
import { UserMenuView } from '../ui/UserMenuView';
import { useAuthViewModel } from './useAuthViewModel';

export function AppContainer() {
  const { user, signOut } = useAuthViewModel();

  return (
    <PageShell
      header={<TopNav rightSlot={<UserMenuView userName={user?.name ?? null} onSignOut={signOut} />} />}
    >
      <p>Dashboard content</p>
    </PageShell>
  );
}
```

Notice `TopNav` and `PageShell` never accept `user` or `signOut` props—they just render `header` and `rightSlot`.

### Example 3: Specialization by Wrapping

```tsx
// shared/ui/SaveButton.tsx
import type { ComponentProps } from 'react';
import { Button } from './Button';

export interface SaveButtonProps extends ComponentProps<typeof Button> {
  saving: boolean;
}

export function SaveButton({ saving, disabled, children, ...rest }: SaveButtonProps) {
  return (
    <Button variant="primary" disabled={saving || disabled} {...rest}>
      {saving ? 'Saving...' : (children ?? 'Save')}
    </Button>
  );
}
```

### Example 4: Failure Mode & Fix — `cloneElement` vs. Context/Slots

```tsx
// ❌ Failure Mode: cloneElement breaks when a child is wrapped in a Fragment or div
import { Children, cloneElement, isValidElement, type ReactNode } from 'react';

function BrokenToolbar({ children }: { children: ReactNode }) {
  return (
    <div role="toolbar">
      {Children.map(children, (child) =>
        isValidElement(child) ? cloneElement(child as any, { size: 'sm' }) : child
      )}
    </div>
  );
}
// <BrokenToolbar><div><Button>Cut</Button></div></BrokenToolbar> -> Button NEVER receives size="sm"!
```

```tsx
// ✅ Fix: Use React 19 Context (<Context value={...}>) so depth doesn't matter
import { createContext, useContext, type ReactNode } from 'react';

const ToolbarSizeContext = createContext<'sm' | 'md'>('md');

export function Toolbar({ size = 'sm', children }: { size?: 'sm' | 'md'; children: ReactNode }) {
  return (
    <ToolbarSizeContext value={size}>
      <div role="toolbar">{children}</div>
    </ToolbarSizeContext>
  );
}

export function useToolbarSize() {
  return useContext(ToolbarSizeContext);
}
```

### Example 5: Modern React 19 — Composing with `asChild` Over `as` Generics

Instead of complex TypeScript generics for `as="a"` / `as={Link}`, modern design systems use `asChild` (covered in depth in [`05-slots-and-asChild-pattern.md`](./05-slots-and-asChild-pattern.md)):

```tsx
// Caller keeps full type safety of <a> or router <Link> while inheriting Button styles
<Button asChild variant="secondary">
  <a href="/docs">Read Docs</a>
</Button>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Prop-drilling `user` through 4 layout shells** | Shells act as data couriers instead of slots. | Lift the `<UserMenuView />` element up and pass it via `rightSlot`. |
| **Using `Children.map` + `cloneElement`** | Breaks on wrappers, Fragments, and conditionals; poor TS types. | Use Context (`<Context value={...}>`) or explicit props. |
| **Over-configuring via JSON arrays** (`fields={[...]}`) | Forces every visual tweak into a config schema. | Compose JSX children directly. |
| **Using `as` to turn a `<button>` into a link** | Mixing button semantics with navigation confuses screen readers. | Use `asChild` with a real `<a>` or router `<Link>`. |
| **Putting `useQuery` inside a slotted `ui/` card** | Couples reusable `ui/` frame to server cache. | Fetch in `model/`, pass data or composed `ui/` slot down. |
| **Spreading `...rest` before defaults** | Caller props get silently overwritten by component defaults. | Place component defaults before `{...rest}`. |

---

## 5. React Internals: Beneath the Abstraction

When `AppContainer` renders `<PageShell header={<TopNav />}><Dashboard /></PageShell>`:
1. **`children` and `header` are Fiber subtrees owned by `AppContainer`**: Even though `PageShell` renders `{header}` inside `<header>`, the props of `<TopNav />` are created during `AppContainer`'s render.
2. **Bailout Optimization**: If `PageShell` has internal UI state (e.g., `sidebarCollapsed`), toggling that state re-renders `PageShell`, **not** `children` or `header`, because `props.children` and `props.header` retain the exact same object references from `AppContainer`!

---

## 6. Performance, Bundling & React Compiler

- **Automatic Bailout**: Passing JSX as `children` or named slots naturally isolates re-renders when a layout wrapper updates its own state—often eliminating the need for `React.memo`.
- **React Compiler 1.0**: Automatically memoizes slot elements (`header={<TopNav />}`) inside containers when their dependencies don't change.
- **Bundle Size**: Composition requires zero runtime libraries; every slot is plain JSX.

---

## 7. Accessibility (a11y) & Usability

- **Landmark Roles**: Named slot shells (`PageShell`) should wrap slots in semantic landmarks (`<header>`, `<aside>`, `<main>`) so screen-reader users can jump between regions.
- **Heading Hierarchy**: When composing cards or panels, let callers pass semantic headings (`<h2>`, `<h3>`) into `header` slots rather than hardcoding `<div>` titles.
- **Interactive Semantics**: Never compose an interactive `<button>` inside another `<button>`—keep clickable actions sibling elements in slots.

---

## 8. Testing & Verification Patterns

Test `ui/` shells with plain JSX slots—zero providers or hooks needed:

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { PageShell } from './PageShell';

describe('PageShell (props-only)', () => {
  it('renders header, optional sidebar, and main content', () => {
    render(
      <PageShell header={<span>Header</span>} sidebar={<span>Nav</span>}>
        <p>Body</p>
      </PageShell>
    );
    expect(screen.getByRole('banner')).toHaveTextContent('Header');
    expect(screen.getByRole('complementary')).toHaveTextContent('Nav');
    expect(screen.getByRole('main')).toHaveTextContent('Body');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `Children.map` + `cloneElement` still common in component libraries. | Migrate implicit prop injection to Context or explicit slots. |
| **React 18** | Concurrent rendering makes impure slot/render-time mutations unsafe. | Keep composition pure; avoid mutating `children` props. |
| **React 19** | `<Context value={...}>` shorthand; Compiler auto-memoizes slot JSX. | Replace `<Context.Provider>` with `<Context value={...}>`. |

---

## 10. Security & Hardening

- **Validate Slotted Elements When Necessary**: Avoid rendering raw HTML strings inside slots (`dangerouslySetInnerHTML`); always compose typed `ReactNode` elements so React escapes text nodes by default.
- **Guard `...rest` in Specialized Wrappers**: When wrapping `Button` into `SaveButton`, explicitly destructure `saving` so it never leaks onto the DOM `<button saving={true}>`.

---

## 11. Real-World Case Study

A SaaS dashboard had a `<DataToolbar>` that grew to 19 props (`showExport`, `exportLabel`, `showFilter`, `filterOptions`, `extraRightButton`, etc.) and imported `useExportCsv` directly. Refactoring it to composition:
- `ui/DataToolbar.tsx` accepts `{ leftSlot, rightSlot }` (pure `ui/`, 15 lines).
- `model/useExportViewModel.ts` handles CSV export state and API calls.
- Each page composes `<DataToolbar leftSlot={<SearchInput ... />} rightSlot={<ExportButton ... />} />`.

Result: toolbar prop count dropped from 19 to 2, and `DataToolbar` became reusable across 12 unrelated tables.

---

## 12. Interview Q&A

<details>
<summary>1. How does composition solve prop drilling without React Context?</summary>

By **lifting content up**: instead of passing raw data down through intermediate layout components, the parent creates the leaf component with the data and passes the resulting JSX element as `children` or a named slot prop.

</details>

<details>
<summary>2. Why does passing `children` prevent unnecessary re-renders when a wrapper's state changes?</summary>

`children` is created by the parent component. When the wrapper re-renders due to its own state, `props.children` still holds the exact same React element reference, so React bails out of reconciling the child subtree.

</details>

<details>
<summary>3. When should you choose named slot props over `children`?</summary>

Use named slot props (`header`, `sidebar`, `footer`) when a layout has a small, fixed set of distinct regions. Use `children` or compound components when the number and order of parts vary.

</details>

<details>
<summary>4. Why is `cloneElement` discouraged in modern React?</summary>

`cloneElement` only reaches direct children; it breaks if a caller wraps a child in a `<div>`, Fragment, or custom component, hides data flow, and weakens TypeScript safety.

</details>

<details>
<summary>5. What is "specialization by wrapping"?</summary>

Creating a specific component (`DangerButton`, `SaveButton`) by wrapping a general primitive (`Button`) with fixed defaults while forwarding `{...rest}` so callers retain flexibility.

</details>

<details>
<summary>6. How do composition and `ui/` layer purity reinforce each other?</summary>

Slotted `ui/` shells only accept `ReactNode` and styling props—they never need to import `model/`, `state/`, or `api/` just to pass data down to nested widgets.

</details>

<details>
<summary>7. What is the difference between `as` polymorphism and `asChild`?</summary>

`as` takes a tag or component type and requires complex generic TypeScript types. `asChild` renders a `<Slot>` that merges props onto the single child element supplied by the caller, preserving the child's native types.

</details>

<details>
<summary>8. Can React Compiler optimize slotted JSX elements?</summary>

Yes. React Compiler 1.0 tracks dependencies of JSX expressions (`header={<TopNav />}`) and automatically memoizes them when their inputs haven't changed.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Two-Slot `SplitLayout`</summary>

Create a pure `ui/SplitLayout.tsx` accepting `left`, `right`, and optional `ratio?: '50-50' | '30-70'`.

```tsx
import type { ReactNode } from 'react';

export function SplitLayout({
  left,
  right,
  ratio = '50-50',
}: {
  left: ReactNode;
  right: ReactNode;
  ratio?: '50-50' | '30-70';
}) {
  return (
    <div className={`split-layout split-${ratio}`}>
      <div>{left}</div>
      <div>{right}</div>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Specialize `ConfirmDeleteButton`</summary>

Wrap `Button` to create `ConfirmDeleteButton` with `variant="danger"` and `aria-label` support.

```tsx
import type { ComponentProps } from 'react';
import { Button } from './Button';

export function ConfirmDeleteButton({
  itemName,
  ...rest
}: Omit<ComponentProps<typeof Button>, 'variant'> & { itemName: string }) {
  return (
    <Button variant="danger" aria-label={`Delete ${itemName}`} {...rest}>
      Delete
    </Button>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Lift Content Up to Eliminate Drilling</summary>

Refactor `<AppShell user={user}><Main user={user}><Sidebar user={user} /></Main></AppShell>` so `AppShell` and `Main` have zero `user` props.

```tsx
export function App({ user }: { user: { name: string } }) {
  return (
    <AppShell sidebar={<Sidebar userName={user.name} />}>
      <MainContent />
    </AppShell>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Replace `cloneElement` with React 19 Context</summary>

Convert a `ButtonGroup` that used `cloneElement` for `disabled` into a Context-driven `ButtonGroup`.

```tsx
import { createContext, useContext, type ReactNode } from 'react';

const GroupDisabledContext = createContext(false);

export function ButtonGroup({ disabled = false, children }: { disabled?: boolean; children: ReactNode }) {
  return (
    <GroupDisabledContext value={disabled}>
      <div role="group">{children}</div>
    </GroupDisabledContext>
  );
}

export function GroupButton({ disabled, ...rest }: React.ComponentProps<'button'>) {
  const groupDisabled = useContext(GroupDisabledContext);
  return <button type="button" disabled={disabled ?? groupDisabled} {...rest} />;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Layered `SettingsPage` Container + Pure `SettingsShell`</summary>

Wire a `useSettingsViewModel` hook in `model/` to a pure `ui/SettingsShell` using `navSlot` and `actionsSlot`.

```tsx
// ui/SettingsShell.tsx
import type { ReactNode } from 'react';

export function SettingsShell({
  navSlot,
  actionsSlot,
  children,
}: {
  navSlot: ReactNode;
  actionsSlot: ReactNode;
  children: ReactNode;
}) {
  return (
    <section>
      <div className="flex justify-between">{navSlot}{actionsSlot}</div>
      <div>{children}</div>
    </section>
  );
}
```

```tsx
// model/SettingsContainer.tsx
export function SettingsContainer({ dirty, onSave }: { dirty: boolean; onSave: () => void }) {
  return (
    <SettingsShell
      navSlot={<h2>Account Settings</h2>}
      actionsSlot={<button type="button" disabled={!dirty} onClick={onSave}>Save</button>}
    >
      <p>Profile form fields</p>
    </SettingsShell>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify Bailout Behavior on Wrapper State Change</summary>

Write a Vitest test proving that updating state inside a wrapper shell does not re-render a memoized or lifted `children` component.

```tsx
import { useState } from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';

function Shell({ children }: { children: React.ReactNode }) {
  const [collapsed, setCollapsed] = useState(false);
  return (
    <div>
      <button type="button" onClick={() => setCollapsed((c) => !c)}>
        {collapsed ? 'Expand' : 'Collapse'}
      </button>
      {children}
    </div>
  );
}

describe('Composition bailout', () => {
  it('does not re-render lifted children when Shell toggles state', async () => {
    const user = userEvent.setup();
    const renderSpy = vi.fn();
    function Child() {
      renderSpy();
      return <p>Static Child</p>;
    }
    render(<Shell><Child /></Shell>);
    expect(renderSpy).toHaveBeenCalledTimes(1);
    await user.click(screen.getByRole('button', { name: 'Collapse' }));
    expect(renderSpy).toHaveBeenCalledTimes(1);
  });
});
```

</details>

---

**Navigation:** [← Previous: Component API Design](./00-component-api-design.md) | [Module Index](./README.md) | [Next: Compound Components →](./02-compound-components.md)
