# Choosing State Management

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes JSX and callbacks, reducing manual `useMemo`/`useCallback` boilerplate for Context values, but does **not** add selective subscriptions to React Context.

---

## 1. Concept Overview

"Which state management library should I use?" is the wrong first question. The right first question is **"What kind of state is this?"** Most state-management pain comes from dumping server caches, URL parameters, form drafts, and ephemeral UI toggles into one global store.

When you classify state first, the remaining **shared client state** is usually small: theme, sidebar state, shopping cart, multi-step wizard progress, or active selection.

```mermaid
flowchart TD
    Q1{"Is it remote server data?"} -->|Yes| TQ["TanStack Query (api/ + model/)"]
    Q1 -->|No| Q2{"Does it belong in the URL?"}
    Q2 -->|Yes| URL["Router / nuqs (state/ + model/)"]
    Q2 -->|No| Q3{"Is it a form draft?"}
    Q3 -->|Yes| RHF["React Hook Form / useActionState (model/)"]
    Q3 -->|No| Q4{"How many components read it?"}
    Q4 -->|One component| Local["useState / useReducer (local)"]
    Q4 -->|Nearby siblings| Lift["Lift state up / children composition"]
    Q4 -->|Many, changes rarely| Ctx["React 19 Context (state/ + model/)"]
    Q4 -->|Many, changes often or outside React| Store{"Access shape?"}
    Store -->|Single store + actions| Zus["Zustand v5.1"]
    Store -->|Bottom-up reactive graph| Jot["Jotai v2"]
    Store -->|Strict event log / large team| RTK["Redux Toolkit v2"]
    Store -->|Finite states + impossible-state guards| XS["XState v5"]
```

In our layered feature architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Client stores** (Context providers, Zustand, Jotai, RTK, XState) live in **`state/`**.
- **View-model hooks** (`useCartViewModel`) live in **`model/`**, composing `state/` + `api/` + `domain/` and returning plain data + callbacks.
- **`ui/` components** remain pure presentational views—they never import Zustand, Redux, Jotai, or TanStack Query directly.

---

## 2. Key Mechanics & Architecture

### State Classification & Boundary Matrix

| State Kind | Examples | Owner Layer | Recommended Tool |
| :--- | :--- | :--- | :--- |
| **Server state** | User profile, orders, product catalog | `api/` + `model/` | [TanStack Query](../12-server-state/README.md) (never copy into Zustand) |
| **URL state** | Filters, pagination, sort, active tab | `state/` + `model/` | [Search params / `nuqs`](../10-routing/06-search-filter-and-url-state.md) |
| **Form state** | Field values, dirty/touched, errors | `model/` (+ `domain/` Zod) | [React Hook Form](../06-forms/README.md) / `useActionState` |
| **Local UI state** | Dropdown open, hover, focus | `ui/` (purely visual) | `useState` |
| **Shared client state** | Cart, theme, sidebar, wizard, selection | `state/` + `model/` | Context, Zustand, Jotai, RTK, or XState |

### Zustand vs Jotai vs Redux Toolkit Decision Matrix

| Criterion | Context + `useReducer` | Zustand v5.1 | Jotai v2 | Redux Toolkit v2 |
| :--- | :--- | :--- | :--- | :--- |
| **Mental Model** | Tree-scoped value delivery | Single store + actions | Bottom-up atomic graph | Unidirectional actions + slices |
| **Selective Re-renders** | No (all readers re-render) | Yes (selectors + `useShallow`) | Yes (per-atom subscription) | Yes (`useSelector` + `createSelector`) |
| **Access Outside React** | No | Yes (`getState()` / `setState()`) | Yes (`getDefaultStore()`) | Yes (`store.getState()` / `dispatch`) |
| **Bundle / Boilerplate** | 0 KB / Low–Medium | ~1 KB / Very Low | ~3 KB / Low | ~12 KB+ / Moderate |
| **Best For** | Theme, auth, scoped widgets | Most shared client state | Interconnected derived graphs | Enterprise apps, strict audit logs |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Store subscriptions (`useSyncExternalStore`) read snapshots synchronously during **Render Phase**; Context reads fiber context links during Render. |
| **Batching Semantics** | React 19 batches all `setState` / store updates inside event handlers, promises, and timeouts into a single commit. |
| **StrictMode Behavior** | Double-invokes component bodies, reducers, and initializers in dev; external stores must stay pure during snapshot reads. |
| **React Compiler Impact** | Auto-memoizes components and Context value objects, but **cannot** prevent Context consumers from re-rendering when the Context value itself changes. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Climbing the Ladder with Composition Before Context

