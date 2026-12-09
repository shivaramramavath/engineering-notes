# Layered Architecture

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 optimizes pure `ui/` components automatically; strict downward dependencies prevent React/DOM code from leaking into `domain/`, keeping pure business logic tree-shakeable and testable in isolation.

---

## 1. Concept Overview

[Feature-Based Architecture](./00-feature-based-architecture.md) decides **where** code lives. **Layered Architecture** decides **what kind of responsibility** each file has **inside** a feature, and—crucially—**which direction imports are allowed to point**.

The core rule is simple: **keep code that changes for different reasons apart**. Changing a backend field name (`price_cents` → `unit_amount`) should never force you to touch JSX. Changing a discount rule should never require mocking `fetch`. Redesigning a button layout should never risk breaking checkout math.

```text
ui/     ──▶ shared/ (only)
model/  ──▶ state/, api/, domain/, shared/
state/  ──▶ domain/, shared/utils/
api/    ──▶ domain/, shared/utils/
domain/ ──▶ (nothing — pure TypeScript)
```

### Dependency Inversion at the Boundary

High-level `model/` hooks and `domain/` rules must **not** depend on concrete transport details (`fetch`, `localStorage`, browser `Date.now()`, analytics SDKs). Instead, `api/` (or `domain/`) defines a **TypeScript interface** (`ProjectsApiClient`, `Clock`, `Storage`), and concrete adapters (`HttpProjectsApiClient`, `InMemoryProjectsApiClient`) implement that interface and are injected via parameters or React Context.

---

## 2. Key Mechanics & Architecture

### Layer Responsibilities & Forbidden Imports

| Layer | Allowed Responsibilities | Forbidden (MUST NOT import or call) |
| :--- | :--- | :--- |
| **`ui/`** | JSX markup, Tailwind/CSS, ARIA, `motion/react` animation props, local visual state (`isOpen`), neutral `shared/dom-hooks` | `api/`, `state/`, `model/`, `domain/` business rules, TanStack Query, Zustand, React Hook Form, Router hooks, `fetch`, `localStorage` |
| **`model/`** | `use*ViewModel(deps)` hooks composing `state/` + `api/` + `domain/`; 3-line thin containers; RHF, TanStack Query, Zustand selectors, router hooks | Direct JSX markup (except 3-line thin container); raw `fetch` bypassing `api/` interfaces |
| **`state/`** | Client UI/session/wizard state (Zustand stores, URL search params via `nuqs`) | Server data caches (never copy TanStack Query data into Zustand), `ui/`, `model/` |
| **`api/`** | Typed `ApiClient` interfaces, HTTP & in-memory/MSW adapters, query key factories, `queryOptions` | `ui/`, `state/`, `model/`, React components |
| **`domain/`** | Pure TypeScript: entity types, Zod schemas, invariants, calculators, DTO-to-domain mappers | `react`, `react-dom`, DOM globals (`window`, `document`), `api/`, `state/`, `model/`, `ui/` |

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + Vite 8.4 |
| :--- | :--- |
| **Execution Phase** | `domain/` executes synchronously in plain JS; `model/` orchestrates React render + effect/query phases; `ui/` executes pure render. |
| **Batching Semantics** | React 19 batches all state updates triggered inside `model/` action callbacks, Promises, and `useTransition` actions. |
| **StrictMode Behavior** | Pure `domain/` functions and props-only `ui/` components survive StrictMode double-render cleanly; side effects stay isolated in `model/`/`api/`. |
| **React Compiler Impact** | Separating `model/` hooks from `ui/` components lets React Compiler 1.0 memoize `ui/` JSX without manual `useCallback`/`useMemo` clutter. |

---

## 3. Real-World Code Examples

### 3.1 Before: Fat Component Mixing All Layers (Anti-Pattern)

