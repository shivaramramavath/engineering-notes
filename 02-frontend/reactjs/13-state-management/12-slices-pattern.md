# The Slices Pattern in Zustand v5

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: Slices compile to plain object spreads inside a single Zustand store (`create<BoundStore>()(...)`) with zero runtime proxy or reducer-combiner overhead.

---

## 1. Concept Overview

As an application grows, a single monolithic `create()` callback becomes hard to read and maintain. At the same time, splitting into dozens of disconnected stores makes cross-feature coordination (for example, clearing `cartSlice` when `authSlice.logout()` runs) awkward.

Zustand's **Slices Pattern** solves both problems: you split your store into modular, domain-focused `StateCreator` factory functions (`createAuthSlice`, `createCartSlice`) inside `state/`, and combine them into a single unified store. Every slice can still read or update other slices via `get()` and `set()`, while TypeScript enforces full type safety across the combined store.

```mermaid
flowchart TD
    AuthSlice["state/slices/authSlice.ts (StateCreator<BoundStore, ..., AuthSlice>)"] --> BoundStore["state/useAppStore.ts (create<BoundStore>()(...))"]
    CartSlice["state/slices/cartSlice.ts (StateCreator<BoundStore, ..., CartSlice>)"] --> BoundStore
    BoundStore -->|Feature-scoped selectors| AuthVM["model/useAuthViewModel.ts"]
    BoundStore -->|Feature-scoped selectors| CartVM["model/useCartViewModel.ts"]
    AuthVM --> AuthUI["ui/AuthPanel.tsx"]
    CartVM --> CartUI["ui/CartDrawer.tsx"]
```

---

## 2. Key Mechanics & Architecture

### Typing `StateCreator` With and Without Middleware

Zustand's `StateCreator` generic takes four type parameters:

```ts
StateCreator<TFullStore, Mis, Mos, TSlice>
```

