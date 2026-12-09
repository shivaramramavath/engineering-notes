# `queryOptions` and Type-Safe Reuse

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `queryOptions` and `infiniteQueryOptions` are zero-overhead identity functions at runtime that carry compile-time `DataTag` types; Vite 8 tree-shakes unused definitions.

---

## 1. Concept Overview

Before TanStack Query v5, sharing a query between `useQuery`, `useSuspenseQuery`, `prefetchQuery`, `ensureQueryData`, and `queryClient.getQueryData` meant either duplicating `{ queryKey, queryFn }` objects or losing TypeScript inference on `getQueryData(key)`.

TanStack Query v5 introduced **`queryOptions()`** and **`infiniteQueryOptions()`** to co-locate `queryKey`, `queryFn`, `staleTime`, and type tags in a single source of truth inside `api/`:

```mermaid
flowchart LR
    QO["api/ userQueries.ts<br/>queryOptions({ queryKey, queryFn })"]
    UQ["model/ useQuery(opts)"]
    USQ["model/ useSuspenseQuery(opts)"]
    PF["app/ queryClient.prefetchQuery(opts)"]
    GQD["model/ queryClient.getQueryData(opts.queryKey)<br/>Inferred as User | undefined!"]

    QO --> UQ
    QO --> USQ
    QO --> PF
    QO --> GQD
```

Because `queryOptions()` tags `queryKey` with `DataTag<TQueryKey, TQueryFnData>`, calling `queryClient.getQueryData(opts.queryKey)` or `setQueryData(opts.queryKey, ...)` automatically infers `User` without manual generic parameters! In our layered architecture, `queryOptions` live in `api/`, `model/` consumes them, and **`ui/` never imports them**. See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

1. **Identity at Runtime, Type-Safe at Compile Time**: `queryOptions(obj)` returns `obj` unchanged at runtime, while attaching `DataTag<TQueryKey, TQueryFnData, TError>` to `obj.queryKey`.
2. **Cross-API Compatibility**: The exact same `queryOptions(...)` object works seamlessly with:
   - `useQuery(opts)`
   - `useSuspenseQuery(opts)` (note: omit `enabled` if you want Suspense compatibility)
   - `useQueries({ queries: [opts1, opts2] })`
   - `queryClient.prefetchQuery(opts)` / `queryClient.ensureQueryData(opts)`
   - `queryClient.getQueryData(opts.queryKey)` / `queryClient.setQueryData(opts.queryKey, updater)`
3. **`infiniteQueryOptions()`**: The parallel helper for `useInfiniteQuery`, `useSuspenseInfiniteQuery`, and `prefetchInfiniteQuery`, preserving `InfiniteData<TPage, TPageParam>` on `getQueryData`.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | Factory functions returning `queryOptions(...)` run synchronously when passed to hooks or `queryClient` methods. |
| **Batching Semantics** | Spread overrides (`{ ...opts, select }`) preserve `DataTag` inference while customizing per-observer behavior. |
| **StrictMode Behavior** | Pure options objects are stateless and safe across StrictMode double-invocations. |
| **React Compiler Impact** | Auto-memoizes derived view-model values built from `queryOptions` results without manual `useMemo`. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — `queryOptions` and `infiniteQueryOptions`

```ts
// features/projects/domain/project.ts
export interface Project {
  readonly id: string;
  readonly name: string;
  readonly archived: boolean;
}

export interface ProjectPage {
  readonly items: readonly Project[];
  readonly nextCursor: string | null;
}
```

```ts
// features/projects/api/projectQueries.ts
import { infiniteQueryOptions, queryOptions } from '@tanstack/react-query';
import type { Project, ProjectPage } from '../domain/project';

export interface ProjectApiClient {
  getById(id: string, signal?: AbortSignal): Promise<Project>;
  listCursor(cursor: string | null, signal?: AbortSignal): Promise<ProjectPage>;
}

export const projectKeys = {
  all: ['projects'] as const,
  detail: (id: string) => [...projectKeys.all, 'detail', id] as const,
  feed: () => [...projectKeys.all, 'feed'] as const,
};

export const projectQueries = {
  detail: (client: ProjectApiClient, id: string) =>
    queryOptions({
      queryKey: projectKeys.detail(id),
      queryFn: ({ signal }) => client.getById(id, signal),
      staleTime: 60_000,
    }),
  feed: (client: ProjectApiClient) =>
    infiniteQueryOptions({
      queryKey: projectKeys.feed(),
      queryFn: ({ pageParam, signal }) => client.listCursor(pageParam, signal),
      initialPageParam: null as string | null,
      getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
      staleTime: 30_000,
    }),
};
```

