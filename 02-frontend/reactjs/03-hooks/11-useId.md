# useId: Unique Identifier Generation for Accessibility & Hydration

- **Topic**: `03-hooks`
- **React version**: React 18+ (Standard in React 19, including Server Components)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React dispatcher hook; zero extra runtime payload; React Compiler 1.0 treats `useId` as a stable render-phase primitive and safely memoizes derived strings and JSX.

---

## 1. Concept Overview

Accessible HTML relies on matching IDs: `<label htmlFor={id}>` paired with `<input id={id}>`, or `aria-describedby` and `aria-labelledby` linking controls to hints, errors, and composite widget panels.

Before React 18, generating unique IDs in reusable components broke under Server-Side Rendering (SSR):
- **Global counters (`let id = 0; id++`)** desynchronize across concurrent server requests and selective client hydration.
- **`Math.random()` / `crypto.randomUUID()`** during render cause guaranteed SSR hydration mismatches.
- **Generating IDs in `useEffect`** leaves elements unlinked during SSR and the first client paint.

`useId()` generates deterministic, tree-position-based IDs (e.g., `:r0:`, `:r1:`) that match identically between server HTML and client hydration.

```mermaid
flowchart LR
    S["Server Render (Tree Path 0 -> 1)"] -->|":r0:"| H["HTML: <input id=':r0:' />"]
    H -->|"Hydration Parity"| C["Client Hydration (Same Path 0 -> 1)"]
    C -->|":r0:"| M["Exact Match (Zero Mismatch)"]
```

In our layered architecture:
- **`ui/`** components call `useId()` directly—it is a pure, presentational accessibility primitive with zero business logic or external side effects.
- **Never** use `useId()` for React list `key` props (keys must come from `domain/` entity IDs).

---

## 2. Key Mechanics & Architecture

```ts
const id = useId(); // e.g. ":r0:"
const inputId = `${id}-input`;
const errorId = `${id}-error`;
```

Call `useId()` **once** per component and derive suffixes (`${id}-input`, `${id}-hint`, `${id}-error`) rather than calling `useId()` multiple times.

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Render phase (synchronous, pure tree-context lookup) |
| **Batching Semantics** | Triggers zero state updates or re-renders; returns the same string every render |
| **StrictMode Behavior** | Double-render in dev returns the exact same deterministic ID |
| **React Compiler Impact** | Treated as a stable value; derived template strings and JSX are auto-memoized |

---

## 3. Real-World Code Examples

### Example 1: Layered `ui/FormFieldView.tsx` with `useId`

Presentational `ui/` components own their internal DOM IDs via `useId` while receiving `value`, `error`, and `onChange` as plain props from `model/`.

```tsx
// ui/FormFieldView.tsx (Purely presentational — props in, events out)
import { useId } from 'react';

interface FormFieldViewProps {
  label: string;
  value: string;
  onChange: (value: string) => void;
  hint?: string;
  error?: string;
}

export function FormFieldView({ label, value, onChange, hint, error }: FormFieldViewProps) {
  const baseId = useId();
  const inputId = `${baseId}-input`;
  const hintId = `${baseId}-hint`;
  const errorId = `${baseId}-error`;

  const describedBy = [hint ? hintId : null, error ? errorId : null].filter(Boolean).join(' ') || undefined;

  return (
    <div className="flex flex-col gap-1">
      <label htmlFor={inputId} className="text-sm font-medium">{label}</label>
      <input
        id={inputId}
        value={value}
        onChange={(e) => onChange(e.target.value)}
        aria-invalid={Boolean(error)}
        aria-describedby={describedBy}
      />
      {hint && <p id={hintId} className="text-xs text-zinc-500">{hint}</p>}
      {error && <span id={errorId} role="alert" className="text-xs text-red-600">{error}</span>}
    </div>
  );
}
```

### Example 2: Multi-App Micro-Frontend Prefixing (`identifierPrefix`)

When two independent React roots share one document, configure `identifierPrefix` to prevent ID collisions:

```tsx
import { createRoot } from 'react-dom/client';

createRoot(document.getElementById('cart-root')!, { identifierPrefix: 'cart-' }).render(<CartApp />);
createRoot(document.getElementById('nav-root')!, { identifierPrefix: 'nav-' }).render(<NavApp />);
// Generates ":cart-r0:" and ":nav-r0:" respectively
```

### Example 3: Failure Mode — Using `useId` for List `key` Props

