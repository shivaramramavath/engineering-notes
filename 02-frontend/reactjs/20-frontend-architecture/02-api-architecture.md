# API Architecture

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zod v4 (`zod/mini` or `z.compile()`) reduces schema validation bundle overhead; `queryOptions` factories in `api/` share types cleanly across route loaders, `model/` hooks, and tests without pulling React into `api/`.

---

## 1. Concept Overview

A small React app can get away with a few `fetch()` calls. In a large codebase, scattered `fetch` calls turn into 300 inconsistent endpoints, duplicated auth headers, inline query key typos, and components coupled to backend snake_case DTOs.

**API Architecture** organizes server communication into a clean, replaceable contract inside `features/<name>/api/` and `shared/lib/api/`:

```mermaid
flowchart LR
    UI["ui/ (Props only)"]
    Model["model/ (useQuery / useMutation)"]
    Queries["api/ (queryKeys + queryOptions)"]
    Interface["api/ (ProjectsApiClient interface)"]
    Http["HttpProjectsApiClient (fetch + Zod)"]
    Fake["InMemoryProjectsApiClient (Tests / Storybook)"]
    MSW["MSW Handler (Integration tests)"]

    UI -. props .-> Model
    Model --> Queries
    Queries --> Interface
    Http -. implements .-> Interface
    Fake -. implements .-> Interface
    Http --> MSW
```

### Where It Sits in the 6-Layer Architecture

- **`api/`** owns the `ApiClient` interface, concrete HTTP & in-memory adapters, query key factories, and TanStack Query `queryOptions`. It may import `domain/` (types, Zod schemas, mappers) and `shared/utils/`, **never** `ui/`, `state/`, or `model/`.
- **`model/`** injects the `ApiClient` interface into `queryOptions` and calls `useQuery`, `useSuspenseQuery`, or `useMutation`.
- **`ui/`** never imports `api/` or `@tanstack/react-query`.

---

## 2. Key Mechanics & Architecture

### The Five Jobs of the API Layer

| Piece | Responsibility | Location |
| :--- | :--- | :--- |
| **Shared HTTP Transport** | Base URL, auth token injection, single-flight 401 refresh, `AbortSignal`, error normalization | `shared/lib/api/http-client.ts` |
| **`ApiClient` Interface** | Typed port defining operations (`listProjects`, `archiveProject`) | `features/<name>/api/*.client.ts` |
| **Adapters (Real & Fake)** | `HttpProjectsApiClient` (production) & `InMemoryProjectsApiClient` (unit/hook tests) | `features/<name>/api/*.client.ts` |
| **Schemas & Mappers** | Validate `unknown` JSON with Zod v4 and map DTO → Domain | `features/<name>/domain/*.ts` |
| **Query Layer** | Hierarchical `queryKeys` + `queryOptions` factories (`staleTime`, `gcTime`) | `features/<name>/api/*.queries.ts` |

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5 |
| :--- | :--- |
| **Execution Phase** | `api/` functions are async Promises executed outside React render, triggered by `model/` hooks or router loaders. |
| **Batching Semantics** | TanStack Query v5 batches cache notifications; multiple `model/` observers reading the same `queryKey` update in one commit. |
| **StrictMode Behavior** | Forwarding `AbortSignal` from `queryFn({ signal })` cancels duplicate in-flight requests cleanly during StrictMode remounts. |
| **React Compiler Impact** | Returning normalized domain arrays/objects from `api/` keeps `model/` selectors predictable for React Compiler 1.0. |

---

## 3. Real-World Code Examples

### 3.1 Basic: `ApiClient` Interface & Query Key Factory

```ts
// features/projects/api/projects-client.ts
import { queryOptions, keepPreviousData } from '@tanstack/react-query';
import { mapProjectDto, ProjectDtoSchema, type Project } from '../domain/project';

export interface ProjectsApiClient {
  listProjects(signal?: AbortSignal): Promise<Project[]>;
  archiveProject(id: string): Promise<void>;
}

export const projectKeys = {
  all: ['projects'] as const,
  lists: () => [...projectKeys.all, 'list'] as const,
  detail: (id: string) => [...projectKeys.all, 'detail', id] as const,
};

export function createProjectQueries(client: ProjectsApiClient) {
  return {
    list: () =>
      queryOptions({
        queryKey: projectKeys.lists(),
        queryFn: ({ signal }) => client.listProjects(signal),
        staleTime: 30_000,
        gcTime: 5 * 60_000,
        placeholderData: keepPreviousData,
      }),
  };
}
```

### 3.2 Realistic: Real HTTP Adapter vs. In-Memory Fake Adapter

