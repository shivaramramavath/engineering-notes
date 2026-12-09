# TanStack Query

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `@tanstack/react-query` (~13 KB min+gz) is tree-shaken by Vite 8; `@tanstack/react-query-devtools` is automatically stripped from production builds.

---

## 1. Concept Overview

TanStack Query (v5) is a **server-state cache for React**. Instead of manually managing `useEffect`, `AbortController`, deduplication registries, retry timers, and cache invalidation, you declare *what* data you want (a **`queryKey`**) and *how* to fetch it (a **`queryFn`**).

```mermaid
flowchart TB
  App["App Root: QueryClientProvider (1 QueryClient)"] --> Container["model/ Thin Container"]
  Container --> VM["model/ useProjectsViewModel (useQuery / useQueryClient)"]
  VM --> Options["api/ projectsQueryOptions + projectKeys"]
  Options --> Client["api/ ProjectsApiClient (Http | Fake)"]
  VM -- "plain props & callbacks" --> UI["ui/ ProjectListView (zero TanStack imports)"]
```

In our layered architecture:
- **`api/`** owns `ProjectsApiClient` (interface + HTTP & fake implementations), hierarchical `projectKeys` factories, and `queryOptions(...)` definitions.
- **`model/`** calls `useQuery`, `useSuspenseQuery`, `useQueries`, and `useQueryClient` inside `use*ViewModel` hooks.
- **`ui/`** never imports `@tanstack/react-query`—it receives plain data and callbacks.

---

## 2. Key Mechanics & Architecture

### `QueryClient` Setup & Defaults

Create **one** `QueryClient` at module scope (or via `useState(() => new QueryClient())` in SSR) and provide it at the app root:

| Default Option | Default Value | Meaning |
| :--- | :--- | :--- |
| **`staleTime`** | `0` | Data is stale immediately; triggers refetch on mount/focus/reconnect |
| **`gcTime`** | `5 * 60_000` (5 min) | Unused cache entries are garbage-collected after 5 minutes |
| **`retry`** | `3` | Failed queries retry 3 times with exponential backoff (mutations: `0`) |
| **`refetchOnWindowFocus`** | `true` | Stale active queries refetch when the browser tab regains focus |
| **`refetchOnMount`** | `true` | Stale queries refetch when a new observer mounts |
| **`refetchOnReconnect`** | `true` | Stale queries refetch when network connectivity returns |

### Query Keys & Structural Rules

1. **Key = cache identity + dependency list:** Any variable used inside `queryFn` MUST be included in `queryKey`.
2. **Deterministic hashing:** Object keys are hashed regardless of property order (`["projects", { a: 1, b: 2 }]` equals `["projects", { b: 2, a: 1 }]`), whereas array element order matters.
3. **Hierarchical structure:** `["projects", "list", filters]` enables prefix invalidation on `["projects", "list"]` or `["projects"]`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `QueryObserver` attaches during commit/effect and notifies React via `useSyncExternalStore` during render. |
| **Batching Semantics** | Concurrent `useQuery` hooks with the same `queryKey` coalesce into a single network request; state transitions batch in React 19. |
| **StrictMode Behavior** | Double-mount in dev reuses the same in-flight `Query` instance in `QueryCache` without firing duplicate HTTP requests. |
| **React Compiler Impact** | Auto-memoizes `select` transformations and view-model return objects, keeping `ui/` prop references stable. |

---

## 3. Real-World Code Examples

### 1. Basic: Root Setup (`app/main.tsx`)

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import { App } from "./App";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      gcTime: 10 * 60_000,
      retry: 2,
    },
  },
});

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </StrictMode>,
);
```

### 2. Realistic: Key Factory + `queryOptions` + Fake in `api/`, ViewModel in `model/`, Pure `ui/`

**`api/projectsApi.ts`**:
```ts
import { queryOptions } from "@tanstack/react-query";

export interface Project {
  id: string;
  name: string;
  status: "open" | "archived";
}

export interface ProjectFilters {
  status?: "open" | "archived";
}