Before reaching for Context or a store, [children and composition](../01-fundamentals/03-children-and-composition.md) eliminate prop drilling without any global state:

```tsx
// ui/DashboardLayout.tsx — pure presentational layout, zero store imports
type DashboardLayoutProps = {
  sidebar: React.ReactNode;
  children: React.ReactNode;
};

export function DashboardLayout({ sidebar, children }: DashboardLayoutProps) {
  return (
    <div className="grid grid-cols-[240px_1fr] min-h-screen">
      <aside className="border-r p-4">{sidebar}</aside>
      <main className="p-6">{children}</main>
    </div>
  );
}
```

### Example 2 (Realistic): Keeping a `model/` Seam Over `state/`

By wrapping the store in a `model/` view-model hook, `ui/` stays decoupled from whether `state/` uses Context, Zustand, or Redux Toolkit:

```ts
// features/cart/domain/cartRules.ts — pure TypeScript, zero React
export type CartItem = { id: string; name: string; price: number; qty: number };

export function computeCartTotal(items: readonly CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
}
```

```ts
// features/cart/state/cartStore.ts — Zustand v5.1 store
import { create } from "zustand";
import type { CartItem } from "../domain/cartRules";

type CartStore = {
  items: CartItem[];
  addItem: (item: Omit<CartItem, "qty">) => void;
  clear: () => void;
};

export const useCartStore = create<CartStore>()((set) => ({
  items: [],
  addItem: (item) =>
    set((s) => {
      const existing = s.items.find((i) => i.id === item.id);
      return {
        items: existing
          ? s.items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i))
          : [...s.items, { ...item, qty: 1 }],
      };
    }),
  clear: () => set({ items: [] }),
}));
```

```ts
// features/cart/model/useCartViewModel.ts — seam between state/domain and ui/
import { useShallow } from "zustand/react/shallow";
import { computeCartTotal } from "../domain/cartRules";
import { useCartStore } from "../state/cartStore";

export function useCartViewModel() {
  const items = useCartStore(useShallow((s) => s.items));
  const addItem = useCartStore((s) => s.addItem);
  const clear = useCartStore((s) => s.clear);

  return {
    items,
    total: computeCartTotal(items),
    onAddItem: addItem,
    onClear: clear,
  };
}
```

```tsx
// features/cart/ui/CartSummary.tsx — pure UI: props in, callbacks out
import type { CartItem } from "../domain/cartRules";

type CartSummaryProps = {
  items: readonly CartItem[];
  total: number;
  onClear: () => void;
};

export function CartSummary({ items, total, onClear }: CartSummaryProps) {
  return (
    <section aria-label="Shopping cart">
      <p>Items: {items.length} — Total: ${total.toFixed(2)}</p>
      <button type="button" onClick={onClear} disabled={items.length === 0}>
        Clear cart
      </button>
    </section>
  );
}
```

### Example 3 (Edge Case & Failure Mode): Server-State Duplication Anti-Pattern vs Clean Split

Copying TanStack Query data into a Zustand store creates stale-cache bugs and manual sync effects:

```ts
// BAD: mirroring server data in client store (stale cache, manual loading flags)
// const { data } = useQuery(...);
// useEffect(() => { useProjectStore.getState().setProjects(data); }, [data]);

// GOOD: keep server data in api/ + model/ (TanStack Query) and client UI selection in state/
import { queryOptions } from "@tanstack/react-query";

export const projectsQueryOptions = (orgId: string) =>
  queryOptions({
    queryKey: ["projects", orgId] as const,
    queryFn: async () => {
      const res = await fetch(`/api/orgs/${orgId}/projects`);
      if (!res.ok) throw new Error("Failed to load projects");
      return res.json() as Promise<Array<{ id: string; name: string }>>;
    },
    staleTime: 60_000,
    gcTime: 5 * 60_000,
  });
```

