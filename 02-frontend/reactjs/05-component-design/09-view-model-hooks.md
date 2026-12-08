# View-Model Hooks (`use*ViewModel`) & Thin Containers

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 stabilizes returned `actions` callbacks and derived `state` objects automatically; thin 3-line containers add negligible runtime overhead.

---

## 1. Concept Overview

A **View-Model Hook** (`use<Feature>ViewModel`) lives in `features/<feature>/model/` and acts as the **orchestration bridge** between pure domain rules (`domain/`), server cache (`api/`), client UI state (`state/`), and presentational components (`ui/`).

```mermaid
flowchart TB
    DOM["domain/ (Zod schemas, formatters, rules)"] --> VM["model/ (useInvoiceViewModel)"]
    API["api/ (TanStack Query + ApiClient)"] --> VM
    ST["state/ (Zustand / nuqs URL state)"] --> VM
    VM -->|"{ state, actions }"| CT["model/ (Thin 3-Line Container)"]
    CT -->|"Spreads plain props"| UI["ui/ (InvoiceListView)"]
```

**Why before how:** Without a dedicated `model/` layer, orchestration logic either leaks into `ui/` components (making them untestable without mocking providers) or scatters across multiple ad-hoc hooks that components must manually wire together. A single view-model hook returns a clean `{ state, actions }` contract that a 3-line container passes straight into `ui/`.

---

## 2. Key Mechanics & Architecture

### The `{ state, actions }` Contract + 3-Line Container

1. **Inputs:** Inject external dependencies (`api: ApiClient`, `clock?: Clock`) or read them from a thin context provider so tests can pass in-memory fakes without `vi.mock`.
2. **Composition:** Inside `use<Feature>ViewModel`, combine `useQuery` / `useMutation` (`api/`), Zustand / `nuqs` (`state/`), React Hook Form (`useForm`), and pure `domain/` mappers.
3. **Output:** Return `{ state, actions }` (or pre-mapped UI props).
4. **Thin Container:** A 3-line component in `model/` calls the hook and renders the `ui/` component—containing **zero** JSX layout or business logic.

### Technical Characteristics Table

| Characteristic | Behavior in `model/` Layer |
| :--- | :--- |
| **Execution Phase** | Runs during render (queries, selectors, domain mapping) and event/effect phases (`actions`) |
| **Batching Semantics** | Mutations and Zustand updates inside `actions` batch cleanly under React 19 automatic batching |
| **StrictMode Behavior** | Hook body double-invoked in dev; keep `domain/` mapping pure and side-effects inside `actions` or `useEffect` |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes `actions` callbacks and `{ state, actions }` return object when dependencies are unchanged |

---

## 3. Real-World Code Examples

### 3.1 Basic: Composing `domain/` + `api/` + `state/`

```ts
// features/invoice/model/useInvoiceFilterViewModel.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useInvoiceFilterStore } from '../state/invoiceFilterStore';
import { invoiceQueries, type InvoiceApiClient } from '../api/invoiceApi';
import { formatCurrency, filterInvoices } from '../domain/invoiceRules';

export function useInvoiceFilterViewModel(api: InvoiceApiClient) {
  const queryClient = useQueryClient();
  const statusFilter = useInvoiceFilterStore((s) => s.statusFilter);
  const setStatusFilter = useInvoiceFilterStore((s) => s.setStatusFilter);

  const { data: invoices = [], isPending } = useQuery(invoiceQueries.list(api));

  const archiveMutation = useMutation({
    mutationFn: (id: string) => api.archive(id),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: invoiceQueries.all() }),
  });

  const rows = filterInvoices(invoices, statusFilter).map((inv) => ({
    id: inv.id,
    customerName: inv.customerName,
    formattedTotal: formatCurrency(inv.totalCents),
    status: inv.status,
  }));

  return {
    state: {
      rows,
      statusFilter,
      isLoading: isPending,
      archivingId: archiveMutation.isPending ? archiveMutation.variables ?? null : null,
    },
    actions: {
      setStatusFilter,
      archiveInvoice: (id: string) => archiveMutation.mutate(id),
    },
  };
}
```

### 3.2 Realistic: The Thin 3-Line Container Component

The container lives in `model/` (or `app/`), wires the view-model to `ui/`, and has **no** markup of its own:

```tsx
// features/invoice/model/InvoiceListContainer.tsx
import { useInvoiceApi } from '../api/InvoiceApiContext';
import { useInvoiceFilterViewModel } from './useInvoiceFilterViewModel';
import { InvoiceListView } from '../ui/InvoiceListView';

export function InvoiceListContainer() {
  const api = useInvoiceApi();
  const { state, actions } = useInvoiceFilterViewModel(api);
  return <InvoiceListView {...state} {...actions} />;
}
```

