# Caching and Synchronization

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Structural sharing preserves unchanged object references in memory, allowing React Compiler 1.0 and `memo` to skip re-renders on no-op background refetches.

---

## 1. Concept Overview

The `QueryCache` is the core of TanStack Query. Understanding **when it serves cached data, when it refetches in the background, and when it evicts unused entries** eliminates nearly all "why did it refetch?" and "why is this stale?" surprises.

Every entry in the cache is governed by two independent timers:
1. **`staleTime`** (default `0`): How long fetched data is considered **fresh**.
2. **`gcTime`** (default `5 * 60_000`, formerly `cacheTime` in v4): How long **unused** (zero active observers) data stays in memory before garbage collection.

```mermaid
stateDiagram-v2
  [*] --> Fresh: fetch succeeds
  Fresh --> Stale: staleTime elapses
  Stale --> Stale: served instantly + background refetch on trigger
  Fresh --> Inactive: all observers unmount
  Stale --> Inactive: all observers unmount
  Inactive --> Fresh: observer remounts before gcTime
  Inactive --> Evicted: gcTime elapses (deleted from memory)
```

In our layered architecture:
- **`api/`** sets entity-appropriate `staleTime` and `gcTime` inside `queryOptions` and defines `projectKeys`.
- **`model/`** triggers `invalidateQueries`, `setQueryData`, and `prefetchQuery` via `useQueryClient()`.
- **`ui/`** never touches `QueryClient`—it receives `data`, `isRefetching`, and event callbacks like `onPrefetch(id)` or `onRefresh()`.

---

## 2. Key Mechanics & Architecture

### `staleTime` vs. `gcTime`

| Option | Default | Controls | Countdown Starts When |
| :--- | :--- | :--- | :--- |
| **`staleTime`** | `0` ms | **Refetching** (when triggers are allowed to refresh) | Fetch succeeds |
| **`gcTime`** | `300_000` ms (5 min) | **Memory eviction** (how long Back navigation stays instant) | Last component using the key unmounts |

**Stale-While-Revalidate:** When a component mounts and cached data is **stale** (but not yet garbage-collected):
1. TanStack Query renders the cached data **immediately** (zero spinner).
2. If a refetch trigger fires, it fetches in the background.
3. When the response arrives, structural sharing updates only changed references.

### Refetch Triggers (Only Fire When Data Is Stale)

| Trigger | Default Option | Fires When |
| :--- | :--- | :--- |
| **Mount** | `refetchOnMount: true` | A component subscribing to the query mounts |
| **Window focus** | `refetchOnWindowFocus: true` | Browser tab/window regains focus |
| **Reconnect** | `refetchOnReconnect: true` | Device regains network connectivity |
| **Interval** | `refetchInterval: false` | Polling timer ticks (e.g., `15_000` ms) |
| **Manual / Invalidate** | Always | `invalidateQueries()` or `refetch()` is called |

### Cache Manipulation Methods

| Method | Effect | Typical Use |
| :--- | :--- | :--- |
| `invalidateQueries` | Marks matching keys stale + refetches **active** ones | Default after mutations |
| `refetchQueries` | Forces immediate refetch regardless of `staleTime` | Explicit "Refresh" button |
| `resetQueries` | Clears data back to `pending` and refetches active | Full reset |
| `removeQueries` | Deletes entries immediately with no refetch | Deleting a detail record |
| `cancelQueries` | Aborts in-flight fetches | Before optimistic updates |
| `clear()` | Wipes the entire cache | User logout / account switch |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Focus/online listeners attach to `window` via `focusManager` / `onlineManager` outside React's render cycle. |
| **Batching Semantics** | Structural sharing runs after `queryFn` resolves; if JSON is deeply equal, `data` keeps its exact reference and no re-render is scheduled. |
| **StrictMode Behavior** | Rapid mount -> unmount -> mount in dev does not evict cache entries because `gcTime` (5 min) far exceeds StrictMode's remount cycle. |
| **React Compiler Impact** | Stable `data` references from structural sharing pair with Compiler auto-memoization to avoid cascading child renders. |

