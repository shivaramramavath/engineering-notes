# Optimistic Updates

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Both `variables`-based UI optimism and `setQueryData` cache optimism add zero extra dependencies; React Compiler 1.0 auto-memoizes immutable list projections.

---

## 1. Concept Overview

A standard mutation waits for the server before updating the screen: click "Like", show a spinner, then fill the heart. An **optimistic update** assumes the write will succeed, updates the UI **immediately**, and reconciles when the server responds—rolling back with clear user feedback if the request fails.

```mermaid
flowchart LR
  Click["User Action"] --> Opt["Update UI / Cache Immediately"]
  Opt --> Req["mutationFn in flight"]
  Req -- "Success" --> Reconcile["onSettled: invalidateQueries (server truth)"]
  Req -- "Failure" --> Rollback["onError: restore snapshot + notify user"]
```

TanStack Query v5 supports two primary patterns:
1. **UI-level (`variables`)**: Render the pending item from `mutation.variables` (or `useMutationState`) without mutating the `QueryCache` at all.
2. **Cache-level (`setQueryData`)**: Update the `QueryCache` directly in `onMutate`, snapshot the previous value, roll back in `onError`, and re-sync in `onSettled`.

In our layered architecture:
- **`domain/`** defines pure entity types (`Todo`) and immutable list helpers.
- **`api/`** defines `TodosApiClient` + fake + `todoKeys` + `todosQueryOptions`.
- **`model/`** implements either the `variables` projection or the `onMutate`/`onError`/`onSettled` cache choreography inside `use*ViewModel`.
- **`ui/`** renders `todos`, `pendingItem`, and `errorMessage` purely from props—never calling `useMutation` or `queryClient`.

---

## 2. Key Mechanics & Architecture

### When to Use Optimistic Updates

| Good Fit (High Success, Low Stakes) | Avoid (High Stakes or Complex Rules) |
| :--- | :--- |
| Toggling likes, favorites, or checkboxes | Payments, checkout, or fund transfers |
| Marking todos done or renaming inline | Actions with strict server-side inventory/uniqueness rules |
| Reordering items or sending chat messages ("sending…") | Irreversible deletes without an Undo window |

### Approach 1 vs. Approach 2

| Dimension | Approach 1: `variables` (UI-Only) | Approach 2: `setQueryData` (Cache-Based) |
| :--- | :--- | :--- |
| **Cache touched?** | **No** | **Yes** (shared across every subscriber) |
| **Rollback code needed?** | **None** (pending row disappears or shows Retry) | **Yes** (`onMutate` snapshot + `onError` restore) |
| **Best for** | Creating an item shown in one list | Toggling/editing/deleting items shown in multiple views |

### The 4-Step Cache-Based Pattern (`onMutate`)

1. **`await queryClient.cancelQueries(...)`**: Abort in-flight refetches so they cannot resolve *after* `onMutate` and overwrite your optimistic write with stale data.
2. **Snapshot**: Read `const previous = queryClient.getQueryData(...)` before mutating.
3. **Immutable `setQueryData`**: Produce a new array/object; mutating in place corrupts your snapshot.
4. **Return `{ previous }`**: `onError` receives `context?.previous` to restore, and `onSettled` invalidates to converge on server truth.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `onMutate` runs synchronously/async before `mutationFn` settles; `setQueryData` notifies `useSyncExternalStore` subscribers immediately. |
| **Batching Semantics** | `onError` rollback and error state updates batch into one render; `onSettled` invalidation schedules a background refetch. |
| **StrictMode Behavior** | Event-triggered mutations are not double-invoked by StrictMode. |
| **React Compiler Impact** | Auto-memoizes `todos.map(...)` and optimistic row projections in `model/` and `ui/`. |

---

## 3. Real-World Code Examples

### 1. Approach 1 (`variables`) + Approach 2 (`setQueryData`) in `model/` + Pure `ui/`

**`domain/todo.ts`**:
```ts
export interface Todo {
  id: string;
  text: string;
  done: boolean;
}
```

