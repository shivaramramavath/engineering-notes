# useReducer

- **Topic**: `03-hooks`
- **React version**: React 19+ (`useReducer` with TypeScript 7.0 discriminated union actions & exhaustive `never` checks)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 treats `dispatch` as permanently stable and preserves pure `domain/` reducer calls without extra allocations.

---

## 1. Concept Overview

`useReducer(reducer, initialArg, init?)` manages complex state transitions by separating **what happened** (`dispatch(action)`) from **how state updates** (`reducer(state, action) => nextState`). Instead of scattering multiple `useState` setters across event handlers, a single pure reducer transitions state atomically.

```mermaid
flowchart LR
  UI["ui/: User clicks Submit"] -->|onSubmit()| VM["model/: dispatch({ type: 'submitted' })"]
  VM --> R["domain/: pure reducer(state, action)"]
  R -->|New State Snapshot| UI
```

In our layered architecture:
- **`domain/`**: Owns the **pure reducer function**, state types, and discriminated-union `Action` types — 100% framework-free TypeScript, testable with zero React.
- **`model/`**: Calls `useReducer(domainReducer, initialState)` inside `use*ViewModel`, exposing `{ state, actions }` (hiding raw `dispatch` or wrapping it in semantic action methods).
- **`ui/`**: Receives plain state props and callback props (`onAdd`, `onToggle`) — never imports the reducer or `dispatch` directly.

---

## 2. Key Mechanics & Architecture

1. **Pure Reducer Contract:** `(state, action) => nextState` must be pure:
   - Never mutate `state` in place (return new objects/arrays).
   - No side effects (`fetch`, `Date.now()`, `Math.random()`, `localStorage`). Generate IDs/timestamps in `model/` handlers and pass them in the action payload.
   - Return a value from every `switch` branch; use `never` exhaustiveness in `default` to catch typos at compile time.
2. **Event-Named Actions:** Name actions after **what happened** (`'item_added'`, `'checkout_submitted'`), not setter commands (`'set_items'`).
3. **Lazy Initialization:** `useReducer(reducer, initialArg, init)` runs `init(initialArg)` **once** on mount.
4. **Stable `dispatch` Identity:** Like `setState`, `dispatch` never changes identity across renders, making it safe to pass down or include in Contexts without triggering re-renders.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `dispatch` queues action; `reducer` runs during next Render phase |
| **Batching Semantics** | Multiple `dispatch()` calls in one event are batched and reduced sequentially in one render |
| **StrictMode Behavior** | Double-invokes `reducer` and `init` in dev to catch impure mutations or side effects |
| **React Compiler Impact** | `dispatch` is guaranteed stable and omitted from auto-memoized dependency lists |

---

## 3. Real-World Code Examples

### Basic: Exhaustive Discriminated Union Reducer

```ts
type CounterState = { count: number; step: number };
type CounterAction =
  | { type: 'incremented' }
  | { type: 'step_changed'; step: number }
  | { type: 'reset' };

function counterReducer(state: CounterState, action: CounterAction): CounterState {
  switch (action.type) {
    case 'incremented':
      return { ...state, count: state.count + state.step };
    case 'step_changed':
      return { ...state, step: Math.max(1, action.step) };
    case 'reset':
      return { count: 0, step: 1 };
    default: {
      const _exhaustive: never = action;
      throw new Error(`Unhandled action: ${JSON.stringify(_exhaustive)}`);
    }
  }
}
```

### Realistic: Layered Shopping Cart (`domain/` + `model/` + `ui/`)

```ts
// features/cart/domain/cartReducer.ts (pure TS — zero React)
export interface CartItem {
  id: string;
  name: string;
  qty: number;
}

export interface CartState {
  items: CartItem[];
  status: 'idle' | 'submitted';
}

export type CartAction =
  | { type: 'item_added'; id: string; name: string }
  | { type: 'item_removed'; id: string }
  | { type: 'cart_submitted' }
  | { type: 'cart_reset' };

export function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case 'item_added': {
      const existing = state.items.find((i) => i.id === action.id);
      const items = existing
        ? state.items.map((i) => (i.id === action.id ? { ...i, qty: i.qty + 1 } : i))
        : [...state.items, { id: action.id, name: action.name, qty: 1 }];
      return { ...state, items };
    }
    case 'item_removed':
      return { ...state, items: state.items.filter((i) => i.id !== action.id) };
    case 'cart_submitted':
      return { ...state, status: 'submitted' };
    case 'cart_reset':
      return { items: [], status: 'idle' };
    default: {
      const _exhaustive: never = action;
      throw new Error(`Unhandled action: ${JSON.stringify(_exhaustive)}`);
    }
  }
}
```