```text
Output:
- Domain rule computeCartTotal([{ id: "1", name: "Pen", price: 2.5, qty: 2 }]) => 5
- Swapping Zustand for RTK inside state/ + model/ requires 0 edits to ui/CartSummary.tsx
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Importing `useCartStore` inside `ui/`** | Couples presentational JSX to a concrete store singleton, breaking isolated UI tests. | Subscribe in `model/useCartViewModel.ts` and pass plain props/callbacks to `ui/`. |
| **Copying server data into Zustand/RTK** | Rebuilds a cache without `staleTime`, deduplication, or background refetching. | Keep server state in TanStack Query (`api/` + `model/`) and store only client UI state in `state/`. |
| **One mega-Context for the whole app** | Context has no selectors; any field update re-renders every consumer. | Split Context by update rate/domain, or use Zustand/Jotai with selectors. |
| **Storing derived values in state** | `total` and `filteredCount` drift out of sync with `items`. | Compute derived values in `domain/` pure functions or derived atoms/selectors. |
| **Mirroring URL params in a store** | Two sources of truth diverge on browser Back/Forward navigation. | Store filters/tabs/pagination in URL search params (`nuqs` or router). |
| **Reaching for Redux for 3 booleans** | Adds slice, provider, and action ceremony for trivial local UI state. | Start with `useState`, lift state, and climb the ladder only when measured. |

---

## 5. React Internals: Beneath the Abstraction

React state primitives and external store libraries plug into different Fiber mechanisms:

1. **Built-in `useState` / `useReducer`**: Stored as a linked list of `hook` objects on `fiber.memoizedState`. Updates schedule work on a **Lane** (e.g., `SyncLane` for clicks, `TransitionLane` for `startTransition`).
2. **React Context**: `createContext` attaches a `ContextDependency` list to consuming Fibers. When `<Context value={next}>` changes (`!Object.is(prev, next)`), React walks the subtree and marks every consumer Fiber dirty—bypassing `React.memo`.
3. **External Stores (`Zustand`, `Redux`, `Jotai`)**: Use React's `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)` to read synchronous snapshots during render and re-check for **tearing** before commit in Concurrent React.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes JSX elements and object literals (`useMemo` around Context `value` objects), eliminating accidental new-reference renders. However, if a field *actually* changes, all Context consumers still re-render.
- **Bundle Footprint**: React Context is **0 KB** extra; Zustand is **~1 KB** min+gzip; Jotai is **~3 KB**; Redux Toolkit + React-Redux is **~12–15 KB**. Vite 8 (Rolldown) tree-shakes unused middleware (`persist`, `devtools`, `immer`).
- **Rule of Thumb**: Optimize *subscription granularity* (selectors/atoms) before micro-optimizing component renders.

---

## 7. Accessibility (a11y) & Usability

State transitions must be communicated to assistive technologies, not just visual CSS:
- **Loading & Status Announcements**: When client state transitions to `"loading"` or `"error"`, expose `aria-live="polite"` status regions or `aria-busy={isLoading}` on the container in `ui/`.
- **Disclosure & Selection**: Persist or share `isExpanded` / `selectedId` in `state/`, and bind `aria-expanded`, `aria-controls`, and `aria-selected` in `ui/` so keyboard and screen-reader users stay oriented.
- **Focus Management**: Avoid unmounting focused controls during state transitions; restore focus to the trigger when closing modals/drawers.

---

## 8. Testing & Verification Patterns

Because `domain/`, `state/`, `model/`, and `ui/` are separated, each layer tests cleanly without heavy mocking:

```ts
// features/cart/domain/cartRules.test.ts — zero React, zero DOM
import { describe, expect, it } from "vitest";
import { computeCartTotal } from "./cartRules";

describe("computeCartTotal", () => {
  it("sums price * qty", () => {
    expect(computeCartTotal([{ id: "1", name: "Pen", price: 2.5, qty: 3 }])).toBe(7.5);
  });
});
```

```tsx
// features/cart/ui/CartSummary.test.tsx — props only, zero store or provider
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CartSummary } from "./CartSummary";

