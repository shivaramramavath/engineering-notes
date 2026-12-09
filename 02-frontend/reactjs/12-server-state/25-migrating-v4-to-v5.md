# Migrating TanStack Query v4 to v5

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: v5 drops legacy overloads and ships ~20% smaller core runtime; single-object options improve TypeScript 7.0 inference speed and React Compiler 1.0 static analysis.

---

## 1. Concept Overview

TanStack Query v5 is a major cleanup release designed for modern React (18/19), stricter TypeScript inference, and smaller bundles. Rather than changing how caching works fundamentally, v5 removes ambiguous overloads, renames confusing flags (`cacheTime` -> `gcTime`, `loading` -> `pending`), and eliminates `useQuery` callbacks (`onSuccess`, `onError`, `onSettled`) that encouraged state-syncing anti-patterns.

```text
TanStack Query v4                        TanStack Query v5 (v5.108+)
-----------------------------            --------------------------------------
useQuery(key, fn, opts)       -------->  useQuery({ queryKey, queryFn, ... })
cacheTime: 300_000            -------->  gcTime: 300_000
status: 'loading'             -------->  status: 'pending'
isLoading (initial)           -------->  isPending (no data) / isLoading (pending && fetching)
keepPreviousData: true        -------->  placeholderData: keepPreviousData
suspense: true                -------->  useSuspenseQuery({ ... })
useErrorBoundary: true        -------->  throwOnError: true
useQuery({ onError })         -------->  QueryCache({ onError }) + meta
```

In a layered architecture (`domain/` / `api/` / `model/` / `ui/`), migrating from v4 to v5 touches **only `api/` and `model/`**—`domain/` and `ui/` require zero changes.

---

## 2. Key Mechanics & Architecture

### Major Breaking Changes at a Glance

| Area | v4 API | v5 API | Reason for Change |
| :--- | :--- | :--- | :--- |
| **Hook signature** | `useQuery(key, fn, opts)` | `useQuery({ queryKey, queryFn, ...opts })` | Eliminates overload ambiguity for TypeScript |
| **Garbage collection** | `cacheTime` | `gcTime` | Clarifies that it controls inactive cache GC, not cache duration |
| **Initial status** | `status: 'loading'` | `status: 'pending'` (`isPending`) | Distinguishes "no data yet" from `fetchStatus === 'fetching'` |
| **`isLoading`** | `status === 'loading'` | `isPending && isFetching` | Matches v4's `isInitialLoading` (now deprecated) |
| **Query callbacks** | `onSuccess`, `onError`, `onSettled` on `useQuery` | Removed from `useQuery` (kept on `useMutation` & `QueryCache`) | Prevented duplicate side effects per observer and `useState` syncing |
| **Pagination** | `keepPreviousData: true` | `placeholderData: keepPreviousData` | Unifies placeholder data mechanics (`isPlaceholderData`) |
| **Suspense** | `useQuery({ suspense: true })` | `useSuspenseQuery({ ... })` | Guarantees `data: T` (non-nullable) at the type level |
| **Error boundaries** | `useErrorBoundary` | `throwOnError` | Avoids React Rules-of-Hooks lint confusion (`use*` prefix) |
| **Default error type** | `unknown` | `Error` | Matches standard JS/TS expectations (`Register` for custom types) |

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5 + React 19 |
| :--- | :--- |
| **Execution Phase** | `useSuspenseQuery` suspends during render via thrown promise; `useQuery` subscribes post-commit |
| **Batching Semantics** | `notifyManager` batches all observer updates; `QueryCache` callbacks fire once per query fetch, not once per mounted observer |
| **StrictMode Behavior** | Double-mount in React 19 dev works identically; `throwOnError` integrates with `<ErrorBoundary>` |
| **React Compiler Impact** | Single-object options + `queryOptions()` produce cleaner dependency graphs for React Compiler 1.0 |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Single-Object Signature & `gcTime`

```ts
// v4 (Legacy)
// useQuery(['users', id], () => fetchUser(id), { cacheTime: 10 * 60_000 });

// v5 (Current)
import { queryOptions } from '@tanstack/react-query';

export const userDetailOptions = (id: string, fetchUser: (id: string) => Promise<{ id: string; name: string }>) =>
  queryOptions({
    queryKey: ['users', id] as const,
    queryFn: () => fetchUser(id),
    gcTime: 10 * 60_000,
    staleTime: 60_000,
  });
```