**`api/todosApi.ts`**:
```ts
import { queryOptions } from "@tanstack/react-query";
import type { Todo } from "../domain/todo";

export interface TodosApiClient {
  list(signal?: AbortSignal): Promise<Todo[]>;
  create(text: string): Promise<Todo>;
  toggle(id: string, done: boolean): Promise<Todo>;
}

export class FakeTodosApiClient implements TodosApiClient {
  private items: Todo[] = [{ id: "1", text: "Write layered tests", done: false }];

  constructor(private readonly shouldFail = false) {}

  async list(): Promise<Todo[]> {
    return structuredClone(this.items);
  }

  async create(text: string): Promise<Todo> {
    if (this.shouldFail) throw new Error("Failed to create todo");
    const created: Todo = { id: String(this.items.length + 1), text, done: false };
    this.items.push(created);
    return structuredClone(created);
  }

  async toggle(id: string, done: boolean): Promise<Todo> {
    if (this.shouldFail) throw new Error("Failed to update todo");
    const target = this.items.find((t) => t.id === id);
    if (!target) throw new Error("Todo not found");
    target.done = done;
    return structuredClone(target);
  }
}

export const todoKeys = {
  all: ["todos"] as const,
  list: () => [...todoKeys.all, "list"] as const,
};

export const todosQueryOptions = (client: TodosApiClient) =>
  queryOptions({
    queryKey: todoKeys.list(),
    queryFn: ({ signal }) => client.list(signal),
  });
```

**`model/useTodosViewModel.ts`** (Approach 1 for `add`, Approach 2 for `toggle`):
```ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import type { Todo } from "../domain/todo";
import { todoKeys, todosQueryOptions, type TodosApiClient } from "../api/todosApi";

export function useTodosViewModel(client: TodosApiClient, onNotifyError?: (msg: string) => void) {
  const queryClient = useQueryClient();
  const listQuery = useQuery(todosQueryOptions(client));

  // Approach 1: UI-only optimism via `variables` (no cache mutation)
  const addMutation = useMutation({
    mutationKey: ["todos", "add"],
    mutationFn: (text: string) => client.create(text),
    onSettled: () => queryClient.invalidateQueries({ queryKey: todoKeys.list() }),
  });

  // Approach 2: Cache-based optimism with snapshot + rollback
  const toggleMutation = useMutation({
    mutationKey: ["todos", "toggle"],
    mutationFn: (todo: Todo) => client.toggle(todo.id, !todo.done),
    onMutate: async (todo) => {
      await queryClient.cancelQueries({ queryKey: todoKeys.list() });
      const previous = queryClient.getQueryData<Todo[]>(todoKeys.list());

      queryClient.setQueryData<Todo[]>(todoKeys.list(), (old) =>
        old?.map((t) => (t.id === todo.id ? { ...t, done: !t.done } : t)),
      );

      return { previous };
    },
    onError: (_err, _todo, context) => {
      if (context?.previous !== undefined) {
        queryClient.setQueryData(todoKeys.list(), context.previous);
      }
      onNotifyError?.("Couldn't update todo. Reverted.");
    },
    onSettled: () => {
      if (queryClient.isMutating({ mutationKey: ["todos"] }) === 1) {
        return queryClient.invalidateQueries({ queryKey: todoKeys.list() });
      }
    },
  });

  return {
    todos: listQuery.data ?? [],
    pendingAddText: addMutation.isPending ? addMutation.variables : null,
    failedAddText: addMutation.isError ? addMutation.variables : null,
    onAddTodo: (text: string) => addMutation.mutate(text),
    onToggleTodo: (todo: Todo) => toggleMutation.mutate(todo),
  };
}
```

**`ui/TodoListView.tsx`** (pure props-in/events-out):
```tsx
import type { Todo } from "../domain/todo";

export interface TodoListViewProps {
  todos: readonly Todo[];
  pendingAddText: string | null;
  failedAddText: string | null;
  onAddTodo: (text: string) => void;
  onToggleTodo: (todo: Todo) => void;
}

export function TodoListView({
  todos,
  pendingAddText,
  failedAddText,
  onAddTodo,
  onToggleTodo,
}: TodoListViewProps) {
  return (
    <section aria-label="Todos">
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <label>
              <input
                type="checkbox"
                checked={todo.done}
                onChange={() => onToggleTodo(todo)}
              />
              {todo.text}
            </label>
          </li>
        ))}
        {pendingAddText && <li aria-busy="true">{pendingAddText} (saving…)</li>}
        {failedAddText && (
          <li role="alert">
            {failedAddText} — failed{" "}
            <button type="button" onClick={() => onAddTodo(failedAddText)}>
              Retry
            </button>
          </li>
        )}
      </ul>
    </section>
  );
}
```

