# Redux Toolkit (`@reduxjs/toolkit`, `react-redux`)

- **Category**: State Management
- **Package**: `@reduxjs/toolkit`, `react-redux`
- **Version tested**: `@reduxjs/toolkit@2.5+`, `react-redux@9.2+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `state/` + `model/` (never imported in `ui/` or `domain/`)

---

## 1. Purpose & When to Use (and Not Use)

Redux Toolkit (RTK) v2 is the official, batteries-included Redux standard. It provides `configureStore`, `createSlice` (with built-in Immer for safe "mutating" syntax), `createEntityAdapter` for normalized collections, and `createListenerMiddleware` for reactive side effects.

**Use `@reduxjs/toolkit` when:**
- Your team already standardizes on Redux or needs strict Redux DevTools time-travel debugging, event-sourcing-style action logs, and `createListenerMiddleware` workflows across complex client state.
- You manage large normalized client entity graphs (`createEntityAdapter`).

**Do NOT use `@reduxjs/toolkit` when:**
- You primarily need server-state caching (fetching, retries, background refetching) — use **TanStack Query** instead of copying server data into Redux.
- Lightweight client UI/session state is all you need — **Zustand** (`zustand`) or **nuqs** (URL state) has far less boilerplate.
- You are tempted to call `useAppSelector` or `useAppDispatch` inside a `ui/` component — keep Redux hooks in `model/` and pass plain props to `ui/`.

---

## 2. Installation & Setup

```bash
npm install @reduxjs/toolkit react-redux
```

Create typed hooks once in `src/app/storeHooks.ts` (`useDispatch.withTypes<AppDispatch>()`, `useSelector.withTypes<RootState>()` — introduced in `react-redux` v9.1+).

---

## 3. Minimal Layered Example

Keep slices and store configuration in `state/`, hook subscriptions in `model/`, and `ui/` 100% Redux-free:

```ts
// features/counter/state/counterSlice.ts
import { createSlice, type PayloadAction } from '@reduxjs/toolkit';

export interface CounterState {
  value: number;
}

const initialState: CounterState = { value: 0 };

export const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    incremented: (state) => {
      state.value += 1;
    },
    addedBy: (state, action: PayloadAction<number>) => {
      state.value += action.payload;
    },
    reset: () => initialState,
  },
});

export const { incremented, addedBy, reset } = counterSlice.actions;
export const counterReducer = counterSlice.reducer;
```

```ts
// app/store.ts
import { configureStore } from '@reduxjs/toolkit';
import { useDispatch, useSelector } from 'react-redux';
import { counterReducer } from '../features/counter/state/counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

```ts
// features/counter/model/useCounterViewModel.ts
import { useAppDispatch, useAppSelector } from '../../../app/store';
import { incremented, reset } from '../state/counterSlice';

export function useCounterViewModel() {
  const count = useAppSelector((s) => s.counter.value);
  const dispatch = useAppDispatch();

  return {
    count,
    onIncrement: () => dispatch(incremented()),
    onReset: () => dispatch(reset()),
  };
}
```

```tsx
// features/counter/ui/CounterView.tsx
// Presentational UI ONLY — zero Redux imports
export interface CounterViewProps {
  count: number;
  onIncrement: () => void;
  onReset: () => void;
}

export function CounterView({ count, onIncrement, onReset }: CounterViewProps) {
  return (
    <div className="flex items-center gap-3 rounded-lg border p-4">
      <span className="font-mono text-lg">{count}</span>
      <button type="button" onClick={onIncrement} className="rounded bg-blue-600 px-3 py-1 text-white">
        +1
      </button>
      <button type="button" onClick={onReset} className="rounded border px-3 py-1">
        Reset
      </button>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `configureStore()` | Creates store with Immer + thunk + DevTools | `app/` / `state/` | Add `listenerMiddleware.middleware` via `getDefaultMiddleware().prepend(...)` |
| `createSlice()` | Declares reducer + typed action creators | `state/` | Immer lets you write mutating syntax safely inside reducers |
| `createEntityAdapter<T>()` | Normalized `{ ids, entities }` CRUD + selectors | `state/` | Avoids `O(n)` array scans for large collections |
| `createSelector()` | Memoized derived selector (Reselect) | `state/` | Prevents new object/array references from triggering re-renders |
| `createListenerMiddleware()` | Reactive side-effect middleware | `state/` | Typed replacement for Redux-Saga for most workflows |
| `useDispatch.withTypes()` / `useSelector.withTypes()` | Pre-typed React-Redux v9.1+ hooks | `app/` / `model/` | Eliminates manual `TypedUseSelectorHook` boilerplate |

---

## 5. Gotchas & Common Mistakes

- **Storing non-serializable values (`Date`, `Map`, `Promise`, class instances) in Redux:** Breaks Redux DevTools time-travel and triggers serializability warnings. Store plain JSON-serializable primitives/objects (e.g. ISO strings).
- **Returning new object/array literals from `useAppSelector` without `createSelector`:** Triggers a re-render on every store dispatch. Memoize derived selectors with `createSelector`.
- **Importing `useAppSelector` / `useAppDispatch` in `ui/`:** Couples presentational components to `<Provider store={store}>` and blocks props-only testing.
- **Duplicating server cache in Redux slices:** Use TanStack Query for server state and keep RTK strictly for client state.

---

## 6. Layer Fit & Replaceability

Redux Toolkit slices live in **`state/`**, store wiring lives in **`app/`**, and selector/dispatch hooks live in **`model/`**. `ui/` components only receive primitive values and event callbacks. Because `ui/` and `domain/` never import `@reduxjs/toolkit` or `react-redux`, you can replace Redux with Zustand at the `state/` + `model/` boundary without touching `ui/` or `domain/`.

---

## 7. Official Links & Further Reading

- [Official Docs (redux-toolkit.js.org)](https://redux-toolkit.js.org/)
- Deep dive in this track: [State Management](../13-state-management/README.md) & [Zustand (`zustand`)](./zustand.md)
