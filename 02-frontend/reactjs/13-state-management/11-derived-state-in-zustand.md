# Derived State in Zustand v5

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: Computing derived values in pure `domain/` selectors adds zero bundle overhead. React Compiler 1.0 automatically memoizes derived calculations inside `model/` view-models.

---

## 1. Concept Overview

**Derived state** is any value that can be deterministically computed from existing source-of-truth state (for example, `cartSubtotal`, `filteredItems`, or `canSubmit`). Storing derived values directly inside Zustand (`subtotal: 0` alongside `items: []`) creates a synchronization trap: every action that touches `items` must remember to recompute `subtotal`, or the UI drifts out of sync.

Instead, keep **minimal raw state** in `state/`, place pure computation functions in `domain/`, and compute derived values either:
1. **Inside a Zustand selector** in `model/` (ideal when the derived result is a primitive like `totalCount` or `subtotal`, so components only re-render when the derived primitive changes), or
2. **Inside the `model/` view-model** after selecting raw inputs (with React Compiler 1.0 auto-memoizing expensive transforms, or `useShallow` if returning a derived object/array from a selector).

```mermaid
flowchart LR
    State["state/ (Minimal Raw State: items, taxRate)"] --> Model["model/ (Selects raw state or derived primitive)"]
    Domain["domain/ (Pure Calculators: calcSubtotal, calcTax)"] --> Model
    Model -->|Derived display props| UI["ui/ (Presentational Component)"]
```

---

## 2. Key Mechanics & Architecture

### Choosing Where to Compute Derived State