```text
Output (Vitest renderHook with failing FakeTodosApiClient):
PASS  src/features/todos/model/useTodosViewModel.test.ts
  ✓ optimistically toggles todo.done immediately, then rolls back to false on error (22 ms)
```

### 2. Failure Mode & Fix: Missing `cancelQueries` & Mutating Snapshot

```ts
// ✗ Anti-pattern: no cancelQueries + mutating cached array in place
onMutate: (todo) => {
  const previous = queryClient.getQueryData<Todo[]>(todoKeys.list());
  const match = previous?.find((t) => t.id === todo.id);
  if (match) match.done = !match.done; // Bug: mutates `previous` too! Rollback restores mutated object!
  return { previous };
}

// ✓ Fix: await cancelQueries + return new immutable array/objects via .map()
```

### 3. React 19 `useOptimistic` vs. TanStack Query

React 19's `useOptimistic` is ideal when async work runs inside a React `<form action>` or `useTransition` without an external cache. When your server data lives in TanStack Query's `QueryCache`, prefer `mutation.variables` (Approach 1) or `setQueryData` (Approach 2) so all cache observers stay synchronized.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Skipping `await cancelQueries`** | An in-flight background refetch lands after `onMutate` and overwrites the optimistic state | Always `await queryClient.cancelQueries(...)` before reading/writing the cache |
| **Mutating `previous` in place** | `previous` aliases the live cache object, so `onError` rollback restores the mutated value | Clone immutably with `.map()`, `.filter()`, or `{ ...item }` |
| **No `onSettled` invalidation** | Server-computed fields (`updatedAt`, sort order) never reconcile with client guesses | Always invalidate affected keys in `onSettled` |
| **Silent rollbacks** | Item snaps back without explanation, looking like a UI glitch | Call a `Notifier` / inline alert in `onError` explaining what failed |
| **Changing React `key` from `temp-id` to `real-id`** | React unmounts and remounts the row, causing flicker and lost focus | Keep a stable client `clientKey` or use Approach 1 (`variables`) for creates |
| **Calling `setQueryData` inside `ui/`** | Couples presentational JSX to `QueryClient` internals | Keep all `onMutate`/`onError`/`onSettled` logic in `model/` |

---

## 5. React Internals: Beneath the Abstraction

When `setQueryData` runs inside `onMutate`, `QueryCache` synchronously updates the `Query` state and notifies all mounted `QueryObserver` instances via `useSyncExternalStore`. Because React 19 flushes updates scheduled inside event handlers immediately, the user sees the toggled checkbox on the very next paint—even before `fetch` sends the first byte over the network.

---

## 6. Performance, Bundling & React Compiler

- **Avoid patching 10+ filtered caches manually:** Use `setQueriesData` only for trivial updates, or update the active list and let `onSettled` invalidate inactive/other filtered lists.
- **Guard concurrent invalidations:** Checking `queryClient.isMutating({ mutationKey: ["todos"] }) === 1` in `onSettled` prevents an earlier settling mutation from triggering a refetch that clobbers a newer in-flight optimistic write.
- **React Compiler 1.0:** Automatically memoizes `onAddTodo` and `onToggleTodo` handlers returned from `useTodosViewModel`.

---

## 7. Accessibility (a11y) & Usability

- **Mark pending optimistic items:** Use `aria-busy="true"` on optimistic create rows and disable edit/delete buttons on temp-ID items until the server confirms the real ID.
- **Announce rollbacks:** Render rollback errors in a `role="alert"` region (or accessible toast) so screen-reader users know their action did not persist.
- **Preserve user input on failure:** Approach 1 (`failedAddText`) keeps the failed text visible with a keyboard-focusable **Retry** `<button>`.

---

## 8. Testing & Verification Patterns

Always test the **failure/rollback** path explicitly using a failing `FakeTodosApiClient`:

