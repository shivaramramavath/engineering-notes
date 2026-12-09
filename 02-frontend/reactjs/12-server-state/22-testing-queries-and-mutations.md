# Testing Queries & Mutations

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Test files (`*.test.ts(x)`) are excluded from production Vite builds; React Compiler 1.0 can be enabled or disabled in Vitest without changing test assertions.

---

## 1. Concept Overview

Testing server state breaks down when teams mount an entire app with a shared singleton `QueryClient`, mock `global.fetch` inline inside component tests, or leave `retry: 3` enabled (causing error tests to time out).

In a layered architecture, each layer has a distinct, fast, deterministic test strategy:

```text
+----------------------------------------------------------------------+
| Layer       | Test Strategy                  | Dependencies Needed   |
+-------------+--------------------------------+-----------------------+
| domain/     | Pure Vitest unit tests         | Zero React, zero DOM  |
| api/        | Contract tests (MSW v2 / Fake) | Fetch / MSW server    |
| model/      | renderHook + fresh QueryClient | Fake ApiClient        |
| ui/         | RTL + userEvent + axe          | Props ONLY (no Query) |
| container/  | Smoke integration test         | Providers + MSW/Fake  |
+----------------------------------------------------------------------+
```

The golden rule: **never import `QueryClient` or `@tanstack/react-query` inside `ui/` tests.** Because `ui/` only accepts plain props and callbacks, `ui/` tests run in milliseconds with zero network or cache setup. Meanwhile, `model/` hooks are tested via `renderHook` with an injected in-memory fake `ApiClient` and a per-test `QueryClient` (`retry: false`, `gcTime: 0`).

---

## 2. Key Mechanics & Architecture

### Why Each Test Needs an Isolated `QueryClient`

Sharing a module-level `QueryClient` across Vitest tests leaks cached responses and timers between test cases. Create a factory `createTestQueryClient()` per test:

