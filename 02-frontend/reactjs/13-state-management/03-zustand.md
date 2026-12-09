# Zustand (v5.1)

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand v5.1
- **Bundle / compiler notes**: ~1 KB min+gzip; Vite 8 tree-shakes unused middleware (`persist`, `devtools`, `immer`). React Compiler 1.0 auto-memoizes components, while Zustand's `useSyncExternalStore` handles selective subscriptions.

---

## 1. Concept Overview

Zustand is a minimal external store built around one idea: **a store lives outside React, and a hook subscribes to slices of it.** Unlike React Context (no selectors, tree-bound) or Redux Toolkit (slices, providers, action boilerplate), Zustand requires no `<Provider>` for client SPAs, exposes `getState()`/`setState()` to non-React code, and gives fine-grained re-render control via selectors.

```mermaid
flowchart LR
    API["api/ or WebSocket"] -->|"useCartStore.getState()"| Store["state/ Zustand Store (External)"]
    Store -->|"useSyncExternalStore + selector"| VM["model/ useCartViewModel"]
    VM -->|"plain props & callbacks"| UI["ui/ CartDrawer (Zero Zustand imports!)"]
```

In our layered architecture:
- **`state/`**: Defines the Zustand store (`create<T>()(...)`), middleware (`devtools`, `persist`, `immer`), and `resetStore` test helpers.
- **`model/`**: Exposes view-model hooks (`useCartViewModel`) using atomic selectors or `useShallow` from `zustand/react/shallow`.
- **`ui/`**: Receives plain props and callbacks—**never** imports `useCartStore` directly.

---

## 2. Key Mechanics & Architecture

### Zustand v5 vs Context vs Redux Toolkit

| Dimension | React Context | Zustand v5.1 | Redux Toolkit v2 |
| :--- | :--- | :--- | :--- |
| **Underlying Mechanism** | Fiber Context propagation | `useSyncExternalStore` | `useSyncExternalStore` |
| **Provider Required** | Yes | No (optional for SSR/scoping) | Yes (`<Provider store={store}>`) |
| **Selective Subscriptions** | No (all readers re-render) | Yes (selector + `Object.is` / `useShallow`) | Yes (`useSelector` + `createSelector`) |
| **Access Outside React** | No | Yes (`store.getState()`, `setState()`) | Yes (`store.getState()`, `dispatch()`) |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `useSyncExternalStore` reads `selector(getState())` synchronously during the **Render Phase** and verifies snapshot consistency before commit. |
| **Batching Semantics** | Multiple `set()` calls in a React event/promise batch into a single React re-render; outside React, listeners fire synchronously per `set()`. |
| **StrictMode Behavior** | Double-invokes component bodies; selectors must be pure and referentially stable (use `useShallow` for objects/arrays). |
| **React Compiler Impact** | Compiler memoizes JSX and callbacks, but cannot fix an unstable selector returning a fresh `{ a, b }` object—`useShallow` is still required. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Curried TypeScript Store in `state/`

Zustand v5 uses the curried `create<State>()(...)` syntax so TypeScript infers middleware types cleanly:

```ts
// features/counter/state/counterStore.ts
import { create } from "zustand";

type CounterState = {
  count: number;
  actions: {
    increment: () => void;
    reset: () => void;
  };
};

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,
  actions: {
    increment: () => set((s) => ({ count: s.count + 1 })),
    reset: () => set({ count: 0 }),
  },
}));
```

Grouping functions under an `actions` namespace keeps action references permanently stable.

### Example 2 (Realistic): `devtools` + `persist` Middleware + `model/` & `ui/` Layers

```ts
// features/cart/domain/cartTypes.ts
export type CartItem = { id: string; name: string; price: number; qty: number };

export function computeSubtotal(items: readonly CartItem[]): number {
  return items.reduce((sum, i) => sum + i.price * i.qty, 0);
}
```