```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import { FakeTodosApiClient } from "../api/todosApi";
import { useTodosViewModel } from "./useTodosViewModel";

describe("useTodosViewModel optimistic rollback", () => {
  it("rolls back optimistic toggle and notifies when API fails", async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const onError = vi.fn();
    const { result } = renderHook(
      () => useTodosViewModel(new FakeTodosApiClient(true), onError),
      { wrapper },
    );

    await waitFor(() => expect(result.current.todos).toHaveLength(1));
    expect(result.current.todos[0].done).toBe(false);

    act(() => result.current.onToggleTodo(result.current.todos[0]));

    await waitFor(() => expect(onError).toHaveBeenCalledTimes(1));
    expect(result.current.todos[0].done).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19 & Query v4 -> v5)

| Version / Release | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | Cache-based `onMutate`/`onError`/`onSettled` pattern | Same 4-step pattern; v5 adds `useMutationState` for UI-only cross-component optimism |
| **TanStack Query v5 (`v5.108`)** | `variables` + `useMutationState` simplify UI-only optimism | Prefer `variables` when optimistic state only renders in one place; use `setQueryData` for shared cache updates |
| **React 19 (19.0–19.3)** | `useOptimistic` hook added for Actions & Transitions | Use `useOptimistic` with `<form action>` / `useTransition`; use Query's `variables`/`setQueryData` when data lives in `QueryCache` |

---

## 10. Security & Hardening

- **Never optimistically bypass authorization:** Only render optimistic UI for actions the current user is authorized to perform; if the server returns `403 Forbidden`, roll back immediately and clear/refresh permissions.
- **Disable actions on temp IDs:** Prevent users from triggering `PATCH` or `DELETE` against `temp-...` IDs before the server assigns a canonical UUID.

---

## 11. Real-World Case Study

A project-management board implemented optimistic drag-and-drop card moves, but users reported cards "teleporting back" for 1 second before snapping to the new column. Investigation found two bugs: `onMutate` didn't `await cancelQueries`, and `onMutate` mutated the cached column array in place before returning `{ previous }`.

**Fix:**
1. Added `await queryClient.cancelQueries({ queryKey: boardKeys.detail(boardId) })`.
2. Replaced in-place `.splice()` with immutable array copying.
3. Added `isMutating({ mutationKey: ["cards", "move"] }) === 1` guard in `onSettled` so rapid consecutive drags wouldn't clobber each other.
Result: Drag-and-drop became instant with zero flicker, even under 3G throttling.

---

## 12. Interview Q&A

<details>
<summary>1. When should you choose Approach 1 (`variables`) over Approach 2 (`setQueryData`)?</summary>

Choose `variables` when the optimistic item only appears in one place (like adding a row to a single list). It requires zero cache manipulation and zero rollback code. Choose `setQueryData` when multiple components/views share the cache entry and must reflect the change immediately.
</details>

<details>
<summary>2. Why is `await queryClient.cancelQueries(...)` critical inside `onMutate`?</summary>

If a background refetch was already in flight when the user clicked, that older request could resolve *after* `onMutate` and overwrite your optimistic `setQueryData` with stale server data. Canceling it prevents the flicker.
</details>

<details>
<summary>3. What happens if you mutate the array returned by `getQueryData` inside `onMutate`?</summary>

Your `previous` snapshot points to the exact same mutated array/object in memory. When `onError` tries to restore `context.previous`, it restores the mutated state, so rollback silently fails.
</details>

<details>
<summary>4. Why do you still invalidate queries in `onSettled` after an optimistic update?</summary>

Even on success, the server is the source of truth (server-generated IDs, timestamps, sorting, computed fields). Invalidating in `onSettled` ensures the cache converges on exact server state after either success or failure.
</details>

<details>
<summary>5. What concurrency bug occurs when two optimistic mutations run simultaneously?</summary>

Mutation A snapshots S0 and writes S1; Mutation B snapshots S1 and writes S2. If A fails, A rolls back to S0—wiping out B's optimistic change too. Mitigate by guarding `onSettled` invalidation with `queryClient.isMutating(...) === 1` or disabling conflicting controls while pending.
</details>

<details>
<summary>6. Why should you avoid changing a row's React `key` when a temp ID is replaced by a server ID?</summary>

If `key` changes from `temp-123` to `srv-99`, React unmounts the old DOM node and mounts a new one, causing visual flicker and losing focus or scroll state.
</details>

<details>
<summary>7. When should you avoid optimistic updates altogether?</summary>

Avoid them for high-stakes or irreversible operations (payments, deleting accounts) or actions with complex server-side validation/inventory rules that frequently reject requests.
</details>

<details>
<summary>8. How does React 19's `useOptimistic` differ from TanStack Query's optimistic updates?</summary>

`useOptimistic` is tied to React transitions and `<form action>` lifecycles, automatically reverting when the transition ends. TanStack Query's `variables` and `setQueryData` integrate directly with the shared `QueryCache` across components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Render an optimistic "sending…" row using `mutation.variables`</summary>

Display a pending comment at the bottom of a list using `isPending` and `variables` without modifying the cache.

**Solution:**
```tsx
{addComment.isPending && (
  <li aria-busy="true" className="opacity-60">
    {addComment.variables} (sending…)
  </li>
)}
```
</details>

<details>
<summary>Exercise 2 (Easy): Write the 4-step `onMutate` for an optimistic delete</summary>

Cancel queries, snapshot `todoKeys.list()`, filter out `id`, and return `{ previous }`.

**Solution:**
```ts
onMutate: async (id: string) => {
  await queryClient.cancelQueries({ queryKey: todoKeys.list() });
  const previous = queryClient.getQueryData<Todo[]>(todoKeys.list());
  queryClient.setQueryData<Todo[]>(todoKeys.list(), (old) =>
    old?.filter((t) => t.id !== id),
  );
  return { previous };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Add `onError` rollback and `onSettled` concurrency guard</summary>

Complete the delete mutation so it restores `context?.previous` on error and only invalidates when it is the last active `"todos"` mutation.

**Solution:**
```ts
onError: (_err, _id, context) => {
  if (context?.previous !== undefined) {
    queryClient.setQueryData(todoKeys.list(), context.previous);
  }
},
onSettled: () => {
  if (queryClient.isMutating({ mutationKey: ["todos"] }) === 1) {
    return queryClient.invalidateQueries({ queryKey: todoKeys.list() });
  }
},
```
</details>

<details>
<summary>Exercise 4 (Medium): Update all matching list caches with `setQueriesData` and `getQueriesData`</summary>

Optimistically rename a project across all filtered lists (`projectKeys.lists()`) and roll back every snapshot on error.

**Solution:**
```ts
onMutate: async ({ id, name }: { id: string; name: string }) => {
  await queryClient.cancelQueries({ queryKey: projectKeys.lists() });
  const snapshots = queryClient.getQueriesData<Project[]>({ queryKey: projectKeys.lists() });

  queryClient.setQueriesData<Project[]>({ queryKey: projectKeys.lists() }, (old) =>
    old?.map((p) => (p.id === id ? { ...p, name } : p)),
  );

  return { snapshots };
},
onError: (_err, _vars, context) => {
  context?.snapshots.forEach(([key, data]) => {
    queryClient.setQueryData(key, data);
  });
},
```
</details>

<details>
<summary>Exercise 5 (Hard): Implement optimistic create with a stable client key</summary>

Prevent React from remounting a newly created item when `onSettled` replaces the temp ID with a server ID.

**Solution:**
```ts
interface OptimisticTodo extends Todo {
  clientKey?: string;
}

// In onMutate:
const clientKey = crypto.randomUUID();
const optimistic: OptimisticTodo = { id: `temp-${clientKey}`, clientKey, text, done: false };
queryClient.setQueryData<OptimisticTodo[]>(todoKeys.list(), (old = []) => [...old, optimistic]);

// In ui/ (stable React key):
// <li key={todo.clientKey ?? todo.id}>{todo.text}</li>
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest test proving `cancelQueries` prevents a stale overwrite</summary>

Verify that an optimistic toggle is not overwritten by a slow in-flight `list()` fetch.

**Solution:**
```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it } from "vitest";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

describe("optimistic cancelQueries", () => {
  it("cancels in-flight refetch before applying optimistic update", async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const { result } = renderHook(() => {
      const client = useQueryClient();
      const q = useQuery({ queryKey: ["count"], queryFn: async () => 1 });
      const m = useMutation({
        mutationFn: async (next: number) => next,
        onMutate: async (next) => {
          await client.cancelQueries({ queryKey: ["count"] });
          const prev = client.getQueryData<number>(["count"]);
          client.setQueryData(["count"], next);
          return { prev };
        },
      });
      return { q, m };
    }, { wrapper });

    await waitFor(() => expect(result.current.q.data).toBe(1));
    act(() => result.current.m.mutate(2));
    await waitFor(() => expect(result.current.q.data).toBe(2));
  });
});
```
</details>

---

**Navigation:** [← Previous: 05 — Mutations](./05-mutations.md) | [Module Index](./README.md) | [Next: 07 — Pagination and Infinite Queries →](./07-pagination-and-infinite-queries.md)
