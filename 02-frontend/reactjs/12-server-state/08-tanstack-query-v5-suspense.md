# TanStack Query v5 & React 19 Suspense

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes `startTransition` handlers and view-model props; Vite 8 tree-shakes unused Suspense hooks when not imported.

---

## 1. Concept Overview

Prior to TanStack Query v5, Suspense required passing `{ suspense: true }` to `useQuery`, leaving `data` typed as `TData | undefined` and creating edge-case conflicts with `enabled` and retries. TanStack Query v5 replaced that flag with dedicated, type-safe Suspense hooks:

- **`useSuspenseQuery`**: Guarantees `data: TData` (never `undefined`) by suspending until resolved.
- **`useSuspenseInfiniteQuery`**: Suspense-driven cursor/page pagination.
- **`useSuspenseQueries`**: Concurrent parallel suspense queries without waterfalls.

```mermaid
flowchart TD
    EB["model/ Container<br/>QueryErrorResetBoundary + ErrorBoundary"]
    SB["React 19 Suspense Boundary<br/>fallback={<UserSkeleton />}"]
    Container["model/ UserProfileContent<br/>useSuspenseQuery(userQueryOptions)"]
    UI["ui/ UserProfileView<br/>Pure props: user (non-null User)"]
    Cache["TanStack Query v5 Cache"]

    EB --> SB --> Container --> UI
    Container -->|suspends if pending| Cache
    Cache -->|resolves TData| Container
```

In our layered architecture, **`ui/` never imports `useSuspenseQuery` or `QueryErrorResetBoundary`**. Presentational components receive guaranteed non-nullable `user: User` props from a `model/` container wrapped in `<Suspense>` and `<ErrorBoundary>`. See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

| Feature | Standard `useQuery` | `useSuspenseQuery` (v5) |
| :--- | :--- | :--- |
| **`data` Type** | `TData \| undefined` | `TData` (guaranteed defined) |
| **Loading UI** | Imperative (`if (isPending)`) | Declarative `<Suspense fallback={...}>` |
| **Error UI** | Imperative (`if (isError)`) | `<ErrorBoundary>` + `<QueryErrorResetBoundary>` |
| **`enabled` option** | Supported | **Removed** (use conditional JSX mounting) |
| **`placeholderData`** | Supported (`keepPreviousData`) | **Removed** (use React `startTransition`) |

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | Throws/suspends with the active query promise during render if cache entry is pending; resumes when settled. |
| **Batching Semantics** | `startTransition` keeps the prior committed UI visible (`isPending` true) while the new query suspends off-screen. |
| **StrictMode Behavior** | Double-render reuses the same cached promise; `QueryErrorResetBoundary` clears error state on boundary reset. |
| **React Compiler Impact** | Auto-memoizes `startTransition` callbacks and transformed props passed from `model/` containers to `ui/`. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — Types and `queryOptions`

```ts
// features/users/domain/user.ts
export interface User {
  readonly id: string;
  readonly name: string;
  readonly email: string;
  readonly role: 'admin' | 'member';
}
```

```ts
// features/users/api/userQueries.ts
import { infiniteQueryOptions, queryOptions } from '@tanstack/react-query';
import type { User } from '../domain/user';

export interface UserApiClient {
  getById(id: string, signal?: AbortSignal): Promise<User>;
  listByRole(role: string, signal?: AbortSignal): Promise<User[]>;
  listFeed(cursor: string | undefined, signal?: AbortSignal): Promise<{ items: User[]; nextCursor?: string }>;
}

export const userKeys = {
  all: ['users'] as const,
  detail: (id: string) => [...userKeys.all, 'detail', id] as const,
  list: (role: string) => [...userKeys.all, 'list', { role }] as const,
  feed: () => [...userKeys.all, 'feed'] as const,
};

export const userQueryOptions = {
  detail: (client: UserApiClient, id: string) =>
    queryOptions({ queryKey: userKeys.detail(id), queryFn: ({ signal }) => client.getById(id, signal), staleTime: 5 * 60_000 }),
  list: (client: UserApiClient, role: string) =>
    queryOptions({ queryKey: userKeys.list(role), queryFn: ({ signal }) => client.listByRole(role, signal), staleTime: 2 * 60_000 }),
  feed: (client: UserApiClient) =>
    infiniteQueryOptions({ queryKey: userKeys.feed(), queryFn: ({ pageParam, signal }) => client.listFeed(pageParam, signal), initialPageParam: undefined as string | undefined, getNextPageParam: (lastPage) => lastPage.nextCursor }),
};
```