Notice: `InvoiceListView` receives flat props (`rows`, `statusFilter`, `isLoading`, `archivingId`, `setStatusFilter`, `archiveInvoice`) and imports **nothing** from `model/`, `api/`, `state/`, or `domain/`.

### 3.3 Edge Case: Integrating React Hook Form Inside `model/`

When a feature includes a form, `useForm` + `zodResolver` live in `model/`, **not** `ui/`. The view-model exposes plain field props or `register` attributes:

```ts
// features/invoice/model/useCreateInvoiceViewModel.ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { createInvoiceSchema, type CreateInvoiceInput } from '../domain/invoiceSchema';
import type { InvoiceApiClient } from '../api/invoiceApi';

export function useCreateInvoiceViewModel(api: InvoiceApiClient, onCreated: () => void) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<CreateInvoiceInput>({
    resolver: zodResolver(createInvoiceSchema),
    defaultValues: { customerName: '', amountDollars: 0 },
  });

  const submit = handleSubmit(async (values) => {
    await api.create(values);
    onCreated();
  });

  return {
    state: {
      customerField: register('customerName'),
      amountField: register('amountDollars', { valueAsNumber: true }),
      errors: {
        customerName: errors.customerName?.message,
        amountDollars: errors.amountDollars?.message,
      },
      isSubmitting,
    },
    actions: { submit },
  };
}
```

### 3.4 Failure Mode & Fix: Unstable Return References Without Compiler / Shallow Selectors

**Failure Mode:** Returning `{ state: { ... }, actions: { ... } }` from a hook without React Compiler or `useShallow` on Zustand object selectors (`useStore((s) => ({ a: s.a, b: s.b }))`) causes infinite re-render loops in Zustand v5 (`useSyncExternalStore` snapshot instability).

```ts
// BAD: creates a new object every store check -> infinite loop in Zustand v5
const { statusFilter, search } = useInvoiceFilterStore((s) => ({
  statusFilter: s.statusFilter,
  search: s.search,
}));

// GOOD: atomic selectors or useShallow
import { useShallow } from 'zustand/react/shallow';
const { statusFilter, search } = useInvoiceFilterStore(
  useShallow((s) => ({ statusFilter: s.statusFilter, search: s.search })),
);
```

### 3.5 Modern React 19: `useOptimistic` + `useTransition` in a View-Model

```ts
import { useOptimistic, useTransition } from 'react';
import type { Invoice } from '../domain/invoiceRules';
import type { InvoiceApiClient } from '../api/invoiceApi';

export function useQuickPayViewModel(invoices: Invoice[], api: InvoiceApiClient) {
  const [isPending, startTransition] = useTransition();
  const [optimisticInvoices, markOptimisticPaid] = useOptimistic(
    invoices,
    (current, paidId: string) =>
      current.map((inv) => (inv.id === paidId ? { ...inv, status: 'paid' as const } : inv)),
  );

  function markPaid(id: string) {
    startTransition(async () => {
      markOptimisticPaid(id);
      await api.markPaid(id);
    });
  }

  return {
    state: { invoices: optimisticInvoices, isPending },
    actions: { markPaid },
  };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Putting JSX layout inside `model/InvoiceListContainer.tsx` | Mixing presentation into the container layer | Keep containers to ~3 lines; move all JSX to `ui/` |
| Calling `fetch()` directly inside `use*ViewModel` | Bypassing `api/` interface makes hook hard to test | Inject `ApiClient` interface and call `api.*` |
| Writing business math (tax, totals) inside the hook | Duplicating logic that belongs in `domain/` | Extract pure functions to `domain/` and import them |
| Returning raw `useQuery` result (`{ query }`) to `ui/` | Leaks TanStack Query types into `ui/` | Map `query` to `{ rows, isLoading, errorMessage }` |
| Creating one giant `useAppViewModel()` for the whole page | Causes coarse re-renders across unrelated widgets | Scope view-models per feature or widget boundary |
| Selecting `{ a, b }` in Zustand v5 without `useShallow` | `useSyncExternalStore` detects new object reference | Use atomic selectors or `useShallow` |

---

## 5. React Internals: Beneath the Abstraction

A view-model hook is not a special React primitive—it simply chains standard hook nodes (`useState`, `useSyncExternalStore` inside Zustand/TanStack Query, `useTransition`) onto the **Container Fiber's `memoizedState` linked list**. Because all subscriptions live on the Container Fiber, state changes re-run the view-model hook and pass updated primitive/array props down to the `ui/` child Fiber. With **React Compiler 1.0**, the compiler's HIR pass tracks which fields of `state` and `actions` actually changed, avoiding unnecessary child Fiber reconciliations when only one slice updates.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0:** Eliminates manual `useMemo` around `filterInvoices(...)` and manual `useCallback` around `actions` handlers inside `use*ViewModel`.
- **Selector Granularity:** Always subscribe to narrow slices in Zustand (`(s) => s.statusFilter`) and TanStack Query (`select`) so the view-model only re-runs when relevant data changes.

---

## 7. Accessibility (a11y) & Usability

View-models own **accessible state coordination** (without owning DOM markup):
- Expose derived `errorMessage`, `isSubmitting`, and `statusAnnouncement` strings for `ui/` live regions (`aria-live="polite"`).
- Coordinate focus targets via `useRef<HTMLInputElement>(null)` passed to `ui/` on validation failure.

---

## 8. Testing & Verification Patterns

Test view-models with `renderHook` and in-memory fakes—**zero DOM markup**, **zero network**:

```ts
import { describe, it, expect } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { useQuickPayViewModel } from './useQuickPayViewModel';
import { createInMemoryInvoiceApi } from '../api/invoiceApi';