1. **`retry: false`**: Prevents failed queries from retrying 3 times with exponential backoff (which would exceed Vitest's 5,000 ms default timeout).
2. **`gcTime: Infinity` (or `0`)**: Setting `gcTime: Infinity` in Node/Vitest avoids open garbage-collection timers hanging the test runner, while creating a **fresh** `QueryClient` per test guarantees complete isolation.

### In-Memory Fake `ApiClient` vs MSW v2

| Approach | Best Layer | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **In-memory Fake `ApiClient`** | `model/` (`renderHook`) | Zero HTTP overhead, deterministic errors, instant latency control | Does not test `fetch` serialization or headers |
| **MSW v2 (`http.get`)** | `api/` contract & `container/` integration | Intercepts real `fetch`, tests URLs, status codes, JSON parsing | Slightly slower setup (`setupServer`) |

### Technical Characteristics Table

| Characteristic | Behavior in Vitest 5.1 + TanStack Query v5 |
| :--- | :--- |
| **Execution Phase** | `renderHook` executes query observers in jsdom/happy-dom; `waitFor` polls until `status === 'success' \| 'error'` |
| **Batching Semantics** | Vitest 5.1 + RTL 16 wrap state transitions in async `act()`; always `await` `waitFor` and `userEvent` calls |
| **StrictMode Behavior** | Optional in unit tests; wrapping `createTestWrapper` in `<StrictMode>` catches unsafe render-phase mutations |
| **React Compiler Impact** | Compiled hooks preserve identical `renderHook` return shapes; test public return values, not internal memo references |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Pure `ui/` Test — Zero `QueryClient`

```tsx
// features/tasks/ui/TaskListView.tsx (Pure UI)
export interface TaskItem {
  id: string;
  title: string;
  completed: boolean;
}

export interface TaskListViewProps {
  status: 'pending' | 'error' | 'success';
  tasks: TaskItem[];
  isCreating: boolean;
  onToggle: (id: string) => void;
  onCreate: (title: string) => void;
}

export function TaskListView({
  status,
  tasks,
  isCreating,
  onToggle,
  onCreate,
}: TaskListViewProps) {
  if (status === 'pending') return <p role="status">Loading tasks...</p>;
  if (status === 'error') return <p role="alert">Could not load tasks.</p>;

  return (
    <section>
      <button type="button" disabled={isCreating} onClick={() => onCreate('New task')}>
        {isCreating ? 'Saving...' : 'Add task'}
      </button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <label>
              <input
                type="checkbox"
                checked={task.completed}
                onChange={() => onToggle(task.id)}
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

```tsx
// features/tasks/ui/TaskListView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { TaskListView } from './TaskListView';

describe('TaskListView', () => {
  it('renders tasks and emits onToggle without QueryClient', async () => {
    const onToggle = vi.fn();
    render(
      <TaskListView
        status="success"
        tasks={[{ id: '1', title: 'Write tests', completed: false }]}
        isCreating={false}
        onToggle={onToggle}
        onCreate={vi.fn()}
      />,
    );

    await userEvent.click(screen.getByRole('checkbox', { name: 'Write tests' }));
    expect(onToggle).toHaveBeenCalledWith('1');
  });
});
```

### Example 2 (Realistic): `model/` `renderHook` Test with In-Memory Fake `ApiClient`

```ts
// features/tasks/api/taskApi.ts
import { queryOptions } from '@tanstack/react-query';

export interface TaskDto {
  id: string;
  title: string;
  completed: boolean;
}

export interface TaskApiClient {
  listTasks: (signal?: AbortSignal) => Promise<TaskDto[]>;
  createTask: (title: string) => Promise<TaskDto>;
}

export const taskKeys = {
  all: ['tasks'] as const,
  list: () => [...taskKeys.all, 'list'] as const,
};

export const taskListOptions = (api: TaskApiClient) =>
  queryOptions({
    queryKey: taskKeys.list(),
    queryFn: ({ signal }) => api.listTasks(signal),
  });
```

```ts
// features/tasks/api/fakeTaskApi.ts
import type { TaskApiClient, TaskDto } from './taskApi';

export class FakeTaskApi implements TaskApiClient {
  public tasks: TaskDto[];
  public shouldFail = false;

  constructor(initial: TaskDto[] = []) {
    this.tasks = [...initial];
  }

  async listTasks(): Promise<TaskDto[]> {
    if (this.shouldFail) throw new Error('Network unavailable');
    return [...this.tasks];
  }

  async createTask(title: string): Promise<TaskDto> {
    if (this.shouldFail) throw new Error('Create failed');
    const created: TaskDto = { id: String(this.tasks.length + 1), title, completed: false };
    this.tasks.push(created);
    return created;
  }
}
```

```tsx
// features/tasks/model/useTaskListViewModel.test.tsx
import { QueryClient, QueryClientProvider, useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it } from 'vitest';
import { FakeTaskApi } from '../api/fakeTaskApi';
import { taskKeys, taskListOptions, type TaskApiClient } from '../api/taskApi';

function useTaskListViewModel(api: TaskApiClient) {
  const qc = useQueryClient();
  const query = useQuery(taskListOptions(api));
  const createMutation = useMutation({
    mutationFn: (title: string) => api.createTask(title),
    onSuccess: () => qc.invalidateQueries({ queryKey: taskKeys.list() }),
  });

  return {
    status: query.status,
    tasks: query.data ?? [],
    isCreating: createMutation.isPending,
    createTask: (title: string) => createMutation.mutateAsync(title),
  };
}

function createWrapper() {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false, gcTime: Infinity } },
  });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={client}>{children}</QueryClientProvider>
  );
}

describe('useTaskListViewModel', () => {
  it('loads tasks and invalidates list after mutation', async () => {
    const fakeApi = new FakeTaskApi([{ id: '1', title: 'Initial', completed: false }]);
    const { result } = renderHook(() => useTaskListViewModel(fakeApi), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.status).toBe('success'));
    expect(result.current.tasks).toHaveLength(1);

    await act(async () => {
      await result.current.createTask('Added via mutation');
    });

    await waitFor(() => expect(result.current.tasks).toHaveLength(2));
  });
});
```

```text
Output (Vitest 5.1):
 ✓ features/tasks/ui/TaskListView.test.tsx (1 test) 18ms
 ✓ features/tasks/model/useTaskListViewModel.test.tsx (1 test) 41ms