| Approach | Re-render Behavior | Best For |
| :--- | :--- | :--- |
| **Primitive selector** `useStore((s) => selectTotal(s))` | Re-renders **only** when the derived primitive changes | Booleans, counts, totals (`isCartEmpty`, `itemCount`) |
| **`useShallow` derived selector** `useStore(useShallow((s) => selectIds(s)))` | Re-renders only when shallow array/object entries change | Filtered ID lists, summary tuples |
| **Compute in `model/`** `const total = calcTotal(items, taxRate)` | Re-renders when `items` or `taxRate` changes | Complex formatting, React Compiler auto-memoized transforms |
| **JS `get total()` getter in store** | **Broken** — Zustand's `Object.assign` in `set()` flattens getters into static values | **Never use** JS getters inside `create()` |

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Derived selectors and `model/` computations run synchronously during the [Render Phase](../GLOSSARY.md#r). |
| **Batching Semantics** | When multiple raw fields update in one `set({ items, discount })`, derived selectors evaluate once on the combined snapshot. |
| **StrictMode Behavior** | Double-render in dev invokes derived selectors twice; keep `domain/` calculators 100% pure. |
| **React Compiler Impact** | React Compiler 1.0 automatically memoizes `domain/` calls inside `model/` hooks based on reactive dependencies. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Pure `domain/` Selector Function

```ts
// src/features/cart/domain/cartCalculations.ts
export interface LineItem {
  id: string;
  priceCents: number;
  qty: number;
}

export function calculateSubtotalCents(items: readonly LineItem[]): number {
  return items.reduce((sum, item) => sum + item.priceCents * item.qty, 0);
}

export function formatUsd(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

```ts
// src/features/cart/state/useCartStore.ts
import { create } from 'zustand';
import type { LineItem } from '../domain/cartCalculations';

export interface CartState {
  items: LineItem[];
  addItem: (item: LineItem) => void;
}

export const useCartStore = create<CartState>()((set) => ({
  items: [],
  addItem: (item) => set((s) => ({ items: [...s.items, item] })),
}));
```

```ts
// src/features/cart/model/useCartBadgeViewModel.ts
import { calculateSubtotalCents, formatUsd } from '../domain/cartCalculations';
import { useCartStore } from '../state/useCartStore';

export function useCartBadgeViewModel() {
  // Only re-renders when subtotalCents actually changes
  const subtotalCents = useCartStore((s) => calculateSubtotalCents(s.items));
  const isEmpty = useCartStore((s) => s.items.length === 0);

  return {
    formattedSubtotal: formatUsd(subtotalCents),
    isEmpty,
  };
}
```

```tsx
// src/features/cart/ui/CartBadge.tsx
interface CartBadgeProps {
  formattedSubtotal: string;
  isEmpty: boolean;
}

export function CartBadge({ formattedSubtotal, isEmpty }: CartBadgeProps) {
  return (
    <span aria-label="Cart summary">
      {isEmpty ? 'Cart is empty' : `Subtotal: ${formattedSubtotal}`}
    </span>
  );
}
```

### 3.2 Realistic: Cross-Field Derived Validation in `model/`

```ts
// src/features/checkout/domain/couponRules.ts
export function calculateDiscountedTotal(
  subtotalCents: number,
  discountPercent: number
): number {
  const clamped = Math.min(100, Math.max(0, discountPercent));
  return Math.round(subtotalCents * (1 - clamped / 100));
}
```

```ts
// src/features/checkout/model/useCheckoutSummaryViewModel.ts
import { calculateDiscountedTotal, calculateSubtotalCents, formatUsd } from '../domain/cartCalculations';
import { useCartStore } from '../state/useCartStore';

export function useCheckoutSummaryViewModel(discountPercent: number) {
  const items = useCartStore((s) => s.items);
  const subtotal = calculateSubtotalCents(items);
  const finalTotal = calculateDiscountedTotal(subtotal, discountPercent);

  return {
    subtotalText: formatUsd(subtotal),
    finalTotalText: formatUsd(finalTotal),
    hasDiscount: finalTotal < subtotal,
  };
}
```

### 3.3 Edge Case: Derived Arrays With `useShallow`

```ts
// src/features/tasks/model/useOverdueTaskIds.ts
import { useShallow } from 'zustand/react/shallow';
import { useTaskStore } from '../state/useTaskStore';

export function useOverdueTaskIds(nowMs: number): string[] {
  return useTaskStore(
    useShallow((s) =>
      s.tasks.filter((t) => !t.completed && t.dueAtMs < nowMs).map((t) => t.id)
    )
  );
}
```

### 3.4 Failure Mode & Fix: JS Getters Inside `create()`

```ts
// ❌ FAILURE MODE: JavaScript `get` getters are evaluated once during `Object.assign`
// inside Zustand's `set()`, turning `totalCount` into a stale static number!
const useBrokenGetterStore = create<{ count: number; readonly doubled: number; inc: () => void }>()(
  (set) => ({
    count: 1,
    get doubled() {
      return this.count * 2;
    },
    inc: () => set((s) => ({ count: s.count + 1 })),
  })
);

// ✅ FIX: compute derived values via a pure selector or domain function
const selectDoubled = (s: { count: number }) => s.count * 2;
```

**Observed Vitest output demonstrating the broken getter:**

```text
AssertionError: expected 2 to be 4 // Object.is equality
  expect(useBrokenGetterStore.getState().doubled).toBe(4)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Storing `filteredItems` or `total` in Zustand state | Redundant state drifts out of sync when any update forgets to recompute it | Store only raw `items` + `filter`; compute derived values in `domain/` + `model/` |
| Using JS `get prop()` getters inside `create()` | `set()` uses `Object.assign({}, state, partial)`, copying the getter's current value as a static property | Use pure selector functions `(s) => calc(s)` or `useShallow` |
| Returning newly created derived objects from selectors without `useShallow` | Fails `Object.is` in Zustand v5, causing React 19 infinite re-renders | Wrap in `useShallow` or select primitive outputs |
| Syncing derived state via `useEffect(() => setTotal(...), [items])` | Causes an extra wasted render + flicker on every update | Compute synchronously during render in `model/` or inside a selector |
| Putting formatting/currency rules inside `ui/` JSX | Scatters business formatting across components and duplicates logic | Place formatters in `domain/` or `shared/utils/` and pass formatted strings from `model/` |
| Mutating source arrays with `.sort()` inside a selector | `.sort()` mutates the store array in place, breaking immutability and `Object.is` | Copy first (`[...s.items].sort(...)` or `s.items.toSorted(...)`) |

---

## 5. React Internals: Beneath the Abstraction

When a derived primitive selector like `useCartStore((s) => s.items.length === 0)` runs:
1. User adds a second item to `items`. `items` gets a new array reference, so `set()` notifies all subscribers.
2. React's `useSyncExternalStore` calls `getSnapshot()` -> `s.items.length === 0`.
3. Previous snapshot was `false`; new snapshot is `false`.
4. `Object.is(false, false)` is `true`—so React **does not schedule a re-render** for `CartBadge`! Derived primitive selectors act as automatic re-render shields.

---

## 6. Performance, Bundling & React Compiler

- **Derived Primitive Shielding:** Prefer selecting derived booleans/numbers (`s.items.length > 0`) over raw arrays (`s.items`) when `ui/` only needs the summary.
- **React Compiler 1.0:** For expensive derived arrays/maps computed inside `model/` (e.g., grouping 1,000 rows), React Compiler 1.0 automatically inserts memoization caches keyed on `items`—eliminating manual `useMemo`.
- **ES2023 Immutable Methods:** Use `.toSorted()` and `.toReversed()` in `domain/` calculators so source store arrays are never mutated.

---

## 7. Accessibility (a11y) & Usability

- Derive accessible status strings in `model/` (e.g., `statusAnnouncement: "${count} results found"`) so `ui/` can render them in an `aria-live="polite"` region without embedding counting logic inside JSX.
- Derive `isDisabled` flags cleanly from domain rules so buttons have consistent `disabled` and `aria-disabled` states.

---

## 8. Testing & Verification Patterns

### 8.1 Testing Pure `domain/` Calculators (Zero React)

```ts
// src/features/cart/domain/cartCalculations.test.ts
import { describe, expect, it } from 'vitest';
import { calculateSubtotalCents, formatUsd } from './cartCalculations';

describe('cartCalculations', () => {
  it('sums price * qty across items and formats USD', () => {
    const subtotal = calculateSubtotalCents([
      { id: '1', priceCents: 1500, qty: 2 },
      { id: '2', priceCents: 499, qty: 1 },
    ]);
    expect(subtotal).toBe(3499);
    expect(formatUsd(subtotal)).toBe('$34.99');
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/cart/domain/cartCalculations.test.ts (1 test) 3ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + Zustand v4** | Manual `useMemo` often required in components for derived arrays | Keep derived selectors pure; use `useShallow` in v5 |
| **Zustand v5.1** | Strict `Object.is` snapshot checks reject uncached derived objects | Wrap derived object/array selectors in `useShallow` |
| **React 19.3 + Compiler 1.0** | Compiler auto-memoizes derived computations in `model/` hooks | Remove redundant `useMemo` wrappers around pure `domain/` calls |

---

## 10. Security & Hardening

- **Server-Authoritative Totals:** Client-side derived totals (like `calculateDiscountedTotal`) are for **display only**. Always re-compute authoritative prices and discounts on the backend before charging a payment.
- **Safe Arithmetic:** Use integer cents (`priceCents`) in `domain/` calculators to avoid IEEE-754 floating-point rounding bugs (`0.1 + 0.2 !== 0.3`).

---

## 11. Real-World Case Study

An e-commerce checkout store previously stored `items`, `itemCount`, `subtotal`, and `freeShippingEligible` as separate fields in Zustand. A "Clear Promo" action reset `items` in one place but forgot to reset `freeShippingEligible`, causing customers with empty carts to see "Free shipping unlocked!".

**Fix:** The team deleted `itemCount`, `subtotal`, and `freeShippingEligible` from `state/`, moved those formulas into pure `domain/cartRules.ts` functions, and selected them in `model/`. The sync bug class was eliminated permanently.

---

## 12. Interview Q&A

<details>
<summary>1. Why shouldn't derived values be stored as fields in a Zustand store?</summary>

Storing derived values duplicates source-of-truth state and forces every mutation to keep them in sync. Computing them via pure `domain/` functions or selectors guarantees they can never go stale.
</details>

<details>
<summary>2. Why do JavaScript <code>get</code> getters fail inside Zustand's <code>create()</code>?</summary>

Zustand's `set()` merges updates with `Object.assign({}, state, partial)`, which evaluates the getter once and copies its primitive result as a static property on the new state object.
</details>

<details>
<summary>3. When does a derived selector prevent unnecessary re-renders?</summary>

When the selector returns a primitive (boolean, number, string), `Object.is` compares the derived result rather than the underlying array/object—so unrelated item edits that don't change the derived primitive cause zero re-renders.
</details>

<details>
<summary>4. What happens if a derived selector uses <code>Array.prototype.sort()</code> directly on store state?</summary>

`.sort()` mutates the array in place, corrupting immutability and potentially preventing subscribers from detecting updates. Always copy first (`toSorted()` or `[...arr].sort()`).
</details>

<details>
<summary>5. Why is <code>useEffect</code> + <code>setState</code> an anti-pattern for derived state?</summary>

It schedules a second render pass after commit, causing visual flicker and wasted work. Derived state should be computed synchronously during render in `model/` or inside a selector.
</details>

<details>
<summary>6. How does React Compiler 1.0 help with derived state in <code>model/</code>?</summary>

React Compiler automatically memoizes pure `domain/` calculations inside `model/` hooks when their inputs haven't changed, removing the need for manual `useMemo`.
</details>

<details>
<summary>7. How do you test derived state logic cleanly?</summary>

Put the calculation in `domain/` as a pure TypeScript function and test it directly with Vitest—zero React, zero DOM, and zero store setup needed.
</details>

<details>
<summary>8. When should you use <code>useShallow</code> with a derived selector?</summary>

Whenever the selector returns a newly allocated array or flat object (such as `.filter(...).map(...)`), because `Object.is` would otherwise fail on every snapshot in Zustand v5.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace Redundant Store Fields With a Domain Selector</summary>

Remove `unreadCount` from a `useInboxStore` and compute it via a pure `selectUnreadCount` selector.

**Solution:**
```ts
// domain/inboxSelectors.ts
export interface Message { id: string; read: boolean; }
export const selectUnreadCount = (messages: readonly Message[]) =>
  messages.filter((m) => !m.read).length;

// model/useUnreadBadge.ts
// const unreadCount = useInboxStore((s) => selectUnreadCount(s.messages));
```
</details>

<details>
<summary>Exercise 2 (Easy): Compute a Boolean <code>canSubmit</code> Flag Without Storing It</summary>

Write a `model/` hook that derives `canSubmit` from `title.trim().length >= 3` and `!isSubmitting`.

**Solution:**
```ts
import { useEditorStore } from '../state/useEditorStore';

export function useSubmitStateViewModel() {
  return useEditorStore((s) => s.title.trim().length >= 3 && !s.isSubmitting);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Immutable Sorted Selector With <code>useShallow</code></summary>

Write a selector that returns product names sorted alphabetically without mutating `s.products`.

**Solution:**
```ts
import { useShallow } from 'zustand/react/shallow';
import { useCatalogStore } from '../state/useCatalogStore';

export function useSortedProductNames() {
  return useCatalogStore(
    useShallow((s) => s.products.map((p) => p.name).toSorted((a, b) => a.localeCompare(b)))
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Integer-Cents Tax & Total Calculator in <code>domain/</code></summary>

Write a pure `domain/` function `calcOrderTotals(items, taxRateBps)` using basis points (`825` = 8.25%) to avoid float errors.

**Solution:**
```ts
export function calcOrderTotals(
  items: readonly { priceCents: number; qty: number }[],
  taxRateBps: number
) {
  const subtotalCents = items.reduce((sum, i) => sum + i.priceCents * i.qty, 0);
  const taxCents = Math.round((subtotalCents * taxRateBps) / 10_000);
  return { subtotalCents, taxCents, totalCents: subtotalCents + taxCents };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Prove Derived Primitive Selector Prevents Re-renders</summary>

Write a Vitest test proving `useCartStore((s) => s.items.length > 0)` does not re-render when a second item is added.

**Solution:**
```ts
import { renderHook, act } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { create } from 'zustand';

const useCart = create<{ items: string[]; add: (x: string) => void }>()((set) => ({
  items: ['a'],
  add: (x) => set((s) => ({ items: [...s.items, x] })),
}));

describe('derived boolean selector', () => {
  it('skips re-render when boolean stays true', () => {
    let renders = 0;
    renderHook(() => {
      renders += 1;
      return useCart((s) => s.items.length > 0);
    });
    act(() => useCart.getState().add('b'));
    expect(renders).toBe(1);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Syncing <code>useEffect</code> Into Pure Derived State</summary>

Eliminate a `useEffect` that syncs `filteredUsers` into Zustand whenever `search` changes, moving it to `domain/` + `model/`.

**Solution:**
```ts
// domain/filterUsers.ts
export function filterUsers<T extends { name: string }>(users: readonly T[], query: string): T[] {
  const q = query.trim().toLowerCase();
  return q ? users.filter((u) => u.name.toLowerCase().includes(q)) : [...users];
}

// model/useUserListViewModel.ts
import { filterUsers } from '../domain/filterUsers';
import { useDirectoryStore } from '../state/useDirectoryStore';

export function useUserListViewModel() {
  const users = useDirectoryStore((s) => s.users);
  const query = useDirectoryStore((s) => s.query);
  return { visibleUsers: filterUsers(users, query) };
}
```
</details>

---

**Navigation:** [← Previous: Actions & Colocation](./10-actions-and-colocation.md) | [Module Index](./README.md) | [Next: Slices Pattern →](./12-slices-pattern.md)
