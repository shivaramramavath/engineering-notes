# Compound Components

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Named subcomponent exports (`Tabs`, `TabsList`, `TabsTrigger`, `TabsPanel`) tree-shake cleanly in Vite 8 and work across React Server/Client boundaries.

---

## 1. Concept Overview

Compound components are a **family of components that collaborate and share implicit UI state** via React Context—just as native `<select>` and `<option>` or `<table>` and `<tr>` work together.

Instead of passing a monolithic `tabs={[...]}` configuration array, the caller composes `<Tabs>`, `<TabsList>`, `<TabsTrigger>`, and `<TabsPanel>` freely. In our layered architecture, compound components live in `ui/` or `shared/ui/` and manage **purely visual/interaction state** (active tab, open accordion item) while receiving domain data and callbacks as props from `model/`.

```text
<Tabs value={activeTab} onValueChange={setActiveTab}>   ◀── Driven by model/ (controlled) or internal state
  │  Provides TabsContext (<TabsContext value={...}>)
  ├─ <TabsList>                                        ◀── role="tablist"
  │    ├─ <TabsTrigger value="account">Account</TabsTrigger>
  │    └─ <TabsTrigger value="billing">Billing</TabsTrigger>
  ├─ <TabsPanel value="account"><AccountView /></TabsPanel>
  └─ <TabsPanel value="billing"><BillingView /></TabsPanel>
```

### When to Use
- Multi-part interactive widgets where callers control order, wrappers, badges, or icons (`Tabs`, `Accordion`, `Dialog`, `Menu`).
- Design-system primitives in `shared/ui/` that need both uncontrolled (`defaultValue`) and controlled (`value` + `onValueChange`) modes.

---

## 2. Key Mechanics & Architecture

### The Three-Step Recipe
1. **Context + Guarded Hook**: Create a typed Context (`null` default) and a `useTabsContext()` hook that throws an explicit developer error if a subcomponent is rendered outside `<Tabs>`.
2. **Root Component**: Owns state via `useControllableState` and generates a deterministic `baseId` via `useId()`. In React 19, render `<TabsContext value={...}>` directly.
3. **Subcomponents**: Consume `useTabsContext()`, wire ARIA linkage (`aria-selected`, `aria-controls`, `aria-labelledby`), and forward native props (`...rest`).

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Context value creation and consumer lookups execute during Render. |
| **Batching Semantics** | Calling `ctx.setValue(next)` batches with any sibling state updates in React 19. |
| **StrictMode Behavior** | Double-render verifies `useId()` stability and pure context value derivation. |
| **React Compiler Impact** | Compiler auto-memoizes the `{ value, setValue, baseId }` context object when dependencies are unchanged. |

---

## 3. Real-World Code Examples

### Example 1: Basic Context & Guarded Hook (`shared/ui/Tabs.tsx`)

```tsx
import {
  createContext,
  useCallback,
  useContext,
  useId,
  useState,
  type ComponentProps,
  type ReactNode,
} from 'react';

interface TabsContextValue {
  value: string;
  setValue: (next: string) => void;
  baseId: string;
}

const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext(): TabsContextValue {
  const ctx = useContext(TabsContext);
  if (!ctx) {
    throw new Error('Tabs parts must be rendered inside <Tabs>');
  }
  return ctx;
}
```

### Example 2: Root + Subcomponents with `useId` and Controlled/Uncontrolled Support

```tsx
export interface TabsProps {
  value?: string;
  defaultValue?: string;
  onValueChange?: (value: string) => void;
  children: ReactNode;
}

export function Tabs({ value, defaultValue = '', onValueChange, children }: TabsProps) {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;
  const baseId = useId();

  const setValue = useCallback(
    (next: string) => {
      if (!isControlled) setInternal(next);
      onValueChange?.(next);
    },
    [isControlled, onValueChange]
  );

  return (
    <TabsContext value={{ value: current, setValue, baseId }}>
      {children}
    </TabsContext>
  );
}

export function TabsList(props: ComponentProps<'div'>) {
  return <div role="tablist" {...props} />;
}

export function TabsTrigger({ value, onClick, ...rest }: ComponentProps<'button'> & { value: string }) {
  const ctx = useTabsContext();
  const selected = ctx.value === value;

  return (
    <button
      role="tab"
      type="button"
      id={`${ctx.baseId}-trigger-${value}`}
      aria-selected={selected}
      aria-controls={`${ctx.baseId}-panel-${value}`}
      tabIndex={selected ? 0 : -1}
      onClick={(e) => {
        onClick?.(e);
        if (!e.defaultPrevented) ctx.setValue(value);
      }}
      {...rest}
    />
  );
}

export function TabsPanel({ value, ...rest }: ComponentProps<'div'> & { value: string }) {
  const ctx = useTabsContext();
  if (ctx.value !== value) return null;

  return (
    <div
      role="tabpanel"
      id={`${ctx.baseId}-panel-${value}`}
      aria-labelledby={`${ctx.baseId}-trigger-${value}`}
      {...rest}
    />
  );
}
```

