# TanStack Query — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, `@tanstack/react-query` v5.108, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: TanStack Query v5 removed `cacheTime` (now `gcTime`), removed `suspense: true` on `useQuery` (use `useSuspenseQuery`), and enforces single-object arguments.

> Server-state management in v5: `staleTime` vs `gcTime`, `queryOptions` + key factories in `api/`, `useSuspenseQuery`, optimistic mutations with rollback, `placeholderData: keepPreviousData`, and `api/` → `model/` → `ui/` separation.

---

## Question 1: What is the exact difference between `staleTime` and `gcTime` in TanStack Query v5?

### Core Definitions
- **`staleTime` (Freshness Window)**: How long (ms) fetched data is considered *fresh*. While fresh, new mounts or window focuses read directly from cache **with zero network request**. Default: `0` (immediately stale).
- **`gcTime` (Garbage Collection / Cache Retention — formerly `cacheTime`)**: How long unused/unmounted query data stays in memory after the **last active observer unmounts**. Once expired, the cache entry is deleted. Default: `5 * 60 * 1000` (5 minutes).

### Timeline Example (`staleTime = 10_000`, `gcTime = 60_000`)
- **$t = 5\text{s}$**: Component remounts → cache is *fresh* → instant return, no fetch.
- **$t = 15\text{s}$**: Component remounts → cache is *stale* → returns cached data immediately (stale-while-revalidate) AND triggers background refetch.
- **$t = 30\text{s}$**: Last subscriber unmounts → `gcTime` timer starts.
- **$t = 95\text{s}$**: Unmounted > 60s → cache entry is garbage collected.

---

## Question 2: How do you structure `queryKey` factories and `queryOptions` in the `api/` layer?

### Centralized `queryOptions` (v5 Best Practice)
In v5, `queryOptions()` lets you share exact `queryKey` + `queryFn` + TypeScript inference across `useQuery`, `useSuspenseQuery`, `prefetchQuery`, and `getQueryData`:

```ts
// api/todoQueries.ts (api/ layer — zero React components)
import { queryOptions } from '@tanstack/react-query';
import type { TodoApi } from './todoApi';

export const todoKeys = {
  all: ['todos'] as const,
  list: (filter: 'all' | 'active') => ['todos', 'list', filter] as const,
};

export const todoListOptions = (api: TodoApi, filter: 'all' | 'active') =>
  queryOptions({
    queryKey: todoKeys.list(filter),
    queryFn: ({ signal }) => api.listTodos(filter, { signal }),
    staleTime: 30_000,
  });
```

Notice `{ signal }` is forwarded to `fetch` so TanStack Query automatically cancels in-flight requests when a query key changes or unmounts.

---

## Question 3: How do you implement safe Optimistic Updates with automatic rollback in TanStack Query v5?

```ts
// model/useToggleTodoMutation.ts (model/ layer — NEVER ui/)
import { useMutation, useQueryClient } from '@tanstack/react-query';
import type { TodoApi } from '../api/todoApi';
import { todoKeys } from '../api/todoQueries';
import type { Todo } from '../domain/todo';

export function useToggleTodoMutation(api: TodoApi, filter: 'all' | 'active') {
  const queryClient = useQueryClient();
  const listKey = todoKeys.list(filter);

  return useMutation({
    mutationFn: (todoId: string) => api.toggleTodo(todoId),
    onMutate: async (todoId) => {
      // 1. Cancel outgoing refetches so they don't overwrite optimistic state
      await queryClient.cancelQueries({ queryKey: listKey });

      // 2. Snapshot previous cache value
      const previous = queryClient.getQueryData<Todo[]>(listKey);

      // 3. Optimistically update cache
      queryClient.setQueryData<Todo[]>(listKey, (old = []) =>
        old.map((t) => (t.id === todoId ? { ...t, completed: !t.completed } : t)),
      );

      return { previous };
    },
    onError: (_err, _todoId, context) => {
      // 4. Rollback on failure
      if (context?.previous) {
        queryClient.setQueryData(listKey, context.previous);
      }
    },
    onSettled: () => {
      // 5. Re-sync with server truth
      queryClient.invalidateQueries({ queryKey: todoKeys.all });
    },
  });
}
```

---

## Question 4: How did Suspense integration change in v5 (`useSuspenseQuery`), and how do you avoid Suspense waterfalls?

### `useSuspenseQuery` Guarantees Non-Nullable `data`
In v4, `useQuery(..., { suspense: true })` still typed `data` as `T | undefined`. In v5:
- `useSuspenseQuery` guarantees `data: T` (never `undefined`).
- `enabled` is disallowed on `useSuspenseQuery` because conditional fetching conflicts with guaranteed data.

### Avoiding Sequential Suspense Waterfalls
If a component calls two `useSuspenseQuery` hooks sequentially, the first suspends before the second even starts!
**Fix**: Use `useSuspenseQueries` (plural) or prefetch both in a router loader via `queryClient.ensureQueryData(...)`.

---

## Question 5: How do `placeholderData: keepPreviousData` and layered `ui/` separation prevent pagination flicker?

### Smooth Pagination in `model/` → Pure Props in `ui/`
In v5, `keepPreviousData: true` was replaced by `placeholderData: keepPreviousData` (imported from `@tanstack/react-query`).

```ts
// model/useOrdersViewModel.ts (model/ layer)
import { keepPreviousData, useQuery } from '@tanstack/react-query';
import { useState } from 'react';
import type { OrderApi } from '../api/orderApi';
import { orderPageOptions } from '../api/orderQueries';

export function useOrdersViewModel(api: OrderApi) {
  const [page, setPage] = useState(1);
  const query = useQuery({
    ...orderPageOptions(api, page),
    placeholderData: keepPreviousData,
  });

  return {
    orders: query.data?.items ?? [],
    page,
    isDimmed: query.isPlaceholderData,
    isInitialLoading: query.isPending,
    onNextPage: () => setPage((p) => p + 1),
  };
}
```

The `ui/OrdersTable.tsx` component receives `{ orders, isDimmed, isInitialLoading, onNextPage }` as plain props—never importing `@tanstack/react-query`.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: What is the difference between `isPending` and `isFetching` in TanStack Query v5?</summary>

`isPending` (renamed from v4's `isLoading` for no-data status) means **the cache has no data yet**. `isFetching` means **any network request is currently in flight** (including background refetches while stale data is already displayed).

</details>

<details>
<summary>Trap 2: Why did v5 remove `onSuccess` / `onError` callbacks from `useQuery`?</summary>

They fired per-observer (if 3 components used the same query, `onSuccess` ran 3 times) and encouraged syncing server state into `useState` or Zustand. Side effects belong in `QueryCache` / `MutationCache` global callbacks or `useMutation`.

</details>

---

**Navigation:** [← Previous: React Router](./06-react-router.md) | [Module Index](./README.md) | [Next: Testing & Debugging →](./08-testing.md)