### Example 2 (Realistic): `placeholderData: keepPreviousData` for Pagination

```ts
// features/catalog/model/useCatalogPageViewModel.ts
import { keepPreviousData, useQuery } from '@tanstack/react-query';

export interface CatalogApi {
  getPage: (page: number) => Promise<{ items: Array<{ id: string; title: string }>; totalPages: number }>;
}

export function useCatalogPageViewModel(api: CatalogApi, page: number) {
  const query = useQuery({
    queryKey: ['catalog', 'page', page] as const,
    queryFn: () => api.getPage(page),
    placeholderData: keepPreviousData,
  });

  return {
    isInitialLoad: query.isPending,
    isFetchingNextPage: query.isFetching && query.isPlaceholderData,
    items: query.data?.items ?? [],
    totalPages: query.data?.totalPages ?? 1,
  };
}
```

### Example 3 (Edge Case): Replacing `useQuery({ onError })` with `QueryCache` + `meta`

In v4, if three components mounted `useQuery` with `onError: () => toast.error(...)`, three identical toasts fired. v5 removes `onError` from `useQuery` so you handle it once globally:

```ts
// app/queryClient.ts
import { QueryCache, QueryClient } from '@tanstack/react-query';

export function createAppQueryClient(notifyError: (msg: string) => void) {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        if (query.meta?.errorMessage) {
          notifyError(String(query.meta.errorMessage));
        }
      },
    }),
  });
}
```

### Example 4 (Modern React 19): `useSuspenseQuery` Guarantees Non-Null `data`

```tsx
// features/catalog/model/SuspenseCatalogContainer.tsx
import { useSuspenseQuery } from '@tanstack/react-query';
import { CatalogView } from '../ui/CatalogView';
import type { CatalogApi } from './useCatalogPageViewModel';

export function SuspenseCatalogContainer({ api, page }: { api: CatalogApi; page: number }) {
  // `data` is guaranteed defined (not `T | undefined`)!
  const { data } = useSuspenseQuery({
    queryKey: ['catalog', 'page', page] as const,
    queryFn: () => api.getPage(page),
  });

  return <CatalogView items={data.items} totalPages={data.totalPages} />;
}
```

### Example 5 (Migration Tooling): Running the Official v5 Codemod

```bash
npx jscodeshift@latest ./src/ \
  --extensions=ts,tsx \
  --parser=tsx \
  --transform=./node_modules/@tanstack/react-query/build/codemods/src/v5/remove-overloads/remove-overloads.js
```

```text
Output (codemod summary):
Processing 42 files...
Ok: 42
Unmodified: 31
Skipped: 0
Time elapsed: 1.42s
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Checking `status === 'loading'` in v5 | Renamed to `status === 'pending'` | Check `isPending` (no data yet) or `isLoading` (`isPending && isFetching`) |
| Replacing `useQuery({ onSuccess })` with `useEffect` + `setState` | Recreates the exact state-syncing anti-pattern v5 removed | Derive values during render in `model/`; use `QueryCache` for global notifications |
| Using `useSuspenseQuery` with `enabled: false` | `useSuspenseQuery` must always return `data: T`, so `enabled` is not supported | Conditionally mount the Suspense child container or use `useQuery` |
| Leaving `cacheTime` in `QueryClient` defaults | Silently ignored in TypeScript or triggers type error in v5 | Rename `cacheTime` to `gcTime` across `app/` and `api/` |
| Calling `queryClient.getQueryData(key)` with untyped key | Returns `unknown` in v5 | Define keys with `queryOptions(...)` so `getQueryData(opts.queryKey)` is typed |
| Importing `useMutation` `isLoading` | Renamed to `isPending` on mutations too | Use `mutation.isPending` |

---

## 5. React Internals: Beneath the Abstraction

1. **Why `status: 'pending'` matters for `enabled: false`**: In v4, a disabled query (`enabled: false`) had `status: 'loading'` and `isLoading: true`, which misled UI components into showing spinners forever. In v5, a disabled query has `status: 'pending'` (`isPending: true`) and `fetchStatus: 'idle'`, so `isLoading` (`isPending && isFetching`) is accurately `false`.
2. **Why `useSuspenseQuery` is a separate hook**: `useQuery` returns `data: T | undefined`, forcing optional chaining. `useSuspenseQuery` throws the underlying promise to React 19's nearest `<Suspense>` boundary during render, guaranteeing `data: T` when the component resumes.

---

## 6. Performance, Bundling & React Compiler

- **Smaller bundle**: Removing multi-argument overloads and legacy options shrank `@tanstack/react-query` v5 by ~20% compared to v4.
- **No `structuralSharing` surprises**: `structuralSharing` remains `true` by default in v5, preserving object references for React Compiler 1.0 even when `placeholderData: keepPreviousData` is active.

---

## 7. Accessibility (a11y) & Usability

- **Smooth pagination transitions**: Using `placeholderData: keepPreviousData` keeps the previous table rows visible (with `aria-busy={isFetchingNextPage}`) instead of flashing a loading skeleton and losing keyboard focus on the "Next Page" button.
- **Correct loading indicators**: Using `isLoading` (instead of `isPending`) ensures disabled/idle queries never trap screen-reader users in an infinite `role="status"` loading state.

---

## 8. Testing & Verification Patterns

```tsx
// Verify v5 disabled query exposes isPending: true and isLoading: false
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { renderHook } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it } from 'vitest';