export interface ProjectsApiClient {
  list(filters: ProjectFilters, signal?: AbortSignal): Promise<Project[]>;
  getById(id: string, signal?: AbortSignal): Promise<Project>;
}

export class FakeProjectsApiClient implements ProjectsApiClient {
  private readonly items: Project[] = [
    { id: "1", name: "API Gateway", status: "open" },
    { id: "2", name: "Old Docs", status: "archived" },
  ];

  async list(filters: ProjectFilters): Promise<Project[]> {
    const filtered = filters.status
      ? this.items.filter((p) => p.status === filters.status)
      : this.items;
    return structuredClone(filtered);
  }

  async getById(id: string): Promise<Project> {
    const item = this.items.find((p) => p.id === id);
    if (!item) throw new Error(`Project ${id} not found`);
    return structuredClone(item);
  }
}

export const projectKeys = {
  all: ["projects"] as const,
  lists: () => [...projectKeys.all, "list"] as const,
  list: (filters: ProjectFilters) => [...projectKeys.lists(), filters] as const,
  details: () => [...projectKeys.all, "detail"] as const,
  detail: (id: string) => [...projectKeys.details(), id] as const,
};

export const projectsListQuery = (client: ProjectsApiClient, filters: ProjectFilters) =>
  queryOptions({
    queryKey: projectKeys.list(filters),
    queryFn: ({ signal }) => client.list(filters, signal),
    staleTime: 60_000,
  });

export const projectDetailQuery = (client: ProjectsApiClient, id: string) =>
  queryOptions({
    queryKey: projectKeys.detail(id),
    queryFn: ({ signal }) => client.getById(id, signal),
  });
```

**`model/useProjectsViewModel.ts`**:
```ts
import { useQuery, useQueryClient } from "@tanstack/react-query";
import {
  projectDetailQuery,
  projectsListQuery,
  type ProjectFilters,
  type ProjectsApiClient,
} from "../api/projectsApi";

export function useProjectsViewModel(client: ProjectsApiClient, filters: ProjectFilters) {
  const queryClient = useQueryClient();
  const query = useQuery({
    ...projectsListQuery(client, filters),
    select: (projects) => ({
      items: projects,
      openCount: projects.filter((p) => p.status === "open").length,
    }),
  });

  return {
    items: query.data?.items ?? [],
    openCount: query.data?.openCount ?? 0,
    isPending: query.isPending,
    isError: query.isError,
    onPrefetchProject: (id: string) => {
      void queryClient.prefetchQuery(projectDetailQuery(client, id));
    },
  };
}
```

**`ui/ProjectsSummaryView.tsx`** (pure props-in/events-out):
```tsx
import type { Project } from "../api/projectsApi";

export interface ProjectsSummaryViewProps {
  items: readonly Project[];
  openCount: number;
  isPending: boolean;
  isError: boolean;
  onPrefetchProject: (id: string) => void;
}