describe('useQuickPayViewModel', () => {
  it('marks invoice as paid through ApiClient', async () => {
    const api = createInMemoryInvoiceApi([
      { id: '1', customerName: 'Acme', totalCents: 5000, status: 'pending' },
    ]);
    const initial = await api.list();
    const { result } = renderHook(() => useQuickPayViewModel(initial, api));

    await act(async () => {
      result.current.actions.markPaid('1');
    });

    expect((await api.list())[0].status).toBe('paid');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class/HOC containers (`connect()`), manual `useCallback`/`useMemo` | Replace HOCs with `use*ViewModel` hooks |
| **React 18** | `useSyncExternalStore` powers Zustand & TanStack Query | Use atomic selectors or `useShallow` |
| **React 19** | `useOptimistic`, `useActionState`, React Compiler 1.0 | Move optimistic state into `model/`, drop manual `useCallback` |

---

## 10. Security & Hardening

- **Validate Before Mutating:** Always parse user input through `domain/` Zod schemas inside `model/` actions before sending payloads to `api/`.
- **Error Sanitization:** Map raw HTTP/stack errors in `model/` to safe user-facing messages before passing `errorMessage` to `ui/`.

---

## 11. Real-World Case Study

An e-commerce checkout page originally had a 420-line `<CheckoutPage />` mixing Stripe SDK calls, shipping rules, coupon Zustand state, and Tailwind JSX. Extracting `useCheckoutViewModel(deps)` in `model/` shrank `<CheckoutPageContainer />` to 4 lines and `<CheckoutView />` to 110 lines of pure JSX. View-model `renderHook` tests ran in 18ms using an in-memory `PaymentGateway` fake.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between a custom hook and a View-Model hook?</summary>
A generic custom hook (like `useMediaQuery`) encapsulates a reusable browser or UI mechanism. A View-Model hook (`use*ViewModel`) lives in `model/` and specifically composes `domain/`, `api/`, and `state/` for a feature's UI contract (`{ state, actions }`).
</details>

<details>
<summary>2. Why keep container components to ~3 lines?</summary>
If a container contains JSX layout or conditionals, those visual branches cannot be tested without mounting providers. A 3-line container only wires `use*ViewModel` to `<FeatureView />`.
</details>

<details>
<summary>3. Should `use*ViewModel` return `{ state, actions }` or flat props?</summary>
Either works; `{ state, actions }` cleanly separates read-only data from event handlers, and the 3-line container can pass `{...state} {...actions}` or `state={state} actions={actions}` depending on the `ui/` prop contract.
</details>

<details>
<summary>4. How do you avoid prop drilling when using View-Models?</summary>
Pass `children` or named slots (`header`, `sidebar`) from the container, or split sub-widgets into their own `useSubWidgetViewModel` + thin container rather than letting leaf `ui/` components import stores.
</details>

<details>
<summary>5. Why inject `ApiClient` into `use*ViewModel` instead of importing a singleton?</summary>
Dependency injection lets `renderHook` tests pass an in-memory fake in 1 line without `vi.mock` module patching or MSW server startup.
</details>

<details>
<summary>6. Where does React Hook Form's `useForm` belong?</summary>
In `model/` inside the view-model hook. It passes plain `register(...)` props, `errors` strings, and `submit` handler down to `ui/`.
</details>

<details>
<summary>7. How does React Compiler 1.0 affect `{ state, actions }` stability?</summary>
React Compiler 1.0 memoizes the `actions` functions and `state` object automatically at build time, removing the need for defensive `useCallback` / `useMemo` boilerplate.
</details>

<details>
<summary>8. Can a View-Model hook call router hooks like `useNavigate`?</summary>
Yes—`model/` is explicitly allowed to call router hooks (`useNavigate`, `useParams`), keeping `ui/` completely decoupled from the routing library.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `useCounterViewModel` Returning `{ state, actions }`</summary>

Create `useCounterViewModel(api)` that clamps counts between `0` and `100` using `domain/clampCount` and saves via `api.saveCounter`.

```ts
import { useState } from 'react';
import { clampCount } from '../domain/counter';
import type { CounterApiClient } from '../api/counterApi';

export function useCounterViewModel(api: CounterApiClient, initial = 0) {
  const [count, setCount] = useState(initial);
  const [saving, setSaving] = useState(false);

  async function increment() {
    const next = clampCount(count + 1);
    setCount(next);
    setSaving(true);
    try {
      await api.saveCounter({ id: 'default', count: next });
    } finally {
      setSaving(false);
    }
  }

  return { state: { count, saving }, actions: { increment } };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Write a 3-Line Thin Container</summary>

Connect `useCounterViewModel` to `<CounterView />`.

```tsx
import { useCounterApi } from '../api/CounterApiContext';
import { useCounterViewModel } from './useCounterViewModel';
import { CounterView } from '../ui/CounterView';

export function CounterContainer() {
  const api = useCounterApi();
  const { state, actions } = useCounterViewModel(api);
  return <CounterView count={state.count} saving={state.saving} onIncrement={actions.increment} />;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Compose Zustand + TanStack Query in One View-Model</summary>

Combine a Zustand search query (`useSearchStore`) with `useQuery` in `useProductSearchViewModel` and expose `filteredProducts` and `setQuery`.

```ts
import { useQuery } from '@tanstack/react-query';
import { useSearchStore } from '../state/searchStore';
import { filterProducts, type ProductApiClient } from '../domain/productRules';

export function useProductSearchViewModel(api: ProductApiClient) {
  const query = useSearchStore((s) => s.query);
  const setQuery = useSearchStore((s) => s.setQuery);
  const { data = [], isPending } = useQuery({
    queryKey: ['products'],
    queryFn: () => api.list(),
  });

  return {
    state: { query, products: filterProducts(data, query), isLoading: isPending },
    actions: { setQuery },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix a Zustand v5 Infinite Loop Selector</summary>

Fix `useFilterStore((s) => ({ status: s.status, sort: s.sort }))` using `useShallow`.

```ts
import { useShallow } from 'zustand/react/shallow';
import { useFilterStore } from '../state/filterStore';

export function useFilterSelection() {
  return useFilterStore(
    useShallow((s) => ({ status: s.status, sort: s.sort })),
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Test a View-Model with `renderHook` and Fake `ApiClient`</summary>

Verify `useCounterViewModel` updates `count` and persists to an in-memory fake.

```ts
import { describe, it, expect } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { useCounterViewModel } from './useCounterViewModel';
import { createInMemoryCounterApi } from '../api/counterApi';

describe('useCounterViewModel', () => {
  it('increments and persists to fake ApiClient', async () => {
    const api = createInMemoryCounterApi(5);
    const { result } = renderHook(() => useCounterViewModel(api, 5));
    await act(async () => {
      await result.current.actions.increment();
    });
    expect(result.current.state.count).toBe(6);
    expect((await api.getCounter('default')).count).toBe(6);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Coordinate `useOptimistic` Rollback on Error</summary>

Add an `errorMessage` state to `useQuickPayViewModel` when `api.markPaid` rejects, while `useOptimistic` automatically reverts the optimistic status.

```ts
import { useOptimistic, useState, useTransition } from 'react';
import type { Invoice } from '../domain/invoiceRules';
import type { InvoiceApiClient } from '../api/invoiceApi';

export function useSafeQuickPayViewModel(invoices: Invoice[], api: InvoiceApiClient) {
  const [errorMessage, setErrorMessage] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();
  const [optimistic, markOptimistic] = useOptimistic(invoices, (list, id: string) =>
    list.map((i) => (i.id === id ? { ...i, status: 'paid' as const } : i)),
  );

  function markPaid(id: string) {
    setErrorMessage(null);
    startTransition(async () => {
      markOptimistic(id);
      try {
        await api.markPaid(id);
      } catch {
        setErrorMessage('Payment failed. Please retry.');
      }
    });
  }

  return { state: { invoices: optimistic, isPending, errorMessage }, actions: { markPaid } };
}
```
</details>

---

**Navigation:** [← Previous: UI-Only Components](./08-ui-only-components.md) | [Module Index](./README.md) | [Next: Refactoring a Fat Component Step by Step →](./10-refactoring-a-fat-component-step-by-step.md)
