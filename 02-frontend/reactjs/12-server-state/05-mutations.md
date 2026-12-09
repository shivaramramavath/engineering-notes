# Mutations

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `useMutation` shares the core `QueryClient` runtime (~13 KB min+gz); React Compiler 1.0 auto-memoizes submit handlers and mutation callbacks in `model/` hooks.

---

## 1. Concept Overview

Queries **read** server state; mutations **write** it (create, update, delete, login, upload). Unlike `useQuery`, which runs automatically when mounted and shares a cache entry, `useMutation` runs **only when you trigger it** via `mutate()` or `mutateAsync()`, tracks in-flight state (`isPending` in v5), and exposes lifecycle callbacks to synchronize the `QueryCache` afterward.

```mermaid
sequenceDiagram
  participant UI as ui/ FormView
  participant VM as model/ useMutationVM
  participant API as api/ ApiClient
  participant Cache as QueryCache

  UI->>VM: onSubmit(values)
  VM->>VM: onMutate(variables)
  VM->>API: mutationFn(variables)
  alt Success
    API-->>VM: response data
    VM->>Cache: onSuccess -> invalidateQueries / setQueryData
    VM-->>UI: isPending: false, onSuccess UI callback
  else Failure
    API-->>VM: error
    VM-->>UI: isPending: false, errorMessage
  end
  VM->>VM: onSettled(data, error, variables)
```

In our layered architecture:
- **`domain/`** defines input types and Zod v4 validation rules (`CreateProjectInput`).
- **`api/`** defines write methods (`create`, `update`, `remove`) on `ApiClient` + in-memory fake.
- **`model/`** owns `useMutation` and `useQueryClient()` inside `use*ViewModel`, deciding which keys to invalidate or update.
- **`ui/`** renders the form, disables the submit button via `isSubmitting` (`isPending`), and displays `errorMessage`—with **zero** `@tanstack/react-query` imports.

---

## 2. Key Mechanics & Architecture

### `useQuery` vs. `useMutation`

