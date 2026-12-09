# Jotai & Atomic State Management (v2)

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Jotai v2
- **Bundle / compiler notes**: ~3 KB min+gzip (`jotai` core). Tree-shakeable `jotai/utils` (`atomWithStorage`, `atomFamily`). React Compiler 1.0 auto-memoizes components, while Jotai atoms provide fine-grained graph subscriptions.

---

## 1. Concept Overview

Traditional stores (Zustand, Redux Toolkit) are **top-down**: state lives in a centralized object, and components subscribe via selectors. **Jotai** takes a **bottom-up atomic approach**: state is split into tiny, independent **atoms** that compose into a reactive dependency graph (DAG).

An `atom(initialValue)` is not the state itself—it is a **definition/key** evaluated against a Jotai store. Components subscribe to exact atoms, so updating `priceAtom` only re-renders components reading `priceAtom` or atoms derived from it.

```mermaid
flowchart TD
    A1["state/ priceAtom = atom(20)"] --> D1["state/ subtotalAtom = atom(get => get(priceAtom) * get(qtyAtom))"]
    A2["state/ qtyAtom = atom(3)"] --> D1
    D1 --> D2["state/ totalWithTaxAtom = atom(get => get(subtotalAtom) * 1.08)"]
    D2 -->|"useAtomValue in model/"| VM["model/ useCheckoutViewModel"]
    VM -->|"plain props"| UI["ui/ CheckoutSummary (Zero Jotai imports!)"]
```

In our layered architecture:
- **`state/`**: Defines primitive atoms, derived read-only atoms, write-only action atoms, and `createStore()` factories.
- **`model/`**: Calls `useAtomValue`, `useSetAtom`, or `useAtom` inside view-model hooks (`useCheckoutViewModel`).
- **`ui/`**: Pure presentational components receiving plain props and callbacks—**never** importing `jotai` or atom objects.

---

## 2. Key Mechanics & Architecture

### Atomic Graph vs Monolithic Store

| Dimension | Zustand v5 (Monolithic) | Jotai v2 (Atomic) |
| :--- | :--- | :--- |
| **State Declaration** | Single `create((set) => ({ ... }))` | Independent `atom(initialValue)` cells |
| **Subscription Granularity** | Selector function `(s) => s.field` | Inherent per atom (`useAtomValue(myAtom)`) |
| **Derived State** | Computed in selectors or `domain/` | First-class derived atoms (`atom((get) => ...)`) |
| **Async & Suspense** | Handled inside actions or TanStack Query | Async read atoms integrate natively with `<Suspense>` |
| **Subtree Scoping** | Requires `createStore` + Context | Built-in `<Provider store={createStore()}>` |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Atom reads subscribe via React `useReducer`/store listeners and evaluate derived DAG nodes lazily during **Render Phase**. |
| **Batching Semantics** | Multiple `set()` calls inside a write atom or React event handler are batched into one render pass. |
| **StrictMode Behavior** | Double-invokes component bodies and Suspense-throwing async atoms in dev; keep read atoms pure and idempotent. |
| **React Compiler Impact** | Auto-memoizes `ui/` and `model/` return objects; Jotai's dependency graph already isolates which components re-render. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Primitive & Derived Atoms in `state/`

```ts
// features/pricing/state/pricingAtoms.ts
import { atom } from "jotai";

export const priceAtom = atom(20);
export const quantityAtom = atom(1);

// Read-only derived atom: automatically recomputes when priceAtom or quantityAtom changes
export const subtotalAtom = atom((get) => get(priceAtom) * get(quantityAtom));

// Write-only action atom: encapsulates state transitions without subscribing callers to reads
export const incrementQtyAtom = atom(null, (get, set) => {
  set(quantityAtom, get(quantityAtom) + 1);
});
```

### Example 2 (Realistic): `model/` View-Model Hook + Pure `ui/` Component

Using `useSetAtom(incrementQtyAtom)` in `model/` avoids subscribing to `quantityAtom` when a component only dispatches updates:

```ts
// features/pricing/model/usePricingViewModel.ts
import { useAtomValue, useSetAtom } from "jotai";
import { incrementQtyAtom, priceAtom, quantityAtom, subtotalAtom } from "../state/pricingAtoms";

export function usePricingViewModel() {
  const price = useAtomValue(priceAtom);
  const quantity = useAtomValue(quantityAtom);
  const subtotal = useAtomValue(subtotalAtom);
  const onIncrement = useSetAtom(incrementQtyAtom);

  return { price, quantity, subtotal, onIncrement };
}
```

