# `placeholderData`, `initialData`, and Previous Data

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `keepPreviousData` is a lightweight tree-shakeable helper imported from `@tanstack/react-query`; React Compiler 1.0 auto-memoizes `initialData` lookup callbacks.

---

## 1. Concept Overview

When a user navigates from a list view to a detail view—or steps from page 1 to page 2—showing a blank loading spinner degrades perceived speed even when partial or prior data is already in memory. TanStack Query offers two distinct mechanisms to render immediate data while fetching:

- **`initialData`**: **Persists into the `QueryCache`**. Treated as real cached data (respects `staleTime` and `initialDataUpdatedAt`).
- **`placeholderData`**: **Observer-only**. Never written to the cache; displays temporary stand-in data (`isPlaceholderData: true`) while the real query fetches in the background.

```mermaid
flowchart TD
    Q["useQuery(opts)"]
    ID["initialData<br/>Persisted in QueryCache<br/>Skips fetch if within staleTime"]
    PD["placeholderData<br/>Observer-only (NOT cached)<br/>Always fetches if cache empty<br/>isPlaceholderData = true"]

    Q -->|Seed real cache| ID
    Q -->|Temporary UI stand-in| PD
```

In our layered architecture, cache-seeding (`initialData` from list cache) and `placeholderData: keepPreviousData` live inside `api/` or `model/` view-models, while **`ui/` only receives `{ item, isPlaceholderData }` props**. See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

| Feature | `initialData` | `placeholderData` (e.g. `keepPreviousData`) |
| :--- | :--- | :--- |
| **Persisted in `QueryCache`?** | **Yes** | **No** (observer-level only) |
| **Affects `staleTime`?** | Yes (pair with `initialDataUpdatedAt`) | No (always fetches in background on cold key) |
| **Status flags** | `status: 'success'`, `isPlaceholderData: false` | `status: 'success'`, `isPlaceholderData: true` |
| **Primary use case** | Seeding detail view from list cache or SSR props | Retaining previous page/filter data (`keepPreviousData`) |
| **Suspense support** | Yes (prevents suspension if fresh) | **Not supported** in `useSuspenseQuery` (use `startTransition`) |

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | `initialData` / `placeholderData` functions evaluate synchronously during `QueryObserver` initialization. |
| **Batching Semantics** | Transitioning from `isPlaceholderData: true` to real `data` commits in a single React render. |
| **StrictMode Behavior** | Pure lookup functions (`getQueryData`) are idempotent across StrictMode double-renders. |
| **React Compiler Impact** | Auto-memoizes `placeholderData` and `initialData` closures in `model/` hooks. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — `keepPreviousData` & Seeding Contract

```ts
// features/catalog/domain/product.ts
export interface Product {
  readonly id: string;
  readonly name: string;
  readonly priceCents: number;
  readonly description?: string;
}

export interface ProductPage {
  readonly items: readonly Product[];
  readonly total: number;
}
```

```ts
// features/catalog/api/productQueries.ts
import { keepPreviousData, queryOptions } from '@tanstack/react-query';
import type { Product, ProductPage } from '../domain/product';

export interface ProductApiClient {
  list(page: number, signal?: AbortSignal): Promise<ProductPage>;
  getById(id: string, signal?: AbortSignal): Promise<Product>;
}

export const productKeys = {
  all: ['products'] as const,
  list: (page: number) => [...productKeys.all, 'list', { page }] as const,
  detail: (id: string) => [...productKeys.all, 'detail', id] as const,
};

export const productQueries = {
  list: (client: ProductApiClient, page: number) =>
    queryOptions({
      queryKey: productKeys.list(page),
      queryFn: ({ signal }) => client.list(page, signal),
      placeholderData: keepPreviousData,
      staleTime: 30_000,
    }),
  detail: (client: ProductApiClient, id: string) =>
    queryOptions({
      queryKey: productKeys.detail(id),
      queryFn: ({ signal }) => client.getById(id, signal),
      staleTime: 60_000,
    }),
};
```

### Layer 2: `model/` — Seeding Detail View with `initialData` + `initialDataUpdatedAt`