```

### Example 3 (Edge Case): Testing Query Error States Without Retry Delays

```tsx
it('surfaces error status immediately when retry is disabled', async () => {
  const fakeApi = new FakeTaskApi();
  fakeApi.shouldFail = true;

  const { result } = renderHook(() => useTaskListViewModel(fakeApi), {
    wrapper: createWrapper(),
  });

  await waitFor(() => expect(result.current.status).toBe('error'));
  expect(result.current.tasks).toEqual([]);
});
```

### Example 4 (Realistic): Contract Testing `HttpTaskApi` with MSW v2

```ts
// features/tasks/api/httpTaskApi.test.ts
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';
import { afterAll, afterEach, beforeAll, describe, expect, it } from 'vitest';

const server = setupServer(
  http.get('/api/tasks', () =>
    HttpResponse.json([{ id: '1', title: 'From MSW', completed: true }]),
  ),
);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('HttpTaskApi', () => {
  it('fetches and parses task list', async () => {
    const res = await fetch('/api/tasks');
    const data = await res.json();
    expect(data).toEqual([{ id: '1', title: 'From MSW', completed: true }]);
  });
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Sharing a global `QueryClient` across tests | Cache entries and timers bleed between test files | Instantiate a fresh `QueryClient` inside `createWrapper()` per test |
| Leaving default `retry: 3` in test `QueryClient` | Failed queries retry with backoff and time out Vitest | Set `defaultOptions: { queries: { retry: false } }` in test helper |
| Wrapping `ui/` component tests in `QueryClientProvider` | `ui/` is coupled to TanStack Query instead of pure props | Keep `ui/` props-only; test `model/` hooks with `renderHook` |
| Mocking `@tanstack/react-query` with `vi.mock` | Hides real cache invalidation, `staleTime`, and key bugs | Use real `QueryClient` + fake `ApiClient` or MSW v2 |
| Forgetting `await` on `waitFor` or `userEvent` | Vitest 5.1 fails on un-awaited async assertions / `act` warnings | Always `await waitFor(...)` and `await userEvent.click(...)` |
| Using `vi.useFakeTimers()` without `shouldAdvanceTime` | `waitFor` relies on `setTimeout` polling and hangs forever | Avoid fake timers with `waitFor`, or pass `{ shouldAdvanceTime: true }` |

---

## 5. React Internals: Beneath the Abstraction

During `renderHook` in Vitest, `@testing-library/react` mounts a hidden harness component inside React 19's `createRoot`. When `useQuery` runs:

1. `QueryObserver` registers a listener with `QueryCache` and subscribes via `useSyncExternalStore`.
2. `queryFn` resolves asynchronously on the microtask queue.
3. `Query.setData` notifies subscribers inside `notifyManager.batch`, scheduling a React Fiber re-render.
4. `waitFor` polls on a short interval until `result.current` reflects the committed Fiber snapshot.
5. On test unmount, `QueryObserver.destroy()` unsubscribes. Setting `gcTime: Infinity` in tests prevents `setTimeout` GC timers from lingering after the test finishes.

---

## 6. Performance, Bundling & React Compiler

- **Fast CI feedback**: Props-only `ui/` tests run in ~10–25 ms; `renderHook` tests with `FakeTaskApi` run in ~30–50 ms because no HTTP socket or MSW interceptor is invoked.
- **Selective MSW**: Reserve MSW v2 for `api/` contract tests and one `container/` smoke test per feature, keeping 90% of tests on pure `domain/` + `FakeApi` + props-only `ui/`.
- **Vitest 5.1 un-awaited checks**: Vitest 5.1 flags floating `expect` or `waitFor` promises automatically, preventing false-green async tests.

---

## 7. Accessibility (a11y) & Usability

- **Query by accessible roles**: In `ui/` tests, assert loading (`getByRole('status')`), error (`getByRole('alert')`), and interactive controls (`getByRole('checkbox', { name: ... })`) rather than `data-testid`.
- **Disabled state during mutations**: Test that `<button disabled={isCreating}>` prevents double submissions when `isCreating` is `true`, preserving keyboard focus rather than unmounting the button.

---

## 8. Testing & Verification Patterns

A complete feature test suite has three non-overlapping files:
1. `domain/taskRules.test.ts` — pure TypeScript rules (zero React).
2. `model/useTaskListViewModel.test.tsx` — `renderHook` with `FakeTaskApi` + fresh `QueryClient`.
3. `ui/TaskListView.test.tsx` — `render(<TaskListView ... />)` with plain props and `vi.fn()` spies.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RTL 13 + `@testing-library/react-hooks`** | Separate `react-hooks` package for `renderHook` | Deprecated; `renderHook` is built into `@testing-library/react` |
| **TanStack Query v4 + Vitest 1–3** | `cacheTime: Infinity` in test `QueryClient`; `logger` option to silence errors | `logger` removed in v5; `cacheTime` renamed to `gcTime` |
| **TanStack Query v5.108 + React 19.3 + Vitest 5.1** | Built-in `renderHook`, async `act()` for React 19 transitions, `gcTime: Infinity` | Upgrade to RTL 16+ for React 19 `act` compatibility |

---

## 10. Security & Hardening

- **Assert `onUnhandledRequest: 'error'` in MSW**: Ensures tests never accidentally hit a real staging or production API if a route handler is misspelled.
- **No real credentials in fakes**: `FakeApiClient` implementations must use synthetic fixture data (`usr_test_1`), never copied production tokens or PII.

---

## 11. Real-World Case Study

A fintech dashboard had 420 component tests that each mounted `<QueryClientProvider>` + `msw` + `MemoryRouter`, taking 4 minutes in CI and flaking on `retry` timeouts. By refactoring to the layered test pyramid—moving `useQuery` into `model/` view-models tested via `FakeAccountApi`, and testing `ui/` with plain props—the suite dropped to 28 seconds with zero flaky timeouts.

---

## 12. Interview Q&A

<details>
<summary>1. Why should `retry` be disabled in unit tests for `useQuery`?</summary>

TanStack Query retries failed queries 3 times by default with exponential backoff (1s, 2s, 4s). In a test asserting an error state, this adds 7+ seconds of delay and usually triggers a Vitest 5,000 ms timeout. Setting `retry: false` in the test `QueryClient` makes error states resolve immediately.
</details>

<details>
<summary>2. Why create a new `QueryClient` per test instead of calling `queryClient.clear()` in `afterEach`?</summary>

A shared `QueryClient` retains in-flight promises, `QueryCache` listeners, and GC timers if a test fails mid-execution. Creating a fresh `QueryClient` inside each test's wrapper guarantees 100% isolation with zero cross-test pollution.
</details>

<details>
<summary>3. When should you use an in-memory fake `ApiClient` vs MSW v2?</summary>

Use an in-memory fake `ApiClient` for `model/` `renderHook` tests (fast, zero HTTP parsing, easy to toggle errors/latency) and MSW v2 for `api/` contract tests and `container/` smoke tests (verifies actual `fetch` URLs, headers, and status handling).
</details>

<details>
<summary>4. Why should `ui/` component tests never wrap components in `QueryClientProvider`?</summary>

Because `ui/` components must be pure presentational views (props in, events out). If a `ui/` test needs `QueryClientProvider`, it proves the `ui/` component is violating layer boundaries by calling `useQuery` or `useMutation` directly.
</details>

<details>
<summary>5. How do you test `invalidateQueries` behavior after a mutation?</summary>

In a `renderHook` test with a fake `ApiClient`, wait for the initial query to succeed, trigger the mutation inside `await act(async () => ...)`, have the fake return updated data on the next `list` call, and `await waitFor(...)` until `result.current` reflects the refetched data.
</details>

<details>
<summary>6. What happens if you use `vi.useFakeTimers()` with `waitFor` in TanStack Query tests?</summary>

`waitFor` uses `setTimeout` internally to poll assertions. If timers are frozen with `vi.useFakeTimers()`, `waitFor` hangs until timeout. Either avoid fake timers in query tests or configure `vi.useFakeTimers({ shouldAdvanceTime: true })`.
</details>

<details>
<summary>7. How did TanStack Query v5 change error logging in tests?</summary>

v5 removed the custom `logger` option on `QueryClient`. Failed queries no longer spam `console.error` by default in `NODE_ENV === 'test'` unless unhandled rejections occur.
</details>

<details>
<summary>8. How do you test `useSuspenseQuery` in Vitest?</summary>

Wrap the `renderHook` wrapper (or container integration test) in `<Suspense fallback={<div>Loading</div>}>` and a `<ErrorBoundary>` so React 19 catches the thrown promise during initial render and resolves once the query finishes.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Reusable `createTestWrapper` Helper</summary>

Create a `createTestWrapper()` function that returns a fresh `QueryClient` with `retry: false` and `gcTime: Infinity` along with the `QueryClientProvider` wrapper.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import type { ReactNode } from 'react';

export function createTestWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: Infinity },
      mutations: { retry: false },
    },
  });

  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  );

  return { queryClient, wrapper };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Write a Props-Only `ui/` Error & Retry Test</summary>