```tsx
// ❌ BAD: Keys must track data identity, not render call-site position
function BadList({ items }: { items: { name: string }[] }) {
  const baseId = useId();
  return <ul>{items.map((item, i) => <li key={`${baseId}-${i}`}>{item.name}</li>)}</ul>;
}

// ✅ GOOD: Use persistent entity IDs from domain/ for keys; useId only for DOM aria-labelledby
function GoodList({ items }: { items: { id: string; name: string }[] }) {
  const headingId = useId();
  return (
    <section aria-labelledby={headingId}>
      <h3 id={headingId}>Team Members</h3>
      <ul>{items.map((item) => <li key={item.id}>{item.name}</li>)}</ul>
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `useId()` for React `key` props** | `useId` identifies the component slot, not data items; breaks list reordering/state. | Use stable entity IDs (`item.id`) from your `domain/` model. |
| **Using `document.querySelector('#' + id)` directly** | Colons in `:r0:` are CSS pseudo-class syntax and throw `SyntaxError`. | Use `CSS.escape(id)`, `[id="${id}"]`, or a `useRef` instead. |
| **Calling `useId()` 5 times in one component** | Unnecessary hook slots for one widget. | Call `useId()` once and append suffixes (`${id}-label`, `${id}-panel`). |
| **Hardcoding `id="email"` in reusable `ui/` primitives** | Rendering the component twice creates duplicate DOM IDs, breaking `<label>` clicks. | Always generate internal linkage IDs with `useId()`. |
| **Calling `useId()` conditionally or inside `.map()`** | Violates Rules of Hooks and shifts Fiber hook indices. | Call `useId()` once at the top level and derive `${baseId}-${item.id}`. |
| **Putting `useId()` inside `domain/` mappers** | `domain/` must stay pure TypeScript with zero React imports. | Keep `useId()` strictly in `ui/` components. |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`, `useId()` reads the current Fiber's `treeContext`—a compact bitfield representing the path of child slots from the root Fiber down to the current component:
1. Each branch or multi-child level shifts and encodes the child slot index into a 32-bit integer (`treeContext.id`).
2. `useId()` converts that bit-path into a base-32 string (`0-9`, `a-v`) wrapped in colons (`:r0:`, `:R1a:`), prepending `identifierPrefix` if configured on the root.
3. Because both `react-dom/server` and client hydration perform the exact same deterministic depth-first traversal, both environments compute the identical bit-path without shared mutable counters.

---

## 6. Performance, Bundling & React Compiler

- **Negligible Runtime Cost**: `useId()` performs only a fast bitwise read and string formatting on mount; on updates it returns the cached string.
- **Zero Bundle Overhead**: Built into core `react` (works in both Client and Server Components).
- **React Compiler 1.0**: Recognizes `useId()` as pure and deterministic, safely memoizing derived `${id}-*` strings and JSX trees.

---

## 7. Accessibility (a11y) & Usability

`useId()` directly enables WAI-ARIA 1.2 compliance across reusable `ui/` primitives:
- **Forms**: `<label htmlFor={inputId}>` + `aria-describedby` + `aria-errormessage` ensure screen readers announce labels, hints, and validation errors together.
- **Composite Widgets**: Tabs (`role="tab"` with `aria-controls` -> `role="tabpanel"` with `aria-labelledby`), Accordions, and Comboboxes (`aria-activedescendant`) require globally unique IDs when multiple instances appear on one page.

---

## 8. Testing & Verification Patterns

Never assert against React's internal `:r0:` format (which shifts when wrapper components change). Assert **accessible relationships** using `@testing-library/react`:

```tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { FormFieldView } from './FormFieldView';

describe('FormFieldView', () => {
  it('links label, input, and error alert via useId', () => {
    render(<FormFieldView label="Email" value="" onChange={() => {}} error="Required" />);
    const input = screen.getByLabelText('Email');
    const alert = screen.getByRole('alert');

    expect(input).toHaveAttribute('aria-invalid', 'true');
    expect(input.getAttribute('aria-describedby')).toBe(alert.id);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useId` did not exist; teams used global counters or `lodash.uniqueId`, breaking SSR. | Replace manual counters with `useId` upon upgrading. |
| **React 18** | Introduced `useId()` with streaming SSR parity and `identifierPrefix`. | Configure `identifierPrefix` for micro-frontends sharing one page. |
| **React 19** | Standard across Client Components, SSR, and React Server Components (RSC). | Combine with `ref` as a regular prop and React 19 form Actions. |

---

## 10. Security & Hardening

- **Avoid CSS Selector Injection**: If integrating a third-party DOM library that queries by ID, always escape with `CSS.escape(id)` or use `ref` directly instead of `querySelector`.
- **Micro-Frontend Isolation**: Always set distinct `identifierPrefix` values per mounted React root so one micro-frontend's ARIA/label IDs cannot accidentally target another's DOM elements.

