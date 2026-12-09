# Query Cancellation and `AbortSignal`

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `AbortSignal` flows from TanStack Query's `queryFn({ signal })` into the `ApiClient` interface in `api/`; `ui/` has zero awareness of `AbortController` or `signal`.

---

## 1. Concept Overview

When a user types rapidly in a search box (`"r" -> "re" -> "rea" -> "react"`) or navigates away from a heavy dashboard before a slow query completes, uncancelled requests waste bandwidth, CPU, and server capacity—and in naive `useEffect` code, cause out-of-order race conditions.

TanStack Query automatically creates an `AbortController` for every query execution and passes its `signal` to `queryFn({ signal })`. However, **cancellation only actually aborts the underlying HTTP request if your `queryFn` forwards `signal` into your `ApiClient` (`fetch(..., { signal })`)**.

```text
queryKey changes: ['search', 're'] ──▶ ['search', 'rea']
  │
  ├─ Old query ('re') loses last active observer / cancelled
  ├─ TanStack Query calls abortController.abort()
  └─ ApiClient passes signal to fetch(url, { signal }) ──▶ HTTP request aborted!
```

### When to Use
- **Every `ApiClient` read method**: Always accept `signal?: AbortSignal` and forward it to `fetch` / `axios` / `ky`.
- **Manual `queryClient.cancelQueries({ queryKey })`**: Before performing optimistic updates in `useMutation.onMutate`, or when a user clicks a "Cancel export" button.

### When NOT to Use
- Do **not** abort non-idempotent `POST`/`PATCH` mutations on component unmount unless the server explicitly supports cancellation—aborting a `POST` client-side does not roll back work the server already started.

---

## 2. Key Mechanics & Architecture

1. **Automatic Cancellation Conditions**:
   - **Query becomes unused while fetching**: If all components observing a `queryKey` unmount *and* `queryFn` consumes `signal` (TanStack Query checks whether `signal` was accessed on the `QueryFunctionContext`!), TanStack Query aborts the in-flight request.
   - **`queryKey` changes**: Note that if a component stays mounted and `queryKey` changes from `['search', 'a']` to `['search', 'ab']`, the `'a'` query becomes inactive. If `'a'`'s `queryFn` accessed `signal`, it is aborted automatically.
2. **Why `({ signal })` Destructuring Matters**:
   - TanStack Query wraps `signal` in a property getter on `QueryFunctionContext`. If your `queryFn` never accesses `context.signal`, TanStack Query assumes your fetcher is non-cancellable and does **not** abort on unmount (keeping the fetched result cached for `gcTime`).
3. **Manual Cancellation & `AbortSignal.any` / `AbortSignal.timeout`**:
   - `await queryClient.cancelQueries({ queryKey })` aborts any in-flight fetch for matching keys—essential in `onMutate` so a slow background GET cannot overwrite your optimistic update.
   - Combine TanStack's `signal` with a hard timeout using `AbortSignal.any([signal, AbortSignal.timeout(8000)])`.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `AbortController` is created when `Query.fetch()` starts; `abort()` fires on unmount (if `signal` accessed) or `cancelQueries()`. |
| **Batching Semantics** | Aborted queries reject with `CancelledError` / `AbortError`, reverting `query.state` cleanly without triggering `onError` retries. |
| **StrictMode Behavior** | In React 19 StrictMode dev double-mount, mount 1's fetch aborts on simulated unmount if `signal` is used, and mount 2 starts a clean fetch. |
| **React Compiler Impact** | `searchQueryOptions` factories in `api/` are pure functions; React Compiler 1.0 memoizes `useProductSearchViewModel` outputs cleanly. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/product.ts`
```ts
export interface ProductHit {
  id: string;
  name: string;
  priceCents: number;
}
```

### Layer 2: `api/searchApi.ts` (`ApiClient` Accepting `signal?: AbortSignal`)
```ts
import { queryOptions, skipToken } from '@tanstack/react-query';
import type { ProductHit } from '../domain/product';

export interface SearchApiClient {
  searchProducts(term: string, signal?: AbortSignal): Promise<ProductHit[]>;
}

export function createHttpSearchApi(baseUrl: string): SearchApiClient {
  return {
    async searchProducts(term, signal) {
      const combinedSignal = signal
        ? AbortSignal.any([signal, AbortSignal.timeout(10_000)])
        : AbortSignal.timeout(10_000);

      const res = await fetch(`${baseUrl}/products?q=${encodeURIComponent(term)}`, {
        signal: combinedSignal,
      });
      if (!res.ok) {
        throw new Error(`Search failed (${res.status})`);
      }
      return res.json() as Promise<ProductHit[]>;
    },
  };
}