---

## 3. Real-World Code Examples

### 1. Basic: Tuning `staleTime` & `gcTime` Per Entity in `api/`

```ts
import { queryOptions } from "@tanstack/react-query";

export interface Country { code: string; name: string; }
export interface UserProfile { id: string; name: string; }

export interface ReferenceApiClient {
  listCountries(signal?: AbortSignal): Promise<Country[]>;
  getProfile(signal?: AbortSignal): Promise<UserProfile>;
}

// Static reference data: never becomes stale automatically
export const countriesQuery = (client: ReferenceApiClient) =>
  queryOptions({
    queryKey: ["countries"] as const,
    queryFn: ({ signal }) => client.listCountries(signal),
    staleTime: Infinity,
    gcTime: 24 * 60 * 60_000,
  });

// User profile: fresh for 5 minutes, kept in memory for 15 minutes after unmount
export const profileQuery = (client: ReferenceApiClient) =>
  queryOptions({
    queryKey: ["profile"] as const,
    queryFn: ({ signal }) => client.getProfile(signal),
    staleTime: 5 * 60_000,
    gcTime: 15 * 60_000,
  });
```

### 2. Realistic: Seeding Detail Cache with `initialData` + Hover Prefetch in `model/`

```ts
import { useQuery, useQueryClient } from "@tanstack/react-query";
import { projectDetailQuery, projectKeys, type Project, type ProjectsApiClient } from "../api/projectsApi";

export function useProjectDetailViewModel(client: ProjectsApiClient, id: string) {
  const queryClient = useQueryClient();

  const query = useQuery({
    ...projectDetailQuery(client, id),
    // Seed from list cache if available, preserving its actual timestamp!
    initialData: () =>
      queryClient
        .getQueryData<Project[]>(projectKeys.list({}))
        ?.find((p) => p.id === id),
    initialDataUpdatedAt: () =>
      queryClient.getQueryState(projectKeys.list({}))?.dataUpdatedAt,
  });

  return {
    project: query.data,
    isPending: query.isPending,
    isRefetching: query.isFetching && !query.isPending,
    onPrefetchSibling: (siblingId: string) => {
      void queryClient.prefetchQuery(projectDetailQuery(client, siblingId));
    },
  };
}
```

### 3. Failure Mode & Fix: Mutating Cached Objects Inside `setQueryData`

```ts
// ✗ Anti-pattern: mutating the cached array/object in place
queryClient.setQueryData<Project[]>(projectKeys.list({}), (old) => {
  if (old) old[0].name = "Mutated"; // Same reference! React & observers don't detect change!
  return old;
});

// ✓ Fix: always return a new immutable array/object
queryClient.setQueryData<Project[]>(projectKeys.list({}), (old) =>
  old?.map((p, idx) => (idx === 0 ? { ...p, name: "Updated" } : p)),
);
```

### 4. Prefix Invalidation vs. Exact Invalidation

```ts
// Invalidates ["projects", "list", { status: "open" }] AND ["projects", "list", {}]
await queryClient.invalidateQueries({ queryKey: projectKeys.lists() });

// Invalidates ONLY ["projects", "detail", "42"]
await queryClient.invalidateQueries({
  queryKey: projectKeys.detail("42"),
  exact: true,
});
```

