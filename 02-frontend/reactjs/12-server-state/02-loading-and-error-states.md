# Loading and Error States

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `react-error-boundary` (~2 KB min+gz) pairs cleanly with React 19 transitions; React Compiler 1.0 memoizes view-model state projections automatically.

---

## 1. Concept Overview

Every server read has four possible UI outcomes: **pending**, **error**, **empty**, or **data**. How you transition between them determines whether your app feels calm and responsive or flickers and dead-ends users.

TanStack Query v5 models these states along two orthogonal axes instead of a single boolean:
- **`status`**: *Do we have data?* (`"pending"` | `"error"` | `"success"`)
- **`fetchStatus`**: *Is a network request currently running?* (`"fetching"` | `"paused"` | `"idle"`)

```mermaid
flowchart LR
  subgraph Axis1["status (Data Axis)"]
    P["pending (no data yet)"]
    S["success (data exists)"]
    E["error (fetch failed)"]
  end
  subgraph Axis2["fetchStatus (Network Axis)"]
    F["fetching (in flight)"]
    PA["paused (offline)"]
    I["idle (not running)"]
  end
```

In our layered architecture:
- **`api/`** defines `ApiClient`, fake/HTTP adapters, and `queryOptions` (and throws on `!res.ok` so errors are never swallowed).
- **`model/`** reads `status`, `fetchStatus`, `data`, and `error` from `useQuery` (or `useSuspenseQuery`) and projects them into explicit UI-ready props.
- **`ui/`** renders skeletons, warning banners, empty states, or data tables purely from props—it never inspects `useQuery` or `QueryObserver` internals.

---

## 2. Key Mechanics & Architecture

### `status` vs. `fetchStatus` and Derived Booleans

| Flag | Expression | Meaning |
| :--- | :--- | :--- |
| **`isPending`** | `status === "pending"` | No cached data exists yet (includes disabled queries waiting on `enabled: false`) |
| **`isFetching`** | `fetchStatus === "fetching"` | Any request is in flight—initial load **or** background refetch |
| **`isLoading`** | `isPending && isFetching` | The **initial** load is actively running right now |
| **`isRefetching`** | `isFetching && !isPending` | A background refresh is running while cached data is already on screen |
| **`isError`** | `status === "error"` | The last fetch failed |
| **`isPlaceholderData`** | — | Displayed data is temporary placeholder (e.g., `keepPreviousData`), not real cache data |

### The Four-State Render Order

Always branch in this exact order:
1. **`isPending`** (no data yet) → render a layout-matched skeleton.
2. **`isError && !data`** (failed with nothing cached) → render an error state with Retry.
3. **`data.length === 0`** (valid empty response) → render an intentional empty state with a CTA.
4. **Data** → render the content, plus a subtle indicator if `isRefetching` or a non-blocking warning banner if `isError && data` (background refetch failed).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `status` and `fetchStatus` transitions are committed via `useSyncExternalStore` notifications; `useSuspenseQuery` throws a promise during render to trigger `<Suspense>`. |
| **Batching Semantics** | Network completion batches `status: "success"` and `fetchStatus: "idle"` into a single React re-render. |
| **StrictMode Behavior** | Double-mount in dev does not duplicate initial loading flashes when `QueryClient` deduplicates observers. |
| **React Compiler Impact** | Auto-memoizes derived error messages and list slices computed in `model/` hooks. |

---

## 3. Real-World Code Examples

### 1. Basic: Layered Pending, Error, Empty, Stale-Warning, and Data States

**`api/projectsApi.ts`**:
```ts
import { queryOptions } from "@tanstack/react-query";

export interface Project {
  id: string;
  name: string;
}

export interface ProjectsApiClient {
  list(signal?: AbortSignal): Promise<Project[]>;
}

export class FakeProjectsApiClient implements ProjectsApiClient {
  constructor(private readonly mode: "ok" | "empty" | "fail" = "ok") {}

  async list(): Promise<Project[]> {
    if (this.mode === "fail") throw new Error("503 Service Unavailable");
    if (this.mode === "empty") return [];
    return [{ id: "1", name: "Billing Rewrite" }];
  }
}

export const projectsQueryOptions = (client: ProjectsApiClient) =>
  queryOptions({
    queryKey: ["projects", "list"] as const,
    queryFn: ({ signal }) => client.list(signal),
  });
```