```tsx
// features/pricing/ui/PricingCard.tsx — pure UI, zero Jotai imports
type PricingCardProps = {
  price: number;
  quantity: number;
  subtotal: number;
  onIncrement: () => void;
};

export function PricingCard({ price, quantity, subtotal, onIncrement }: PricingCardProps) {
  return (
    <section aria-label="Order pricing">
      <p>Unit Price: ${price.toFixed(2)}</p>
      <p>Quantity: {quantity}</p>
      <p>Subtotal: ${subtotal.toFixed(2)}</p>
      <button type="button" onClick={onIncrement}>Add one</button>
    </section>
  );
}
```

### Example 3 (Edge Case): `atomWithStorage` & Scoped `<Provider>` for Multi-Instance Widgets

```tsx
// features/filters/state/filterAtoms.ts
import { createStore } from "jotai";
import { atomWithStorage } from "jotai/utils";

export const compactModeAtom = atomWithStorage("ui-compact-mode", false);

// Factory for isolated widget instances or SSR requests
export const createFilterStore = () => createStore();
```

### Example 4 (Failure Mode & Fix): Mutating Array Atom In-Place vs Immutable Replacement

```ts
// FAILURE MODE: mutating array in place keeps the same reference, so subscribers never update!
// set(tagsAtom, (prev) => { prev.push("react"); return prev; });

// FIX: return a new array reference
import { atom } from "jotai";

export const tagsAtom = atom<string[]>([]);
export const addTagAtom = atom(null, (get, set, tag: string) => {
  const prev = get(tagsAtom);
  if (!prev.includes(tag)) set(tagsAtom, [...prev, tag]);
});
```

```text
Output:
- priceAtom = 20, quantityAtom = 1 => subtotalAtom = 20
- Calling onIncrement() updates quantityAtom to 2 => subtotalAtom recomputes to 40
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Importing `useAtom` / `priceAtom` inside `ui/`** | Couples presentational JSX to Jotai atoms and global store state. | Read/write atoms in `model/use*ViewModel.ts` and pass plain props to `ui/`. |
| **Creating `atom(...)` inside a component render body** | Allocates a brand-new atom reference on every render, resetting state and leaking memory. | Define atoms at module scope (`state/`) or memoize/store them in a `WeakMap`/`atomFamily`. |
| **Mutating object/array atoms in place** | Jotai compares atom values by `Object.is`; same reference skips re-renders. | Always return new objects/arrays (`[...prev, item]`). |
| **Using `useAtom` when only reading or only writing** | `useAtom` subscribes to value changes even if you only need `set`. | Use `useAtomValue` for reads and `useSetAtom` (or write-only atoms) for writes. |
| **Replacing TanStack Query with async Jotai atoms** | Async atoms lack `staleTime`, retry policies, and mutation invalidation out of the box. | Keep server data in TanStack Query (or `jotai-tanstack-query`) and atoms for client UI state. |
| **Sharing Jotai's default global store across SSR requests** | Module-level default store leaks state between concurrent server requests. | Wrap each request in `<Provider store={createStore()}>`. |

---

## 5. React Internals: Beneath the Abstraction

Jotai's runtime maintains a `WeakMap<Atom, AtomState>` inside each `Store` instance:
1. Atoms themselves hold **zero mutable state**—they are lightweight descriptor objects (`{ read, write, init }`).
2. When `store.get(derivedAtom)` runs, Jotai tracks every `get(depAtom)` call as a dependency edge in the store's DAG.
3. Updating a primitive atom marks only its transitive dependents stale and notifies mounted React subscribers, avoiding full-tree Context propagation.

---

## 6. Performance, Bundling & React Compiler

- **Lazy Evaluation**: Derived atoms only compute when mounted/read by at least one active subscriber.
- **No Selector Overhead**: Because each atom is its own subscription unit, you don't need `useShallow` or `createSelector` for independent fields.
- **Bundle Size**: `jotai` core is ~3 KB min+gzip; `jotai/utils` is tree-shaken by Vite 8 so you only pay for utilities you import.

---

## 7. Accessibility (a11y) & Usability

- **Suspense Fallbacks for Async Atoms**: Always wrap async-atom subtrees in `<Suspense fallback={<LoadingSkeleton />}>` and an ErrorBoundary so screen readers announce loading states (`aria-busy="true"`) rather than blank content.
- **Persisted Preferences**: Sync `atomWithStorage` accessibility flags (e.g., `reducedMotionAtom`) cleanly in `model/` without layout flicker.

---

## 8. Testing & Verification Patterns

Use `createStore()` in Vitest so every test runs against an isolated, zero-leak store:

```ts
// features/pricing/state/pricingAtoms.test.ts
import { createStore } from "jotai";
import { describe, expect, it } from "vitest";
import { incrementQtyAtom, priceAtom, quantityAtom, subtotalAtom } from "./pricingAtoms";