### Layer 2: `model/` — Boundary Container & Non-Blocking Transition

```tsx
// features/users/model/UserProfileContainer.tsx
import { Suspense } from 'react';
import { QueryErrorResetBoundary, useSuspenseQuery } from '@tanstack/react-query';
import { ErrorBoundary } from 'react-error-boundary';
import { userQueryOptions, type UserApiClient } from '../api/userQueries';
import { UserProfileView, UserProfileSkeleton, UserProfileError } from '../ui/UserProfileView';

function UserProfileContent({ client, userId }: { client: UserApiClient; userId: string }) {
  const { data: user, isFetching } = useSuspenseQuery(userQueryOptions.detail(client, userId));
  return <UserProfileView user={user} isRevalidating={isFetching} />;
}

export function UserProfileContainer({ client, userId }: { client: UserApiClient; userId: string }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <UserProfileError message={error instanceof Error ? error.message : 'Unknown error'} onRetry={resetErrorBoundary} />
          )}
        >
          <Suspense fallback={<UserProfileSkeleton />}>
            <UserProfileContent client={client} userId={userId} />
          </Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

### Layer 3: `ui/` — Pure Presentational Components

```tsx
// features/users/ui/UserProfileView.tsx
import type { User } from '../domain/user';

export function UserProfileView({ user, isRevalidating }: { user: User; isRevalidating: boolean }) {
  return (
    <article className="p-6 bg-white rounded-lg border">
      <h2 className="text-2xl font-bold">{user.name}</h2>
      <p className="text-gray-600">{user.email}</p>
      <span className="text-xs font-semibold uppercase">{user.role}</span>
      {isRevalidating && <span className="ml-2 text-xs text-blue-600">Syncing…</span>}
    </article>
  );
}

export function UserProfileSkeleton() {
  return <div aria-busy="true" className="p-6 bg-gray-100 rounded-lg animate-pulse h-28" />;
}

