# Layered Architecture & ViewModels — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, ESLint 10 (`no-restricted-imports`), `dependency-cruiser`, Vitest 5.1
- **Bundle / compiler notes**: Strict `ui/` → `shared/` separation keeps presentational components 100% pure for React Compiler 1.0 and zero-provider Vitest tests.

> Deep-dive interview guide on refactoring fat components into 6-layer feature architecture (`domain/`, `api/`, `state/`, `model/`, `ui/`, `shared/`), Dependency Inversion for `ApiClient`/`AuthStore`, ESLint 10 + `dependency-cruiser` boundary enforcement, and per-layer testing.

---

## Question 1: How do you refactor a "Fat Component" into a clean `domain/` → `api/` → `state/` → `model/` → `ui/` architecture?

### Before: The Fat Component (Anti-Pattern)
```tsx
// ❌ ui/InvoicePage.tsx — mixes fetch, Zod, Zustand, router, and JSX in one file
export function InvoicePage() {
  const { id } = useParams();
  const navigate = useNavigate();
  const currency = usePrefsStore((s) => s.currency);
  const { data, isPending } = useQuery({
    queryKey: ['invoice', id],
    queryFn: () => fetch(`/api/invoices/${id}`).then((r) => r.json()),
  });

  if (isPending) return <Spinner />;
  const total = currency === 'EUR' ? data.cents * 0.92 : data.cents;
  return (
    <div>
      <h1>Invoice #{data.number}</h1>
      <p>{(total / 100).toFixed(2)}</p>
      <button onClick={() => navigate('/invoices')}>Back</button>
    </div>
  );
}
```

**Why this fails**: Impossible to test `<InvoicePage />` without mocking `fetch`, `QueryClient`, `MemoryRouter`, and Zustand; business math (`cents * 0.92`) is trapped inside JSX.

### After: Strict 6-Layer Separation
1. **`domain/invoice.ts`** (Pure TS, zero React):
   ```ts
   export interface Invoice {
     id: string;
     number: string;
     cents: number;
   }

   export function formatInvoiceTotal(cents: number, currency: 'USD' | 'EUR'): string {
     const converted = currency === 'EUR' ? cents * 0.92 : cents;
     return new Intl.NumberFormat('en-US', { style: 'currency', currency }).format(converted / 100);
   }
   ```
2. **`api/invoiceApi.ts`** (`ApiClient` interface + `queryOptions`):
   ```ts
   import { queryOptions } from '@tanstack/react-query';
   import type { Invoice } from '../domain/invoice';

   export interface InvoiceApi {
     getById(id: string, signal?: AbortSignal): Promise<Invoice>;
   }

   export const invoiceDetailOptions = (api: InvoiceApi, id: string) =>
     queryOptions({
       queryKey: ['invoices', id] as const,
       queryFn: ({ signal }) => api.getById(id, signal),
     });
   ```
3. **`model/useInvoiceViewModel.ts`** (Composes `api/` + `state/` + `domain/` + router):
   ```ts
   import { useQuery } from '@tanstack/react-query';
   import { useNavigate, useParams } from 'react-router';
   import type { InvoiceApi } from '../api/invoiceApi';
   import { invoiceDetailOptions } from '../api/invoiceApi';
   import { formatInvoiceTotal } from '../domain/invoice';
   import { usePrefsStore } from '../state/prefsStore';

   export function useInvoiceViewModel(api: InvoiceApi) {
     const { id = '' } = useParams();
     const navigate = useNavigate();
     const currency = usePrefsStore((s) => s.currency);
     const query = useQuery(invoiceDetailOptions(api, id));

     return {
       isLoading: query.isPending,
       invoiceNumber: query.data?.number ?? '',
       formattedTotal: query.data ? formatInvoiceTotal(query.data.cents, currency) : '',
       onBack: () => navigate('/invoices'),
     };
   }
   ```
4. **`ui/InvoiceView.tsx`** (Pure UI — props in, events out):
   ```tsx
   export interface InvoiceViewProps {
     isLoading: boolean;
     invoiceNumber: string;
     formattedTotal: string;
     onBack: () => void;
   }

   export function InvoiceView({
     isLoading,
     invoiceNumber,
     formattedTotal,
     onBack,
   }: InvoiceViewProps) {
     if (isLoading) return <p role="status">Loading invoice...</p>;
     return (
       <section>
         <h1>Invoice #{invoiceNumber}</h1>
         <p>{formattedTotal}</p>
         <button type="button" onClick={onBack}>
           Back
         </button>
       </section>
     );
   }
   ```
