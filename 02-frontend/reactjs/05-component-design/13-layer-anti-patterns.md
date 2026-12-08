# Layer Anti-Patterns & Architecture Smells

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Layer violations (especially `useEffect` data-fetching chains and store subscriptions in leaf `ui/` components) defeat React Compiler 1.0 memoization and bloat UI chunks.

---

## 1. Concept Overview

Even teams that adopt `domain/`, `api/`, `state/`, `model/`, and `ui/` folders often drift back into **layer anti-patterns** under deadline pressure. Four smells account for the majority of architectural decay in React codebases:

1. **Effects for data fetching** (`useEffect(() => { fetch(...).then(setState) }, [])`).
2. **Store access in leaf `ui/` components** (`useAuthStore` or `useCartStore` inside `<Avatar />` or `<PriceTag />`).
3. **Business rules in JSX** (tax math, permission checks, status derivation inline inside `.tsx` markup).
4. **Copying server data into Zustand** (`useEffect(() => store.setItems(query.data), [query.data])`).

```mermaid
flowchart LR
    AP1["useEffect + fetch"] -->|"Replace with"| FIX1["api/ queryOptions + model/ useQuery"]
    AP2["Leaf ui/ -> Zustand"] -->|"Replace with"| FIX2["Props from model/ container"]
    AP3["Business math in JSX"] -->|"Replace with"| FIX3["Pure domain/ functions"]
    AP4["Copy query.data -> Zustand"] -->|"Replace with"| FIX4["Single source of truth in TanStack Query"]
```

**Why before how:** Each of these shortcuts feels faster for a 10-line ticket, but creates exponential test friction, stale-closure race conditions, and dual-source-of-truth bugs. Recognizing the smell early lets you route code to the right layer in seconds.

---

## 2. Key Mechanics & Architecture

### The 4 Big Layer Anti-Patterns at a Glance

| Anti-Pattern | Violated Layer | Symptom in Production | Correct Layer |
| :--- | :--- | :--- | :--- |
| **`useEffect` for Data Fetching** | `ui/` / `model/` | Waterfalls, race conditions, StrictMode double-fetch bugs, no caching | `api/` (`queryOptions`) + `model/` (`useQuery`) |
| **Store Access in Leaf `ui/`** | `ui/` | Storybook & unit tests break without global store state | `model/` reads store, passes plain props to `ui/` |
| **Business Rules in JSX** | `ui/` | Untestable logic trapped in DOM tests; duplicated across views | `domain/` pure TypeScript functions |
| **Copying Server Data into Zustand** | `state/` | Stale UI after mutations, manual cache invalidation bugs | Keep server state in TanStack Query; `state/` holds UI/client state only |

### Technical Characteristics Table

| Characteristic | Anti-Pattern Behavior | Layered Behavior |
| :--- | :--- | :--- |
| **Execution Phase** | `useEffect` fetches run **after** commit (network waterfall) | `queryOptions` / route loaders prefetch before or during render |
| **Batching Semantics** | `useEffect` sync (`query.data` -> Zustand) triggers an extra render pass | Derived data computed during render in `model/`/`domain/` (0 extra commits) |
| **StrictMode Behavior** | Un-cancelled `useEffect` fetches race and overwrite newer responses | TanStack Query deduplicates and manages `AbortSignal` automatically |
| **React Compiler Impact** | Impure store/fetch calls inside `ui/` prevent Compiler bailouts | Pure `ui/` and `domain/` optimize cleanly at build time |

---

## 3. Real-World Code Examples

### 3.1 Anti-Pattern 1: `useEffect` for Data Fetching -> `api/` + `model/`

```tsx
// BAD: Race condition (if userId changes fast, stale response wins), no cache, StrictMode double-fetch
function BadUserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<{ name: string } | null>(null);
  useEffect(() => {
    fetch(`/api/users/${userId}`).then((r) => r.json()).then(setUser);
  }, [userId]);
  return <p>{user?.name ?? 'Loading…'}</p>;
}
```

```ts
// GOOD: api/userApi.ts + model/useUserProfileViewModel.ts
import { queryOptions, useQuery } from '@tanstack/react-query';

export interface UserApiClient {
  getById: (id: string, signal?: AbortSignal) => Promise<{ name: string }>;
}

export const userQueries = {
  detail: (api: UserApiClient, userId: string) =>
    queryOptions({
      queryKey: ['users', userId] as const,
      queryFn: ({ signal }) => api.getById(userId, signal),
    }),
};

export function useUserProfileViewModel(api: UserApiClient, userId: string) {
  const { data, isPending } = useQuery(userQueries.detail(api, userId));
  return { name: data?.name ?? null, isLoading: isPending };
}
```

