# Prefetching and Route Loaders (`ensureQueryData`, `prefetchQuery`)

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108, TanStack Router v1.171 / React Router v8.5)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Route loaders and `queryOptions` factories live in `api/` / `model/` (or `app/routes/`), keeping `ui/` components 100% decoupled from routers and `QueryClient`.

---

## 1. Concept Overview

Fetching data inside a component's `useQuery` hook only starts *after* the route code-splits, renders, and mounts—creating a **render-then-fetch waterfall**. **Prefetching** moves data fetching earlier in the lifecycle:
1. **Route-loader prefetching (`ensureQueryData`)**: Starts fetching as soon as navigation begins (in parallel with lazy route JS chunks).
2. **Intent-based prefetching (`prefetchQuery`)**: Starts fetching on hover/focus (`onMouseEnter` / `onFocus`) so data is already in cache before the click lands.

```text
Render-then-Fetch (Slow):
Navigate ─▶ Load JS ─▶ Mount ─▶ useQuery ─▶ Network ─▶ Paint Data

Loader Prefetch (Fast):
Navigate ─┬─▶ Load JS ──────────▶ Mount ─▶ Read Cache ─▶ Paint Data
          └─▶ ensureQueryData ──▶ Network ┘
```

In a layered architecture:
- **`api/`** exports `queryOptions` factories (`invoiceDetailOptions(api, id)`).
- **`model/`** (and route loaders) calls `queryClient.ensureQueryData(...)` or `queryClient.prefetchQuery(...)` and passes `onPrefetchInvoice(id)` callbacks to `ui/`.
- **`ui/`** calls `onPrefetchInvoice?.(invoice.id)` on `onMouseEnter` / `onFocus`—zero router or `QueryClient` imports.

### When to Use
- **`ensureQueryData`**: In router loaders (TanStack Router v1.171 / React Router v8.5) where you need the data resolved (or thrown to the route `errorElement`) before rendering, especially with `useSuspenseQuery`.
- **`prefetchQuery`**: On hover/focus intent, or for background warming of the next page in pagination.

### When NOT to Use
- Do **not** prefetch heavy endpoints on every mouseover across a 100-row table without `staleTime > 0`—otherwise every hover fires redundant network requests.

---

## 2. Key Mechanics & Architecture

1. **`prefetchQuery` vs `ensureQueryData`**:
   - **`queryClient.prefetchQuery(options)`**: Returns `Promise<void>`. Never throws (errors are swallowed silently so a failed hover prefetch does not crash the UI). Respects `staleTime`—if fresh data is already cached, it is a no-op.
   - **`queryClient.ensureQueryData(options)`**: Returns `Promise<TData>`. If cached data exists and is fresh (within `staleTime`—or even stale unless `revalidateIfStale: true` is passed), it resolves immediately from cache; otherwise it fetches and **throws** on error so router error boundaries can catch it.
2. **`prefetchInfiniteQuery`**:
   - Warms the first N pages (`pages: 1` or `pages: 3` with `getNextPageParam`) of an infinite feed before the user opens the feed route.
3. **Router Integration (`model/` / `app/`)**:
   - **TanStack Router**: `loader: ({ context: { queryClient }, params }) => queryClient.ensureQueryData(invoiceDetailOptions(api, params.id))`.
   - **React Router v8**: `loader: ({ params }) => queryClient.ensureQueryData(invoiceDetailOptions(api, params.id!))`.
   - **Critical rule**: Keep `staleTime > 0` (e.g., `30_000`) on `queryOptions` so `useSuspenseQuery` / `useQuery` in the mounted component does **not** immediately re-fetch data the loader just fetched.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `ensureQueryData` / `prefetchQuery` run outside React render (in router loaders or DOM event handlers). |
| **Batching Semantics** | If a user clicks before hover `prefetchQuery` finishes, `useQuery` attaches to the exact same in-flight Promise (deduplication by `queryKey`). |
| **StrictMode Behavior** | Loaders execute outside component render; StrictMode double-renders read the already-populated cache entry. |
| **React Compiler Impact** | `onPrefetchInvoice` handlers in `model/` are auto-memoized by React Compiler 1.0 when passed to `ui/` rows. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/invoice.ts`
```ts
export interface Invoice {
  id: string;
  customer: string;
  amountCents: number;
  status: 'paid' | 'open';
}
```

### Layer 2: `api/invoiceApi.ts` (`queryOptions` Shared by Loader & Hook)
```ts
import { queryOptions } from '@tanstack/react-query';
import type { Invoice } from '../domain/invoice';