```ts
// features/cart/model/useCartViewModel.ts
import { useReducer } from 'react';
import { cartReducer, type CartState } from '../domain/cartReducer';

const initialCartState: CartState = { items: [], status: 'idle' };

export function useCartViewModel() {
  const [state, dispatch] = useReducer(cartReducer, initialCartState);

  return {
    items: state.items,
    status: state.status,
    addItem: (id: string, name: string) => dispatch({ type: 'item_added', id, name }),
    removeItem: (id: string) => dispatch({ type: 'item_removed', id }),
    submit: () => dispatch({ type: 'cart_submitted' }),
    reset: () => dispatch({ type: 'cart_reset' }),
  };
}
```

```tsx
// features/cart/ui/CartView.tsx (UI only — props in, events out)
export interface CartViewProps {
  items: Array<{ id: string; name: string; qty: number }>;
  status: 'idle' | 'submitted';
  onRemove: (id: string) => void;
  onSubmit: () => void;
}

export function CartView({ items, status, onRemove, onSubmit }: CartViewProps) {
  return (
    <section aria-label="Shopping cart">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            {item.name} × {item.qty}
            <button type="button" onClick={() => onRemove(item.id)}>Remove</button>
          </li>
        ))}
      </ul>
      <button type="button" disabled={items.length === 0 || status === 'submitted'} onClick={onSubmit}>
        {status === 'submitted' ? 'Submitted' : 'Checkout'}
      </button>
    </section>
  );
}
```

### Edge Case: Lazy Initialization with 3rd Argument

```ts
function initCart(savedIds: string[]): CartState {
  return { items: savedIds.map((id) => ({ id, name: id, qty: 1 })), status: 'idle' };
}

const [state, dispatch] = useReducer(cartReducer, savedIds, initCart);
```

### Failure Mode & Fix: Side Effects Inside Reducer

Never call `fetch()`, `crypto.randomUUID()`, or `localStorage.setItem()` inside `cartReducer`. StrictMode runs reducers twice in dev, which would generate two different UUIDs or fire duplicate network requests. Compute side effects in `model/` handlers and dispatch pure results.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mutating `state.items.push(...)` in reducer | Breaks immutability & bailout comparison | Return new array `[...state.items, item]` |
| Calling `fetch` or `Date.now()` in reducer | StrictMode double-invokes reducers; breaks purity | Run side effects in `model/` handler; pass result in action |
| Naming actions `'set_name'`, `'set_email'` | Reinvents `useState` with extra boilerplate | Model domain events (`'profile_updated'`, `'form_reset'`) |
| Omitting `default: throw` / `never` check | Silent no-op on typos or missing cases | Add exhaustive `never` check in `default` |
| Using `useReducer` for a single boolean toggle | Unnecessary ceremony for trivial state | Use `useState(false)` until transitions become coupled |
| Putting `reducer` inside `ui/` component file | Couples domain state machine to JSX rendering | Keep reducer in `domain/` and `useReducer` in `model/` |

---

## 5. React Internals: Beneath the Abstraction

`useState` is actually built on top of `useReducer` inside React's Fiber reconciler. Each `useReducer` hook stores `{ memoizedState, queue: { pending, dispatch, lastRenderedReducer, lastRenderedState } }`.

When `dispatch(action)` is called, React **eagerly** computes `nextState = lastRenderedReducer(lastRenderedState, action)` if the queue is empty; if `Object.is(nextState, lastRenderedState)` is `true`, React bails out **before** even scheduling a re-render. Otherwise, it queues the action and schedules a render pass.

---

## 6. Performance, Bundling & React Compiler