export function UserProfileError({ message, onRetry }: { message: string; onRetry: () => void }) {
  return (
    <div role="alert" className="p-4 bg-red-50 border border-red-200 rounded">
      <p className="text-red-800">{message}</p>
      <button type="button" onClick={onRetry} className="mt-2 px-3 py-1 bg-red-600 text-white rounded">Retry</button>
    </div>
  );
}
```

```text
Output:
- Initial mount: <UserProfileSkeleton /> renders while pending; once resolved, UserProfileView renders with non-null User.
- Error + Retry: ErrorBoundary catches rejection; clicking Retry calls reset() and re-fetches cleanly.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useSuspenseQuery` inside `ui/`** | Couples pure presentational JSX to Suspense/cache internals. | Call `useSuspenseQuery` in `model/` containers; pass resolved `User` to `ui/`. |
| **Passing `enabled: false` to `useSuspenseQuery`** | Disallowed in v5; conditional suspension breaks Suspense invariants. | Conditionally mount the child component (`{id && <UserProfileContainer userId={id} />}`). |
| **Omitting `<ErrorBoundary>` around Suspense** | Rejected query promises bubble uncaught and crash the React root. | Always wrap `<Suspense>` with `<QueryErrorResetBoundary>` + `<ErrorBoundary>`. |
| **Two `useSuspenseQuery` calls in one component** | Second query cannot start until the first un-suspends (waterfall). | Batch concurrent fetches with `useSuspenseQueries`. |
| **Using `placeholderData: keepPreviousData` with Suspense** | Removed from Suspense hooks in v5. | Wrap tab/filter state updates in `startTransition`. |
| **Retrying permanent 404s inside ErrorBoundary** | Clicking Retry immediately re-throws if `retry` is misconfigured. | Configure `retry: (count, err) => !(err instanceof NotFoundError) && count < 3`. |

---

## 5. React Internals: Beneath the Abstraction

When `useSuspenseQuery` runs during render and the `Query` entry is `pending`, TanStack Query throws/suspends with the active fetch `Promise`. React's Fiber reconciler catches it, marks the nearest `<Suspense>` boundary as suspended, commits its `fallback`, and attaches a `.then()` listener to the promise. Once the network request resolves and updates `QueryCache`, React schedules a re-render of the suspended subtree. With `startTransition`, React renders the new state on a background transition lane, keeping the committed DOM intact until the transition's suspended queries settle.

---

## 6. Performance, Bundling & React Compiler

- **Eliminate Waterfalls**: Sibling `useSuspenseQuery` calls inside the same component execute sequentially! Always combine independent queries into `useSuspenseQueries({ queries: [...] })` or prefetch in route loaders.
- **No Unnecessary Fallbacks**: Using `useTransition` for tab/page switches prevents tearing down existing DOM nodes and avoids layout shift (CLS).
- **React Compiler 1.0**: Automatically memoizes `startTransition` callbacks and props passed from `model/` to `ui/`.

---

## 7. Accessibility (a11y) & Usability

- **Accessible Skeletons**: Mark `<UserProfileSkeleton />` with `aria-busy="true"` so assistive technologies announce loading state.
- **Error Recovery Focus**: Ensure the Retry button inside `UserProfileError` is a native `<button type="button">` inside a `role="alert"` container.
- **Dimmed Transition Cue**: Pair visual opacity (`opacity-60`) with `aria-busy={isPending}` during `useTransition`.

---

## 8. Testing & Verification Patterns

```tsx
// features/users/ui/UserProfileView.test.tsx (props-only, zero QueryClient)
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { UserProfileView } from './UserProfileView';

describe('UserProfileView', () => {
  it('renders guaranteed user fields without null guards', () => {
    render(<UserProfileView user={{ id: '1', name: 'Ada Lovelace', email: 'ada@example.com', role: 'admin' }} isRevalidating={false} />);
    expect(screen.getByRole('heading', { name: 'Ada Lovelace' })).toBeInTheDocument();
  });
});
```

```tsx
// features/users/model/UserProfileContainer.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import type { UserApiClient } from '../api/userQueries';
import { UserProfileContainer } from './UserProfileContainer';