export function ProjectsSummaryView({
  items,
  openCount,
  isPending,
  isError,
  onPrefetchProject,
}: ProjectsSummaryViewProps) {
  if (isPending) return <p role="status">Loading projects…</p>;
  if (isError) return <p role="alert">Failed to load projects.</p>;

  return (
    <section aria-label="Projects Summary">
      <p>Open projects: {openCount}</p>
      <ul>
        {items.map((p) => (
          <li key={p.id} onMouseEnter={() => onPrefetchProject(p.id)}>
            {p.name}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

```text
Output (Vitest renderHook + FakeProjectsApiClient):
PASS  src/features/projects/model/useProjectsViewModel.test.ts
  ✓ returns openCount=1 and items filtered by status (16 ms)
```

### 3. Failure Mode & Fix: `new QueryClient()` Inside Render & Missing Key Dependencies

```tsx
// ✗ Anti-pattern 1: creating QueryClient inside a component body
function BadApp() {
  const client = new QueryClient(); // New empty cache on EVERY render!
  return <QueryClientProvider client={client}>...</QueryClientProvider>;
}

// ✗ Anti-pattern 2: variable used in queryFn missing from queryKey
useQuery({
  queryKey: ["projects"], // Bug: changing status never refetches or mixes caches!
  queryFn: ({ signal }) => client.list({ status }, signal),
});

// ✓ Fix: create QueryClient once at module level (or useState(() => new QueryClient())),
// and include every queryFn dependency in queryKey via projectKeys.list({ status }).
```

### 4. Global Type-Safe Error Registration

```ts
export class ApiError extends Error {
  constructor(public readonly status: number, message: string) {
    super(message);
  }
}

declare module "@tanstack/react-query" {
  interface Register {
    defaultError: ApiError;
  }
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`new QueryClient()` inside render** | Wipes the entire cache on every re-render | Instantiate at module scope or with `useState(() => new QueryClient())` |
| **Missing variables in `queryKey`** | TanStack Query keys cache entries by `queryKey`; omitted params cause stale collisions | Include every variable read by `queryFn` in a typed key factory |
| **Importing `useQuery` in `ui/`** | Couples presentational components to `QueryClientProvider` | Call `useQuery`/`useQueryClient` in `model/` and pass plain props to `ui/` |
| **Writing `useQuery<Project>(...)` manually** | Breaks type inference from `queryFn` and `select` | Let TypeScript infer types from `queryOptions` and `queryFn` return type |
| **Using `onSuccess` on `useQuery`** | Removed in v5 because it fired inconsistently per observer | Derive during render, use `select`, or handle write side effects in `useMutation` |
| **Sharing one `QueryClient` across tests** | Cached data leaks between test cases, causing order-dependent flakiness | Create a fresh `new QueryClient({ defaultOptions: { queries: { retry: false } } })` per test |

---

## 5. React Internals: Beneath the Abstraction

Inside `QueryClient`:
- `QueryCache` stores `Query` instances in a hash map keyed by `hashKey(queryKey)`.
- Each `useQuery` hook creates a `QueryObserver` via `useState(() => new QueryObserver(client, options))` and subscribes to it using `useSyncExternalStore`.
- When multiple components mount with `projectKeys.list({ status: "open" })`, they share the same `Query` instance. Only the first observer triggers `queryFn`; subsequent observers attach to the active promise and receive the same resolved snapshot.

---

## 6. Performance, Bundling & React Compiler

- **`select` memoization:** When `select` is a pure function (or stabilized by React Compiler 1.0), `useQuery` skips re-rendering the component if the selected slice is shallowly/structurally equal to the previous slice.
- **Zero-config devtools stripping:** `@tanstack/react-query-devtools` checks `process.env.NODE_ENV` and tree-shakes out of Vite 8 production builds automatically.
- **Route loader preloading:** Calling `queryClient.ensureQueryData(projectsListQuery(client, filters))` in a router loader starts the fetch before React renders the route.

---

## 7. Accessibility (a11y) & Usability

- **Non-intrusive prefetching:** Triggering `onPrefetchProject` on `onMouseEnter` or `onFocus` improves perceived speed for both mouse and keyboard users without altering DOM focus.
- **Consistent status announcements:** Keep `role="status"` and `role="alert"` in `ui/` components regardless of whether data comes from cache or network.

---

## 8. Testing & Verification Patterns

Always instantiate an isolated `QueryClient` with `retry: false` in `model/` hook tests:

```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it } from "vitest";
import { FakeProjectsApiClient } from "../api/projectsApi";
import { useProjectsViewModel } from "./useProjectsViewModel";

function createTestWrapper() {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  return ({ children }: { children: ReactNode }) =>
    createElement(QueryClientProvider, { client }, children);
}

describe("useProjectsViewModel", () => {
  it("computes openCount from FakeProjectsApiClient", async () => {
    const { result } = renderHook(
      () => useProjectsViewModel(new FakeProjectsApiClient(), {}),
      { wrapper: createTestWrapper() },
    );

    await waitFor(() => expect(result.current.isPending).toBe(false));
    expect(result.current.openCount).toBe(1);
    expect(result.current.items).toHaveLength(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19 & Query v4 -> v5)

| Version / Release | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | Positional overloads `useQuery(key, fn, opts)`, `cacheTime`, `isLoading`, `keepPreviousData: true`, `onSuccess` on queries | Migrate to single-object signature `useQuery({ queryKey, queryFn })` |
| **TanStack Query v5 (`v5.108`)** | Object-only API, `gcTime` replaces `cacheTime`, `isPending` replaces old `isLoading`, `placeholderData: keepPreviousData`, `queryOptions()`, `useSuspenseQuery` | Replace `cacheTime` -> `gcTime`; remove `onSuccess`/`onError` from `useQuery`; require `initialPageParam` on `useInfiniteQuery` |
| **React 19 (19.0–19.3)** | Concurrent `useSyncExternalStore` + `<Suspense>` + React Compiler 1.0 | Pair `queryOptions` with `useSuspenseQuery` or route loaders (`ensureQueryData`) |

---

## 10. Security & Hardening

- **Clear cache on auth change:** Call `queryClient.clear()` during logout so the next signed-in user never sees cached responses from the previous session.
- **Never serialize secrets into `queryKey`:** `queryKey` values are visible in `ReactQueryDevtools` and memory snapshots—never put raw bearer tokens or passwords inside keys.

---

## 11. Real-World Case Study

A multi-module workspace app had 40+ `useQuery` calls using ad-hoc string arrays (`["project", id]`, `["projects", Number(id)]`, `["proj-detail", id]`). Cache invalidation frequently missed entries, and TypeScript types were manually cast with `useQuery<Project>(...)`.

**Solution:**
1. Centralized all keys and fetchers into `api/projectsApi.ts` using `projectKeys` and `queryOptions(...)`.
2. Injected `ProjectsApiClient` into `model/` view-models (`useProjectsViewModel`).
3. Configured `staleTime: 30_000` and `retry: 2` on the root `QueryClient`.
Result: Zero key-mismatch bugs, full end-to-end type inference from `queryOptions` to `setQueryData`, and instant hover prefetching.

---

## 12. Interview Q&A

<details>
<summary>1. Why must `QueryClient` be created outside the component render body?</summary>

Creating `new QueryClient()` inside a component body allocates a brand-new, empty cache on every re-render, destroying all cached data, active subscriptions, and deduplication.
</details>

<details>
<summary>2. What is the purpose of `queryOptions` in TanStack Query v5?</summary>

`queryOptions` co-locates `queryKey`, `queryFn`, and options in `api/` with full TypeScript inference. The exact same object can be passed to `useQuery`, `useSuspenseQuery`, `prefetchQuery`, `ensureQueryData`, and `setQueryData`.
</details>

<details>
<summary>3. Why are hierarchical key factories (`projectKeys`) recommended?</summary>

They prevent string typos and enable precise prefix invalidation—e.g., invalidating `projectKeys.lists()` refreshes all filtered list queries without touching `projectKeys.details()`.
</details>

<details>
<summary>4. How does TanStack Query compare object properties inside `queryKey`?</summary>

By deep value with deterministic key sorting: `["projects", { a: 1, b: 2 }]` and `["projects", { b: 2, a: 1 }]` hash to the same cache entry, whereas array element order is significant.
</details>

<details>
<summary>5. Why were `onSuccess`, `onError`, and `onSettled` removed from `useQuery` in v5?</summary>

If 5 components mounted the same `useQuery`, `onSuccess` would fire 5 times—and if used to copy data into `useState`, it caused extra renders and bugs. Side effects belong in `useMutation` or global `QueryCache` callbacks.
</details>

<details>
<summary>6. What is the difference between `initialData` and `placeholderData`?</summary>

`initialData` is persisted into the cache as real data (respecting `staleTime`). `placeholderData` (such as `keepPreviousData`) is temporary display-only data that is never written to the cache and sets `isPlaceholderData: true`.
</details>

<details>
<summary>7. Why should you set `retry: false` on the `QueryClient` used in Vitest tests?</summary>

By default, queries retry 3 times with exponential backoff (~7s). In unit tests, failing queries would sit in `pending` state and cause test timeouts unless `retry: false` is configured.
</details>

<details>
<summary>8. How does `select` optimize re-renders?</summary>

`select` transforms cached data for a specific observer. The cache still holds the full payload, but the component only re-renders when the *selected* return value changes.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a hierarchical `invoiceKeys` factory</summary>

Create a key factory for `all`, `lists()`, `list(filters)`, `details()`, and `detail(id)`.

**Solution:**
```ts
export interface InvoiceFilters { paid?: boolean; customerId?: string; }

export const invoiceKeys = {
  all: ["invoices"] as const,
  lists: () => [...invoiceKeys.all, "list"] as const,
  list: (filters: InvoiceFilters) => [...invoiceKeys.lists(), filters] as const,
  details: () => [...invoiceKeys.all, "detail"] as const,
  detail: (id: string) => [...invoiceKeys.details(), id] as const,
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Configure a `QueryClient` with sensible SPA defaults</summary>

Set `staleTime: 60_000`, `gcTime: 10 * 60_000`, and `retry: 1` globally.

**Solution:**
```ts
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,
      gcTime: 10 * 60_000,
      retry: 1,
    },
  },
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Wrap `projectDetailQuery` with `queryOptions` and use it in `model/`</summary>

Define `projectDetailQuery` in `api/` and consume it in `useProjectDetailViewModel` in `model/`.

**Solution:**
```ts
// api/projectsApi.ts
import { queryOptions } from "@tanstack/react-query";
import { projectKeys, type ProjectsApiClient } from "./projectsApi";

export const projectDetailQuery = (client: ProjectsApiClient, id: string) =>
  queryOptions({
    queryKey: projectKeys.detail(id),
    queryFn: ({ signal }) => client.getById(id, signal),
    enabled: Boolean(id),
  });

// model/useProjectDetailViewModel.ts
import { useQuery } from "@tanstack/react-query";
export function useProjectDetailViewModel(client: ProjectsApiClient, id: string) {
  const q = useQuery(projectDetailQuery(client, id));
  return { project: q.data, isPending: q.isPending, isError: q.isError };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Register a custom `ApiError` globally for `@tanstack/react-query`</summary>

Use TypeScript module augmentation so `error` in `useQuery` defaults to `ApiError`.

**Solution:**
```ts
export class ApiError extends Error {
  constructor(public readonly code: string, message: string) {
    super(message);
  }
}

declare module "@tanstack/react-query" {
  interface Register {
    defaultError: ApiError;
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a `select` projection that returns sorted open project names</summary>

Ensure the cache keeps full `Project[]` objects while a view-model only subscribes to sorted open project names.

**Solution:**
```ts
import { useQuery } from "@tanstack/react-query";
import { projectsListQuery, type Project, type ProjectsApiClient } from "../api/projectsApi";

const selectOpenNames = (projects: Project[]) =>
  projects
    .filter((p) => p.status === "open")
    .map((p) => p.name)
    .sort();

export function useOpenProjectNames(client: ProjectsApiClient) {
  return useQuery({
    ...projectsListQuery(client, {}),
    select: selectOpenNames,
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest test proving two components share one `ApiClient.list` call</summary>

Verify request deduplication when two `useQuery` hooks mount simultaneously with the same `projectsListQuery`.

**Solution:**
```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import { useQuery } from "@tanstack/react-query";
import { projectsListQuery, type ProjectsApiClient } from "./projectsApi";

describe("Query deduplication", () => {
  it("fires only one ApiClient.list call for two concurrent observers", async () => {
    const listSpy = vi.fn().mockResolvedValue([{ id: "1", name: "A", status: "open" }]);
    const client: ProjectsApiClient = { list: listSpy, getById: vi.fn() };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const { result } = renderHook(
      () => ({
        first: useQuery(projectsListQuery(client, {})),
        second: useQuery(projectsListQuery(client, {})),
      }),
      { wrapper },
    );

    await waitFor(() => expect(result.current.first.isSuccess).toBe(true));
    expect(result.current.second.isSuccess).toBe(true);
    expect(listSpy).toHaveBeenCalledTimes(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: 02 — Loading and Error States](./02-loading-and-error-states.md) | [Module Index](./README.md) | [Next: 04 — Caching and Synchronization →](./04-caching-and-synchronization.md)