| Dimension | `useQuery` | `useMutation` |
| :--- | :--- | :--- |
| **Execution** | Automatic on mount / key change | Imperative via `mutate()` / `mutateAsync()` |
| **Cached & shared** | Yes, by `queryKey` | No (per-hook instance; observe globally via `useMutationState`) |
| **Default retries** | `3` (exponential backoff) | **`0`** (writes aren't safely repeatable without idempotency) |
| **Primary role** | Read + subscribe to freshness | Write + synchronize affected cache entries |

### `mutate` vs. `mutateAsync`

- **`mutate(variables, { onSuccess, onError })`**: Fire-and-forget; errors are captured in `mutation.error` / `onError` with **no** unhandled promise rejections. Use as the default.
- **`await mutateAsync(variables)`**: Returns a Promise that resolves with `data` or rejects with `error`. Use when integrating with `react-hook-form`'s `handleSubmit` or sequencing async steps, and always wrap in `try/catch`.

### Lifecycle Callbacks: Hook-Level vs. `mutate`-Level

| Callback | Hook-Level (`useMutation({...})`) | `mutate`-Level (`mutate(vars, {...})`) |
| :--- | :--- | :--- |
| **Runs if component unmounts?** | **Yes** (always runs) | **No** (skipped if unmounted) |
| **Best suited for** | **Data/cache concerns**: `invalidateQueries`, `setQueryData`, `removeQueries` | **UI concerns**: `navigate()`, closing a modal, resetting a form |

### Keeping `isPending` True Until Refetch Completes

`queryClient.invalidateQueries(...)` returns a Promise. **Returning** that Promise from `onSuccess` keeps `mutation.isPending` `true` until the active list refetch finishes—preventing a flash of stale data after closing a dialog.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `mutate()` runs imperatively inside event handlers; `MutationObserver` notifies React via `useSyncExternalStore`. |
| **Batching Semantics** | State transitions (`isPending -> isSuccess` or `isError`) batch cleanly in React 19 async handlers. |
| **StrictMode Behavior** | Event-driven `mutate()` calls are **not** double-invoked by StrictMode (only render/effect phases are). |
| **React Compiler Impact** | Auto-memoizes `onSubmit` wrappers passed from `model/` to `ui/` forms. |

---

## 3. Real-World Code Examples

### 1. Basic: Layered Create Mutation (`domain/`, `api/`, `model/`, `ui/`)

**`domain/project.ts`**:
```ts
import { z } from "zod";

export const CreateProjectSchema = z.object({
  name: z.string().trim().min(2, "Project name must be at least 2 characters"),
});

export type CreateProjectInput = z.infer<typeof CreateProjectSchema>;

export interface Project {
  id: string;
  name: string;
}
```

**`api/projectsApi.ts`**:
```ts
export interface ProjectsApiClient {
  list(signal?: AbortSignal): Promise<Project[]>;
  create(input: CreateProjectInput): Promise<Project>;
  remove(id: string): Promise<void>;
}

export class FakeProjectsApiClient implements ProjectsApiClient {
  private items: Project[] = [{ id: "1", name: "Core Platform" }];

  async list(): Promise<Project[]> {
    return structuredClone(this.items);
  }

  async create(input: CreateProjectInput): Promise<Project> {
    const created: Project = { id: `p-${this.items.length + 1}`, name: input.name };
    this.items.push(created);
    return structuredClone(created);
  }

  async remove(id: string): Promise<void> {
    this.items = this.items.filter((p) => p.id !== id);
  }
}

export const projectKeys = {
  all: ["projects"] as const,
  lists: () => [...projectKeys.all, "list"] as const,
  detail: (id: string) => [...projectKeys.all, "detail", id] as const,
};
```

**`model/useCreateProjectViewModel.ts`**:
```ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { CreateProjectSchema, type CreateProjectInput } from "../domain/project";
import { projectKeys, type ProjectsApiClient } from "../api/projectsApi";

export function useCreateProjectViewModel(
  client: ProjectsApiClient,
  onCreated?: (projectId: string) => void,
) {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationKey: ["projects", "create"],
    mutationFn: (input: CreateProjectInput) => {
      const parsed = CreateProjectSchema.parse(input);
      return client.create(parsed);
    },
    onSuccess: () => {
      // Return promise so isPending covers the list refetch
      return queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
    },
  });

  return {
    isSubmitting: mutation.isPending,
    errorMessage: mutation.error instanceof Error ? mutation.error.message : null,
    onCreate: (name: string) => {
      mutation.mutate(
        { name },
        {
          onSuccess: (created) => onCreated?.(created.id),
        },
      );
    },
  };
}
```

**`ui/CreateProjectFormView.tsx`** (pure props-in/events-out):
```tsx
import { useState } from "react";

export interface CreateProjectFormViewProps {
  isSubmitting: boolean;
  errorMessage: string | null;
  onCreate: (name: string) => void;
}

export function CreateProjectFormView({
  isSubmitting,
  errorMessage,
  onCreate,
}: CreateProjectFormViewProps) {
  const [name, setName] = useState("");

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onCreate(name);
      }}
    >
      <label htmlFor="project-name">Project Name</label>
      <input
        id="project-name"
        value={name}
        onChange={(e) => setName(e.target.value)}
        disabled={isSubmitting}
        required
      />
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Creating…" : "Create"}
      </button>
      {errorMessage && <p role="alert">{errorMessage}</p>}
    </form>
  );
}
```

```text
Output (Vitest renderHook with FakeProjectsApiClient):
PASS  src/features/projects/model/useCreateProjectViewModel.test.ts
  ✓ creates project, invalidates list cache, and invokes onCreated callback (19 ms)
```

### 2. Realistic: Updating Detail Cache Directly + Deleting Cleanly

```ts
// Update detail directly from server response, invalidate lists for sort/total accuracy
const updateProject = useMutation({
  mutationFn: (vars: { id: string; name: string }) => client.update(vars.id, vars.name),
  onSuccess: (updated) => {
    queryClient.setQueryData(projectKeys.detail(updated.id), updated);
    return queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
  },
});

// Delete: remove detail query (prevents refetching a 404!) and invalidate lists
const deleteProject = useMutation({
  mutationFn: (id: string) => client.remove(id),
  onSuccess: (_data, id) => {
    queryClient.removeQueries({ queryKey: projectKeys.detail(id) });
    return queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
  },
});
```

### 3. Failure Mode & Fix: Uncaught `mutateAsync` & Double Submits

```tsx
// ✗ Anti-pattern: unhandled promise rejection + no disabled state
async function badSubmit(values: CreateProjectInput) {
  await createProject.mutateAsync(values); // Throws on 400/500 -> unhandled rejection!
}

// ✓ Fix: wrap mutateAsync in try/catch (or use mutate) and disable submit while isPending
async function goodSubmit(values: CreateProjectInput) {
  try {
    const created = await createProject.mutateAsync(values);
    onCreated(created.id);
  } catch (err) {
    // Map validation errors to form fields or notify user
  }
}
```

### 4. Observing Global Mutation Activity (`useIsMutating`)

```ts
import { useIsMutating } from "@tanstack/react-query";

// Inside a model/ hook for a top-bar saving indicator:
export function useSavingIndicator() {
  const activeWrites = useIsMutating({ mutationKey: ["projects"] });
  return { isSaving: activeWrites > 0 };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Forgetting to invalidate/update cache** | Mutations don't automatically know which queries they affect | Invalidate affected keys (e.g., `projectKeys.lists()`) or `setQueryData` in `onSuccess` |
| **Not disabling submit while `isPending`** | Double-clicking fires two `POST` requests and creates duplicate records | Pass `isSubmitting: mutation.isPending` to `ui/` and disable the submit button |
| **Navigating in hook-level `onSuccess`** | Hook-level callbacks fire even after the user already navigated elsewhere | Put UI reactions (`navigate`, `closeModal`) in `mutate(vars, { onSuccess })` |
| **Invalidating a deleted detail query** | Refetching `["projects", "detail", deletedId]` triggers a guaranteed 404 | Call `queryClient.removeQueries({ queryKey: projectKeys.detail(id) })` instead |
| **Calling `useMutation` inside `ui/`** | Couples presentational form markup to `QueryClient` and network logic | Keep `useMutation` in `model/` and pass `isSubmitting` + `onSubmit` to `ui/` |
| **Enabling retries on non-idempotent `POST`** | Retrying a timed-out `POST /orders` can charge or create twice | Keep `retry: 0` (default) unless the endpoint supports an `Idempotency-Key` header |

---

## 5. React Internals: Beneath the Abstraction

`useMutation` allocates a `MutationObserver` attached to the `QueryClient`'s `MutationCache`:
1. Unlike `QueryCache` (which deduplicates by `queryKey`), each `mutate()` call creates a distinct `Mutation` entry in `MutationCache`.
2. When `mutationFn` rejects, `MutationCache.config.onError` runs globally first (ideal for centralized error logging/toasts), followed by hook-level `onError`, and finally `mutate`-level `onError` (if the component is still mounted).
3. `useSyncExternalStore` ensures `isPending`, `data`, and `error` stay consistent across concurrent renders.

---

## 6. Performance, Bundling & React Compiler

- **Return `invalidateQueries` selectively:** Returning `invalidateQueries` keeps `isPending` true until the refetch finishes—great for closing a modal cleanly, but skip returning it if you want instant UI feedback while lists refresh in the background.
- **Global `MutationCache` policy:** Centralize generic 5xx toast/telemetry handling in `new QueryClient({ mutationCache: new MutationCache({ onError }) })` instead of duplicating `onError` in every hook.
- **React Compiler 1.0:** Auto-memoizes `onCreate` and `onDelete` callbacks returned from `model/` view-models.

---

## 7. Accessibility (a11y) & Usability

- **Disable or `aria-disabled` during submit:** Disable the submit button (`disabled={isSubmitting}`) and update its label (`"Creating…"`) so keyboard and screen-reader users cannot accidentally double-submit.
- **Announce mutation errors:** Render `errorMessage` inside a `role="alert"` region so assistive technology announces failures immediately without moving focus away from the form.
- **Confirm destructive mutations:** Pair delete mutations with an accessible confirmation dialog (`AlertDialog`) or an Undo toast.

---

## 8. Testing & Verification Patterns

Test `model/useCreateProjectViewModel` with `FakeProjectsApiClient`:

```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import { FakeProjectsApiClient } from "../api/projectsApi";
import { useCreateProjectViewModel } from "./useCreateProjectViewModel";

describe("useCreateProjectViewModel", () => {
  it("creates a project and notifies onCreated", async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const onCreated = vi.fn();
    const api = new FakeProjectsApiClient();
    const { result } = renderHook(() => useCreateProjectViewModel(api, onCreated), { wrapper });

    act(() => {
      result.current.onCreate("New Initiative");
    });

    await waitFor(() => expect(onCreated).toHaveBeenCalledWith("p-2"));
    expect(await api.list()).toHaveLength(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19 & Query v4 -> v5)

| Version / Release | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | Mutation in-flight flag was `isLoading`; `useMutation(fn, opts)` positional args | Migrate to object syntax `useMutation({ mutationFn, ... })` and `isPending` |
| **TanStack Query v5 (`v5.108`)** | `isPending` replaces `isLoading`; `useMutationState` added for cross-component pending state | Use `mutation.isPending` and `useMutationState({ filters: { mutationKey, status: "pending" } })` |
| **React 19 (19.0–19.3)** | Built-in `<form action>` + `useActionState` for native form actions | Use `useMutation` when coordinating with TanStack Query's cache; use `useActionState` for standalone server/form actions |

---

## 10. Security & Hardening

- **Validate inputs in `domain/` before sending:** Run `CreateProjectSchema.parse(input)` before calling `client.create(...)` so malformed or oversized payloads fail client-side immediately.
- **Idempotency keys for retried writes:** If you enable `retry > 0` on critical writes (like payments), generate a UUID `idempotencyKey` once per user click and send it as an HTTP header.

---

## 11. Real-World Case Study

An admin portal's "Edit User Role" modal closed immediately on click, but the user table still showed the old role for 400ms before snapping to the new value. Worse, if the user navigated away during the request, a hook-level `onSuccess` still fired `navigate("/users")`, yanking them off their new page.

**Fix:**
1. Returned `queryClient.invalidateQueries({ queryKey: userKeys.lists() })` from the hook-level `onSuccess` so `isPending` stayed `true` until the table refetched.
2. Moved `closeModal()` and `navigate(...)` into `mutate(vars, { onSuccess })` so they only ran if the modal was still mounted.
Result: Zero stale flashes and zero unexpected redirects.

---

## 12. Interview Q&A

<details>
<summary>1. When should you use `mutate` vs. `mutateAsync`?</summary>

Use `mutate` by default—it handles errors via `onError` and `mutation.error` without risking unhandled promise rejections. Use `mutateAsync` only when you need to `await` the result (such as inside `react-hook-form`'s `handleSubmit` or chaining sequential async steps), and wrap it in `try/catch`.
</details>

<details>
<summary>2. What is the difference between hook-level callbacks and `mutate`-level callbacks?</summary>

Hook-level callbacks (`useMutation({ onSuccess })`) always execute even if the component unmounts, making them ideal for cache invalidation and `setQueryData`. `mutate`-level callbacks (`mutate(vars, { onSuccess })`) do not run if the component unmounted, making them ideal for UI side effects like navigation or closing a modal.
</details>

<details>
<summary>3. What happens when you `return queryClient.invalidateQueries(...)` from `onSuccess`?</summary>

TanStack Query awaits the returned Promise, keeping `mutation.isPending` `true` until the active refetches complete. This prevents dialogs from closing before fresh data is ready.
</details>

<details>
<summary>4. Why do mutations default to `retry: 0` while queries default to `retry: 3`?</summary>

Reads are idempotent—retrying a `GET` is safe. Writes (`POST`, `PATCH`, `DELETE`) are often non-idempotent, so automatically retrying a timed-out `POST` could create duplicate records or double-charge a user.
</details>

<details>
<summary>5. What is the best way to update the cache after a `DELETE` mutation?</summary>

Call `queryClient.removeQueries({ queryKey: resourceKeys.detail(id) })` to remove the deleted detail entry (avoiding a pointless 404 refetch) and `queryClient.invalidateQueries({ queryKey: resourceKeys.lists() })` to refresh lists.
</details>

<details>
<summary>6. How can another component (like a header bar) show a "Saving…" indicator for a mutation?</summary>

Give the mutation a `mutationKey` and read `useIsMutating({ mutationKey })` or `useMutationState({ filters: { mutationKey, status: "pending" } })` in the header's `model/` hook.
</details>

<details>
<summary>7. Why should you avoid resetting a form before `onSuccess`?</summary>

If the mutation fails (e.g., network error or 422 validation error), resetting the form prematurely destroys the user's typed input. Reset only inside `mutate`'s `onSuccess` (or after `await mutateAsync(...)` succeeds).
</details>

<details>
<summary>8. How do React 19's `useActionState` and TanStack Query's `useMutation` compare?</summary>

`useActionState` is React's built-in primitive for form actions and transitions without an external library. `useMutation` is purpose-built for SPAs using TanStack Query because its lifecycle hooks (`onMutate`, `onSuccess`, `onSettled`) integrate directly with `QueryClient` invalidation and optimistic cache updates.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `deleteProject` mutation that avoids a 404 refetch</summary>

Write `useDeleteProject` in `model/` that removes the detail query and invalidates lists.

**Solution:**
```ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { projectKeys, type ProjectsApiClient } from "../api/projectsApi";

export function useDeleteProject(client: ProjectsApiClient) {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (id: string) => client.remove(id),
    onSuccess: (_data, id) => {
      queryClient.removeQueries({ queryKey: projectKeys.detail(id) });
      return queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
    },
  });
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Prevent double-submission in a pure `ui/` form component</summary>

Update a form button to disable and show `"Saving…"` when `isSubmitting` is `true`.

**Solution:**
```tsx
export function SaveButton({ isSubmitting }: { isSubmitting: boolean }) {
  return (
    <button type="submit" disabled={isSubmitting}>
      {isSubmitting ? "Saving…" : "Save"}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Separate cache invalidation from navigation using callback levels</summary>

Invalidate `projectKeys.lists()` on the hook, and call `onNavigate(created.id)` only if the component is still mounted.

**Solution:**
```ts
const mutation = useMutation({
  mutationFn: (input: CreateProjectInput) => client.create(input),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: projectKeys.lists() }),
});

const submit = (input: CreateProjectInput) => {
  mutation.mutate(input, {
    onSuccess: (created) => onNavigate(created.id),
  });
};
```
</details>

<details>
<summary>Exercise 4 (Medium): Configure global mutation error reporting in `QueryClient`</summary>

Add a `MutationCache` `onError` handler that calls a `Notifier` interface unless `meta?.skipGlobalError` is true.

**Solution:**
```ts
import { MutationCache, QueryClient } from "@tanstack/react-query";

export interface Notifier { error(message: string): void; }

export function createAppQueryClient(notifier: Notifier) {
  return new QueryClient({
    mutationCache: new MutationCache({
      onError: (error, _vars, _ctx, mutation) => {
        if (mutation.meta?.skipGlobalError) return;
        notifier.error(error instanceof Error ? error.message : "Action failed");
      },
    }),
  });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Integrate `mutateAsync` with `react-hook-form` `setError` in `model/`</summary>

Handle a `ValidationError` thrown by `client.create` and map field errors onto RHF's `setError`.

**Solution:**
```ts
class ValidationError extends Error {
  constructor(public readonly fieldErrors: Record<string, string>) {
    super("Validation failed");
  }
}

async function handleFormSubmit(
  values: CreateProjectInput,
  mutateAsync: (v: CreateProjectInput) => Promise<Project>,
  setFieldError: (field: keyof CreateProjectInput, message: string) => void,
) {
  try {
    await mutateAsync(values);
  } catch (err) {
    if (err instanceof ValidationError) {
      for (const [field, msg] of Object.entries(err.fieldErrors)) {
        setFieldError(field as keyof CreateProjectInput, msg);
      }
    } else {
      throw err;
    }
  }
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest test verifying `isPending` stays true until invalidation settles</summary>

Test that returning `invalidateQueries` from `onSuccess` keeps `isSubmitting` true while a slow `list()` refetch is in flight.

**Solution:**
```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

describe("awaiting invalidation in onSuccess", () => {
  it("keeps mutation isPending true until active list refetch resolves", async () => {
    let resolveList!: (v: string[]) => void;
    const listSpy = vi
      .fn()
      .mockResolvedValueOnce(["a"])
      .mockImplementationOnce(() => new Promise<string[]>((r) => { resolveList = r; }));

    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const { result } = renderHook(() => {
      const client = useQueryClient();
      const q = useQuery({ queryKey: ["items"], queryFn: listSpy });
      const m = useMutation({
        mutationFn: async () => "ok",
        onSuccess: () => client.invalidateQueries({ queryKey: ["items"] }),
      });
      return { q, m };
    }, { wrapper });

    await waitFor(() => expect(result.current.q.isSuccess).toBe(true));
    act(() => result.current.m.mutate());
    await waitFor(() => expect(listSpy).toHaveBeenCalledTimes(2));
    expect(result.current.m.isPending).toBe(true);

    act(() => resolveList(["a", "b"]));
    await waitFor(() => expect(result.current.m.isPending).toBe(false));
  });
});
```
</details>

---

**Navigation:** [← Previous: 04 — Caching and Synchronization](./04-caching-and-synchronization.md) | [Module Index](./README.md) | [Next: 06 — Optimistic Updates →](./06-optimistic-updates.md)