```text
Output (Vitest cache lifecycle check):
PASS  src/features/projects/api/cacheLifecycle.test.ts
  ✓ serves fresh data without second ApiClient call, then refetches after invalidateQueries (12 ms)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Confusing `staleTime` and `gcTime`** | Setting `gcTime: 0` thinking it disables caching, or `staleTime: 0` expecting memory cleanup | Use `staleTime` for refetch freshness and `gcTime` for unused-entry retention |
| **Fighting `staleTime: 0` with `refetchOnWindowFocus: false`** | Disables helpful sync triggers instead of configuring a realistic `staleTime` | Keep `refetchOnWindowFocus: true` and set `staleTime: 30_000` globally |
| **Mutating `old` in `setQueryData`** | Breaks reference equality checks so subscribed components never re-render | Return new arrays/objects (`old?.map(...)`, `{ ...item, ... }`) |
| **Calling `invalidateQueries()` with no key** | Invalidates and refetches every active query in the entire application | Target specific prefixes (`projectKeys.lists()`) via key factories |
| **Using `initialData` as a fake placeholder** | Writes fake data into the cache as if it were real server data | Use `placeholderData` for temporary stand-ins and `initialData` only for real data |
| **Forgetting `queryClient.clear()` on logout** | Next user briefly sees the previous user's cached snapshot in memory | Call `queryClient.clear()` inside your logout handler |

---

## 5. React Internals: Beneath the Abstraction

**Structural Sharing:** When a background refetch resolves, TanStack Query runs `replaceEqualDeep(prevData, nextData)`. It recursively compares arrays and plain objects:
- If `nextData[0]` is deeply equal to `prevData[0]`, it reuses the exact `prevData[0]` object reference.
- If nothing changed across the entire payload, `data` keeps its exact top-level reference, so `useSyncExternalStore` sees an unchanged snapshot and **zero React re-renders** occur.
- If your `queryFn` returns non-JSON objects (like `Map`, `Set`, or `Date` instances), disable it per-query with `structuralSharing: false`.

---

## 6. Performance, Bundling & React Compiler

- **Hover prefetching:** Calling `queryClient.prefetchQuery(...)` on link hover/focus warms the cache before navigation; if the entry is still fresh (`staleTime`), `prefetchQuery` is a no-op.
- **Prevent unbounded memory growth:** Avoid putting every keystroke of a search input into `queryKey` with a long `gcTime`—debounce the search term in `model/` or `state/` first.
- **React Compiler 1.0:** Because structural sharing preserves unchanged item references, React Compiler's auto-memoization skips re-rendering unchanged list rows automatically.

---

## 7. Accessibility (a11y) & Usability

- **Respect user focus during background sync:** When `stale-while-revalidate` updates a list in the background, preserve stable React `key={item.id}` values so keyboard focus and scroll position are never lost.
- **Announce manual refreshes:** When a user clicks an explicit "Refresh" button (`refetchQueries`), reflect `isRefetching` via `aria-busy="true"` or a polite `role="status"` region.

---

## 8. Testing & Verification Patterns

Verify `staleTime` freshness and `invalidateQueries` behavior deterministically with `FakeProjectsApiClient`:

```ts
import { QueryClient } from "@tanstack/react-query";
import { describe, expect, it, vi } from "vitest";
import { projectKeys, projectsListQuery, type ProjectsApiClient } from "./projectsApi";