describe('UserProfileContainer', () => {
  it('catches error and recovers on Retry', async () => {
    const fakeClient: UserApiClient = {
      getById: vi.fn()
        .mockRejectedValueOnce(new Error('Network down'))
        .mockResolvedValueOnce({ id: '1', name: 'Ada', email: 'ada@example.com', role: 'admin' }),
      listByRole: vi.fn(),
      listFeed: vi.fn(),
    };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    render(<QueryClientProvider client={qc}><UserProfileContainer client={fakeClient} userId="1" /></QueryClientProvider>);
    expect(await screen.findByRole('alert')).toHaveTextContent('Network down');
    await userEvent.click(screen.getByRole('button', { name: /retry/i }));
    expect(await screen.findByRole('heading', { name: 'Ada' })).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v4** | `{ suspense: true }` on `useQuery`; `data` remained `TData \| undefined`. | Untyped Suspense; conflicted with `enabled` and `placeholderData`. |
| **React 18 + TQ v5** | `useSuspenseQuery`, `useSuspenseInfiniteQuery`, `useSuspenseQueries` introduced. | Remove `{ suspense: true }`; switch to dedicated hooks for strict `TData`. |
| **React 19 + TQ v5.108** | Native `useTransition` + Suspense batching; `use(promise)` for raw promises. | Use `useSuspenseQuery` for cached server state; `use()` only for uncached promises. |

---

## 10. Security & Hardening

- **Sanitize Error Messages**: Never render raw stack traces or backend SQL errors inside `UserProfileError`; map unexpected errors to safe messages in `model/`.
- **Avoid Infinite Retry Loops on Auth Errors**: Disable automatic retries on `401`/`403` in `queryOptions`.

---

## 11. Real-World Case Study

An analytics dashboard suffered from "spinner soup": 6 independent widgets each rendered their own `<Spinner />` and null-checked `data?.metrics`. Migrating to `useSuspenseQueries` inside a single `model/DashboardContainer` wrapped by `<QueryErrorResetBoundary>` + `<ErrorBoundary>` + `<Suspense fallback={<DashboardSkeleton />}>` eliminated 40+ `if (!data)` guards in `ui/` and dispatched all 6 widget requests concurrently.

---

## 12. Interview Q&A

<details>
<summary>1. Why is `data` guaranteed to never be `undefined` in `useSuspenseQuery`?</summary>
Because `useSuspenseQuery` suspends during the pending phase by throwing the active query promise to `<Suspense>`. The component only completes rendering once `TData` is in the cache.
</details>
<details>
<summary>2. How do you conditionally fetch data if `enabled` is removed from `useSuspenseQuery`?</summary>
Render the suspending child component conditionally in JSX (`{userId && <UserProfileContainer userId={userId} />}`) or use standard `useQuery({ ...options, enabled: Boolean(userId) })`.
</details>
<details>
<summary>3. What role does `QueryErrorResetBoundary` play with `<ErrorBoundary>`?</summary>
Without `QueryErrorResetBoundary`, clicking Retry on an `<ErrorBoundary>` remounts the child, which reads the same failed query from `QueryCache` and immediately throws again. `onReset={reset}` clears the error state so TanStack Query retries.
</details>
<details>
<summary>4. How do you avoid sequential waterfalls when using `useSuspenseQuery`?</summary>
Never place two `useSuspenseQuery` calls sequentially in one component—the first suspends before the second executes. Use `useSuspenseQueries` to dispatch all queries in parallel.
</details>
<details>
<summary>5. How do you prevent skeleton flashes when changing tabs or filters with `useSuspenseQuery`?</summary>
Wrap the state setter (`setRole(nextRole)`) in React's `startTransition`. React keeps the previous committed UI visible while the new query suspends in the background.
</details>
<details>
<summary>6. What is the difference between `useSuspenseQuery` and React 19's `use(promise)`?</summary>
`use(promise)` unwraps a single promise without caching, deduplication, `staleTime`, background refetching, or mutation invalidation. `useSuspenseQuery` integrates full server-state cache management with Suspense.
</details>
<details>
<summary>7. Does `useSuspenseInfiniteQuery` re-trigger `<Suspense>` on `fetchNextPage()`?</summary>
No. Only the initial load suspends at `<Suspense>`. Subsequent `fetchNextPage()` calls update `isFetchingNextPage` in place.
</details>
<details>
<summary>8. Why should `useSuspenseQuery` stay out of `ui/` components?</summary>
Keeping `useSuspenseQuery` in `model/` containers ensures `ui/` components remain pure, synchronously testable with plain props (`user: User`), and decoupled from `QueryClientProvider`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a `useQuery` Component to Layered `useSuspenseQuery`</summary>

```tsx
import { Suspense } from 'react';
import { useSuspenseQuery } from '@tanstack/react-query';
import { projectOptions, type ProjectApi } from '../api/projectApi';

function ProjectContent({ api, id }: { api: ProjectApi; id: string }) {
  const { data } = useSuspenseQuery(projectOptions.detail(api, id));
  return <ProjectCard title={data.title} status={data.status} />;
}

export function ProjectContainer({ api, id }: { api: ProjectApi; id: string }) {
  return (
    <Suspense fallback={<div aria-busy="true">Loading project…</div>}>
      <ProjectContent api={api} id={id} />
    </Suspense>
  );
}

function ProjectCard({ title, status }: { title: string; status: string }) {
  return <div><h3>{title}</h3><span>{status}</span></div>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `QueryErrorResetBoundary` Recovery</summary>

```tsx
import { Suspense } from 'react';
import { QueryErrorResetBoundary } from '@tanstack/react-query';
import { ErrorBoundary } from 'react-error-boundary';

export function SafeSuspenseBoundary({ children, fallback }: { children: React.ReactNode; fallback: React.ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <div role="alert">
              <p>{error instanceof Error ? error.message : 'Load failed'}</p>
              <button type="button" onClick={resetErrorBoundary}>Retry</button>
            </div>
          )}
        >
          <Suspense fallback={fallback}>{children}</Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Parallel Dashboard Fetch with `useSuspenseQueries`</summary>

```ts
import { useSuspenseQueries } from '@tanstack/react-query';
import { userQueryOptions, type UserApiClient } from '../api/userQueries';

export function useAccountSummaryVM(client: UserApiClient, userId: string) {
  const [userRes, teamRes] = useSuspenseQueries({
    queries: [userQueryOptions.detail(client, userId), userQueryOptions.list(client, 'admin')],
  });
  return { user: userRes.data, adminCount: teamRes.data.length };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useSuspenseInfiniteQuery` View-Model</summary>

```ts
import { useSuspenseInfiniteQuery } from '@tanstack/react-query';
import { userQueryOptions, type UserApiClient } from '../api/userQueries';

export function useUserFeedSuspenseVM(client: UserApiClient) {
  const query = useSuspenseInfiniteQuery(userQueryOptions.feed(client));
  return {
    users: query.data.pages.flatMap((p) => p.items),
    hasNextPage: query.hasNextPage,
    isFetchingNextPage: query.isFetchingNextPage,
    onLoadMore: () => {
      if (query.hasNextPage && !query.isFetchingNextPage) void query.fetchNextPage();
    },
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Non-Blocking Search Pagination with `useTransition`</summary>

```tsx
import { Suspense, useState, useTransition } from 'react';
import { useSuspenseQuery } from '@tanstack/react-query';
import { userQueryOptions, type UserApiClient } from '../api/userQueries';

function PageRows({ client, role }: { client: UserApiClient; role: string }) {
  const { data } = useSuspenseQuery(userQueryOptions.list(client, role));
  return <ul>{data.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}

export function RoleDirectory({ client }: { client: UserApiClient }) {
  const [role, setRole] = useState('member');
  const [isPending, startTransition] = useTransition();
  return (
    <section aria-busy={isPending}>
      <button type="button" onClick={() => startTransition(() => setRole('admin'))}>Admins</button>
      <button type="button" onClick={() => startTransition(() => setRole('member'))}>Members</button>
      <div className={isPending ? 'opacity-60' : undefined}>
        <Suspense fallback={<p>Loading…</p>}><PageRows client={client} role={role} /></Suspense>
      </div>
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Conditional Suspense Mounting Without `enabled`</summary>

```tsx
import { useState } from 'react';
import type { UserApiClient } from '../api/userQueries';
import { UserProfileContainer } from './UserProfileContainer';

export function MasterDetailContainer({ client, userIds }: { client: UserApiClient; userIds: string[] }) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  return (
    <div className="grid grid-cols-2 gap-4">
      <ul>{userIds.map((id) => <li key={id}><button type="button" onClick={() => setSelectedId(id)}>Inspect {id}</button></li>)}</ul>
      <div>{selectedId ? <UserProfileContainer client={client} userId={selectedId} /> : <p>Select a user</p>}</div>
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Pagination and Infinite Queries](./07-pagination-and-infinite-queries.md) | [Module Index](./README.md) | [Next: SSR Hydration & Prefetching →](./09-ssr-hydration-prefetching.md)