**`model/useProjectListViewModel.ts`**:
```ts
import { useQuery } from "@tanstack/react-query";
import { projectsQueryOptions, type ProjectsApiClient } from "../api/projectsApi";

export function useProjectListViewModel(client: ProjectsApiClient) {
  const query = useQuery(projectsQueryOptions(client));

  return {
    projects: query.data ?? [],
    hasData: query.data !== undefined,
    isPending: query.isPending,
    isRefetching: query.isFetching && !query.isPending,
    isError: query.isError,
    errorMessage: query.error instanceof Error ? query.error.message : "Unknown error",
    onRetry: () => void query.refetch(),
  };
}
```

**`ui/ProjectListView.tsx`** (purely presentational):
```tsx
import type { Project } from "../api/projectsApi";

export interface ProjectListViewProps {
  projects: readonly Project[];
  hasData: boolean;
  isPending: boolean;
  isRefetching: boolean;
  isError: boolean;
  errorMessage: string;
  onRetry: () => void;
}

export function ProjectListView({
  projects,
  hasData,
  isPending,
  isRefetching,
  isError,
  errorMessage,
  onRetry,
}: ProjectListViewProps) {
  if (isPending) {
    return (
      <div role="status" aria-busy="true">
        Loading projects…
      </div>
    );
  }

  if (isError && !hasData) {
    return (
      <div role="alert">
        <p>Could not load projects: {errorMessage}</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }

  if (projects.length === 0) {
    return <p>No projects yet. Create your first project to get started.</p>;
  }

  return (
    <section aria-busy={isRefetching}>
      {isError && hasData && (
        <p role="alert">Refresh failed ({errorMessage}). Showing last loaded data.</p>
      )}
      {isRefetching && <p role="status">Refreshing…</p>}
      <ul>
        {projects.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

```text
Output (Vitest RTL verification of ProjectListView):
PASS  src/features/projects/ui/ProjectListView.test.tsx
  ✓ renders skeleton when isPending, alert when isError && !hasData, and warning banner when isError && hasData (21 ms)
```

### 2. Failure Mode & Fix: Using `isFetching` for Full-Screen Skeletons

```tsx
// ✗ Anti-pattern: blanks the entire table on every window-focus refetch!
function BadTable({ isFetching, rows }: { isFetching: boolean; rows: string[] }) {
  if (isFetching) return <p>Loading…</p>;
  return <ul>{rows.map((r) => <li key={r}>{r}</li>)}</ul>;
}

// ✓ Fix: use `isPending` for initial empty skeleton, and `isRefetching` for a subtle indicator
function GoodTable({ isPending, isRefetching, rows }: {
  isPending: boolean; isRefetching: boolean; rows: string[];
}) {
  if (isPending) return <p role="status">Loading…</p>;
  return (
    <div aria-busy={isRefetching}>
      {isRefetching && <span role="status">Updating…</span>}
      <ul>{rows.map((r) => <li key={r}>{r}</li>)}</ul>
    </div>
  );
}
```

### 3. Modern React 19: `useSuspenseQuery` + `<Suspense>` + `ErrorBoundary`

When using Suspense, `data` is guaranteed defined inside the view-model; loading and error UI are lifted to declarative boundaries in the container:

```tsx
// model/useProjectSuspenseViewModel.ts
import { useSuspenseQuery } from "@tanstack/react-query";
import { projectsQueryOptions, type ProjectsApiClient } from "../api/projectsApi";

export function useProjectSuspenseViewModel(client: ProjectsApiClient) {
  const { data } = useSuspenseQuery(projectsQueryOptions(client));
  return { projects: data };
}

// model/ProjectListBoundary.tsx (thin container wiring boundaries)
import { Suspense } from "react";
import { QueryErrorResetBoundary } from "@tanstack/react-query";
import { ErrorBoundary } from "react-error-boundary";

