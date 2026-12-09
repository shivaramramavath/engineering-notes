# `select` and Data Shaping

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes inline `select` functions when pure, preventing redundant selector re-runs across renders.

---

## 1. Concept Overview

Backend APIs rarely return data in the exact shape every UI widget needs. A single `/api/tasks` endpoint might feed a summary badge (needing only `{ openCount }`), a sidebar (needing task titles), and a kanban board (needing grouped columns).

Instead of fetching three endpoints or transforming data inside `ui/` components, TanStack Query provides the **`select` option** on `useQuery` / `useSuspenseQuery`:

```mermaid
flowchart LR
    Cache["QueryCache Entry<br/>Raw Task[] (canonical DTO)"]
    S1["model/ useTaskCountVM<br/>select: tasks => tasks.length"]
    S2["model/ useOpenTasksVM<br/>select: filterOpenTasks"]
    UI1["ui/ BadgeView (count: number)"]
    UI2["ui/ TaskListView (tasks: Task[])"]

    Cache --> S1 --> UI1
    Cache --> S2 --> UI2
```

Crucially, **`select` does not mutate the `QueryCache`**. The cache retains the canonical server response, while each `model/` observer subscribes only to its derived slice—re-rendering only when the *selected* output changes! See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

1. **Structural Sharing on `select` Output**: TanStack Query runs structural sharing on the *result* of `select`. If `tasks` refetches in the background and a task's description changes, a `model/` hook with `select: (tasks) => tasks.length` sees the same integer and **does not re-render**.
2. **Memoization & Stability**: `select` runs whenever `data` changes *or* the `select` function reference changes. Extract pure selectors into `domain/` (stable module-level functions) or let React Compiler 1.0 memoize inline selectors.
3. **Cache vs Observer Separation**:
   - **Transform in `queryFn`**: When *every* consumer wants the normalized domain model (e.g., Zod parsing or sorting once on fetch).
   - **Transform in `select`**: When *different* consumers need different projections of the same cached data.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | `select(data)` executes inside `QueryObserver` when reading/updating snapshot, before component JSX returns. |
| **Batching Semantics** | Multiple observers on the same cache key run their own `select` independently and batch UI commits. |
| **StrictMode Behavior** | Pure `select` functions are idempotent across StrictMode double-renders. |
| **React Compiler Impact** | Auto-memoizes parameterized `select` closures in `model/` (e.g., `(items) => filterByTag(items, tag)`). |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — Pure Projection Functions & Shared Options

```ts
// features/tasks/domain/taskSelectors.ts
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly status: 'open' | 'done';
  readonly assigneeId: string | null;
}

export function selectOpenTaskCount(tasks: readonly Task[]): number {
  let count = 0;
  for (const task of tasks) {
    if (task.status === 'open') count += 1;
  }
  return count;
}

export function selectTaskTitlesByStatus(tasks: readonly Task[], status: Task['status']): string[] {
  return tasks.filter((t) => t.status === status).map((t) => t.title);
}
```

```ts
// features/tasks/api/taskQueries.ts
import { queryOptions } from '@tanstack/react-query';
import type { Task } from '../domain/taskSelectors';

export interface TaskApiClient {
  listAll(signal?: AbortSignal): Promise<Task[]>;
}

export const taskQueries = {
  all: (client: TaskApiClient) =>
    queryOptions({
      queryKey: ['tasks', 'all'] as const,
      queryFn: ({ signal }) => client.listAll(signal),
      staleTime: 60_000,
    }),
};
```

### Layer 2: `model/` — Two View-Models Sharing One Cache Entry

```ts
// features/tasks/model/useTaskBadgeViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { taskQueries, type TaskApiClient } from '../api/taskQueries';
import { selectOpenTaskCount } from '../domain/taskSelectors';

export function useTaskBadgeViewModel(client: TaskApiClient) {
  const query = useQuery({
    ...taskQueries.all(client),
    select: selectOpenTaskCount, // `query.data` is inferred as `number | undefined`
  });

  return {
    openCount: query.data ?? 0,
    isLoading: query.isPending,
  };
}
```