describe("pricingAtoms", () => {
  it("computes subtotal from price and quantity", () => {
    const store = createStore();
    store.set(priceAtom, 15);
    store.set(incrementQtyAtom);

    expect(store.get(quantityAtom)).toBe(2);
    expect(store.get(subtotalAtom)).toBe(30);
  });
});
```

---

## 9. Version History & Migration (Jotai v1 / React 17 → Jotai v2 / React 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Jotai v1 (React 17–18)** | Provider-less default store; `useAtom` / `useUpdateAtom` | `useUpdateAtom` / `useAtomValue` moved from `jotai/utils` into core in v2. |
| **Jotai v2 (React 18–19)** | `createStore()` first-class API; `useAtomValue` & `useSetAtom` in core; TypeScript-first | Replace `useUpdateAtom` with `useSetAtom`; use `createStore()` + `<Provider store={store}>` for SSR and tests. |

---

## 10. Security & Hardening

- **Validate `atomWithStorage` data**: `localStorage` can be edited by users or extensions; pass a custom storage validator (Zod v4) to `atomWithStorage` before trusting rehydrated values.
- **Avoid storing tokens in `atomWithStorage`**: Keep auth credentials in `HttpOnly` cookies or memory-only atoms.

---

## 11. Real-World Case Study

**Scenario**: A collaborative design canvas had 200+ floating inspector controls (opacity, X/Y coordinates, stroke width, blend mode) that lagged when stored in a single Context.

**Solution**:
1. Modeled each tool property as an independent Jotai atom in `state/canvasAtoms.ts`, with derived `selectionBoundsAtom` computing bounding boxes.
2. Exposed per-panel `model/` hooks (`useStrokeViewModel`, `usePositionViewModel`) so dragging a shape only re-rendered the X/Y coordinate inputs.
3. Kept `ui/` slider and numeric input components 100% pure and reusable across panels.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between an atom definition and its value in Jotai?</summary>
An `atom(0)` is just an immutable configuration object (like a key). The actual runtime value lives inside a Jotai `Store` (`WeakMap<Atom, AtomState>`), which allows multiple `<Provider store={...}>` trees to hold independent values for the same atom definition.
</details>

<details>
<summary>2. Why should you prefer useSetAtom over useAtom when a component only writes?</summary>
`useAtom` subscribes the component to value changes, causing re-renders whenever the atom updates. `useSetAtom` returns only the stable setter function, so write-only components never re-render when the atom changes.
</details>

<details>
<summary>3. Why must you never call atom() inside a React component body?</summary>
Calling `atom()` during render creates a new atom identity on every re-render, losing previous state and causing infinite loops or memory leaks. Define atoms at module scope or manage dynamic atoms with `atomFamily` / `WeakMap`.
</details>

<details>
<summary>4. How do derived atoms work in Jotai?</summary>
Passing a reader function `atom((get) => get(a) + get(b))` creates a read-only derived atom. Jotai tracks every `get()` call dynamically and recomputes the derived value lazily only when its dependencies change.
</details>

<details>
<summary>5. What is a write-only action atom and why is it useful?</summary>
`atom(null, (get, set, payload) => { ... })` has `null` as its read value and encapsulates multi-atom updates or business rules in `state/`, keeping action logic testable outside React.
</details>

<details>
<summary>6. How do you prevent state leaks between Vitest tests or SSR requests in Jotai?</summary>
Instantiate an isolated store with `createStore()`. In tests, call `store.get()` / `store.set()` directly or wrap hooks in `<Provider store={createStore()}>`. In SSR, create one store per request.
</details>

<details>
<summary>7. How does Jotai compare to Zustand for large forms or interconnected UI?</summary>
Jotai excels when dozens of small values have complex derived relationships (DAG) and dynamic scoping. Zustand excels when you want one cohesive store with explicit actions, Redux DevTools, and simple out-of-React `getState()` access.
</details>

<details>
<summary>8. How do you enforce ui/ layer purity when using Jotai?</summary>
Keep all atom definitions in `state/`, call `useAtomValue` / `useSetAtom` exclusively inside `model/use*ViewModel.ts` hooks, and pass plain values and callbacks to `ui/` components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a temperature converter using primitive and derived atoms</summary>

Define `celsiusAtom = atom(0)` and a derived `fahrenheitAtom` (`c * 9 / 5 + 32`).

**Solution:**
```ts
import { atom } from "jotai";