```ts
// features/cart/state/cartStore.ts
import { create } from "zustand";
import { createJSONStorage, devtools, persist } from "zustand/middleware";
import type { CartItem } from "../domain/cartTypes";

type CartStore = {
  items: CartItem[];
  actions: {
    addItem: (item: Omit<CartItem, "qty">) => void;
    removeItem: (id: string) => void;
    clear: () => void;
  };
};

export const useCartStore = create<CartStore>()(
  devtools(
    persist(
      (set) => ({
        items: [],
        actions: {
          addItem: (item) =>
            set(
              (s) => {
                const existing = s.items.find((i) => i.id === item.id);
                return {
                  items: existing
                    ? s.items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i))
                    : [...s.items, { ...item, qty: 1 }],
                };
              },
              false,
              "cart/addItem"
            ),
          removeItem: (id) =>
            set((s) => ({ items: s.items.filter((i) => i.id !== id) }), false, "cart/removeItem"),
          clear: () => set({ items: [] }, false, "cart/clear"),
        },
      }),
      {
        name: "cart-storage",
        storage: createJSONStorage(() => localStorage),
        partialize: (s) => ({ items: s.items }), // never persist actions!
        version: 1,
      }
    ),
    { name: "CartStore" }
  )
);
```

```ts
// features/cart/model/useCartViewModel.ts
import { useShallow } from "zustand/react/shallow";
import { computeSubtotal } from "../domain/cartTypes";
import { useCartStore } from "../state/cartStore";

export function useCartViewModel() {
  const items = useCartStore(useShallow((s) => s.items));
  const { addItem, removeItem, clear } = useCartStore((s) => s.actions);

  return {
    items,
    subtotal: computeSubtotal(items),
    onAddItem: addItem,
    onRemoveItem: removeItem,
    onClear: clear,
  };
}
```

```tsx
// features/cart/ui/CartPanel.tsx — pure UI, zero Zustand imports
import type { CartItem } from "../domain/cartTypes";

type CartPanelProps = {
  items: readonly CartItem[];
  subtotal: number;
  onRemoveItem: (id: string) => void;
  onClear: () => void;
};

export function CartPanel({ items, subtotal, onRemoveItem, onClear }: CartPanelProps) {
  return (
    <aside aria-label="Shopping cart">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <span>{item.name} (×{item.qty})</span>
            <button type="button" onClick={() => onRemoveItem(item.id)}>Remove</button>
          </li>
        ))}
      </ul>
      <p>Subtotal: ${subtotal.toFixed(2)}</p>
      <button type="button" onClick={onClear} disabled={items.length === 0}>Clear</button>
    </aside>
  );
}
```

### Example 3 (Edge Case): SSR Per-Request Store Factory (`zustand/vanilla`)

In SSR frameworks, module-level singletons leak state between users. Use `createStore` from `zustand/vanilla` + React Context:

```tsx
// features/cart/state/CartStoreProvider.tsx
import { createContext, use, useRef } from "react";
import { useStore } from "zustand";
import { createStore, type StoreApi } from "zustand/vanilla";

type CounterStore = { count: number; inc: () => void };
const createCounterStore = () =>
  createStore<CounterStore>()((set) => ({ count: 0, inc: () => set((s) => ({ count: s.count + 1 })) }));

const CounterStoreContext = createContext<StoreApi<CounterStore> | null>(null);

export function CounterStoreProvider({ children }: { children: React.ReactNode }) {
  const storeRef = useRef<StoreApi<CounterStore> | null>(null);
  if (!storeRef.current) storeRef.current = createCounterStore();
  return <CounterStoreContext value={storeRef.current}>{children}</CounterStoreContext>;
}

export function useScopedCounter<T>(selector: (state: CounterStore) => T): T {
  const store = use(CounterStoreContext);
  if (!store) throw new Error("Missing <CounterStoreProvider>");
  return useStore(store, selector);
}
```

### Example 4 (Failure Mode & Fix): Zustand v5 Infinite Render Loop on Object Selectors

In Zustand v5, `useSyncExternalStore` requires `getSnapshot` to return a cached reference when state hasn't changed. Returning a new object literal causes an infinite loop:

```ts
// FAILURE MODE (Zustand v5): throws "Maximum update depth exceeded"
// const { items, clear } = useCartStore((s) => ({ items: s.items, clear: s.actions.clear }));

// FIX: wrap with useShallow from "zustand/react/shallow"
import { useShallow } from "zustand/react/shallow";
const { items, clear } = useCartStore(
  useShallow((s) => ({ items: s.items, clear: s.actions.clear }))
);
```