```ts
// Real adapter (production)
export class HttpProjectsApiClient implements ProjectsApiClient {
  constructor(private readonly baseUrl: string) {}

  async listProjects(signal?: AbortSignal): Promise<Project[]> {
    const res = await fetch(`${this.baseUrl}/projects`, { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const json: unknown = await res.json();
    return ProjectDtoSchema.array().parse(json).map(mapProjectDto);
  }

  async archiveProject(id: string): Promise<void> {
    const res = await fetch(`${this.baseUrl}/projects/${id}/archive`, {
      method: 'POST',
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
  }
}

// In-memory fake (fast unit/hook tests with zero network)
export class InMemoryProjectsApiClient implements ProjectsApiClient {
  private items: Project[];

  constructor(initial: Project[] = []) {
    this.items = [...initial];
  }

  async listProjects(): Promise<Project[]> {
    return [...this.items];
  }

  async archiveProject(id: string): Promise<void> {
    this.items = this.items.map((p) =>
      p.id === id ? { ...p, status: 'archived' } : p,
    );
  }
}
```

### 3.3 Edge Case: MSW Contract Mocking for HTTP Integration Tests

When testing `HttpProjectsApiClient` itself (headers, status codes, Zod parsing), use **MSW (Mock Service Worker)** against the exact same DTO contract:

```ts
import { http, HttpResponse } from 'msw';

export const projectHandlers = [
  http.get('https://api.example.com/projects', () => {
    return HttpResponse.json([
      { id: 'p1', name: 'Core API', budget_cents: 50000, status: 'active' },
    ]);
  }),
];
```

### 3.4 Failure Mode & Fix: Inline Query Keys & Leaking DTOs

**Failure Mode:** Components inline `useQuery({ queryKey: ['projects', id], queryFn: () => fetch('/api/projects/' + id).then(r => r.json()) })`. A mutation invalidates `['project', id]` (singular) and silently fails to refresh the UI, while `created_at` snake_case fields leak into JSX.

**Fix:** Centralize `projectKeys` and `queryOptions` in `features/projects/api/`, validate with `ProjectDtoSchema.parse()`, and map DTOs to domain types before returning from the `ApiClient`.

### 3.5 Modern React 19: `useSuspenseQuery` with `queryOptions`