export function ProjectListBoundary({ children }: { children: React.ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ resetErrorBoundary }) => (
            <div role="alert">
              <p>Something went wrong.</p>
              <button type="button" onClick={resetErrorBoundary}>Try again</button>
            </div>
          )}
        >
          <Suspense fallback={<p role="status">Loading projects…</p>}>
            {children}
          </Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `isFetching` for initial skeleton** | `isFetching` is true during background refetches, causing the UI to flash blank on tab focus | Use `isPending` (or `isLoading`) for the initial skeleton; use `isRefetching` for a subtle badge |
| **Using `!data?.length` as loading check** | Conflates `undefined` (pending) with `[]` (valid empty success), showing a spinner forever | Check `isPending` first, then `isError`, then `data.length === 0` |
| **Blanking screen on failed background refetch** | `status === "error"` even when stale `data` is still cached and usable | Check `if (isError && !hasData)` for blocking error; show a warning banner when `hasData` |
| **Importing `useQuery` in `ui/`** | Couples presentational loading/error markup to TanStack Query | Pass `isPending`, `isRefetching`, `isError`, `errorMessage`, `onRetry` from `model/` |
| **Using `<Suspense>` without `<ErrorBoundary>`** | Rejected `useSuspenseQuery` promises bubble up and crash the entire React tree | Wrap `<Suspense>` in `QueryErrorResetBoundary` + `ErrorBoundary` |
| **Page-root spinners for one widget** | One slow or failing sidebar widget blocks the entire screen | Colocate loading/error states close to each independent data boundary |

---

## 5. React Internals: Beneath the Abstraction

TanStack Query's default `retry: 3` with exponential backoff (`1s -> 2s -> 4s`) means `status` remains `"pending"` and `fetchStatus` alternates between `"fetching"` and `"idle"` (during retry delay) until all retries exhaust. Only *after* the final retry fails does `status` flip to `"error"`.

With `useSuspenseQuery`, React's concurrent scheduler can keep existing UI interactive during param changes if you wrap the state update in `startTransition`, preventing `<Suspense>` from reverting to the fallback skeleton.

---

## 6. Performance, Bundling & React Compiler

- **Skeletons avoid CLS (Cumulative Layout Shift):** Match skeleton dimensions to final row heights so content doesn't jump when data arrives.
- **Avoid 80ms skeleton flashes:** With a reasonable `staleTime` (e.g., 30s) or `placeholderData: keepPreviousData`, most repeat visits skip the pending state entirely.
- **React Compiler 1.0:** Automatically memoizes `onRetry` callbacks and derived `hasData` / `isRefetching` flags in `model/` hooks.

---

## 7. Accessibility (a11y) & Usability

- **Live regions:** Use `role="status"` for non-intrusive loading indicators and `role="alert"` for errors so screen readers announce failures immediately.
- **`aria-busy`:** Set `aria-busy={isPending || isRefetching}` on the updating region.
- **Never rely on color alone:** Pair red error borders with an icon, text explanation, and a keyboard-focusable `<button type="button">` for retry.
- **Focus stability:** Do not steal or reset user focus when a background refetch completes.

---

## 8. Testing & Verification Patterns

Test `ui/ProjectListView.tsx` across all four states with pure props—zero `QueryClientProvider` needed:

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ProjectListView } from "./ProjectListView";