### 3.2 Anti-Pattern 2: Store Access in Leaf `ui/` Components

```tsx
// BAD: ui/DeleteOrderButton.tsx imports Zustand store directly
import { useAuthStore } from '../state/authStore';

export function BadDeleteOrderButton({ onDelete }: { onDelete: () => void }) {
  const role = useAuthStore((s) => s.user?.role);
  if (role !== 'admin') return null;
  return <button type="button" onClick={onDelete}>Delete</button>;
}
```

```tsx
// GOOD: ui/DeleteOrderButton.tsx receives plain boolean prop
export interface DeleteOrderButtonProps {
  canDelete: boolean;
  onDelete: () => void;
}

export function DeleteOrderButton({ canDelete, onDelete }: DeleteOrderButtonProps) {
  if (!canDelete) return null;
  return <button type="button" onClick={onDelete}>Delete</button>;
}
```

And the permission rule `canDeleteOrder(user)` lives in `domain/orderPermissions.ts`, called by `model/useOrderViewModel.ts`.

### 3.3 Anti-Pattern 3: Business Rules in JSX -> `domain/`

```tsx
// BAD: Tax & discount math embedded in JSX
function BadCheckoutSummary({ priceCents, qty, isVip }: { priceCents: number; qty: number; isVip: boolean }) {
  return (
    <p>
      Total: ${(((priceCents * qty) * (isVip ? 0.85 : 1)) * 1.08 / 100).toFixed(2)}
    </p>
  );
}
```

```ts
// GOOD: domain/checkoutMath.ts (pure TS, 100% unit-testable)
export function calculateCheckoutTotalCents(priceCents: number, qty: number, isVip: boolean): number {
  const subtotal = priceCents * qty;
  const discounted = isVip ? Math.round(subtotal * 0.85) : subtotal;
  return Math.round(discounted * 1.08);
}

export function formatCents(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

### 3.4 Anti-Pattern 4: Copying Server Data into Zustand

```ts
// BAD: Dual source of truth — query cache and Zustand store drift out of sync!
function useBadOrdersSync(api: OrderApiClient) {
  const setOrders = useOrderStore((s) => s.setOrders);
  const { data } = useQuery({ queryKey: ['orders'], queryFn: () => api.list() });
  useEffect(() => {
    if (data) setOrders(data);
  }, [data, setOrders]);
}
```

**Fix:** Delete `orders` from Zustand completely. Keep `orders` in TanStack Query (`useQuery`), and keep **only client-only UI state** (like `selectedOrderId: string | null` or `isDrawerOpen: boolean`) in Zustand:

```ts
// GOOD: state/orderUiStore.ts holds ONLY client UI state
import { create } from 'zustand';

interface OrderUiState {
  selectedOrderId: string | null;
  selectOrder: (id: string | null) => void;
}

export const useOrderUiStore = create<OrderUiState>((set) => ({
  selectedOrderId: null,
  selectOrder: (selectedOrderId) => set({ selectedOrderId }),
}));
```

### 3.5 Automated Catch: ESLint + `dependency-cruiser` Output

When a developer accidentally imports Zustand in `ui/`, ESLint catches it immediately:

```text
Output:
src/features/orders/ui/DeleteOrderButton.tsx
  1:1  error  'zustand' import is restricted from being used. UI components cannot read or write Zustand stores.  no-restricted-imports

✖ 1 problem (1 error, 0 warnings)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Fetching inside `useEffect` on mount | Treating React effects as lifecycle data loaders | Use `api/` `queryOptions` + `useQuery` or router loaders |
| Reading Zustand in leaf `ui/` atoms | Avoiding passing 1–2 props from container | Pass props from `model/` container; enforce with ESLint |
| Inline tax/date/permission math in JSX | Mixing `domain/` into `ui/` | Extract pure `domain/` functions and pass formatted strings/booleans |
| Mirroring `useQuery` data into Zustand | Treating Zustand like Redux Toolkit for server data | Let TanStack Query own server state; Zustand owns client UI state |
| Deriving state via `useEffect` + `setState` | Extra render pass and stale state | Compute derived values inline during render in `model/`/`domain/` |
| Importing `react-router` `useNavigate` inside `ui/` | Coupling reusable buttons to a specific router | Pass `onClick` or render via slot / `asChild` |

---

## 5. React Internals: Beneath the Abstraction