### Example 3: Edge Case — Nested Wrappers & Named Exports

Because `TabsTrigger` reads `TabsContext` instead of relying on `cloneElement`, callers can wrap triggers in layout `<div>`s, badges, or tooltips at any depth:

```tsx
import { Tabs, TabsList, TabsPanel, TabsTrigger } from '../shared/ui/Tabs';

export function SettingsTabsView({ activeTab, onTabChange }: { activeTab: string; onTabChange: (t: string) => void }) {
  return (
    <Tabs value={activeTab} onValueChange={onTabChange}>
      <TabsList className="flex gap-2">
        <div className="tab-wrapper">
          <TabsTrigger value="profile">Profile</TabsTrigger>
        </div>
        <TabsTrigger value="billing">Billing</TabsTrigger>
      </TabsList>
      <TabsPanel value="profile">Profile settings</TabsPanel>
      <TabsPanel value="billing">Billing settings</TabsPanel>
    </Tabs>
  );
}
```

### Example 4: Failure Mode & Fix — Static Properties vs. Named Exports

```tsx
// ❌ Failure Mode: Attaching subcomponents only as static properties breaks RSC & tree-shaking
Tabs.List = TabsList; // Accessing Tabs.List from a React Server Component fails across client boundary!

// ✅ Fix: Always export subcomponents as named exports
export { Tabs, TabsList, TabsTrigger, TabsPanel };
```

### Example 5: Modern React 19 — `<Context value={...}>` + Keyboard Roving Tabindex

