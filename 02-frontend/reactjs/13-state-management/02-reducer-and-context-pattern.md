# Reducer and Context Pattern

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero external dependencies. React Compiler 1.0 preserves stable `dispatch` identity and auto-memoizes derived selector calls in `model/` hooks.

---

## 1. Concept Overview

`useState` excels for independent values, but when one cohesive feature has **multiple named transitions** (adding items, updating quantities, applying coupons, clearing) with business invariants, scattering `setState` calls across handlers becomes fragile.

Combining a **pure reducer** ([`useReducer`](../03-hooks/06-useReducer.md)) with **split React 19 Contexts** gives you structured, event-driven state management with zero external libraries. Components describe *what happened* (`dispatch({ type: "added", ... })`), while the pure reducer decides *how state changes*.

```mermaid
flowchart LR
    UI["ui/ (AddButton, CartList)"] -->|"callbacks"| VM["model/ (useCartViewModel)"]
    VM -->|"dispatch(action)"| D["state/ CartDispatchContext (stable)"]
    D --> R["domain/ cartReducer(state, action)"]
    R --> S["state/ CartStateContext (changes)"]
    S --> VM
```

In our layered architecture:
- **`domain/`**: Pure `cartReducer`, discriminated-union `CartAction`, and derived selectors (`selectCartTotal`)—zero React imports.
- **`state/`**: `CartProvider` splitting `CartStateContext` and `CartDispatchContext` via React 19 `<Context value={...}>`.
- **`model/`**: `useCartViewModel` reading `use(CartStateContext)` and `use(CartDispatchContext)`.
- **`ui/`**: Pure presentational components receiving `items`, `total`, and callbacks (`onAdd`, `onRemove`).

---

## 2. Key Mechanics & Architecture

### Why Split `StateContext` and `DispatchContext`?

React guarantees that `dispatch` returned by `useReducer` has a **permanently stable reference** across renders. By placing `state` and `dispatch` in two separate Contexts:
- Components that only trigger actions (e.g., an "Add to Cart" button) subscribe only to `CartDispatchContext` and **never re-render** when `items` changes.
- Components that display cart state subscribe to `CartStateContext` via `model/`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `reducer(state, action)` runs synchronously during the **Render Phase** on the next render triggered by `dispatch`. |
| **Batching Semantics** | Multiple `dispatch()` calls in the same event/promise batch are queued and processed sequentially in a single re-render. |
| **StrictMode Behavior** | React **double-invokes** `reducer(state, action)` and the lazy `init` function in development to catch impure mutations or side effects. |
| **React Compiler Impact** | `dispatch` is already stable; Compiler auto-memoizes derived computations in `model/` and JSX in `ui/`. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Pure Discriminated-Union Reducer in `domain/`

```ts
// features/cart/domain/cartReducer.ts — zero React imports
export type CartItem = { id: string; name: string; price: number; qty: number };
export type CartState = { items: CartItem[] };

export type CartAction =
  | { type: "added"; item: Omit<CartItem, "qty"> }
  | { type: "removed"; id: string }
  | { type: "quantity_changed"; id: string; qty: number }
  | { type: "cleared" };

export function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case "added": {
      const existing = state.items.find((i) => i.id === action.item.id);
      return {
        items: existing
          ? state.items.map((i) => (i.id === existing.id ? { ...i, qty: i.qty + 1 } : i))
          : [...state.items, { ...action.item, qty: 1 }],
      };
    }
    case "removed":
      return { items: state.items.filter((i) => i.id !== action.id) };

    case "quantity_changed":
      return {
        items:
          action.qty <= 0
            ? state.items.filter((i) => i.id !== action.id)
            : state.items.map((i) => (i.id === action.id ? { ...i, qty: action.qty } : i)),
      };

    case "cleared":
      return state.items.length === 0 ? state : { items: [] };

    default: {
      const _exhaustive: never = action;
      return _exhaustive;
    }
  }
}

export const selectCartCount = (s: CartState) => s.items.reduce((n, i) => n + i.qty, 0);
export const selectCartTotal = (s: CartState) => s.items.reduce((sum, i) => sum + i.price * i.qty, 0);
```

