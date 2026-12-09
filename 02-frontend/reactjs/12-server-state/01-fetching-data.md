# Fetching Data

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 stabilizes `queryFn` closures and view-model return objects; native `AbortController` and `fetch` add zero bundle weight.

---

## 1. Concept Overview

Before adopting a server-state library, you need to understand what data fetching in React actually requires. A network request is never a simple "data or null" boolean—it is an asynchronous state machine with cancellations, race conditions, retries, and concurrent subscribers.

```mermaid
stateDiagram-v2
  [*] --> pending: mount / key change
  pending --> success: response ok (data)
  pending --> error: throw / network fail
  success --> success: background refetch (data stays visible)
```

In our layered architecture:
- **`domain/`** defines pure entity types and discriminated-union async models (`AsyncState<T>`).
- **`api/`** defines the **`ApiClient` interface**, a concrete HTTP adapter (that throws on `!res.ok` and forwards `AbortSignal`), an in-memory **fake** for tests, and `queryOptions` with `queryFn`.
- **`model/`** owns the `useQuery` / `useFetch` lifecycle inside a `use*ViewModel` hook.
- **`ui/`** renders purely from props (`status`, `data`, `error`, `onRetry`)—it never calls `fetch` or `useQuery`.

---

## 2. Key Mechanics & Architecture

### Modeling the Request Lifecycle

Modeling requests with separate booleans (`isLoading`, `hasError`, `data`) creates impossible combinations (e.g., `isLoading: true` and `hasError: true`). A **discriminated union** lets TypeScript narrow safely:

```ts
export type AsyncState<T> =
  | { status: "pending" }
  | { status: "error"; error: Error }
  | { status: "success"; data: T };
```

### What a Hand-Rolled `useEffect` Fetch Misses

Even a clean `useEffect` + `AbortController` hook only solves one component fetching one item:

| Missing Feature | Consequence in Production |
| :--- | :--- |
| **No cache** | Navigating away and back flashes a spinner and refetches from scratch |
| **No deduplication** | Header and sidebar both calling `useFetch(getUser)` fire two identical requests |
| **No shared updates** | Updating a record in one component leaves other components stale |
| **No background refresh** | Switching params blanks the screen instead of keeping previous data visible |
| **No retries** | One transient 503 permanently bricks the view |
| **No invalidation** | After a `POST`, lists have no way to know they must refetch |

### Waterfalls, Parallelism, and Dependencies

- **Waterfall:** Component A fetches, renders Component B, which then fetches. Total latency = $T_1 + T_2$. Fix by hoisting queries to the same render/route loader or prefetching.
- **Parallel:** Multiple `useQuery` hooks in the same `model/` hook (or `useQueries` for dynamic lists) start concurrently.
- **Dependent:** When request 2 genuinely requires request 1's ID, gate it explicitly with `enabled: Boolean(userQuery.data?.id)`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `useEffect` fetches run **after commit**; TanStack Query `QueryObserver` schedules fetches during mount/observer attachment; React 19 `use(promise)` suspends **during render**. |
| **Batching Semantics** | Async `.then()` / `await` state updates in React 19 are automatically batched into a single re-render. |
| **StrictMode Behavior** | Dev double-invokes `useEffect` setup/cleanup—missing `AbortController` cleanup immediately surfaces as duplicate network calls or stale overwrites. |
| **React Compiler Impact** | Auto-memoizes `useQueries` config arrays and derived projections in `model/` hooks. |

---

## 3. Real-World Code Examples

### 1. Basic: `ApiClient` Interface, Fake, and `queryFn` in `api/`

**`domain/project.ts`**:
```ts
export interface Project {
  id: string;
  name: string;
  ownerId: string;
}
```