export const celsiusAtom = atom(0);
export const fahrenheitAtom = atom((get) => (get(celsiusAtom) * 9) / 5 + 32);
```

</details>

<details>
<summary>Exercise 2 (Easy): Create a write-only reset atom</summary>

Create `resetFiltersAtom` that resets `searchAtom` to `""` and `pageAtom` to `1`.

**Solution:**
```ts
import { atom } from "jotai";

export const searchAtom = atom("");
export const pageAtom = atom(1);
export const resetFiltersAtom = atom(null, (_get, set) => {
  set(searchAtom, "");
  set(pageAtom, 1);
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a model/ hook and pure ui/ SearchHeader</summary>

Wrap `searchAtom` and `resetFiltersAtom` in `model/useSearchViewModel.ts` and render `ui/SearchHeader.tsx` with zero Jotai imports.

**Solution:**
```ts
// model/useSearchViewModel.ts
import { useAtom, useSetAtom } from "jotai";
import { resetFiltersAtom, searchAtom } from "../state/filterAtoms";

export function useSearchViewModel() {
  const [query, onQueryChange] = useAtom(searchAtom);
  const onReset = useSetAtom(resetFiltersAtom);
  return { query, onQueryChange, onReset };
}
```
```tsx
// ui/SearchHeader.tsx
export function SearchHeader({
  query,
  onQueryChange,
  onReset,
}: {
  query: string;
  onQueryChange: (q: string) => void;
  onReset: () => void;
}) {
  return (
    <div>
      <input value={query} onChange={(e) => onQueryChange(e.target.value)} aria-label="Search" />
      <button type="button" onClick={onReset}>Reset</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Write an isolated Vitest test using createStore()</summary>

Verify `resetFiltersAtom` resets both `searchAtom` and `pageAtom` without touching React.

**Solution:**
```ts
import { createStore } from "jotai";
import { expect, it } from "vitest";
import { pageAtom, resetFiltersAtom, searchAtom } from "./filterAtoms";

it("resets search and page", () => {
  const store = createStore();
  store.set(searchAtom, "react");
  store.set(pageAtom, 4);
  store.set(resetFiltersAtom);
  expect(store.get(searchAtom)).toBe("");
  expect(store.get(pageAtom)).toBe(1);
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Create a writable derived atom for two-way Celsius/Fahrenheit sync</summary>

Extend `fahrenheitAtom` so writing a Fahrenheit value updates `celsiusAtom`.

**Solution:**
```ts
import { atom } from "jotai";

export const celsiusAtom = atom(0);
export const fahrenheitAtom = atom(
  (get) => (get(celsiusAtom) * 9) / 5 + 32,
  (_get, set, nextFahrenheit: number) => {
    set(celsiusAtom, ((nextFahrenheit - 32) * 5) / 9);
  }
);
```

</details>

<details>
<summary>Exercise 6 (Hard): Scope a multi-instance widget with Provider + createStore()</summary>

Render two independent `<CounterWidget />` trees that do not share `countAtom` state.

**Solution:**
```tsx
import { atom, createStore, Provider, useAtom } from "jotai";

const countAtom = atom(0);

function CounterInner() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}

export function DualWidgets() {
  return (
    <>
      <Provider store={createStore()}><CounterInner /></Provider>
      <Provider store={createStore()}><CounterInner /></Provider>
    </>
  );
}
```

</details>

---

**Navigation:** [← Previous: 04 — Redux Toolkit](./04-redux-toolkit.md) | [Module Index](./README.md) | [Next: 06 — State Machines & Statecharts with XState v5 →](./06-xstate-and-state-machines.md)