### Example 2 (Realistic): Split Context Provider (`state/`), View-Model (`model/`), and Pure `ui/`

```tsx
// features/cart/state/CartProvider.tsx
import { createContext, use, useEffect, useReducer } from "react";
import { cartReducer, type CartAction, type CartState } from "../domain/cartReducer";

const CartStateContext = createContext<CartState | null>(null);
const CartDispatchContext = createContext<React.Dispatch<CartAction> | null>(null);

function loadInitialCart(): CartState {
  try {
    const raw = localStorage.getItem("cart");
    return raw ? (JSON.parse(raw) as CartState) : { items: [] };
  } catch {
    return { items: [] };
  }
}

export function CartProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(cartReducer, undefined, loadInitialCart);

  useEffect(() => {
    try {
      localStorage.setItem("cart", JSON.stringify(state));
    } catch {
      /* ignore quota/private-mode errors */
    }
  }, [state]);

  return (
    <CartDispatchContext value={dispatch}>
      <CartStateContext value={state}>{children}</CartStateContext>
    </CartDispatchContext>
  );
}

export function useCartState() {
  const state = use(CartStateContext);
  if (!state) throw new Error("useCartState must be used within <CartProvider>");
  return state;
}

export function useCartDispatch() {
  const dispatch = use(CartDispatchContext);
  if (!dispatch) throw new Error("useCartDispatch must be used within <CartProvider>");
  return dispatch;
}
```

```ts
// features/cart/model/useCartViewModel.ts
import { selectCartCount, selectCartTotal, type CartItem } from "../domain/cartReducer";
import { useCartDispatch, useCartState } from "../state/CartProvider";

export function useCartViewModel() {
  const state = useCartState();
  const dispatch = useCartDispatch();

  return {
    items: state.items,
    count: selectCartCount(state),
    total: selectCartTotal(state),
    onAdd: (item: Omit<CartItem, "qty">) => dispatch({ type: "added", item }),
    onRemove: (id: string) => dispatch({ type: "removed", id }),
    onClear: () => dispatch({ type: "cleared" }),
  };
}
```

```tsx
// features/cart/ui/CartView.tsx — pure presentational component
import type { CartItem } from "../domain/cartReducer";

type CartViewProps = {
  items: readonly CartItem[];
  total: number;
  onRemove: (id: string) => void;
  onClear: () => void;
};

export function CartView({ items, total, onRemove, onClear }: CartViewProps) {
  return (
    <section aria-label="Cart">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <span>{item.name} × {item.qty}</span>
            <button type="button" onClick={() => onRemove(item.id)}>Remove</button>
          </li>
        ))}
      </ul>
      <p>Total: ${total.toFixed(2)}</p>
      <button type="button" onClick={onClear} disabled={items.length === 0}>Clear</button>
    </section>
  );
}
```

### Example 3 (Edge Case & Failure Mode): Impure Reducer vs Pure Reducer

```ts
// FAILURE MODE: mutating state + calling Date.now() or fetch() inside reducer
// In StrictMode, React calls the reducer twice, corrupting `state.items`!
// case "added": state.items.push({ ...action.item, addedAt: Date.now() }); return state;

// FIX: generate timestamps/IDs in the model/ handler before dispatching
const onAddWithTimestamp = (item: Omit<CartItem, "qty">) =>
  dispatch({ type: "added", item, addedAt: Date.now() });
```