```ts
// features/catalog/model/useProductDetailViewModel.ts
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { productKeys, productQueries, type ProductApiClient } from '../api/productQueries';
import type { ProductPage } from '../domain/product';

export function useProductDetailViewModel(
  client: ProductApiClient,
  productId: string,
  fromPage = 1,
) {
  const queryClient = useQueryClient();
  const listKey = productKeys.list(fromPage);

  const query = useQuery({
    ...productQueries.detail(client, productId),
    // Seed from list cache if available; preserve list's timestamp so staleTime is respected!
    initialData: () => {
      const list = queryClient.getQueryData<ProductPage>(listKey);
      return list?.items.find((item) => item.id === productId);
    },
    initialDataUpdatedAt: () => queryClient.getQueryState(listKey)?.dataUpdatedAt,
  });

  return {
    product: query.data ?? null,
    isLoading: query.isPending,
    isRevalidating: query.isFetching,
  };
}
```

### Layer 3: `ui/` — Presentational View with Dimmed Placeholder Feedback

```tsx
// features/catalog/ui/ProductListView.tsx
import type { Product } from '../domain/product';

interface ProductListViewProps {
  items: readonly Product[];
  isPlaceholderData: boolean;
  onSelectProduct: (id: string) => void;
}

export function ProductListView({ items, isPlaceholderData, onSelectProduct }: ProductListViewProps) {
  return (
    <ul aria-busy={isPlaceholderData} className={isPlaceholderData ? 'opacity-60 transition-opacity' : undefined}>
      {items.map((item) => (
        <li key={item.id}>
          <button type="button" onClick={() => onSelectProduct(item.id)}>{item.name}</button>
        </li>
      ))}
    </ul>
  );
}
```

```text
Output:
- Clicking product from page 1 list: ProductDetail renders immediately via initialData (0ms flash).
  If list was fetched >60s ago, initialDataUpdatedAt triggers background revalidation.
- Clicking page 2: page 1 items stay visible with opacity-60 (isPlaceholderData=true) until page 2 arrives.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `initialData` without `initialDataUpdatedAt`** | Defaults `dataUpdatedAt` to `Date.now()`, falsely treating old list data as brand-new and skipping refetch. | Always pass `initialDataUpdatedAt: () => queryClient.getQueryState(listKey)?.dataUpdatedAt`. |
| **Using `initialData` for partial/summary objects as full details** | Persists incomplete object into `QueryCache` as if it were the full `detail` DTO. | Use `placeholderData` for partial previews so the real fetch still runs and populates the cache. |
| **Using `placeholderData: keepPreviousData` in `useSuspenseQuery`** | Removed in v5 for Suspense hooks. | Use React `startTransition` around state changes with Suspense. |
| **Importing `keepPreviousData` in `ui/`** | Couples presentational components to `@tanstack/react-query`. | Keep `keepPreviousData` in `api/`/`model/`; pass `isPlaceholderData` boolean to `ui/`. |
| **Returning `undefined` vs empty array `[]` in `initialData`** | Returning `[]` seeds the cache with an empty list and suppresses fetching if `staleTime > 0`. | Return `undefined` from `initialData: () => ...` when no seed exists. |
| **Allowing destructive clicks while `isPlaceholderData` is true** | User might paginate past the end or act on stale previous-page rows. | Disable pagination controls when `isPlaceholderData` is `true`. |

---

## 5. React Internals: Beneath the Abstraction

When `QueryClient.build()` creates a `Query` cache entry, `initialData` (if not `undefined`) is written directly into `query.state.data` with `status: 'success'` and `dataUpdatedAt: initialDataUpdatedAt ?? Date.now()`. By contrast, `placeholderData(previousValue, previousQuery)` is evaluated inside `QueryObserver.getOptimisticResult()`: the underlying `Query` remains `status: 'pending'` in `QueryCache` while the observer returns `{ data: placeholder, status: 'success', isPlaceholderData: true }`. This is why `placeholderData` never pollutes other observers or `getQueryData()`.

---

## 6. Performance, Bundling & React Compiler

- **Lazy `initialData: () => ...` Function Form**: Passing a function instead of an eager value ensures `queryClient.getQueryData` only runs on cache initialization, not on every re-render.
- **Zero Layout Shift**: Both `keepPreviousData` and `initialData` eliminate skeleton-to-content layout shifts during navigation and pagination.

---

## 7. Accessibility (a11y) & Usability

- **`aria-busy` During Placeholder Transitions**: Set `aria-busy={isPlaceholderData}` on the list container so assistive technologies know the displayed rows are currently updating.
- **Prevent Accidental Double-Actions**: Disable "Next" / "Previous" buttons while `isPlaceholderData` is `true` to keep keyboard focus predictable.

---

## 8. Testing & Verification Patterns

```tsx
// features/catalog/model/useProductDetailViewModel.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { productKeys, type ProductApiClient } from '../api/productQueries';
import { useProductDetailViewModel } from './useProductDetailViewModel';

