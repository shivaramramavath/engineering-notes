# Pagination and Infinite Queries

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes flattened page arrays and pagination callbacks; Vite 8 tree-shakes unused `@tanstack/react-query` exports.

---

## 1. Concept Overview

Large datasets arrive in **pages**, and the UI either steps through numbered pages (**offset/page-based pagination**) or appends slices sequentially (**cursor-based infinite queries**). Choosing between `useQuery` with `placeholderData: keepPreviousData` and `useInfiniteQuery` starts with the server's pagination contract:

| Dimension | Offset / Page-Based | Cursor-Based |
| :--- | :--- | :--- |
| **Request** | `?page=3&pageSize=20` | `?cursor=abc123&limit=20` |
| **Response** | `items` + `total` | `items` + `nextCursor` |
| **Jump to page N** | Yes | No (sequential only) |
| **Stability on live writes** | No (inserts/deletes shift rows) | Yes (cursor anchors position) |
| **Typical UI** | Admin tables, search results | Feeds, activity streams, chat |

```mermaid
flowchart LR
    UI["ui/ (InfiniteFeedView)<br/>Pure props + callbacks only"]
    Model["model/ (useProjectsPageVM / useFeedVM)<br/>useQuery(keepPreviousData) / useInfiniteQuery"]
    State["state/ (URL page & filter params)"]
    API["api/ (FeedApiClient + queryOptions)"]
    Domain["domain/ (CursorPage, deduplicatePosts)"]

    UI -->|events| Model
    Model -->|props| UI
    Model --> State
    Model --> API
    Model --> Domain
    API --> Domain
```

In our layered architecture, **`ui/` never imports `@tanstack/react-query`**. Presentational components receive `posts`, `hasNextPage`, `isPlaceholderData`, and `onLoadMore` as plain props, while `model/` coordinates URL state, `api/` query options, and `domain/` deduplication. See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

1. **Page-Based (`placeholderData: keepPreviousData`)**: Each page is a distinct cache entry (`["feed", "page", { page }]`). Without `keepPreviousData`, changing `page` creates a cold cache key where `isPending` flips to `true`, flashing a skeleton on every click. `keepPreviousData` retains the prior page's data while `isPlaceholderData` is `true`, allowing `ui/` to dim rows and disable controls until the next page resolves.
2. **Infinite (`useInfiniteQuery`)**: Stores a **single cache entry** containing `{ pages: TPage[], pageParams: TParam[] }`. In TanStack Query v5, `initialPageParam` is **required**, and `getNextPageParam(lastPage, allPages, lastPageParam)` must return `undefined` (not `null`) to signal `hasNextPage === false`.
3. **Sequential Refetching & `maxPages`**: When an infinite query becomes stale and refetches, TanStack Query refetches **every loaded page sequentially** from `initialPageParam` to preserve cursor integrity. Use a deliberate `staleTime` and optionally `maxPages` (paired with `getPreviousPageParam`) to cap memory and network cost.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | `useQuery` / `useInfiniteQuery` subscribe during render via `useSyncExternalStore`; fetches dispatch asynchronously. |
| **Batching Semantics** | Page transitions and `fetchNextPage` state updates batch automatically inside React 19 concurrent renders. |
| **StrictMode Behavior** | Double-mount in dev reuses the in-flight `QueryObserver` promise; `AbortSignal` cancels stale requests on unmount. |
| **React Compiler Impact** | Eliminates manual `useMemo` around `data.pages.flatMap(...)` and `useCallback` around `onPageChange` handlers. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — Contracts, Deduplication, and Options

```ts
// features/feed/domain/feed.ts
export interface Post {
  readonly id: string;
  readonly title: string;
}
export interface CursorPage {
  readonly items: readonly Post[];
  readonly nextCursor: string | null;
}

export function deduplicatePosts(pages: readonly CursorPage[]): Post[] {
  const seen = new Set<string>();
  return pages.flatMap((p) => p.items).filter((item) => !seen.has(item.id) && seen.add(item.id));
}
```