Anti-patterns like copying `query.data` into Zustand via `useEffect` trigger a **double-commit cycle**:
1. TanStack Query resolves -> Container Fiber renders with new `data` -> DOM commits.
2. Passive `useEffect` runs -> calls `setOrders(data)` -> Zustand's `useSyncExternalStore` marks the Fiber dirty -> **second render + second DOM commit** with stale intermediate state in between.

Computing derived values synchronously in `model/` (using pure `domain/` functions) completes in a **single render pass** with zero intermediate inconsistency.

---

## 6. Performance, Bundling & React Compiler

- **Eliminating Effect Waterfalls:** Moving fetches out of `useEffect` into `queryOptions` + route loaders allows parallel data fetching before components mount.
- **Compiler Optimization:** Removing `useEffect` state-mirroring and store imports from `ui/` unlocks full React Compiler 1.0 auto-memoization across the UI tree.

---

## 7. Accessibility (a11y) & Usability

When business rules (`canSubmit`, `validationErrors`, `isExpired`) live in `domain/` and `model/`, `ui/` receives clean booleans and strings to drive `disabled`, `aria-disabled`, `aria-invalid`, and `role="alert"`—preventing inconsistent states where a button looks enabled while an inline JSX check silently blocks submission.

---

## 8. Testing & Verification Patterns

Test that your `state/` store contains **zero** server entities and that `domain/` rules work without React:

```ts
import { describe, it, expect } from 'vitest';
import { calculateCheckoutTotalCents, formatCents } from './checkoutMath';

describe('checkoutMath (domain/)', () => {
  it('applies VIP discount and 8% tax cleanly', () => {
    const total = calculateCheckoutTotalCents(1000, 2, true);
    expect(total).toBe(1836);
    expect(formatCents(total)).toBe('$18.36');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` fetching common; Redux mirrored server + UI state | Migrate server state to TanStack Query |
| **React 18** | StrictMode double-invokes `useEffect`, exposing fetch race conditions | Replace `useEffect` fetches with `useQuery` + `AbortSignal` |
| **React 19** | `use(Promise)`, `<Activity>`, React Compiler 1.0 | Keep `ui/` pure, server cache in `api/`/`model/`, client state in `state/` |

---

## 10. Security & Hardening

- **Never Enforce Permissions Only in JSX:** Hiding `<DeleteOrderButton canDelete={false} />` in `ui/` is a UX convenience, **not** security. Always enforce authorization on the backend API and validate session roles in `domain/`/`api/`.
- **Avoid Stale Auth in Zustand Mirrors:** Copying user permissions from an API query into a separate Zustand store risks leaving stale admin privileges cached after logout; invalidate TanStack Query on sign-out.

---

## 11. Real-World Case Study

An internal CRM suffered from a "ghost row" bug: deleting a customer updated the backend, but the table still showed the deleted customer for 2 seconds or until page reload. The root cause was a `useEffect` copying `useQuery` customers into a Zustand store (`useCustomerStore`). Removing the store mirror and deriving `filteredCustomers` directly from `useQuery` + `domain/filterCustomers` eliminated the bug completely and deleted 140 lines of boilerplate.

---

## 12. Interview Q&A

<details>
<summary>1. Why is `useEffect` for data fetching an anti-pattern in modern React?</summary>
It creates component-mount network waterfalls, lacks built-in caching/deduplication/retries, requires manual `AbortController` cleanup to avoid race conditions, and double-fires in React 18/19 StrictMode. Use `api/` `queryOptions` + `useQuery` instead.
</details>

<details>
<summary>2. What is wrong with copying `useQuery` data into Zustand?</summary>
It creates two sources of truth for server data, triggers extra `useEffect` re-render cycles, and breaks automatic background refetching, stale-while-revalidate, and cache invalidation.
</details>

<details>
<summary>3. When *should* data live in Zustand (`state/`)?</summary>
Only for **client-owned state** that the server does not own—such as active modal/drawer state, multi-step wizard drafts before submission, sidebar collapsed state, or filter UI selections (or `nuqs` for URL-persisted filters).
</details>

<details>
<summary>4. Why is reading a Zustand store inside a leaf `ui/` component an anti-pattern?</summary>
It couples a presentational component to global app state, breaking Storybook isolation, props-only Vitest rendering, and ESLint `no-restricted-imports` boundaries.
</details>

<details>
<summary>5. Where should permission checks like `user.role === 'admin' && !order.locked` live?</summary>
In a pure `domain/` function (`canDeleteOrder(user, order)`), called by `model/` to pass `canDelete: boolean` into `ui/`.
</details>