```tsx
// ANTI-PATTERN: transport, DTO mapping, pricing rules, and JSX in one file
import { useEffect, useState } from 'react';

export function CheckoutFatComponent() {
  const [items, setItems] = useState<{ id: string; name: string; price: number; qty: number }[]>([]);
  const [coupon, setCoupon] = useState('');
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch('/api/cart')
      .then((r) => r.json())
      .then((dto) =>
        setItems(
          dto.items.map((i: { id: string; name: string; price_cents: number; qty: number }) => ({
            id: i.id,
            name: i.name,
            price: i.price_cents / 100,
            qty: i.qty,
          })),
        ),
      )
      .catch(() => setError('Failed to load cart'));
  }, []);

  const subtotal = items.reduce((sum, i) => sum + i.price * i.qty, 0);
  const discount = coupon === 'SAVE10' ? subtotal * 0.1 : 0;
  const total = subtotal - discount;

  return (
    <div>
      {error ? <p role="alert">{error}</p> : null}
      <input value={coupon} onChange={(e) => setCoupon(e.target.value)} />
      <p>Total: ${total.toFixed(2)}</p>
    </div>
  );
}
```

### 3.2 After: Strict Layered Separation (`domain/`, `api/`, `model/`, `ui/`)

#### Layer 1 — `domain/cart.ts` (Pure TypeScript, Zero React)

```ts
// features/cart/domain/cart.ts
import { z } from 'zod';

export const CartDtoSchema = z.object({
  items: z.array(
    z.object({
      id: z.string(),
      name: z.string(),
      price_cents: z.number().int().nonnegative(),
      qty: z.number().int().positive(),
    }),
  ),
});

export type CartDto = z.infer<typeof CartDtoSchema>;

export interface CartItem {
  id: string;
  name: string;
  priceDollars: number;
  qty: number;
}

export function mapCartDto(dto: CartDto): CartItem[] {
  return dto.items.map((i) => ({
    id: i.id,
    name: i.name,
    priceDollars: i.price_cents / 100,
    qty: i.qty,
  }));
}

export function calculateCartTotals(items: readonly CartItem[], coupon: string) {
  const subtotal = items.reduce((sum, i) => sum + i.priceDollars * i.qty, 0);
  const discount = coupon.trim().toUpperCase() === 'SAVE10' ? subtotal * 0.1 : 0;
  return {
    subtotal,
    discount,
    total: subtotal - discount,
  };
}
```

#### Layer 2 — `api/cart-client.ts` (Interface + Real & Fake Adapters)

```ts
// features/cart/api/cart-client.ts
import { queryOptions } from '@tanstack/react-query';
import { CartDtoSchema, mapCartDto, type CartItem } from '../domain/cart';

export interface CartApiClient {
  getCart(signal?: AbortSignal): Promise<CartItem[]>;
}

export const cartQueries = {
  detail: (client: CartApiClient) =>
    queryOptions({
      queryKey: ['cart', 'detail'] as const,
      queryFn: ({ signal }) => client.getCart(signal),
    }),
};

export class HttpCartApiClient implements CartApiClient {
  async getCart(signal?: AbortSignal): Promise<CartItem[]> {
    const res = await fetch('/api/cart', { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const json: unknown = await res.json();
    return mapCartDto(CartDtoSchema.parse(json));
  }
}

export class InMemoryCartApiClient implements CartApiClient {
  constructor(private readonly items: CartItem[] = []) {}
  async getCart(): Promise<CartItem[]> {
    return [...this.items];
  }
}
```

#### Layer 3 — `model/useCheckoutViewModel.ts` & Thin Container

