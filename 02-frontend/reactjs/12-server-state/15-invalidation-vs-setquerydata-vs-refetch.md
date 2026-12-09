# Invalidation vs `setQueryData` vs `refetch`

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Mutation callbacks (`onSuccess`, `onSettled`) live in `model/` hooks; `ui/` receives plain event callbacks (`onToggleTask`) with zero `QueryClient` awareness.

---

## 1. Concept Overview

After a mutation succeeds—or when an external event arrives—you have three primary mechanisms to synchronize the TanStack Query cache:
1. **`queryClient.invalidateQueries({ queryKey })`**: Marks matching queries as **stale** and triggers background refetches for **active** observers (those currently mounted). Inactive queries wait until their next mount to refetch.
2. **`queryClient.setQueryData(queryKey, updater)`**: Synchronously patches cached data in memory with **zero network request**. Ideal when the mutation response already returns the updated entity.
3. **`refetch()` / `queryClient.refetchQueries(...)`**: Forces an immediate network fetch regardless of `staleTime` (and on `useQuery().refetch()`, even bypasses `enabled: false`).

```text
Mutation Succeeds
  ├── Server returns full updated item? ──▶ setQueryData (0ms, 0 extra HTTP)
  ├── Need server-computed totals/sorts? ─▶ invalidateQueries (stale + active refetch)
  └── User clicked "Force Sync" button? ──▶ refetch() / refetchQueries (immediate)
```

### When to Use
- **`invalidateQueries`**: Default choice after mutations when lists, counts, or permissions might be affected on the server.
- **`setQueryData`**: Instant cache updates when the mutation response returns the exact updated record, or during optimistic updates in `onMutate`.
- **`refetch`**: Explicit user-triggered "Refresh" buttons or polling overrides.

### When NOT to Use
- Do **not** mutate `oldData` in place inside `setQueryData` (e.g., `old.push(item); return old;`)—TanStack Query compares references and will skip re-rendering. Always return a new immutable reference.

---

## 2. Key Mechanics & Architecture

1. **`invalidateQueries` Matching & `refetchType`**:
   - Prefix-matches `queryKey` by default (`['tasks']` invalidates `['tasks', 'list']` and `['tasks', 'detail', '1']`). Pass `exact: true` to target a single key.
   - `refetchType` defaults to `'active'`. Use `'all'` to refetch inactive queries in the background, or `'none'` to only mark stale without triggering any immediate network request.
