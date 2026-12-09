# Typing Errors, `select` Generics & TanStack Query vs RTK Query vs SWR

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: TypeScript `Register` augmentation is compile-time only (0 bytes at runtime); `select` reduces re-renders when paired with React Compiler 1.0 or memoized callbacks.

---

## 1. Concept Overview

Two TypeScript power features elevate TanStack Query v5 from "works" to "bulletproof":
1. **Global `Register` Error Typing**: By default, `error` in `useQuery` and `useMutation` is typed as `Error`. Augmenting `@tanstack/react-query`'s `Register` interface lets every query and mutation automatically infer your structured `ApiError` (with `status`, `code`, and `requestId`) without repeating generic arguments on every hook.
2. **`select` Generics (`TQueryFnData` vs `TData`)**: `select` transforms raw cached data (`TQueryFnData`) into a derived slice (`TData`) per observer—preserving the full DTO in `QueryCache` while subscribing the component only to the selected slice.

Beyond TypeScript, architects frequently evaluate **TanStack Query v5** against **RTK Query** and **SWR**. Understanding their cache models, bundle sizes, and layer fit ensures you pick the right server-state engine—and keep it replaceable behind `api/` and `model/`.

```text
QueryCache (stores TQueryFnData: UserDto[])
   |
   +--> Hook A (select: (users) => users.length)       --> TData = number
   +--> Hook B (select: (users) => users.find(...))    --> TData = UserDto | undefined
   |
   Both share ONE network request & ONE cache entry!
```

---

## 2. Key Mechanics & Architecture

### Global `Register` Interface

In TanStack Query v5, `useQuery` derives its default `TError` from `Register['defaultError']`. If you declare:

```ts
declare module '@tanstack/react-query' {
  interface Register {
    defaultError: ApiError;
  }
}
```

Every `useQuery`, `useSuspenseQuery`, `useMutation`, and `QueryCache.onError` in your codebase automatically types `error` as `ApiError | null` (or `ApiError`)—zero manual generics required.

### `select` Generics: `TQueryFnData` vs `TData`

`useQuery<TQueryFnData, TError, TData>` has four generic parameters, where:
- **`TQueryFnData`**: What `queryFn` returns and what is stored in `QueryCache`.
- **`TData`**: What `select` returns (defaults to `TQueryFnData` if `select` is omitted).

### TanStack Query v5 vs RTK Query vs SWR

| Dimension | TanStack Query v5 (`v5.108`) | RTK Query (`@reduxjs/toolkit`) | SWR (`swr` v2) |
| :--- | :--- | :--- | :--- |
| **Bundle Size (min+gz)** | ~13–15 kB | ~18–25 kB (+ Redux store) | ~4.5–5.5 kB |
| **Cache Model** | Document cache keyed by `queryKey` | Document cache keyed by endpoint + args | Document cache keyed by string/tuple key |
| **Invalidation** | Prefix/predicate `invalidateQueries` | Tag-based (`providesTags` / `invalidatesTags`) | `mutate(key)` / `useSWRMutation` |
| **Offline & Persistence** | Built-in `networkMode` + persisters | Manual / redux-persist | Manual fallback + cache provider |
| **Suspense Support** | Dedicated `useSuspenseQuery` (`data: T`) | Limited / experimental | `{ suspense: true }` |
| **TypeScript Ergonomics** | `queryOptions`, `Register`, `select` | Codegen (OpenAPI) + endpoint builders | Simpler generics, fewer cache tools |
| **Best Fit** | Standalone React apps, complex caching, optimistic UI | Apps already using Redux Toolkit for client state | Lightweight Next.js/SPA reads with minimal footprint |

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5 + React 19 |
| :--- | :--- |
| **Execution Phase** | `select` runs during render only when `query.data` or the `select` function reference changes |
| **Batching Semantics** | If `select` returns a structurally equal value (`true` by default), `QueryObserver` skips re-rendering |
| **StrictMode Behavior** | `select` must be a pure function; StrictMode double-invokes it in dev to verify purity |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes inline `select` callbacks when they only close over stable values |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Global `Register` for `ApiError`

```ts
// shared/api/apiError.ts
export class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: string,
    message: string,
  ) {
    super(message);
    this.name = 'ApiError';
  }
}
```

```ts
// shared/api/queryRegister.ts
import '@tanstack/react-query';
import type { ApiError } from './apiError';

declare module '@tanstack/react-query' {
  interface Register {
    defaultError: ApiError;
  }
}
```

Now any `useQuery` or `useMutation` automatically infers `error: ApiError | null`:

```ts
// features/billing/model/useBillingErrorText.ts
import { useQuery } from '@tanstack/react-query';

export function useBillingStatus(fetchPlan: () => Promise<{ tier: string }>) {
  const { data, error } = useQuery({
    queryKey: ['billing', 'plan'] as const,
    queryFn: fetchPlan,
  });

  // `error` is typed as `ApiError | null` — no `instanceof` cast needed!
  return {
    tier: data?.tier ?? null,
    errorCode: error?.code ?? null,
    httpStatus: error?.status ?? null,
  };
}
```

### Example 2 (Realistic): `select` with `queryOptions` Preserving `TQueryFnData` -> `TData`

```ts
// features/users/api/userQueries.ts
import { queryOptions } from '@tanstack/react-query';

export interface UserDto {
  id: string;
  name: string;
  role: 'admin' | 'member';
}

export const userQueries = {
  list: (fetchUsers: () => Promise<UserDto[]>) =>
    queryOptions({
      queryKey: ['users', 'list'] as const,
      queryFn: fetchUsers,
      staleTime: 60_000,
    }),
};
```

```ts
// features/users/model/useAdminCountViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { userQueries, type UserDto } from '../api/userQueries';

const selectAdminCount = (users: UserDto[]): number =>
  users.filter((u) => u.role === 'admin').length;

export function useAdminCountViewModel(fetchUsers: () => Promise<UserDto[]>) {
  // TQueryFnData = UserDto[], TData = number
  const { data: adminCount = 0, isPending } = useQuery({
    ...userQueries.list(fetchUsers),
    select: selectAdminCount,
  });

  return { adminCount, isPending };
}
```

Notice that `QueryCache` still holds the full `UserDto[]` for other hooks, while `useAdminCountViewModel` only re-renders when `adminCount` (`number`) actually changes!

### Example 3 (Edge Case): Typing `select` When Creating Reusable Wrapper Hooks

If you wrap `useQuery` in a reusable `model/` hook and want callers to pass a custom `select`:

```ts
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import { userQueries, type UserDto } from '../api/userQueries';
import type { ApiError } from '../../../shared/api/apiError';

export function useUsersQuery<TData = UserDto[]>(
  fetchUsers: () => Promise<UserDto[]>,
  select?: (data: UserDto[]) => TData,
): UseQueryResult<TData, ApiError> {
  return useQuery({
    ...userQueries.list(fetchUsers),
    select,
  });
}
```

### Example 4 (Architecture): Keeping Server-State Engines Replaceable

Whether you pick TanStack Query, RTK Query, or SWR, your `domain/` and `ui/` layers should look **identical**:

```tsx
// features/users/ui/AdminCountBadge.tsx (Pure UI — agnostic to TanStack Query / RTK Query / SWR)
export function AdminCountBadge({ adminCount, isPending }: { adminCount: number; isPending: boolean }) {
  if (isPending) return <span role="status">...</span>;
  return <span>Admins: {adminCount}</span>;
}
```

Because `ui/` only receives `{ adminCount, isPending }` and `api/` hides HTTP behind `UserApiClient`, swapping SWR -> TanStack Query only touches `api/` and `model/`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Manually typing `useQuery<User[], AxiosError>` on every hook | Verbose, drifts across files, breaks inference | Augment `Register { defaultError: ApiError }` once globally |
| Returning a new object/array in `select` without stability | Breaks referential equality if `select` transforms un-memoized references | Return primitives, or rely on v5 structural sharing / pure `select` function |
| Defining `select` inline when not using React Compiler | Inline closure changes identity every render, re-running `select` | Hoist pure `select` functions to module scope (e.g., `selectAdminCount`) |
| Throwing raw `Response` objects instead of `ApiError` | `Response` lacks `.message` and `Error` stack traces | Parse HTTP errors into `ApiError` inside `api/` `HttpClient` |
| Choosing RTK Query when the app doesn't use Redux | Pulls in Redux store boilerplate for server-state-only needs | Use TanStack Query v5 (or SWR for ultra-minimal reads) |
| Importing `useSWR` or `useQuery` inside `ui/` | Locks presentation layer to a specific fetching library | Keep `ui/` pure props-only; isolate fetching in `model/` |

---

## 5. React Internals: Beneath the Abstraction

Inside `QueryObserver`:
1. When `query.state.data` updates, `QueryObserver.createResult()` checks whether `options.select` is defined.
2. It caches the previous `prevSelectResult` and `prevData` on the observer instance: if `data === prevData` and `select === prevSelectFn`, `select` is **not** re-executed.
3. If `select` runs and returns a new value, `QueryObserver` runs `replaceEqualDeep` (structural sharing) against `prevSelectResult`. If the selected slice is deeply equal (e.g., `adminCount` is still `3`), `QueryObserver` keeps the previous reference and **skips triggering a React Fiber re-render** via `useSyncExternalStore`.

---

## 6. Performance, Bundling & React Compiler