```tsx
// features/cart/model/useCheckoutViewModel.ts
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { cartQueries, type CartApiClient } from '../api/cart-client';
import { calculateCartTotals } from '../domain/cart';

export function useCheckoutViewModel(client: CartApiClient) {
  const [coupon, setCoupon] = useState('');
  const cartQuery = useQuery(cartQueries.detail(client));
  const items = cartQuery.data ?? [];
  const totals = calculateCartTotals(items, coupon);

  return {
    items,
    coupon,
    totalLabel: `$${totals.total.toFixed(2)}`,
    isLoading: cartQuery.isPending,
    errorMessage: cartQuery.error ? cartQuery.error.message : null,
    onCouponChange: setCoupon,
  };
}

// features/cart/model/CheckoutContainer.tsx
import { CheckoutView } from '../ui/CheckoutView';
import { useCheckoutViewModel } from './useCheckoutViewModel';
import type { CartApiClient } from '../api/cart-client';

export function CheckoutContainer({ client }: { client: CartApiClient }) {
  const vm = useCheckoutViewModel(client);
  return <CheckoutView {...vm} />;
}
```

#### Layer 4 — `ui/CheckoutView.tsx` (Props In, Events Out)

```tsx
// features/cart/ui/CheckoutView.tsx
import type { CartItem } from '../domain/cart'; // type-only if needed, or define ViewItem in ui/

export interface CheckoutViewProps {
  items: readonly { id: string; name: string; priceDollars: number; qty: number }[];
  coupon: string;
  totalLabel: string;
  isLoading: boolean;
  errorMessage: string | null;
  onCouponChange: (next: string) => void;
}

export function CheckoutView({
  items,
  coupon,
  totalLabel,
  isLoading,
  errorMessage,
  onCouponChange,
}: CheckoutViewProps) {
  if (isLoading) return <p role="status">Loading cart...</p>;
  if (errorMessage) return <p role="alert">{errorMessage}</p>;

  return (
    <section aria-label="Checkout">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            {item.name} × {item.qty}
          </li>
        ))}
      </ul>
      <label>
        Coupon
        <input value={coupon} onChange={(e) => onCouponChange(e.target.value)} />
      </label>
      <p>Total: {totalLabel}</p>
    </section>
  );
}
```

### 3.3 Edge Case: Dependency Inversion for `Clock` and `Storage`

If `domain/` or `model/` reads `new Date()` or `localStorage.getItem()` directly, unit tests become flaky or require `vi.useFakeTimers()` everywhere. Hide them behind interfaces:

```ts
// shared/utils/ports.ts
export interface Clock {
  now(): Date;
}

export interface KeyValueStorage {
  get(key: string): string | null;
  set(key: string, value: string): void;
}
```

### 3.4 Failure Mode & Fix: Pass-Through Over-Layering

**Failure Mode:** Creating a `CartService` class that merely wraps `cartApi.getCart()` with zero mapping, validation, or caching—adding boilerplate files without separation of change reasons.

**Fix:** Only introduce a mapper or service function when wire shapes differ from domain shapes or when business rules exist. Small features can keep `domain/` and `api/` concise.

### 3.5 Modern React 19: Form Actions Inside `model/`

In React 19, `useActionState` belongs in `model/` (the view-model hook), passing `formAction`, `isPending`, and `error` down as plain props to the `ui/` `<form action={formAction}>` component. The `ui/` component never imports `react-hook-form` or server/API clients.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `api/` or `useQuery` inside `ui/` | Couples presentation to transport and cache providers | Move queries to `model/use*ViewModel.ts` and pass props to `ui/` |
| Consuming snake_case DTOs directly in `ui/` | Backend renames break JSX across dozens of files | Validate with Zod and map DTO → domain once in `api/` or `domain/` |
| Copying TanStack Query data into Zustand `state/` | Creates dual sources of truth and stale-cache bugs | Keep server state in TanStack Query; keep only client UI state in `state/` |
| Importing `react` or `window` inside `domain/` | Prevents running domain logic in Node/workers and complicates tests | Keep `domain/` 100% pure TypeScript; inject `Clock` or `Storage` |
| Writing JSX markup inside `model/` hooks or containers | Mixes presentation with orchestration | Keep containers to 3 lines: `const vm = useXViewModel(); return <XView {...vm} />` |
| Pass-through wrapper layers with zero logic | Cargo-culting clean architecture | Merge pass-throughs; add abstraction only where change reasons diverge |

---

## 5. React Internals: Beneath the Abstraction

