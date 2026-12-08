# Rendering

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (Concurrent render tree + React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 automatically memoizes pure render subtrees and eliminates manual `React.memo` boilerplate in most components.

---

## 1. Concept Overview

In React, **rendering** means **React calling your component functions** to compute what should appear on screen—it does *not* mean painting pixels or mutating the DOM. Updating the screen follows a strict three-step pipeline:

```text
Trigger (Initial mount / State update)
   │
   ▼
Render (Call component functions recursively -> produce React Element tree)
   │
   ▼
Commit (Apply minimal diff to real DOM) ──> Browser Paint
```

Think of React as a restaurant: a **trigger** places the order, **rendering** is the kitchen preparing the dish description, and **committing** is serving it to the table.

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Pure computation** in `domain/` and **presentational JSX** in `ui/` both run during the **Render** phase and must be 100% pure.
- **State triggers** originate from event handlers or effects in `model/`.

---

## 2. Key Mechanics & Architecture

### The Three Steps

1. **Trigger**: Either the initial `createRoot(el).render(<App />)` or a state setter (`setState` / `dispatch`) / consumed Context update.
2. **Render**: React calls the root (on mount) or the updated component (on re-render) and **recursively calls every child component it returns**, producing a tree of plain React elements. Zero DOM mutations happen here.
3. **Commit**: On mount, React appends all DOM nodes (`appendChild`). On re-render, React computes the minimal DOM mutations required so the DOM matches the latest render output—leaving unchanged nodes untouched.

### Why a Component Re-renders

A component re-renders only when:
1. **Its own state** (`useState` / `useReducer`) changes.
2. **Its parent re-renders** (default recursive cascade).
3. **A Context it consumes** changes (`use(MyContext)` / `useContext`).

Changing a plain variable or a `useRef` value **never** triggers a render.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Component bodies run in the **Render** phase (pure, interruptible); DOM updates occur in the **Commit** phase. |
| **Batching Semantics** | Multiple triggers in one tick coalesce into one Render + Commit pass. |
| **StrictMode Behavior** | Component render bodies execute **twice** in development to expose impure mutations (`global++`, `Math.random()`). |
| **React Compiler Impact** | React Compiler 1.0 automatically skips re-executing child JSX subtrees whose props did not change, replacing manual `React.memo`. |

---

## 3. Real-World Code Examples

### Example 1: Minimal DOM Commit on Re-render (Basic)

```tsx
export function ClockView({ time }: { time: string }) {
  return (
    <>
      <h1>Server Clock</h1>
      <p>{time}</p>
    </>
  );
}
```
When `time` updates every second, React calls `ClockView`, diffs the output, and updates **only** the text node inside `<p>`; the `<h1>` DOM node is untouched.

### Example 2: Purity Violation vs. Pure Render (Failure Mode & Fix)

```tsx
// ❌ BAD: Mutating external variable during render breaks StrictMode & concurrent rendering
let runningTotal = 0;
export function ImpureItem({ price }: { price: number }) {
  runningTotal += price;
  return <li>{price} (Total: {runningTotal})</li>;
}

// ✅ GOOD: Pure calculation from props
export function PureCartSummary({ items }: { items: readonly { id: string; price: number }[] }) {
  const total = items.reduce((sum, item) => sum + item.price, 0);
  return <p>Total: ${total.toFixed(2)}</p>;
}
```

### Example 3: Composition (`children`) to Prevent Unnecessary Child Re-renders

```tsx
import { useState, type ReactNode } from 'react';

function ExpensiveChart() {
  console.log('ExpensiveChart rendered');
  return <div>Heavy SVG Chart</div>;
}

function ColorWrapper({ children }: { children: ReactNode }) {
  const [color, setColor] = useState('black');
  return (
    <div style={{ color }}>
      <button type="button" onClick={() => setColor((c) => (c === 'black' ? 'blue' : 'black'))}>
        Toggle Color
      </button>
      {/* `children` element reference was created by Parent, so it does NOT re-render here! */}
      {children}
    </div>
  );
}

export function Dashboard() {
  return (
    <ColorWrapper>
      <ExpensiveChart />
    </ColorWrapper>
  );
}
```
Output (after clicking "Toggle Color" once):
```text
ExpensiveChart rendered
```
(`ExpensiveChart` logs only on initial mount, not on color toggles.)

### Example 4: Layered Pure Rendering (`domain/` + `model/` + `ui/`)

```ts
// features/invoice/domain/invoiceRules.ts
export interface LineItem {
  readonly id: string;
  readonly label: string;
  readonly amount: number;
}

export function calculateSubtotal(items: readonly LineItem[]): number {
  return items.reduce((sum, item) => sum + item.amount, 0);
}
```

```ts
// features/invoice/model/useInvoiceViewModel.ts
import { useState } from 'react';
import { calculateSubtotal, type LineItem } from '../domain/invoiceRules';

export function useInvoiceViewModel(initialItems: LineItem[]) {
  const [items, setItems] = useState<LineItem[]>(initialItems);
  const subtotal = calculateSubtotal(items);

  const addItem = (label: string, amount: number) => {
    setItems((prev) => [...prev, { id: crypto.randomUUID(), label, amount }]);
  };

  return { items, subtotal, onAddItem: addItem };
}
```

```tsx
// features/invoice/ui/InvoiceView.tsx (Presentational ONLY)
import type { LineItem } from '../domain/invoiceRules';

export interface InvoiceViewProps {
  items: readonly LineItem[];
  subtotal: number;
  onAddFee: () => void;
}

export function InvoiceView({ items, subtotal, onAddFee }: InvoiceViewProps) {
  return (
    <section aria-label="Invoice">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            {item.label}: ${item.amount.toFixed(2)}
          </li>
        ))}
      </ul>
      <p>Subtotal: ${subtotal.toFixed(2)}</p>
      <button type="button" onClick={onAddFee}>
        Add $10 Fee
      </button>
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Confusing "render" with "DOM update" | Rendering only computes React elements; Commit updates the DOM | Do not read DOM measurements during render; use `useLayoutEffect` or event handlers |
| Side effects in component body (`fetch()`, `localStorage.setItem()`, `document.title = ...`) | Render may run multiple times, out of order, or be discarded | Move user-triggered effects to event handlers and sync effects to `useEffect` |
| Calling `Math.random()` or `Date.now()` directly in JSX | Produces non-deterministic output across StrictMode / concurrent renders | Generate IDs/timestamps in event handlers, `useId()`, or `useState` initializers |
| Mutating props or external arrays during render | Violates purity and corrupts previous render snapshots | Create local derived values or copy arrays before transforming |
| Prematurely wrapping every component in `React.memo` | Adds complexity and breaks if inline props aren't memoized | Move state down, use `children` composition, or rely on React Compiler 1.0 |
| Calling `api/` or `state/` directly inside `ui/` render bodies | Couples pure UI rendering to side effects and external stores | Keep `ui/` pure (props in, events out) and orchestrate in `model/` |

---

## 5. React Internals: Beneath the Abstraction

- **Reconciliation & Fiber**: During Render, React walks the **Work-In-Progress (WIP)** Fiber tree, calling each component function to obtain its child React elements and matching them against the **Current** Fiber tree by `type` and `key`.
- **Bailout Optimization**: If a Fiber's `pendingProps === current.memoizedProps` (for example, `children` passed from a non-re-rendering parent) and it has no pending state/context updates, React **bails out** (`bailoutOnAlreadyFinishedWork`) and skips rendering that entire subtree.
- **Commit Mutation List**: Only Fibers tagged with `Update`, `Placement`, or `Deletion` flags are visited during the Commit phase.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Transforms component functions at build time into fine-grained memoization blocks (`$ = _c(N)`), automatically caching JSX elements and callbacks when inputs haven't changed.
- **Move state down**: Isolating fast-changing state (like hover/input state) in a small leaf `model/` + `ui/` pair prevents parent subtrees from entering the render loop at all.
- **Measure first**: Use React DevTools Profiler ("Why did this render?") or React 19.2+ Performance Tracks in Chrome DevTools before hand-optimizing.

---

## 7. Accessibility (a11y) & Usability

- **Focus preservation across re-renders**: Because React commits only minimal DOM diffs when component type and `key` stay the same, focused `<input>` or `<button>` elements retain keyboard focus naturally across re-renders.
- **Dynamic updates**: Use `aria-live="polite"` on summary totals (like `Subtotal: $...`) when updates occur asynchronously or from external triggers.

---

## 8. Testing & Verification Patterns

### UI Purity & Minimal Props Test

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { InvoiceView } from './InvoiceView';

describe('InvoiceView', () => {
  it('renders items, subtotal, and emits onAddFee', async () => {
    const onAddFee = vi.fn();
    render(
      <InvoiceView
        items={[{ id: '1', label: 'Hosting', amount: 25 }]}
        subtotal={25}
        onAddFee={onAddFee}
      />
    );
    expect(screen.getByText('Subtotal: $25.00')).toBeInTheDocument();
    await userEvent.click(screen.getByRole('button', { name: /add \$10 fee/i }));
    expect(onAddFee).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Synchronous render tree; manual `React.memo`, `useMemo`, `useCallback` | Re-renders blocked the main thread until completion |
| **React 18** | Concurrent interruptible rendering (`startTransition`, `useDeferredValue`) | Impure render bodies became far more visible because renders can pause/restart |
| **React 19.0–19.3** | React Compiler 1.0 GA + React 19.2 Performance Tracks | Compiler auto-memoizes pure components; impure renders fail Compiler ESLint rules |

---

## 10. Security & Hardening

- **Pure rendering prevents injection drift**: Never assemble raw HTML strings (`dangerouslySetInnerHTML`) inside render from unvalidated props; let React's JSX text escaping protect rendered output.
- **Deterministic IDs**: Use `useId()` for accessibility `id` / `aria-labelledby` attributes instead of `Math.random()`, preventing hydration mismatches in SSR.

---

## 11. Real-World Case Study

A real-time telemetry table suffered 120ms frame drops whenever a sidebar filter panel toggled open. Profiling revealed the sidebar's `isOpen` state lived in the root `<Dashboard />`, causing 500 table rows to re-render on every toggle. Moving `isOpen` into a dedicated `SidebarContainer` (colocated state) and passing the table via `children` composition cut toggle render time from 120ms to 0.8ms—with zero `React.memo` needed.

---

## 12. Interview Q&A

<details>
<summary>1. What does "rendering" mean in React, and how is it different from committing?</summary>

Rendering is React calling your component functions to produce a description of the UI (React elements). Committing is React applying the minimal diff of those descriptions to the real DOM.

</details>

<details>
<summary>2. What are the three reasons a React component re-renders?</summary>

1) Its own state changes, 2) its parent re-renders (default cascade), or 3) a Context value it consumes changes.

</details>

<details>
<summary>3. If a parent re-renders, why does passing a child via `children` prop skip re-rendering that child?</summary>

Because the `<ExpensiveChild />` React element was created by the grandparent, not the parent. When the parent's state changes, `props.children` has the exact same object reference (`===`), so React bails out of re-rendering it.

</details>

<details>
<summary>4. Why must React component functions be pure?</summary>

React may call a component multiple times (e.g., StrictMode in dev, or interrupted concurrent renders) or discard a render without committing. Side effects or external mutations during render cause bugs, memory leaks, and inconsistent UI.

</details>

<details>
<summary>5. Does mutating a `useRef` value trigger a re-render?</summary>

No. `useRef` is a mutable container `{ current }` that persists across renders without notifying React to schedule a render.

</details>

<details>
<summary>6. If a component re-renders and returns the exact same JSX, does React touch the DOM?</summary>

No. During reconciliation, React sees no differences between the previous and new Fiber output and skips DOM mutations for those nodes.

</details>

<details>
<summary>7. How does React Compiler 1.0 change how we think about re-renders?</summary>

React Compiler 1.0 automatically memoizes component outputs, values, and callbacks at build time based on static data-flow analysis, making manual `React.memo`, `useMemo`, and `useCallback` unnecessary in most idiomatic code.

</details>

<details>
<summary>8. Where should side effects go if they cannot run during render?</summary>

User-initiated side effects belong in event handlers (wired through `model/`), and synchronization with external systems belongs in `useEffect` (run after Commit).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Spot the Render Impurity</summary>

Identify and fix the purity bug:
```tsx
function Badge({ label }: { label: string }) {
  document.title = label; // ❌ Side effect during render
  return <span>{label}</span>;
}
```

```tsx
// Solution: synchronize external DOM title in useEffect (or React 19 <title> tag)
import { useEffect } from 'react';

function Badge({ label }: { label: string }) {
  useEffect(() => {
    document.title = label;
  }, [label]);
  return <span>{label}</span>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Explain DOM Diffing</summary>

In `<section><h1>Title</h1><p>{count}</p></section>`, which DOM node is mutated when `count` changes from `0` to `1`?

**Answer:** Only the text node inside `<p>`. The `<section>` and `<h1>` DOM nodes are preserved untouched.

</details>

<details>
<summary>Exercise 3 (Medium): Optimize via `children` Composition</summary>

Refactor `<App />` so typing in the search input does not re-render `<HeavyMap />` without using `React.memo`.

```tsx
// Solution
function SearchShell({ children }: { children: React.ReactNode }) {
  const [query, setQuery] = useState('');
  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {children}
    </div>
  );
}

export function App() {
  return (
    <SearchShell>
      <HeavyMap />
    </SearchShell>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Deterministic Accessibility IDs</summary>

Replace `const id = 'field-' + Math.random()` inside render with a pure React primitive.

```tsx
// Solution
import { useId } from 'react';

export function LabeledInput({ label }: { label: string }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Layered Pure View + Render Counter Test</summary>

Write a Vitest test proving that passing the same `children` element reference prevents child re-renders when a wrapper's state updates.

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { useState, type ReactNode } from 'react';
import { describe, it, expect, vi } from 'vitest';

function Child({ spy }: { spy: () => void }) {
  spy();
  return <span>Static Child</span>;
}

function Wrapper({ children }: { children: ReactNode }) {
  const [n, setN] = useState(0);
  return (
    <div>
      <button type="button" onClick={() => setN((x) => x + 1)}>N: {n}</button>
      {children}
    </div>
  );
}

describe('Composition bailout', () => {
  it('does not re-render children when Wrapper state updates', async () => {
    const spy = vi.fn();
    render(<Wrapper><Child spy={spy} /></Wrapper>);
    expect(spy).toHaveBeenCalledTimes(1);
    await userEvent.click(screen.getByRole('button'));
    expect(spy).toHaveBeenCalledTimes(1);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Separate Impure Logger into `model/`</summary>

Move a render-body `analytics.track()` call out of `ui/CheckoutButtonView.tsx` into a proper `model/` handler.

```tsx
// model/useCheckoutButtonViewModel.ts
export function useCheckoutButtonViewModel(track: (event: string) => void, onPay: () => void) {
  const handlePay = () => {
    track('checkout_clicked');
    onPay();
  };
  return { onPay: handlePay };
}

// ui/CheckoutButtonView.tsx
export function CheckoutButtonView({ onPay }: { onPay: () => void }) {
  return <button type="button" onClick={onPay}>Pay Now</button>;
}
```

</details>

---

**Navigation:** [← Previous: State Structure and Lifting](./02-state-structure-and-lifting.md) | [Module Index](./README.md) | [Next: Component Lifecycle →](./04-component-lifecycle.md)
