# Thinking in React

- **Topic**: `01-fundamentals`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes pure render expressions and callbacks; keeping components pure and layered enables full compiler optimization with zero manual `useMemo`/`useCallback`.

> **Prerequisites:** [`../00-setup/README.md`](../00-setup/README.md)

---

## 1. Concept Overview

React is a **declarative UI library**: instead of issuing step-by-step DOM mutations (`button.disabled = true`, `spinner.style.display = "block"`), you describe what the UI should look like for any given state (`UI = f(state)`), and React reconciles the DOM to match.

In production React applications, "Thinking in React" extends the classic five-step UI decomposition with **strict layer separation**:

```mermaid
flowchart LR
  D["domain/ (Pure TS: types, filter rules)"] --> A["api/ (ApiClient interface + fake/HTTP)"]
  D --> S["state/ (Client UI state / URL state)"]
  A --> M["model/ (use*ViewModel hook + thin container)"]
  S --> M
  D --> M
  M -- "props + callbacks" --> U["ui/ (Presentational components ONLY)"]
```

- **`domain/`** holds pure TypeScript types and business rules (e.g., `filterProducts`).
- **`api/`** defines `ApiClient` interfaces and implementations.
- **`model/`** owns state, derived computations, and inverse data-flow handlers.
- **`ui/`** receives plain props and emits events—never importing `api/`, `state/`, `model/`, or `domain/` business logic.

---

## 2. Key Mechanics & Architecture

The repeatable five-step workflow for turning any design into maintainable React code:

1. **Break the UI into a component hierarchy**: Draw boundaries around single responsibilities (`FilterableProductTable` → `SearchBar` + `ProductTable` → `ProductCategoryRow` + `ProductRow`).
2. **Build a static version first**: Render from hard-coded props in `ui/` with zero state or interactivity.
3. **Find the minimal state**: Keep only data that changes over time, is not passed via props, and cannot be computed from existing state/props.
4. **Decide where state lives**: Place shared state in the closest common ancestor (or a `model/` view-model hook) rather than duplicating it.
5. **Add inverse data flow**: Data flows down via props; child interactions flow up via callback props (`onQueryChange`, `onToggleInStock`).

### Technical Characteristics Table

| Characteristic | Behavior in React 19 |
| :--- | :--- |
| **Execution Phase** | Component functions execute during the **Render Phase** (pure, interruptible); DOM updates and effects run in the **Commit Phase**. |
| **Batching Semantics** | Automatic batching groups multiple state updates across events, promises, `setTimeout`, and native listeners into a single re-render. |
| **StrictMode Behavior** | Development-only double-invocation of component renders and effects exposes impure state mutations or missing effect cleanups. |
| **React Compiler Impact** | React Compiler 1.0 statically analyzes pure components and auto-memoizes derived values and JSX subtrees without manual `memo`. |

---

## 3. Real-World Code Examples

### Basic: Declarative vs. Imperative Thinking

```tsx
// ❌ Imperative: manual DOM synchronization drifts out of sync
// button.disabled = isLoading;
// statusEl.textContent = isLoading ? 'Saving...' : 'Saved';

// ✅ Declarative UI component (ui/SaveButtonView.tsx): UI = f(props)
export interface SaveButtonViewProps {
  isLoading: boolean;
  onSave: () => void;
}

export function SaveButtonView({ isLoading, onSave }: SaveButtonViewProps) {
  return (
    <button type="button" disabled={isLoading} onClick={onSave}>
      {isLoading ? 'Saving...' : 'Save'}
    </button>
  );
}
```

### Realistic Layered Example: Filterable Product Catalog

**1. `domain/catalog.ts` (Pure TypeScript, zero React):**

```ts
export interface Product {
  readonly id: string;
  readonly name: string;
  readonly category: 'Fruits' | 'Vegetables';
  readonly priceCents: number;
  readonly inStock: boolean;
}

export interface ProductFilter {
  readonly query: string;
  readonly inStockOnly: boolean;
}

export function filterProducts(
  products: readonly Product[],
  filter: ProductFilter,
): Product[] {
  const normalized = filter.query.trim().toLowerCase();
  return products.filter((p) => {
    if (filter.inStockOnly && !p.inStock) return false;
    if (normalized && !p.name.toLowerCase().includes(normalized)) return false;
    return true;
  });
}
```

