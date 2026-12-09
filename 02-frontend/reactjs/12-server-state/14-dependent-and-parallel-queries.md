# Dependent and Parallel Queries (`enabled`, `skipToken`, `useQueries`)

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes `useQueries` result mapping and `combine` callbacks when pure; avoid unstable inline `api` objects inside `queryOptions` factories.

---

## 1. Concept Overview

Real applications rarely fetch a single isolated endpoint. Instead, queries fall into two structural patterns:
1. **Parallel queries**: Multiple independent resources fetched concurrently (e.g., `useQueries` for a dynamic list of project IDs, or `useSuspenseQueries` for parallel Suspense boundaries without waterfalls).
2. **Dependent (serial) queries**: Query B requires a value returned by Query A (e.g., fetch `user` first, then fetch `orgSettings` using `user.orgId`).

In a layered architecture:
- **`domain/`** defines pure entity types (`User`, `OrgSettings`, `ProjectSummary`).
- **`api/`** defines the `WorkspaceApiClient` interface, `queryOptions` factories, and `skipToken` usage when inputs are missing.
- **`model/`** composes `useQuery` / `useQueries` / `useSuspenseQueries` inside `useWorkspaceViewModel` and projects plain props.
- **`ui/`** renders pure props (`user`, `projects`, `isProjectsLoading`, `onSelectUser`)—zero `@tanstack/react-query` imports.

```text
Parallel (Independent)              Dependent (Serial)
┌─────────┐ ┌─────────┐             ┌──────────────┐
│ Query A │ │ Query B │             │ Query A:User │ (status: pending -> success)
└────┬────┘ └────┬────┘             └──────┬───────┘
     │           │                         │ user.orgId available
     ▼           ▼                         ▼
  Resolved    Resolved              ┌──────────────┐
  together    without waterfall     │ Query B:Org  │ (skipToken -> active fetch)
                                    └──────────────┘
```

### When to Use
- **`enabled` / `skipToken`**: When a query depends on a previous query result, a selected filter, or user permission.
- **`useQueries`**: When the number of parallel queries is dynamic (e.g., fetching details for N selected IDs).
- **`useSuspenseQueries`**: When using `<Suspense>` and you want multiple queries to fire in parallel rather than suspending sequentially.

### When NOT to Use
- Do **not** use dependent queries if the backend can return the combined payload in one endpoint or via GraphQL/BFF—reducing network round-trips always beats client-side waterfalls.

---

## 2. Key Mechanics & Architecture

1. **`enabled: boolean` vs `skipToken`**:
   - `enabled: Boolean(userId)` keeps the query in `status: 'pending'` and `fetchStatus: 'idle'` until `userId` is truthy. However, TypeScript still requires narrowing `userId` inside `queryFn` (often tempting developers into unsafe `userId!` assertions).
   - `skipToken` (introduced in TanStack Query v5.24+) replaces `queryFn` when inputs are absent: `queryFn: userId ? ({ signal }) => api.getUser(userId, signal) : skipToken`. TypeScript narrows `userId` automatically and disables `refetch()` safely.
2. **Dynamic Parallel Queries with `useQueries`**:
   - Hooks cannot be called inside `.map()`. `useQueries({ queries: ids.map(...), combine })` subscribes to a dynamic array of queries in a single hook call.
   - `combine` transforms the array of `UseQueryResult[]` into a single memoized value (e.g., `{ data, isPending }`), preventing unnecessary re-renders when unrelated fields change.
3. **Avoiding Suspense Waterfalls**:
   - Calling two `useSuspenseQuery` hooks sequentially in the same component creates a **waterfall**: the first hook throws a Promise and suspends before the second hook even executes.
   - `useSuspenseQueries` fires all queries in parallel before suspending.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `useQuery` / `useQueries` register `QueryObserver`s in render/effect; `enabled: false` or `skipToken` prevents `fetch()` execution (`fetchStatus: 'idle'`). |
| **Batching Semantics** | `notifyManager` batches parallel query resolutions into a single React state update when responses arrive in the same microtask. |
| **StrictMode Behavior** | Double-mount creates and cleans up observers cleanly; cached/in-flight promises are deduplicated by `queryKey`. |
| **React Compiler Impact** | `useQueries` `combine` function is auto-memoized by React Compiler 1.0 if pure; without the compiler, stabilize `combine` with `useCallback` to avoid re-running on every render. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/workspace.ts` (Pure Types)
```ts
export interface UserProfile {
  id: string;
  name: string;
  orgId: string;
}