<details>
<summary>6. How do you fix `useEffect` derived state (`useEffect(() => setFullName(first + last), [first, last])`)?</summary>
Delete both the `useState` and `useEffect`, and compute `const fullName = formatFullName(first, last)` directly during render in `model/` or `domain/`.
</details>

<details>
<summary>7. How can you catch layer anti-patterns automatically before code review?</summary>
Combine ESLint `no-restricted-imports` (banning stores, queries, and `domain/` inside `ui/`), `eslint-plugin-react-hooks` (Compiler & effect rules), and `dependency-cruiser` in CI.
</details>

<details>
<summary>8. What is the single exception to "no store in leaf components"?</summary>
Only when React DevTools Profiler proves a deep list item has a measurable parent re-render bottleneck—and even then, wrap the leaf in a thin `model/` container slot rather than importing Zustand inside `ui/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace `useEffect` Fetch with `queryOptions`</summary>

Refactor a `useEffect(() => fetch('/api/tasks').then(...))` hook into `api/taskApi.ts` + `useTasksViewModel`.

```ts
import { queryOptions, useQuery } from '@tanstack/react-query';

export interface TaskApiClient {
  list: (signal?: AbortSignal) => Promise<Array<{ id: string; title: string }>>;
}

export const taskQueries = {
  list: (api: TaskApiClient) =>
    queryOptions({
      queryKey: ['tasks'] as const,
      queryFn: ({ signal }) => api.list(signal),
    }),
};

export function useTasksViewModel(api: TaskApiClient) {
  const { data = [], isPending } = useQuery(taskQueries.list(api));
  return { tasks: data, isLoading: isPending };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Extract Inline JSX Business Rule to `domain/`</summary>

Move `const isOverdue = invoice.status !== 'paid' && invoice.dueMs < nowMs` out of JSX into `domain/invoiceStatus.ts`.

```ts
export function isInvoiceOverdue(status: 'paid' | 'pending', dueMs: number, nowMs: number): boolean {
  return status !== 'paid' && dueMs < nowMs;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Eliminate Server-Data Mirroring in Zustand</summary>

Remove `items` and `setItems` from `useInventoryStore` (which was synced from `useQuery` via `useEffect`), leaving only `searchTerm` in `state/`.

```ts
import { create } from 'zustand';

interface InventoryUiState {
  searchTerm: string;
  setSearchTerm: (term: string) => void;
}

export const useInventoryUiStore = create<InventoryUiState>((set) => ({
  searchTerm: '',
  setSearchTerm: (searchTerm) => set({ searchTerm }),
}));
```
</details>

<details>
<summary>Exercise 4 (Medium): Decouple a Leaf `ui/` Component from `useAuthStore`</summary>

Refactor `<AdminBadge />` from calling `useAuthStore` to accepting `isAdmin: boolean`.

```tsx
export function AdminBadge({ isAdmin }: { isAdmin: boolean }) {
  if (!isAdmin) return null;
  return <span className="rounded bg-indigo-100 px-2 py-0.5 text-xs font-semibold">Admin</span>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Replace `useEffect` Derived State with Pure Render Computation</summary>

Refactor a component using `useEffect` to compute `filteredItems` into a `model/` hook computing it synchronously with `domain/` helpers.

```ts
import { useQuery } from '@tanstack/react-query';
import { useInventoryUiStore } from '../state/inventoryUiStore';

export function useInventoryViewModel(api: { list: () => Promise<Array<{ id: string; name: string }>> }) {
  const searchTerm = useInventoryUiStore((s) => s.searchTerm);
  const { data = [] } = useQuery({ queryKey: ['inventory'], queryFn: () => api.list() });
  const normalized = searchTerm.trim().toLowerCase();
  const filteredItems = normalized
    ? data.filter((item) => item.name.toLowerCase().includes(normalized))
    : data;
  return { filteredItems, searchTerm };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Negative Test for `dependency-cruiser`</summary>

Write a `.dependency-cruiser.cjs` rule that fails if `ui/` imports `state/` or `api/`, and verify the rule blocks `ui/BadWidget.tsx`.

```js
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-depend-on-logic-or-data',
      severity: 'error',
      from: { path: '/ui/' },
      to: { path: '/(model|state|api|domain)/' },
    },
  ],
};
```
</details>

---

**Navigation:** [← Previous: Testing Each Layer](./12-testing-each-layer.md) | [Module Index](./README.md)