TanStack Query v5 removed `suspense: true` from `useQuery`. Use `useSuspenseQuery(queries.list())` inside `model/` when pairing with React 19 `<Suspense>` and `<ErrorBoundary>`—guaranteeing `data` is non-nullable (`Project[]`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `fetch()` or `useQuery()` in `ui/` components | Mixes transport/cache with JSX rendering | Call `useQuery` in `model/` via `api/` `queryOptions` |
| One monolithic `src/api.ts` for the whole app | Causes merge conflicts and hides feature ownership | Place endpoint interfaces and `queryOptions` in `features/<name>/api/` |
| Using `cacheTime` or `suspense: true` in TanStack Query v5 | Removed in v5 | Use `gcTime` and `useSuspenseQuery` |
| Hand-writing DTO types that drift from backend | Runtime crashes when backend renames fields | Validate with Zod v4 at the boundary or generate types from OpenAPI |
| Copying `useQuery` server data into Zustand `state/` | Creates stale duplicates and manual sync bugs | Keep server state in TanStack Query cache; keep UI state in `state/` |
| Hardcoding a singleton `apiClient` inside `model/` | Forces network/MSW mocking for every hook test | Inject `ProjectsApiClient` interface so tests pass `InMemoryProjectsApiClient` |

---

## 5. React Internals: Beneath the Abstraction

1. **External Store Subscription**: TanStack Query v5 uses `useSyncExternalStore` under the hood to subscribe `model/` hooks to `QueryCache` observers. Because `QueryObserver` lives outside React's Fiber tree, background refetches and cache invalidations trigger concurrent-safe re-renders without tearing.
2. **AbortSignal Integration**: Passing `{ signal }` from `queryFn` into `fetch(url, { signal })` ties React's unmount/refetch lifecycle directly to the browser's `AbortController`, preventing stale responses from resolving after navigation.

---

## 6. Performance, Bundling & React Compiler

- **Route Prefetching**: Because `queryOptions` lives in `api/` (pure TS, no React hooks), route loaders (`react-router` or `@tanstack/react-router`) can call `queryClient.ensureQueryData(queries.list())` before the component renders—eliminating client-side request waterfalls.
- **Zod v4 Tree-Shaking**: Zod v4 provides faster string parsing and `zod/mini` for bundle-sensitive entry points.
- **Structural Sharing**: TanStack Query v5 performs structural sharing on `queryFn` results by default, keeping object references stable across refetches for React Compiler 1.0.

---

## 7. Accessibility (a11y) & Usability

- **Stale Refetch Feedback**: Use `query.isFetching && !query.isPending` in `model/` to expose an `isRefreshing` boolean so `ui/` can render a non-intrusive `aria-live="polite"` indicator instead of wiping out existing content with a full-screen spinner.
- **Cancellable Long Requests**: Expose `onCancel` or automatic `AbortSignal` cleanup when users close a modal or change filters rapidly so screen readers don't announce stale results.

---

## 8. Testing & Verification Patterns

```text
Output (verified in E:\Learning\rr-scratch-workspace):
 ✓ src/features/arch-projects/arch-projects.test.tsx (3 tests) 290ms
   ✓ model/useProjectsViewModel > loads projects from fake ApiClient and archives an item
```

- **Contract Tests (`api/`)**: Test `HttpProjectsApiClient` with MSW to verify URL paths, HTTP methods, error status handling, and Zod schema parsing.
- **Hook Tests (`model/`)**: Pass `InMemoryProjectsApiClient` to `useProjectsViewModel` via `renderHook`—zero network calls, instant execution.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Era / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `cacheTime`, `suspense: true`, positional `useQuery(key, fn)` args | Upgrade to v5 single-object `{ queryKey, queryFn }`, `gcTime`, `useSuspenseQuery` |
| **Zod v3** | Standard `.parse()` | Upgrade to Zod v4 (`^4.6.x`) for faster parsing and unified `error` option |
| **React 19.3 + Vite 8.4** | `use()` + `queryOptions` + `ApiClient` interface injection | Keep `api/` framework-free; inject `ApiClient` via `model/` or React Context |

---

## 10. Security & Hardening

- **Validate `unknown` Responses**: Never trust `await res.json()` as `T`. Always parse with Zod (`ProjectDtoSchema.array().parse(json)`) so unexpected backend payloads fail loudly at the boundary.
- **Auth Token Isolation**: Attach `Authorization` headers inside `shared/lib/api/http-client.ts` (or `HttpOnly` cookies via `credentials: 'include'`), never passing raw tokens as props to `ui/`.
- **Correlation IDs**: Read `X-Request-Id` from responses in the HTTP adapter for structured error reporting without exposing sensitive headers to `ui/`.

---

## 11. Real-World Case Study

**Scenario:** An enterprise dashboard had 45 components calling `axios.get('/api/...')` directly. Migrating from Axios to native `fetch` with automatic 401 token refresh seemed impossible without touching 120 files.

1. **Step 1**: Introduced `ProjectsApiClient` and `BillingApiClient` interfaces in each feature's `api/` folder.
2. **Step 2**: Wrapped `fetch` + single-flight token refresh inside `shared/lib/api/http-client.ts` and implemented `Http*ApiClient` adapters.
3. **Step 3**: Added `InMemory*ApiClient` fakes for Vitest `renderHook` tests and Storybook stories.
4. **Outcome**: Swapped the transport layer in one place, cut hook test runtime by 70%, and eliminated inline query key bugs.

---

## 12. Interview Q&A

<details>
<summary>1. Why define an ApiClient interface instead of exporting plain fetch functions directly?</summary>

An `ApiClient` interface decouples `model/` hooks from concrete HTTP transport. Production code uses `HttpProjectsApiClient`, while unit and view-model tests inject `InMemoryProjectsApiClient` without needing MSW or global `fetch` stubs.

</details>

<details>
<summary>2. What is the benefit of TanStack Query's queryOptions helper?</summary>

`queryOptions` provides a single, strongly typed definition of `queryKey`, `queryFn`, and cache policy (`staleTime`, `gcTime`) that works identically in `useQuery`, `useSuspenseQuery`, `queryClient.ensureQueryData`, and `queryClient.getQueryData`.

</details>

<details>
<summary>3. When should you use an InMemoryApiClient vs. MSW?</summary>

Use `InMemoryApiClient` for fast `model/` view-model tests and local prototyping. Use **MSW** when testing `HttpApiClient` itself (URL construction, headers, HTTP error mapping, and Zod DTO parsing) or running full-stack integration tests.

</details>

<details>
<summary>4. Why should DTO types stay private to api/ and domain/?</summary>

DTOs reflect backend wire conventions (`snake_case`, cents, ISO strings). Keeping them behind a mapper ensures backend refactors only require updating one mapper instead of rewriting `model/` and `ui/` across the app.

</details>

<details>
<summary>5. How do you handle cross-feature cache invalidation cleanly?</summary>

The owning feature exports a typed invalidation helper (e.g., `invalidateBillingUsage(queryClient)`) from its `index.ts`. Other features call that helper without reaching into private `billingKeys`.

</details>

<details>
<summary>6. What changed in TanStack Query v5 regarding cacheTime and suspense?</summary>

`cacheTime` was renamed to `gcTime` (garbage collection time) to clarify that it controls how long inactive cache entries remain in memory. `suspense: true` on `useQuery` was removed in favor of `useSuspenseQuery`, which guarantees non-nullable `data`.

</details>

<details>
<summary>7. Why forward AbortSignal from queryFn to fetch?</summary>

Forwarding `signal` allows TanStack Query to cancel in-flight HTTP requests when a component unmounts, a query key changes (e.g., rapid typing), or StrictMode remounts—saving bandwidth and preventing race conditions.

</details>

<details>
<summary>8. Should you copy TanStack Query responses into Zustand?</summary>

No. TanStack Query is already a normalized, reactive server-state cache with background refetching, deduplication, and `gcTime`. Copying server data into Zustand creates dual sources of truth and stale UI bugs.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a Hierarchical Query Key Factory</summary>

Write a `billingKeys` factory for `all`, `invoices()`, and `invoiceDetail(id)`.

**Solution:**
```ts
export const billingKeys = {
  all: ['billing'] as const,
  invoices: () => [...billingKeys.all, 'invoices'] as const,
  invoiceDetail: (id: string) => [...billingKeys.invoices(), id] as const,
};
```

</details>

<details>
<summary>Exercise 2 (Easy): Add Zod v4 DTO Validation to an Endpoint</summary>

Parse `{ id: string, total_cents: number }` into `{ id: string, totalDollars: number }` using Zod.

**Solution:**
```ts
import { z } from 'zod';

export const InvoiceSchema = z
  .object({
    id: z.string(),
    total_cents: z.number().int().nonnegative(),
  })
  .transform((dto) => ({
    id: dto.id,
    totalDollars: dto.total_cents / 100,
  }));

export type Invoice = z.output<typeof InvoiceSchema>;
```

</details>

<details>
<summary>Exercise 3 (Medium): Implement an In-Memory Fake ApiClient</summary>

Implement `InMemoryTasksApiClient` supporting `listTasks()` and `toggleTask(id)` behind `TasksApiClient`.

**Solution:**
```ts
export interface Task {
  id: string;
  title: string;
  done: boolean;
}

export interface TasksApiClient {
  listTasks(signal?: AbortSignal): Promise<Task[]>;
  toggleTask(id: string): Promise<void>;
}

export class InMemoryTasksApiClient implements TasksApiClient {
  private tasks: Task[];
  constructor(initial: Task[] = []) {
    this.tasks = [...initial];
  }
  async listTasks(): Promise<Task[]> {
    return [...this.tasks];
  }
  async toggleTask(id: string): Promise<void> {
    this.tasks = this.tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
  }
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Wire queryOptions to a Route Loader</summary>

Write a React Router loader function that prefetches `projectQueries.list()` using `queryClient.ensureQueryData`.

**Solution:**
```ts
import type { QueryClient } from '@tanstack/react-query';
import { createProjectQueries, type ProjectsApiClient } from './projects-client';

export function projectsLoader(queryClient: QueryClient, client: ProjectsApiClient) {
  return () => queryClient.ensureQueryData(createProjectQueries(client).list());
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write an MSW Contract Test for HttpProjectsApiClient</summary>

Test that `HttpProjectsApiClient.listProjects()` throws when the server returns malformed JSON missing `budget_cents`.

**Solution:**
```ts
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';
import { afterAll, afterEach, beforeAll, expect, it } from 'vitest';
import { HttpProjectsApiClient } from './projects-client';

const server = setupServer(
  http.get('https://api.test/projects', () =>
    HttpResponse.json([{ id: 'p1', name: 'Bad' }]),
  ),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it('rejects malformed DTO payloads via Zod', async () => {
  const client = new HttpProjectsApiClient('https://api.test');
  await expect(client.listProjects()).rejects.toThrow();
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Forward AbortSignal in a Shared HTTP Client</summary>

Write a `fetchJson` helper in `shared/lib/api/http-client.ts` that combines a 10s timeout with an optional caller `AbortSignal` using `AbortSignal.any`.

**Solution:**
```ts
export async function fetchJson<T>(url: string, signal?: AbortSignal): Promise<T> {
  const timeoutSignal = AbortSignal.timeout(10_000);
  const combinedSignal = signal
    ? AbortSignal.any([signal, timeoutSignal])
    : timeoutSignal;

  const res = await fetch(url, { signal: combinedSignal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<T>;
}
```

</details>

---

**Navigation:** [← Previous: Layered Architecture](./01-layered-architecture.md) | [Module Index](./README.md) | [Next: Error Handling Architecture →](./03-error-handling-architecture.md)