```text
Output:
- Unwrapped object selector in Zustand v5: Error: Maximum update depth exceeded
- With useShallow(...): renders once per relevant slice change
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Importing `useCartStore` inside `ui/` components** | Violates `ui/` purity; forces store resets in every UI component test. | Subscribe in `model/useCartViewModel.ts` and pass plain props to `ui/`. |
| **Selector returning `{ a: s.a, b: s.b }` without `useShallow`** | Creates a new object every `getSnapshot` call, triggering infinite loops in Zustand v5. | Wrap multi-field selectors with `useShallow` or split into primitive selectors. |
| **Calling `useCartStore()` with no selector** | Subscribes to the entire store; component re-renders on every unrelated update. | Always pass a minimal selector `(s) => s.field`. |
| **Mutating state without `immer` middleware** | `set((s) => { s.items.push(x); return s; })` keeps the same array reference; subscribers skip updates. | Return new immutable copies or wrap with `immer` from `zustand/middleware/immer`. |
| **Persisting `actions` or auth tokens in `persist`** | Functions aren't JSON-serializable (wiping actions on rehydrate); tokens in `localStorage` risk XSS. | Use `partialize: (s) => ({ items: s.items })` and keep tokens out of `localStorage`. |
| **Forgetting to reset global stores between Vitest tests** | Module singletons persist across test files, causing flaky order-dependent failures. | Snapshot `initialState` and restore with `useStore.setState(initial, true)` in `beforeEach`. |

---

## 5. React Internals: Beneath the Abstraction

Zustand v5 delegates subscription management directly to React 18/19's **`useSyncExternalStore`**:
1. `create()` builds a tiny vanilla store (`state`, `listeners: Set<() => void>`, `setState`, `getState`, `subscribe`).
2. `useStore(api, selector)` passes `api.subscribe` and `() => selector(api.getState())` into `useSyncExternalStore`.
3. During Concurrent rendering, if `api.setState` mutates the store while React is paused mid-render, React detects the snapshot mismatch before commit and **synchronously restarts the render** to prevent **visual tearing**.
4. `useShallow` caches the previous selected object/array and returns the cached reference if shallowly equal, satisfying `useSyncExternalStore`'s snapshot stability invariant.

---

## 6. Performance, Bundling & React Compiler

- **Tiny Footprint**: `zustand` core is ~1 KB min+gzip with zero external runtime dependencies.
- **Granular Selectors**: Prefer selecting primitives (`s => s.items.length`) over whole arrays when only a count is needed.
- **Out-of-React Performance**: `useCartStore.subscribe((state) => ...)` lets analytics or WebSocket bridges react to changes without triggering React renders.

---

## 7. Accessibility (a11y) & Usability

- **Hydration Flash with `persist`**: When using async storage (e.g., IndexedDB) or SSR, persisted UI (like a cart badge or sidebar state) can jump after hydration. Expose `hasHydrated` in `state/` and render accessible `aria-busy` or skeleton placeholders in `ui/` until hydrated.
- **Announcements**: Pair store-driven cart additions with a polite `aria-live` status message in `ui/`.

---

## 8. Testing & Verification Patterns

Test `state/` store logic directly without React, and test `model/` with `renderHook`:

```ts
// features/cart/state/cartStore.test.ts
import { beforeEach, describe, expect, it } from "vitest";
import { useCartStore } from "./cartStore";

const initialState = useCartStore.getState();