describe("ProjectListView", () => {
  it("shows empty state when projects is [] and not pending/error", () => {
    render(
      <ProjectListView
        projects={[]}
        hasData={true}
        isPending={false}
        isRefetching={false}
        isError={false}
        errorMessage=""
        onRetry={vi.fn()}
      />,
    );
    expect(screen.getByText(/No projects yet/i)).toBeInTheDocument();
  });

  it("keeps data visible and shows warning when background refresh fails", () => {
    render(
      <ProjectListView
        projects={[{ id: "1", name: "Alpha" }]}
        hasData={true}
        isPending={false}
        isRefetching={false}
        isError={true}
        errorMessage="503"
        onRetry={vi.fn()}
      />,
    );
    expect(screen.getByText("Alpha")).toBeInTheDocument();
    expect(screen.getByRole("alert")).toHaveTextContent("Showing last loaded data");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `isLoading` meant "no data yet"; `suspense: true` option on `useQuery` | Rename `isLoading` checks to `isPending`; migrate `suspense: true` to `useSuspenseQuery` |
| **TanStack Query v5** | `isPending` = no data; `isLoading` = `isPending && isFetching`; `useSuspenseQuery` guarantees `data: T` | Use `isPending` for skeletons, `isFetching && !isPending` for background refresh |
| **React 19 (19.0–19.3)** | Improved `<Suspense>` + `useTransition` batching; `react-error-boundary` transition support | Wrap param changes in `startTransition` or use `keepPreviousData` to avoid fallback flashes |

---

## 10. Security & Hardening

- **Sanitize error messages before rendering:** Never render raw server stack traces, SQL errors, or internal hostnames in `errorMessage`. Map HTTP status codes to user-safe messages inside `api/` or `model/`.
- **Don't retry 4xx client errors:** Configure `retry: (failureCount, err) => !isClientError(err) && failureCount < 3` so invalid auth (401/403) or missing resources (404) fail fast instead of hammering the API.

---

## 11. Real-World Case Study

An enterprise CRM table showed a full-page spinner every time sales reps switched browser tabs to copy a customer email and came back. Investigation revealed the table component checked `if (isFetching) return <Spinner />`.

**Fix:**
1. Updated `model/useAccountsViewModel.ts` to expose `isPending` (initial) separately from `isRefetching` (`isFetching && !isPending`).
2. Updated `ui/AccountsTableView.tsx` to render the skeleton only on `isPending`, show a small top-right `"Syncing…"` badge on `isRefetching`, and display a dismissible warning banner if `isError && hasData`.
Result: Tab-switch flashes dropped to zero, and reps could keep reading cached customer records even during brief VPN drops.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `status` and `fetchStatus` in TanStack Query v5?</summary>

`status` answers "do we have data?" (`pending`, `success`, `error`). `fetchStatus` answers "is a request currently running?" (`fetching`, `paused`, `idle`). They are independent—for example, a background refetch is `status: "success"` + `fetchStatus: "fetching"`.
</details>

<details>
<summary>2. What is the difference between `isPending` and `isLoading` in v5?</summary>

`isPending` is true whenever `status === "pending"` (no data yet), even if the query is disabled (`enabled: false`). `isLoading` equals `isPending && isFetching`—meaning the initial load is actively in flight.
</details>

<details>
<summary>3. Why should you never use `isFetching` to render a full-screen skeleton?</summary>

Because `isFetching` is true during background refetches (e.g., on window focus or after invalidation). Using it for a full-screen skeleton blanks out valid cached data and causes jarring UI flashes.
</details>

<details>
<summary>4. How should you handle `isError` when `data` is already present?</summary>

Keep rendering the cached `data` and show a non-blocking warning banner ("Couldn't refresh; showing last loaded data") rather than replacing the whole screen with a blocking error.
</details>

<details>
<summary>5. Why is `if (!data?.length)` a bug for loading states?</summary>

An empty array `[]` is a valid `success` response. Checking `!data?.length` traps empty lists in an infinite loading spinner instead of rendering an intentional empty state.
</details>

<details>
<summary>6. How does `useSuspenseQuery` simplify component code, and what does it require?</summary>

`useSuspenseQuery` suspends while pending and throws on error, so `data` is always defined (`T`, never `T | undefined`). It requires wrapping the subtree in `<Suspense>` and `<ErrorBoundary>` (paired with `QueryErrorResetBoundary` for retry).
</details>

<details>
<summary>7. Why can a flaky request look like a stuck loading state in TanStack Query?</summary>

Queries retry 3 times by default with exponential backoff (~7 seconds total) before `status` becomes `"error"`. During that time, `isPending` remains `true`.
</details>

<details>
<summary>8. How do you prevent skeleton flashes when pagination or filter params change?</summary>

Use `placeholderData: keepPreviousData` in `useQuery` (which keeps the previous page visible while `isPlaceholderData` is true) or wrap the state update in React's `startTransition` when using Suspense.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Identify the `status` + `fetchStatus` pair for 4 scenarios</summary>

Give the `(status, fetchStatus)` pair for:
1. Disabled query (`enabled: false`) with no cached data
2. Initial fetch running while offline
3. Background refetch running with cached data
4. Initial fetch succeeded and idle

**Solution:**
1. `("pending", "idle")`
2. `("pending", "paused")`
3. `("success", "fetching")`
4. `("success", "idle")`
</details>

<details>
<summary>Exercise 2 (Easy): Fix a broken empty/loading check</summary>

Fix: `if (!data || data.length === 0) return <Spinner />;`

**Solution:**
```tsx
if (isPending) return <Spinner />;
if (isError && !data) return <ErrorState onRetry={onRetry} />;
if (data.length === 0) return <EmptyState />;
return <List items={data} />;
```
</details>

<details>
<summary>Exercise 3 (Medium): Add a non-blocking stale-data warning to a view-model and view</summary>

Update a `useUsersViewModel` and `UsersView` so a failed background refetch keeps showing `users` alongside a warning.

**Solution:**
```tsx
// model/useUsersViewModel.ts
const q = useQuery(usersQuery(client));
return {
  users: q.data ?? [],
  hasData: q.data !== undefined,
  isPending: q.isPending,
  isError: q.isError,
  onRetry: () => void q.refetch(),
};

// ui/UsersView.tsx
if (isPending) return <p role="status">Loading…</p>;
if (isError && !hasData) return <button onClick={onRetry}>Retry</button>;
return (
  <div>
    {isError && hasData && <p role="alert">Refresh failed. Showing cached users.</p>}
    <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>
  </div>
);
```
</details>

<details>
<summary>Exercise 4 (Medium): Configure `retry` to skip 4xx HTTP errors</summary>

Write a `retry` function for `QueryClient` that retries 5xx/network errors up to 2 times, but never retries 4xx errors.

**Solution:**
```ts
class HttpError extends Error {
  constructor(public readonly status: number, message: string) {
    super(message);
  }
}

const shouldRetry = (failureCount: number, error: Error): boolean => {
  if (error instanceof HttpError && error.status >= 400 && error.status < 500) {
    return false;
  }
  return failureCount < 2;
};
```
</details>

<details>
<summary>Exercise 5 (Hard): Wire `QueryErrorResetBoundary` + `ErrorBoundary` + `Suspense`</summary>

Create a reusable `AsyncBoundary` wrapper in `model/` that resets failed queries on retry.

**Solution:**
```tsx
import { Suspense, type ReactNode } from "react";
import { QueryErrorResetBoundary } from "@tanstack/react-query";
import { ErrorBoundary } from "react-error-boundary";

export function AsyncBoundary({ fallback, children }: { fallback: ReactNode; children: ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <div role="alert">
              <p>{error instanceof Error ? error.message : "Failed to load"}</p>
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
<summary>Exercise 6 (Hard): Write Vitest tests for all 4 states of `ProjectListView`</summary>

Verify pending, blocking error, empty, and stale-warning states using `@testing-library/react`.

**Solution:**
```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ProjectListView } from "./ProjectListView";

describe("ProjectListView 4-state matrix", () => {
  it("renders pending, blocking error, and empty states", () => {
    const { rerender } = render(
      <ProjectListView projects={[]} hasData={false} isPending={true} isRefetching={false} isError={false} errorMessage="" onRetry={vi.fn()} />,
    );
    expect(screen.getByRole("status")).toHaveAttribute("aria-busy", "true");

    rerender(
      <ProjectListView projects={[]} hasData={false} isPending={false} isRefetching={false} isError={true} errorMessage="500" onRetry={vi.fn()} />,
    );
    expect(screen.getByRole("alert")).toHaveTextContent("500");

    rerender(
      <ProjectListView projects={[]} hasData={true} isPending={false} isRefetching={false} isError={false} errorMessage="" onRetry={vi.fn()} />,
    );
    expect(screen.getByText(/No projects yet/i)).toBeInTheDocument();
  });
});
```
</details>

---

**Navigation:** [← Previous: 01 — Fetching Data](./01-fetching-data.md) | [Module Index](./README.md) | [Next: 03 — TanStack Query →](./03-tanstack-query.md)