```ts
// features/feed/api/feedApi.ts
import { infiniteQueryOptions, keepPreviousData, queryOptions } from '@tanstack/react-query';
import type { CursorPage, Post } from '../domain/feed';

export interface OffsetPage {
  readonly items: readonly Post[];
  readonly total: number;
}

export interface FeedApiClient {
  listPage(params: { page: number; pageSize: number }, signal?: AbortSignal): Promise<OffsetPage>;
  listCursor(params: { cursor: string | null; limit: number }, signal?: AbortSignal): Promise<CursorPage>;
}

export const feedKeys = {
  all: ['feed'] as const,
  page: (page: number) => [...feedKeys.all, 'page', { page }] as const,
  infinite: (tag: string) => [...feedKeys.all, 'infinite', { tag }] as const,
};

export const feedQueries = {
  page: (client: FeedApiClient, page: number, pageSize = 20) =>
    queryOptions({ queryKey: feedKeys.page(page), queryFn: ({ signal }) => client.listPage({ page, pageSize }, signal), placeholderData: keepPreviousData, staleTime: 30_000 }),
  infinite: (client: FeedApiClient, tag: string) =>
    infiniteQueryOptions({ queryKey: feedKeys.infinite(tag), queryFn: ({ pageParam, signal }) => client.listCursor({ cursor: pageParam, limit: 20 }, signal), initialPageParam: null as string | null, getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined, staleTime: 60_000, maxPages: 10 }),
};
```

### Layer 2: `model/` — View-Model Hooks with Prefetching & Infinite Feed

```ts
// features/feed/model/useProjectsPageViewModel.ts
import { useEffect } from 'react';
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { feedQueries, type FeedApiClient } from '../api/feedApi';

export function useProjectsPageViewModel(
  client: FeedApiClient,
  page: number,
  onPageChange: (nextPage: number) => void,
) {
  const queryClient = useQueryClient();
  const pageSize = 20;
  const query = useQuery(feedQueries.page(client, page, pageSize));
  useEffect(() => {
    if (!query.isPlaceholderData && query.data && page * pageSize < query.data.total) {
      void queryClient.prefetchQuery(feedQueries.page(client, page + 1, pageSize));
    }
  }, [client, page, query.data, query.isPlaceholderData, queryClient]);
  useEffect(() => {
    if (query.data && query.data.items.length === 0 && page > 1) onPageChange(page - 1);
  }, [onPageChange, page, query.data]);
  return {
    items: query.data?.items ?? [], page,
    pageCount: query.data ? Math.max(1, Math.ceil(query.data.total / pageSize)) : 1,
    isInitialLoading: query.isPending, isTransitioning: query.isPlaceholderData, isError: query.isError, onPageChange,
  };
}
```

```ts
// features/feed/model/useInfiniteFeedViewModel.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { feedQueries, type FeedApiClient } from '../api/feedApi';
import { deduplicatePosts } from '../domain/feed';

export function useInfiniteFeedViewModel(client: FeedApiClient, tag: string) {
  const query = useInfiniteQuery(feedQueries.infinite(client, tag));
  return {
    posts: query.data ? deduplicatePosts(query.data.pages) : [],
    isInitialLoading: query.isPending,
    isError: query.isError,
    hasNextPage: query.hasNextPage,
    isFetchingNextPage: query.isFetchingNextPage,
    onLoadMore: () => { if (query.hasNextPage && !query.isFetchingNextPage) void query.fetchNextPage(); },
  };
}
```

### Layer 3: `ui/` — Presentational View (Zero Query Imports)

```tsx
// features/feed/ui/InfiniteFeedView.tsx
import type { Post } from '../domain/feed';
import { useIntersection } from '../../../shared/dom-hooks/useIntersection';

interface InfiniteFeedViewProps {
  posts: readonly Post[];
  isInitialLoading: boolean;
  isError: boolean;
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onLoadMore: () => void;
}

export function InfiniteFeedView({
  posts, isInitialLoading, isError, hasNextPage, isFetchingNextPage, onLoadMore,
}: InfiniteFeedViewProps) {
  const sentinelRef = useIntersection(onLoadMore, hasNextPage && !isFetchingNextPage);

  if (isInitialLoading) return <p role="status">Loading feed…</p>;
  if (isError) return <p role="alert">Could not load feed.</p>;

  return (
    <section aria-label="Activity feed">
      <ul className="divide-y">{posts.map((p) => <li key={p.id} className="py-3">{p.title}</li>)}</ul>
      <div aria-live="polite" className="sr-only">{isFetchingNextPage ? 'Loading more posts' : `${posts.length} posts loaded`}</div>
      <div ref={sentinelRef} aria-hidden="true" />
      <button type="button" onClick={onLoadMore} disabled={!hasNextPage || isFetchingNextPage}>
        {isFetchingNextPage ? 'Loading…' : hasNextPage ? 'Load more' : 'All caught up'}
      </button>
    </section>
  );
}
```