**2. `model/useCatalogViewModel.ts` (Minimal state + derived data + inverse flow):**

```ts
import { useState } from 'react';
import { filterProducts, type Product } from '../domain/catalog';

export function useCatalogViewModel(products: readonly Product[]) {
  const [query, setQuery] = useState('');
  const [inStockOnly, setInStockOnly] = useState(false);

  // Derived during render — never stored in state!
  const visibleProducts = filterProducts(products, { query, inStockOnly });

  return {
    state: { query, inStockOnly, visibleProducts },
    actions: { setQuery, setInStockOnly },
  };
}
```

**3. `ui/CatalogViews.tsx` (Presentational ONLY: props in, events out):**

```tsx
export interface SearchBarViewProps {
  query: string;
  inStockOnly: boolean;
  onQueryChange: (next: string) => void;
  onInStockChange: (next: boolean) => void;
}

export function SearchBarView({
  query,
  inStockOnly,
  onQueryChange,
  onInStockChange,
}: SearchBarViewProps) {
  return (
    <form role="search" onSubmit={(e) => e.preventDefault()}>
      <label htmlFor="catalog-search">Search products</label>
      <input
        id="catalog-search"
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
      />
      <label>
        <input
          type="checkbox"
          checked={inStockOnly}
          onChange={(e) => onInStockChange(e.target.checked)}
        />
        Only show products in stock
      </label>
    </form>
  );
}
```

### Edge Case & Failure Mode: Storing Derived State

```tsx
// ❌ Failure Mode: derived `filtered` state falls out of sync when `products` prop updates
function BadCatalog({ products }: { products: readonly Product[] }) {
  const [query, setQuery] = useState('');
  const [filtered, setFiltered] = useState(products); // stale snapshot!
  return <div>{filtered.length}</div>;
}

// ✅ Fix: compute `filtered` directly from `products` and `query` during render
function GoodCatalog({ products }: { products: readonly Product[] }) {
  const [query, setQuery] = useState('');
  const filtered = filterProducts(products, { query, inStockOnly: false });
  return <div>{filtered.length}</div>;
}
```

### Modern React 19 Pattern: Thin Container + Compiler-Ready Purity

```tsx
// model/CatalogContainer.tsx — wires view-model to pure ui/ views
import type { Product } from '../domain/catalog';
import { useCatalogViewModel } from './useCatalogViewModel';
import { SearchBarView } from '../ui/CatalogViews';

export function CatalogContainer({ products }: { products: readonly Product[] }) {
  const { state, actions } = useCatalogViewModel(products);
  return (
    <SearchBarView
      query={state.query}
      inStockOnly={state.inStockOnly}
      onQueryChange={actions.setQuery}
      onInStockChange={actions.setInStockOnly}
    />
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Storing derived data in `useState`** | Filtered lists or totals drift out of sync with source state/props. | Compute derived values inline during render (or let React Compiler memoize). |
| **Duplicating props into state** | `useState(props.initial)` ignores subsequent parent prop updates. | Read the prop directly, or key the component to reset intentionally. |
| **Fat UI components (`ui/` calling `fetch`)** | Couples visual markup to transport, caching, and business rules. | Move fetching to `api/`, orchestration to `model/`, and pass plain props to `ui/`. |
| **Lifting all state to `App` root** | Causes broad tree re-renders and prop-drilling noise. | Place state in the closest common ancestor or feature `model/` hook. |
| **Skipping the static UI step** | Mixing layout and state logic early obscures component boundaries. | Build props-only `ui/` components first, then wire `model/` state. |
| **Mutating props or arrays in render** | Breaks React's immutability contract and StrictMode purity checks. | Use non-mutating methods (`filter`, `map`, spread) to produce new references. |

---

## 5. React Internals: Beneath the Abstraction

React translates your declarative component tree into **Fiber nodes**—internal JavaScript objects tracking component type, props, state hooks, and child/sibling links. During the **Render Phase**, React walks the work-in-progress Fiber tree, calling component functions to produce React elements and diffing them against the current tree. Because rendering is pure (`UI = f(state)`), React can pause, abort, or prioritize urgent **lanes** (like typing in `SearchBarView`) before committing DOM mutations in the **Commit Phase**.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0** relies on components being pure functions of props and state. When you keep business rules in `domain/` and presentational markup in `ui/`, the compiler automatically memoizes `visibleProducts` and child JSX elements.
- **Minimal state = minimal re-renders**: Keeping `query` and `inStockOnly` in a local feature `model/` hook prevents unrelated parts of the app from re-rendering on every keystroke.

---

## 7. Accessibility (a11y) & Usability

- Pair every form control with a `<label htmlFor="...">` or wrapping `<label>` so screen readers announce the input's purpose.
- Use semantic landmarks (`<form role="search">`, `<table>`, `<thead>`, `<tbody>`) when decomposing UI boxes into components.
- Ensure interactive controls are native `<button>` or `<input>` elements rather than clickable `<div>`s.

---

## 8. Testing & Verification Patterns

Each layer tests cleanly in isolation:

```tsx
// 1. domain/ unit test (Vitest — zero React, zero DOM)
import { describe, expect, it } from 'vitest';
import { filterProducts } from './domain/catalog';

