# Store Per Request and Context for SSR and Tests

- **Topic**: `13-state-management`
- **React version**: React 19.3 (React 19 `<Context value={...}>` and `use(Context)`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `createStore` (`zustand/vanilla`) + `useStore` (`zustand`) adds zero extra runtime overhead over `create`; React Compiler 1.0 preserves `useRef` lazy store initialization and memoizes consumer components.

---

## 1. Concept Overview

A module-level Zustand store (`export const useCartStore = create(...)`) is a **global singleton** in JavaScript module scope. In a single-tab browser SPA, that's often fine. In **Server-Side Rendering (SSR)** and **parallel Vitest test suites**, a module-level singleton is dangerous:

- **SSR Cross-Request Leak**: A Node/Edge server handles User A and User B concurrently in the same process. If User A's cart or profile is written to a module-level store during SSR, User B's request can read User A's private data.
- **Test State Pollution**: Parallel or sequential component tests share the same singleton unless explicitly reset.
- **Reusable Subtree State**: Two independent `<DataGrid />` or `<Wizard />` instances on the same page need isolated stores.

The solution is **Store-Per-Request / Store-Per-Subtree via React 19 Context**:

```text
Request / Test / Subtree A               Request / Test / Subtree B
┌──────────────────────────────┐         ┌──────────────────────────────┐
│ createCartStore(initialA)    │         │ createCartStore(initialB)    │
│   │                          │         │   │                          │
│   ▼                          │         │   ▼                          │
│ <CartStoreContext value={A}> │         │ <CartStoreContext value={B}> │
│   └─ model/useCartViewModel  │         │   └─ model/useCartViewModel  │
│       └─ use(Context)        │         │       └─ use(Context)        │
│       └─ useStore(store, sel)│         │       └─ useStore(store, sel)│
│         └─ ui/CartView       │         │         └─ ui/CartView       │
│            (props only)      │         │            (props only)      │
└──────────────────────────────┘         └──────────────────────────────┘
```

In our layered architecture:
- **`state/`** exports a **factory** (`createCartStore`) using `createStore` from `zustand/vanilla`, not a singleton.
- **`model/`** owns the `CartStoreContext`, the `<CartStoreProvider>` wrapper (using React 19 `<Context value={...}>`), and the `useCartViewModel` hook (using React 19 `use(CartStoreContext)` + `useStore`).
- **`ui/`** remains 100% pure—it receives props from `model/` and never imports Context or Zustand.

---

## 2. Key Mechanics & Architecture

1. **Factory Function (`createCartStore`)**:
   - Accepts optional `initialState` (e.g., hydrated from SSR loader data or test fixtures) and returns a fresh `StoreApi<CartState>`.
2. **Stable Reference via `useRef`**:
   - Inside `<CartStoreProvider>`, create the store once per provider mount using `const storeRef = useRef<CartStoreApi | null>(null); if (!storeRef.current) { storeRef.current = createCartStore(initialState); }`.
   - Never call `createCartStore()` directly in the render body without a ref—doing so would wipe state on every parent re-render.
3. **React 19 `<Context value={...}>` and `use(Context)`**:
   - React 19 lets you render `<CartStoreContext value={storeRef.current}>` directly without `.Provider`.
   - Consumers read the store via `const store = use(CartStoreContext);` (which can even be called conditionally in React 19, unlike `useContext`).
4. **Selective Subscription Still Works**:
   - Because the Context value is the **immutable `StoreApi` object** (not the state!), updating state inside the store **never** triggers a Context re-render across the tree. Only components whose `useStore(store, selector)` slice changed will re-render.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Store factory runs once on initial render (`useRef` lazy init); `useStore` subscribes during commit via `useSyncExternalStore`. |
| **Batching Semantics** | Identical to singleton Zustand stores—React 19 batches updates inside event handlers and transitions. |
| **StrictMode Behavior** | React 19 StrictMode may double-invoke the provider render; `useRef` ensures the same store instance is reused on the second pass. |
| **React Compiler Impact** | React Compiler 1.0 recognizes `useRef` lazy initialization and does not hoist `createCartStore` out of the component. |

---

## 3. Real-World Code Examples

### Example 1: Store Factory in `state/` (No Singleton)

```ts
// state/cartStore.ts
import { createStore } from "zustand/vanilla";

export interface CartItem {
  sku: string;
  qty: number;
}

export interface CartData {
  items: CartItem[];
}

export interface CartState extends CartData {
  addItem: (sku: string) => void;
  clear: () => void;
}

export type CartStoreApi = ReturnType<typeof createCartStore>;

export function createCartStore(initialData: CartData = { items: [] }) {
  return createStore<CartState>()((set) => ({
    ...initialData,
    addItem: (sku) =>
      set((state) => {
        const existing = state.items.find((i) => i.sku === sku);
        if (existing) {
          return {
            items: state.items.map((i) =>
              i.sku === sku ? { ...i, qty: i.qty + 1 } : i
            ),
          };
        }
        return { items: [...state.items, { sku, qty: 1 }] };
      }),
    clear: () => set({ items: [] }),
  }));
}
```

### Example 2: React 19 `<Context value={...}>` Provider & `use()` Hook in `model/`

```tsx
// model/cartContext.tsx
import { createContext, use, useRef, type ReactNode } from "react";
import { useStore } from "zustand";
import { createCartStore, type CartData, type CartState, type CartStoreApi } from "../state/cartStore";

const CartStoreContext = createContext<CartStoreApi | null>(null);

interface CartStoreProviderProps {
  initialData?: CartData;
  children: ReactNode;
}

export function CartStoreProvider({ initialData, children }: CartStoreProviderProps) {
  const storeRef = useRef<CartStoreApi | null>(null);
  if (storeRef.current === null) {
    storeRef.current = createCartStore(initialData);
  }

  return <CartStoreContext value={storeRef.current}>{children}</CartStoreContext>;
}

export function useCartStore<T>(selector: (state: CartState) => T): T {
  const store = use(CartStoreContext);
  if (!store) {
    throw new Error("useCartStore must be used inside <CartStoreProvider>");
  }
  return useStore(store, selector);
}
```

### Example 3: View-Model (`model/`) + Pure Presentational `ui/`

```ts
// model/useCartSummaryViewModel.ts
import { useCartStore } from "./cartContext";

export function useCartSummaryViewModel() {
  const totalCount = useCartStore((s) =>
    s.items.reduce((sum, item) => sum + item.qty, 0)
  );
  const clear = useCartStore((s) => s.clear);

  return { totalCount, onClear: clear };
}
```

```tsx
// ui/CartSummaryBadge.tsx — UI ONLY: zero Context, zero Zustand
interface CartSummaryBadgeProps {
  totalCount: number;
  onClear: () => void;
}

export function CartSummaryBadge({ totalCount, onClear }: CartSummaryBadgeProps) {
  return (
    <div>
      <span aria-live="polite">Items: {totalCount}</span>
      <button type="button" onClick={onClear} disabled={totalCount === 0}>
        Clear cart
      </button>
    </div>
  );
}
```

### Example 4: Failure Mode — Recreating the Store on Every Parent Re-Render

```tsx
// ✗ BAD: Calling createCartStore() directly in render resets state on every render!
export function BrokenProvider({ initialData, children }: CartStoreProviderProps) {
  const store = createCartStore(initialData); // New store every render!
  return <CartStoreContext value={store}>{children}</CartStoreContext>;
}
```

```text
Output (when parent re-renders):
- User clicks "Add SKU-1" -> totalCount becomes 1
- Parent re-renders -> BrokenProvider creates a brand-new store -> totalCount resets to 0!
```

Fix: Always guard creation with `useRef` (or `useState(() => createCartStore(initialData))[0]`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using a module-level `create()` store in Next.js / React Router SSR | Shared Node/Edge memory leaks User A's state into User B's SSR HTML. | Use `createCartStore` factory + `<CartStoreProvider>` per request. |
| Putting the *state* object in Context instead of the `StoreApi` | Every state change replaces the Context value and re-renders all consumers. | Put `storeRef.current` (`StoreApi`) in `<Context value={...}>` and select slices with `useStore`. |
| Calling `use(CartStoreContext)` directly inside `ui/CartSummaryBadge.tsx` | Couples `ui/` to `model/` Context and breaks props-only UI testing. | Call `useCartStore` in `model/useCartSummaryViewModel.ts` and pass props to `ui/`. |
| Calling `createCartStore(initialData)` without `useRef` | Parent re-renders instantiate a fresh store and wipe user state. | Initialize lazily in `useRef` (`if (!storeRef.current) ...`). |
| Expecting `initialData` prop changes to reset the store automatically | `useRef` only reads `initialData` on first mount. | If a route change should reset the store, give `<CartStoreProvider key={userId}>` a React `key`. |
| Exporting `CartStoreContext` directly to `ui/` | Encourages `ui/` to bypass view-models. | Keep `CartStoreContext` private inside `model/cartContext.tsx`; export only Provider and typed hooks. |

---

## 5. React Internals: Beneath the Abstraction

Why doesn't `<CartStoreContext value={storeRef.current}>` cause Context-wide re-renders?
- React's Context propagation checks `Object.is(prevValue, nextValue)` on the Context value during reconciliation.
- Because `storeRef.current` is a stable `StoreApi` object reference (`{ getState, setState, subscribe, getInitialState }`), its identity **never changes** across the lifetime of the provider.
- Therefore, Context propagation is a no-op after mount. Actual re-renders are driven exclusively by `useSyncExternalStore` inside `useStore(store, selector)` on the exact fibers whose selected slice changed.

---

## 6. Performance, Bundling & React Compiler

- **Zero Context Waterfall**: Combining Context (for dependency injection of the store instance) with `useStore` (for fine-grained subscriptions) gives you SSR isolation **with** Zustand's selector performance.
- **React Compiler 1.0**: `useRef` lazy initialization is a standard pattern recognized by the React Compiler; ESLint's `react-hooks/refs` rule allows reading/writing `storeRef.current` for lazy singleton initialization if scoped cleanly, or you can use `const [store] = useState(() => createCartStore(initialData))` to satisfy strict ref-during-render lint rules!
  - *Tip*: `const [store] = useState(() => createCartStore(initialData))` is 100% React Compiler and `react-hooks/refs` compliant!

---

## 7. Accessibility (a11y) & Usability

- When isolating multi-instance widgets (e.g., two `<FilterableTable>` containers on one page, each with its own `<TableStoreProvider>`), ensure `ui/` components receive unique `id` prefixes (or `useId()` inside `ui/`) so `aria-controls` and `aria-labelledby` attributes never collide across instances.

---

## 8. Testing & Verification Patterns

```tsx
// model/useCartSummaryViewModel.test.tsx
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import type { ReactNode } from "react";
import { CartStoreProvider, useCartStore } from "./cartContext";
import { useCartSummaryViewModel } from "./useCartSummaryViewModel";

describe("useCartSummaryViewModel (isolated per test)", () => {
  it("hydrates initialData and updates independently", () => {
    const wrapper = ({ children }: { children: ReactNode }) => (
      <CartStoreProvider initialData={{ items: [{ sku: "book-1", qty: 2 }] }}>
        {children}
      </CartStoreProvider>
    );

    const { result } = renderHook(
      () => ({
        vm: useCartSummaryViewModel(),
        addItem: useCartStore((s) => s.addItem),
      }),
      { wrapper }
    );

    expect(result.current.vm.totalCount).toBe(2);

    act(() => {
      result.current.addItem("book-1");
    });

    expect(result.current.vm.totalCount).toBe(3);
  });
});
```

Notice there is **zero** global cleanup needed—each test gets its own `<CartStoreProvider>` instance, so parallel Vitest runs never collide.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Zustand v3** | `zustand/context` (`createContext`) helper existed as a separate import. | Deprecated and removed in Zustand v4.1+/v5. |
| **React 18 + Zustand v4** | Recommended pattern became `React.createContext` + `useContext` + `useStore`. | Replace `zustand/context` with a 15-line `React.createContext` wrapper. |
| **React 19.3 + Zustand v5.1** | `<Context value={store}>` replaces `<Context.Provider>`; `use(Context)` replaces `useContext`. | Drop `.Provider`, use `use(CartStoreContext)`, and prefer `useState(() => createCartStore(...))` for React Compiler friendliness. |

---

## 10. Security & Hardening

- **SSR Isolation**: Never hydrate sensitive fields (session tokens, internal flags) into `initialData` passed to `<CartStoreProvider>` if that `initialData` is serialized into HTML `<script>` tags for client hydration.
- **Per-Request Creation**: In SSR frameworks, ensure `createCartStore` is called inside the React component tree (per render/request), never at module scope.

---

## 11. Real-World Case Study

An e-commerce checkout team suffered intermittent bug reports where SSR pages occasionally rendered another shopper's item count for 200ms before hydration. The root cause was a module-level `useCartStore = create(...)` populated in a server loader. Migrating to `createCartStore(serverCart)` inside `<CartStoreProvider key={requestId} initialData={serverCart}>` eliminated the cross-request leak immediately and cut test flakiness to zero.

---

## 12. Interview Q&A

<details>
<summary>1. Why are module-level Zustand singletons unsafe in SSR?</summary>

SSR servers handle multiple users' requests concurrently inside the same Node/Edge process. A module-level store is shared across all requests in that process, causing state from Request A to leak into Request B.

</details>

<details>
<summary>2. Doesn't putting a Zustand store in React Context defeat Zustand's selective re-render advantage?</summary>

No, because you put the immutable `StoreApi` object (`store`) in Context, not the state values. The `StoreApi` reference never changes, so Context never triggers re-renders; `useStore(store, selector)` handles fine-grained subscriptions.

</details>

<details>
<summary>3. Why use `useState(() => createCartStore(initialData))` or `useRef` inside the Provider?</summary>

Without lazy initialization, every re-render of the Provider's parent would call `createCartStore` again, creating a brand-new store and wiping out all client state.

</details>

<details>
<summary>4. What changed in React 19 for Context-backed Zustand stores?</summary>

You can render `<CartStoreContext value={store}>` directly without `.Provider`, and read it with `use(CartStoreContext)` instead of `useContext(CartStoreContext)`.

</details>

<details>
<summary>5. How do you reset a Context-provided store when the user ID changes?</summary>

Pass `key={userId}` to `<CartStoreProvider key={userId} initialData={...}>`. React unmounts the old provider and mounts a fresh one with a new store instance.

</details>

<details>
<summary>6. Can you still access a Context-provided store outside React?</summary>

Only if you pass `store` explicitly to the non-React helper (e.g., `apiClient.attachStore(store)`). You cannot import it as a global singleton—which is the intentional trade-off for per-request isolation.

</details>

<details>
<summary>7. Why should `useCartStore` throw if `use(CartStoreContext)` returns `null`?</summary>

Failing fast with a clear error message (`"useCartStore must be used inside <CartStoreProvider>"`) catches missing providers immediately in dev and tests rather than crashing with `Cannot read properties of null`.

</details>

<details>
<summary>8. How does `store-per-request` help Vitest parallel execution?</summary>

Each test renders its own `<CartStoreProvider initialData={...}>`, so tests have completely isolated store instances and cannot pollute each other's state.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a Singleton Counter Store into a Factory</summary>

Rewrite a singleton `create<CounterState>()(...)` into `createCounterStore(initialCount = 0)` using `createStore` from `zustand/vanilla`.

**Solution:**
```ts
// state/counterStore.ts
import { createStore } from "zustand/vanilla";

export interface CounterState {
  count: number;
  inc: () => void;
}

export type CounterStoreApi = ReturnType<typeof createCounterStore>;

export function createCounterStore(initialCount = 0) {
  return createStore<CounterState>()((set) => ({
    count: initialCount,
    inc: () => set((s) => ({ count: s.count + 1 })),
  }));
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a React 19 `<CounterStoreProvider>` Using `useState` Lazy Init</summary>

Create `CounterStoreProvider` using `useState(() => createCounterStore(initialCount))` and React 19 `<CounterContext value={store}>`.

**Solution:**
```tsx
// model/counterContext.tsx
import { createContext, use, useState, type ReactNode } from "react";
import { useStore } from "zustand";
import { createCounterStore, type CounterState, type CounterStoreApi } from "../state/counterStore";

const CounterContext = createContext<CounterStoreApi | null>(null);

export function CounterStoreProvider({
  initialCount = 0,
  children,
}: {
  initialCount?: number;
  children: ReactNode;
}) {
  const [store] = useState(() => createCounterStore(initialCount));
  return <CounterContext value={store}>{children}</CounterContext>;
}

export function useCounterStore<T>(selector: (s: CounterState) => T): T {
  const store = use(CounterContext);
  if (!store) throw new Error("Missing <CounterStoreProvider>");
  return useStore(store, selector);
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Isolate Two Independent Filter Panels on the Same Page</summary>

Render two `<FilterPanelContainer>` trees side by side, each wrapped in its own `<FilterStoreProvider>`, verifying in a Vitest test that updating one does not affect the other.

**Solution:**
```tsx
// model/filterPanelTest.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import { CounterStoreProvider, useCounterStore } from "./counterContext";

function Panel({ label }: { label: string }) {
  const count = useCounterStore((s) => s.count);
  const inc = useCounterStore((s) => s.inc);
  return (
    <button type="button" onClick={inc}>
      {label}: {count}
    </button>
  );
}

describe("Isolated store providers", () => {
  it("keeps sibling providers independent", async () => {
    render(
      <>
        <CounterStoreProvider initialCount={0}>
          <Panel label="Left" />
        </CounterStoreProvider>
        <CounterStoreProvider initialCount={10}>
          <Panel label="Right" />
        </CounterStoreProvider>
      </>
    );

    await userEvent.click(screen.getByRole("button", { name: "Left: 0" }));
    expect(screen.getByRole("button", { name: "Left: 1" })).toBeInTheDocument();
    expect(screen.getByRole("button", { name: "Right: 10" })).toBeInTheDocument();
  });
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Reset Store Automatically When `tenantId` Changes</summary>

Show how a `model/` container resets the store cleanly when `tenantId` changes without writing a `useEffect` reset.

**Solution:**
```tsx
// model/TenantWorkspaceContainer.tsx
import { CounterStoreProvider } from "./counterContext";

export function TenantWorkspaceContainer({
  tenantId,
  initialCount,
  children,
}: {
  tenantId: string;
  initialCount: number;
  children: React.ReactNode;
}) {
  return (
    <CounterStoreProvider key={tenantId} initialCount={initialCount}>
      {children}
    </CounterStoreProvider>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Inject `StoreApi` Into a Feature `ApiClient` Adapter</summary>

Create a `useWorkspaceApi` hook inside `model/` that reads the Context-provided `StoreApi` and passes `store.getState` to a feature API adapter without making the store global.

**Solution:**
```ts
// model/useWorkspaceClient.ts
import { use, useMemo } from "react";
import { createContext } from "react";
import type { CounterStoreApi } from "../state/counterStore";

const StoreApiContext = createContext<CounterStoreApi | null>(null);

export function useWorkspaceClient() {
  const store = use(StoreApiContext);
  if (!store) throw new Error("Missing StoreApiContext");

  return useMemo(
    () => ({
      syncCount: async () => {
        const { count } = store.getState();
        return { syncedCount: count };
      },
    }),
    [store]
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Reusable `createScopedStoreContext<TState, TProps>` Helper</summary>

Build a generic factory helper that eliminates boilerplate when creating Context-scoped Zustand stores in `model/`.

**Solution:**
```tsx
// model/createScopedStoreContext.tsx
import { createContext, use, useState, type ReactNode } from "react";
import { useStore, type StoreApi } from "zustand";

export function createScopedStoreContext<TState, TInit = void>(
  factory: (init: TInit) => StoreApi<TState>,
  displayName: string
) {
  const Ctx = createContext<StoreApi<TState> | null>(null);

  function Provider({ init, children }: { init: TInit; children: ReactNode }) {
    const [store] = useState(() => factory(init));
    return <Ctx value={store}>{children}</Ctx>;
  }

  function useScopedStore<TSelected>(selector: (state: TState) => TSelected): TSelected {
    const store = use(Ctx);
    if (!store) {
      throw new Error(`useScopedStore(${displayName}) must be used within its Provider`);
    }
    return useStore(store, selector);
  }

  return [Provider, useScopedStore] as const;
}
```

</details>

---

**Navigation:** [← Previous: Using Stores Outside React](./15-using-stores-outside-react.md) | [Module Index](./README.md) | [Next: Resetting and Testing Stores →](./17-resetting-and-testing-stores.md)