```text
Output:
- Page 1->2 click: previous rows stay visible (isTransitioning=true), zero skeleton flash, page 3 prefetched.
- Infinite scroll: sentinel triggers onLoadMore once when hasNextPage && !isFetchingNextPage; duplicate IDs stripped.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Importing `useInfiniteQuery` inside `ui/`** | Couples presentational JSX to TanStack Query cache and network lifecycle. | Keep `useInfiniteQuery` in `model/`; pass plain props to `ui/`. |
| **Omitting `placeholderData: keepPreviousData`** | New page keys start empty, flipping `isPending` to `true` and flashing skeletons. | Set `placeholderData: keepPreviousData` in `queryOptions`. |
| **Returning `null` from `getNextPageParam`** | In v5, only `undefined` signals "no next page"; `null` can keep `hasNextPage` truthy. | Always return `lastPage.nextCursor ?? undefined`. |
| **Page or filter missing from `queryKey`** | All pages/filters overwrite the same cache entry. | Include `{ page, filter }` in the key factory (`feedKeys.page(page)`). |
| **Not resetting to page 1 on filter change** | Users land on "page 7 of 2" with an empty table. | Reset `page` to `1` in the URL/filter action handler. |
| **Calling `fetchNextPage()` without gating** | Observer fires repeatedly, queuing duplicate page fetches. | Gate on `hasNextPage && !isFetchingNextPage`. |
| **Mutating `data.pages` in place on update** | Breaks structural sharing and skips subscriber notifications. | Map immutably in `setQueryData<InfiniteData<CursorPage>>`. |

---

## 5. React Internals: Beneath the Abstraction

Each `useQuery` or `useInfiniteQuery` call creates a `QueryObserver` / `InfiniteQueryObserver` subscribed via React's `useSyncExternalStore`. For `useInfiniteQuery`, the observer wraps all pages in a single `Query` cache entry (`data: { pages, pageParams }`). When `fetchNextPage()` runs, the `InfiniteQueryObserver` reads `getNextPageParam(lastPage, allPages, lastPageParam)`, invokes `queryFn({ pageParam, signal })`, and appends the result immutably. On `keepPreviousData`, the observer holds a reference to the previous `QueryObserverResult` and serves its `data` with `isPlaceholderData: true` until the new `Query` settles.

---

## 6. Performance, Bundling & React Compiler

- **Refetch Amplification**: An infinite query with 15 loaded pages issues 15 sequential requests on invalidation. Mitigate with `staleTime: 60_000`, `maxPages: 10`, and targeted `setQueryData` patches (see [05-mutations.md](./05-mutations.md) and [06-optimistic-updates.md](./06-optimistic-updates.md)).
- **Virtualization**: Rendering >500 DOM nodes degrades layout/paint even when cached. Pair `InfiniteFeedView` with `@tanstack/react-virtual` in `ui/`.
- **React Compiler 1.0**: Auto-memoizes `deduplicatePosts(query.data.pages)` and `onLoadMore` callbacks without manual `useMemo`/`useCallback`.

---

## 7. Accessibility (a11y) & Usability

- **Keep a "Load more" button fallback**: Keyboard-only users cannot reach a page footer if infinite scroll continuously pushes it down.
- **Screen reader announcements**: Include `<div aria-live="polite" className="sr-only">` announcing loaded counts.
- **URL synchronization**: Store `page`, `sort`, and `filter` in URL search params so browser Back/Forward and shared links restore exact pagination state.

---

## 8. Testing & Verification Patterns

```ts
// features/feed/domain/feed.test.ts (pure TS)
import { describe, expect, it } from 'vitest';
import { deduplicatePosts } from './feed';

describe('deduplicatePosts', () => {
  it('removes duplicate post IDs across pages while preserving order', () => {
    const pages = [
      { items: [{ id: '1', title: 'A' }], nextCursor: 'c2' },
      { items: [{ id: '1', title: 'A' }, { id: '2', title: 'B' }], nextCursor: null },
    ];
    expect(deduplicatePosts(pages).map((p) => p.id)).toEqual(['1', '2']);
  });
});
```

```tsx
// features/feed/ui/InfiniteFeedView.test.tsx (props-only, zero QueryClient)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { InfiniteFeedView } from './InfiniteFeedView';