export interface InvoiceApiClient {
  listInvoices(signal?: AbortSignal): Promise<Invoice[]>;
  getInvoice(id: string, signal?: AbortSignal): Promise<Invoice>;
}

export const invoiceKeys = {
  all: ['invoices'] as const,
  detail: (id: string) => ['invoices', 'detail', id] as const,
};

export const invoiceListOptions = (api: InvoiceApiClient) =>
  queryOptions({
    queryKey: invoiceKeys.all,
    queryFn: ({ signal }) => api.listInvoices(signal),
    staleTime: 30_000,
  });

export const invoiceDetailOptions = (api: InvoiceApiClient, id: string) =>
  queryOptions({
    queryKey: invoiceKeys.detail(id),
    queryFn: ({ signal }) => api.getInvoice(id, signal),
    staleTime: 30_000, // Prevents immediate refetch right after loader/hover
  });
```

### Layer 3: `model/invoiceLoader.ts` & `model/useInvoiceListViewModel.ts`
```tsx
import type { QueryClient } from '@tanstack/react-query';
import { useQuery, useQueryClient, useSuspenseQuery } from '@tanstack/react-query';
import {
  invoiceDetailOptions,
  invoiceListOptions,
  type InvoiceApiClient,
} from '../api/invoiceApi';

// Route loader helper (Framework-agnostic: works with TanStack Router or React Router v8)
export function loadInvoiceDetail(queryClient: QueryClient, api: InvoiceApiClient, id: string) {
  return queryClient.ensureQueryData({
    ...invoiceDetailOptions(api, id),
    revalidateIfStale: true,
  });
}

// View-model for list with intent-based hover/focus prefetching
export function useInvoiceListViewModel(api: InvoiceApiClient) {
  const queryClient = useQueryClient();
  const listQuery = useQuery(invoiceListOptions(api));

  const onPrefetchInvoice = (id: string) => {
    void queryClient.prefetchQuery(invoiceDetailOptions(api, id));
  };

  return {
    invoices: listQuery.data ?? [],
    isLoading: listQuery.isPending,
    onPrefetchInvoice,
  };
}

// View-model for detail page (reads loader-primed cache immediately)
export function useInvoiceDetailViewModel(api: InvoiceApiClient, id: string) {
  const { data } = useSuspenseQuery(invoiceDetailOptions(api, id));
  return { invoice: data };
}
```

### Layer 4: `ui/InvoiceListView.tsx` (Pure Presentational Component)
```tsx
import type { Invoice } from '../domain/invoice';

export interface InvoiceListViewProps {
  invoices: Invoice[];
  isLoading: boolean;
  onPrefetchInvoice: (id: string) => void;
  onOpenInvoice: (id: string) => void;
}