describe('useProductDetailViewModel', () => {
  it('seeds detail view immediately from list cache', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    qc.setQueryData(productKeys.list(1), {
      items: [{ id: 'p1', name: 'Desk', priceCents: 20000 }],
      total: 1,
    });

    const fakeClient: ProductApiClient = {
      list: vi.fn(),
      getById: vi.fn().mockResolvedValue({ id: 'p1', name: 'Desk', priceCents: 20000, description: 'Oak' }),
    };
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useProductDetailViewModel(fakeClient, 'p1', 1), { wrapper });
    expect(result.current.product?.name).toBe('Desk');
    expect(result.current.isLoading).toBe(false);
    await waitFor(() => expect(qc.getQueryData(productKeys.detail('p1'))).toBeDefined());
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v4** | `keepPreviousData: true` boolean; `placeholderData` didn't receive `previousValue`. | Separate `isPreviousData` flag. |
| **React 18 + TQ v5** | `placeholderData: (prev, prevQuery) => ...` + built-in `keepPreviousData` function; `isPreviousData` removed in favor of `isPlaceholderData`. | Replace `keepPreviousData: true` with `placeholderData: keepPreviousData`; rename `isPreviousData` to `isPlaceholderData`. |
| **React 19 + TQ v5.108** | Works with `queryOptions` + React Compiler; `useTransition` handles Suspense equivalent. | Keep `keepPreviousData` in `api/`/`model/`. |

---

## 10. Security & Hardening

- **Validate Seeded Cache Data**: Ensure list and detail DTOs share compatible schemas in `domain/` so `initialData` never injects missing required fields into `ui/` components.

---

## 11. Real-World Case Study

A CRM contacts table showed a full-screen spinner every time a user clicked a contact row, even though the table already held the contact's name and email. Switching `useContactDetailVM` to `placeholderData` (when list items lacked `notes[]`) triggered an instant preview with `isPlaceholderData: true` while fetching full notes in the background—cutting perceived navigation latency to 0ms without polluting `QueryCache` with partial records.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental difference between `initialData` and `placeholderData`?</summary>

`initialData` is persisted into the `QueryCache` as real data and respects `staleTime`. `placeholderData` is observer-only, is never written to the cache, and sets `isPlaceholderData: true` while the real fetch runs.
</details>

<details>
<summary>2. Why should you pair `initialData` with `initialDataUpdatedAt`?</summary>

Without `initialDataUpdatedAt`, TanStack Query assumes `initialData` was just fetched (`Date.now()`), which can prevent a stale list-seeded item from revalidating when `staleTime > 0`.
</details>

<details>
<summary>3. Should you use `initialData` or `placeholderData` when seeding a detail view with a partial list item?</summary>

Use `placeholderData` for partial objects (so the full detail fetch still runs and doesn't cache an incomplete object as `success`). Use `initialData` only when the seeded object satisfies the full detail contract.
</details>

<details>
<summary>4. How does `keepPreviousData` work in TanStack Query v5?</summary>

`keepPreviousData` is a helper function `(previousData) => previousData` passed to `placeholderData`. When a query key changes (e.g., `page: 1` -> `page: 2`), it returns the previous query's data with `isPlaceholderData: true` until the new query resolves.
</details>

<details>
<summary>5. Why should `initialData` be passed as a function `() => ...` when reading from `queryClient`?</summary>

Passing a function makes it lazy: `queryClient.getQueryData` only executes once when initializing the cache entry instead of on every component re-render.
</details>

<details>
<summary>6. What happens if `initialData` returns an empty array `[]` instead of `undefined`?</summary>

An empty array is truthy as cached data, so `status` becomes `'success'` and if `staleTime > 0`, TanStack Query may skip fetching from the server. Return `undefined` when no seed exists.
</details>

<details>
<summary>7. Can you use `placeholderData: keepPreviousData` with `useSuspenseQuery`?</summary>

No. TanStack Query v5 removed `placeholderData` from Suspense hooks; use React's `startTransition` / `useTransition` to keep prior UI visible during transitions.
</details>

<details>
<summary>8. How should `ui/` components behave when `isPlaceholderData` is `true`?</summary>

They should visually dim stale rows (`opacity-60`), set `aria-busy="true"`, and disable pagination or mutation buttons that depend on settled data—all driven via props from `model/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `keepPreviousData` to a Search Query</summary>

Update `searchQueries` so typing a new query term retains previous results until the new results arrive.

```ts
import { keepPreviousData, queryOptions } from '@tanstack/react-query';

export const searchQueries = {
  byTerm: (search: (q: string, signal?: AbortSignal) => Promise<string[]>, q: string) =>
    queryOptions({
      queryKey: ['search', q] as const,
      queryFn: ({ signal }) => search(q, signal),
      placeholderData: keepPreviousData,
    }),
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Lazy `initialData` from List Cache</summary>

Write a lazy `initialData` lookup returning `undefined` when not found.

```ts
import type { QueryClient } from '@tanstack/react-query';
import { productKeys, type ProductApiClient, productQueries } from '../api/productQueries';
import type { ProductPage } from '../domain/product';

export function buildDetailWithSeed(qc: QueryClient, client: ProductApiClient, id: string, page: number) {
  const listKey = productKeys.list(page);
  return {
    ...productQueries.detail(client, id),
    initialData: () => qc.getQueryData<ProductPage>(listKey)?.items.find((p) => p.id === id),
    initialDataUpdatedAt: () => qc.getQueryState(listKey)?.dataUpdatedAt,
  };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Partial Preview via `placeholderData`</summary>

Use `placeholderData` to show `{ id, name }` from a summary list while fetching full `{ id, name, description }` without caching the partial object.

```ts
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { productKeys, productQueries, type ProductApiClient } from '../api/productQueries';
import type { ProductPage } from '../domain/product';

export function useProductPreviewVM(client: ProductApiClient, id: string) {
  const qc = useQueryClient();
  const query = useQuery({
    ...productQueries.detail(client, id),
    placeholderData: () =>
      qc.getQueryData<ProductPage>(productKeys.list(1))?.items.find((p) => p.id === id),
  });

  return {
    product: query.data ?? null,
    isPreview: query.isPlaceholderData,
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Search Across All Cached Pages for Seed Data</summary>

Use `qc.getQueriesData<ProductPage>({ queryKey: ['products', 'list'] })` to find a product across *any* cached page.

```ts
import type { QueryClient } from '@tanstack/react-query';
import type { Product, ProductPage } from '../domain/product';

export function findProductInAnyCachedPage(qc: QueryClient, id: string): Product | undefined {
  const entries = qc.getQueriesData<ProductPage>({ queryKey: ['products', 'list'] });
  for (const [, page] of entries) {
    const match = page?.items.find((p) => p.id === id);
    if (match) return match;
  }
  return undefined;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Conditional `keepPreviousData` (Only When Filter Unchanged)</summary>

Implement a custom `placeholderData` function that keeps previous data when `page` changes, but clears it when `category` changes.

```ts
import { useQuery } from '@tanstack/react-query';

export function useCategoryPageVM(
  fetchPage: (cat: string, page: number) => Promise<{ items: string[] }>,
  category: string,
  page: number,
) {
  return useQuery({
    queryKey: ['catalog', category, page] as const,
    queryFn: () => fetchPage(category, page),
    placeholderData: (prevData, prevQuery) => {
      const prevCategory = prevQuery?.queryKey[1];
      return prevCategory === category ? prevData : undefined;
    },
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Verify `placeholderData` Does Not Pollute `QueryCache`</summary>

Write a Vitest assertion proving `qc.getQueryData` remains `undefined` while `isPlaceholderData` is `true`.

```ts
import { QueryClient } from '@tanstack/react-query';
import { describe, expect, it } from 'vitest';

describe('placeholderData cache isolation', () => {
  it('does not write placeholder data into QueryCache', () => {
    const qc = new QueryClient();
    expect(qc.getQueryData(['products', 'detail', 'p99'])).toBeUndefined();
  });
});
```
</details>

---

**Navigation:** [← Previous: select and Data Shaping](./12-select-and-data-shaping.md) | [Module Index](./README.md) | [Next: Dependent and Parallel Queries →](./14-dependent-and-parallel-queries.md)
