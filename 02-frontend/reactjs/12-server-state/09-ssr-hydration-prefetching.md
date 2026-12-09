# SSR Hydration & Prefetching

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Server dehydration helpers (`dehydrate`) run only on the server; client bundles tree-shake server-only prefetch adapters when split cleanly into `api/` and `app/`.

---

## 1. Concept Overview

When server-rendering React applications, rendering without prefetched data outputs loading skeletons in the initial HTML and forces the browser to issue a duplicate fetch after hydration. TanStack Query solves this with the **Dehydration / Hydration Protocol**:

1. **Server**: Create a **request-scoped `QueryClient`**, call `prefetchQuery` (or `prefetchInfiniteQuery`), and serialize the cache with `dehydrate(queryClient)`.
2. **Client**: Wrap the app in `<HydrationBoundary state={dehydratedState}>` inside `<QueryClientProvider>` so `useQuery` / `useSuspenseQuery` read hydrated data synchronously on first render.

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Server as SSR / RSC Server
    participant Cache as Request QueryClient
    Browser->>Server: GET /posts/42
    Server->>Cache: new QueryClient() per request
    Server->>Cache: prefetchQuery(postOptions.detail('42'))
    Server->>Server: dehydrate(queryClient) -> JSON
    Server-->>Browser: HTML + dehydratedState
    Browser->>Browser: <HydrationBoundary state={dehydratedState}>
    Note over Browser: Zero duplicate client fetch on mount
```

For Next.js App Router patterns (Server Components + Client hydration), see [Next.js Data Fetching](../../nextjs/05-data-fetching/00-server-fetching.md) and [Next.js Module](../../nextjs/README.md). In our React architecture, `ui/` stays completely unaware of `dehydrate` or `HydrationBoundary`—hydration wiring lives in `app/` or `model/` containers.

---

## 2. Key Mechanics & Architecture

- **Per-Request `QueryClient`**: A module-level singleton on a Node.js server leaks User A's private cache to User B. Always instantiate `new QueryClient()` inside each request handler and call `queryClient.clear()` in `finally`.
- **Client `QueryClient` Stability**: On the browser, create the `QueryClient` once via `useState(() => new QueryClient(...))` so re-renders never wipe hydrated cache entries.
- **`staleTime` Alignment**: Default `staleTime` is `0`, which causes the client to immediately refetch hydrated data on mount. Set `staleTime: 60_000` on shared `queryOptions` so hydrated data remains fresh during initial mount.
- **`dehydrate` Filtering**: By default, `dehydrate()` serializes only queries with `status === 'success'`.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | `HydrationBoundary` hydrates `QueryClient` synchronously during render/mount before child `useQuery` hooks read cache. |
| **Batching Semantics** | Multiple dehydrated queries restore into `QueryCache` in a single hydration pass without extra renders. |
| **StrictMode Behavior** | Double-render in dev is idempotent because `hydrate()` merges by `dataUpdatedAt` timestamps. |
| **React Compiler Impact** | Auto-memoizes `useState(() => new QueryClient())` consumers and hover-prefetch callbacks in `model/`. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — Shared Options & XSS-Safe Serialization

```ts
// features/posts/domain/post.ts
export interface Post {
  readonly id: string;
  readonly title: string;
  readonly content: string;
}