```ts
// features/tasks/model/useTaskTitlesViewModel.ts
import { useCallback } from 'react';
import { useQuery } from '@tanstack/react-query';
import { taskQueries, type TaskApiClient } from '../api/taskQueries';
import { selectTaskTitlesByStatus, type Task } from '../domain/taskSelectors';

export function useTaskTitlesViewModel(client: TaskApiClient, status: Task['status']) {
  // Stable callback when React Compiler is disabled; Compiler 1.0 auto-memoizes this
  const selector = useCallback(
    (tasks: readonly Task[]) => selectTaskTitlesByStatus(tasks, status),
    [status],
  );

  const query = useQuery({
    ...taskQueries.all(client),
    select: selector,
  });

  return {
    titles: query.data ?? [],
    isLoading: query.isPending,
  };
}
```

### Layer 3: `ui/` — Pure Presentational Components

```tsx
// features/tasks/ui/OpenTasksBadge.tsx
export function OpenTasksBadge({ openCount, isLoading }: { openCount: number; isLoading: boolean }) {
  return (
    <span aria-label="Open tasks count" className="px-2 py-1 text-xs rounded bg-blue-100 text-blue-800">
      {isLoading ? '…' : openCount}
    </span>
  );
}
```

```text
Output:
- Background refetch updates a task title from "Fix bug" to "Fix login bug" (status stays 'open'):
  - useTaskBadgeViewModel: openCount remains 3 -> ZERO re-render!
  - useTaskTitlesViewModel: titles array changed -> re-renders with updated title.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Writing `select` inside `ui/` components** | `ui/` should never import `useQuery` or raw DTO projection logic. | Put pure selectors in `domain/` and wire `select` in `model/`. |
| **Unstable inline `select` with heavy work (no Compiler)** | Re-runs expensive `.filter().sort()` on every parent render. | Extract pure functions to `domain/` or wrap parameterized selectors in `useCallback`. |
| **Mutating `data` inside `select` (`data.sort(...)`)** | `Array.prototype.sort` mutates the cached array in place, corrupting `QueryCache`. | Always copy first (`[...data].sort(...)`) inside `select`. |
| **Returning brand-new wrapper objects with unstable values** | `select: (d) => ({ items: d, now: Date.now() })` defeats structural sharing. | Return deterministic slices only; never call `Date.now()` or `Math.random()` in `select`. |
| **Normalizing shared DTOs in `select` instead of `queryFn`** | Duplicates identical parsing across every observer. | Parse/normalize canonical domain models once inside `queryFn`. |
| **Using `select` to trigger side effects** | `select` may run multiple times during concurrent renders. | Keep `select` 100% pure; handle side effects in `model/` mutations or event handlers. |

---

## 5. React Internals: Beneath the Abstraction

Inside `QueryObserver`, `createResult()` checks whether `options.select` is defined. If `data` is unchanged *and* the `select` function reference is `===` to the previous render's `select`, TanStack Query returns the memoized `selectResult` without calling `select` again. When `data` updates, `select(data)` runs and its output passes through `replaceEqualDeep(prevSelected, nextSelected)` (structural sharing). If `prevSelected` and `nextSelected` are deeply equal, the exact prior reference is preserved and React's `useSyncExternalStore` skips re-rendering the component.

---

## 6. Performance, Bundling & React Compiler

- **Render-Isolation**: Splitting a monolithic `useTasksQuery()` into focused `select` view-models prevents high-frequency background refetches from re-rendering unrelated header badges or counters.
- **React Compiler 1.0**: Automatically memoizes parameterized `select` closures in `model/` hooks, removing the need for manual `useCallback` boilerplate when Compiler is enabled.

---

## 7. Accessibility (a11y) & Usability

- **Focused Live Regions**: Because `OpenTasksBadge` only re-renders when `openCount` actually changes, `aria-live="polite"` announcements won't spam screen-reader users on unrelated background refetches.

---

## 8. Testing & Verification Patterns

```ts
// features/tasks/domain/taskSelectors.test.ts (pure TS, zero React)
import { describe, expect, it } from 'vitest';
import { selectOpenTaskCount, selectTaskTitlesByStatus, type Task } from './taskSelectors';