- `TFullStore`: The combined store type (`AuthSlice & CartSlice`).
- `Mis`: Input middleware mutators (e.g., `[["zustand/devtools", never], ["zustand/immer", never]]`).
- `Mos`: Output middleware mutators (usually `[]` for individual slices).
- `TSlice`: The subset returned by this specific slice.

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Slices are combined once at store creation; selectors run during the [Render Phase](../GLOSSARY.md#r). |
| **Batching Semantics** | A cross-slice update (e.g., `logout()` clearing both `user` and `cartItems`) in one `set()` batches into a single React render. |
| **StrictMode Behavior** | Slice creators run once per store initialization; no duplicate subscriptions in StrictMode. |
| **React Compiler Impact** | Feature-scoped `model/` hooks selecting from the combined store are memoized identically to single-slice stores. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Two Typed Slices Combined Into One Store

```ts
// src/features/app-shell/state/types.ts
export interface AuthSlice {
  userId: string | null;
  signIn: (id: string) => void;
  signOut: () => void;
}

export interface CartSlice {
  items: string[];
  addItem: (sku: string) => void;
  clearCart: () => void;
}

export type AppBoundStore = AuthSlice & CartSlice;
```

```ts
// src/features/app-shell/state/slices/authSlice.ts
import type { StateCreator } from 'zustand';
import type { AppBoundStore, AuthSlice } from '../types';

export const createAuthSlice: StateCreator<AppBoundStore, [], [], AuthSlice> = (set, get) => ({
  userId: null,
  signIn: (userId) => set({ userId }),
  signOut: () => {
    set({ userId: null });
    // Cross-slice coordination via get()
    get().clearCart();
  },
});
```

```ts
// src/features/app-shell/state/slices/cartSlice.ts
import type { StateCreator } from 'zustand';
import type { AppBoundStore, CartSlice } from '../types';

export const createCartSlice: StateCreator<AppBoundStore, [], [], CartSlice> = (set) => ({
  items: [],
  addItem: (sku) => set((s) => ({ items: [...s.items, sku] })),
  clearCart: () => set({ items: [] }),
});
```

```ts
// src/features/app-shell/state/useAppBoundStore.ts
import { create } from 'zustand';
import { createAuthSlice } from './slices/authSlice';
import { createCartSlice } from './slices/cartSlice';
import type { AppBoundStore } from './types';

export const useAppBoundStore = create<AppBoundStore>()((...a) => ({
  ...createAuthSlice(...a),
  ...createCartSlice(...a),
}));
```

### 3.2 Realistic: Feature `model/` + Pure `ui/` Consuming Slices

```ts
// src/features/app-shell/model/useSessionHeaderViewModel.ts
import { useAppBoundStore } from '../state/useAppBoundStore';

export function useSessionHeaderViewModel() {
  const userId = useAppBoundStore((s) => s.userId);
  const itemCount = useAppBoundStore((s) => s.items.length);
  const signOut = useAppBoundStore((s) => s.signOut);

  return {
    isAuthenticated: userId !== null,
    userId,
    itemCount,
    onSignOut: signOut,
  };
}
```

```tsx
// src/features/app-shell/ui/SessionHeader.tsx
interface SessionHeaderProps {
  isAuthenticated: boolean;
  userId: string | null;
  itemCount: number;
  onSignOut: () => void;
}

export function SessionHeader({
  isAuthenticated,
  userId,
  itemCount,
  onSignOut,
}: SessionHeaderProps) {
  return (
    <header>
      <span>Cart: {itemCount}</span>
      {isAuthenticated ? (
        <button type="button" onClick={onSignOut}>
          Sign out ({userId})
        </button>
      ) : (
        <span>Guest</span>
      )}
    </header>
  );
}
```

### 3.3 Edge Case: Slices With `devtools` and `immer` Middleware Mutators

When the root store applies `devtools` and `immer`, every `StateCreator` slice must declare the exact mutator tuple in `Mis`:

```ts
// src/features/editor/state/slices/selectionSlice.ts
import type { StateCreator } from 'zustand';

export type EditorMutators = [['zustand/devtools', never], ['zustand/immer', never]];

export interface SelectionSlice {
  selectedIds: string[];
  selectOnly: (id: string) => void;
}

export interface DocumentSlice {
  title: string;
  setTitle: (title: string) => void;
}

export type EditorStore = SelectionSlice & DocumentSlice;

export const createSelectionSlice: StateCreator<
  EditorStore,
  EditorMutators,
  [],
  SelectionSlice
> = (set) => ({
  selectedIds: [],
  selectOnly: (id) =>
    set(
      (draft) => {
        draft.selectedIds = [id];
      },
      undefined,
      'selection/selectOnly'
    ),
});
```

### 3.4 Failure Mode & Fix: Key Collision Across Slices

```ts
// ❌ FAILURE MODE: both slices define `reset: () => void`.
// When spreading `{ ...createAuthSlice(...a), ...createCartSlice(...a) }`,
// the second slice silently overwrites the first slice's `reset`!

// ✅ FIX: Namespace slice actions (`resetAuth`, `resetCart`) or nest each slice under its own key:
// `{ auth: { ... }, cart: { ... } }` (with immer or nested spread).
```

**Observed TypeScript / runtime issue when keys collide:**

```text
authSlice.reset() never runs because `...createCartSlice(...a)` overwrote `reset` on the combined store object.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Giving two slices identical property names (`loading`, `error`, `reset`) | Object spread `{ ...sliceA, ...sliceB }` silently overwrites earlier keys | Prefix slice fields (`authLoading`, `cartLoading`) or namespace under `auth` / `cart` |
| Omitting middleware mutator tuples on `StateCreator` when using `devtools`/`immer` | TypeScript rejects the 3rd `actionName` arg on `set` or fails to type `draft` | Share a `type StoreMutators = [['zustand/devtools', never], ...]` alias across slices |
| Exporting the combined store to `ui/` components | Leaks cross-feature state into presentational components | Keep slices in `state/`; expose narrow `model/` view-models per feature |
| Putting every feature in the app into one giant 30-slice store | Makes testing harder and bundles unrelated features together | Only combine slices that genuinely need synchronous cross-slice coordination |
| Mutating another slice's data directly without calling its action | Bypasses invariants and devtools action naming | Call `get().clearCart()` instead of `set({ items: [] })` from `authSlice` |
| Using `create()` inside each slice file | Creates separate disconnected stores instead of slice creators | Use `StateCreator` in slice files and call `create()` once in `useAppBoundStore.ts` |

---

## 5. React Internals: Beneath the Abstraction

Combining slices with `{ ...createAuthSlice(...a), ...createCartSlice(...a) }` produces **one flat JavaScript object** inside a single `StoreApi` closure.
- React components subscribe via `useSyncExternalStore` to that single store.
- When `signOut()` calls `set({ userId: null })` and `get().clearCart()` (which calls `set({ items: [] })`) synchronously inside an event handler, React 19's automatic batching merges both notifications into **one Fiber reconciliation pass**.

---

## 6. Performance, Bundling & React Compiler

- **Single Store vs. Multiple Stores:** Multiple small stores (`useAuthStore`, `useModalStore`) are easier to code-split in Vite 8. Use the Slices Pattern only when slices need tight synchronous coordination or unified `persist` / `devtools` snapshots.
- **Selector Granularity:** Because all slices live on one object, atomic selectors (`(s) => s.userId`) are critical so `cartSlice` updates never re-render `AuthHeader`.

---

## 7. Accessibility (a11y) & Usability

- Cross-slice actions (such as `signOut` clearing the cart and closing open drawers) prevent stale modals or unauthorized UI controls from remaining focused or visible after a session change.

---

## 8. Testing & Verification Patterns

### 8.1 Testing Cross-Slice Coordination in `state/`

```ts
// src/features/app-shell/state/useAppBoundStore.test.ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useAppBoundStore } from './useAppBoundStore';

describe('AppBoundStore slices', () => {
  beforeEach(() => {
    useAppBoundStore.setState({ userId: null, items: [] });
  });

  it('clears cart slice when auth slice signs out', () => {
    const store = useAppBoundStore.getState();
    store.signIn('user-42');
    store.addItem('SKU-99');

    expect(useAppBoundStore.getState().items).toEqual(['SKU-99']);

    useAppBoundStore.getState().signOut();

    expect(useAppBoundStore.getState().userId).toBeNull();
    expect(useAppBoundStore.getState().items).toEqual([]);
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/app-shell/state/useAppBoundStore.test.ts (1 test) 4ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4** | `StateCreator<T, Mps, Mcs, U>` introduced for typed slices + middleware | Same 4-generic `StateCreator` signature in v5 |
| **Zustand v5.1** | Stricter `setState` overloads and `StateCreator` inference with TypeScript 7 | Always pass `(...a)` spread into `...createSlice(...a)` inside `create<T>()(...)` |
| **React 19.3** | Automatic batching across cross-slice `set()` calls in async handlers | No manual `unstable_batchedUpdates` needed |

---

## 10. Security & Hardening

- **Session Teardown:** Always clear sensitive slices (drafts, PII, cart, permissions) inside `authSlice.signOut()` so residual client state never leaks to the next user on a shared browser.

---

## 11. Real-World Case Study

A SaaS project-management app originally had 14 independent Zustand stores. When a user switched workspaces, 6 different `useEffect` hooks raced to reset filters, selections, and open drawers, causing stale-ID crashes.

**Fix:** The team consolidated workspace-scoped state into 4 typed slices (`workspaceSlice`, `boardSlice`, `selectionSlice`, `drawerSlice`) under a single `useWorkspaceStore`. Switching workspaces now calls `workspaceSlice.switchWorkspace(id)`, which resets the other 3 slices synchronously in one deterministic flow.

---

## 12. Interview Q&A

<details>
<summary>1. When should you use Zustand's Slices Pattern vs. separate stores?</summary>

Use separate stores for independent features (better code-splitting). Use the Slices Pattern when multiple domains need synchronous cross-slice coordination (e.g., `signOut` clearing `cart`) or a single unified `devtools`/`persist` snapshot.
</details>

<details>
<summary>2. What do the 4 generic parameters of <code>StateCreator&lt;T, Mis, Mos, U&gt;</code> represent?</summary>

`T` is the combined store type, `Mis` is the tuple of incoming middleware mutators (e.g. `devtools`, `immer`), `Mos` is outgoing mutators (`[]` for slices), and `U` is the slice's own return type.
</details>

<details>
<summary>3. How do you prevent property name collisions when spreading multiple slices?</summary>

Prefix slice properties/actions (`authLoading`, `cartLoading`) or nest each slice under a namespace key (`auth: { ... }`, `cart: { ... }`).
</details>

<details>
<summary>4. How does one slice read or call actions on another slice?</summary>

Via the `get()` function passed as the second parameter to `StateCreator`: `(set, get) => ({ ... get().clearCart() })`.
</details>

<details>
<summary>5. Why do we pass <code>(...a)</code> when combining slices in <code>create&lt;BoundStore&gt;()((...a) =&gt; ({ ... }))</code>?</summary>

Zustand passes `(set, get, store)` as 3 arguments to the initializer. Spreading `...a` forwards all three arguments—including any middleware-wrapped `set`/`get`—to each slice creator.
</details>

<details>
<summary>6. Does combining slices into one store hurt re-render performance?</summary>

Not if `model/` uses atomic selectors or `useShallow`. React only re-renders subscribers whose selected slice value changed by `Object.is`.
</details>

<details>
<summary>7. How do you test a single slice in isolation?</summary>

Either instantiate a test store with just that slice (if it has no cross-slice `get()` dependencies) or create a fresh combined store via a `createAppStore()` factory in `beforeEach`.
</details>

<details>
<summary>8. Can a slice still import pure business logic from <code>domain/</code>?</summary>

Yes. Slices live in `state/`, so they can import pure TypeScript helpers from `domain/` and `shared/utils/`, while never importing `ui/` or `model/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a Notification Slice With <code>StateCreator</code></summary>

Write `createToastSlice` with `toasts: string[]`, `pushToast(msg)`, and `clearToasts()` typed against `AppStore`.

**Solution:**
```ts
import type { StateCreator } from 'zustand';

export interface ToastSlice {
  toasts: string[];
  pushToast: (msg: string) => void;
  clearToasts: () => void;
}

export const createToastSlice: StateCreator<ToastSlice, [], [], ToastSlice> = (set) => ({
  toasts: [],
  pushToast: (msg) => set((s) => ({ toasts: [...s.toasts, msg] })),
  clearToasts: () => set({ toasts: [] }),
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Combine Two Slices Into <code>useWorkspaceStore</code></summary>

Combine `ToastSlice` and a `ThemeSlice` (`theme: 'light' | 'dark'`) using `create<WorkspaceStore>()((...a) => ...)`.

**Solution:**
```ts
import { create, type StateCreator } from 'zustand';

interface ThemeSlice { theme: 'light' | 'dark'; toggleTheme: () => void; }
interface ToastSlice { toasts: string[]; pushToast: (m: string) => void; }
type WorkspaceStore = ThemeSlice & ToastSlice;

const createThemeSlice: StateCreator<WorkspaceStore, [], [], ThemeSlice> = (set) => ({
  theme: 'light',
  toggleTheme: () => set((s) => ({ theme: s.theme === 'light' ? 'dark' : 'light' })),
});

const createToastSlice: StateCreator<WorkspaceStore, [], [], ToastSlice> = (set) => ({
  toasts: [],
  pushToast: (m) => set((s) => ({ toasts: [...s.toasts, m] })),
});

export const useWorkspaceStore = create<WorkspaceStore>()((...a) => ({
  ...createThemeSlice(...a),
  ...createToastSlice(...a),
}));
```
</details>

<details>
<summary>Exercise 3 (Medium): Cross-Slice Action Triggering Toast on Theme Change</summary>

Update `toggleTheme` so it calls `get().pushToast(...)` after switching themes.

**Solution:**
```ts
const createThemeSlice: StateCreator<WorkspaceStore, [], [], ThemeSlice> = (set, get) => ({
  theme: 'light',
  toggleTheme: () => {
    const next = get().theme === 'light' ? 'dark' : 'light';
    set({ theme: next });
    get().pushToast(`Switched to ${next} theme`);
  },
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Type a Slice Using <code>devtools</code> Middleware Mutators</summary>

Add `[['zustand/devtools', never]]` mutator typing to `createThemeSlice` and pass an action name `'theme/toggle'`.

**Solution:**
```ts
import type { StateCreator } from 'zustand';

type DevtoolsMutator = [['zustand/devtools', never]];
interface ThemeSlice { theme: 'light' | 'dark'; toggleTheme: () => void; }

export const createThemeSlice: StateCreator<ThemeSlice, DevtoolsMutator, [], ThemeSlice> = (
  set
) => ({
  theme: 'light',
  toggleTheme: () =>
    set((s) => ({ theme: s.theme === 'light' ? 'dark' : 'light' }), undefined, 'theme/toggle'),
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Expose Feature-Scoped <code>model/</code> Hooks Over a Combined Store</summary>

Create `useThemeViewModel()` in `model/` and a pure `<ThemeButton />` in `ui/` so `ui/` has zero knowledge of `useWorkspaceStore`.

**Solution:**
```tsx
// model/useThemeViewModel.ts
import { useWorkspaceStore } from '../state/useWorkspaceStore';

export function useThemeViewModel() {
  const theme = useWorkspaceStore((s) => s.theme);
  const toggleTheme = useWorkspaceStore((s) => s.toggleTheme);
  return { theme, onToggle: toggleTheme };
}

// ui/ThemeButton.tsx
export function ThemeButton({ theme, onToggle }: { theme: 'light' | 'dark'; onToggle: () => void }) {
  return <button type="button" onClick={onToggle}>Theme: {theme}</button>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Avoid Key Collisions With Namespaced Slices + Immer</summary>

Design a store where `auth` and `cart` slices live under `s.auth` and `s.cart` namespaces using `immer` so both can have a `.reset()` method without collision.

**Solution:**
```ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface NamespacedStore {
  auth: { user: string | null; reset: () => void };
  cart: { count: number; reset: () => void };
}

export const useNamespacedStore = create<NamespacedStore>()(
  immer((set) => ({
    auth: {
      user: null,
      reset: () => set((d) => { d.auth.user = null; }),
    },
    cart: {
      count: 0,
      reset: () => set((d) => { d.cart.count = 0; }),
    },
  }))
);
```
</details>

---

**Navigation:** [← Previous: Derived State in Zustand](./11-derived-state-in-zustand.md) | [Module Index](./README.md) | [Next: Zustand Middleware (persist, devtools, immer) →](./13-zustand-middleware-persist-devtools-immer.md)