In React 19, `<TabsContext value={...}>` replaces `<TabsContext.Provider value={...}>`, and `TabsList` can coordinate ArrowLeft/ArrowRight focus movement across `[role="tab"]` buttons without hardcoding child indexes.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `Children.map` + `cloneElement`** | Breaks when callers wrap a trigger in a `<div>` or Fragment. | Share state via Context (`useTabsContext`). |
| **Silent `null` when rendered outside root** | Consumers crash with cryptic `Cannot read properties of null`. | Throw an explicit error in `useTabsContext()`. |
| **Using array indexes as tab identifiers** | Reordering or conditionally hiding tabs corrupts active state. | Require stable string `value` identifiers. |
| **Static-property-only exports (`Tabs.List`)** | Hurts tree-shaking and fails across RSC boundaries. | Export named parts (`Tabs`, `TabsList`, `TabsTrigger`). |
| **Hardcoding DOM IDs (`id="tab-1"`)** | Collides when two `<Tabs>` render on the same page. | Prefix IDs with `useId()`. |
| **Leaking Zustand/Query into `Tabs` parts** | Ties `shared/ui/` compound widget to app data layer. | Drive `<Tabs value={...} onValueChange={...} />` from `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Context Propagation**: When `ctx.setValue('billing')` runs in `<Tabs>`, React walks the Fiber subtree beneath `<TabsContext>` and marks every Fiber registered as a consumer of `TabsContext` (`dependencies` linked list on the Fiber) for re-render—even if an intermediate `React.memo` wrapper sits between `<Tabs>` and `<TabsTrigger>`.
2. **Unmounting Inactive Panels**: Returning `null` in `TabsPanel` unmounts inactive panel state; if you need to preserve hidden panel state in React 19.2+, wrap the panel body in `<Activity mode={selected ? 'visible' : 'hidden'}>`.

---

## 6. Performance, Bundling & React Compiler

- **Context Object Stability**: Without memoization, `<TabsContext value={{ value, setValue, baseId }}>` creates a new object each render. React Compiler 1.0 automatically memoizes this object literal when `value`, `setValue`, and `baseId` are unchanged.
- **Splitting High-Frequency State**: If a compound widget has both fast-changing state (hover/focus index) and slow-changing state (selected value), split them into two contexts so panels don't re-render on hover.
- **Tree-Shaking**: Named exports allow Vite 8 to eliminate unused parts if a page only imports a subset.

---

## 7. Accessibility (a11y) & Usability

- **WAI-ARIA Tabs Contract**:
  - Container: `role="tablist"`
  - Triggers: `role="tab"`, `aria-selected`, `aria-controls={panelId}`, `tabIndex={selected ? 0 : -1}`
  - Panels: `role="tabpanel"`, `aria-labelledby={triggerId}`
- **Keyboard Navigation**: Implement `ArrowLeft` / `ArrowRight` (or `ArrowUp` / `ArrowDown` for vertical tabs), `Home`, and `End` on `TabsList`—or build atop Radix UI / React Aria primitives for battle-tested focus management.

---

## 8. Testing & Verification Patterns

Test compound components with **props only** and user interactions—zero providers or stores:

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { Tabs, TabsList, TabsPanel, TabsTrigger } from './Tabs';

describe('Tabs compound component', () => {
  it('switches panels and updates aria-selected on click', async () => {
    const user = userEvent.setup();
    render(
      <Tabs defaultValue="a">
        <TabsList>
          <TabsTrigger value="a">Tab A</TabsTrigger>
          <TabsTrigger value="b">Tab B</TabsTrigger>
        </TabsList>
        <TabsPanel value="a">Panel A</TabsPanel>
        <TabsPanel value="b">Panel B</TabsPanel>
      </Tabs>
    );

    expect(screen.getByText('Panel A')).toBeInTheDocument();
    await user.click(screen.getByRole('tab', { name: 'Tab B' }));
    expect(screen.getByRole('tab', { name: 'Tab B' })).toHaveAttribute('aria-selected', 'true');
    expect(screen.getByText('Panel B')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `<Context.Provider>` required; manual `id` counters common. | Replace manual IDs with `useId` when upgrading. |
| **React 18** | `useId()` introduced for SSR-safe unique ARIA linkage. | Use `useId()` for `aria-controls` / `aria-labelledby`. |
| **React 19** | `<Context value={...}>` shorthand; `<Activity>` (19.2+) for preserving hidden panel state. | Drop `.Provider` suffix; consider `<Activity>` for stateful tabs. |

---

## 10. Security & Hardening

- **Sanitizing `value` Identifiers**: Never interpolate unsanitized user input into DOM `id` attributes if it could collide with existing page IDs; prefixing with `useId()` (`${ctx.baseId}-panel-${value}`) scopes IDs safely per component instance.
- **Controlled State Validation**: If tab `value` comes from URL search params (`nuqs` or router in `model/`), validate it against allowed tab keys in `domain/` before passing `value` to `<Tabs>`.

---

## 11. Real-World Case Study

A billing dashboard needed an `<InvoiceTabs>` widget where the "Pending" tab displayed a live count badge and the "Archived" tab was wrapped in a tooltip for non-admins.
- `domain/invoiceTabs.ts` validates the URL `?tab=` parameter against `'open' | 'pending' | 'archived'`.
- `model/useInvoiceTabsViewModel.ts` reads URL state and fetches counts via `api/invoiceApi.ts`.
- `ui/InvoiceTabsView.tsx` composes `<Tabs value={tab} onValueChange={onTabChange}>` with `<TabsTrigger>` wrapped inside a `<Tooltip>`—requiring zero special-case props on `<Tabs>`.

---

## 12. Interview Q&A

<details>
<summary>1. What problem do compound components solve compared to configuration props?</summary>

They replace rigid config arrays (`tabs={[...]}`) with composable JSX subcomponents sharing implicit state via Context, letting callers insert wrappers, badges, or conditional parts freely.

</details>

<details>
<summary>2. Why should `useTabsContext()` throw if called outside `<Tabs>`?</summary>

Failing loudly with a clear error message immediately pinpoints misuse during development instead of causing confusing `null` dereference errors downstream.

</details>

<details>
<summary>3. Why are named exports preferred over `Tabs.List` static properties?</summary>

Named exports (`export { Tabs, TabsList, TabsTrigger }`) support tree-shaking in bundlers like Vite 8 and work cleanly across React Server/Client Component boundaries.

</details>

<details>
<summary>4. Why use string `value` keys instead of numeric child indexes?</summary>

Indexes break whenever tabs are reordered, conditionally omitted, or wrapped in extra DOM elements. Explicit `value` strings remain stable.

</details>

<details>
<summary>5. How do you make a compound component both controlled and uncontrolled?</summary>

Use `useControllableState` in the root component so callers can pass either `defaultValue` (uncontrolled) or `value` + `onValueChange` (controlled).

</details>

<details>
<summary>6. How does React 19 simplify Context providers in compound components?</summary>

React 19 lets you render `<TabsContext value={...}>` directly instead of `<TabsContext.Provider value={...}>`.

</details>

<details>
<summary>7. How can you keep state inside an inactive `TabsPanel` alive in React 19.2+?</summary>

Instead of returning `null` when inactive, wrap the panel content in `<Activity mode={selected ? 'visible' : 'hidden'}>` so DOM/hook state is preserved while hidden.

</details>

<details>
<summary>8. Where do compound components live in our 6-layer architecture?</summary>

They live in `shared/ui/` or `features/<name>/ui/` as purely presentational widgets driven by props from `model/`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Throw on Missing Context in `Accordion`</summary>

Create `AccordionContext` and `useAccordionContext()` that throws if a subcomponent is rendered outside `<Accordion>`.

```tsx
import { createContext, useContext } from 'react';