2. **`setQueryData` Updater Semantics**:
   - `queryClient.setQueryData<Task[]>(key, (old) => ...)`: If the updater returns `undefined`, TanStack Query **bails out** and leaves the existing cache entry untouched (critical when patching a query that hasn't been fetched yet).
   - `setQueriesData({ queryKey }, updater)` patches *all* matching queries (e.g., multiple paginated/filtered task lists).
3. **`refetch()` vs `invalidateQueries()`**:
   - `invalidateQueries` respects `enabled: false` and `refetchType`, and returns a Promise that resolves once active refetches finish (unless `await` is omitted).
   - `useQuery().refetch()` always fires `queryFn` immediately (unless `skipToken` is used).

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `setQueryData` updates `QueryCache` synchronously; `invalidateQueries` / `refetchQueries` schedule async `Query.fetch()`. |
| **Batching Semantics** | Multiple `setQueryData` or `invalidateQueries` calls in the same synchronous tick are batched via `notifyManager` into one React render. |
| **StrictMode Behavior** | Cache mutations happen in event/mutation callbacks, not render, so StrictMode double-renders do not duplicate invalidations. |
| **React Compiler Impact** | Returning new immutable arrays/objects from `setQueryData` aligns with React Compiler's immutability assumptions. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/task.ts` (Pure Domain Rules)
```ts
export interface Task {
  id: string;
  title: string;
  completed: boolean;
}

export function toggleTaskInList(tasks: readonly Task[], updated: Task): Task[] {
  return tasks.map((t) => (t.id === updated.id ? updated : t));
}
```

### Layer 2: `api/taskApi.ts` (Interface & Key Factory)
```ts
import { queryOptions } from '@tanstack/react-query';
import type { Task } from '../domain/task';

export interface TaskApiClient {
  listTasks(filter: 'all' | 'open', signal?: AbortSignal): Promise<Task[]>;
  toggleTask(taskId: string, completed: boolean): Promise<Task>;
}

export const taskKeys = {
  all: ['tasks'] as const,
  list: (filter: 'all' | 'open') => ['tasks', 'list', filter] as const,
};

export const taskListOptions = (api: TaskApiClient, filter: 'all' | 'open') =>
  queryOptions({
    queryKey: taskKeys.list(filter),
    queryFn: ({ signal }) => api.listTasks(filter, signal),
    staleTime: 30_000,
  });
```

### Layer 3: `model/useTasksViewModel.ts` (`setQueryData` + `invalidateQueries` + `refetch`)
```tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { taskKeys, taskListOptions, type TaskApiClient } from '../api/taskApi';
import { toggleTaskInList, type Task } from '../domain/task';

export function useTasksViewModel(api: TaskApiClient, filter: 'all' | 'open') {
  const queryClient = useQueryClient();
  const listQuery = useQuery(taskListOptions(api, filter));

  const toggleMutation = useMutation({
    mutationFn: ({ id, completed }: { id: string; completed: boolean }) =>
      api.toggleTask(id, completed),
    onSuccess: (updatedTask) => {
      // 1. Instant patch across all cached task lists (zero extra GET)
      queryClient.setQueriesData<Task[]>({ queryKey: taskKeys.all }, (old) =>
        old ? toggleTaskInList(old, updatedTask) : undefined,
      );
      // 2. Mark lists stale so filtered 'open' lists reconcile with server truth
      void queryClient.invalidateQueries({
        queryKey: taskKeys.all,
        refetchType: 'active',
      });
    },
  });

  return {
    tasks: listQuery.data ?? [],
    isLoading: listQuery.isPending,
    isRefreshing: listQuery.isRefetching,
    onToggleTask: (id: string, nextCompleted: boolean) =>
      toggleMutation.mutate({ id, completed: nextCompleted }),
    onForceRefresh: () => void listQuery.refetch(),
  };
}
```

### Layer 4: `ui/TaskListView.tsx` (Pure Presentational Component)
```tsx
import type { Task } from '../domain/task';

export interface TaskListViewProps {
  tasks: Task[];
  isLoading: boolean;
  isRefreshing: boolean;
  onToggleTask: (id: string, nextCompleted: boolean) => void;
  onForceRefresh: () => void;
}

export function TaskListView({
  tasks,
  isLoading,
  isRefreshing,
  onToggleTask,
  onForceRefresh,
}: TaskListViewProps) {
  if (isLoading) return <p role="status">Loading tasks...</p>;

  return (
    <section aria-label="Tasks">
      <button type="button" onClick={onForceRefresh} disabled={isRefreshing}>
        {isRefreshing ? 'Refreshing...' : 'Refresh'}
      </button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <label>
              <input
                type="checkbox"
                checked={task.completed}
                onChange={(e) => onToggleTask(task.id, e.target.checked)}
              />
              {task.title}
            </label>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### Failure Mode & Fix: Returning `queryClient.invalidateQueries` in `onSuccess`
```tsx
// ✅ If you want mutation.isPending to stay true until the refetch finishes, return the Promise:
onSuccess: () => queryClient.invalidateQueries({ queryKey: taskKeys.all }),

// ✅ If you want the mutation to finish immediately and refetch in the background, do NOT return it:
onSuccess: () => {
  void queryClient.invalidateQueries({ queryKey: taskKeys.all });
},
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mutating `old` in `setQueryData((old) => { old.push(x); return old; })` | Same object reference fails `Object.is` equality check, so React does not re-render. | Return a new array/object via pure `domain/` helper (`[...old, x]`). |
| Calling `invalidateQueries()` with no `queryKey` | Invalidates every single query in the entire app cache. | Always scope invalidation with a key factory (`taskKeys.all`). |
| Returning `[]` from `setQueryData` when `old` is `undefined` | Creates a fake empty cache entry for a query that was never fetched, hiding loading states. | Return `undefined` when `old` is `undefined` so `setQueryData` bails out. |
| Calling `queryClient.invalidateQueries` inside `ui/` click handlers | Leaks cache orchestration into presentational components. | Pass `onForceRefresh` / `onToggleTask` callbacks from `model/` to `ui/`. |
| Using `refetchQueries` when `invalidateQueries` was intended | `refetchQueries` forces fetches even for queries you only wanted marked stale. | Use `invalidateQueries` with `refetchType: 'active'` (the default). |
| Expecting `setQueryData` to trigger `onSuccess` or `staleTime` reset if misconfigured | `setQueryData` updates `dataUpdatedAt` to `Date.now()`, making the query fresh for `staleTime`. | Follow `setQueryData` with `invalidateQueries` if server-derived fields still need reconciliation. |

---

## 5. React Internals: Beneath the Abstraction

1. **`setQueryData(key, updater)`**: Calls `QueryCache.find(key)` (or creates a `Query` if `updater` returns a defined value), executes `query.setData(nextData)`, updates `dataUpdatedAt`, and notifies all subscribed `QueryObserver`s via `notifyManager`.
2. **`invalidateQueries(filters)`**: Iterates matching queries in `QueryCache`, sets `query.state.isInvalidated = true`, and for queries matching `refetchType` (`active` by default), calls `query.fetch()`.
3. **`refetch()`**: Calls `QueryObserver.refetch()`, which invokes `query.fetch()` directly, ignoring `staleTime` and `isInvalidated`.

---

## 6. Performance, Bundling & React Compiler

- **Zero-network updates**: Combining `setQueryData` with `invalidateQueries({ refetchType: 'none' })` updates the UI instantly while deferring network revalidation until the user revisits or remounts the view.
- **Granular keys**: Well-structured `queryKey` hierarchies (`['tasks', 'list', filter]` vs `['tasks', 'detail', id]`) prevent invalidating a detail view when only a list summary changed, or vice versa.

---

## 7. Accessibility (a11y) & Usability

- **Button feedback during manual `refetch()`**: Disable or indicate `aria-busy={isRefreshing}` / `"Refreshing..."` on the manual refresh button so screen reader and keyboard users know a sync is in flight.
- **Avoid jarring layout jumps**: Prefer `setQueryData` + background `invalidateQueries` over `resetQueries` (which wipes `data` back to `undefined` and flashes a full loading skeleton).

---

## 8. Testing & Verification Patterns

### 1. `domain/` Pure Test
```ts
import { describe, expect, it } from 'vitest';
import { toggleTaskInList } from './task';

describe('toggleTaskInList', () => {
  it('returns a new array with the updated task', () => {
    const original = [{ id: '1', title: 'Write tests', completed: false }];
    const next = toggleTaskInList(original, { id: '1', title: 'Write tests', completed: true });
    expect(next).not.toBe(original);
    expect(next[0]?.completed).toBe(true);
  });
});
```

### 2. `model/` `renderHook` Test Verifying Cache Patch + Invalidation
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import type { TaskApiClient } from '../api/taskApi';
import { useTasksViewModel } from './useTasksViewModel';

describe('useTasksViewModel', () => {
  it('patches cache via setQueriesData and invalidates on toggle', async () => {
    const client = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const invalidateSpy = vi.spyOn(client, 'invalidateQueries');
    const api: TaskApiClient = {
      listTasks: vi.fn().mockResolvedValue([{ id: '1', title: 'Audit', completed: false }]),
      toggleTask: vi.fn().mockResolvedValue({ id: '1', title: 'Audit', completed: true }),
    };

    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={client}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useTasksViewModel(api, 'all'), { wrapper });

    await waitFor(() => expect(result.current.tasks).toHaveLength(1));
    await act(async () => {
      result.current.onToggleTask('1', true);
    });

    await waitFor(() => expect(result.current.tasks[0]?.completed).toBe(true));
    expect(invalidateSpy).toHaveBeenCalledWith({ queryKey: ['tasks'], refetchType: 'active' });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v3/v4** | `invalidateQueries(['tasks'])` positional key; `refetchActive` / `refetchInactive` booleans. | Replaced in v5 by single-object `{ queryKey, refetchType: 'active' \| 'inactive' \| 'all' \| 'none' }`. |
| **Query v5.0** | `setQueryData` + `setQueriesData` require exact/filter objects; `resetQueries` clears data to `initialData`/`undefined`. | Audit `invalidateQueries` calls to use `{ queryKey }` object syntax. |
| **React 19.3 + Query v5.108** | Seamless batching with React 19 transitions and `useOptimistic` / `onMutate` rollbacks. | Keep cache orchestration in `model/` hooks and pass plain callbacks to `ui/`. |

---

## 10. Security & Hardening

- **Validate patched data**: When using `setQueryData` with partial client inputs (e.g., optimistic updates), validate or shape data through `domain/` mappers so malformed state never enters the cache.
- **Clear cache on logout**: Call `queryClient.clear()` in your auth/session teardown handler so user A's cached queries are never visible to user B on a shared device.

---

## 11. Real-World Case Study

**Scenario**: An e-commerce admin table with 500 orders across 5 filter tabs (`all`, `pending`, `shipped`) had sluggish UI updates after marking an order as shipped.
- **Before**: `onSuccess` called `await queryClient.invalidateQueries()` (no key, blocking `isPending` until all active tables refetched).
- **After**: `model/useOrdersViewModel` used `setQueriesData({ queryKey: orderKeys.lists() })` to update the row across all cached tabs instantaneously, then fired non-blocking `invalidateQueries({ queryKey: orderKeys.lists(), refetchType: 'active' })`. Perceived latency dropped from 480 ms to < 16 ms.

---

## 12. Interview Q&A

<details>
<summary>1. When should you prefer `setQueryData` over `invalidateQueries`?</summary>

Prefer `setQueryData` when the mutation response already contains the authoritative updated resource and you want instant UI feedback without an extra GET request. Use `invalidateQueries` when the server computes derived fields (totals, sorting, permissions) that the client cannot reliably replicate.
</details>

<details>
<summary>2. What does `invalidateQueries` do to inactive queries?</summary>

By default (`refetchType: 'active'`), it marks inactive queries as stale without triggering a network request. They will refetch automatically the next time a component mounts and subscribes to them.
</details>

<details>
<summary>3. Why should `setQueryData` return `undefined` if `oldData` is `undefined`?</summary>

Returning `undefined` tells TanStack Query to abort the update. If you return a fallback like `[]`, you populate the cache with synthetic empty data, preventing the real initial fetch or masking loading states.
</details>

<details>
<summary>4. How does `await queryClient.invalidateQueries(...)` inside `onSuccess` affect `useMutation`?</summary>

If you `return` the Promise from `onSuccess` (or `onSettled`), `mutation.isPending` stays `true` until the invalidation refetches complete. If you fire-and-forget (`void queryClient.invalidateQueries(...)`), `isPending` flips to `false` immediately.
</details>

<details>
<summary>5. What is the difference between `invalidateQueries` and `resetQueries`?</summary>

`invalidateQueries` keeps existing `data` visible while marking it stale and refetching in the background (`isFetching: true`). `resetQueries` clears the cache entry back to `initialData` or `undefined` (`status: 'pending'`), causing loading skeletons to reappear.
</details>

<details>
<summary>6. How does `refetch()` behave if `staleTime` is `Infinity`?</summary>

`refetch()` bypasses `staleTime` completely and forces a network request (unless the query uses `skipToken`).
</details>

<details>
<summary>7. How do you update multiple paginated or filtered caches at once?</summary>

Use `queryClient.setQueriesData({ queryKey: ['tasks', 'list'] }, updater)` to iterate all matching cache entries in one batched pass.
</details>

<details>
<summary>8. Why must `setQueryData` never mutate `oldData` in place?</summary>

TanStack Query relies on reference equality (`Object.is`) and structural sharing to detect changes. Mutating `oldData` in place preserves the same reference, so subscribed components will not re-render.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Safe `setQueryData` Cache Patch</summary>

Write an immutable `setQueryData` call that appends a newly created `Note` only if the list is already cached.

```ts
import type { QueryClient } from '@tanstack/react-query';

interface Note { id: string; text: string }

export function appendNoteToCache(qc: QueryClient, newNote: Note) {
  qc.setQueryData<Note[]>(['notes'], (old) => (old ? [...old, newNote] : undefined));
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Exact vs Prefix Invalidation</summary>

Invalidate only the specific `['invoice', id]` detail query without refetching `['invoice', 'list']`.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function invalidateInvoiceDetail(qc: QueryClient, id: string) {
  return qc.invalidateQueries({ queryKey: ['invoice', id], exact: true });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Stale-Only Mark Without Immediate Network Call</summary>

Mark all `['analytics']` queries stale after a background import without triggering immediate refetches until the user opens the Analytics tab.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function markAnalyticsStale(qc: QueryClient) {
  return qc.invalidateQueries({ queryKey: ['analytics'], refetchType: 'none' });
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `setQueriesData` Across Filtered Caches</summary>

Update a user's `displayName` across all cached `['users', 'list', ...]` queries.

```ts
import type { QueryClient } from '@tanstack/react-query';

interface User { id: string; displayName: string }

export function patchUserInAllLists(qc: QueryClient, updated: User) {
  qc.setQueriesData<User[]>({ queryKey: ['users', 'list'] }, (old) =>
    old ? old.map((u) => (u.id === updated.id ? updated : u)) : undefined,
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Keeping `isPending` Active Until Invalidation Resolves</summary>

Configure a `useMutation` hook in `model/` that disables the submit button until both the `POST` and the subsequent list refetch finish.

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

export function useCreateItem(createItem: (name: string) => Promise<void>) {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: createItem,
    onSuccess: () => qc.invalidateQueries({ queryKey: ['items'] }),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `setQueryData` Bailout Behavior</summary>

Verify with Vitest that `appendNoteToCache` does not create a cache entry when `['notes']` is uncached.

```ts
import { QueryClient } from '@tanstack/react-query';
import { expect, it } from 'vitest';

it('bails out when cache entry is absent', () => {
  const qc = new QueryClient();
  qc.setQueryData(['notes'], (old: unknown[] | undefined) => (old ? [...old, { id: '1' }] : undefined));
  expect(qc.getQueryData(['notes'])).toBeUndefined();
});
```
</details>

---

**Navigation:** [← Previous: Dependent and Parallel Queries](./14-dependent-and-parallel-queries.md) | [Module Index](./README.md) | [Next: Prefetching and Route Loaders →](./16-prefetching-and-route-loaders.md)