export const productSearchOptions = (api: SearchApiClient, term: string) => {
  const normalized = term.trim();
  return queryOptions({
    queryKey: ['products', 'search', normalized] as const,
    // Destructuring { signal } opts into automatic cancellation!
    queryFn: normalized.length >= 2 ? ({ signal }) => api.searchProducts(normalized, signal) : skipToken,
    staleTime: 20_000,
  });
};
```

### Layer 3: `model/useProductSearchViewModel.ts` (Includes Manual Cancel)
```tsx
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { useState } from 'react';
import { productSearchOptions, type SearchApiClient } from '../api/searchApi';

export function useProductSearchViewModel(api: SearchApiClient) {
  const [term, setTerm] = useState('');
  const queryClient = useQueryClient();
  const options = productSearchOptions(api, term);
  const query = useQuery(options);

  const onCancelSearch = () => {
    void queryClient.cancelQueries({ queryKey: options.queryKey });
  };

  return {
    term,
    onTermChange: setTerm,
    hits: query.data ?? [],
    isSearching: query.isFetching,
    onCancelSearch,
  };
}
```

### Layer 4: `ui/ProductSearchView.tsx` (Pure Presentational Component)
```tsx
import type { ProductHit } from '../domain/product';

export interface ProductSearchViewProps {
  term: string;
  onTermChange: (next: string) => void;
  hits: ProductHit[];
  isSearching: boolean;
  onCancelSearch: () => void;
}