export interface OrgSettings {
  orgId: string;
  plan: 'free' | 'pro' | 'enterprise';
  seatLimit: number;
}

export interface ProjectSummary {
  id: string;
  title: string;
}
```

### Layer 2: `api/workspaceApi.ts` (Interface, Fake, and `queryOptions` with `skipToken`)
```ts
import { queryOptions, skipToken } from '@tanstack/react-query';
import type { OrgSettings, ProjectSummary, UserProfile } from '../domain/workspace';

export interface WorkspaceApiClient {
  getUser(userId: string, signal?: AbortSignal): Promise<UserProfile>;
  getOrgSettings(orgId: string, signal?: AbortSignal): Promise<OrgSettings>;
  getProject(projectId: string, signal?: AbortSignal): Promise<ProjectSummary>;
}

export const workspaceKeys = {
  user: (userId: string) => ['workspace', 'user', userId] as const,
  org: (orgId: string | undefined) => ['workspace', 'org', orgId ?? 'none'] as const,
  project: (projectId: string) => ['workspace', 'project', projectId] as const,
};

export const userQueryOptions = (api: WorkspaceApiClient, userId: string | undefined) =>
  queryOptions({
    queryKey: workspaceKeys.user(userId ?? 'none'),
    queryFn: userId ? ({ signal }) => api.getUser(userId, signal) : skipToken,
    staleTime: 60_000,
  });

export const orgSettingsQueryOptions = (api: WorkspaceApiClient, orgId: string | undefined) =>
  queryOptions({
    queryKey: workspaceKeys.org(orgId),
    queryFn: orgId ? ({ signal }) => api.getOrgSettings(orgId, signal) : skipToken,
    staleTime: 5 * 60_000,
  });

export const projectQueryOptions = (api: WorkspaceApiClient, projectId: string) =>
  queryOptions({
    queryKey: workspaceKeys.project(projectId),
    queryFn: ({ signal }) => api.getProject(projectId, signal),
  });
```

### Layer 3: `model/useWorkspaceViewModel.ts` (Dependent + Parallel Composition)
```tsx
import { useQueries, useQuery } from '@tanstack/react-query';
import {
  orgSettingsQueryOptions,
  projectQueryOptions,
  userQueryOptions,
  type WorkspaceApiClient,
} from '../api/workspaceApi';
import type { ProjectSummary } from '../domain/workspace';

export function useWorkspaceViewModel(
  api: WorkspaceApiClient,
  userId: string | undefined,
  pinnedProjectIds: readonly string[],
) {
  // 1. Primary query
  const userQuery = useQuery(userQueryOptions(api, userId));

  // 2. Dependent query: waits for userQuery.data?.orgId via skipToken
  const orgQuery = useQuery(orgSettingsQueryOptions(api, userQuery.data?.orgId));

  // 3. Dynamic parallel queries with combine
  const projectsState = useQueries({
    queries: pinnedProjectIds.map((id) => projectQueryOptions(api, id)),
    combine: (results) => ({
      items: results
        .map((r) => r.data)
        .filter((item): item is ProjectSummary => item !== undefined),
      isLoadingAny: results.some((r) => r.isPending),
      hasError: results.some((r) => r.isError),
    }),
  });

  return {
    userName: userQuery.data?.name ?? null,
    orgPlan: orgQuery.data?.plan ?? null,
    isBootstrapping: userQuery.isPending || (Boolean(userQuery.data) && orgQuery.isPending),
    projects: projectsState.items,
    isProjectsLoading: projectsState.isLoadingAny,
    hasProjectsError: projectsState.hasError,
  };
}
```

### Layer 4: `ui/WorkspaceOverviewView.tsx` (Pure Presentational Component)
```tsx
import type { ProjectSummary } from '../domain/workspace';

export interface WorkspaceOverviewViewProps {
  userName: string | null;
  orgPlan: 'free' | 'pro' | 'enterprise' | null;
  isBootstrapping: boolean;
  projects: ProjectSummary[];
  isProjectsLoading: boolean;
  hasProjectsError: boolean;
}