5. **`model/InvoiceContainer.tsx`** (3-line thin container):
   ```tsx
   export function InvoiceContainer({ api }: { api: InvoiceApi }) {
     const vm = useInvoiceViewModel(api);
     return <InvoiceView {...vm} />;
   }
   ```

---

## Question 2: How does Dependency Inversion work for `ApiClient`, `AuthStore`, `Clock`, and `Notifier`?

### Interfaces as Architectural Ports
Every replaceable external dependency is defined as a TypeScript interface and injected via parameter or Context—never imported as a concrete singleton inside `ui/` or `model/`:
- **`ApiClient`**: Swap real `fetch` adapter in production with an in-memory fake in Vitest.
- **`Clock`** (`{ now(): number }`): Makes relative-time formatting and token-expiry tests 100% deterministic without `vi.useFakeTimers()`.
- **`Notifier`** (`{ success(msg: string): void; error(msg: string): void }`): Hides `sonner` behind an interface so `model/` never couples to a toast library.

---

## Question 3: How do ESLint 10 and `dependency-cruiser` prevent layer violations automatically?

### Dual Enforcement Gate in CI
1. **ESLint 10 (`eslint.config.js`)**: Blocks `**/ui/**` from importing `@tanstack/react-query`, `zustand`, `react-hook-form`, `react-router`, or `../api/*`, `../state/*`, `../model/*`, `../domain/*`.
2. **`dependency-cruiser` (`.dependency-cruiser.cjs`)**:
   ```js
   module.exports = {
     forbidden: [
       {
         name: 'ui-must-be-pure',
         from: { path: '/ui/' },
         to: { path: '/(api|state|model|domain)/' },
       },
       {
         name: 'domain-must-be-framework-free',
         from: { path: '/domain/' },
         to: { path: 'node_modules/(react|react-dom)' },
       },
     ],
   };
   ```
3. **Negative Verification**: Keep a documented negative test (or PR check) verifying that an intentional `import { useQuery } from '@tanstack/react-query'` inside `ui/` fails lint immediately.

---

## Question 4: How do you test each layer independently without over-mocking?

| Layer | Test File Example | What You Pass |
| :--- | :--- | :--- |
| **`domain/`** | `invoice.test.ts` | Plain numbers/objects (`expect(formatInvoiceTotal(1000, 'USD')).toBe('$10.00')`) |
| **`model/`** | `useInvoiceViewModel.test.ts` | `renderHook(() => useInvoiceViewModel(fakeApi))` with `QueryClientProvider` + `MemoryRouter` |
| **`ui/`** | `InvoiceView.test.tsx` | **Plain props only** (`<InvoiceView isLoading={false} invoiceNumber="104" formattedTotal="$10.00" onBack={vi.fn()} />`) |

---

## Question 5: What are the pragmatic escape hatches in this architecture?

1. **RHF `register` spreading**: `model/` calls `useForm()`, registers fields, and passes `{ name, onChange, onBlur, ref }` as plain input props to `ui/`. `ui/` never imports `react-hook-form`.
2. **Custom Design-System `Controller`**: `useController` lives in a `model/` field-adapter hook that passes `{ value, onChange, error }` to the pure `ui/` `<Select>`.
3. **Deep List Item Perf**: Only if React Profiler proves a deep list item needs its own store subscription to avoid parent re-renders may a small container wrap that item—documented with profiler evidence.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Doesn't creating `domain/`, `api/`, `model/`, `ui/` files add boilerplate for a tiny 20-line component?</summary>

Yes—for a trivial static badge or layout spacer, a single `ui/` file is enough. Apply the full 6-layer split per **feature** (not per atom), so 5–10 `ui/` components share one cohesive `domain/` + `api/` + `model/`.

</details>

<details>
<summary>Trap 2: Why shouldn't `ui/` components accept a `useQuery` result object (`query: UseQueryResult`) as a prop?</summary>

Passing `UseQueryResult` leaks TanStack Query's types and status flags (`isPlaceholderData`, `fetchStatus`) into `ui/`. Map them in `model/` to semantic UI props (`isLoading`, `isRefreshing`, `errorMessage`).

</details>

---

**Navigation:** [← Previous: Browser APIs & Motion Q&A](./14-browser-apis-and-motion-qa.md) | [Module Index](./README.md) | [Next: Module Index →](./README.md)
