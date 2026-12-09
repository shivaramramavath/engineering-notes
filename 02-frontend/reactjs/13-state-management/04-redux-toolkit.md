# Redux Toolkit (RTK v2)

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Redux Toolkit v2, React-Redux v9
- **Bundle / compiler notes**: ~12–15 KB min+gzip (RTK + React-Redux). Vite 8 tree-shakes unused utilities (`createEntityAdapter`, `createListenerMiddleware`, RTK Query). React Compiler 1.0 memoizes `ui/` components, while `createSelector` memoizes derived Redux slices.

---

## 1. Concept Overview

Redux is built on three principles: **a single store, state modified only by dispatching plain-object actions, and pure reducers computing the next state.** **Redux Toolkit (RTK v2)** is the official, batteries-included way to write Redux—eliminating legacy action-type constants, manual `switch` boilerplate, and `connect()` wrappers.

```mermaid
flowchart LR
    UI["ui/ CartPanel (props only)"] -->|"onAdd / onClear"| VM["model/ useCartViewModel"]
    VM -->|"dispatch(itemAdded(item))"| Store["state/ RTK Store (configureStore)"]
    Store -->|"slice reducer (Immer)"| Next["Next Immutable State"]
    Next -->|"useAppSelector + createSelector"| VM
```

In our layered architecture:
- **`state/`**: Holds the Redux store (`configureStore`), feature slices (`createSlice`), memoized selectors (`createSelector`), and `listenerMiddleware`.
- **`model/`**: Calls `useAppSelector` and `useAppDispatch` inside view-model hooks (`useCartViewModel`), returning plain props and callbacks.
- **`ui/`**: Pure presentational components—**never** import `react-redux` or slices directly.

---

## 2. Key Mechanics & Architecture

### When Redux Toolkit Earns Its Place

| Choose Redux Toolkit v2 when… | Prefer Zustand / Context when… |
| :--- | :--- |
| Large team benefits from enforced conventions (slices, actions) | Small/medium app prioritizing minimal boilerplate |
| Multiple features react to the same dispatched event (`extraReducers` / listeners) | State is isolated toggles, modals, or a simple cart |
| Auditability, replayable action logs, and time-travel DevTools matter | Most async work is server caching (use TanStack Query) |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Reducers run synchronously inside `dispatch()`; `useSelector` reads via `useSyncExternalStore` during **Render Phase**. |
| **Batching Semantics** | React-Redux 9 batches subscriber notifications through React 18/19 automatic batching across events and promises. |
| **StrictMode Behavior** | Double-invokes component bodies; selectors must not allocate fresh arrays/objects (use `createSelector`). |
| **React Compiler Impact** | Auto-memoizes `ui/` and `model/` wrappers, but `createSelector` is still required inside `state/` to prevent reference churn on derived arrays. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Feature Slice with `createSlice` & `createSelector` in `state/`

```ts
// features/cart/state/cartSlice.ts
import { createSelector, createSlice, type PayloadAction } from "@reduxjs/toolkit";

export type CartItem = { id: string; name: string; price: number; qty: number };
type CartState = { items: CartItem[] };

const initialState: CartState = { items: [] };

const cartSlice = createSlice({
  name: "cart",
  initialState,
  reducers: {
    itemAdded(state, action: PayloadAction<Omit<CartItem, "qty">>) {
      const existing = state.items.find((i) => i.id === action.payload.id);
      if (existing) existing.qty += 1; // Safe: Immer wraps createSlice reducers
      else state.items.push({ ...action.payload, qty: 1 });
    },
    itemRemoved(state, action: PayloadAction<string>) {
      state.items = state.items.filter((i) => i.id !== action.payload);
    },
    cleared: () => initialState,
  },
});

export const { itemAdded, itemRemoved, cleared } = cartSlice.actions;
export const cartReducer = cartSlice.reducer;

export const selectCartItems = (state: { cart: CartState }) => state.cart.items;
export const selectCartTotal = createSelector([selectCartItems], (items) =>
  items.reduce((sum, item) => sum + item.price * item.qty, 0)
);
```