### Layer 2: `model/` — Reusing One Definition Across Hook, Loader, and Cache Patch

```ts
// features/projects/model/useProjectDetailViewModel.ts
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { projectQueries, type ProjectApiClient } from '../api/projectQueries';

export function useProjectDetailViewModel(client: ProjectApiClient, projectId: string) {
  const queryClient = useQueryClient();
  const detailOpts = projectQueries.detail(client, projectId);
  const query = useQuery(detailOpts);

  const renameInCache = (nextName: string) => {
    // TypeScript infers `old` as `Project | undefined` automatically via DataTag!
    queryClient.setQueryData(detailOpts.queryKey, (old) =>
      old ? { ...old, name: nextName } : old,
    );
  };

  const prefetchSibling = (siblingId: string) => {
    void queryClient.prefetchQuery(projectQueries.detail(client, siblingId));
  };

  return {
    project: query.data ?? null,
    isLoading: query.isPending,
    isError: query.isError,
    renameInCache,
    prefetchSibling,
  };
}
```

### Layer 3: `ui/` — Pure Presentational Component

```tsx
// features/projects/ui/ProjectDetailView.tsx
import type { Project } from '../domain/project';

interface ProjectDetailViewProps {
  project: Project | null;
  isLoading: boolean;
  isError: boolean;
  onPrefetchSibling: (id: string) => void;
}

export function ProjectDetailView({
  project,
  isLoading,
  isError,
  onPrefetchSibling,
}: ProjectDetailViewProps) {
  if (isLoading) return <p role="status">Loading project…</p>;
  if (isError || !project) return <p role="alert">Project unavailable.</p>;

  return (
    <section className="p-4 border rounded">
      <h2 className="text-xl font-bold">{project.name}</h2>
      <a
        href="/projects/next"
        onMouseEnter={() => onPrefetchSibling('next')}
        onFocus={() => onPrefetchSibling('next')}
      >
        Next project
      </a>
    </section>
  );
}
```

```text
Output:
- queryClient.getQueryData(projectQueries.detail(client, 'p1').queryKey) -> typed as Project | undefined.
- Zero manual <Project> generics needed in model/ or route loaders.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Plain object `{ queryKey, queryFn }` without `queryOptions()`** | Loses `DataTag` inference on `getQueryData` and `ensureQueryData`. | Always wrap shared definitions in `queryOptions()` or `infiniteQueryOptions()`. |
| **Hardcoding `enabled` inside shared `queryOptions()`** | Breaks `useSuspenseQuery(opts)` because Suspense hooks forbid `enabled`. | Keep `enabled` out of `api/` `queryOptions`; add it in `model/` (`{ ...opts, enabled }`). |
| **Mutating or omitting `signal` in `queryFn`** | Prevents TanStack Query from aborting stale fetches on unmount/key change. | Always forward `({ signal }) => client.getById(id, signal)`. |
| **Calling `queryClient.setQueryData<Project>(...)` manually** | Duplicates type annotations that can drift from `queryFn` return type. | Pass `opts.queryKey` so `DataTag` infers `TData` automatically. |
| **Importing `projectQueries` inside `ui/`** | Couples presentational components to `@tanstack/react-query`. | Consume `projectQueries` in `model/` and `app/` loaders only. |
| **Creating `queryOptions` with unstable inline closures** | Re-creating `select` or callbacks unnecessarily if not careful. | Define `queryOptions` cleanly in `api/` and pass `ApiClient` port. |

---

## 5. React Internals: Beneath the Abstraction

TypeScript's `queryOptions` uses a branded symbol (`dataTagSymbol`) on the `queryKey` type (`DataTag<TQueryKey, TData, TError>`). At runtime, `queryOptions(options)` simply returns `options`—zero wrapper objects, zero proxies. When `useQuery`, `useSuspenseQuery`, or `queryClient.getQueryData(opts.queryKey)` inspects the key's type, TypeScript extracts `TData` and `TError` from the phantom brand, guaranteeing type synchronization between the fetcher and every cache consumer.

---

## 6. Performance, Bundling & React Compiler

- **Zero Runtime Cost**: `queryOptions` compiles down to returning its argument, adding ~0 bytes of overhead.
- **Per-Observer `select` Composition**: Share one `projectQueries.detail(client, id)` cache entry across 5 components while each `model/` hook spreads `{ ...projectQueries.detail(client, id), select: (p) => p.name }` so components only re-render when their selected slice changes (see [12-select-and-data-shaping.md](./12-select-and-data-shaping.md)).

---

## 7. Accessibility (a11y) & Usability

- **Consistent Loading & Prefetching**: Reusing `queryOptions` in both `onFocus`/`onMouseEnter` prefetchers and route loaders ensures keyboard and pointer users experience instant transitions with zero duplicate network stalls.

---

## 8. Testing & Verification Patterns

```ts
// features/projects/model/useProjectDetailViewModel.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import type { ProjectApiClient } from '../api/projectQueries';
import { useProjectDetailViewModel } from './useProjectDetailViewModel';