```text
Output:
- cartReducer({ items: [] }, { type: "added", item: { id: "1", name: "Pen", price: 2 } })
  => { items: [{ id: "1", name: "Pen", price: 2, qty: 1 }] }
- Action-only button using useCartDispatch(): 0 re-renders on cart updates
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useReducer` + `useCartDispatch` inside `ui/`** | Couples UI markup to reducer action shapes and Context Providers. | Dispatch actions inside `model/` view-models and pass `onAdd` / `onRemove` callbacks to `ui/`. |
| **Mutating `state.items.push(...)` in a reducer** | Breaks `Object.is` change detection and fails StrictMode double-invocation checks. | Return new immutable objects/arrays, or use `useImmerReducer` if deeply nested. |
| **Side effects (`fetch`, `localStorage`, `crypto.randomUUID()`) in reducer** | Reducers must be pure functions; StrictMode runs them twice in dev. | Perform I/O and ID generation in `model/` handlers or `useEffect`, then `dispatch` results. |
| **Single Context for both `state` and `dispatch`** | Action-only buttons re-render on every state transition. | Split into `StateContext` and `DispatchContext`. |
| **Omitting the exhaustive `never` check** | Adding a new action union member silently no-ops at runtime. | Add `const _exhaustive: never = action` in `default:`. |
| **Putting server-data fetching state in a reducer** | Rebuilds caching, retries, and deduplication poorly. | Use TanStack Query in `api/` + `model/`, keeping reducers for client workflows. |

---

## 5. React Internals: Beneath the Abstraction

Inside React's Fiber reconciler:
- `useReducer(reducer, initialArg, init)` stores a `Hook` node on `fiber.memoizedState` with a `queue` of pending actions.
- `dispatch` is bound once at mount (`dispatchReducerAction.bind(null, fiber, queue)`), guaranteeing **referential stability** for the lifetime of the component.
- On the next render, React loops over `queue.pending` and computes `nextState = reducer(prevState, action)`. If `Object.is(prevState, nextState)` is `true`, React can bail out of updating `CartStateContext` consumers.

---

## 6. Performance, Bundling & React Compiler

- **Zero Bundle Cost**: Built into `react` (`useReducer`, `createContext`, `use`).
- **No Selective Subscriptions**: Unlike Zustand or Redux, every consumer of `CartStateContext` re-renders whenever *any* field of `CartState` changes. If a state object grows large and components only read small slices, migrate the reducer to Zustand or Redux Toolkit—your pure `cartReducer` ports mechanically.
- **React Compiler 1.0**: Auto-memoizes `model/` return objects and `ui/` JSX, so `CartView` skips DOM work when its derived props (`total`, `items`) haven't changed.

---

## 7. Accessibility (a11y) & Usability

- **Action Feedback**: When `dispatch({ type: "cleared" })` empties a list, ensure focus does not get trapped on a removed row's "Remove" button—move focus to the cart heading or an empty-state message in `ui/`.
- **Disabled States**: Derive `isEmpty` in `model/` or `ui/` props so `disabled={items.length === 0}` is declarative and consistent with `aria-disabled`.

---

## 8. Testing & Verification Patterns

The biggest payoff of `useReducer` is **zero-React unit testing** of all business transitions in `domain/`:

```ts
// features/cart/domain/cartReducer.test.ts
import { describe, expect, it } from "vitest";
import { cartReducer, selectCartTotal } from "./cartReducer";

describe("cartReducer", () => {
  it("increments quantity when adding an existing item", () => {
    const start = { items: [{ id: "1", name: "Pen", price: 2, qty: 1 }] };
    const next = cartReducer(start, { type: "added", item: { id: "1", name: "Pen", price: 2 } });
    expect(next.items[0].qty).toBe(2);
    expect(selectCartTotal(next)).toBe(4);
  });

  it("removes item when quantity_changed <= 0", () => {
    const start = { items: [{ id: "1", name: "Pen", price: 2, qty: 2 }] };
    const next = cartReducer(start, { type: "quantity_changed", id: "1", qty: 0 });
    expect(next.items).toEqual([]);
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useReducer` + `<Ctx.Provider>` + `useContext` | Updates inside `setTimeout`/Promises were not batched. |
| **React 18** | Automatic batching; StrictMode double-invokes reducers in dev | Ensure reducers are strictly pure and return new references. |
| **React 19** | `<Ctx value={...}>` + `use(Ctx)`; `useActionState` for form-bound reducers | Use `useActionState` for `<form action>` workflows; keep `useReducer` + Context for shared client state. |

