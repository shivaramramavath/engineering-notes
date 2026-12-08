# Component Purity and Side Effects

- **Topic**: `01-fundamentals`
- **React version**: React 19+ (StrictMode double-render, Concurrent rendering, React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Component purity is the foundational contract required by React Compiler 1.0; purity violations are flagged by `eslint-plugin-react-hooks` (`^7.1.1`).

---

## 1. Concept Overview

In React, rendering follows the mathematical contract:

$$\text{UI} = f(\text{State}, \text{Props})$$

A **pure component** obeys two strict rules:
1. **Same inputs, same output**: Given identical props, state, and context, it always returns the same JSX.
2. **No external mutations during render**: It never modifies objects, arrays, module variables, or DOM state that existed before render started.

Because React's Concurrent Scheduler can pause, abort, or re-run a render at any time, side effects (HTTP calls, analytics, `document.title`, storage writes) must **never** run in the render body. They belong in **event handlers / React 19 Actions** or **`useEffect`** (after commit).

```mermaid
flowchart LR
  Render["Render Phase (ui/ & pure domain/)"] -- "Pure JSX only" --> Commit["Commit Phase (DOM Updated)"]
  Commit --> Effects["useEffect / External Sync (model/)"]
  User["User Interaction"] --> Handlers["Event Handlers / Actions (model/ -> api/)"]
```

In our layered architecture:
- **`domain/`** is 100% pure TypeScript (zero side effects, zero DOM).
- **`ui/`** is pure JSX rendering (`props` in, events out).
- **`model/`** isolates side effects inside event handlers, React 19 Actions, and `useEffect`.

---

## 2. Key Mechanics & Architecture

### Permitted vs Forbidden Actions

| Action | Inside Render Body | Inside Event Handler / Action | Inside `useEffect` |
| :--- | :---: | :---: | :---: |
| Calculating derived data from props | **Allowed (Pure)** | Allowed | Anti-pattern (extra render) |
| Mutating an array/object created *in* that render | **Allowed (Local mutation)** | Allowed | Allowed |
| Mutating props, parent state, or module globals | **Forbidden** | Allowed (via `setState`) | Allowed (via `setState`) |
| Calling `api/` (`fetch`) or writing `localStorage` | **Forbidden** | **Allowed (Idiomatic)** | Allowed (subscriptions/sync) |
| Mutating browser DOM (`document.title = ...`) | **Forbidden** | Allowed | **Allowed (Idiomatic)** |
| Reading `Date.now()` or `Math.random()` | **Forbidden (Impure)** | Allowed | Allowed |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Render must be pure; side effects execute in Event Phase or Post-Commit (`useEffect`) |
| **Batching Semantics** | Pure derived calculations run once per batched render; `useEffect` derived state triggers an extra render |
| **StrictMode Behavior** | Intentionally double-invokes component render functions in dev to expose impure mutations |
| **React Compiler Impact** | Compiler 1.0 relies on purity to auto-memoize values/JSX; impure renders break cached memo slots |

---

## 3. Real-World Code Examples

### Example 1: Impure Render Bug vs Pure Props (`ui/`)
```tsx
// BAD: Mutates module-level variable; StrictMode renders Guest #2, Guest #4!
let guestCount = 0;

export function BadCup() {
  guestCount = guestCount + 1;
  return <h2>Tea cup for guest #{guestCount}</h2>;
}

// GOOD: Deterministic pure component
export function GoodCup({ guestNumber }: { guestNumber: number }) {
  return <h2>Tea cup for guest #{guestNumber}</h2>;
}
```
Output in StrictMode development:
```text
BadCup:  Guest #2, Guest #4 (non-deterministic!)
GoodCup: Guest #1, Guest #2 (deterministic)
```

### Example 2: Local Mutation Is Pure vs Prop Mutation Bug
```tsx
// PURE: `cups` is created and mutated strictly within this single render call
export function CupList({ count }: { count: number }) {
  const cups = [];
  for (let i = 1; i <= count; i++) {
    cups.push(<span key={i}>Cup #{i} </span>);
  }
  return <div>{cups}</div>;
}

// BAD vs GOOD prop handling
export function GoodProfile({ user }: { user: { name: string; roles: readonly string[] } }) {
  // Never call user.roles.push('viewer') — derive a new array instead
  const allRoles = [...user.roles, 'viewer'];
  return <div>Roles: {allRoles.join(', ')}</div>;
}
```

### Example 3: Pure Derived State vs Redundant `useEffect`
```tsx
import { useState } from 'react';

// IDIOMATIC: Compute filtered items synchronously during render (1 render pass, 0 effects)
export function FastFilter({ items }: { items: readonly string[] }) {
  const [query, setQuery] = useState('');
  const filteredItems = items.filter((item) =>
    item.toLowerCase().includes(query.toLowerCase()),
  );

  return (
    <div>
      <input
        aria-label="Filter items"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />
      <ul>
        {filteredItems.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Example 4: Layered Event-Driven Side Effect (`domain/` + `api/` + `model/` + `ui/`)
```ts
// src/features/cart/domain/pricingRules.ts (Pure TS)
export function calculateDiscountedTotal(price: number, discountApplied: boolean): number {
  return discountApplied ? price * 0.9 : price;
}
```

```ts
// src/features/cart/api/analyticsApi.ts (Interface + Fake)
export interface AnalyticsClient {
  trackCouponApplied(newTotal: number): void;
}

export const fakeAnalyticsClient: AnalyticsClient = {
  trackCouponApplied(newTotal) {
    console.log(`Coupon tracked. New total: $${newTotal.toFixed(2)}`);
  },
};
```

```ts
// src/features/cart/model/useCartSummaryModel.ts
import { useState } from 'react';
import { calculateDiscountedTotal } from '../domain/pricingRules';
import type { AnalyticsClient } from '../api/analyticsApi';

export function useCartSummaryModel(price: number, analytics: AnalyticsClient) {
  const [discountApplied, setDiscountApplied] = useState(false);
  const finalPrice = calculateDiscountedTotal(price, discountApplied);

  function handleApplyDiscount() {
    setDiscountApplied(true);
    analytics.trackCouponApplied(calculateDiscountedTotal(price, true));
  }

  return {
    finalPrice,
    discountApplied,
    onApplyDiscount: handleApplyDiscount,
  };
}
```

```tsx
// src/features/cart/ui/CartSummaryView.tsx (Pure UI — zero side effects, zero domain/api imports)
interface CartSummaryViewProps {
  finalPrice: number;
  discountApplied: boolean;
  onApplyDiscount: () => void;
}

export function CartSummaryView({
  finalPrice,
  discountApplied,
  onApplyDiscount,
}: CartSummaryViewProps) {
  return (
    <div>
      <p>Total: ${finalPrice.toFixed(2)}</p>
      <button type="button" disabled={discountApplied} onClick={onApplyDiscount}>
        {discountApplied ? '10% Coupon Applied' : 'Apply 10% Coupon'}
      </button>
    </div>
  );
}
```
Output when clicking "Apply 10% Coupon" on a `$100` cart:
```text
Coupon tracked. New total: $90.00
UI updates: Total: $90.00
```

### Example 5: Failure Mode & Fix — Unconditional `setState` in Render
```tsx
// BAD: Unconditional setState during render causes "Too many re-renders" crash
// function BadSync({ value }: { value: number }) {
//   const [cached, setCached] = useState(0);
//   if (cached !== value) setCached(value);
//   return <span>{cached}</span>;
// }

// GOOD: Derive directly from props — zero state needed
export function GoodSync({ value }: { value: number }) {
  return <span>{value}</span>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `Math.random()` or `Date.now()` in render | Non-deterministic output breaks SSR hydration and Compiler caching | Pass IDs/timestamps via props or use `useId()` |
| Mutating arrays in-place (`items.sort()`, `items.reverse()`) | Mutates props/state directly, bypassing reference equality checks | Use `items.toSorted()` / `items.toReversed()` or spread copy `[...items]` |
| Calling `fetch()` directly in component body | Fires unbounded network requests on every render pass | Fetch via `api/` in React 19 Actions, `useEffect`, or TanStack Query in `model/` |
| Writing `document.title` or `localStorage` during render | Executes before commit and fails under concurrent/SSR rendering | Move DOM/storage writes into `useEffect` or event handlers |
| Syncing props into state via `useEffect` | Causes an extra stale render pass before the effect updates state | Derive values synchronously during render or use `domain/` helpers |
| Calling `analytics.track()` or `api.post()` inside `ui/` render | Layer violation & render impurity | Inject `ApiClient` into `model/` and trigger in event handlers/actions |

---

## 5. React Internals: Beneath the Abstraction

### Why React Compiler 1.0 Requires Purity
React Compiler 1.0 performs static data-flow and mutability analysis (via High-Level Intermediate Representation, HIR) to insert fine-grained memoization slots automatically.
- If a component mutates a module variable or prop during render, the compiler's memoization check skips re-running that block when inputs appear unchanged—**silently dropping the side effect**.
- `eslint-plugin-react-hooks` (`^7.1.1`) includes the compiler's purity rules directly, flagging impure render mutations at lint time.

---

## 6. Performance, Bundling & React Compiler

- **Zero manual `useMemo` boilerplate**: Pure derived calculations (`calculateDiscountedTotal`, `items.filter(...)`) are automatically memoized by React Compiler 1.0 when needed.
- **Single-pass rendering**: Eliminating `useEffect`-based derived state cuts render passes in half.

---

## 7. Accessibility (a11y) & Usability

- **Deterministic screen reader announcements**: Impure renders that generate random IDs or fluctuating labels break `aria-labelledby` / `aria-describedby` associations and confuse assistive technology. Use `useId()` for stable, hydration-safe IDs.

---

## 8. Testing & Verification Patterns

```ts
// domain/pricingRules.test.ts (Zero React, zero DOM)
import { describe, it, expect } from 'vitest';
import { calculateDiscountedTotal } from './pricingRules';

describe('calculateDiscountedTotal', () => {
  it('applies 10% discount only when enabled', () => {
    expect(calculateDiscountedTotal(100, false)).toBe(100);
    expect(calculateDiscountedTotal(100, true)).toBe(90);
  });
});
```

```tsx
// ui/CartSummaryView.test.tsx (Props-only determinism check)
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { CartSummaryView } from './CartSummaryView';

describe('CartSummaryView', () => {
  it('renders deterministically across identical re-renders', () => {
    const props = {
      finalPrice: 90,
      discountApplied: true,
      onApplyDiscount: vi.fn(),
    };
    const { rerender } = render(<CartSummaryView {...props} />);
    expect(screen.getByText('Total: $90.00')).toBeInTheDocument();

    rerender(<CartSummaryView {...props} />);
    expect(screen.getByText('Total: $90.00')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | StrictMode double-invokes class/function renders in dev | Ensure render bodies have zero side effects |
| **React 18** | Concurrent rendering can abort/restart renders; `useId()` introduced | Replace `Math.random()` DOM IDs with `useId()`; keep renders pure |
| **React 19** | React Compiler 1.0 & `eslint-plugin-react-hooks` enforce purity statically; `<StrictMode>` highlights render impurities | Use `toSorted()`/`toReversed()`, isolate effects in `model/`, and fix compiler lint diagnostics |

---

## 10. Security & Hardening

- **Preventing Cross-Request Data Leaks in SSR**: In Server-Side Rendering, module-level variables (`let currentUser = null`) are shared across all concurrent requests. Mutating module state during render can leak User A's private data into User B's HTML response. Keep all request/session state scoped to React props, context, or per-request stores.

---

## 11. Real-World Case Study

### Fixing a Multi-Tenant SSR Data Leak Caused by Module-Level Render State
A fintech dashboard stored `let activeAccountBalance = 0` at module scope and updated it during component render.
- **Incident**: Under concurrent SSR load, Request A wrote Account A's balance right before Request B serialized its HTML, exposing Account A's balance to User B.
- **Fix**: Removed all module-level mutable variables, moved balance formatting into pure `domain/accountFormatters.ts`, passed account data strictly via props/request-scoped Context, and enabled `eslint-plugin-react-hooks` purity checks in CI.

---

## 12. Interview Q&A

<details>
<summary>1. What makes a React component pure?</summary>
A component is pure if it is deterministic (same props, state, and context always produce the same JSX) and performs zero external side effects or mutations during render.
</details>

<details>
<summary>2. Is mutating a variable created inside the render function impure?</summary>
No. Local mutation—creating a fresh array or object inside render and pushing to it before returning JSX—is completely pure because nothing outside that render invocation can observe it.
</details>

<details>
<summary>3. Why is calling Math.random() or Date.now() during render problematic?</summary>
It produces different output on every render, breaking SSR hydration matching, StrictMode determinism, and React Compiler memoization. Use <code>useId()</code> for IDs or pass timestamps in as props/state.
</details>

<details>
<summary>4. How does Concurrent React break impure components?</summary>
Concurrent React can pause an in-progress render, discard it when a higher-priority event arrives, and restart it later. Any side effect in render (like mutating a global array or firing a fetch) will run multiple times or with stale data.
</details>

<details>
<summary>5. Where do side effects belong in React?</summary>
Side effects belong in event handlers / React 19 Actions (triggered by user interaction) or inside <code>useEffect</code> (for synchronizing with external systems after commit)—never in the render body.
</details>

<details>
<summary>6. Why is using useEffect to compute derived state an anti-pattern?</summary>
It forces a wasted render with stale state, commits to the DOM, runs the effect, calls <code>setState</code>, and renders a second time. Calculating derived values directly during render is synchronous and completes in one pass.
</details>

<details>
<summary>7. How do Array.prototype.toSorted() and structuredClone() help purity?</summary>
<code>toSorted()</code> (ES2023) returns a new sorted array without mutating the original array in-place, and <code>structuredClone()</code> creates a deep copy when transforming nested objects immutably.
</details>

<details>
<summary>8. How do StrictMode and React Compiler 1.0 relate to purity?</summary>
StrictMode double-renders components in development to surface impure mutations at runtime, while React Compiler 1.0 statically analyzes purity at build time and relies on it to safely cache JSX and computed values.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix In-Place Array Reversal</summary>

Refactor a component that calls `items.reverse()` during render so it never mutates props.

```tsx
export function ReversedList({ items }: { items: readonly string[] }) {
  const reversed = items.toReversed();

  return (
    <ul>
      {reversed.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Replace `Math.random()` IDs with `useId()`</summary>

Replace impure random ID generation in a form field with `useId()`.

```tsx
import { useId } from 'react';

export function PureFormField({ label }: { label: string }) {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} type="text" />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Pure Derived Cart Totals in `domain/`</summary>

Move subtotal, tax, and total calculations into a pure `domain/` helper and render them in `ui/` with zero `useEffect`.

```ts
// domain/cartTotals.ts
export interface CartItem {
  readonly id: string;
  readonly price: number;
  readonly quantity: number;
}

export function computeCartTotals(items: readonly CartItem[]) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const tax = subtotal * 0.08;
  return { subtotal, tax, total: subtotal + tax };
}
```

```tsx
// ui/CartTotalsView.tsx
export function CartTotalsView({
  subtotal,
  tax,
  total,
}: {
  subtotal: number;
  tax: number;
  total: number;
}) {
  return (
    <div>
      <p>Subtotal: ${subtotal.toFixed(2)}</p>
      <p>Tax (8%): ${tax.toFixed(2)}</p>
      <p>Total: ${total.toFixed(2)}</p>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Isolate `document.title` Sync in `model/`</summary>

Move an impure `document.title = ...` assignment out of render into a `useEffect` hook.

```tsx
import { useEffect } from 'react';

export function useDocumentTitle(title: string) {
  useEffect(() => {
    document.title = `${title} — Portal`;
  }, [title]);
}

export function PageHeading({ title }: { title: string }) {
  return <h1>{title}</h1>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Pure Recursive Folder Tree</summary>

Render a nested folder tree recursively without mutating any node or `children` array.

```tsx
export interface TreeNode {
  readonly id: string;
  readonly name: string;
  readonly children?: readonly TreeNode[];
}

export function FolderTree({ node }: { node: TreeNode }) {
  return (
    <div className="pl-4">
      <span>{node.name}</span>
      {node.children && node.children.length > 0 && (
        <div>
          {node.children.map((child) => (
            <FolderTree key={child.id} node={child} />
          ))}
        </div>
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Props Immutability Test Helper</summary>

Write a Vitest helper that verifies a pure `domain/` or `ui/` function does not mutate its input props.

```ts
export function assertInputsUnchanged<T>(fn: (input: T) => unknown, input: T): void {
  const before = structuredClone(input);
  fn(input);
  if (JSON.stringify(before) !== JSON.stringify(input)) {
    throw new Error('Impurity detected: input object was mutated!');
  }
}
```
</details>

---

**Navigation:** [← Previous: JSX Transform and Compilation](./08-jsx-transform-and-compilation.md) | [Module Index](./README.md) | Next: —