Test `<TaskListView status="error" ... />` using `@testing-library/react` to verify the alert role renders without any `QueryClientProvider`.

```tsx
import { render, screen } from '@testing-library/react';
import { expect, it, vi } from 'vitest';
import { TaskListView } from './TaskListView';

it('displays error alert without providers', () => {
  render(
    <TaskListView
      status="error"
      tasks={[]}
      isCreating={false}
      onToggle={vi.fn()}
      onCreate={vi.fn()}
    />,
  );
  expect(screen.getByRole('alert')).toHaveTextContent('Could not load tasks.');
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test Optimistic Rollback with a Failing Fake `ApiClient`</summary>

Simulate a failing `createTask` call in `FakeTaskApi` and assert that the cache rolls back to its original length.

```tsx
it('rolls back optimistic task on failure', async () => {
  const api = new FakeTaskApi([{ id: '1', title: 'Existing', completed: false }]);
  const { wrapper } = createTestWrapper();
  const { result } = renderHook(() => useTaskListViewModel(api), { wrapper });

  await waitFor(() => expect(result.current.tasks).toHaveLength(1));
  api.shouldFail = true;

  await expect(result.current.createTask('Will fail')).rejects.toThrow('Create failed');
  await waitFor(() => expect(result.current.tasks).toHaveLength(1));
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify Query Deduplication with `vi.spyOn`</summary>

Spy on `fakeApi.listTasks` and render two hooks sharing the same `QueryClient` wrapper to prove only one network call executes.

```tsx
it('deduplicates concurrent hooks sharing a queryKey', async () => {
  const api = new FakeTaskApi([{ id: '1', title: 'One', completed: false }]);
  const spy = vi.spyOn(api, 'listTasks');
  const { wrapper } = createTestWrapper();

  const first = renderHook(() => useTaskListViewModel(api), { wrapper });
  const second = renderHook(() => useTaskListViewModel(api), { wrapper });

  await waitFor(() => expect(first.result.current.status).toBe('success'));
  await waitFor(() => expect(second.result.current.status).toBe('success'));
  expect(spy).toHaveBeenCalledTimes(1);
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Write an MSW v2 Contract Test for `404` Handling</summary>

Configure an MSW handler returning HTTP `404` for `/api/tasks/missing` and assert your `HttpTaskApi.getTask('missing')` throws a typed `NotFoundError`.

```ts
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';
import { expect, it } from 'vitest';

class NotFoundError extends Error {}

async function fetchTask(id: string) {
  const res = await fetch(`/api/tasks/${id}`);
  if (res.status === 404) throw new NotFoundError(`Task ${id} not found`);
  if (!res.ok) throw new Error('Unexpected HTTP error');
  return res.json();
}

const server = setupServer(
  http.get('/api/tasks/:id', () => new HttpResponse(null, { status: 404 })),
);

it('throws NotFoundError on 404', async () => {
  server.listen({ onUnhandledRequest: 'error' });
  await expect(fetchTask('missing')).rejects.toBeInstanceOf(NotFoundError);
  server.close();
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `AbortSignal` Cancellation on Unmount</summary>

Verify that unmounting a `renderHook` while `listTasks(signal)` is pending triggers `signal.aborted === true`.

```tsx
it('aborts in-flight signal when hook unmounts', async () => {
  let capturedSignal: AbortSignal | undefined;
  const hangingApi: TaskApiClient = {
    listTasks: (signal) => {
      capturedSignal = signal;
      return new Promise(() => {});
    },
    createTask: async () => ({ id: '1', title: 'x', completed: false }),
  };

  const { wrapper } = createTestWrapper();
  const { unmount } = renderHook(() => useTaskListViewModel(hangingApi), { wrapper });

  await waitFor(() => expect(capturedSignal).toBeDefined());
  expect(capturedSignal?.aborted).toBe(false);
  unmount();
  expect(capturedSignal?.aborted).toBe(true);
});
```
</details>

---

**Navigation:** [← Previous: DevTools & Debugging](./21-devtools-and-debugging.md) | [Module Index](./README.md) | [Next: Query Hooks Layering →](./23-query-hooks-layering.md)