describe('useProjectDetailViewModel', () => {
  it('fetches project and updates cache via typed setQueryData', async () => {
    const fakeClient: ProjectApiClient = {
      getById: vi.fn().mockResolvedValue({ id: 'p1', name: 'Alpha', archived: false }),
      listCursor: vi.fn(),
    };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useProjectDetailViewModel(fakeClient, 'p1'), { wrapper });
    await waitFor(() => expect(result.current.project?.name).toBe('Alpha'));

    act(() => result.current.renameInCache('Beta'));
    expect(result.current.project?.name).toBe('Beta');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v4** | Manual custom wrapper hooks (`useProjectQuery`) required to share options. | Could not easily reuse in route loaders or `useQueries`. |
| **React 18 + TQ v5** | `queryOptions()` and `infiniteQueryOptions()` introduced. | Replace custom `use*Query` wrappers in `api/` with `queryOptions()` factories. |
| **React 19 + TQ v5.108** | Full `DataTag` inference with TypeScript 7 + React Compiler 1.0. | Keep `queryOptions` in `api/`; compose with `useQuery` / `useSuspenseQuery` in `model/`. |

---

## 10. Security & Hardening

- **Validate DTOs Inside `queryFn`**: Parse API responses with Zod (from `domain/`) inside `queryOptions.queryFn` so `DataTag` reflects validated domain types rather than untrusted `any` JSON.

---

## 11. Real-World Case Study

A team migrating from React Router v6 to loader-based prefetching + `useSuspenseQuery` previously maintained separate `fetchUser()` calls in loaders and `useUserQuery()` hooks in components. Consolidating into `userQueries.detail(client, id)` with `queryOptions()` allowed loaders (`queryClient.ensureQueryData`), components (`useSuspenseQuery`), and optimistic mutations (`setQueryData`) to share one contract—eliminating 12 type mismatches during a TypeScript strict-mode upgrade.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does `queryOptions()` solve in TanStack Query v5?</summary>

It creates a single, type-safe definition for `queryKey` and `queryFn` that can be passed directly to `useQuery`, `useSuspenseQuery`, `useQueries`, `prefetchQuery`, `ensureQueryData`, and `getQueryData` while preserving full TypeScript inference.
</details>

<details>
<summary>2. How does `queryOptions()` enable type inference in `queryClient.getQueryData()`?</summary>

It attaches a compile-time `DataTag` brand to the `queryKey` type, encoding the `queryFn` return type (`TData`) and error type (`TError`) so `getQueryData(opts.queryKey)` infers `TData | undefined` automatically.
</details>

<details>
<summary>3. Does `queryOptions()` add runtime overhead?</summary>

No. At runtime, `queryOptions(obj)` is an identity function that returns `obj` directly.
</details>

<details>
<summary>4. Why shouldn't you put `enabled` inside a shared `queryOptions()` meant for Suspense?</summary>

`useSuspenseQuery` does not accept `enabled`. Keep shared `queryOptions` free of `enabled`, and spread `{ ...opts, enabled: Boolean(id) }` only inside `useQuery` call sites in `model/`.
</details>

<details>
<summary>5. What is `infiniteQueryOptions()` used for?</summary>

It is the infinite-query counterpart to `queryOptions()`, typing `initialPageParam`, `getNextPageParam`, and `InfiniteData<TPage, TPageParam>` across `useInfiniteQuery`, `useSuspenseInfiniteQuery`, and `prefetchInfiniteQuery`.
</details>

<details>
<summary>6. Can you override `select` or `staleTime` when consuming a `queryOptions` object?</summary>

Yes. Spread it in `model/`: `useQuery({ ...projectQueries.detail(client, id), select: (p) => p.name })`.
</details>

<details>
<summary>7. Why is `queryOptions()` preferred over custom `useProjectQuery()` wrapper hooks?</summary>

Hooks can only run inside React components, whereas `queryOptions()` objects work inside hooks, event handlers (`prefetchQuery`), route loaders (`ensureQueryData`), SSR handlers, and `useQueries` arrays.
</details>

<details>
<summary>8. Which layer should export `queryOptions()` factories?</summary>

`api/`. It pairs the `ApiClient` interface and `queryKeys` with cache defaults, while `model/` and `app/` loaders consume them and `ui/` stays pure.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a Custom Hook into `queryOptions`</summary>

Refactor a `useTodoQuery(id)` hook into a reusable `todoQueries.detail(client, id)` factory.

```ts
import { queryOptions } from '@tanstack/react-query';

export interface Todo { id: string; title: string; done: boolean }
export interface TodoApi { getById(id: string, signal?: AbortSignal): Promise<Todo> }

export const todoQueries = {
  detail: (client: TodoApi, id: string) =>
    queryOptions({
      queryKey: ['todos', 'detail', id] as const,
      queryFn: ({ signal }) => client.getById(id, signal),
    }),
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Read Cached Data Without Explicit Generics</summary>

Use `todoQueries.detail(client, '1').queryKey` with `queryClient.getQueryData` and observe inferred `Todo | undefined`.

```ts
import type { QueryClient } from '@tanstack/react-query';
import { todoQueries, type TodoApi } from './todoQueries';

export function getCachedTodoTitle(qc: QueryClient, client: TodoApi, id: string): string | undefined {
  const cached = qc.getQueryData(todoQueries.detail(client, id).queryKey);
  return cached?.title; // `cached` is inferred as Todo | undefined
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Combine `queryOptions` in `useQueries`</summary>

Fetch multiple project details in parallel in `model/` using `useQueries`.

```ts
import { useQueries } from '@tanstack/react-query';
import { projectQueries, type ProjectApiClient } from '../api/projectQueries';

export function useProjectsByIds(client: ProjectApiClient, ids: readonly string[]) {
  return useQueries({
    queries: ids.map((id) => projectQueries.detail(client, id)),
  });
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `infiniteQueryOptions` with `useSuspenseInfiniteQuery`</summary>

Reuse `projectQueries.feed(client)` in a Suspense-enabled `model/` hook.

```ts
import { useSuspenseInfiniteQuery } from '@tanstack/react-query';
import { projectQueries, type ProjectApiClient } from '../api/projectQueries';

export function useProjectFeedSuspense(client: ProjectApiClient) {
  const query = useSuspenseInfiniteQuery(projectQueries.feed(client));
  return {
    projects: query.data.pages.flatMap((p) => p.items),
    hasNextPage: query.hasNextPage,
    fetchNextPage: () => query.fetchNextPage(),
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Validate Response with Zod Inside `queryOptions`</summary>

Parse the raw HTTP response inside `queryFn` using Zod so `DataTag` guarantees validated domain data.

```ts
import { queryOptions } from '@tanstack/react-query';
import { z } from 'zod';

const UserSchema = z.object({ id: z.string(), name: z.string() });
export type ValidatedUser = z.infer<typeof UserSchema>;

export const validatedUserOptions = (fetcher: (id: string, signal?: AbortSignal) => Promise<unknown>, id: string) =>
  queryOptions({
    queryKey: ['users', 'validated', id] as const,
    queryFn: async ({ signal }) => UserSchema.parse(await fetcher(id, signal)),
  });
```
</details>

<details>
<summary>Exercise 6 (Hard): Conditional `useQuery` Extending a Suspense-Safe `queryOptions`</summary>

Extend `projectQueries.detail` with `enabled: Boolean(projectId)` in `model/` without polluting the shared `api/` factory.

```ts
import { useQuery } from '@tanstack/react-query';
import { projectQueries, type ProjectApiClient } from '../api/projectQueries';

export function useOptionalProject(client: ProjectApiClient, projectId: string | null) {
  return useQuery({
    ...projectQueries.detail(client, projectId ?? ''),
    enabled: Boolean(projectId),
  });
}
```
</details>

---

**Navigation:** [← Previous: Query Key Factories](./10-query-key-factories.md) | [Module Index](./README.md) | [Next: select and Data Shaping →](./12-select-and-data-shaping.md)