const sample: Task[] = [
  { id: '1', title: 'Write tests', status: 'open', assigneeId: null },
  { id: '2', title: 'Ship PR', status: 'done', assigneeId: 'u1' },
];

describe('taskSelectors', () => {
  it('counts open tasks', () => {
    expect(selectOpenTaskCount(sample)).toBe(1);
  });

  it('projects titles by status without mutating input', () => {
    expect(selectTaskTitlesByStatus(sample, 'done')).toEqual(['Ship PR']);
  });
});
```

```ts
// features/tasks/model/useTaskBadgeViewModel.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import type { TaskApiClient } from '../api/taskQueries';
import { useTaskBadgeViewModel } from './useTaskBadgeViewModel';

describe('useTaskBadgeViewModel', () => {
  it('derives openCount via select', async () => {
    const fakeClient: TaskApiClient = {
      listAll: vi.fn().mockResolvedValue([
        { id: '1', title: 'A', status: 'open', assigneeId: null },
        { id: '2', title: 'B', status: 'done', assigneeId: null },
      ]),
    };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useTaskBadgeViewModel(fakeClient), { wrapper });
    await waitFor(() => expect(result.current.openCount).toBe(1));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v4** | `select` supported; manual `useCallback` required for parameterized selectors. | Watch out for mutating cached arrays inside `select`. |
| **React 18 + TQ v5** | `select` works with `useSuspenseQuery` and `queryOptions` spread overrides. | TypeScript infers `TSelectData` directly on `query.data`. |
| **React 19 + TQ v5.108** | React Compiler 1.0 auto-memoizes `select` closures in `model/`. | Keep pure selectors in `domain/` for unit-testability. |

---

## 10. Security & Hardening

- **Projection as Data Minimization**: Use `select` in `model/` to pass only the minimal fields (`title`, `id`) to `ui/` views, reducing accidental exposure of internal DTO metadata in DOM attributes or logs.

---

## 11. Real-World Case Study

A notifications bell in a workspace header subscribed to `useNotificationsQuery()` (returning 50 full notification objects) and computed `unreadCount` inside JSX. Every time a notification's `updatedAt` changed, the entire header re-rendered. Moving `select: selectUnreadCount` into `model/useUnreadBadgeViewModel` isolated header re-renders strictly to unread count changes.

---

## 12. Interview Q&A

<details>
<summary>1. Does `select` modify the data stored in TanStack Query's `QueryCache`?</summary>

No. `QueryCache` stores the raw response returned by `queryFn`. `select` only transforms the data for that specific `QueryObserver`, allowing multiple components to project different shapes from one cache entry.
</details>

<details>
<summary>2. How does `select` prevent unnecessary component re-renders?</summary>

TanStack Query applies structural sharing (`replaceEqualDeep`) to the return value of `select`. If a background refetch produces a new server object whose selected slice is deeply equal to the previous slice, the observer skips re-rendering.
</details>

<details>
<summary>3. When should you transform data in `queryFn` vs `select`?</summary>

Transform in `queryFn` when *all* consumers need the same canonical normalization (e.g., Zod parsing or date parsing). Use `select` when *individual* consumers need subsets, counts, or view-specific projections.
</details>

<details>
<summary>4. Why is `data.sort(...)` inside `select` a bug?</summary>

`Array.prototype.sort` mutates the array in place, which mutates the shared `QueryCache` entry directly and can cause subtle bugs across other observers. Always clone first (`[...data].sort(...)`).
</details>

<details>
<summary>5. When does TanStack Query re-execute the `select` function?</summary>

Whenever `data` changes OR when the `select` function reference itself changes. That is why module-level functions in `domain/` or memoized callbacks are recommended.
</details>

<details>
<summary>6. Does `select` work with `useSuspenseQuery`?</summary>

Yes. Spreading `{ ...taskQueries.all(client), select: selectOpenTaskCount }` into `useSuspenseQuery` guarantees `data` is strictly `number` (never `undefined`).
</details>

<details>
<summary>7. Can `select` be used with `useInfiniteQuery`?</summary>

Yes. `select` receives `InfiniteData<TPage, TPageParam>` (`{ pages, pageParams }`), though returning `{ pages, pageParams, ... }` or a flattened array requires keeping `InfiniteData` shape if consumers expect `pages`.
</details>

<details>
<summary>8. Where should `select` functions be defined and wired?</summary>

Pure projection functions live in `domain/` (for framework-free Vitest unit tests) and are wired into `useQuery` / `useSuspenseQuery` inside `model/` view-model hooks—never in `ui/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Extract a Pure `select` Function into `domain/`</summary>

Write a pure selector returning only active user emails in lowercase.

```ts
export interface UserDto { id: string; email: string; active: boolean }

export function selectActiveEmails(users: readonly UserDto[]): string[] {
  return users.filter((u) => u.active).map((u) => u.email.toLowerCase());
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Immutable Sort in `select`</summary>

Fix a buggy `select` that sorted `tasks` in place.

```ts
import type { Task } from '../domain/taskSelectors';

export function selectTasksSortedByTitle(tasks: readonly Task[]): Task[] {
  return [...tasks].sort((a, b) => a.title.localeCompare(b.title));
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Group Items by Status in `domain/`</summary>

Create a pure selector that groups tasks into `{ open: Task[]; done: Task[] }` in a single pass.

```ts
import type { Task } from '../domain/taskSelectors';

export function groupTasksByStatus(tasks: readonly Task[]) {
  const open: Task[] = [];
  const done: Task[] = [];
  for (const t of tasks) (t.status === 'open' ? open : done).push(t);
  return { open, done };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Parameterized `select` in `model/`</summary>

Write a `model/` hook that selects tasks assigned to a specific `assigneeId`.

```ts
import { useCallback } from 'react';
import { useQuery } from '@tanstack/react-query';
import { taskQueries, type TaskApiClient } from '../api/taskQueries';
import type { Task } from '../domain/taskSelectors';

export function useAssigneeTasksVM(client: TaskApiClient, assigneeId: string) {
  const selectByAssignee = useCallback(
    (tasks: readonly Task[]) => tasks.filter((t) => t.assigneeId === assigneeId),
    [assigneeId],
  );
  return useQuery({ ...taskQueries.all(client), select: selectByAssignee });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Flatten `useInfiniteQuery` Pages via `select`</summary>

Use `select` on `useInfiniteQuery` to expose deduplicated `items` alongside `pages` and `pageParams`.

```ts
import { useInfiniteQuery, type InfiniteData } from '@tanstack/react-query';
import { projectQueries, type ProjectApiClient } from '../api/projectQueries';
import type { ProjectPage } from '../domain/project';

export function useFlatProjectsVM(client: ProjectApiClient) {
  return useInfiniteQuery({
    ...projectQueries.feed(client),
    select: (data: InfiniteData<ProjectPage, string | null>) => ({
      ...data,
      flatItems: data.pages.flatMap((p) => p.items),
    }),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Verify Render Isolation on Unrelated Cache Updates</summary>

Write a Vitest test proving that updating a task's `title` in `QueryClient` does not change the `openCount` returned by `useTaskBadgeViewModel`.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { taskQueries, type TaskApiClient } from '../api/taskQueries';
import { useTaskBadgeViewModel } from './useTaskBadgeViewModel';

describe('render isolation', () => {
  it('keeps openCount unchanged when only title changes', async () => {
    const client: TaskApiClient = {
      listAll: vi.fn().mockResolvedValue([{ id: '1', title: 'Old', status: 'open', assigneeId: null }]),
    };
    const qc = new QueryClient();
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useTaskBadgeViewModel(client), { wrapper });
    await waitFor(() => expect(result.current.openCount).toBe(1));
    act(() => {
      qc.setQueryData(taskQueries.all(client).queryKey, [
        { id: '1', title: 'New Title', status: 'open', assigneeId: null },
      ]);
    });
    expect(result.current.openCount).toBe(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: queryOptions & Type-Safe Reuse](./11-queryoptions-and-type-safe-reuse.md) | [Module Index](./README.md) | [Next: placeholderData, initialData, and Previous Data →](./13-placeholderdata-initialdata-and-previous-data.md)