- **Fine-grained subscriptions with `select`**: Multiple `model/` hooks can share one heavy `['users', 'list']` query while subscribing only to `selectCount` or `selectNames`, avoiding unnecessary `ui/` re-renders when unrelated fields change.
- **Bundle comparison**:
  - **SWR (~5 kB)**: Best when bundle budget is extreme and you only need basic stale-while-revalidate GETs.
  - **TanStack Query v5 (~14 kB)**: Sweet spot for rich mutations, optimistic rollbacks, infinite queries, Devtools, and offline persistence.
  - **RTK Query (~20+ kB)**: Optimal when Redux Toolkit is already your client-state backbone.

---

## 7. Accessibility (a11y) & Usability

- **Structured error codes -> accessible messages**: Having `ApiError.code` typed via `Register` lets `model/` map technical codes (`RATE_LIMITED`) to clear, screen-reader-friendly copy in `ui/` (`role="alert"`), rather than rendering raw HTTP status numbers.

---

## 8. Testing & Verification Patterns

```ts
// features/users/model/useAdminCountViewModel.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it } from 'vitest';
import { useAdminCountViewModel } from './useAdminCountViewModel';

describe('useAdminCountViewModel', () => {
  it('selects only admin count from full user list', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const fetchUsers = async () => [
      { id: '1', name: 'Alice', role: 'admin' as const },
      { id: '2', name: 'Bob', role: 'member' as const },
    ];

    const { result } = renderHook(() => useAdminCountViewModel(fetchUsers), { wrapper });
    await waitFor(() => expect(result.current.isPending).toBe(false));
    expect(result.current.adminCount).toBe(1);
  });
});
```

```text
Output (Vitest 5.1):
 ✓ features/users/model/useAdminCountViewModel.test.tsx (1 test) 29ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | Default `TError` was `unknown`; `Register` did not exist | Required manual `useQuery<Data, ApiError>` on every hook |
| **TanStack Query v5.0+** | Default `TError` changed to `Error`; added `Register` module augmentation | Declare `defaultError` once in `Register` and delete manual `TError` generics |
| **TanStack Query v5.108 + TS 7.0** | Instant `Register` + `queryOptions` inference with `tsgo` | Combine `queryOptions()` + `select` for zero-annotation view-models |

---

## 10. Security & Hardening

- **Validate error shapes at the `api/` boundary**: TypeScript `Register { defaultError: ApiError }` is a compile-time contract. Ensure your `api/` `HttpClient` catches unknown network/JSON errors and wraps them into `new ApiError(...)` so `error instanceof ApiError` is always true at runtime.

---

## 11. Real-World Case Study

A team building a multi-tenant SaaS admin console migrated from SWR + Redux to TanStack Query v5 + Zustand. Because their original `ui/` components were already props-only and `api/` used a typed `ApiClient` interface, they swapped SWR hooks in `model/` for `queryOptions` + `useQuery`, added `Register { defaultError: ApiError }`, and used `select` on their 500-row tenant query to derive header counts—cutting header re-renders by 80% without touching a single `ui/` component.

---

## 12. Interview Q&A

<details>
<summary>1. How do you change the default `error` type across all `useQuery` and `useMutation` hooks in TanStack Query v5?</summary>

Use TypeScript module augmentation on `@tanstack/react-query`'s `Register` interface:
`declare module '@tanstack/react-query' { interface Register { defaultError: ApiError; } }`.
</details>

<details>
<summary>2. What is the difference between `TQueryFnData` and `TData` in `useQuery`?</summary>

`TQueryFnData` is the type returned by `queryFn` and stored in `QueryCache`. `TData` is the transformed type returned by `select` (defaulting to `TQueryFnData` when `select` is not provided).
</details>

<details>
<summary>3. Does `select` modify the data stored inside `QueryCache`?</summary>

No. `QueryCache` always stores the raw `TQueryFnData`. `select` transforms data per `QueryObserver`, allowing multiple hooks to derive different views from the same cached response.
</details>

<details>
<summary>4. How does `select` help prevent unnecessary React re-renders?</summary>

`QueryObserver` runs structural sharing on the output of `select`. If the selected slice is deeply equal to the previous slice (e.g., an array length didn't change even though an item's timestamp updated), the component does not re-render.
</details>

<details>
<summary>5. When would you choose TanStack Query v5 over RTK Query?</summary>

Choose TanStack Query v5 when you are not using Redux Toolkit for client state, or when you need advanced features like `useSuspenseQuery`, `networkMode` offline queues, fine-grained `QueryObserver` tracking, and `queryOptions` loader integration.
</details>

<details>
<summary>6. When is RTK Query a better fit than TanStack Query?</summary>

When your application already relies heavily on Redux Toolkit, wants normalized/tag-based invalidation integrated into the Redux store, or uses RTK Query's OpenAPI code generator.
</details>

<details>
<summary>7. When is SWR a better fit than TanStack Query?</summary>

When bundle size is critical (~5 kB vs ~14 kB) and your app primarily needs simple GET caching with stale-while-revalidate semantics without complex mutation queues or Devtools inspection.
</details>

<details>
<summary>8. Why should `Register` module augmentation still be paired with runtime `ApiError` normalization in `api/`?</summary>

`Register` only informs TypeScript's type checker. If a `fetch` call throws a native `TypeError` (e.g., offline) or `SyntaxError` (invalid JSON), runtime code expecting `error.code` would see `undefined` unless `api/` normalizes all thrown errors into `ApiError`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure Global `Register` with `HttpError`</summary>

Create `HttpError` (`status: number`, `message: string`) and register it as `defaultError` in `@tanstack/react-query`.

```ts
import '@tanstack/react-query';