1. **Hook Dispatcher Isolation**: React's internal `ReactSharedInternals.H` hook dispatcher is only active during a component's render phase. By keeping `domain/` free of React hooks, domain functions can run outside React's render cycle (in loaders, event handlers, Web Workers, or Node test runners) without triggering `Invalid hook call` errors.
2. **Shallow Prop Contracts & Reconciliation**: When `model/` returns formatted primitives (`totalLabel: "$90.00"`, `isArchived: true`) to `ui/`, React's fiber reconciliation and React Compiler's equality checks compare primitive values in O(1) time instead of deep-comparing raw DTO graphs.

---

## 6. Performance, Bundling & React Compiler

- **Zero-Cost Interfaces**: TypeScript `interface` definitions (`CartApiClient`, `Clock`) are erased completely at compile time by Vite 8.4 / `tsgo`—zero bytes added to the production bundle.
- **Compiler Memoization**: Pure `ui/` components receiving primitive/stable props from `model/` are ideal candidates for React Compiler 1.0 automatic memoization.
- **Selective Store Subscriptions**: In `model/`, use Zustand v5 `useShallow` when selecting multiple fields from `state/` so unrelated store updates never trigger view-model re-renders.

---

## 7. Accessibility (a11y) & Usability

- **Error & Status Semantics in `ui/`**: Because `model/` converts errors and loading states into explicit booleans/strings (`isLoading`, `errorMessage`), `ui/` can consistently render `role="status"` for loading and `role="alert"` for errors without needing to inspect HTTP status codes.
- **Form Field Association**: When `model/` adapts React Hook Form (`register` / `useController`) into plain `{ value, onChange, onBlur, errorId, invalid }` props, `ui/` wires `aria-invalid={invalid}` and `aria-describedby={errorId}` cleanly.

---

## 8. Testing & Verification Patterns

```text
Output (verified in E:\Learning\rr-scratch-workspace):
 RUN  v5.1.2 E:/Learning/rr-scratch-workspace

 ✓ src/features/arch-projects/arch-projects.test.tsx (3 tests) 290ms
   ✓ domain/project > maps DTO cents to dollars and filters by status and search
   ✓ model/useProjectsViewModel > loads projects from fake ApiClient and archives an item
   ✓ ui/ProjectListView > renders props and emits events with zero providers
```

- **`domain/`**: Tested with plain Vitest `expect()`—fastest possible feedback (<1ms).
- **`model/`**: Tested with `renderHook` + `InMemoryProjectsApiClient`—no network mocking needed.
- **`ui/`**: Tested with `@testing-library/react` passing props directly—zero `QueryClientProvider` or `MemoryRouter`.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class/HOC containers ("smart/dumb" components) common | Replace HOC wrappers with `use*ViewModel` hooks in `model/` |
| **React 18** | Custom hooks + TanStack Query v4/v5 + `forwardRef` | Separate `ui/` from `model/` hooks; enforce with ESLint |
| **React 19.3** | Actions (`useActionState`), `use()`, `ref` prop, React Compiler 1.0 | Keep `useActionState` and `use()` in `model/`; keep `ui/` pure props-only |

---

## 10. Security & Hardening

- **DTO Boundary Validation**: Always parse untrusted API JSON with Zod in `api/`/`domain/` before constructing domain entities, preventing prototype pollution or `NaN` propagation into `ui/`.
- **Error Message Sanitization**: `model/` maps raw `Error` objects into safe user-facing messages (`errorMessage`) so stack traces or internal SQL/API details never render in `ui/`.

---

## 11. Real-World Case Study

**Scenario:** A fintech team needed to support both a web app and an Electron offline desktop mode for invoice calculations.