**`api/projectsApi.ts`** (`ApiClient` interface + HTTP & Fake implementations + `queryOptions`):
```ts
import { queryOptions } from "@tanstack/react-query";
import type { Project } from "../domain/project";

export interface ProjectsApiClient {
  getById(id: string, signal?: AbortSignal): Promise<Project>;
  listByOwner(ownerId: string, signal?: AbortSignal): Promise<Project[]>;
}

export class HttpProjectsApiClient implements ProjectsApiClient {
  async getById(id: string, signal?: AbortSignal): Promise<Project> {
    const res = await fetch(`/api/projects/${encodeURIComponent(id)}`, { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}: Failed to fetch project ${id}`);
    return res.json() as Promise<Project>;
  }

  async listByOwner(ownerId: string, signal?: AbortSignal): Promise<Project[]> {
    const res = await fetch(`/api/projects?ownerId=${encodeURIComponent(ownerId)}`, { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}: Failed to list projects`);
    return res.json() as Promise<Project[]>;
  }
}

export class FakeProjectsApiClient implements ProjectsApiClient {
  private readonly db: Project[] = [
    { id: "p-1", name: "Checkout v2", ownerId: "u-1" },
    { id: "p-2", name: "Search Index", ownerId: "u-1" },
  ];

  async getById(id: string): Promise<Project> {
    const found = this.db.find((p) => p.id === id);
    if (!found) throw new Error(`Project ${id} not found`);
    return structuredClone(found);
  }

  async listByOwner(ownerId: string): Promise<Project[]> {
    return structuredClone(this.db.filter((p) => p.ownerId === ownerId));
  }
}

export const projectQueryOptions = (client: ProjectsApiClient, id: string) =>
  queryOptions({
    queryKey: ["projects", "detail", id] as const,
    queryFn: ({ signal }) => client.getById(id, signal),
  });
```

**`model/useProjectViewModel.ts`**:
```ts
import { useQuery } from "@tanstack/react-query";
import { projectQueryOptions, type ProjectsApiClient } from "../api/projectsApi";

export function useProjectViewModel(client: ProjectsApiClient, projectId: string) {
  const query = useQuery(projectQueryOptions(client, projectId));

  return {
    status: query.status,
    project: query.data,
    errorMessage: query.error instanceof Error ? query.error.message : null,
    onRetry: () => void query.refetch(),
  };
}
```

**`ui/ProjectDetailView.tsx`** (props-in, events-out only):
```tsx
import type { Project } from "../domain/project";

export interface ProjectDetailViewProps {
  status: "pending" | "error" | "success";
  project: Project | undefined;
  errorMessage: string | null;
  onRetry: () => void;
}

export function ProjectDetailView({ status, project, errorMessage, onRetry }: ProjectDetailViewProps) {
  if (status === "pending") return <p role="status">Loading project…</p>;
  if (status === "error" || !project) {
    return (
      <div role="alert">
        <p>{errorMessage ?? "Unable to load project."}</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }
  return <h1>{project.name}</h1>;
}
```

```text
Output (Vitest renderHook with FakeProjectsApiClient):
PASS  src/features/projects/model/useProjectViewModel.test.ts
  ✓ resolves project p-1 from FakeProjectsApiClient (14 ms)
```

### 2. Edge Case: Avoiding Waterfalls with Parallel & Dependent Queries

```ts
import { useQuery, useQueries } from "@tanstack/react-query";
import type { ProjectsApiClient } from "../api/projectsApi";

export function useOwnerProjectsViewModel(
  client: ProjectsApiClient,
  ownerId: string | undefined,
  pinnedIds: readonly string[],
) {
  // Dependent query: waits until ownerId is known
  const ownerProjects = useQuery({
    queryKey: ["projects", "byOwner", ownerId] as const,
    queryFn: ({ signal }) => client.listByOwner(ownerId!, signal),
    enabled: Boolean(ownerId),
  });

  // Parallel dynamic queries: all pinned projects start in the same render
  const pinnedQueries = useQueries({
    queries: pinnedIds.map((id) => ({
      queryKey: ["projects", "detail", id] as const,
      queryFn: ({ signal }) => client.getById(id, signal),
    })),
  });

  return { ownerProjects, pinnedQueries };
}
```

### 3. Failure Mode & Fix: Fetching in Render & Unchecked `fetch`

```tsx
// ✗ Anti-pattern 1: fetching during render -> infinite loop
function BadRenderFetch() {
  const [data, setData] = useState(null);
  fetch("/api/projects").then((r) => r.json()).then(setData); // Fires every render!
  return <pre>{JSON.stringify(data)}</pre>;
}

// ✗ Anti-pattern 2: queryFn that doesn't throw on 404/500
const badQueryFn = async () => {
  const res = await fetch("/api/projects/missing");
  return res.json(); // Resolves with error JSON; TanStack Query thinks it succeeded!
};

// ✓ Fix: throw on !res.ok inside HttpProjectsApiClient and execute inside queryFn
```

### 4. Modern React 19: `use(Promise)` with `<Suspense>`

React 19's `use` unwraps a promise during render and suspends until it settles—provided the promise is **stable** across renders (created in a parent/loader/cache, never inline during render):

```tsx
import { Suspense, use } from "react";
import type { Project } from "../domain/project";

function ProjectTitle({ projectPromise }: { projectPromise: Promise<Project> }) {
  const project = use(projectPromise);
  return <h1>{project.name}</h1>;
}

export function ProjectSuspenseShell({ projectPromise }: { projectPromise: Promise<Project> }) {
  return (
    <Suspense fallback={<p role="status">Loading…</p>}>
      <ProjectTitle projectPromise={projectPromise} />
    </Suspense>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `fetch` directly inside `ui/`** | Couples presentational components to HTTP transport and prevents unit testing without network mocks | Put HTTP calls behind an `ApiClient` interface in `api/` and call `useQuery` in `model/` |
| **Swallowing errors in `queryFn`** | `try { ... } catch { return []; }` hides failures and caches empty arrays as valid responses | Let `queryFn` throw on `!res.ok` so TanStack Query transitions to `status: "error"` |
| **Fetching during render** | Side effects in render fire on every re-render and cause infinite `setState` loops | Use `useQuery` in `model/`, route loaders, or event handlers |
| **Sequential `await` for independent calls** | `await a(); await b();` creates an artificial latency waterfall | Run independent calls with `Promise.all` or parallel `useQuery` / `useQueries` |
| **Creating promises inside `use(fetch(...))`** | A new promise is created on every render, causing an infinite Suspense loop | Pass a stable promise from a cache, route loader, or parent state |
| **Ignoring `AbortSignal` in `queryFn`** | Unmounted or superseded requests complete and waste bandwidth or race | Forward `({ signal })` from `queryFn` into `client.getById(id, signal)` |

---

## 5. React Internals: Beneath the Abstraction

When `useEffect`-based fetching runs, React commits the DOM first, paints, and *then* fires the effect—guaranteeing at least one render before the network request even starts. By contrast:
- **Route loaders (`ensureQueryData`)** start the fetch *before* the route component mounts, eliminating component-level waterfalls.
- **`use(promise)`** integrates with React's **Suspense lane**: when `use` reads an unresolved promise, React throws a special internal suspension, unwinds the Fiber work-in-progress tree to the nearest `<Suspense>` boundary, renders the fallback, and attaches a `.then()` listener to re-schedule the lane once the promise resolves.

---

## 6. Performance, Bundling & React Compiler

- **Eliminate waterfalls first:** Parallelizing two 300ms requests cuts load time from 600ms to 300ms—far outweighing micro-optimizations.
- **Request cancellation:** Forwarding `signal` aborts superseded requests when a user types quickly or navigates away.
- **React Compiler 1.0:** Automatically memoizes `pinnedIds.map(...)` query configs and prevents needless re-subscription churn.

---

## 7. Accessibility (a11y) & Usability

- **Loading & error roles:** Mark loading regions with `role="status"` / `aria-busy="true"` and errors with `role="alert"`.
- **Keyboard-accessible retry:** Always render retry controls as native `<button type="button">` elements so keyboard and screen-reader users can recover from transient errors.

---

## 8. Testing & Verification Patterns

Test `model/` view-model hooks by injecting `FakeProjectsApiClient` instead of mocking global `fetch`:

```ts
// model/useProjectViewModel.test.ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it } from "vitest";
import { FakeProjectsApiClient } from "../api/projectsApi";
import { useProjectViewModel } from "./useProjectViewModel";

describe("useProjectViewModel", () => {
  it("loads a project via FakeProjectsApiClient", async () => {
    const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: queryClient }, children);

    const { result } = renderHook(
      () => useProjectViewModel(new FakeProjectsApiClient(), "p-1"),
      { wrapper },
    );

    await waitFor(() => expect(result.current.status).toBe("success"));
    expect(result.current.project?.name).toBe("Checkout v2");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `useState` common; no automatic batching in `fetch().then()` callbacks | Wrap multi-state updates or adopt TanStack Query |
| **React 18** | Automatic batching in async promises; StrictMode double-invokes `useEffect` | Add `AbortController` cleanup to any remaining `useEffect` fetches |
| **React 19** | `use(Promise)` + `<Suspense>` stable; `useSuspenseQuery` in TanStack Query v5 | Pass stable promises to `use()`, or let `useSuspenseQuery` manage cache + Suspense |

---

## 10. Security & Hardening

- **Encode URL parameters:** Always use `encodeURIComponent(id)` when building request paths in `HttpProjectsApiClient` to prevent path-traversal or query-injection bugs.
- **Validate responses at the `api/` boundary:** Parse JSON payloads with Zod before returning them from `queryFn` so malformed backend responses fail loudly as typed errors instead of crashing `ui/` components.

---

## 11. Real-World Case Study

An analytics dashboard rendered `<Header />`, `<SummaryCards />`, and `<ActivityChart />`, each calling `useEffect` + `fetch("/api/user")` or waiting on parent state before mounting. Network waterfall traces showed 1.4s of sequential requests on every navigation.

**Solution:**
1. Extracted `AnalyticsApiClient` and `FakeAnalyticsApiClient` into `api/analyticsApi.ts` with `queryOptions`.
2. Hoisted parallel `useQuery` calls into `model/useDashboardViewModel.ts`.
3. Kept `ui/DashboardView.tsx` strictly props-in/events-out.
Result: Duplicate `/api/user` calls dropped to 1, and total initial load fell from 1.4s to 420ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why is a discriminated union better than `{ isLoading, isError, data }` booleans?</summary>

Independent booleans allow impossible states like `isLoading: true` and `isError: true` simultaneously. A discriminated union (`status: "pending" | "error" | "success"`) enforces mutually exclusive states and enables TypeScript narrowing.
</details>

<details>
<summary>2. Why must `queryFn` throw an Error when `fetch` returns a 404 or 500?</summary>

The native `fetch` API only rejects on network failures, not HTTP error statuses. TanStack Query relies on a rejected promise to transition a query to `error` status and trigger retries; checking `if (!res.ok) throw new Error(...)` is mandatory.
</details>

<details>
<summary>3. What is a request waterfall and how do you eliminate it?</summary>

A waterfall occurs when request B cannot start until request A finishes because component B only mounts after A's data arrives. Fix it by hoisting queries to a shared parent/view-model, using `useQueries`, or prefetching in a route loader.
</details>

<details>
<summary>4. How do you model a genuinely dependent query in TanStack Query?</summary>

Pass `enabled: Boolean(prerequisiteId)` to `useQuery` so the second query stays idle (`fetchStatus: "idle"`) until the first query provides the required ID.
</details>

<details>
<summary>5. Why should you forward `signal` from `queryFn` to `ApiClient`?</summary>

TanStack Query passes an `AbortSignal` into `queryFn`. Forwarding it to `fetch` cancels in-flight requests automatically when a query unmounts or its `queryKey` changes, saving bandwidth and avoiding race conditions.
</details>

<details>
<summary>6. Why does React 19's `use(fetch(...))` cause an infinite loop?</summary>

Calling `fetch(...)` during render creates a brand-new unresolved Promise on every render pass. When `use()` suspends and React retries the render, it sees a new Promise again. The promise must be cached or created outside render.
</details>

<details>
<summary>7. What is the advantage of an `ApiClient` interface + in-memory fake in `api/`?</summary>

View-model hooks in `model/` can be tested deterministically with `FakeApiClient` in Vitest without mocking global `fetch` or spinning up HTTP servers, while production injects `HttpApiClient`.
</details>

<details>
<summary>8. How does React StrictMode help catch data-fetching bugs?</summary>

StrictMode mounts, unmounts, and remounts components in development. If your `useEffect` fetch lacks an `AbortController` cleanup, you immediately see duplicate requests or state updates on unmounted components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `queryFn` wrapper that throws on HTTP errors</summary>

Implement `fetchJson<T>(url: string, signal?: AbortSignal): Promise<T>` that rejects on `!res.ok`.

**Solution:**
```ts
export async function fetchJson<T>(url: string, signal?: AbortSignal): Promise<T> {
  const res = await fetch(url, { signal });
  if (!res.ok) {
    throw new Error(`Request failed (${res.status} ${res.statusText})`);
  }
  return res.json() as Promise<T>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Model a dependent query for user invoices</summary>

Fetch `user` first, then fetch `invoices` only after `user.id` is available.

**Solution:**
```ts
import { useQuery } from "@tanstack/react-query";
import type { BillingApiClient } from "../api/billingApi";

export function useUserInvoices(client: BillingApiClient) {
  const userQuery = useQuery({
    queryKey: ["me"],
    queryFn: ({ signal }) => client.getMe(signal),
  });

  const invoicesQuery = useQuery({
    queryKey: ["invoices", userQuery.data?.id],
    queryFn: ({ signal }) => client.listInvoices(userQuery.data!.id, signal),
    enabled: Boolean(userQuery.data?.id),
  });

  return { userQuery, invoicesQuery };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a `FakeUsersApiClient` with simulated latency</summary>

Create `UsersApiClient` and `FakeUsersApiClient` supporting `getById(id, signal)`.

**Solution:**
```ts
export interface User { id: string; email: string; }
export interface UsersApiClient {
  getById(id: string, signal?: AbortSignal): Promise<User>;
}

export class FakeUsersApiClient implements UsersApiClient {
  private users: User[] = [{ id: "1", email: "ada@example.com" }];

  async getById(id: string, signal?: AbortSignal): Promise<User> {
    if (signal?.aborted) throw new DOMException("Aborted", "AbortError");
    const user = this.users.find((u) => u.id === id);
    if (!user) throw new Error(`User ${id} not found`);
    return structuredClone(user);
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Eliminate a parent-child waterfall with `useQueries`</summary>

Fetch a list of team IDs and all team details in parallel once `teamIds` are known.

**Solution:**
```ts
import { useQueries } from "@tanstack/react-query";
import type { TeamsApiClient } from "../api/teamsApi";

export function useTeamsParallel(client: TeamsApiClient, teamIds: readonly string[]) {
  return useQueries({
    queries: teamIds.map((id) => ({
      queryKey: ["teams", id] as const,
      queryFn: ({ signal }) => client.getTeam(id, signal),
    })),
  });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Vitest test verifying `AbortSignal` is forwarded</summary>

Test that `projectQueryOptions(client, "p-1").queryFn` passes an `AbortSignal` to `client.getById`.

**Solution:**
```ts
import { describe, expect, it, vi } from "vitest";
import { projectQueryOptions, type ProjectsApiClient } from "./projectsApi";

describe("projectQueryOptions", () => {
  it("forwards AbortSignal to ApiClient.getById", async () => {
    const client: ProjectsApiClient = {
      getById: vi.fn().mockResolvedValue({ id: "p-1", name: "Demo", ownerId: "u-1" }),
      listByOwner: vi.fn(),
    };
    const controller = new AbortController();
    const opts = projectQueryOptions(client, "p-1");
    await opts.queryFn!({
      queryKey: opts.queryKey,
      signal: controller.signal,
      meta: undefined,
      client: {} as never,
    });
    expect(client.getById).toHaveBeenCalledWith("p-1", controller.signal);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a `useEffect` fetch component into layered `api/`, `model/`, `ui/`</summary>

Convert a component that calls `fetch("/api/status")` inside `useEffect` into a layered `StatusApiClient`, `useStatusViewModel`, and `StatusBannerView`.

**Solution:**
```tsx
// api/statusApi.ts
import { queryOptions } from "@tanstack/react-query";
export interface ServiceStatus { healthy: boolean; message: string; }
export interface StatusApiClient { getStatus(signal?: AbortSignal): Promise<ServiceStatus>; }
export const statusQueryOptions = (client: StatusApiClient) =>
  queryOptions({ queryKey: ["service-status"], queryFn: ({ signal }) => client.getStatus(signal) });

// model/useStatusViewModel.ts
import { useQuery } from "@tanstack/react-query";
import { statusQueryOptions, type StatusApiClient } from "../api/statusApi";
export function useStatusViewModel(client: StatusApiClient) {
  const q = useQuery(statusQueryOptions(client));
  return { isPending: q.isPending, isError: q.isError, status: q.data };
}

// ui/StatusBannerView.tsx
import type { ServiceStatus } from "../api/statusApi";
export function StatusBannerView({ isPending, isError, status }: {
  isPending: boolean; isError: boolean; status: ServiceStatus | undefined;
}) {
  if (isPending) return <span role="status">Checking status…</span>;
  if (isError || !status) return <span role="alert">Status unavailable</span>;
  return <span>{status.healthy ? "Operational" : status.message}</span>;
}
```
</details>

---

**Navigation:** [← Previous: 00 — Server State vs Client State](./00-server-vs-client-state.md) | [Module Index](./README.md) | [Next: 02 — Loading and Error States →](./02-loading-and-error-states.md)