### Example 2 (Realistic): `setupStore` Factory, Pre-Typed Hooks, `model/` & Pure `ui/`

Exporting `setupStore(preloadedState)` makes isolated testing effortless:

```ts
// app/state/store.ts
import { combineReducers, configureStore } from "@reduxjs/toolkit";
import { useDispatch, useSelector } from "react-redux";
import { cartReducer } from "../../features/cart/state/cartSlice";

const rootReducer = combineReducers({
  cart: cartReducer,
});

export function setupStore(preloadedState?: Partial<RootState>) {
  return configureStore({
    reducer: rootReducer,
    preloadedState,
  });
}

export type RootState = ReturnType<typeof rootReducer>;
export type AppStore = ReturnType<typeof setupStore>;
export type AppDispatch = AppStore["dispatch"];

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

```ts
// features/cart/model/useCartViewModel.ts
import { useAppDispatch, useAppSelector } from "../../../app/state/store";
import {
  cleared,
  itemAdded,
  itemRemoved,
  selectCartItems,
  selectCartTotal,
  type CartItem,
} from "../state/cartSlice";

export function useCartViewModel() {
  const items = useAppSelector(selectCartItems);
  const total = useAppSelector(selectCartTotal);
  const dispatch = useAppDispatch();

  return {
    items,
    total,
    onAdd: (item: Omit<CartItem, "qty">) => dispatch(itemAdded(item)),
    onRemove: (id: string) => dispatch(itemRemoved(id)),
    onClear: () => dispatch(cleared()),
  };
}
```

```tsx
// features/cart/ui/CartView.tsx — pure presentational component, zero react-redux imports
import type { CartItem } from "../state/cartSlice";

type CartViewProps = {
  items: readonly CartItem[];
  total: number;
  onRemove: (id: string) => void;
  onClear: () => void;
};