describe("cartStore", () => {
  beforeEach(() => {
    useCartStore.setState(initialState, true); // `true` replaces state completely
  });

  it("adds items and increments qty on duplicates", () => {
    const { addItem } = useCartStore.getState().actions;
    addItem({ id: "1", name: "Pen", price: 2 });
    addItem({ id: "1", name: "Pen", price: 2 });

    expect(useCartStore.getState().items).toEqual([{ id: "1", name: "Pen", price: 2, qty: 2 }]);
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19 / Zustand v4 → v5)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4 (React 17–18)** | Default export deprecated; custom equality arg in `create(fn, eq)` | Used `use-sync-external-store/shim` for React 17 compatibility. |
| **Zustand v5.0–v5.1 (React 18–19)** | Dropped React <18; native `useSyncExternalStore`; named `create` only | Replace `create(selector, shallow)` with `useShallow(selector)`; migrate `createWithEqualityFn` to `zustand/traditional` if needed. |

---

## 10. Security & Hardening

- **Validate `persist` rehydration**: Add `onRehydrateStorage` or custom `storage` parsing with Zod v4 so corrupted/tampered `localStorage` data cannot inject invalid types into the store.
- **No secrets in `localStorage` or `devtools`**: Never store JWTs, API keys, or PII in persisted Zustand stores, and disable `devtools` in production builds (`enabled: import.meta.env.DEV`).

---

## 11. Real-World Case Study

**Scenario**: A media player app needed audio playback state (`isPlaying`, `currentTime`, `trackId`) accessible from React UI controls, keyboard shortcuts, and a background WebSocket sync handler.

**Architecture**:
1. Created `state/playerStore.ts` with Zustand v5.1 (`subscribeWithSelector` middleware for non-React listeners).
2. Keyboard shortcuts and WebSocket handlers call `usePlayerStore.getState().actions.togglePlay()` directly outside React.
3. `model/usePlayerControlsViewModel.ts` subscribes to `isPlaying` and `trackId` (ignoring `currentTime` ticks), passing plain props to `ui/PlayerBar.tsx`.
4. Only the thin progress bar subscribes to `currentTime`, keeping the rest of the UI at 60fps with zero wasted renders.

---

## 12. Interview Q&A

<details>
<summary>1. Why does Zustand v5 throw "Maximum update depth exceeded" on selectors returning new objects?</summary>
Zustand v5 uses React's native `useSyncExternalStore`, which expects `getSnapshot` to return a cached reference when the store hasn't changed. Returning `{ a: s.a, b: s.b }` creates a new reference on every call, making React think the snapshot changed infinitely. Use `useShallow` to stabilize it.
</details>

<details>
<summary>2. How does Zustand prevent concurrent tearing in React 19?</summary>
By building on `useSyncExternalStore`. If an external mutation occurs while React is paused during a concurrent render, React detects the snapshot mismatch before commit and synchronously re-renders with the latest state.
</details>

<details>
<summary>3. Why group store functions inside an actions namespace?</summary>
Because actions are defined once at store creation and never change, selecting `s => s.actions` returns a single stable reference, preventing re-renders in action-only consumers and separating data from behavior during `partialize` persistence.
</details>

<details>
<summary>4. How do you access a Zustand store outside React components?</summary>
The hook returned by `create()` exposes `.getState()`, `.setState()`, and `.subscribe()`. API interceptors or WebSocket handlers can read/update state without hooks.
</details>

<details>
<summary>5. What does the second boolean argument in set(nextState, true) do?</summary>
By default (`false`), `set` shallow-merges `nextState` into the top level of the store. Passing `true` replaces the entire state object, which is essential when resetting stores in tests (`setState(initial, true)`).
</details>

<details>
<summary>6. Why is partialize critical when using Zustand's persist middleware?</summary>
Without `partialize`, `persist` serializes the entire store state. Functions (like `actions`) are stripped by `JSON.stringify`, which can overwrite your store's actions on rehydration if merged naively.
</details>

<details>
<summary>7. When should you use createStore from zustand/vanilla instead of create?</summary>
In SSR apps (Next.js, React Router Framework Mode) or reusable multi-instance widgets where each request or component subtree needs an isolated store instance provided via React Context rather than a global module singleton.
</details>

<details>
<summary>8. How do you test Zustand stores cleanly in Vitest?</summary>
Snapshot `const initial = useStore.getState()` at module load, call `useStore.setState(initial, true)` in `beforeEach`, test actions directly via `getState()` for unit tests, and test `ui/` separately with plain props.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a typed Zustand v5.1 store with an actions namespace</summary>

Create `useModalStore` with `activeModal: string | null` and `actions: { open(id), close() }`.

**Solution:**
```ts
import { create } from "zustand";

type ModalStore = {
  activeModal: string | null;
  actions: { open: (id: string) => void; close: () => void };
};

export const useModalStore = create<ModalStore>()((set) => ({
  activeModal: null,
  actions: {
    open: (id) => set({ activeModal: id }),
    close: () => set({ activeModal: null }),
  },
}));
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix a Zustand v5 infinite-loop selector</summary>

Fix `const { count, name } = useStore((s) => ({ count: s.count, name: s.name }))`.

**Solution:**
```ts
import { useShallow } from "zustand/react/shallow";

const { count, name } = useStore(useShallow((s) => ({ count: s.count, name: s.name })));
```

</details>

<details>
<summary>Exercise 3 (Medium): Configure persist with partialize and version migration</summary>

Persist `theme` only (ignoring `actions`) and migrate from v1 (`darkMode: boolean`) to v2 (`theme: "light" | "dark"`).

**Solution:**
```ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

type ThemeState = { theme: "light" | "dark"; toggle: () => void };

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: "light",
      toggle: () => set((s) => ({ theme: s.theme === "light" ? "dark" : "light" })),
    }),
    {
      name: "theme-prefs",
      version: 2,
      partialize: (s) => ({ theme: s.theme }),
      migrate: (persisted: unknown, version) => {
        if (version === 1 && persisted && typeof persisted === "object" && "darkMode" in persisted) {
          return { theme: (persisted as { darkMode: boolean }).darkMode ? "dark" : "light" };
        }
        return persisted as { theme: "light" | "dark" };
      },
    }
  )
);
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a model/ view-model hook and pure ui/ component</summary>