---

## 10. Security & Hardening

- **Validate `localStorage` on lazy init**: `JSON.parse(raw) as CartState` trusts unvalidated storage. In production, parse with a Zod schema in `domain/` so tampered or outdated storage shapes cannot crash `cartReducer`.
- **Never store sensitive tokens in reducer Context**: Keep auth tokens out of client-side `localStorage` persistence.

---

## 11. Real-World Case Study

**Scenario**: A multi-step onboarding wizard had 9 `useState` calls scattered across 4 step components, leading to out-of-sync `stepIndex` and `completedSteps` bugs.

**Solution**:
1. Modeled all transitions (`"next_step"`, `"prev_step"`, `"step_validated"`, `"reset"`) as a pure `wizardReducer` in `domain/`.
2. Wrapped the wizard route in `<WizardProvider>` (`state/`) with split State/Dispatch contexts.
3. Connected each step via `model/useWizardStepViewModel.ts` to pure `ui/` step forms.
4. Achieved 100% unit-test coverage on step transitions without mounting React.

---

## 12. Interview Q&A

<details>
<summary>1. Why split StateContext and DispatchContext in the Reducer + Context pattern?</summary>
React guarantees `dispatch` never changes reference across renders. Putting `dispatch` in its own Context allows action-triggering components (like an "Add to Cart" button) to avoid re-rendering when state changes.
</details>

<details>
<summary>2. Why must reducers be pure functions?</summary>
React may invoke a reducer multiple times during the Render Phase (including intentional double-invocation in StrictMode). Side effects, mutations, or non-deterministic calls (`Date.now()`, `Math.random()`) inside a reducer cause bugs and inconsistent state.
</details>

<details>
<summary>3. What does the lazy initializer (3rd argument to useReducer) do?</summary>
`useReducer(reducer, initialArg, init)` calls `init(initialArg)` only once during initial mount, avoiding expensive work like `JSON.parse(localStorage.getItem(...))` on every render.
</details>

<details>
<summary>4. How does the exhaustive never check protect TypeScript reducers?</summary>
Assigning `const _exhaustive: never = action` in the `default:` branch forces a compile-time error whenever a new action type is added to the discriminated union but not yet handled in the `switch`.
</details>

<details>
<summary>5. When should you use Immer (useImmerReducer) vs plain spreads?</summary>
Use plain spreads for flat or 1–2 level state objects. Consider `useImmerReducer` only when updating deeply nested trees (3+ levels) where manual spreading becomes error-prone.
</details>

<details>
<summary>6. What is the main performance limitation of Reducer + Context?</summary>
`CartStateContext` has no selector mechanism. Every component that reads `CartStateContext` re-renders whenever any field of `CartState` changes, even if that component only displays an unrelated slice.
</details>

<details>
<summary>7. How do you handle async API calls with useReducer?</summary>
Keep async calls outside the reducer—either in `model/` event handlers that `dispatch` start/success/error actions, or better yet, use TanStack Query for server data and keep `useReducer` strictly for client state.
</details>

<details>
<summary>8. How easy is it to migrate from useReducer + Context to Zustand or Redux Toolkit?</summary>
Very easy if you kept `domain/cartReducer.ts` pure and hid Context behind `model/useCartViewModel.ts`. The reducer maps directly to a Redux `createSlice` or Zustand store action, and `ui/` requires zero changes.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a "coupon_applied" action with exhaustive TypeScript checking</summary>

Extend `CartAction` with `{ type: "coupon_applied"; code: string; discountPct: number }` and handle it in `cartReducer`.

**Solution:**
```ts
type CartState = { items: CartItem[]; discountPct: number };
type CartAction =
  | { type: "cleared" }
  | { type: "coupon_applied"; code: string; discountPct: number };

function reducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case "coupon_applied":
      return { ...state, discountPct: Math.min(Math.max(action.discountPct, 0), 100) };
    case "cleared":
      return { items: [], discountPct: 0 };
    default: {
      const _exhaustive: never = action;
      return _exhaustive;
    }
  }
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Write a pure unit test for a reducer transition</summary>

Test that dispatching `"cleared"` on an already-empty cart returns the exact same state reference (`toBe`).

**Solution:**
```ts
import { expect, it } from "vitest";
import { cartReducer } from "./cartReducer";