1. **Before**: Tax and discount math lived inside `<InvoiceEditor />` alongside `fetch()` calls.
2. **Refactor**: Extracted `calculateInvoiceTotals()` into `features/invoices/domain/invoice-math.ts`, defined `InvoiceApiClient` in `api/`, and implemented `HttpInvoiceApiClient` (web) and `SqliteInvoiceApiClient` (Electron) behind the same interface.
3. **Outcome**: Both targets shared 100% of `domain/`, `model/`, and `ui/`, and 200+ tax edge-case unit tests ran in 40ms without jsdom.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between Feature-Based Architecture and Layered Architecture?</summary>

Feature-based architecture organizes code **horizontally by product capability** (`features/cart/`, `features/auth/`). Layered architecture organizes code **vertically by responsibility and change reason** inside each feature (`ui/`, `model/`, `state/`, `api/`, `domain/`), enforcing strict downward dependency direction.

</details>

<details>
<summary>2. Why must ui/ never import from api/, state/, model/, or domain/ business rules?</summary>

When `ui/` imports `api/` or `state/`, every presentational component becomes coupled to HTTP clients, query caches, or store providers. Keeping `ui/` strictly props-in, events-out makes components trivial to test, preview in Storybook with zero providers, and reuse across contexts.

</details>

<details>
<summary>3. How does Dependency Inversion apply to a React frontend?</summary>

Instead of `useProjectsViewModel` importing a concrete `fetch` singleton, it depends on a TypeScript `ProjectsApiClient` interface. Production passes `HttpProjectsApiClient`, while unit tests pass `InMemoryProjectsApiClient`—inverting the dependency so high-level orchestration does not depend on transport details.

</details>

<details>
<summary>4. Where should DTO-to-domain mapping happen, and why?</summary>

At the `api/` or `domain/` boundary, using a Zod schema + pure mapper function. Mapping once at the edge insulates `model/` and `ui/` from backend wire conventions (`snake_case`, cents, nullable strings).

</details>

<details>
<summary>5. How do you handle React Hook Form without violating ui/ layer purity?</summary>

Call `useForm` (or `useController`) inside the `model/` view-model hook and pass plain field props (`value`, `onChange`, `onBlur`, `ref`, `error`) down to the `ui/` input component. The `ui/` component never imports `react-hook-form`.

</details>

<details>
<summary>6. What is a "thin container" in model/, and why keep it to ~3 lines?</summary>

A thin container wires a `use*ViewModel` hook to a `ui/` view: `const vm = useCheckoutViewModel(client); return <CheckoutView {...vm} />`. Keeping it minimal ensures no JSX layout logic leaks into `model/` and no hook/data logic leaks into `ui/`.

</details>

<details>
<summary>7. When is layered separation overkill?</summary>

Pass-through layers—such as a service class that forwards `api.get()` with no validation, mapping, or logic—add indirection without value. Keep small features lean, and introduce mappers or separate files only when responsibilities genuinely diverge.

</details>

<details>
<summary>8. How does React Compiler 1.0 benefit from layered separation?</summary>

React Compiler 1.0 performs static data-flow analysis on components. Pure `ui/` components that accept flat props and emit callbacks have clean, predictable data flow, enabling automatic fine-grained memoization without manual `React.memo` or `useCallback`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Spot the Layer Violations</summary>

List all layer violations in this `ui/UserBadge.tsx` file:
```tsx
import { useQuery } from '@tanstack/react-query';
import { userApi } from '../api/user.api';

export function UserBadge({ userId }: { userId: string }) {
  const { data } = useQuery({ queryKey: ['user', userId], queryFn: () => userApi.get(userId) });
  return <span>{data?.full_name.toUpperCase()}</span>;
}
```

**Solution:**
1. `ui/` imports `@tanstack/react-query` (forbidden).
2. `ui/` imports `../api/user.api` (forbidden).
3. `ui/` consumes raw DTO field `full_name` instead of a mapped domain/view prop.

</details>

<details>
<summary>Exercise 2 (Easy): Write a Pure Domain Mapper</summary>

Write a pure function `mapUserDto` in `domain/user.ts` that converts `{ id: string; full_name: string; created_at: string }` into `{ id: string; displayName: string; createdAt: Date }`.