describe('v5 disabled query flags', () => {
  it('sets isPending=true and isLoading=false when enabled=false', () => {
    const qc = new QueryClient();
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(
      () => useQuery({ queryKey: ['disabled'], queryFn: async () => 'ok', enabled: false }),
      { wrapper },
    );

    expect(result.current.status).toBe('pending');
    expect(result.current.isPending).toBe(true);
    expect(result.current.isLoading).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4 (React 17/18)** | Multi-arg overloads, `cacheTime`, `status: 'loading'`, `useQuery({ onSuccess })` | Run v5 codemod for overloads and renames |
| **TanStack Query v5.0 (React 18)** | Single-object API, `gcTime`, `isPending`, `useSuspenseQuery`, `throwOnError` | Move `useQuery` error/success side effects to `QueryCache` or `useMutation` |
| **TanStack Query v5.108 (React 19.3)** | Full React 19 `<Suspense>` + Transitions support, `queryOptions` + `infiniteQueryOptions` | Standardize `api/` around `queryOptions()` |

---

## 10. Security & Hardening

- **Hydration & serialization**: In v5, `HydrationBoundary` (replacing `Hydrate`) requires explicit `dehydrate` configuration if you customize `shouldDehydrateQuery`. Never dehydrate failed queries or sensitive user tokens into SSR HTML.

---

## 11. Real-World Case Study

A logistics portal with 180+ `useQuery` calls across 25 features migrated from TanStack Query v4 to v5 in one afternoon. Because all queries were already isolated in `api/` and `model/` (zero queries in `ui/`), the team ran the `remove-overloads` codemod, replaced 14 `useQuery({ onError })` toast calls with a single `QueryCache({ onError })` handler + `meta.errorMessage`, and dropped 11 kB from their gzipped vendor chunk.

---

## 12. Interview Q&A

<details>
<summary>1. Why did TanStack Query v5 remove `onSuccess`, `onError`, and `onSettled` from `useQuery`?</summary>

They fired once per mounted observer (causing duplicate toasts when multiple components used the same query) and encouraged copying server data into `useState` via `onSuccess`. Global notifications belong in `QueryCache` callbacks, and mutation side effects belong on `useMutation`.
</details>

<details>
<summary>2. What is the difference between `isPending` and `isLoading` in v5?</summary>

`isPending` means `status === 'pending'` (there is no cached data yet, even if `enabled: false`). `isLoading` is `isPending && isFetching` (no data yet AND an active network request is in flight).
</details>

<details>
<summary>3. Why was `cacheTime` renamed to `gcTime`?</summary>

Many developers mistook `cacheTime` for "how long data is cached before refetching" (which is actually `staleTime`). `gcTime` (Garbage Collection Time) accurately describes how long **inactive** cache entries stay in memory before being deleted.
</details>

<details>
<summary>4. How do you migrate `keepPreviousData: true` from v4 to v5?</summary>

Import the `keepPreviousData` function from `@tanstack/react-query` and pass `placeholderData: keepPreviousData` in the `useQuery` options object.
</details>

<details>
<summary>5. Why was `suspense: true` removed from `useQuery` in favor of `useSuspenseQuery`?</summary>

With `suspense: true` on `useQuery`, TypeScript still typed `data` as `T | undefined` because `enabled` could be `false`. `useSuspenseQuery` omits `enabled` and `placeholderData`, allowing TypeScript to guarantee `data: T`.
</details>

<details>
<summary>6. What replaced `useErrorBoundary` in v5?</summary>

`throwOnError` (boolean or `(error, query) => boolean`). Renaming it avoided ESLint's `react-hooks` rule falsely flagging `useErrorBoundary` as a React hook name.
</details>

<details>
<summary>7. What is the default `error` type in TanStack Query v5?</summary>

`Error` (instead of `unknown` in v4). You can override it globally via module augmentation on `Register { defaultError: MyApiError }`.
</details>

<details>
<summary>8. How did `Hydrate` change in v5?</summary>

The `<Hydrate>` component was renamed to `<HydrationBoundary>` to better reflect its role as a boundary that hydrates dehydrated server state into the client `QueryClient`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a v4 `useQuery` Call to v5</summary>

Rewrite `useQuery(['orders', id], () => api.getOrder(id), { cacheTime: 60000, useErrorBoundary: true })` in v5.

```ts
useQuery({
  queryKey: ['orders', id] as const,
  queryFn: () => api.getOrder(id),
  gcTime: 60_000,
  throwOnError: true,
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Update a v4 Mutation `isLoading` Check</summary>

Migrate a v4 mutation hook that reads `mutation.isLoading` and `status === 'loading'`.

```ts
const mutation = useMutation({ mutationFn: (id: string) => api.deleteOrder(id) });
const isDeleting = mutation.isPending; // replaces mutation.isLoading
```
</details>

<details>
<summary>Exercise 3 (Medium): Migrate `keepPreviousData` to v5 `placeholderData`</summary>

Update a paginated search hook from v4 to v5 and expose `isStalePage` for UI opacity styling.

```ts
import { keepPreviousData, useQuery } from '@tanstack/react-query';

export function useSearchViewModel(search: (q: string, p: number) => Promise<string[]>, q: string, page: number) {
  const query = useQuery({
    queryKey: ['search', q, page] as const,
    queryFn: () => search(q, page),
    placeholderData: keepPreviousData,
  });

  return {
    results: query.data ?? [],
    isStalePage: query.isPlaceholderData,
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Migrate `useQuery({ onError })` to Global `QueryCache`</summary>

Move per-hook `onError` toast logic into `QueryCache` using `meta.toastError`.

```ts
import { QueryCache, QueryClient } from '@tanstack/react-query';

export function makeClient(showToast: (msg: string) => void) {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (_err, query) => {
        if (typeof query.meta?.toastError === 'string') {
          showToast(query.meta.toastError);
        }
      },
    }),
  });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Convert `useQuery({ suspense: true })` to `useSuspenseQuery`</summary>

Refactor a v4 Suspense query to v5 `useSuspenseQuery` with a React 19 `<Suspense>` and `<ErrorBoundary>` shell.

```tsx
import { useSuspenseQuery } from '@tanstack/react-query';
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

function UserName({ fetchName, id }: { fetchName: (id: string) => Promise<string>; id: string }) {
  const { data } = useSuspenseQuery({
    queryKey: ['user', id] as const,
    queryFn: () => fetchName(id),
  });
  return <span>{data}</span>; // `data` is `string`, never `undefined`
}

export function UserNameBoundary(props: { fetchName: (id: string) => Promise<string>; id: string }) {
  return (
    <ErrorBoundary fallback={<p role="alert">Error loading user</p>}>
      <Suspense fallback={<span role="status">Loading...</span>}>
        <UserName {...props} />
      </Suspense>
    </ErrorBoundary>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Migrate `getQueryData` + `invalidateQueries` Signatures to v5</summary>

Update v4 `queryClient.invalidateQueries(['orders'], { exact: true })` and `getQueryData` to v5 single-filter-object syntax with `queryOptions`.

```ts
import { queryOptions, type QueryClient } from '@tanstack/react-query';

const ordersOpts = (fetchOrders: () => Promise<string[]>) =>
  queryOptions({ queryKey: ['orders'] as const, queryFn: fetchOrders });

export async function refreshOrders(qc: QueryClient, fetchOrders: () => Promise<string[]>) {
  const opts = ordersOpts(fetchOrders);
  const current: string[] | undefined = qc.getQueryData(opts.queryKey);
  await qc.invalidateQueries({ queryKey: opts.queryKey, exact: true });
  return current;
}
```
</details>

---

**Navigation:** [← Previous: Server State Anti-Patterns](./24-server-state-anti-patterns.md) | [Module Index](./README.md) | [Next: Global Cache Events & Meta →](./26-global-cache-events-and-meta.md)