Expose `useModalViewModel(modalId: string)` and `<ConfirmDialog isOpen onClose />` without Zustand in `ui/`.

**Solution:**
```ts
// model/useModalViewModel.ts
import { useModalStore } from "../state/modalStore";
export function useModalViewModel(modalId: string) {
  const isOpen = useModalStore((s) => s.activeModal === modalId);
  const { close } = useModalStore((s) => s.actions);
  return { isOpen, onClose: close };
}
```
```tsx
// ui/ConfirmDialog.tsx
export function ConfirmDialog({ isOpen, onClose }: { isOpen: boolean; onClose: () => void }) {
  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true">
      <button type="button" onClick={onClose}>Close</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Reset a Zustand store cleanly in Vitest without losing actions</summary>

Write a `beforeEach` reset that clears `items` while preserving `actions`.

**Solution:**
```ts
import { beforeEach, expect, it } from "vitest";
import { useCartStore } from "./cartStore";

const initial = useCartStore.getState();

beforeEach(() => {
  useCartStore.setState(initial, true);
});

it("clears items and keeps actions intact", () => {
  useCartStore.getState().actions.addItem({ id: "1", name: "Book", price: 10 });
  expect(useCartStore.getState().items).toHaveLength(1);
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a vanilla store factory for SSR-safe per-request scoping</summary>

Create `createCartStore()` using `zustand/vanilla` and expose it via a React 19 `<CartStoreContext value={...}>` Provider.

**Solution:**
```tsx
import { createContext, use, useRef } from "react";
import { useStore } from "zustand";
import { createStore, type StoreApi } from "zustand/vanilla";

type CartState = { count: number; inc: () => void };
const createCart = () => createStore<CartState>()((set) => ({ count: 0, inc: () => set((s) => ({ count: s.count + 1 })) }));
const CartCtx = createContext<StoreApi<CartState> | null>(null);

export function CartStoreProvider({ children }: { children: React.ReactNode }) {
  const ref = useRef<StoreApi<CartState> | null>(null);
  if (!ref.current) ref.current = createCart();
  return <CartCtx value={ref.current}>{children}</CartCtx>;
}

export function useCartSelector<T>(selector: (s: CartState) => T): T {
  const api = use(CartCtx);
  if (!api) throw new Error("Missing <CartStoreProvider>");
  return useStore(api, selector);
}
```

</details>

---

**Navigation:** [← Previous: 02 — Reducer and Context Pattern](./02-reducer-and-context-pattern.md) | [Module Index](./README.md) | [Next: 04 — Redux Toolkit →](./04-redux-toolkit.md)