export class HttpError extends Error {
  constructor(public readonly status: number, message: string) {
    super(message);
  }
}

declare module '@tanstack/react-query' {
  interface Register {
    defaultError: HttpError;
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Use `select` to Extract a Single Field</summary>

Write a hook using `select` to return only the user's `email` string from a `{ id, name, email }` query.

```ts
import { useQuery } from '@tanstack/react-query';

interface User { id: string; name: string; email: string }

export function useUserEmail(id: string, getUser: (id: string) => Promise<User>) {
  return useQuery({
    queryKey: ['users', id] as const,
    queryFn: () => getUser(id),
    select: (user) => user.email,
  });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Generic `select` Wrapper Hook</summary>

Write `useProjectsQuery<TData = Project[]>(api, select?)` preserving full inference for both default (`Project[]`) and custom `select` return types.

```ts
import { useQuery, type UseQueryResult } from '@tanstack/react-query';

export interface Project { id: string; name: string; archived: boolean }

export function useProjectsQuery<TData = Project[]>(
  fetchProjects: () => Promise<Project[]>,
  select?: (projects: Project[]) => TData,
): UseQueryResult<TData> {
  return useQuery({
    queryKey: ['projects'] as const,
    queryFn: fetchProjects,
    select,
  });
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Normalize Unknown Errors to `HttpError` in `api/`</summary>

Write a `safeFetchJson<T>(url)` helper in `api/` that guarantees any network or HTTP failure throws an `HttpError`.

```ts
export class HttpError extends Error {
  constructor(public readonly status: number, message: string) {
    super(message);
  }
}

export async function safeFetchJson<T>(url: string, signal?: AbortSignal): Promise<T> {
  try {
    const res = await fetch(url, { signal });
    if (!res.ok) throw new HttpError(res.status, `HTTP ${res.status}`);
    return (await res.json()) as T;
  } catch (err) {
    if (err instanceof HttpError) throw err;
    throw new HttpError(0, err instanceof Error ? err.message : 'Network failure');
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Prove `select` Prevents Re-Renders on Unrelated Cache Updates</summary>

Write a Vitest test showing a component/hook with `select: (u) => u.role` does not re-render when `u.name` changes via `queryClient.setQueryData`.

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { act, renderHook } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it } from 'vitest';

it('skips re-render when selected primitive is unchanged', () => {
  const qc = new QueryClient();
  qc.setQueryData(['user'], { name: 'Alice', role: 'admin' });
  let renders = 0;

  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );

  const { result } = renderHook(
    () => {
      renders += 1;
      return useQuery({
        queryKey: ['user'],
        queryFn: async () => ({ name: 'Alice', role: 'admin' }),
        select: (u) => u.role,
        staleTime: Infinity,
      });
    },
    { wrapper },
  );

  expect(result.current.data).toBe('admin');
  const initialRenders = renders;

  act(() => {
    qc.setQueryData(['user'], { name: 'Alice Renamed', role: 'admin' });
  });

  expect(renders).toBe(initialRenders);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Design an Engine-Agnostic `ui/` + `api/` Adapter</summary>

Given an `OrderSummaryView` (`ui/`), show how `useOrderSummaryViewModel` (`model/`) could be backed by SWR without changing `OrderSummaryView` or `OrderApiClient`.

```tsx
// ui/OrderSummaryView.tsx (Zero changes needed when swapping TanStack Query <-> SWR)
export function OrderSummaryView({ total, isLoading }: { total: number; isLoading: boolean }) {
  return isLoading ? <span role="status">Loading...</span> : <strong>${total}</strong>;
}

// model/useOrderSummarySWR.ts (Alternative adapter using SWR)
// import useSWR from 'swr';
// export function useOrderSummaryViewModel(api: { getTotal: () => Promise<number> }) {
//   const { data, isLoading } = useSWR('order-total', api.getTotal);
//   return { total: data ?? 0, isLoading };
// }
```
</details>

---

**Navigation:** [← Previous: Global Cache Events & Meta](./26-global-cache-events-and-meta.md) | [Module Index](./README.md) | Next: —