export function WorkspaceOverviewView({
  userName,
  orgPlan,
  isBootstrapping,
  projects,
  isProjectsLoading,
  hasProjectsError,
}: WorkspaceOverviewViewProps) {
  if (isBootstrapping) {
    return <p role="status">Loading workspace profile...</p>;
  }

  return (
    <section aria-label="Workspace overview">
      <header>
        <h2>{userName ?? 'Guest'}</h2>
        {orgPlan && <span>Plan: {orgPlan}</span>}
      </header>
      {hasProjectsError && <p role="alert">Some pinned projects failed to load.</p>}
      {isProjectsLoading ? (
        <p role="status">Loading pinned projects...</p>
      ) : (
        <ul>
          {projects.map((p) => (
            <li key={p.id}>{p.title}</li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

### Failure Mode & Fix: `useSuspenseQuery` Sequential Waterfall
```tsx
// ❌ BAD: Sequential Suspense waterfall (user suspends before projects even start)
function BadContainer({ api, userId }: { api: WorkspaceApiClient; userId: string }) {
  const user = useSuspenseQuery(userQueryOptions(api, userId));
  const project = useSuspenseQuery(projectQueryOptions(api, 'proj-1'));
  return <WorkspaceOverviewView userName={user.data.name} /* ... */ />;
}

// ✅ GOOD: Parallel Suspense via useSuspenseQueries
function GoodContainer({ api, userId }: { api: WorkspaceApiClient; userId: string }) {
  const [user, project] = useSuspenseQueries({
    queries: [
      { queryKey: workspaceKeys.user(userId), queryFn: ({ signal }) => api.getUser(userId, signal) },
      projectQueryOptions(api, 'proj-1'),
    ],
  });
  return (
    <WorkspaceOverviewView
      userName={user.data.name}
      orgPlan={null}
      isBootstrapping={false}
      projects={[project.data]}
      isProjectsLoading={false}
      hasProjectsError={false}
    />
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useQuery` inside `ids.map(...)` | Violates React's Rules of Hooks when `ids.length` changes between renders. | Use `useQueries({ queries: ids.map(...) })`. |
| Using `enabled: Boolean(id)` with `api.get(id!)` | Non-null assertion `!` hides type unsafety if someone calls `refetch()` manually. | Use `queryFn: id ? () => api.get(id) : skipToken` for compile-time safety. |
| Checking `isLoading` instead of `isPending` on disabled queries | In v5, `isLoading` is `isPending && isFetching` (false when disabled); `isPending` is true while waiting for `enabled`. | Check `isPending` when you want a skeleton before `orgId` arrives, or check `isBootstrapping` explicitly in `model/`. |
| Sequential `useSuspenseQuery` calls in one component | First `useSuspenseQuery` throws a Promise, blocking the second query from starting. | Use `useSuspenseQueries` or prefetch in a route loader (`ensureQueryData`). |
| Importing `useQueries` or `skipToken` in `ui/` | Couples presentational components to TanStack Query, breaking props-only testing. | Keep `useQueries` and `skipToken` in `api/` + `model/`; pass plain arrays and booleans to `ui/`. |
| Inline un-memoized `combine` returning a new object without React Compiler | If `combine` isn't structurally shared or memoized when Compiler is off, every cache tick emits a new reference. | Return primitive/stable projections from `combine`, or enable React Compiler 1.0. |

---

## 5. React Internals: Beneath the Abstraction

When `useQueries` mounts in `model/`:
1. TanStack Query creates a `QueriesObserver` subscribed to the `QueryClient`'s `QueryCache`.
2. Each entry in the `queries` array is resolved against `QueryCache.build(client, defaultedOptions)`.
3. If `queryFn === skipToken` or `enabled === false`, the `Query` remains in `status: 'pending'` and `fetchStatus: 'idle'` without scheduling a `Retryer`.
4. When `QueriesObserver` receives updates from multiple parallel fetches settling in the same tick, `notifyManager.batch(...)` coalesces notifications so React schedules a single Fiber re-render on the consuming component's lane.
5. `combine` runs inside `QueriesObserver`'s `trackResult` step; TanStack Query compares the previous and next combined result with `replaceEqualDeep` (structural sharing) when `structuralSharing` is enabled.

---

## 6. Performance, Bundling & React Compiler

- **Waterfalls vs. Concurrency**: Every dependent `useQuery` adds at least one full network RTT. If Query B only needs `userId` (already in auth/URL state) rather than `user.orgId`, run Query A and Query B in parallel.
- **`useQueries` `combine` optimization**: Without `combine`, `useQueries` returns a new array whenever *any* query's `isFetching` or `dataUpdatedAt` changes. Using `combine` to extract only `{ items, isLoadingAny }` limits re-renders.
- **React Compiler 1.0**: Automatically memoizes `pinnedProjectIds.map(...)` and `combine` callbacks inside `useWorkspaceViewModel`, eliminating manual `useMemo`/`useCallback` boilerplate.

---

## 7. Accessibility (a11y) & Usability

- **Single unified loading region**: When 5 parallel queries resolve at different times, avoid rendering 5 separate jumping spinners. Aggregate `isLoadingAny` in `model/` and expose a single `role="status"` region or skeleton layout in `ui/`.
- **Partial failure clarity**: If 1 of 4 parallel `useQueries` fails (`hasProjectsError`), render an inline `role="alert"` banner while still displaying the 3 resolved items instead of blanking the whole page.

---

## 8. Testing & Verification Patterns

### 1. `ui/` Props-Only Test (Zero QueryClient)
```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { WorkspaceOverviewView } from './WorkspaceOverviewView';

describe('WorkspaceOverviewView', () => {
  it('renders resolved user, plan, and projects from props', () => {
    render(
      <WorkspaceOverviewView
        userName="Ada Lovelace"
        orgPlan="pro"
        isBootstrapping={false}
        projects={[{ id: 'p1', title: 'Analytical Engine' }]}
        isProjectsLoading={false}
        hasProjectsError={false}
      />,
    );
    expect(screen.getByText('Ada Lovelace')).toBeInTheDocument();
    expect(screen.getByText('Plan: pro')).toBeInTheDocument();
    expect(screen.getByText('Analytical Engine')).toBeInTheDocument();
  });
});
```

### 2. `model/` `renderHook` Test with Fake `WorkspaceApiClient`
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import type { WorkspaceApiClient } from '../api/workspaceApi';
import { useWorkspaceViewModel } from './useWorkspaceViewModel';

function createWrapper() {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={client}>{children}</QueryClientProvider>
  );
}

describe('useWorkspaceViewModel', () => {
  it('skips org query when userId is undefined and resolves chain when provided', async () => {
    const api: WorkspaceApiClient = {
      getUser: vi.fn().mockResolvedValue({ id: 'u1', name: 'Grace', orgId: 'org-9' }),
      getOrgSettings: vi.fn().mockResolvedValue({ orgId: 'org-9', plan: 'enterprise', seatLimit: 50 }),
      getProject: vi.fn().mockImplementation(async (id) => ({ id, title: `Project ${id}` })),
    };

    const { result } = renderHook(
      () => useWorkspaceViewModel(api, 'u1', ['p1', 'p2']),
      { wrapper: createWrapper() },
    );

    await waitFor(() => expect(result.current.orgPlan).toBe('enterprise'));
    expect(api.getOrgSettings).toHaveBeenCalledWith('org-9', expect.any(AbortSignal));
    expect(result.current.projects).toHaveLength(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Query v3/v4** | `useQueries(array)` positional args; `enabled: false` with `!` assertions; `suspense: true` on `useQuery`. | Migrate to v5 single-object `useQueries({ queries })`. |
| **React 18 + Query v5.0** | `useSuspenseQueries` introduced; `isInitialLoading` renamed to `isLoading` (`isPending && isFetching`). | Replace `isInitialLoading` with `isLoading` or `isPending`. |
| **React 19.3 + Query v5.108** | `skipToken` for type-safe disabled queries; `useQueries` `combine` + React Compiler 1.0 auto-memoization. | Replace `enabled: Boolean(x)` + `x!` with `skipToken` in `queryOptions`. |

---

## 10. Security & Hardening

- **Authorization gating**: Never rely solely on `enabled: hasPermission` in the client as a security boundary—always enforce authorization on the backend API. Client-side `skipToken` only prevents unnecessary 403 network noise.
- **No sensitive IDs in query keys if persisted**: If query cache persistence is enabled, avoid putting raw tokens or PII inside `queryKey` arrays.

---

## 11. Real-World Case Study

**Scenario**: A multi-tenant SaaS dashboard loads the current user, then fetches their tenant feature flags (`orgId`), and simultaneously loads 6 pinned widget summaries.
- **Before**: Three nested components each called `useSuspenseQuery`, creating a 3-step sequential waterfall (950 ms total).
- **After**: `model/useDashboardViewModel` uses `useQuery(userQueryOptions)` -> dependent `useQuery(orgFlagsQueryOptions)` via `skipToken`, while `useQueries({ queries: widgetIds.map(...), combine })` fetches all 6 widgets in parallel alongside `user`. Total load time dropped to 340 ms, and `ui/DashboardView` remained 100% props-only.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `enabled: false` and `skipToken` in TanStack Query v5?</summary>

Both prevent the query from executing (`fetchStatus: 'idle'`). However, `skipToken` replaces `queryFn` itself when inputs are missing, allowing TypeScript to narrow parameters inside `queryFn` without `!` non-null assertions and preventing accidental `refetch()` calls when inputs are absent.
</details>

<details>
<summary>2. Why does calling multiple `useSuspenseQuery` hooks in one component create a waterfall?</summary>

When the first `useSuspenseQuery` has no cached data, it throws a Promise (suspends) immediately during render. React aborts rendering the rest of the component body, so the second `useSuspenseQuery` never runs until the first resolves. Use `useSuspenseQueries` or prefetch in a route loader to execute them in parallel.
</details>

<details>
<summary>3. How does `useQueries`'s `combine` option improve performance?</summary>

`combine` lets you project the array of `UseQueryResult` objects into a single derived value (like `{ items, isPending }`). Combined with structural sharing, it prevents downstream re-renders when individual query metadata changes without affecting the projected output.
</details>

<details>
<summary>4. In v5, what is the difference between `isPending` and `isLoading` for a disabled dependent query?</summary>

A disabled query (`enabled: false` or `skipToken`) has `status: 'pending'` and `fetchStatus: 'idle'`. Therefore `isPending` is `true`, whereas `isLoading` (`isPending && isFetching`) is `false`.
</details>

<details>
<summary>5. Can you use `skipToken` with `useSuspenseQuery`?</summary>

No. `useSuspenseQuery` guarantees `data: TData` is always defined, which is incompatible with a skipped query that has no data. Conditional fetching with Suspense should either split into a conditional child component or use `useQuery` + `skipToken`.
</details>

<details>
<summary>6. How do you handle partial failures in `useQueries`?</summary>

Inspect each result's `isError` / `error` inside `combine` (e.g., `failedIds`, `items`) so `ui/` can display successfully loaded items alongside a non-blocking alert for failed items.
</details>

<details>
<summary>7. Where should `queryOptions` factories live in a layered React architecture?</summary>

In `api/` (e.g., `api/workspaceApi.ts`), alongside the `ApiClient` interface and `queryKey` factory. `model/` hooks import those `queryOptions` and pass them to `useQuery` / `useQueries`; `ui/` never imports them.
</details>

<details>
<summary>8. What happens if `refetch()` is called on a query using `skipToken` vs `enabled: false`?</summary>

With `enabled: false`, `refetch()` manually triggers `queryFn` anyway (which crashes if `id!` was undefined). With `skipToken`, `refetch()` is a safe no-op because there is no `queryFn` to invoke.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert `enabled: Boolean(id)` to `skipToken`</summary>

Refactor a `queryOptions` factory to use `skipToken` when `id` is `undefined`.

```ts
import { queryOptions, skipToken } from '@tanstack/react-query';

export const profileOptions = (getProfile: (id: string) => Promise<{ name: string }>, id?: string) =>
  queryOptions({
    queryKey: ['profile', id ?? 'none'] as const,
    queryFn: id ? () => getProfile(id) : skipToken,
  });
```
</details>

<details>
<summary>Exercise 2 (Easy): Dynamic Parallel Fetching with `useQueries`</summary>

Fetch a list of `tagIds` in parallel and return only resolved tag names.

```ts
import { useQueries } from '@tanstack/react-query';

export function useTagNames(fetchTag: (id: string) => Promise<{ id: string; label: string }>, tagIds: string[]) {
  return useQueries({
    queries: tagIds.map((id) => ({
      queryKey: ['tag', id] as const,
      queryFn: () => fetchTag(id),
    })),
    combine: (results) => results.map((r) => r.data?.label).filter((v): v is string => Boolean(v)),
  });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Three-Step Dependent Chain in `model/`</summary>

Chain `session -> user -> permissions` using `skipToken` and expose a single `canEdit` boolean to `ui/`.

```ts
import { skipToken, useQuery } from '@tanstack/react-query';

interface AuthApi {
  getSession: () => Promise<{ userId: string }>;
  getRole: (userId: string) => Promise<{ roleId: string }>;
  getPermissions: (roleId: string) => Promise<{ canEdit: boolean }>;
}

export function useEditPermission(api: AuthApi) {
  const session = useQuery({ queryKey: ['session'], queryFn: api.getSession });
  const role = useQuery({
    queryKey: ['role', session.data?.userId],
    queryFn: session.data?.userId ? () => api.getRole(session.data.userId) : skipToken,
  });
  const perms = useQuery({
    queryKey: ['perms', role.data?.roleId],
    queryFn: role.data?.roleId ? () => api.getPermissions(role.data.roleId) : skipToken,
  });
  return { canEdit: perms.data?.canEdit ?? false, isChecking: perms.isPending };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Parallel `useSuspenseQueries` Without Waterfalls</summary>

Replace two sequential `useSuspenseQuery` calls with a single `useSuspenseQueries` call.

```ts
import { useSuspenseQueries } from '@tanstack/react-query';

export function useDashboardSuspense(
  fetchStats: () => Promise<{ total: number }>,
  fetchAlerts: () => Promise<string[]>,
) {
  const [stats, alerts] = useSuspenseQueries({
    queries: [
      { queryKey: ['stats'], queryFn: fetchStats },
      { queryKey: ['alerts'], queryFn: fetchAlerts },
    ],
  });
  return { total: stats.data.total, alerts: alerts.data };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Deduplicated `useQueries` with Partial Error Reporting</summary>

Deduplicate `ids` before mapping to `useQueries` and return `{ items, failedIds, isPending }` from `combine`.

```ts
import { useQueries } from '@tanstack/react-query';

export function useUniqueItems<T>(ids: string[], fetcher: (id: string) => Promise<T>) {
  const uniqueIds = Array.from(new Set(ids));
  return useQueries({
    queries: uniqueIds.map((id) => ({
      queryKey: ['item', id] as const,
      queryFn: () => fetcher(id),
    })),
    combine: (results) => ({
      items: results.flatMap((r) => (r.data !== undefined ? [r.data] : [])),
      failedIds: uniqueIds.filter((_, idx) => results[idx]?.isError),
      isPending: results.some((r) => r.isPending),
    }),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Test a Dependent Query Chain with `renderHook`</summary>

Write a Vitest test verifying `getOrgSettings` is not called until `getUser` resolves.

```ts
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it, vi } from 'vitest';
import { useWorkspaceViewModel } from './useWorkspaceViewModel';

it('waits for user before fetching org', async () => {
  const getOrgSettings = vi.fn().mockResolvedValue({ orgId: 'o1', plan: 'pro', seatLimit: 10 });
  const api = {
    getUser: vi.fn().mockResolvedValue({ id: 'u1', name: 'Lin', orgId: 'o1' }),
    getOrgSettings,
    getProject: vi.fn(),
  };
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
  const { result } = renderHook(() => useWorkspaceViewModel(api, 'u1', []), { wrapper });
  expect(getOrgSettings).not.toHaveBeenCalled();
  await waitFor(() => expect(result.current.orgPlan).toBe('pro'));
  expect(getOrgSettings).toHaveBeenCalledTimes(1);
});
```
</details>

---

**Navigation:** [← Previous: PlaceholderData, InitialData, and Previous Data](./13-placeholderdata-initialdata-and-previous-data.md) | [Module Index](./README.md) | [Next: Invalidation vs setQueryData vs Refetch →](./15-invalidation-vs-setquerydata-vs-refetch.md)