---

## 11. Real-World Case Study

**Scenario**: A financial table rendered 200 expandable rows, each with a hardcoded `id="row-details"` on its detail panel—causing screen readers and `aria-controls` to always announce the *first* row's details.
- **Layered Fix**:
  1. `ui/TradeRowView.tsx` calls `const rowId = useId()` once per row component and binds `triggerId = \`${rowId}-trigger\`` and `detailsId = \`${rowId}-details\``.
  2. `model/useTradeTableViewModel.ts` manages which `trade.id` rows are expanded.
  - Result: Every row has unique, SSR-safe ARIA linkages (`aria-expanded`, `aria-controls`, `aria-labelledby`) with zero `model/` or `domain/` coupling.

---

## 12. Interview Q&A

<details>
<summary>1. Why can't we use an incrementing counter (`let nextId = 0`) instead of `useId`?</summary>

Global counters fail in SSR and concurrent rendering: concurrent server requests share module state, and React 18+ selective/streaming hydration can hydrate components in a different order than the server rendered them, producing mismatched IDs and hydration errors.
</details>

<details>
<summary>2. Why should you NOT use `useId` for React list `key` props?</summary>

List `key`s must uniquely identify **data items** across insertions, deletions, and reordering. `useId` identifies a **component's position in the render tree**, not the identity of items in an array. Always use stable IDs from your data (`item.id`).
</details>

<details>
<summary>3. Why do `useId` strings start and end with colons (`:r0:`)?</summary>

Colons prevent collisions with developer-authored HTML IDs and intentionally make the string invalid in unescaped `document.querySelector('#:r0:')` calls, nudging developers to use React `ref`s or `CSS.escape()` instead of raw selector strings.
</details>

<details>
<summary>4. Should you call `useId` multiple times in one component for multiple elements?</summary>

No. Call `useId()` once (`const baseId = useId()`) and append descriptive suffixes (`${baseId}-input`, `${baseId}-hint`, `${baseId}-error`). It is cleaner and allocates only one hook slot.
</details>

<details>
<summary>5. How do you prevent ID collisions when mounting multiple React apps on one HTML page?</summary>

Pass `{ identifierPrefix: 'my-app-' }` to `createRoot(container, { identifierPrefix })` or `hydrateRoot(...)` for each mounted React root.
</details>

<details>
<summary>6. Does `useId` work in React Server Components (RSC)?</summary>

Yes. `useId()` is supported in both Server Components and Client Components, producing deterministic IDs across the RSC payload and client hydration.
</details>

<details>
<summary>7. Does `useId` trigger re-renders?</summary>

No. `useId()` is a synchronous, pure lookup against the Fiber's `treeContext` during render and holds no mutable state.
</details>

<details>
<summary>8. How should you test components that use `useId`?</summary>

Avoid asserting hardcoded `:r0:` strings. Instead, use Testing Library's accessible queries (`getByLabelText`, `getByRole`) and verify that `input.getAttribute('aria-describedby')` contains the rendered hint/error element's `id`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Accessible Switch with `useId` and `aria-labelledby`</summary>

Build a `SwitchView` component in `ui/` that links a visible `<span>` label to a `<button role="switch">` using `useId()`.

```tsx
import { useId } from 'react';

export function SwitchView({ label, checked, onToggle }: { label: string; checked: boolean; onToggle: () => void }) {
  const labelId = `${useId()}-label`;
  return (
    <div className="flex items-center gap-2">
      <span id={labelId}>{label}</span>
      <button type="button" role="switch" aria-checked={checked} aria-labelledby={labelId} onClick={onToggle}>
        {checked ? 'On' : 'Off'}
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fieldset Group with `useId`</summary>

Link a `<fieldset>` and `<legend>` with two `<select>` controls (Month and Year) using a single `useId()` call.

```tsx
import { useId } from 'react';