- **Stable `dispatch`:** Passing `dispatch` to memoized child components or Context never invalidates `React.memo` or React Compiler 1.0 caches.
- **Pure `domain/` Reducers:** Because reducers are plain TypeScript functions with zero React imports, they tree-shake cleanly and add negligible bundle weight.
- **Atomic State Machines:** Updating 4 related fields in 1 `dispatch` guarantees 1 render pass instead of 4 separate `setState` mental models.

---

## 7. Accessibility (a11y) & Usability

- Modeling `status: 'idle' | 'submitting' | 'submitted' | 'error'` in a reducer guarantees buttons never get stuck `disabled` with an error message, and `<output role="status">` always reflects a valid, mutually exclusive state.

---

## 8. Testing & Verification Patterns

Because `cartReducer` lives in `domain/`, you can unit-test every transition with **zero React and zero DOM** — fast, deterministic, and 100% pure:

```ts
// domain/cartReducer.test.ts (runs directly in Node.js / Vitest)
import assert from 'node:assert/strict';
import { cartReducer, type CartState } from './cartReducer.ts';

const s0: CartState = { items: [], status: 'idle' };
const s1 = cartReducer(s0, { type: 'item_added', id: 'sku-1', name: 'Keyboard' });
const s2 = cartReducer(s1, { type: 'item_added', id: 'sku-1', name: 'Keyboard' });
const s3 = cartReducer(s2, { type: 'cart_submitted' });

assert.deepEqual(s3, {
  items: [{ id: 'sku-1', name: 'Keyboard', qty: 2 }],
  status: 'submitted',
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useReducer(reducer, initialArg, init)` | Same core API |
| **React 18** | Automatic batching for `dispatch` in async callbacks; StrictMode double-invokes reducers | Ensure reducers have zero side effects or mutations |
| **React 19 (19.0–19.3)** | `useReducer` remains core; `useActionState` added for async form Actions | Use `useActionState` for `<form action>` pending/error flows; `useReducer` for synchronous client state machines |

---

## 10. Security & Hardening

- **Validate Untrusted Action Payloads:** If actions originate from WebSocket messages or `postMessage`, validate payloads with Zod in `domain/` before calling `dispatch(action)`.
- **Explicit State Transitions:** Guard transitions inside the reducer (e.g., ignore `'item_added'` if `state.status === 'submitted'`) so out-of-order UI clicks cannot corrupt business invariants.

---

## 11. Real-World Case Study

A multi-step onboarding wizard tracked `step`, `isSaving`, `hasError`, `canSkip`, and `completedSteps` across 6 `useState` hooks. Users clicking "Back" while an error banner was visible left `hasError: true` on the previous step. Consolidating all 6 fields into a pure `domain/wizardReducer.ts` state machine with events (`'step_next'`, `'step_back'`, `'save_failed'`) made invalid state combinations impossible and enabled 18 pure unit tests in `domain/` running in <5ms.

---

## 12. Interview Q&A

<details>
<summary>1. When should you choose `useReducer` over `useState`?</summary>

Choose `useReducer` when multiple state fields change together atomically, when transitions follow state-machine rules, when many handlers update the same state, or when you want to test transition logic as a pure `domain/` function.

</details>

<details>
<summary>2. Why must a reducer function be pure?</summary>

React may invoke a reducer more than once (especially in StrictMode in dev or during Concurrent Rendering). Side effects or in-place mutations break determinism and cause subtle bugs.

</details>

<details>
<summary>3. Why is `dispatch` safe to omit from `useEffect` dependencies or pass through Context?</summary>

React guarantees that `dispatch` has a **stable identity** for the lifetime of the component instance—it never changes between renders.

</details>

<details>
<summary>4. What is the purpose of the 3rd argument `init` in `useReducer(reducer, initialArg, init)`?</summary>

It performs **lazy initialization** once on mount, computing the initial state from `initialArg` without re-running on every subsequent render.

</details>

<details>
<summary>5. Where should ID generation (`crypto.randomUUID()`) or `Date.now()` happen when adding an item?</summary>

In the `model/` event handler *before* calling `dispatch({ type: 'item_added', id, createdAt })`, never inside the `domain/` reducer itself.

</details>

<details>
<summary>6. How does TypeScript enforce exhaustive handling of reducer actions?</summary>

Model actions as a discriminated union (`type: '...'`) and assign `const _exhaustive: never = action;` in the `default:` branch. Adding a new action without handling it becomes a compile-time error.