export function CartView({ items, total, onRemove, onClear }: CartViewProps) {
  return (
    <section aria-label="Shopping cart">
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

### Example 3 (Edge Case): `createListenerMiddleware` for Cross-Cutting Side Effects

```ts
import { createListenerMiddleware } from "@reduxjs/toolkit";
import { cleared } from "./cartSlice";

export const cartListenerMiddleware = createListenerMiddleware();

cartListenerMiddleware.startListening({
  actionCreator: cleared,
  effect: async (_action, listenerApi) => {
    listenerApi.cancelActiveListeners();
    try {
      localStorage.removeItem("cart_draft");
    } catch {
      /* ignore storage errors */
    }
  },
});
```

### Example 4 (Failure Mode & Fix): Unmemoized Array Selector in `useAppSelector`

```ts
// FAILURE MODE: .filter() creates a brand-new array reference on every store action!
// React-Redux 9 logs a dev warning and re-renders the component on unrelated state updates.
// const expensiveItems = useAppSelector((s) => s.cart.items.filter((i) => i.price > 50));

// FIX: memoize with createSelector in state/
import { createSelector } from "@reduxjs/toolkit";
export const selectExpensiveItems = createSelector([selectCartItems], (items) =>
  items.filter((i) => i.price > 50)
);
```

```text
Output:
- Unmemoized selector: React-Redux dev warning "Selector unknown returned a different result when called with the same parameters"
- createSelector: recalculates only when state.cart.items reference changes
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useAppSelector` / `useAppDispatch` inside `ui/`** | Couples presentational components to `<Provider store={store}>`. | Read Redux in `model/use*ViewModel.ts` and pass plain props to `ui/`. |
| **Returning `.filter()` / `.map()` directly in `useAppSelector`** | Allocates a new array reference every dispatch, forcing re-renders. | Wrap derived selectors in `createSelector`. |
| **Mutating AND returning a value in a `createSlice` reducer** | Violates Immer's contract and throws a runtime error. | Either mutate `draft` OR return a new value—never both. |
| **Storing `Date`, functions, or class instances in Redux state** | Breaks Redux DevTools time-travel and RTK's serializable-check middleware. | Store ISO strings or epoch timestamps and format in `domain/`/`model/`. |
| **Hand-writing `createAsyncThunk` for REST API caching** | Rebuilds loading/error/stale-cache logic poorly. | Use **TanStack Query** alongside Redux, or **RTK Query** if staying 100% Redux. |
| **Sharing a single global `store` singleton in tests** | State leaks between test cases. | Export `setupStore(preloadedState)` and create a fresh store per test. |

---

## 5. React Internals: Beneath the Abstraction

React-Redux 9 integrates with React 19 via **`useSyncExternalStore`**:
1. `configureStore` creates a Redux store with `getState`, `dispatch`, and `subscribe`, plus default middleware (`thunk`, `serializableCheck`, `immutableCheck` in dev).
2. `<Provider store={store}>` places the store and a `Subscription` tree into React Context.
3. `useAppSelector(selector)` registers a `useSyncExternalStore` subscription that compares `selector(store.getState())` by `===` (`Object.is` / `shallowEqual` if passed) and triggers a re-render only when the selected value changes.

---

## 6. Performance, Bundling & React Compiler

- **Normalized Collections**: For large relational lists (e.g., 1,000+ entities updated frequently), use `createEntityAdapter<T>()` to store `{ ids, entities }` for $O(1)$ lookups by ID.
- **Bundle Size**: RTK v2 + React-Redux v9 adds ~12–15 KB min+gzip. Enable Vite 8 tree-shaking by importing only needed helpers (`createSlice`, `configureStore`, `createSelector`).
- **React Compiler 1.0**: Auto-memoizes components consuming view-model props, complementing `createSelector`'s state-level memoization.

---

## 7. Accessibility (a11y) & Usability

- **Predictable Async Status**: When tracking client workflow status (`"idle" | "submitting" | "error"`), map error states to `role="alert"` or `aria-live="assertive"` in `ui/` so screen readers announce failures immediately.
- **Disabled Buttons**: Derive `isEmpty` / `canSubmit` via `createSelector` or `model/` and bind `disabled` / `aria-disabled` cleanly in `ui/`.

---

## 8. Testing & Verification Patterns

Test `cartSlice` reducers as pure functions without React, and test `model/` with `setupStore()`:

```tsx
// features/cart/model/useCartViewModel.test.tsx
import { act, renderHook } from "@testing-library/react";
import { Provider } from "react-redux";
import { describe, expect, it } from "vitest";
import { setupStore } from "../../../app/state/store";
import { useCartViewModel } from "./useCartViewModel";

describe("useCartViewModel (RTK)", () => {
  it("adds items and computes memoized total", () => {
    const store = setupStore();
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <Provider store={store}>{children}</Provider>
    );

    const { result } = renderHook(() => useCartViewModel(), { wrapper });
    act(() => result.current.onAdd({ id: "1", name: "Notebook", price: 12 }));

    expect(result.current.items).toHaveLength(1);
    expect(result.current.total).toBe(12);
  });
});
```

---

## 9. Version History & Migration (RTK v1 / React 17 → RTK v2 / React 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RTK v1 + React-Redux 8** | Object-syntax `extraReducers` supported; manual `TypedUseSelectorHook` | Legacy `createStore` still common in older tutorials. |
| **RTK v2 + React-Redux 9 (React 18–19)** | Removed object `extraReducers` (builder callback only); `.withTypes<T>()` on hooks; `selectors` option on `createSlice`; ESM-first | Replace `extraReducers: { ... }` with `extraReducers: (builder) => ...`; use `useSelector.withTypes<RootState>()`. |

---

## 10. Security & Hardening

- **Disable or sanitize Redux DevTools in production**: `configureStore({ devTools: import.meta.env.DEV })` prevents exposing internal state snapshots in production browser extensions.
- **Never store auth tokens or secrets in Redux state** if state is persisted or logged to crash-reporting tools (`actionSanitizer` / `stateSanitizer` in `devTools` options can redact sensitive fields).

---

## 11. Real-World Case Study

**Scenario**: An enterprise order-management portal with 14 feature teams suffered from inconsistent store patterns and untraceable state mutations across 40+ modals and bulk-selection tables.

**Solution**:
1. Standardized on **Redux Toolkit v2** in `state/` (`createSlice` + `createEntityAdapter` for normalized order selections).
2. Added `createListenerMiddleware` to audit-log bulk actions and clear drafts on `session/loggedOut`.
3. Kept all `react-redux` hooks inside `model/use*ViewModel.ts`, keeping 100% of `ui/` design-system components pure and testable without `<Provider>`.

---

## 12. Interview Q&A

<details>
<summary>1. How does createSlice allow "mutating" syntax like state.items.push(...) safely?</summary>
`createSlice` wraps every case reducer with Immer. You are mutating a temporary `Draft` proxy; Immer records the changes and produces a brand-new immutable state object structurally shared with unchanged branches.
</details>

<details>
<summary>2. What is the Immer "mutate OR return" rule?</summary>
Inside a `createSlice` reducer, you may either mutate the `draft` parameter (`state.count += 1`) OR return a brand-new value (`return initialState`), but never both in the same execution path.
</details>

<details>
<summary>3. Why should you use useDispatch.withTypes<AppDispatch>() and useSelector.withTypes<RootState>()?</summary>
Introduced in React-Redux 9.1 / RTK 2, `.withTypes()` creates pre-typed hooks in one place so every `model/` hook gets full `RootState` autocomplete and thunk-aware `AppDispatch` types without repeating generic annotations.
</details>

<details>
<summary>4. Why does React-Redux 9 warn when a selector returns state.items.filter(...)?</summary>
Because `.filter()` allocates a new array reference on every invocation. Even if `state.items` did not change, `prev !== next` is `true`, causing unnecessary re-renders whenever any other slice updates. Use `createSelector` to memoize the result.
</details>

<details>
<summary>5. What was removed in Redux Toolkit v2 regarding extraReducers?</summary>
The legacy object-map syntax (`extraReducers: { [action.type]: ... }`) was removed in RTK v2. You must use the builder callback syntax: `extraReducers: (builder) => { builder.addCase(...) }`.
</details>

<details>
<summary>6. When should you use createListenerMiddleware instead of createAsyncThunk?</summary>
Use `createListenerMiddleware` for reactive side effects triggered by dispatched actions (e.g., syncing preferences, analytics, debounced workflows, or cancelling prior tasks). Reserve `createAsyncThunk` for imperative async flows—and prefer TanStack Query or RTK Query for server caching.
</details>

<details>
<summary>7. Why export a setupStore(preloadedState) factory instead of testing against the app singleton?</summary>
A module-level singleton store retains state across tests, causing flaky, order-dependent failures. `setupStore` creates an isolated store per test with optional `preloadedState` for edge-case setup.
</details>

<details>
<summary>8. How do you keep Redux Toolkit out of your ui/ layer?</summary>
Never import `useAppSelector`, `useAppDispatch`, or slice action creators inside `ui/`. Call them in `model/useFeatureViewModel.ts` and pass plain data and callbacks to `ui/` components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a typed createSlice with an Immer update and a reset reducer</summary>

Create `filterSlice` with `query: string` and `tags: string[]`, supporting `queryChanged`, `tagToggled`, and `reset`.

**Solution:**
```ts
import { createSlice, type PayloadAction } from "@reduxjs/toolkit";

type FilterState = { query: string; tags: string[] };
const initialState: FilterState = { query: "", tags: [] };

const filterSlice = createSlice({
  name: "filters",
  initialState,
  reducers: {
    queryChanged(state, action: PayloadAction<string>) {
      state.query = action.payload;
    },
    tagToggled(state, action: PayloadAction<string>) {
      const idx = state.tags.indexOf(action.payload);
      if (idx >= 0) state.tags.splice(idx, 1);
      else state.tags.push(action.payload);
    },
    reset: () => initialState,
  },
});
```

</details>

<details>
<summary>Exercise 2 (Easy): Unit-test a slice reducer without React</summary>

Test `tagToggled` adds a tag on first dispatch and removes it on second dispatch.

**Solution:**
```ts
import { expect, it } from "vitest";
import reducer, { tagToggled } from "./filterSlice";

it("toggles tags cleanly", () => {
  let state = reducer(undefined, tagToggled("react"));
  expect(state.tags).toEqual(["react"]);
  state = reducer(state, tagToggled("react"));
  expect(state.tags).toEqual([]);
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Memoize a filtered selector with createSelector</summary>

Write `selectActiveTodos` that returns only todos where `!todo.completed` without triggering React-Redux 9 dev warnings.

**Solution:**
```ts
import { createSelector } from "@reduxjs/toolkit";

type Todo = { id: string; title: string; completed: boolean };
const selectAllTodos = (state: { todos: { items: Todo[] } }) => state.todos.items;

export const selectActiveTodos = createSelector([selectAllTodos], (items) =>
  items.filter((t) => !t.completed)
);
```

</details>

<details>
<summary>Exercise 4 (Medium): Build a model/ hook and pure ui/ component for filterSlice</summary>

Keep `react-redux` out of `ui/FilterBar.tsx`.

**Solution:**
```ts
// model/useFilterViewModel.ts
import { useAppDispatch, useAppSelector } from "../../../app/state/store";
import { queryChanged, reset } from "../state/filterSlice";

export function useFilterViewModel() {
  const query = useAppSelector((s) => s.filters.query);
  const dispatch = useAppDispatch();
  return {
    query,
    onQueryChange: (q: string) => dispatch(queryChanged(q)),
    onReset: () => dispatch(reset()),
  };
}
```
```tsx
// ui/FilterBar.tsx
export function FilterBar({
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
      <input value={query} onChange={(e) => onQueryChange(e.target.value)} aria-label="Filter" />
      <button type="button" onClick={onReset}>Reset</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Normalize a collection with createEntityAdapter</summary>

Create `tasksSlice` using `createEntityAdapter<Task>()` with `taskAdded` and `taskUpdated` reducers.

**Solution:**
```ts
import { createEntityAdapter, createSlice } from "@reduxjs/toolkit";

type Task = { id: string; title: string; done: boolean };
const tasksAdapter = createEntityAdapter<Task>();

const tasksSlice = createSlice({
  name: "tasks",
  initialState: tasksAdapter.getInitialState(),
  reducers: {
    taskAdded: tasksAdapter.addOne,
    taskUpdated: tasksAdapter.updateOne,
  },
});

export const tasksSelectors = tasksAdapter.getSelectors(
  (state: { tasks: ReturnType<typeof tasksSlice.getInitialState> }) => state.tasks
);
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a debounced listener middleware for search analytics</summary>

Use `createListenerMiddleware` to delay 300ms after `queryChanged` and cancel previous pending runs.

**Solution:**
```ts
import { createListenerMiddleware } from "@reduxjs/toolkit";
import { queryChanged } from "./filterSlice";

export const analyticsListener = createListenerMiddleware();

analyticsListener.startListening({
  actionCreator: queryChanged,
  effect: async (action, listenerApi) => {
    listenerApi.cancelActiveListeners();
    await listenerApi.delay(300);
    // recordSearch(action.payload)
    void action.payload;
  },
});
```

</details>

---

**Navigation:** [← Previous: 03 — Zustand](./03-zustand.md) | [Module Index](./README.md) | [Next: 05 — Jotai & Atomic State →](./05-jotai-atomic-state.md)