describe("CartSummary", () => {
  it("disables clear button when empty and calls onClear when populated", async () => {
    const onClear = vi.fn();
    const { rerender } = render(<CartSummary items={[]} total={0} onClear={onClear} />);
    expect(screen.getByRole("button", { name: /clear cart/i })).toBeDisabled();

    rerender(
      <CartSummary
        items={[{ id: "1", name: "Pen", price: 2.5, qty: 2 }]}
        total={5}
        onClear={onClear}
      />
    );
    await userEvent.click(screen.getByRole("button", { name: /clear cart/i }));
    expect(onClear).toHaveBeenCalledOnce();
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy batching (only inside React events); Context `<Ctx.Provider>`; `useSubscription` package | Upgrade to React 18+ `createRoot` for automatic batching and `useSyncExternalStore`. |
| **React 18** | Automatic batching everywhere; `useSyncExternalStore` introduced for stores | Zustand v4/v5 and RTK v2 rely on `useSyncExternalStore` to prevent concurrent tearing. |
| **React 19** | `<Context value={...}>` shorthand; `use(Context)` conditional reads; `useActionState`; Compiler 1.0 | Drop `.Provider` boilerplate; replace `useFormState` with `useActionState`; let Compiler handle Context value memoization. |

---

## 10. Security & Hardening

- **Never persist auth tokens or PII in `localStorage`** via Zustand `persist` or `localStorage` effects—XSS scripts can read `localStorage` directly. Keep tokens in `HttpOnly` cookies or in-memory variables.
- **Validate rehydrated storage**: Treat persisted client state (`localStorage` / URL params) as untrusted user input; parse with a [Zod](../GLOSSARY.md) schema in `domain/` before hydrating `state/`.
- **Avoid leaking server state across SSR requests**: Module-level singletons (Zustand/Jotai default stores) are shared across requests on Node/Edge servers; scope per-request stores with Context in SSR apps.

---

## 11. Real-World Case Study

**Scenario**: An e-commerce dashboard initially placed product catalogs, URL filter params, checkout form fields, and cart items into one global Redux store. Every filter keystroke re-rendered the header, and stale product prices persisted across sessions.

**Refactored Layered Architecture**:
1. **Product catalog** moved to `api/productsQuery.ts` (TanStack Query `queryOptions`).
2. **Search/sort filters** moved to `state/filterParams.ts` (`nuqs` URL state).
3. **Checkout draft** moved to `model/useCheckoutForm.ts` (React Hook Form + `domain/checkoutSchema.ts` Zod v4).
4. **Shopping cart** stayed in `state/cartStore.ts` (Zustand v5.1 with `persist` + Zod migration).
5. **`ui/` components** receive plain props from `model/useCartViewModel.ts`, cutting global store code by 75% and eliminating cross-feature re-renders.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you classify state before picking a state management library?</summary>
Because server state, URL state, form state, and local UI state already have purpose-built solutions (TanStack Query, router/URL params, React Hook Form, `useState`). Classifying first leaves only true shared client state, often eliminating the need for a heavy global store.
</details>

<details>
<summary>2. What is the difference between React Context and Zustand?</summary>
Context is a dependency-injection/delivery mechanism backed by `useState` or `useReducer`; any value change re-renders all consumers. Zustand is an external store using `useSyncExternalStore` with selector functions, supporting selective re-renders, middleware, and access outside React.
</details>

<details>
<summary>3. Why is copying TanStack Query data into Zustand or Redux an anti-pattern?</summary>
It creates two sources of truth, breaks automatic background refetching, `staleTime`, and `gcTime` garbage collection, and forces manual `useEffect` synchronization that introduces race conditions.
</details>

<details>
<summary>4. When would you choose Jotai over Zustand?</summary>
Choose Jotai when state consists of many small, independent pieces with complex bottom-up derived dependencies (e.g., spreadsheet cells, canvas nodes, dynamic filter graphs). Choose Zustand when you want a cohesive store with explicit actions and non-React access.
</details>

<details>
<summary>5. When is Redux Toolkit v2 still the best choice over Zustand?</summary>
In large teams or regulated enterprise apps that benefit from strict unidirectional conventions, a replayable action log, Redux DevTools time-travel, `createEntityAdapter`, and `createListenerMiddleware` for cross-cutting side effects.
</details>

<details>
<summary>6. How do you keep UI components decoupled from your state library?</summary>
Place stores in `state/` and expose a view-model hook in `model/` (e.g., `useCartViewModel`) that returns plain data and callbacks. Presentational `ui/` components only accept props, making library swaps and UI tests trivial.
</details>

<details>
<summary>7. Does React Compiler 1.0 eliminate the need for Zustand or Jotai?</summary>
No. React Compiler auto-memoizes components and values, which helps stabilize Context `value` objects, but it cannot give Context selective subscriptions. When a Context value changes, all consumers still re-render.
</details>

<details>
<summary>8. What happens if you use a module-level Zustand or Jotai store in SSR?</summary>
Because module-level singletons live for the lifetime of the server process, multiple concurrent user requests share the same store instance, leaking one user's state to another. In SSR, instantiate stores per request and pass them via React Context.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify 6 pieces of app state into the correct layer and tool</summary>

Classify: (a) authenticated user's orders list, (b) current table sort column, (c) accordion expanded state, (d) multi-step checkout wizard step, (e) theme (`"light" | "dark"`), (f) credit card input validation error.

**Solution:**
- (a) Server state → TanStack Query (`api/` + `model/`)
- (b) URL state → `nuqs` / router search params (`state/` + `model/`)
- (c) Local UI state → `useState` (`ui/`)
- (d) Shared client state / workflow → `useReducer` + Context or XState (`state/` + `model/`)
- (e) Shared client state (rarely changes) → React 19 Context (`state/` + `model/`)
- (f) Form state → React Hook Form + Zod (`model/` + `domain/`)

</details>

<details>
<summary>Exercise 2 (Easy): Refactor a prop-drilled Layout using children composition</summary>

Refactor `<App user={user} />` → `<Shell user={user} />` → `<Header user={user} />` → `<UserBadge user={user} />` without using Context.

**Solution:**
```tsx
function Shell({ header, children }: { header: React.ReactNode; children: React.ReactNode }) {
  return (
    <div>
      <header>{header}</header>
      <main>{children}</main>
    </div>
  );
}

function App({ user }: { user: { name: string } }) {
  return (
    <Shell header={<UserBadge name={user.name} />}>
      <p>Dashboard content</p>
    </Shell>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a model/ seam hook that hides a Zustand store from ui/</summary>

Create `state/themeStore.ts`, `model/useThemeViewModel.ts`, and `ui/ThemeToggle.tsx` where `ui/ThemeToggle.tsx` has zero Zustand imports.

**Solution:**
```ts
// state/themeStore.ts
import { create } from "zustand";
export const useThemeStore = create<{ theme: "light" | "dark"; toggle: () => void }>()((set) => ({
  theme: "light",
  toggle: () => set((s) => ({ theme: s.theme === "light" ? "dark" : "light" })),
}));

// model/useThemeViewModel.ts
import { useThemeStore } from "../state/themeStore";
export function useThemeViewModel() {
  const theme = useThemeStore((s) => s.theme);
  const onToggle = useThemeStore((s) => s.toggle);
  return { theme, onToggle };
}
```
```tsx
// ui/ThemeToggle.tsx
type ThemeToggleProps = { theme: "light" | "dark"; onToggle: () => void };
export function ThemeToggle({ theme, onToggle }: ThemeToggleProps) {
  return (
    <button type="button" onClick={onToggle} aria-pressed={theme === "dark"}>
      Theme: {theme}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a props-only Vitest test for ThemeToggle</summary>

Test `ThemeToggle` without rendering any store or provider.

**Solution:**
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ThemeToggle } from "./ThemeToggle";

describe("ThemeToggle", () => {
  it("reflects theme and invokes onToggle", async () => {
    const onToggle = vi.fn();
    render(<ThemeToggle theme="dark" onToggle={onToggle} />);
    const btn = screen.getByRole("button", { name: /theme: dark/i });
    expect(btn).toHaveAttribute("aria-pressed", "true");
    await userEvent.click(btn);
    expect(onToggle).toHaveBeenCalledOnce();
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Validate persisted client state with Zod v4 on hydration</summary>

Write a `domain/cartSchema.ts` parser that safely falls back to an empty cart if `localStorage` contains corrupted or tampered JSON.

**Solution:**
```ts
import { z } from "zod";

export const CartItemSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  price: z.number().nonnegative(),
  qty: z.number().int().positive(),
});

export const PersistedCartSchema = z.object({
  items: z.array(CartItemSchema),
});

export function parsePersistedCart(raw: string | null) {
  if (!raw) return { items: [] };
  try {
    const parsed = JSON.parse(raw);
    const result = PersistedCartSchema.safeParse(parsed);
    return result.success ? result.data : { items: [] };
  } catch {
    return { items: [] };
  }
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Identify and fix a layer violation in a React component</summary>

Given a `ui/ProjectHeader.tsx` that calls `useQuery(projectsQueryOptions(orgId))` and `useUiStore(s => s.toggleSidebar)`, refactor it into `model/useProjectHeaderViewModel.ts` + pure `ui/ProjectHeader.tsx`.

**Solution:**
```ts
// model/useProjectHeaderViewModel.ts
import { useQuery } from "@tanstack/react-query";
import { projectsQueryOptions } from "../api/projectsQuery";
import { useUiStore } from "../state/uiStore";

export function useProjectHeaderViewModel(orgId: string) {
  const { data, isPending } = useQuery(projectsQueryOptions(orgId));
  const onToggleSidebar = useUiStore((s) => s.toggleSidebar);
  return { projectCount: data?.length ?? 0, isPending, onToggleSidebar };
}
```
```tsx
// ui/ProjectHeader.tsx — zero TanStack Query or Zustand imports
type ProjectHeaderProps = {
  projectCount: number;
  isPending: boolean;
  onToggleSidebar: () => void;
};

export function ProjectHeader({ projectCount, isPending, onToggleSidebar }: ProjectHeaderProps) {
  return (
    <header>
      <button type="button" onClick={onToggleSidebar}>Menu</button>
      <span>{isPending ? "Loading..." : `${projectCount} projects`}</span>
    </header>
  );
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Context Patterns and Performance →](./01-context-patterns-and-performance.md)