it("returns the same reference when clearing an already empty cart", () => {
  const empty = { items: [] };
  expect(cartReducer(empty, { type: "cleared" })).toBe(empty);
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a split State + Dispatch Provider using React 19 syntax</summary>

Create `FilterProvider` with `<FilterStateContext value={state}>` and `<FilterDispatchContext value={dispatch}>`.

**Solution:**
```tsx
const FilterStateContext = createContext<{ query: string } | null>(null);
const FilterDispatchContext = createContext<React.Dispatch<{ type: "set_query"; query: string }> | null>(null);

export function FilterProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(
    (s: { query: string }, a: { type: "set_query"; query: string }) => ({ query: a.query }),
    { query: "" }
  );
  return (
    <FilterDispatchContext value={dispatch}>
      <FilterStateContext value={state}>{children}</FilterStateContext>
    </FilterDispatchContext>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Create a model/ view-model hook and pure ui/ ResetButton</summary>

Ensure `ui/ResetButton.tsx` has zero `useContext` or `use` imports.

**Solution:**
```ts
// model/useResetCartViewModel.ts
import { selectCartCount } from "../domain/cartReducer";
import { useCartDispatch, useCartState } from "../state/CartProvider";

export function useResetCartViewModel() {
  const count = selectCartCount(useCartState());
  const dispatch = useCartDispatch();
  return { isDisabled: count === 0, onReset: () => dispatch({ type: "cleared" }) };
}
```
```tsx
// ui/ResetButton.tsx
export function ResetButton({ isDisabled, onReset }: { isDisabled: boolean; onReset: () => void }) {
  return <button type="button" disabled={isDisabled} onClick={onReset}>Reset</button>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Implement undo/redo history in a pure reducer</summary>

Wrap `CartState` in `{ past: CartState[]; present: CartState; future: CartState[] }` and support `"undo"` and `"redo"` actions.

**Solution:**
```ts
type HistoryState<T> = { past: T[]; present: T; future: T[] };
type HistoryAction<A> = A | { type: "undo" } | { type: "redo" };

function withUndo<T, A extends { type: string }>(
  inner: (state: T, action: A) => T
) {
  return (state: HistoryState<T>, action: HistoryAction<A>): HistoryState<T> => {
    if (action.type === "undo") {
      if (state.past.length === 0) return state;
      const previous = state.past[state.past.length - 1];
      return { past: state.past.slice(0, -1), present: previous, future: [state.present, ...state.future] };
    }
    if (action.type === "redo") {
      if (state.future.length === 0) return state;
      const [next, ...rest] = state.future;
      return { past: [...state.past, state.present], present: next, future: rest };
    }
    const nextPresent = inner(state.present, action as A);
    if (nextPresent === state.present) return state;
    return { past: [...state.past, state.present], present: nextPresent, future: [] };
  };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Refactor an impure reducer that generates IDs internally</summary>

Move `crypto.randomUUID()` out of the reducer into the `model/` action creator so StrictMode double-invocation produces deterministic results.

**Solution:**
```ts
// domain/noteReducer.ts
export type NoteAction = { type: "note_added"; id: string; text: string };
export function noteReducer(state: Array<{ id: string; text: string }>, action: NoteAction) {
  if (action.type === "note_added") return [...state, { id: action.id, text: action.text }];
  return state;
}

// model/useNotesViewModel.ts
export function createAddNoteHandler(dispatch: React.Dispatch<NoteAction>) {
  return (text: string) => dispatch({ type: "note_added", id: crypto.randomUUID(), text });
}
```

</details>

---

**Navigation:** [← Previous: 01 — Context Patterns and Performance](./01-context-patterns-and-performance.md) | [Module Index](./README.md) | [Next: 03 — Zustand →](./03-zustand.md)