export function InvoiceListView({
  invoices,
  isLoading,
  onPrefetchInvoice,
  onOpenInvoice,
}: InvoiceListViewProps) {
  if (isLoading) return <p role="status">Loading invoices...</p>;

  return (
    <ul>
      {invoices.map((inv) => (
        <li key={inv.id}>
          <button
            type="button"
            onMouseEnter={() => onPrefetchInvoice(inv.id)}
            onFocus={() => onPrefetchInvoice(inv.id)}
            onClick={() => onOpenInvoice(inv.id)}
          >
            {inv.customer} — ${(inv.amountCents / 100).toFixed(2)}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Failure Mode & Fix: `staleTime: 0` Causing Double Fetch After Loader
```ts
// ❌ BAD: staleTime defaults to 0.
// Loader calls ensureQueryData -> data is immediately stale -> component mounts -> fetches AGAIN!
export const badOptions = (api: InvoiceApiClient, id: string) =>
  queryOptions({
    queryKey: ['invoices', id],
    queryFn: () => api.getInvoice(id),
  });

// ✅ GOOD: Set staleTime >= 30s so mounted useSuspenseQuery reuses loader data without refetching
export const goodOptions = (api: InvoiceApiClient, id: string) =>
  queryOptions({
    queryKey: ['invoices', id],
    queryFn: () => api.getInvoice(id),
    staleTime: 30_000,
  });
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Leaving `staleTime: 0` on prefetched `queryOptions` | Data fetched in the loader or on hover is immediately stale when the component mounts, causing a duplicate HTTP request. | Set `staleTime: 30_000` (or appropriate TTL) on prefetched `queryOptions`. |
| Using `prefetchQuery` in a blocking route loader | `prefetchQuery` swallows errors and returns `void`, hiding failures from the router's `errorElement`. | Use `ensureQueryData` in loaders so errors propagate to route error boundaries. |
| Using `ensureQueryData` on hover without `catch` | Unhandled promise rejection if the network fails during a hover event. | Use `prefetchQuery` for speculative hover/focus warming. |
| Calling `queryClient.prefetchQuery` directly inside `ui/` | Couples presentational rows to `QueryClient` and `api/` query keys. | Pass `onPrefetchInvoice(id)` from `model/` to `ui/`. |
| Forgetting `revalidateIfStale: true` on `ensureQueryData` when freshness matters | `ensureQueryData` returns stale cached data immediately without background revalidation by default. | Pass `revalidateIfStale: true` in loaders if stale cache should trigger a background refresh. |
| Duplicating `queryKey` and `queryFn` in loader and hook | Drift between loader key and component key causes cache misses. | Share a single `queryOptions()` factory from `api/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **`prefetchQuery` / `ensureQueryData`**: Both call `QueryClient.fetchQuery` internally (with `prefetchQuery` catching and discarding errors).
2. **In-flight deduplication**: `QueryCache.build` locates or creates a single `Query` instance per `queryKey`. If a fetch is already in flight (`query.state.fetchStatus === 'fetching'`), `ensureQueryData` and `useSuspenseQuery` attach to the exact same `Promise` rather than issuing a second request.
3. **Garbage collection (`gcTime`)**: Prefetched queries with no active component observer start their `gcTime` countdown (default 5 minutes) immediately upon settling. If the user never clicks the hovered link, the entry is garbage collected cleanly.

---

## 6. Performance, Bundling & React Compiler

- **Speculative prefetch throttling**: For dense lists, trigger `onPrefetchInvoice` on `onFocus` + debounced `onMouseEnter` (e.g., 80 ms hover intent) so sweeping the cursor down a 50-row table does not fire 50 requests.
- **Parallel chunk + data loading**: Router loaders run `ensureQueryData` concurrently with `React.lazy` / dynamic `import()` route chunks, eliminating sequential waterfalls.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard parity**: Always pair `onMouseEnter` with `onFocus` on interactive links/buttons so keyboard-only users get the same instant navigation experience as mouse users.
- **Reduced data / Save-Data respect**: In `model/`, optionally check `navigator.connection?.saveData` and skip speculative hover `prefetchQuery` calls for users on metered connections.

---

## 8. Testing & Verification Patterns

### 1. `model/` Loader + ViewModel Test
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import type { InvoiceApiClient } from '../api/invoiceApi';
import { loadInvoiceDetail, useInvoiceListViewModel } from './invoiceModel';

describe('Invoice prefetching & loader', () => {
  it('ensureQueryData caches invoice and prevents duplicate fetch', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const api: InvoiceApiClient = {
      listInvoices: vi.fn().mockResolvedValue([]),
      getInvoice: vi.fn().mockResolvedValue({ id: 'inv-1', customer: 'Acme', amountCents: 5000, status: 'paid' }),
    };

    const first = await loadInvoiceDetail(qc, api, 'inv-1');
    const second = await loadInvoiceDetail(qc, api, 'inv-1');

    expect(first.customer).toBe('Acme');
    expect(second).toEqual(first);
    expect(api.getInvoice).toHaveBeenCalledTimes(1);
  });

  it('prefetchQuery warms cache on hover without throwing on error', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const api: InvoiceApiClient = {
      listInvoices: vi.fn().mockResolvedValue([]),
      getInvoice: vi.fn().mockRejectedValue(new Error('Network down')),
    };
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useInvoiceListViewModel(api), { wrapper });

    await act(async () => {
      result.current.onPrefetchInvoice('inv-404');
    });

    await waitFor(() => expect(api.getInvoice).toHaveBeenCalledTimes(1));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v4** | `queryClient.prefetchQuery(['key'], fn)` positional args; `ensureQueryData` added late in v4.28. | Migrate to v5 single-object `queryOptions` shared between loader and hook. |
| **Query v5.0** | `ensureQueryData` + `revalidateIfStale` stabilized; `prefetchInfiniteQuery` supports `pages` count. | Use `queryOptions()` in `api/` as the single source of truth. |
| **React 19.3 + Router v1.171 / v8.5** | Native `preload`/`preinit` for assets alongside `ensureQueryData` in route loaders. | Keep loaders in `app/`/`model/` and pass `onPrefetch` callbacks to `ui/`. |

---

## 10. Security & Hardening

- **Do not prefetch authenticated admin routes for unauthenticated users**: Gate speculative hover prefetching behind session/permission checks in `model/`.
- **Respect `Cache-Control` / sensitive data**: Avoid long `staleTime` or `gcTime` on sensitive financial/PII endpoints if the device may be shared.

---

## 11. Real-World Case Study

**Scenario**: A B2B CRM had a 650 ms blank spinner every time a sales rep clicked a customer row to open `/customers/:id`.
- **Before**: `/customers/:id` was lazy-loaded; `useQuery` ran only after the JS chunk parsed.
- **After**: `api/customerApi.ts` exported `customerDetailOptions(api, id)` with `staleTime: 60_000`. `ui/CustomerRow.tsx` fired `onPrefetch(customer.id)` on `onMouseEnter`/`onFocus`, and the router loader called `queryClient.ensureQueryData`. Perceived navigation time dropped to < 30 ms (instant transition).

---

## 12. Interview Q&A

<details>
<summary>1. What is the key difference between `prefetchQuery` and `ensureQueryData`?</summary>

`prefetchQuery` returns `Promise<void>` and swallows errors, making it safe for speculative hover/focus warming. `ensureQueryData` returns `Promise<TData>` and throws on error, making it ideal for route loaders that need resolved data or error propagation.
</details>

<details>
<summary>2. Why is `staleTime` critical when using route loaders with TanStack Query?</summary>

With the default `staleTime: 0`, data fetched by `ensureQueryData` in the loader is immediately considered stale when the component mounts, triggering a duplicate background refetch. Setting `staleTime` (e.g., 30 seconds) avoids the double fetch.
</details>

<details>
<summary>3. What happens if a user clicks a link while `prefetchQuery` is still in flight?</summary>

Because both `prefetchQuery` and `useQuery` share the same `queryKey` via `queryOptions`, TanStack Query deduplicates the request and attaches the component's observer to the already-in-flight Promise.
</details>

<details>
<summary>4. How does `revalidateIfStale: true` change `ensureQueryData`?</summary>

By default, `ensureQueryData` returns cached data immediately even if it is stale, without triggering a refetch. Passing `revalidateIfStale: true` still resolves immediately with the cached data while kicking off a background refetch.
</details>

<details>
<summary>5. How do you prefetch an infinite list?</summary>

Use `queryClient.prefetchInfiniteQuery({ ...infiniteOptions, pages: 2 })` to warm the initial page(s) in cache before the user navigates to the feed.
</details>

<details>
<summary>6. How do you keep `ui/` components free of `QueryClient` when implementing hover prefetching?</summary>

Define `onPrefetchItem: (id: string) => void` in the `ui/` component's props interface, and implement it in `model/` using `queryClient.prefetchQuery(...)`.
</details>

<details>
<summary>7. Why should hover prefetching also wire `onFocus`?</summary>

Keyboard-only and screen-reader users navigate via `Tab` (`onFocus`) rather than mouse hover (`onMouseEnter`). Wiring both ensures equal performance and accessibility.
</details>

<details>
<summary>8. How does `ensureQueryData` interact with `useSuspenseQuery`?</summary>

When a route loader awaits `queryClient.ensureQueryData(opts)`, the cache is already populated before the component renders, so `useSuspenseQuery(opts)` reads the cached `data` synchronously without suspending or flashing a fallback.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Share `queryOptions` Between Loader and Hook</summary>

Create a shared `queryOptions` factory and use it in both `ensureQueryData` and `useSuspenseQuery`.

```ts
import { queryOptions, type QueryClient } from '@tanstack/react-query';

export const userOptions = (id: string, fetcher: (id: string) => Promise<{ name: string }>) =>
  queryOptions({
    queryKey: ['user', id] as const,
    queryFn: () => fetcher(id),
    staleTime: 60_000,
  });

export const preloadUser = (qc: QueryClient, id: string, fetcher: (id: string) => Promise<{ name: string }>) =>
  qc.ensureQueryData(userOptions(id, fetcher));
```
</details>

<details>
<summary>Exercise 2 (Easy): Hover + Focus Prop in Pure `ui/`</summary>

Write a pure `UserLink` component that invokes `onPrefetch` on both mouse enter and focus without importing TanStack Query.

```tsx
export function UserLink({
  id,
  label,
  onPrefetch,
  onSelect,
}: {
  id: string;
  label: string;
  onPrefetch: (id: string) => void;
  onSelect: (id: string) => void;
}) {
  return (
    <button
      type="button"
      onMouseEnter={() => onPrefetch(id)}
      onFocus={() => onPrefetch(id)}
      onClick={() => onSelect(id)}
    >
      {label}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Debounced Hover Intent Prefetch in `model/`</summary>

Delay `prefetchQuery` by 80 ms on hover and cancel if the pointer leaves early.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function createHoverPrefetcher(qc: QueryClient, getOptions: (id: string) => { queryKey: readonly unknown[]; queryFn: () => Promise<unknown> }) {
  let timer: ReturnType<typeof setTimeout> | null = null;
  return {
    start: (id: string) => {
      if (timer) clearTimeout(timer);
      timer = setTimeout(() => void qc.prefetchQuery(getOptions(id)), 80);
    },
    cancel: () => {
      if (timer) clearTimeout(timer);
      timer = null;
    },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Prefetching Next Page in Pagination</summary>

When `page` renders, prefetch `page + 1` in `useEffect` inside `model/`.

```tsx
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { useEffect } from 'react';

export function usePaginatedWithPrefetch(page: number, fetchPage: (p: number) => Promise<string[]>) {
  const qc = useQueryClient();
  const query = useQuery({ queryKey: ['items', page], queryFn: () => fetchPage(page), staleTime: 30_000 });

  useEffect(() => {
    void qc.prefetchQuery({ queryKey: ['items', page + 1], queryFn: () => fetchPage(page + 1), staleTime: 30_000 });
  }, [qc, page, fetchPage]);

  return query;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Parallel Route Loader for Two Independent Resources</summary>

Prefetch `invoice` and `payments` in parallel inside a single route loader using `Promise.all`.

```ts
import type { QueryClient } from '@tanstack/react-query';

export async function loadInvoicePage(
  qc: QueryClient,
  id: string,
  getInvoice: (id: string) => Promise<unknown>,
  getPayments: (id: string) => Promise<unknown>,
) {
  await Promise.all([
    qc.ensureQueryData({ queryKey: ['invoice', id], queryFn: () => getInvoice(id), staleTime: 30_000 }),
    qc.ensureQueryData({ queryKey: ['payments', id], queryFn: () => getPayments(id), staleTime: 30_000 }),
  ]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Verify Zero-Refetch After Loader in Vitest</summary>

Test that calling `ensureQueryData` followed by `useQuery` with `staleTime: 30_000` only invokes `fetcher` once.

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it, vi } from 'vitest';

it('reuses loader cache without double-fetching', async () => {
  const qc = new QueryClient();
  const fetcher = vi.fn().mockResolvedValue({ ok: true });
  const opts = { queryKey: ['health'] as const, queryFn: fetcher, staleTime: 30_000 };

  await qc.ensureQueryData(opts);
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
  const { result } = renderHook(() => useQuery(opts), { wrapper });

  await waitFor(() => expect(result.current.data).toEqual({ ok: true }));
  expect(fetcher).toHaveBeenCalledTimes(1);
});
```
</details>

---

**Navigation:** [← Previous: Invalidation vs setQueryData vs Refetch](./15-invalidation-vs-setquerydata-vs-refetch.md) | [Module Index](./README.md) | [Next: Errors and Retries →](./17-errors-and-retries.md)