export function ExpiryGroupView() {
  const id = useId();
  return (
    <fieldset aria-labelledby={`${id}-legend`}>
      <legend id={`${id}-legend`}>Expiration Date</legend>
      <label htmlFor={`${id}-month`}>Month</label>
      <select id={`${id}-month`}><option value="01">01</option><option value="12">12</option></select>
      <label htmlFor={`${id}-year`}>Year</label>
      <select id={`${id}-year`}><option value="2026">2026</option><option value="2027">2027</option></select>
    </fieldset>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Accessible Accordion `ui/` Primitive</summary>

Create an `AccordionView` accepting `sections`, `openIndex`, and `onToggleIndex` props, linking each header button (`aria-controls`) to its region (`aria-labelledby`) via one `useId()`.

```tsx
import { useId } from 'react';

export function AccordionView({
  sections,
  openIndex,
  onToggle,
}: {
  sections: { id: string; title: string; body: string }[];
  openIndex: number | null;
  onToggle: (idx: number) => void;
}) {
  const baseId = useId();
  return (
    <div>
      {sections.map((sec, idx) => {
        const btnId = `${baseId}-btn-${sec.id}`;
        const panelId = `${baseId}-panel-${sec.id}`;
        const isOpen = openIndex === idx;
        return (
          <div key={sec.id}>
            <h3>
              <button id={btnId} type="button" aria-expanded={isOpen} aria-controls={panelId} onClick={() => onToggle(idx)}>
                {sec.title}
              </button>
            </h3>
            <div id={panelId} role="region" aria-labelledby={btnId} hidden={!isOpen}>{sec.body}</div>
          </div>
        );
      })}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Combobox with `aria-activedescendant`</summary>

Build a `ComboboxView` where an `<input role="combobox">` tracks the active option ID (`${baseId}-opt-${activeId}`) via `aria-activedescendant`.

```tsx
import { useId } from 'react';

export function ComboboxView({
  options,
  activeId,
  query,
  onQueryChange,
}: {
  options: { id: string; label: string }[];
  activeId: string;
  query: string;
  onQueryChange: (q: string) => void;
}) {
  const baseId = useId();
  const listboxId = `${baseId}-listbox`;
  return (
    <div>
      <input
        role="combobox"
        aria-expanded="true"
        aria-controls={listboxId}
        aria-activedescendant={`${baseId}-opt-${activeId}`}
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
      />
      <ul id={listboxId} role="listbox">
        {options.map((o) => (
          <li key={o.id} id={`${baseId}-opt-${o.id}`} role="option" aria-selected={o.id === activeId}>
            {o.label}
          </li>
        ))}
      </ul>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): WAI-ARIA Tabs with `useId` and Keyboard Arrow Support</summary>

Implement `TabsView` linking each `role="tab"` and `role="tabpanel"` via `useId()`, supporting `ArrowRight`/`ArrowLeft` focus movement.

```tsx
import { useId } from 'react';

export function TabsView({
  tabs,
  activeId,
  onSelect,
}: {
  tabs: { id: string; label: string; content: string }[];
  activeId: string;
  onSelect: (id: string) => void;
}) {
  const baseId = useId();
  return (
    <div>
      <div role="tablist">
        {tabs.map((t, i) => (
          <button
            key={t.id}
            id={`${baseId}-tab-${t.id}`}
            role="tab"
            type="button"
            aria-selected={t.id === activeId}
            aria-controls={`${baseId}-panel-${t.id}`}
            tabIndex={t.id === activeId ? 0 : -1}
            onClick={() => onSelect(t.id)}
            onKeyDown={(e) => {
              if (e.key === 'ArrowRight') onSelect(tabs[(i + 1) % tabs.length].id);
              if (e.key === 'ArrowLeft') onSelect(tabs[(i - 1 + tabs.length) % tabs.length].id);
            }}
          >
            {t.label}
          </button>
        ))}
      </div>
      {tabs.map((t) => (
        <div
          key={t.id}
          id={`${baseId}-panel-${t.id}`}
          role="tabpanel"
          aria-labelledby={`${baseId}-tab-${t.id}`}
          hidden={t.id !== activeId}
        >
          {t.content}
        </div>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Accessible Dialog with Dynamic `aria-labelledby` & `aria-describedby`</summary>

Create a `DialogView` using `<dialog>` (or `role="dialog" aria-modal="true"`) that links its title and description via `useId()`.

```tsx
import { useId, type ReactNode } from 'react';

export function DialogView({
  isOpen,
  title,
  description,
  onClose,
  children,
}: {
  isOpen: boolean;
  title: string;
  description: string;
  onClose: () => void;
  children: ReactNode;
}) {
  const baseId = useId();
  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true" aria-labelledby={`${baseId}-title`} aria-describedby={`${baseId}-desc`}>
      <h2 id={`${baseId}-title`}>{title}</h2>
      <p id={`${baseId}-desc`}>{description}</p>
      {children}
      <button type="button" onClick={onClose}>Close</button>
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Hook Recipes](./10-hook-recipes.md) | [Module Index](./README.md) | [Next: useSyncExternalStore →](./12-useSyncExternalStore.md)