**Solution:**
```ts
export interface UserDto {
  id: string;
  full_name: string;
  created_at: string;
}

export interface User {
  id: string;
  displayName: string;
  createdAt: Date;
}

export function mapUserDto(dto: UserDto): User {
  return {
    id: dto.id,
    displayName: dto.full_name.trim(),
    createdAt: new Date(dto.created_at),
  };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Invert a LocalStorage Dependency</summary>

Refactor `useThemePreference` so it does not call `window.localStorage` directly, enabling pure unit testing.

**Solution:**
```ts
// shared/utils/ports.ts
export interface KeyValueStorage {
  get(key: string): string | null;
  set(key: string, value: string): void;
}

// features/settings/model/useThemePreference.ts
import { useState } from 'react';
import type { KeyValueStorage } from '@/shared/utils/ports';

export function useThemePreference(storage: KeyValueStorage) {
  const [theme, setTheme] = useState(() => storage.get('theme') ?? 'light');

  function updateTheme(next: 'light' | 'dark') {
    storage.set('theme', next);
    setTheme(next);
  }

  return { theme, updateTheme };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Split a Fat Component into model/ and ui/</summary>

Refactor a component that uses `useProjectsFilterStore` (Zustand) directly in JSX so `ui/` becomes pure props-only.

**Solution:**
```tsx
// model/useFilterBarViewModel.ts
import { useShallow } from 'zustand/react/shallow';
import { useProjectsFilterStore } from '../state/projects-filter.store';

export function useFilterBarViewModel() {
  return useProjectsFilterStore(
    useShallow((s) => ({
      search: s.search,
      onSearchChange: s.setSearch,
    })),
  );
}

// ui/FilterBarView.tsx
export interface FilterBarViewProps {
  search: string;
  onSearchChange: (next: string) => void;
}

export function FilterBarView({ search, onSearchChange }: FilterBarViewProps) {
  return <input aria-label="Search" value={search} onChange={(e) => onSearchChange(e.target.value)} />;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Test a View-Model Hook with an In-Memory Fake</summary>

Write a Vitest test for `useCheckoutViewModel` using `InMemoryCartApiClient` that verifies coupon `"SAVE10"` reduces a `$100.00` cart to `"$90.00"`.

**Solution:**
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it } from 'vitest';
import { InMemoryCartApiClient } from './api/cart-client';
import { useCheckoutViewModel } from './model/useCheckoutViewModel';

it('applies SAVE10 coupon to totalLabel', async () => {
  const fake = new InMemoryCartApiClient([{ id: '1', name: 'Plan', priceDollars: 100, qty: 1 }]);
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );

  const { result } = renderHook(() => useCheckoutViewModel(fake), { wrapper });
  await waitFor(() => expect(result.current.isLoading).toBe(false));
  expect(result.current.totalLabel).toBe('$100.00');

  act(() => result.current.onCouponChange('SAVE10'));
  expect(result.current.totalLabel).toBe('$90.00');
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Adapter for React Hook Form in model/</summary>

Show how `model/` uses `react-hook-form` with `zod` while passing pure props to `ui/EmailFieldView.tsx`.

**Solution:**
```tsx
// ui/EmailFieldView.tsx
export interface EmailFieldViewProps {
  name: string;
  onChange: React.ChangeEventHandler<HTMLInputElement>;
  onBlur: React.FocusEventHandler<HTMLInputElement>;
  ref: React.Ref<HTMLInputElement>;
  errorMessage?: string;
}

export function EmailFieldView({ errorMessage, ...inputProps }: EmailFieldViewProps) {
  return (
    <div>
      <input type="email" aria-invalid={Boolean(errorMessage)} {...inputProps} />
      {errorMessage ? <span role="alert">{errorMessage}</span> : null}
    </div>
  );
}
```

</details>

---

**Navigation:** [← Previous: Feature-Based Architecture](./00-feature-based-architecture.md) | [Module Index](./README.md) | [Next: API Architecture →](./02-api-architecture.md)