describe("Cache freshness and invalidation", () => {
  it("skips refetch while fresh and refetches after invalidateQueries", async () => {
    const listSpy = vi.fn().mockResolvedValue([{ id: "1", name: "Core", status: "open" }]);
    const client: ProjectsApiClient = { list: listSpy, getById: vi.fn() };
    const qc = new QueryClient();

    await qc.ensureQueryData(projectsListQuery(client, {}));
    await qc.ensureQueryData(projectsListQuery(client, {}));
    expect(listSpy).toHaveBeenCalledTimes(1);

    await qc.invalidateQueries({ queryKey: projectKeys.lists(), refetchType: "all" });
    expect(listSpy).toHaveBeenCalledTimes(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19 & Query v4 -> v5)

| Version / Release | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `cacheTime` (default 5 min); `refetchActive` / `refetchInactive` flags on `invalidateQueries` | Rename `cacheTime` to `gcTime`; use `refetchType: "active" | "inactive" | "all" | "none"` |
| **TanStack Query v5 (`v5.108`)** | `gcTime` replaces `cacheTime`; `QueryCache` + `useSyncExternalStore` | Update all `cacheTime` references to `gcTime` |
| **React 19 (19.0–19.3)** | `<Activity>` preserves hidden UI state; React Compiler 1.0 stabilizes memoization | Keep server data in `QueryCache` even inside `<Activity mode="hidden">` so `gcTime` manages eviction |

---

## 10. Security & Hardening

- **Never persist sensitive PII to `localStorage`:** If using `@tanstack/react-query-persist-client` for offline support, filter out auth/financial queries with `shouldDehydrateQuery` and version the cache with a `buster` string.
- **Scope keys by user/tenant ID:** If your app supports switching workspaces or accounts without a full page reload, include `tenantId` / `userId` in `queryKey` and still call `queryClient.clear()` on logout.

---

## 11. Real-World Case Study

A collaborative ticketing app used `staleTime: 0` globally and `refetchOnWindowFocus: false` because developers thought focus refetches were "noisy." As a result, agents looking at a ticket queue after lunch assigned already-claimed tickets, causing conflicts.

**Fix:**
1. Removed `refetchOnWindowFocus: false` and set a global `staleTime: 20_000` in `QueryClient`.
2. Set `staleTime: Infinity` on static lookup tables (`statuses`, `priorities`) in `api/`.
3. Added hover `prefetchQuery` in `model/useTicketQueueViewModel.ts`.
Result: API traffic dropped by 45%, and agents always saw fresh ticket assignments within 20 seconds of returning to the tab.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `staleTime` and `gcTime` (formerly `cacheTime`)?</summary>

`staleTime` determines how long data is considered fresh (preventing automatic background refetches). `gcTime` determines how long **inactive** (unmounted) cache entries remain in memory before garbage collection.
</details>

<details>
<summary>2. What happens when a component mounts and its query data is stale, but not yet garbage-collected?</summary>

TanStack Query immediately serves the stale cached data (avoiding a loading spinner) and simultaneously triggers a background refetch (`isRefetching: true`) to update the cache in place.
</details>

<details>
<summary>3. Which events trigger a refetch in TanStack Query by default?</summary>

Component mount (`refetchOnMount`), browser window focus (`refetchOnWindowFocus`), and network reconnection (`refetchOnReconnect`)—all only when the query is **stale**—plus manual `refetch()` or `invalidateQueries()`.
</details>

<details>
<summary>4. How does `invalidateQueries` treat active vs. inactive queries?</summary>

It marks all matching queries as stale. **Active** queries (currently rendered by a mounted observer) refetch immediately; **inactive** queries are only marked stale and will refetch the next time a component mounts them.
</details>

<details>
<summary>5. Why must you never mutate `old` inside `queryClient.setQueryData(key, old => ...)`?</summary>

TanStack Query compares references to notify subscribers. Mutating `old` in place keeps the same reference, so components won't re-render, and it corrupts any snapshots saved for optimistic rollback.
</details>

<details>
<summary>6. What is structural sharing and when should you disable it?</summary>

Structural sharing recursively compares new JSON responses against cached data and reuses unchanged object references to avoid unnecessary re-renders. Disable it (`structuralSharing: false`) if `queryFn` returns non-JSON class instances like `Date` or `Map`, or huge payloads where diffing is slower than rendering.
</details>

<details>
<summary>7. How do `initialData` and `initialDataUpdatedAt` work together?</summary>

`initialData` seeds the cache entry as real data (e.g., from a list cache). Passing `initialDataUpdatedAt` from the source query's `dataUpdatedAt` tells TanStack Query how old that seed actually is so `staleTime` is evaluated accurately.
</details>

<details>
<summary>8. Why should you call `queryClient.clear()` on logout?</summary>

The cache lives in memory across client-side route transitions. Clearing it on logout ensures a subsequent user logging into the same browser tab never sees cached data from the previous session.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure `countriesQuery` to never auto-refetch</summary>

Write `queryOptions` for a static list of countries that stays fresh indefinitely and stays in memory for 1 hour after unmount.

**Solution:**
```ts
import { queryOptions } from "@tanstack/react-query";
import type { ReferenceApiClient } from "./referenceApi";

export const countriesQuery = (client: ReferenceApiClient) =>
  queryOptions({
    queryKey: ["countries"] as const,
    queryFn: ({ signal }) => client.listCountries(signal),
    staleTime: Infinity,
    gcTime: 60 * 60_000,
  });
```
</details>

<details>
<summary>Exercise 2 (Easy): Invalidate all project lists without invalidating detail queries</summary>

Using `projectKeys`, write the `invalidateQueries` call that refreshes every filtered list but leaves `["projects", "detail", id]` untouched.

**Solution:**
```ts
await queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
```
</details>

<details>
<summary>Exercise 3 (Medium): Immutably update a single item in a cached list via `setQueryData`</summary>

Update `project.name` for `id === "42"` inside `projectKeys.list({})` without mutating the array or object.

**Solution:**
```ts
queryClient.setQueryData<Project[]>(projectKeys.list({}), (old) =>
  old?.map((project) =>
    project.id === "42" ? { ...project, name: "Renamed Project" } : project,
  ),
);
```
</details>

<details>
<summary>Exercise 4 (Medium): Seed a detail query from a list query with `initialDataUpdatedAt`</summary>

Pull the matching `Project` from `projectKeys.list({})` and pass its `dataUpdatedAt` timestamp.

**Solution:**
```ts
const detailQuery = useQuery({
  ...projectDetailQuery(client, projectId),
  initialData: () =>
    queryClient.getQueryData<Project[]>(projectKeys.list({}))?.find((p) => p.id === projectId),
  initialDataUpdatedAt: () =>
    queryClient.getQueryState(projectKeys.list({}))?.dataUpdatedAt,
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Prefetch on hover in `model/` and expose `onHover` to `ui/`</summary>

Add `onPrefetchProject(id)` to `useProjectsViewModel` using `prefetchQuery` and wire it to `onMouseEnter` and `onFocus` in `ui/`.

**Solution:**
```tsx
// model/useProjectsViewModel.ts
const onPrefetchProject = (id: string) => {
  void queryClient.prefetchQuery(projectDetailQuery(client, id));
};

// ui/ProjectRow.tsx
export function ProjectRow({ project, onPrefetch }: { project: Project; onPrefetch: (id: string) => void }) {
  return (
    <a
      href={`/projects/${project.id}`}
      onMouseEnter={() => onPrefetch(project.id)}
      onFocus={() => onPrefetch(project.id)}
    >
      {project.name}
    </a>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest test for `setQueryData` immutability and cache update</summary>

Verify that updating an item via `setQueryData` returns a new array reference while preserving untouched item references.

**Solution:**
```ts
import { QueryClient } from "@tanstack/react-query";
import { describe, expect, it } from "vitest";
import { projectKeys, type Project } from "./projectsApi";

describe("setQueryData immutability", () => {
  it("creates a new array reference and preserves untouched items", () => {
    const qc = new QueryClient();
    const initial: Project[] = [
      { id: "1", name: "A", status: "open" },
      { id: "2", name: "B", status: "open" },
    ];
    qc.setQueryData(projectKeys.list({}), initial);

    qc.setQueryData<Project[]>(projectKeys.list({}), (old) =>
      old?.map((p) => (p.id === "1" ? { ...p, name: "A2" } : p)),
    );

    const next = qc.getQueryData<Project[]>(projectKeys.list({}))!;
    expect(next).not.toBe(initial);
    expect(next[0].name).toBe("A2");
    expect(next[1]).toBe(initial[1]);
  });
});
```
</details>

---

**Navigation:** [← Previous: 03 — TanStack Query](./03-tanstack-query.md) | [Module Index](./README.md) | [Next: 05 — Mutations →](./05-mutations.md)