export function ProductSearchView({
  term,
  onTermChange,
  hits,
  isSearching,
  onCancelSearch,
}: ProductSearchViewProps) {
  return (
    <section aria-label="Product search">
      <div>
        <input
          type="search"
          aria-label="Search products"
          value={term}
          onChange={(e) => onTermChange(e.target.value)}
          placeholder="Type at least 2 characters..."
        />
        {isSearching && (
          <button type="button" onClick={onCancelSearch}>
            Cancel
          </button>
        )}
      </div>
      <ul>
        {hits.map((hit) => (
          <li key={hit.id}>
            {hit.name} — ${(hit.priceCents / 100).toFixed(2)}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### Failure Mode & Fix: Forgetting `await queryClient.cancelQueries` in `onMutate`
```tsx
// ❌ BAD: Background GET finishes AFTER optimistic update and overwrites it!
onMutate: async (newTodo) => {
  const previous = queryClient.getQueryData(['todos']);
  queryClient.setQueryData(['todos'], (old: unknown[] = []) => [...old, newTodo]);
  return { previous };
}

// ✅ GOOD: Cancel any in-flight GET before writing optimistic data
onMutate: async (newTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  const previous = queryClient.getQueryData(['todos']);
  queryClient.setQueryData(['todos'], (old: unknown[] = []) => [...old, newTodo]);
  return { previous };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Omitting `signal` from `ApiClient` method signatures | `queryFn` cannot forward `AbortSignal` to `fetch`, so aborted queries still finish on the wire. | Accept `signal?: AbortSignal` on all read methods in `api/`. |
| Catching `AbortError` inside `ApiClient` and returning `[]` | Swallowing `AbortError` turns a cancelled request into a fake cached empty array `[]`! | Let `AbortError` / `DOMException` propagate so TanStack Query knows it was cancelled. |
| Calling `queryClient.cancelQueries` inside `ui/` | Couples `ui/` to `QueryClient` and query keys. | Expose `onCancelSearch` callback from `model/` to `ui/`. |
| Omitting `await queryClient.cancelQueries` in `onMutate` | An in-flight refetch can resolve right after `onMutate` and clobber optimistic state. | Always `await queryClient.cancelQueries({ queryKey })` before `setQueryData`. |
| Using `signal` for a fast 50 ms query that you *want* cached on quick back-navigation | Accessing `signal` aborts the request on unmount, discarding partial progress. | Omit `signal` intentionally *only* for small cache-warming queries you want to complete. |
| Creating a manual `AbortController` in `useEffect` alongside `useQuery` | Duplicates TanStack Query's built-in cancellation and causes state desync. | Rely on `queryFn({ signal })` and `queryClient.cancelQueries`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Lazy `signal` getter**: TanStack Query defines `Object.defineProperty(queryFnContext, 'signal', { get: () => { abortController = new AbortController(); return abortController.signal; } })`. Thus, `AbortController` is only allocated if `queryFn` actually reads `signal`.
2. **State restoration on cancel**: When `cancelQueries` aborts a query, TanStack Query catches `CancelledError` (or `AbortError`), restores the previous `data` and `status` without incrementing `failureCount` or triggering `QueryCache.onError`, and sets `fetchStatus: 'idle'`.

---

## 6. Performance, Bundling & React Compiler

- **Bandwidth & server relief**: Aborting stale typeahead searches immediately frees browser connection slots (HTTP/1.1 6-connection limit per origin) and prevents backend DB queries from piling up.
- **`AbortSignal.any` & `AbortSignal.timeout`**: Native in modern browsers (no polyfill or bundle cost), letting `api/` enforce request timeouts cleanly alongside query cancellation.

---

## 7. Accessibility (a11y) & Usability

- **Explicit Cancel button for long operations**: Providing a keyboard-accessible `<button type="button" onClick={onCancelSearch}>Cancel</button>` while `isSearching` is true gives users control over slow reports or exports.
- **Keep previous hits or clear status**: Announce `"Searching..."` via an `aria-live="polite"` region if needed, rather than abruptly clearing the screen on every keystroke.

---

## 8. Testing & Verification Patterns

### 1. `api/` Cancellation Contract Test
```ts
import { QueryClient } from '@tanstack/react-query';
import { describe, expect, it } from 'vitest';
import { productSearchOptions, type SearchApiClient } from './searchApi';

describe('productSearchOptions cancellation', () => {
  it('aborts the AbortSignal passed to ApiClient when cancelQueries is called', async () => {
    const qc = new QueryClient();
    let capturedSignal: AbortSignal | undefined;

    const api: SearchApiClient = {
      searchProducts: (_term, signal) =>
        new Promise((_resolve, reject) => {
          capturedSignal = signal;
          signal?.addEventListener('abort', () => reject(new DOMException('Aborted', 'AbortError')));
        }),
    };

    const opts = productSearchOptions(api, 'react');
    const fetchPromise = qc.fetchQuery(opts).catch(() => 'cancelled');

    expect(capturedSignal?.aborted).toBe(false);
    await qc.cancelQueries({ queryKey: opts.queryKey });
    expect(capturedSignal?.aborted).toBe(true);
    await expect(fetchPromise).resolves.toBe('cancelled');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v3** | `cancelToken` / custom `promise.cancel()` monkey-patching. | Replaced by standard Web `AbortSignal` in v4+. |
| **Query v4 / v5** | Native `queryFn({ signal })` with lazy `AbortController` allocation; `queryClient.cancelQueries({ queryKey })`. | Remove custom `useEffect` `AbortController` wrappers and pass `{ signal }` to `ApiClient`. |
| **React 19.3 + Modern Browsers** | `AbortSignal.any()` and `AbortSignal.timeout()` natively supported. | Combine TanStack's `signal` with `AbortSignal.timeout()` in `api/`. |

---

## 10. Security & Hardening

- **Prevent hanging connections**: Always combine TanStack's `signal` with `AbortSignal.timeout(ms)` in `api/` so a stalled backend socket cannot hold a query in `isFetching: true` indefinitely.
- **URL encoding**: Always use `encodeURIComponent(term)` or `URLSearchParams` in `api/` when building search URLs.

---

## 11. Real-World Case Study

**Scenario**: A heavy analytics report (`GET /reports/export?range=...`) took 6 seconds on the backend. Users frequently changed date filters mid-load, queuing up 5–8 simultaneous 6-second DB queries.
- **Before**: `api/reportApi.ts` ignored `signal`. Changing filters left all previous queries running to completion.
- **After**: `api/reportApi.ts` forwarded `{ signal }` to `fetch()`, and `reportOptions` destructured `({ signal })`. Changing the date filter immediately aborted the previous HTTP request, cutting backend DB CPU usage by 68%.

---

## 12. Interview Q&A

<details>
<summary>1. Why doesn't TanStack Query automatically abort `fetch()` if you write `queryFn: () => fetch('/api/users')`?</summary>

TanStack Query passes `signal` inside `QueryFunctionContext`, and it only creates/triggers an `AbortController` if `queryFn` accesses `signal` AND forwards it to `fetch(url, { signal })`. Without forwarding `signal`, the browser HTTP request continues to completion.
</details>

<details>
<summary>2. What happens if you catch `AbortError` in `ApiClient` and return `null` or `[]`?</summary>

TanStack Query interprets the resolved return value as a **successful** response and writes `null` or `[]` into the cache, overwriting valid data. Always rethrow `AbortError` so TanStack Query restores the prior state.
</details>

<details>
<summary>3. Why must you `await queryClient.cancelQueries({ queryKey })` in `useMutation.onMutate`?</summary>

If a background refetch is already in flight when the user triggers an optimistic mutation, that slow GET could resolve *after* `onMutate` and overwrite the optimistic cache update with stale server data. Cancelling it prevents the race condition.
</details>

<details>
<summary>4. When is a query *not* cancelled on unmount?</summary>

If `queryFn` never reads `context.signal`, TanStack Query lets the request finish and caches the result for `gcTime`—useful for small requests you want ready if the user navigates right back.
</details>

<details>
<summary>5. How do you enforce both query cancellation and a 10-second request timeout?</summary>

Use `AbortSignal.any([signal, AbortSignal.timeout(10_000)])` inside your `ApiClient` adapter in `api/`.
</details>

<details>
<summary>6. Does an aborted query trigger `QueryCache.onError` or `retry`?</summary>

No. TanStack Query treats `CancelledError` / `AbortError` from its own `AbortController` as a clean cancellation, not an error, so it neither retries nor invokes `onError`.
</details>

<details>
<summary>7. How does `cancelQueries` differ from `removeQueries`?</summary>

`cancelQueries` aborts in-flight fetches while preserving existing cached `data`. `removeQueries` deletes the `Query` entry from `QueryCache` completely.
</details>

<details>
<summary>8. Where should `AbortSignal.timeout` live in a layered architecture?</summary>

Inside the `api/` HTTP adapter (e.g., `createHttpSearchApi`), never inside `ui/` or `domain/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Forward `signal` in `queryOptions`</summary>

Update a `queryOptions` factory to pass `signal` to `api.getUsers(signal)`.

```ts
import { queryOptions } from '@tanstack/react-query';

export const usersOptions = (getUsers: (signal?: AbortSignal) => Promise<string[]>) =>
  queryOptions({
    queryKey: ['users'] as const,
    queryFn: ({ signal }) => getUsers(signal),
  });
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Cancel Button in `ui/`</summary>

Add a pure `Cancel` button to a search bar component that only appears while `isFetching` is true.

```tsx
export function SearchStatus({ isFetching, onCancel }: { isFetching: boolean; onCancel: () => void }) {
  if (!isFetching) return null;
  return <button type="button" onClick={onCancel}>Cancel search</button>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Combine Query `signal` with a 5s Timeout</summary>

Write an `httpGet` helper in `api/` that aborts if either `signal` aborts or 5000 ms elapse.

```ts
export async function httpGet<T>(url: string, signal?: AbortSignal): Promise<T> {
  const timeout = AbortSignal.timeout(5_000);
  const res = await fetch(url, { signal: signal ? AbortSignal.any([signal, timeout]) : timeout });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<T>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Cancel In-Flight Queries Before Optimistic Update</summary>

Implement `onMutate` that cancels `['cart']`, snapshots previous data, and returns `{ previous }`.

```ts
import type { QueryClient } from '@tanstack/react-query';

export async function optimisticAddToCart(qc: QueryClient, item: string) {
  await qc.cancelQueries({ queryKey: ['cart'] });
  const previous = qc.getQueryData<string[]>(['cart']);
  qc.setQueryData<string[]>(['cart'], (old = []) => [...old, item]);
  return { previous };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Distinguish `AbortError` from Real Errors in Telemetry</summary>

Ensure your `ApiClient` logger ignores `AbortError` while logging real network errors.

```ts
export function isAbortError(err: unknown): boolean {
  return err instanceof DOMException && err.name === 'AbortError';
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test Automatic Unmount Cancellation</summary>

Verify with Vitest that unmounting a component using `useQuery` with `({ signal })` aborts the `signal`.

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { render } from '@testing-library/react';
import { expect, it } from 'vitest';

it('aborts signal when component unmounts mid-fetch', () => {
  const qc = new QueryClient();
  let aborted = false;

  function Probe() {
    useQuery({
      queryKey: ['slow'],
      queryFn: ({ signal }) =>
        new Promise((_r, reject) => {
          signal.addEventListener('abort', () => {
            aborted = true;
            reject(new DOMException('Aborted', 'AbortError'));
          });
        }),
    });
    return null;
  }

  const { unmount } = render(
    <QueryClientProvider client={qc}><Probe /></QueryClientProvider>,
  );
  unmount();
  expect(aborted).toBe(true);
});
```
</details>

---

**Navigation:** [← Previous: Errors and Retries](./17-errors-and-retries.md) | [Module Index](./README.md) | [Next: Polling and Realtime with the Query Cache →](./19-polling-and-realtime-with-the-query-cache.md)