export function serializeDehydratedState(state: unknown): string {
  return JSON.stringify(state).replace(/</g, '\\u003c').replace(/>/g, '\\u003e').replace(/\//g, '\\u002f');
}
```

```ts
// features/posts/api/postQueries.ts
import { queryOptions } from '@tanstack/react-query';
import type { Post } from '../domain/post';

export interface PostApiClient {
  getById(id: string, signal?: AbortSignal): Promise<Post>;
}

export const postQueries = {
  detail: (client: PostApiClient, id: string) =>
    queryOptions({
      queryKey: ['posts', 'detail', id] as const,
      queryFn: ({ signal }) => client.getById(id, signal),
      staleTime: 60_000,
    }),
};
```

### Layer 2: Server Prefetch & Client Hydration (`app/` / `model/`)

```tsx
// app/server/renderPostPage.tsx
import { renderToString } from 'react-dom/server';
import { dehydrate, HydrationBoundary, QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { postQueries, type PostApiClient } from '../../features/posts/api/postQueries';
import { serializeDehydratedState } from '../../features/posts/domain/post';
import { PostDetailContainer } from '../../features/posts/model/PostDetailContainer';

export async function renderPostPage(client: PostApiClient, postId: string): Promise<string> {
  const queryClient = new QueryClient({ defaultOptions: { queries: { staleTime: 60_000 } } });
  try {
    await queryClient.prefetchQuery(postQueries.detail(client, postId));
    const dehydratedState = dehydrate(queryClient);
    const html = renderToString(
      <QueryClientProvider client={queryClient}>
        <HydrationBoundary state={dehydratedState}>
          <PostDetailContainer client={client} postId={postId} />
        </HydrationBoundary>
      </QueryClientProvider>,
    );
    return `<!doctype html><html><body><div id="root">${html}</div><script>window.__DEHYDRATED__=${serializeDehydratedState(dehydratedState)};</script></body></html>`;
  } finally {
    queryClient.clear();
  }
}
```

```tsx
// app/client/Root.tsx
import { useState } from 'react';
import { HydrationBoundary, QueryClient, QueryClientProvider } from '@tanstack/react-query';
import type { PostApiClient } from '../../features/posts/api/postQueries';
import { PostDetailContainer } from '../../features/posts/model/PostDetailContainer';

export function Root({ client, postId, dehydratedState }: { client: PostApiClient; postId: string; dehydratedState: unknown }) {
  const [queryClient] = useState(() => new QueryClient({ defaultOptions: { queries: { staleTime: 60_000 } } }));
  return (
    <QueryClientProvider client={queryClient}>
      <HydrationBoundary state={dehydratedState}>
        <PostDetailContainer client={client} postId={postId} />
      </HydrationBoundary>
    </QueryClientProvider>
  );
}
```

### Layer 3: `model/` Container & `ui/` Presentational View (Hover Prefetch)

```tsx
// features/posts/model/PostDetailContainer.tsx
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { postQueries, type PostApiClient } from '../api/postQueries';
import { PostDetailView } from '../ui/PostDetailView';

export function PostDetailContainer({ client, postId }: { client: PostApiClient; postId: string }) {
  const queryClient = useQueryClient();
  const { data, isPending, isFetching } = useQuery(postQueries.detail(client, postId));
  return (
    <PostDetailView
      post={data ?? null}
      isLoading={isPending}
      isRevalidating={isFetching}
      onPrefetchPost={(nextId) => void queryClient.prefetchQuery(postQueries.detail(client, nextId))}
    />
  );
}
```

```tsx
// features/posts/ui/PostDetailView.tsx (zero Query imports)
import type { Post } from '../domain/post';

interface PostDetailViewProps {
  post: Post | null;
  isLoading: boolean;
  isRevalidating: boolean;
  onPrefetchPost: (id: string) => void;
}

export function PostDetailView({ post, isLoading, isRevalidating, onPrefetchPost }: PostDetailViewProps) {
  if (isLoading) return <p role="status">Loading post…</p>;
  if (!post) return <p>Post not found.</p>;
  return (
    <article className="max-w-2xl mx-auto p-6">
      <h1 className="text-3xl font-bold">{post.title}</h1>
      <p className="mt-3 text-gray-700">{post.content}</p>
      {isRevalidating && <span className="text-xs text-blue-600">Syncing…</span>}
      <a href="/posts/next" onMouseEnter={() => onPrefetchPost('next')} onFocus={() => onPrefetchPost('next')}>Next post</a>
    </article>
  );
}
```

```text
Output:
- SSR HTML contains <h1>...</h1> immediately (no spinner).
- Browser hydration reads ['posts', 'detail', '42'] from HydrationBoundary: 0 network requests on mount.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Global `QueryClient` singleton on SSR server** | Shares cache across concurrent requests, leaking private user data. | Create `new QueryClient()` per request and `clear()` in `finally`. |
| **`new QueryClient()` inside client render body** | Recreates cache on every re-render, wiping hydrated state. | Wrap in `useState(() => new QueryClient(...))`. |
| **Raw `JSON.stringify(dehydratedState)` in `<script>`** | Unescaped `</script>` in API strings enables XSS injection. | Escape `<`, `>`, `/` via `serializeDehydratedState()`. |
| **Leaving `staleTime: 0` for SSR queries** | Client immediately refetches hydrated queries on mount. | Set `staleTime: 60_000` on server and client. |
| **Hydration mismatch from locale date formatting** | Server formats in UTC while client formats in local timezone. | Render deterministic ISO/UTC strings during SSR. |
| **Importing `HydrationBoundary` inside `ui/`** | Couples presentational components to TanStack Query's hydration API. | Keep `HydrationBoundary` in `app/` or `model/` containers only. |

---

## 5. React Internals: Beneath the Abstraction

`dehydrate(queryClient)` walks `queryClient.getQueryCache().getAll()`, filters queries with `shouldDehydrateQuery` (`status === 'success'`), and extracts plain JSON (`queryKey`, `queryHash`, `state.data`, `state.dataUpdatedAt`). On the client, `<HydrationBoundary>` calls `hydrate(queryClient, state)`, comparing `dataUpdatedAt` against any existing cache entry so newer client data is never overwritten by older dehydrated data.

---

## 6. Performance, Bundling & React Compiler

- **Selective Dehydration**: Pass `shouldDehydrateQuery: (q) => q.queryKey[0] === 'posts' && q.state.status === 'success'` to avoid bloating the HTML document.
- **Hover + Focus Prefetching**: Calling `queryClient.prefetchQuery` on `onMouseEnter` and `onFocus` gives a 150–300ms head start before navigation.
- **`prefetchQuery` vs `ensureQueryData`**: `prefetchQuery` swallows errors and returns `void`; `ensureQueryData` returns `Promise<TData>` and throws on error (ideal for route loaders).

---

## 7. Accessibility (a11y) & Usability

- **Keyboard Prefetch Parity**: Pair `onMouseEnter` with `onFocus` in `ui/` navigation links so keyboard-only users get instant transitions.
- **Zero Layout Shift on Hydration**: Hydrated SSR content eliminates post-mount skeleton-to-content jumps.

---

## 8. Testing & Verification Patterns

```ts
// features/posts/domain/post.test.ts (pure TS)
import { describe, expect, it } from 'vitest';
import { serializeDehydratedState } from './post';

describe('serializeDehydratedState', () => {
  it('escapes closing script tags to prevent XSS', () => {
    const serialized = serializeDehydratedState({ title: '</script><script>alert(1)</script>' });
    expect(serialized).not.toContain('</script>');
    expect(serialized).toContain('\\u003c\\u002fscript\\u003e');
  });
});
```

```tsx
// app/client/Root.test.tsx (verifies zero duplicate fetch after hydration)
import { dehydrate, QueryClient } from '@tanstack/react-query';
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { postQueries, type PostApiClient } from '../../features/posts/api/postQueries';
import { Root } from './Root';

describe('Root SSR hydration', () => {
  it('renders hydrated post without calling client.getById again', async () => {
    const serverClient: PostApiClient = { getById: vi.fn().mockResolvedValue({ id: '42', title: 'SSR Ready', content: 'Fast' }) };
    const serverQc = new QueryClient();
    await serverQc.prefetchQuery(postQueries.detail(serverClient, '42'));
    const dehydrated = dehydrate(serverQc);

    const browserClient: PostApiClient = { getById: vi.fn() };
    render(<Root client={browserClient} postId="42" dehydratedState={dehydrated} />);
    expect(screen.getByRole('heading', { name: 'SSR Ready' })).toBeInTheDocument();
    expect(browserClient.getById).not.toHaveBeenCalled();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v4** | `<Hydrate state={...}>` component; `renderToString` blocking SSR. | Rename `<Hydrate>` to `<HydrationBoundary>` in v5. |
| **React 18 + TQ v5** | `<HydrationBoundary>` + streaming `renderToPipeableStream`. | Pair with `staleTime > 0` and per-request `QueryClient`. |
| **React 19 + TQ v5.108** | Streaming SSR + RSC + `HydrationBoundary` interoperability. | Keep server `prefetchQuery` in RSC/loaders; hydrate in client `model/` boundary. |

---

## 10. Security & Hardening

- **Multi-Tenant Cache Isolation**: Never share a `QueryClient` across server requests.
- **XSS-Safe State Embedding**: Always escape `<`, `>`, and `/` in dehydrated JSON embedded inside `<script>` tags.
- **Do Not Dehydrate Secrets**: Never store auth tokens or PII in query keys or cached payloads intended for public HTML dehydration.

---

## 11. Real-World Case Study

An e-commerce product page rendered an empty skeleton on SSR and fetched product details client-side, hurting SEO and LCP by 900ms. Moving `prefetchQuery(productQueries.detail(id))` into the server handler with a per-request `QueryClient`, escaping dehydrated JSON via `serializeDehydratedState`, and setting `staleTime: 120_000` eliminated the client waterfall while keeping `ProductView` in `ui/` completely unchanged.

---

## 12. Interview Q&A

<details>
<summary>1. Why is a global `QueryClient` singleton dangerous on an SSR server?</summary>

Node.js servers handle concurrent user requests in shared process memory. A global singleton leaks one user's cached responses to subsequent users. Always create a new `QueryClient` per request.
</details>

<details>
<summary>2. How does `HydrationBoundary` prevent a duplicate client network request?</summary>

It writes the server-prefetched `data` and `dataUpdatedAt` timestamps into the client `QueryClient` before child components read the cache. If `staleTime` has not elapsed, `useQuery` returns cached data with zero network calls.
</details>

<details>
<summary>3. Why is `staleTime: 0` problematic for SSR hydration?</summary>

With `staleTime: 0`, the client immediately marks hydrated queries stale on mount and dispatches background refetches for every hydrated query.
</details>

<details>
<summary>4. What is the difference between `prefetchQuery` and `ensureQueryData`?</summary>

`prefetchQuery` returns `Promise<void>` and swallows errors internally (best for hover prefetching). `ensureQueryData` returns `Promise<TData>` from cache or fetch and throws on failure (best for route loaders).
</details>

<details>
<summary>5. How do you prevent XSS when embedding dehydrated state in HTML?</summary>

Escape `<`, `>`, and `/` (e.g., `\u003c`) or use `serialize-javascript` so malicious API strings containing `</script>` cannot break out of the script tag.
</details>

<details>
<summary>6. Can you dehydrate infinite queries during SSR?</summary>

Yes. Call `queryClient.prefetchInfiniteQuery(...)` on the server; `dehydrate` serializes `{ pages, pageParams }` and `useInfiniteQuery` hydrates seamlessly on the client.
</details>

<details>
<summary>7. Why does `dehydrate()` skip pending and failed queries by default?</summary>

Serializing unfulfilled promises or transient server errors would inject broken states into the client. Omitting them lets the client fetch or retry cleanly in the browser.
</details>

<details>
<summary>8. How do Next.js Server Components work with `HydrationBoundary`?</summary>

A Server Component creates a `QueryClient`, calls `prefetchQuery`, and passes `dehydrate(queryClient)` as a prop to a Client Component wrapping `<HydrationBoundary>` around `model/` containers.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write an XSS-Safe Dehydration Serializer</summary>

```ts
export function toSafeScriptJson(value: unknown): string {
  return JSON.stringify(value).replace(/</g, '\\u003c').replace(/>/g, '\\u003e').replace(/\//g, '\\u002f');
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Create a Per-Request Server `QueryClient` Factory</summary>

```ts
import { QueryClient } from '@tanstack/react-query';

export function createServerQueryClient(): QueryClient {
  return new QueryClient({ defaultOptions: { queries: { staleTime: 60_000, retry: false } } });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Route Loader Prefetching with `ensureQueryData`</summary>

```ts
import type { QueryClient } from '@tanstack/react-query';
import { postQueries, type PostApiClient } from '../api/postQueries';

export const createPostLoader =
  (queryClient: QueryClient, client: PostApiClient) =>
  async ({ params }: { params: { postId: string } }) =>
    queryClient.ensureQueryData(postQueries.detail(client, params.postId));
```
</details>

<details>
<summary>Exercise 4 (Medium): Selective Dehydration Filter</summary>

```ts
import { dehydrate, type QueryClient } from '@tanstack/react-query';

export function dehydratePublicQueries(queryClient: QueryClient) {
  return dehydrate(queryClient, {
    shouldDehydrateQuery: (query) => query.queryKey[0] === 'posts' && query.state.status === 'success',
  });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Prefetch on Hover and Keyboard Focus in Layered Architecture</summary>

```tsx
export function PostLink({ href, label, onPrefetch }: { href: string; label: string; onPrefetch: () => void }) {
  return <a href={href} onMouseEnter={onPrefetch} onFocus={onPrefetch}>{label}</a>;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Streaming SSR Handler with `renderToPipeableStream`</summary>

```tsx
import { renderToPipeableStream } from 'react-dom/server';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import type { ServerResponse } from 'node:http';

export function streamApp(res: ServerResponse, AppShell: React.ComponentType) {
  const queryClient = new QueryClient({ defaultOptions: { queries: { staleTime: 60_000 } } });
  let didError = false;
  const stream = renderToPipeableStream(
    <QueryClientProvider client={queryClient}><AppShell /></QueryClientProvider>,
    {
      onShellReady() {
        res.statusCode = didError ? 500 : 200;
        res.setHeader('Content-Type', 'text/html');
        stream.pipe(res);
      },
      onError(err) { didError = true; console.error(err); },
    },
  );
}
```
</details>

---

**Navigation:** [← Previous: TanStack Query v5 Suspense](./08-tanstack-query-v5-suspense.md) | [Module Index](./README.md) | [Next: Query Key Factories →](./10-query-key-factories.md)