it('filters by query and stock status', () => {
  const items = [
    { id: '1', name: 'Apple', category: 'Fruits', priceCents: 150, inStock: true },
    { id: '2', name: 'Spinach', category: 'Vegetables', priceCents: 200, inStock: false },
  ] as const;

  expect(filterProducts(items, { query: 'app', inStockOnly: true })).toHaveLength(1);
});

// 2. ui/ props-only test (Vitest + RTL — zero providers, zero router)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { SearchBarView } from './ui/CatalogViews';

it('emits onQueryChange when user types', async () => {
  const user = userEvent.setup();
  const onQueryChange = vi.fn();
  render(
    <SearchBarView
      query=""
      inStockOnly={false}
      onQueryChange={onQueryChange}
      onInStockChange={() => {}}
    />,
  );
  await user.type(screen.getByRole('searchbox'), 'a');
  expect(onQueryChange).toHaveBeenCalledWith('a');
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Batched updates only inside React event handlers. | Async callbacks (`setTimeout`, `fetch`) triggered multiple renders. |
| **React 18** | Introduced automatic batching across all updates and Concurrent Rendering. | Requires `createRoot`; pure render functions became critical. |
| **React 19** | Actions (`useActionState`), `use()`, `ref` as prop, React Compiler 1.0 GA. | Remove manual `useMemo`/`useCallback` boilerplate when Compiler is enabled. |

---

## 10. Security & Hardening

- **One-way data flow & escaping**: React escapes text interpolated in JSX (`{product.name}`), neutralizing HTML injection by default.
- **No `eval` or dynamic DOM writes**: Declarative rendering avoids `innerHTML` sinks that plague imperative DOM manipulation.
- **Boundary isolation**: Keeping `api/` transport and validation schemas out of `ui/` prevents accidental leakage of tokens or raw API payloads into presentational props.

---

## 11. Real-World Case Study

**Refactoring a Fat Dashboard Table:** A legacy `ProductDashboard.tsx` mixed `fetch('/api/products')`, `useState` for `filteredProducts`, and 300 lines of `<table>` JSX. Every filter tweak triggered duplicate network calls and broke unit tests. Splitting it into `domain/catalog.ts` (pure filter/sort rules), `api/catalogApi.ts` (`CatalogApiClient` interface), `model/useCatalogViewModel.ts` (minimal `query`/`inStockOnly` state), and `ui/ProductTableView.tsx` (props-only table) cut test setup time to milliseconds and made the `ui/` components reusable across mobile and desktop shells.

---

## 12. Interview Q&A

<details>
<summary>1. What does "UI = f(state)" mean in React?</summary>
It means a component is a pure function mapping props and state to a description of the UI. Rather than mutating the DOM imperatively, you update state and let React compute and apply the minimal DOM diff.
</details>

<details>
<summary>2. How do you decide if a value belongs in React state?</summary>
Ask three questions: Does it change over time? Is it passed from a parent via props? Can it be computed from existing state or props? Only if the answers are Yes, No, No does it belong in state.
</details>

<details>
<summary>3. Why should you build a static version before adding state?</summary>
Building static `ui/` components first separates structural composition and props design from state placement and event wiring, preventing premature coupling.
</details>

<details>
<summary>4. What is "lifting state up" and when is it needed?</summary>
When two sibling components need to read or update the same data, move that state to their closest common ancestor (or shared `model/` hook) and pass values down and callbacks up. See [`../02-state-and-rendering/02-state-structure-and-lifting.md`](../02-state-and-rendering/02-state-structure-and-lifting.md).
</details>

<details>
<summary>5. What is inverse data flow?</summary>
Data flows down the tree via props, while user actions flow up via callback props (such as `onQueryChange`) passed from parent to child.
</details>

<details>
<summary>6. Why is storing derived data in state an anti-pattern?</summary>
Derived state creates a second source of truth that easily falls out of sync when source props or state change, requiring error-prone synchronization effects.
</details>

<details>
<summary>7. How does StrictMode help enforce "Thinking in React"?</summary>
In development, StrictMode double-invokes component functions and effects to surface impure render logic, prop mutations, or missing cleanup functions.
</details>

<details>
<summary>8. Why keep `domain/` and `api/` out of `ui/` components?</summary>
Presentational `ui/` components become trivial to test with plain props, reusable across features, and decoupled from network or store changes.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Identify Minimal State</summary>
Given `items` (prop), `searchQuery`, `filteredItems`, and `itemCount`, which belong in `useState`?

```ts
// Solution: Only `searchQuery` belongs in state.
// `items` comes from props; `filteredItems` and `itemCount` are derived during render.
```
</details>

<details>
<summary>Exercise 2 (Easy): Convert Imperative Toggle to Declarative</summary>
Rewrite an imperative status banner into a pure `ui/` component.

```tsx
export function StatusBannerView({ isOnline }: { isOnline: boolean }) {
  return <p role="status">{isOnline ? 'Connected' : 'Offline'}</p>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Extract a Pure Domain Filter</summary>
Move inline `.filter()` logic out of a component into `domain/tasks.ts` and consume it in a view-model.

```ts
// domain/tasks.ts
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly completed: boolean;
}

export function getOpenTasks(tasks: readonly Task[]): Task[] {
  return tasks.filter((t) => !t.completed);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Add Inverse Data Flow</summary>
Wire a reset button in `SearchBarView` that clears `query` via a callback prop.

```tsx
export function ResettableSearchView({
  query,
  onQueryChange,
  onReset,
}: {
  query: string;
  onQueryChange: (next: string) => void;
  onReset: () => void;
}) {
  return (
    <div>
      <input value={query} onChange={(e) => onQueryChange(e.target.value)} />
      <button type="button" onClick={onReset}>
        Clear
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Refactor a Fat Component into Layered Modules</summary>
Split a component that fetches products and renders a table into `api/`, `domain/`, `model/`, and `ui/` layers.

```tsx
// ui/ProductRowView.tsx (pure UI only)
export function ProductRowView({
  name,
  formattedPrice,
}: {
  name: string;
  formattedPrice: string;
}) {
  return (
    <tr>
      <td>{name}</td>
      <td>{formattedPrice}</td>
    </tr>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Eliminate Stale Derived State Bug</summary>
Fix a cart summary component that caches `totalCents` in `useState` and misses prop updates.

```tsx
// Solution: derive `totalCents` directly during render
export function CartSummaryView({ pricesCents }: { pricesCents: readonly number[] }) {
  const totalCents = pricesCents.reduce((sum, n) => sum + n, 0);
  return <p>Total: ${(totalCents / 100).toFixed(2)}</p>;
}
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: JSX →](./01-jsx.md)
