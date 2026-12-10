# TanStack Query v5 Cheatsheet

> **Version baseline:** `@tanstack/react-query` v5.108.x | **Layer:** `api/` (key factories + `queryOptions`) & `model/` (`useQuery` / `useMutation`) — NEVER `ui/`

---

## 1. Query Key Factory & `queryOptions()` (`api/` Layer)

Co-locating `queryKey` and `queryFn` with `queryOptions()` gives full type inference across `useQuery`, `useSuspenseQuery`, `prefetchQuery`, and `getQueryData`.

```ts
// features/todos/api/todoQueries.ts
import { queryOptions } from '@tanstack/react-query';
import type { TodoApiClient } from './todoApi';

export const todoKeys = {
  all: ['todos'] as const,
  lists: () => [...todoKeys.all, 'list'] as const,
  list: (status: 'all' | 'active') => [...todoKeys.lists(), { status }] as const,
  detail: (id: string) => [...todoKeys.all, 'detail', id] as const,
};

export const todoQueries = {
  list: (client: TodoApiClient, status: 'all' | 'active') =>
    queryOptions({
      queryKey: todoKeys.list(status),
      queryFn: ({ signal }) => client.listTodos(status, signal),
      staleTime: 1000 * 60 * 5,  // 5 min fresh
      gcTime: 1000 * 60 * 30,    // 30 min cache retention (replaces cacheTime)
    }),
  detail: (client: TodoApiClient, id: string) =>
    queryOptions({
      queryKey: todoKeys.detail(id),
      queryFn: ({ signal }) => client.getTodo(id, signal),
    }),
};
```

---

## 2. `useQuery`, `useSuspenseQuery` & Pagination (`model/` Layer)

```tsx
import { keepPreviousData, useInfiniteQuery, useQuery, useSuspenseQuery } from '@tanstack/react-query';
import { todoQueries } from '../api/todoQueries';

// Standard query with v5 placeholderData
const { data, isPending, isError, error } = useQuery({
  ...todoQueries.list(client, status),
  placeholderData: keepPreviousData,
});

// React 19 Suspense Query (data is guaranteed non-undefined!)
const { data: todo } = useSuspenseQuery(todoQueries.detail(client, id));

// Infinite Query (v5 requires initialPageParam)
const infinite = useInfiniteQuery({
  queryKey: ['feed'],
  queryFn: ({ pageParam }) => client.getFeed(pageParam),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
});
```

---

## 3. Mutations & Optimistic Cache Updates

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { todoKeys } from '../api/todoQueries';
import type { Todo } from '../domain/todo';

export function useToggleTodoMutation(client: TodoApiClient) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: string) => client.toggleTodo(id),
    onMutate: async (id) => {
      await queryClient.cancelQueries({ queryKey: todoKeys.lists() });
      const previous = queryClient.getQueryData<Todo[]>(todoKeys.list('all'));

      queryClient.setQueryData<Todo[]>(todoKeys.list('all'), (old) =>
        old?.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t))
      );
      return { previous };
    },
    onError: (_err, _id, ctx) => {
      if (ctx?.previous) {
        queryClient.setQueryData(todoKeys.list('all'), ctx.previous);
      }
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

---

## 4. Layer Separation & v4 -> v5 Breaking Changes

- **Architecture Rule:** `ui/` components NEVER call `useQuery` or `useMutation`. `model/useTodosViewModel.ts` calls `useQuery` and passes plain `{ todos, isPending, errorMessage, onToggle }` props to `ui/TodoListView.tsx`.

| v4 Pattern | v5.108+ Replacement |
| :--- | :--- |
| `useQuery(key, fn, opts)` | Single object: `useQuery({ queryKey, queryFn, ...opts })` |
| `cacheTime` | `gcTime` |
| `keepPreviousData: true` | `placeholderData: keepPreviousData` |
| `suspense: true` | `useSuspenseQuery(...)` |
| `isLoading` (for no data yet) | `isPending` (`isLoading` = `isPending && isFetching`) |

---

**Navigation:** [← Previous: React Router v8 & URL State](./03-react-router.md) | [Module Index](./README.md) | [Next: Forms with RHF & Zod →](./05-forms-rhf-zod.md)
