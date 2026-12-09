# 12 — Server State & Asynchronous Data Caching

This module covers the architecture and lifecycle of server state in React applications. Understanding why server state differs fundamentally from client state, eliminating `useEffect` fetching bugs, and mastering the industry standard caching engine: TanStack Query v5 (React Query), including Suspense integration, query key factories, optimistic rollbacks, cursor pagination, and SSR dehydration.

---

## What you'll be able to do after this module

- **Distinguish Server State from Client State**: Understand that server state is remotely persisted, asynchronously retrieved, shared across multiple clients, and potentially stale.
- **Eliminate `useEffect` Fetching Pitfalls**: Replace fragile `useEffect` data fetching patterns with battle-tested asynchronous caching engines.
- **Master TanStack Query v5 Core**: Configure `QueryClient`, understand query lifecycles (`pending`, `success`, `error`), and master `staleTime` vs `gcTime`.
- **Implement Optimistic Mutations**: Update local cache instantly during user actions, snapshot previous data, and execute automatic rollbacks if the network fails.
- **Build Infinite Feeds & Pagination**: Implement cursor-based and offset pagination using `useInfiniteQuery` with virtualized viewports.
- **Adopt Suspense-First Architecture**: Use `useSuspenseQuery` with React 19 `<Suspense>` and `<QueryErrorResetBoundary>` for guaranteed non-null `data` types.
- **Implement SSR Dehydration & Hydration**: Prefetch data on Node servers using request-scoped `QueryClient` instances, eliminating double-fetching during client hydration.

---

## Module Syllabus

