# TanStack Query (`@tanstack/react-query`)

- **Category**: Server State & Caching
- **Package**: `@tanstack/react-query` (with `@tanstack/react-query-devtools`)
- **Version tested**: `5.108.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `api/` (`queryKeys` + `queryOptions`) + `model/` (`useQuery` / `useSuspenseQuery` / `useMutation`) — NEVER in `ui/`

---

## 1. Purpose & When to Use (and Not Use)

TanStack Query v5 manages **server state** — remote, asynchronous, shared data owned by a backend. It provides request deduplication, background refetching (`staleTime`), garbage collection (`gcTime`, replacing v4 `cacheTime`), optimistic updates, pagination (`placeholderData: keepPreviousData`), and first-class React Suspense (`useSuspenseQuery`).

**Use `@tanstack/react-query` when:**
- Fetching, caching, invalidating, or mutating REST/GraphQL server data in client-rendered or hybrid React apps.
- You need optimistic UI rollbacks, infinite scroll (`useInfiniteQuery`), or route-loader preloading (`queryClient.ensureQueryData`).

**Do NOT use `@tanstack/react-query` when:**
- Managing pure client-only UI/session state (sidebar open, multi-step wizard drafts, theme) — use **Zustand** or **nuqs** (URL state).
- You are tempted to copy `useQuery().data` into a Zustand or Redux store — TanStack Query *is* your server-state cache.
- You are tempted to call `useQuery` or `useMutation` inside a `ui/` component — keep queries in `model/` and `queryOptions` in `api/`.

---

## 2. Installation & Setup

```bash
npm install @tanstack/react-query
npm install -D @tanstack/react-query-devtools
```

Create `QueryClient` inside `useState(() => new QueryClient(...))` in your app root provider so it is never recreated on re-renders or shared across SSR requests:

```tsx
// app/QueryProvider.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { useState, type ReactNode } from 'react';

export function QueryProvider({ children }: { children: ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60_000, // 1 minute fresh
            gcTime: 5 * 60_000, // 5 minutes inactive cache retention
            retry: 1,
          },
        },
      }),
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

---

## 3. Minimal Layered Example

Define `ApiClient`, `queryKeys`, and `queryOptions` in `api/`, compose `useQuery` + `useMutation` in `model/`, and keep `ui/` 100% props-only:

```ts
// features/users/api/userQueries.ts
import { queryOptions } from '@tanstack/react-query';

export interface User {
  id: string;
  name: string;
}

export interface UserApiClient {
  listUsers(signal?: AbortSignal): Promise<User[]>;
  createUser(input: { name: string }): Promise<User>;
}

export const userKeys = {
  all: ['users'] as const,
  list: () => [...userKeys.all, 'list'] as const,
};

export function usersListQueryOptions(api: UserApiClient) {
  return queryOptions({
    queryKey: userKeys.list(),
    queryFn: ({ signal }) => api.listUsers(signal),
    staleTime: 60_000,
  });
}
```

```ts
// features/users/model/useUsersViewModel.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { userKeys, usersListQueryOptions, type UserApiClient } from '../api/userQueries';

export function useUsersViewModel(api: UserApiClient) {
  const queryClient = useQueryClient();
  const usersQuery = useQuery(usersListQueryOptions(api));

  const createMutation = useMutation({
    mutationFn: (name: string) => api.createUser({ name }),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: userKeys.all });
    },
  });

  return {
    users: usersQuery.data ?? [],
    isLoading: usersQuery.isPending,
    errorMessage: usersQuery.error instanceof Error ? usersQuery.error.message : null,
    isCreating: createMutation.isPending,
    onCreateUser: (name: string) => createMutation.mutate(name),
  };
}
```

```tsx
// features/users/ui/UsersListView.tsx
// Presentational UI ONLY — zero @tanstack/react-query imports
export interface UsersListViewProps {
  users: ReadonlyArray<{ id: string; name: string }>;
  isLoading: boolean;
  errorMessage: string | null;
  isCreating: boolean;
  onCreateUser: (name: string) => void;
}

export function UsersListView({
  users,
  isLoading,
  errorMessage,
  isCreating,
  onCreateUser,
}: UsersListViewProps) {
  if (isLoading) return <p role="status">Loading users...</p>;
  if (errorMessage) return <p role="alert" className="text-red-600">{errorMessage}</p>;

  return (
    <section className="space-y-3">
      <button
        type="button"
        disabled={isCreating}
        onClick={() => onCreateUser('New Member')}
        className="rounded bg-blue-600 px-3 py-1.5 text-sm text-white disabled:opacity-50"
      >
        {isCreating ? 'Adding...' : 'Add Member'}
      </button>
      <ul className="divide-y rounded border">
        {users.map((u) => (
          <li key={u.id} className="p-2 text-sm">{u.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `queryOptions({ queryKey, queryFn })` | Reusable, type-safe query descriptor | `api/` | Share across `useQuery`, `useSuspenseQuery`, and `ensureQueryData` |
| `useQuery(options)` | Subscribes to cached async query | `model/` | v5 requires single object arg; `isPending` replaces `isLoading` for initial load |
| `useSuspenseQuery(options)` | Suspense-enabled query | `model/` | Guarantees non-nullable `data: T` (replaces v4 `suspense: true`) |
| `useMutation({ mutationFn, onMutate })` | Server writes + optimistic rollback | `model/` | Cancel queries -> snapshot -> `setQueryData` -> rollback on error -> invalidate |
| `keepPreviousData` | Smooth pagination transitions | `api/` / `model/` | Pass as `placeholderData: keepPreviousData` (replaces v4 `keepPreviousData: true`) |
| `useQueryClient()` | Imperative cache invalidation/prefetch | `model/` | Pair with `queryKeys` factories |

---

## 5. Gotchas & Common Mistakes

- **Using v4 syntax (`cacheTime`, `suspense: true`, positional args):** Removed in v5. Use `gcTime`, `useSuspenseQuery()`, and single-object `{ queryKey, queryFn }`.
- **Instantiating `new QueryClient()` in component body without `useState`:** Wipes the entire cache on every parent re-render.
- **Hardcoding inline query keys (`['users', id]`):** Leads to missed invalidations. Centralize in `userKeys` factories in `api/`.
- **Calling `useQuery` directly inside `ui/`:** Forces every unit test and Storybook story to mount a `QueryClientProvider` and mock network calls.

---

## 6. Layer Fit & Replaceability

TanStack Query spans **`api/`** (`userKeys`, `queryOptions` wrapping an `ApiClient` interface) and **`model/`** (`useQuery`, `useSuspenseQuery`, `useMutation` inside `use*ViewModel`). `ui/` components only receive `{ users, isLoading, errorMessage, onCreateUser }`. This separation lets you test `ui/` with plain props, test `model/` with an in-memory `FakeApiClient`, and test `api/` with MSW.

---

## 7. Official Links & Further Reading

- [Official Docs (tanstack.com/query)](https://tanstack.com/query/latest)
- Deep dive in this track: [Server State](../12-server-state/README.md) & [API Integration](../11-api-integration/README.md)