</details>

<details>
<summary>7. What happens if a reducer returns the exact same `state` reference (`Object.is(next, prev) === true`)?</summary>

React bails out of re-rendering the component and its children, just like `useState` when given an identical value.

</details>

<details>
<summary>8. How does `useReducer` fit into our `domain/` + `model/` + `ui/` architecture?</summary>

The pure `reducer` and types live in `domain/`, `useReducer` is called inside `model/use*ViewModel.ts`, and `ui/` receives plain state values and semantic action callbacks via props.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert Two Coupled `useState` Calls to `useReducer`</summary>

**Solution:**
```ts
type ModalState = { isOpen: boolean; itemId: string | null };
type ModalAction = { type: 'opened'; itemId: string } | { type: 'closed' };

function modalReducer(_: ModalState, action: ModalAction): ModalState {
  switch (action.type) {
    case 'opened':
      return { isOpen: true, itemId: action.itemId };
    case 'closed':
      return { isOpen: false, itemId: null };
  }
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add Exhaustive `never` Checking to a Reducer</summary>

**Solution:**
```ts
type Action = { type: 'start' } | { type: 'stop' };
function reducer(running: boolean, action: Action): boolean {
  switch (action.type) {
    case 'start':
      return true;
    case 'stop':
      return false;
    default: {
      const _never: never = action;
      throw new Error(`Unexpected action: ${JSON.stringify(_never)}`);
    }
  }
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Lazy-Initialize Reducer State from JSON</summary>

**Solution:**
```ts
function initSettings(rawJson: string | null) {
  if (!rawJson) return { compact: false };
  try {
    const parsed = JSON.parse(rawJson);
    return { compact: Boolean(parsed.compact) };
  } catch {
    return { compact: false };
  }
}
// Usage: const [state, dispatch] = useReducer(settingsReducer, savedRaw, initSettings);
```

</details>

<details>
<summary>Exercise 4 (Medium): Build a Pure Async-Status State Machine in `domain/`</summary>

**Solution:**
```ts
export type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

export type AsyncAction<T> =
  | { type: 'started' }
  | { type: 'succeeded'; data: T }
  | { type: 'failed'; message: string };

export function asyncReducer<T>(_state: AsyncState<T>, action: AsyncAction<T>): AsyncState<T> {
  switch (action.type) {
    case 'started':
      return { status: 'loading' };
    case 'succeeded':
      return { status: 'success', data: action.data };
    case 'failed':
      return { status: 'error', message: action.message };
  }
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Guard Invalid State Transitions Inside the Reducer</summary>

Ignore `'submitted'` if the cart has 0 items:
```ts
// Inside cartReducer:
case 'cart_submitted':
  if (state.items.length === 0) return state; // Bails out cleanly
  return { ...state, status: 'submitted' };
```

</details>

<details>
<summary>Exercise 6 (Hard): Undo/Redo History Wrapper Reducer in `domain/`</summary>

**Solution:**
```ts
export interface HistoryState<T> {
  past: T[];
  present: T;
  future: T[];
}

export type HistoryAction<A> =
  | { type: 'undo' }
  | { type: 'redo' }
  | { type: 'apply'; action: A };

export function withHistory<T, A>(
  innerReducer: (state: T, action: A) => T
): (state: HistoryState<T>, action: HistoryAction<A>) => HistoryState<T> {
  return (state, action) => {
    switch (action.type) {
      case 'undo': {
        if (state.past.length === 0) return state;
        const previous = state.past[state.past.length - 1];
        return {
          past: state.past.slice(0, -1),
          present: previous,
          future: [state.present, ...state.future],
        };
      }
      case 'redo': {
        if (state.future.length === 0) return state;
        const [next, ...rest] = state.future;
        return {
          past: [...state.past, state.present],
          present: next,
          future: rest,
        };
      }
      case 'apply': {
        const nextPresent = innerReducer(state.present, action.action);
        if (Object.is(nextPresent, state.present)) return state;
        return { past: [...state.past, state.present], present: nextPresent, future: [] };
      }
    }
  };
}
```

</details>

---

**Navigation:** [← Previous: useContext](./05-useContext.md) | [Module Index](./README.md) | [Next: useMemo and useCallback →](./07-useMemo-and-useCallback.md)