describe('InfiniteFeedView', () => {
  it('invokes onLoadMore when button is clicked', async () => {
    const onLoadMore = vi.fn();
    render(
      <InfiniteFeedView posts={[{ id: '1', title: 'First' }]} isInitialLoading={false} isError={false} hasNextPage={true} isFetchingNextPage={false} onLoadMore={onLoadMore} />,
    );
    await userEvent.click(screen.getByRole('button', { name: /load more/i }));
    expect(onLoadMore).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v3/v4** | `keepPreviousData: true` boolean; `initialPageParam` optional. | Legacy pattern; `getNextPageParam` allowed `null` or `undefined`. |
| **React 18 + TQ v5** | `placeholderData: keepPreviousData`; `initialPageParam` required; `maxPages` added. | Replace `keepPreviousData: true` with `placeholderData: keepPreviousData`; return `undefined` at end. |
| **React 19 + TQ v5.108** | React Compiler auto-memoizes flattened pages; `useTransition` pairs with Suspense pagination. | Keep `useInfiniteQuery` in `model/`; prefer `infiniteQueryOptions`. |

---

## 10. Security & Hardening

- **Sanitize URL page/cursor params**: Validate `page` with `Math.max(1, Math.floor(Number(raw)) || 1)` and treat cursors as opaque strings.
- **Cap `pageSize` / `limit`**: Enforce upper bounds in `domain/` or API contracts to prevent oversized payload requests.
- **Tenant isolation in keys**: Include the workspace/tenant ID in `feedKeys` so switching accounts never leaks cached pages.

---

## 11. Real-World Case Study

In a multi-tenant issue tracker with 50,000+ tickets, the triage table uses offset pagination (`placeholderData: keepPreviousData`) synced to URL params (`?page=2&status=open`), prefetching `page + 1` on settle and resetting to page 1 on filter change. Meanwhile, the activity stream uses `useInfiniteQuery` with cursor pagination, `maxPages: 8`, `staleTime: 60_000`, and `deduplicatePosts()` in `domain/`. Single-item edits patch `data.pages` via `setQueryData` instead of refetching all 8 pages.

---

## 12. Interview Q&A

<details>
<summary>1. Why did TanStack Query v5 replace `keepPreviousData: true` with `placeholderData: keepPreviousData`?</summary>
Consolidating `keepPreviousData` into `placeholderData` unifies the API surface: `keepPreviousData` is a built-in `(previousValue) => previousValue` function, making `isPlaceholderData` consistent across all placeholder strategies.
</details>
<details>
<summary>2. What happens in `useInfiniteQuery` if `getNextPageParam` returns `null` instead of `undefined`?</summary>
In TanStack Query v5, `undefined` is the explicit signal for "no more pages." Returning `lastPage.nextCursor ?? undefined` guarantees `hasNextPage` becomes `false`.
</details>
<details>
<summary>3. Why does invalidating an infinite query with 10 loaded pages trigger 10 sequential requests?</summary>
To keep cursor chains consistent, TanStack Query refetches page 1, feeds its new `nextCursor` into page 2, and continues sequentially through all 10 pages. Use `staleTime`, `maxPages`, or targeted `setQueryData` patches to avoid refetch storms.
</details>
<details>
<summary>4. When should you choose cursor pagination over offset pagination?</summary>
Choose cursor pagination for live feeds and infinite scroll where rows are inserted/deleted frequently, because offset pagination shifts row indices and causes duplicates or gaps. Choose offset pagination for tables requiring random page jumps.
</details>
<details>
<summary>5. How do you prevent duplicate items across pages in an infinite feed?</summary>
Combine stable server-side tiebreaker sorting (`createdAt DESC, id DESC`) with a pure `domain/` deduplication helper (`Set<string>` of seen IDs) before passing items to `ui/`.
</details>
<details>
<summary>6. Why must `IntersectionObserver` sentinel triggers be gated on `hasNextPage && !isFetchingNextPage`?</summary>
While the sentinel remains visible during an active fetch or after the last page, observer callbacks can re-fire `fetchNextPage()`, queuing redundant requests.
</details>
<details>
<summary>7. How do you handle a deleted last item that leaves the current offset page empty?</summary>
In the `model/` view-model hook, check `if (query.data && query.data.items.length === 0 && page > 1) onPageChange(page - 1)`.
</details>
<details>
<summary>8. Where should `useInfiniteQuery` and `useIntersection` live in a layered React architecture?</summary>
`useInfiniteQuery` lives in `model/` (using `infiniteQueryOptions` from `api/`). `useIntersection` is a neutral browser-API hook in `shared/dom-hooks/` that `ui/` attaches to a sentinel `<div>`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `keepPreviousData` and Prefetching to a Paginated Hook</summary>

```ts
import { useEffect } from 'react';
import { keepPreviousData, useQuery, useQueryClient } from '@tanstack/react-query';
import type { UsersApiClient } from '../api/usersApi';

export function useUsersPageViewModel(client: UsersApiClient, page: number) {
  const queryClient = useQueryClient();
  const pageSize = 25;
  const query = useQuery({ queryKey: ['users', 'list', { page }], queryFn: ({ signal }) => client.list({ page, pageSize }, signal), placeholderData: keepPreviousData });
  useEffect(() => {
    if (!query.isPlaceholderData && query.data && page * pageSize < query.data.total) {
      void queryClient.prefetchQuery({ queryKey: ['users', 'list', { page: page + 1 }], queryFn: ({ signal }) => client.list({ page: page + 1, pageSize }, signal) });
    }
  }, [client, page, query.data, query.isPlaceholderData, queryClient]);
  return { rows: query.data?.items ?? [], isPlaceholderData: query.isPlaceholderData };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Offset-Based `getNextPageParam`</summary>

```ts
import { infiniteQueryOptions } from '@tanstack/react-query';

export const offsetFeedOptions = (fetchPage: (page: number) => Promise<{ items: unknown[]; total: number }>) =>
  infiniteQueryOptions({
    queryKey: ['items', 'offset-infinite'],
    queryFn: ({ pageParam }) => fetchPage(pageParam),
    initialPageParam: 1,
    getNextPageParam: (lastPage, allPages, lastPageParam) =>
      allPages.reduce((sum, p) => sum + p.items.length, 0) < lastPage.total ? lastPageParam + 1 : undefined,
  });
```
</details>

<details>
<summary>Exercise 3 (Medium): Immutable Single-Item Patch in `InfiniteData`</summary>

```ts
import type { InfiniteData, QueryClient } from '@tanstack/react-query';
import type { CursorPage, Post } from '../domain/feed';

export function patchPostInInfiniteCache(queryClient: QueryClient, queryKey: readonly unknown[], updated: Post) {
  queryClient.setQueryData<InfiniteData<CursorPage>>(queryKey, (old) =>
    old && {
      ...old,
      pages: old.pages.map((page) => ({
        ...page,
        items: page.items.map((item) => (item.id === updated.id ? updated : item)),
      })),
    },
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Accessible Pagination Controls in `ui/`</summary>

```tsx
interface PaginationBarProps {
  page: number;
  pageCount: number;
  isTransitioning: boolean;
  onPageChange: (page: number) => void;
}

export function PaginationBar({ page, pageCount, isTransitioning, onPageChange }: PaginationBarProps) {
  return (
    <nav aria-label="Pagination" className="flex items-center gap-3">
      <button type="button" onClick={() => onPageChange(page - 1)} disabled={page <= 1 || isTransitioning}>Previous</button>
      <span aria-live="polite">Page {page} of {pageCount}</span>
      <button type="button" onClick={() => onPageChange(page + 1)} disabled={page >= pageCount || isTransitioning}>Next</button>
    </nav>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Bidirectional Chat History with `maxPages`</summary>

```ts
import { infiniteQueryOptions } from '@tanstack/react-query';

interface ChatPage { messages: { id: string; text: string }[]; prevCursor: string | null; nextCursor: string | null }

export const chatHistoryOptions = (
  roomId: string,
  fetchMessages: (cursor: string | null, dir: 'prev' | 'next') => Promise<ChatPage>,
) =>
  infiniteQueryOptions({
    queryKey: ['chat', roomId],
    queryFn: ({ pageParam }) => fetchMessages(pageParam.cursor, pageParam.dir),
    initialPageParam: { cursor: null as string | null, dir: 'prev' as 'prev' | 'next' },
    getNextPageParam: (lastPage) => (lastPage.nextCursor ? { cursor: lastPage.nextCursor, dir: 'next' as const } : undefined),
    getPreviousPageParam: (firstPage) => (firstPage.prevCursor ? { cursor: firstPage.prevCursor, dir: 'prev' as const } : undefined),
    maxPages: 6,
  });
```
</details>

<details>
<summary>Exercise 6 (Hard): Filter Reset + Scroll-to-Top Coordination</summary>

```ts
import { useState } from 'react';

export function useSearchPagination(onResetScroll: () => void) {
  const [filter, setFilter] = useState('');
  const [page, setPage] = useState(1);

  const handleFilterChange = (nextFilter: string) => {
    setFilter(nextFilter);
    setPage(1);
    onResetScroll();
  };

  return { filter, page, setPage, handleFilterChange };
}
```
</details>

---

**Navigation:** [← Previous: Optimistic Updates](./06-optimistic-updates.md) | [Module Index](./README.md) | [Next: TanStack Query v5 Suspense →](./08-tanstack-query-v5-suspense.md)