const AccordionContext = createContext<{ openId: string | null; toggle: (id: string) => void } | null>(null);

export function useAccordionContext() {
  const ctx = useContext(AccordionContext);
  if (!ctx) throw new Error('AccordionItem must be rendered inside <Accordion>');
  return ctx;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add `useId()` Linkage to `TabsPanel`</summary>

Ensure every `TabsTrigger` and `TabsPanel` pairs via `aria-controls` and `aria-labelledby` using `useId()`.

```tsx
const baseId = useId();
// Trigger: id={`${baseId}-trigger-${value}`} aria-controls={`${baseId}-panel-${value}`}
// Panel:   id={`${baseId}-panel-${value}`}   aria-labelledby={`${baseId}-trigger-${value}`}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Compound `RadioGroup`</summary>

Implement `RadioGroup` and `RadioOption` sharing `name`, `value`, and `onChange` via Context.

```tsx
import { createContext, useContext, useId, useState, type ReactNode } from 'react';

const RadioCtx = createContext<{ name: string; value: string; onChange: (v: string) => void } | null>(null);

export function RadioGroup({ defaultValue, children }: { defaultValue: string; children: ReactNode }) {
  const [value, setValue] = useState(defaultValue);
  const name = useId();
  return (
    <RadioCtx value={{ name, value, onChange: setValue }}>
      <div role="radiogroup">{children}</div>
    </RadioCtx>
  );
}

export function RadioOption({ value, children }: { value: string; children: ReactNode }) {
  const ctx = useContext(RadioCtx);
  if (!ctx) throw new Error('RadioOption must be inside RadioGroup');
  return (
    <label>
      <input type="radio" name={ctx.name} checked={ctx.value === value} onChange={() => ctx.onChange(value)} />
      {children}
    </label>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Compose `TabsTrigger` Inside a Custom Wrapper</summary>

Prove that wrapping `TabsTrigger` in a `<span className="badge-wrap">` still toggles `TabsPanel` via Context.

```tsx
<Tabs defaultValue="a">
  <TabsList>
    <span className="badge-wrap">
      <TabsTrigger value="a">First</TabsTrigger>
    </span>
    <TabsTrigger value="b">Second</TabsTrigger>
  </TabsList>
  <TabsPanel value="a">Content A</TabsPanel>
  <TabsPanel value="b">Content B</TabsPanel>
</Tabs>
```

</details>

<details>
<summary>Exercise 5 (Hard): Connect `domain/` Tab Validation to `Tabs`</summary>

Write a `domain/tabSchema.ts` helper that narrows a URL query string into a valid tab key, and pass it from `model/` to `ui/SettingsTabsView`.

```ts
// domain/tabSchema.ts
const ALLOWED_TABS = ['profile', 'billing'] as const;
export type SettingsTab = (typeof ALLOWED_TABS)[number];

export function parseSettingsTab(raw: string | null): SettingsTab {
  return ALLOWED_TABS.includes(raw as SettingsTab) ? (raw as SettingsTab) : 'profile';
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test Misuse Error Boundary in Vitest</summary>

Verify with Vitest that rendering `<TabsTrigger value="a">Orphan</TabsTrigger>` outside `<Tabs>` throws the expected error.

```tsx
import { render } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { TabsTrigger } from './Tabs';

describe('TabsTrigger misuse guard', () => {
  it('throws when rendered outside <Tabs>', () => {
    expect(() => render(<TabsTrigger value="a">Orphan</TabsTrigger>)).toThrow(
      'Tabs parts must be rendered inside <Tabs>'
    );
  });
});
```

</details>

---

**Navigation:** [← Previous: Composition Patterns](./01-composition-patterns.md) | [Module Index](./README.md) | [Next: Legacy Component Patterns →](./03-legacy-component-patterns.md)