| # | Note | Description | Key Concept / Tool |
|---|------|-------------|:---:|
| 00 | [00-server-vs-client-state.md](./00-server-vs-client-state.md) | Differences between server state & client UI state, ownership, latency | Mental Models |
| 01 | [01-fetching-data.md](./01-fetching-data.md) | Primitive `useEffect` fetching, race conditions, cancellation cleanup | Anti-Patterns & Basics |
| 02 | [02-loading-and-error-states.md](./02-loading-and-error-states.md) | Tri-state fetching, skeletons, retry strategies, visual feedback | UX Architecture |
| 03 | [03-tanstack-query.md](./03-tanstack-query.md) | TanStack Query v5 setup, `QueryClientProvider`, `useQuery`, `useMutation` | TanStack Query v5 |
| 04 | [04-caching-and-synchronization.md](./04-caching-and-synchronization.md) | `staleTime` vs `gcTime`, active/inactive queries, automated revalidation | Cache Mechanics |
| 05 | [05-mutations.md](./05-mutations.md) | Server mutations, cache invalidation, post-mutation side effects | Mutations |
| 06 | [06-optimistic-updates.md](./06-optimistic-updates.md) | Instant UI updates, rollback snapshots in `onMutate`, error recovery | Optimistic UI |
| 07 | [07-pagination-and-infinite-queries.md](./07-pagination-and-infinite-queries.md) | Cursor pagination, `useInfiniteQuery`, page params, infinite lists | Pagination |
| 08 | [08-tanstack-query-v5-suspense.md](./08-tanstack-query-v5-suspense.md) | Type-safe `useSuspenseQuery`, query key factories, React 19 transitions | Suspense & Types |
| 09 | [09-ssr-hydration-prefetching.md](./09-ssr-hydration-prefetching.md) | `dehydrate`, `HydrationBoundary`, per-request QueryClients, streaming SSR | SSR & Hydration |
| 10 | [10-query-key-factories.md](./10-query-key-factories.md) | Hierarchical `queryKey` factories, prefix invalidation, stable key tuples | Key Architecture |
| 11 | [11-queryoptions-and-type-safe-reuse.md](./11-queryoptions-and-type-safe-reuse.md) | `queryOptions()`, `infiniteQueryOptions()`, sharing across hooks and loaders | Type-Safe Reuse |
| 12 | [12-select-and-data-shaping.md](./12-select-and-data-shaping.md) | Derived slices with `select`, structural sharing, memoized transformations | Data Shaping |
| 13 | [13-placeholderdata-initialdata-and-previous-data.md](./13-placeholderdata-initialdata-and-previous-data.md) | `initialData` vs `placeholderData`, `keepPreviousData`, cache seeding | Instant UI |
| 14 | [14-dependent-and-parallel-queries.md](./14-dependent-and-parallel-queries.md) | `enabled` waterfalls, `useQueries`, `combine`, parallel fan-out | Query Orchestration |
| 15 | [15-invalidation-vs-setquerydata-vs-refetch.md](./15-invalidation-vs-setquerydata-vs-refetch.md) | `invalidateQueries` vs `setQueryData` vs `refetchQueries` trade-offs | Cache Updates |
| 16 | [16-prefetching-and-route-loaders.md](./16-prefetching-and-route-loaders.md) | `prefetchQuery`, `ensureQueryData`, hover intent, router loader integration | Prefetching |
| 17 | [17-errors-and-retries.md](./17-errors-and-retries.md) | Exponential backoff, `retry` predicates, `throwOnError`, `<QueryErrorResetBoundary>` | Resilience |
| 18 | [18-cancellation-and-abortsignal.md](./18-cancellation-and-abortsignal.md) | `AbortSignal` propagation, `cancelQueries`, race-free unmounts | Cancellation |
| 19 | [19-polling-and-realtime-with-the-query-cache.md](./19-polling-and-realtime-with-the-query-cache.md) | `refetchInterval`, WebSocket/SSE cache patching via `setQueryData` | Realtime Sync |
| 20 | [20-offline-networkmode-and-persistence.md](./20-offline-networkmode-and-persistence.md) | `networkMode`, paused mutations, `PersistQueryClientProvider`, dehydration | Offline & Storage |
| 21 | [21-devtools-and-debugging.md](./21-devtools-and-debugging.md) | `@tanstack/react-query-devtools`, lazy prod inspector, cache states, observer counts | Debugging |
| 22 | [22-testing-queries-and-mutations.md](./22-testing-queries-and-mutations.md) | Per-test `QueryClient`, fake `ApiClient`, MSW v2, `renderHook`, props-only `ui/` tests | Testing |
| 23 | [23-query-hooks-layering.md](./23-query-hooks-layering.md) | `domain/` -> `api/` -> `queryOptions` -> `model/` view-models -> pure `ui/` | Architecture |
| 24 | [24-server-state-anti-patterns.md](./24-server-state-anti-patterns.md) | `useState`/Zustand mirrors, unstable keys, `ui/` calling `useQuery`, in-place sorts | Anti-Patterns |
| 25 | [25-migrating-v4-to-v5.md](./25-migrating-v4-to-v5.md) | Single-object API, `gcTime`, `isPending`, `useSuspenseQuery`, `throwOnError`, codemods | Migration |
| 26 | [26-global-cache-events-and-meta.md](./26-global-cache-events-and-meta.md) | `QueryCache`/`MutationCache` global `onError`, typed `meta`, `Notifier` port | Global Events |
| 27 | [27-typing-errors-select-and-rtk-swr-comparison.md](./27-typing-errors-select-and-rtk-swr-comparison.md) | `Register` `defaultError`, `select` generics, TanStack Query vs RTK Query vs SWR | Types & Comparison |

---

## Architectural Comparison: Cache Lifetime Rules

| Property | Default Value | Meaning | What happens when it expires? |
| :--- | :--- | :--- | :--- |
| **`staleTime`** | `0` ms | How long data is considered "fresh". | Query data is marked "stale"; refetched on window focus or remount. |
| **`gcTime`** | `5 * 60 * 1000` (5 mins) | How long inactive query data stays in memory. | Query is garbage collected; next mount must fetch from scratch. |

---

## Boundary with Other Modules

- **Network Layer**: Read [`11-api-integration/`](../11-api-integration/README.md) for configuring HTTP clients, interceptors, and PKCE tokens.
- **Client State**: Read [`13-state-management/`](../13-state-management/README.md) for client-only UI state (Zustand, Jotai).
- **React 19 Actions**: Read [`06-forms/07-react-19-form-actions.md`](../06-forms/07-react-19-form-actions.md) for comparing native React actions with TanStack mutations.

---
