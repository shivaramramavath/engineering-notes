# Server State vs Client State

- **Topic**: `12-server-state`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes derived values in components and view-model hooks; `@tanstack/react-query` tree-shakes unused utilities (~13 KB min+gz core).

---

## 1. Concept Overview

"State" in React usually starts with `useState`. However, applications manage two fundamentally different kinds of state, and treating them with the same tools is the root cause of most data-fetching bugs.

**Client state** is owned by your browser session. It exists only in memory (or `localStorage`/URL), is synchronous to read, and your app is the single source of truth: whether a sidebar is open, which tab is selected, or what a user typed into an unsaved input.

**Server state** is owned by a remote database or service. Your browser only holds an **asynchronous snapshot** that can become stale the moment it arrives because other users, background jobs, or other tabs can mutate the source of truth.

```mermaid
flowchart LR
  subgraph Client["Browser (Client Ownership)"]
    UI["ui/ (Props In, Events Out)"]
    State["state/ (Zustand / URL nuqs)"]
    Model["model/ (use*ViewModel)"]
    Cache["TanStack Query Cache (Snapshot)"]
  end
  subgraph Remote["Server (Source of Truth)"]
    DB[(Database / API)]
  end
  DB -- "api/ (ApiClient + queryOptions)" --> Cache
  Cache -- "useQuery (read snapshot)" --> Model
  State -- "useStore / URL params" --> Model
  Model -- "plain props & callbacks" --> UI
```

In our layered architecture:
- **`domain/`** defines pure entity types, Zod schemas, and business rules.
- **`api/`** defines the `ApiClient` interface, fake/HTTP adapters, and `queryOptions`.
- **`state/`** holds **only** client state (e.g., active filter, modal open state).
- **`model/`** composes `api/` (via `useQuery`) and `state/` inside a `use*ViewModel` hook.
- **`ui/`** receives plain props and callbacks—it never knows whether data came from a cache, a store, or a static array.

---

## 2. Key Mechanics & Architecture

| Dimension | Client State | Server State |
| :--- | :--- | :--- |
| **Source of truth** | Your React app / browser | Remote server / database |
| **Access model** | Synchronous | Asynchronous (`pending` / `error` / `success`) |
| **External mutation** | Never changes without your code | Changes from other users, tabs, or cron jobs |
| **Staleness** | Never stale | Always potentially stale |
| **Sharing** | Explicit (props, Context, Zustand) | Constant (header + page read the same user) |
| **Required machinery** | `useState`, Context, Zustand, URL | Caching, deduplication, refetching, invalidation |

### Where Each Kind of State Belongs

| Kind | Examples | Architecture Layer & Tool |
| :--- | :--- | :--- |
| **Server state** | Projects list, user profile, invoices | `api/` (`queryOptions`) + `model/` (`useQuery`) |
| **URL state** | Search query, filter status, page | `state/` (`nuqs` or router search params) |
| **Form state** | Unsaved draft values, field errors | `model/` (`react-hook-form` or `useActionState`) |
| **Local UI state** | Dropdown open, hover, focus | `ui/` (`useState`) |
| **Shared client state** | Theme, sidebar collapsed, wizard step | `state/` (Zustand store behind an interface) |

### "Fresh Enough" Design Rule

Server state is never guaranteed *current*, only *fresh enough*. Before writing a query, decide its staleness budget:

| Data Category | Tolerable Staleness | Typical `staleTime` |
| :--- | :--- | :--- |
| Countries, feature flags | Hours or days | `Infinity` (invalidate on deploy/action) |
| Current user profile | Minutes | `5 * 60_000` (5 min) |
| Project list / dashboard | Seconds to a minute | `30_000` (30 sec) |
| Live stock ticker / chat | Sub-second | `0` + WebSocket/SSE push |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Client state updates schedule a synchronous React render; server state reads subscribe to an external cache store during render and trigger async network fetches in effects/subscriptions. |
| **Batching Semantics** | React 19 batches both `useState` updates and external store notifications (`useSyncExternalStore`) triggered inside async callbacks and microtasks. |
| **StrictMode Behavior** | Double-invocation in dev exposes impure fetches in render and missing cleanup; TanStack Query deduplicates mounted observers cleanly. |
| **React Compiler Impact** | Auto-memoizes derived values computed from `data` in `model/` and `ui/`, reducing the need for manual `useMemo` around filtered lists. |

---

## 3. Real-World Code Examples

### 1. Basic: Layered Separation of Client Filter vs. Server Projects

**`domain/project.ts`** (pure TypeScript, zero React):
```ts
export interface Project {
  id: string;
  name: string;
  status: "open" | "archived";
}

export type ProjectFilter = "all" | "open" | "archived";

export function filterProjects(projects: readonly Project[], filter: ProjectFilter): Project[] {
  if (filter === "all") return [...projects];
  return projects.filter((p) => p.status === filter);
}
```

**`api/projectsApi.ts`** (`ApiClient` interface + in-memory fake + `queryOptions`):
```ts
import { queryOptions } from "@tanstack/react-query";
import type { Project } from "../domain/project";

export interface ProjectsApiClient {
  list(signal?: AbortSignal): Promise<Project[]>;
}

export class FakeProjectsApiClient implements ProjectsApiClient {
  private items: Project[] = [
    { id: "1", name: "Design System", status: "open" },
    { id: "2", name: "Legacy Migration", status: "archived" },
  ];

  async list(): Promise<Project[]> {
    return structuredClone(this.items);
  }
}

export const projectKeys = {
  all: ["projects"] as const,
  list: () => [...projectKeys.all, "list"] as const,
};

export const projectsQueryOptions = (client: ProjectsApiClient) =>
  queryOptions({
    queryKey: projectKeys.list(),
    queryFn: ({ signal }) => client.list(signal),
    staleTime: 30_000,
  });
```

**`state/useProjectFilterStore.ts`** (client-only Zustand store):
```ts
import { create } from "zustand";
import type { ProjectFilter } from "../domain/project";

interface ProjectFilterState {
  filter: ProjectFilter;
  setFilter: (filter: ProjectFilter) => void;
}

export const useProjectFilterStore = create<ProjectFilterState>((set) => ({
  filter: "all",
  setFilter: (filter) => set({ filter }),
}));
```

**`model/useProjectsViewModel.ts`** (composes `api/` + `state/` + `domain/`):
```ts
import { useQuery } from "@tanstack/react-query";
import { filterProjects } from "../domain/project";
import { projectsQueryOptions, type ProjectsApiClient } from "../api/projectsApi";
import { useProjectFilterStore } from "../state/useProjectFilterStore";

export function useProjectsViewModel(client: ProjectsApiClient) {
  const filter = useProjectFilterStore((s) => s.filter);
  const setFilter = useProjectFilterStore((s) => s.setFilter);

  const query = useQuery(projectsQueryOptions(client));
  const projects = query.data ? filterProjects(query.data, filter) : [];

  return {
    projects,
    filter,
    isPending: query.isPending,
    isError: query.isError,
    onFilterChange: setFilter,
  };
}
```

**`ui/ProjectBoardView.tsx`** (presentational ONLY — zero query/store imports):
```tsx
import type { Project, ProjectFilter } from "../domain/project";

export interface ProjectBoardViewProps {
  projects: readonly Project[];
  filter: ProjectFilter;
  isPending: boolean;
  isError: boolean;
  onFilterChange: (next: ProjectFilter) => void;
}

export function ProjectBoardView({
  projects,
  filter,
  isPending,
  isError,
  onFilterChange,
}: ProjectBoardViewProps) {
  if (isPending) return <p role="status">Loading projects…</p>;
  if (isError) return <p role="alert">Failed to load projects.</p>;

  return (
    <section aria-label="Projects">
      <div role="group" aria-label="Filter projects">
        {(["all", "open", "archived"] as const).map((option) => (
          <button
            key={option}
            type="button"
            aria-pressed={filter === option}
            onClick={() => onFilterChange(option)}
          >
            {option}
          </button>
        ))}
      </div>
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
Output (Vitest + RTL render of ProjectBoardView with props):
PASS  src/features/projects/ui/ProjectBoardView.test.tsx
  ✓ renders filtered projects and toggles aria-pressed on filter click (18 ms)
```

### 2. Failure Mode & Fix: Copying Server State into `useState`

```tsx
// ✗ Anti-pattern: copying server state into local state
function BadUserEditor({ user }: { user?: { name: string } }) {
  const [name, setName] = useState(user?.name ?? ""); // Captured once; ignores later refetches!
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}

// ✓ Fix: keep server state in the cache; mount the form with defaultValues once data exists,
// or reset the form when the server record's updatedAt/id changes.
function GoodUserForm({ initialName, onSave }: { initialName: string; onSave: (name: string) => void }) {
  const [draft, setDraft] = useState(initialName); // Form state seeded after data is ready
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onSave(draft);
      }}
    >
      <input value={draft} onChange={(e) => setDraft(e.target.value)} />
      <button type="submit">Save</button>
    </form>
  );
}
```

### 3. Modern React 19: Deriving Counts via `select` Without Storing State

```ts
import { useQuery } from "@tanstack/react-query";
import { projectsQueryOptions, type ProjectsApiClient } from "../api/projectsApi";

export function useOpenProjectCount(client: ProjectsApiClient) {
  return useQuery({
    ...projectsQueryOptions(client),
    select: (projects) => projects.filter((p) => p.status === "open").length,
  });
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Mirroring API data in Zustand/Redux** | Treating remote snapshots as client-owned state without invalidation or staleness rules | Keep server snapshots in TanStack Query; keep only UI/session state in Zustand |
| **Calling `useQuery` inside `ui/`** | Couples presentational JSX to caching, network providers, and async lifecycles | Call `useQuery` in `model/use*ViewModel.ts` and pass plain props to `ui/` |
| **Seeding `useState(data?.name)`** | `useState` ignores initial value changes on subsequent renders when async data arrives | Render the form only when `data` is defined, or key the form by `record.id` |
| **Storing derived counts in state** | Creating a second source of truth (`openCount`) that drifts from `projects` | Derive during render or use TanStack Query's `select` option |
| **Putting UI modals/tabs in Query cache** | Overloading the server cache with synchronous local UI state | Use `useState` in `ui/` for local toggles or `state/` (Zustand/URL) for shared UI |
| **Treating loaded data as permanent** | Assuming `data` never changes on the server after initial mount | Set a realistic `staleTime` per entity type and rely on invalidation/refetching |

---

## 5. React Internals: Beneath the Abstraction

TanStack Query's `QueryObserver` bridges an external mutable cache (`QueryCache`) with React's concurrent renderer using `useSyncExternalStore`:
1. During render, `useQuery` subscribes to a specific `QueryObserver` instance keyed by `queryKey`.
2. When a background refetch or `setQueryData` mutates the cache entry, the `QueryCache` notifies subscribed observers.
3. Because `useSyncExternalStore` checks snapshot equality synchronously during render, React guarantees **tearing protection**—two components reading `["projects"]` in the same render pass never see different versions of the cache.
4. Structural sharing preserves object identity for unchanged branches, so React Compiler and `memo` bail out cleanly when a background refetch returns identical JSON.

---

## 6. Performance, Bundling & React Compiler

- **No duplicate requests:** Colocating `useProjectsViewModel` across multiple containers shares one `QueryCache` entry and deduplicates concurrent in-flight requests.
- **Selective subscriptions with `select`:** A component reading only `openCount` via `select` does not re-render when a project's description changes.
- **React Compiler 1.0:** Automatically memoizes `filterProjects(query.data, filter)` and callback props returned from `model/` hooks, eliminating manual `useMemo`/`useCallback` boilerplate.
- **Tree-shaking:** Splitting `api/`, `state/`, `model/`, and `ui/` lets Vite 8 (Rolldown) tree-shake unused `ApiClient` adapters in unit tests and Storybook.

---

## 7. Accessibility (a11y) & Usability

- **Status announcements:** Distinguish initial loading (`role="status"` or `aria-busy="true"`) from errors (`role="alert"`).
- **Toggle semantics:** Use `aria-pressed={filter === option}` on filter buttons so screen readers announce the active client state.
- **No layout thrashing:** Keep client filter transitions instant by filtering cached data synchronously rather than triggering a full-screen spinner.

---

## 8. Testing & Verification Patterns

Each layer is tested in isolation with zero unnecessary mocks:

```tsx
// ui/ProjectBoardView.test.tsx — props only, ZERO QueryClientProvider!
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ProjectBoardView } from "./ProjectBoardView";

describe("ProjectBoardView", () => {
  it("renders projects and forwards filter clicks", async () => {
    const user = userEvent.setup();
    const onFilterChange = vi.fn();

    render(
      <ProjectBoardView
        projects={[{ id: "1", name: "Design System", status: "open" }]}
        filter="all"
        isPending={false}
        isError={false}
        onFilterChange={onFilterChange}
      />,
    );

    expect(screen.getByText("Design System")).toBeInTheDocument();
    await user.click(screen.getByRole("button", { name: "open" }));
    expect(onFilterChange).toHaveBeenCalledWith("open");
  });
});
```

- **`domain/`**: Plain Vitest unit tests on `filterProjects` (no DOM, no React).
- **`model/`**: `renderHook(() => useProjectsViewModel(new FakeProjectsApiClient()), { wrapper })` with a fresh `QueryClient` per test.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `useState` fetching; Redux thunks often mirrored server state | Migrate thunks/slices storing API payloads to TanStack Query; keep only client state in stores |
| **React 18** | `useSyncExternalStore` introduced; StrictMode double-invokes effects | Upgrade to TanStack Query v4/v5 so external cache subscriptions are concurrent-safe |
| **React 19 (19.0–19.3)** | `use()`, Actions (`useActionState`), React Compiler 1.0 auto-memoization | Use `useSuspenseQuery` or `use()` with stable cache promises; remove manual `useMemo` around derived server data |

---

## 10. Security & Hardening

- **Session isolation:** Server state cached in memory belongs to the authenticated user. Always call `queryClient.clear()` on logout or account switch to prevent leaking the previous user's snapshot.
- **Runtime validation at the `api/` boundary:** Parse untrusted API responses with Zod v4 schemas inside `api/` adapters before storing them in the cache.
- **No sensitive tokens in client state:** Keep `HttpOnly` session cookies out of Zustand and `localStorage`; never persist sensitive server cache entries to `localStorage`.

---

## 11. Real-World Case Study

A SaaS project dashboard originally stored `projects`, `currentUser`, and `sidebarOpen` inside a single 900-line Redux store. Users complained that opening a second tab and renaming a project left the first tab permanently stale, while every new screen required writing `loading`, `error`, and `fetchedAt` boilerplate.

**Refactored Architecture:**
1. Moved `projects` and `currentUser` into `api/projectsApi.ts` and `api/userApi.ts` with `queryOptions` and a `30_000` ms `staleTime`.
2. Reduced `state/useLayoutStore.ts` (Zustand) to 18 lines (`sidebarOpen`, `theme`).
3. Moved `useQuery` + `useLayoutStore` composition into `model/useDashboardViewModel.ts`.
4. Left `ui/DashboardView.tsx` as a pure presentational component tested without providers.
Result: 70% less state code, automatic window-focus synchronization, and zero stale-copy bugs.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental difference between client state and server state?</summary>

Client state is owned synchronously by the browser (e.g., modal open/closed, active tab). Server state is owned by a remote backend; the browser only holds an asynchronous, potentially stale snapshot that requires caching, deduplication, background refetching, and invalidation.
</details>

<details>
<summary>2. Why shouldn't you copy TanStack Query's `data` into `useState` or Zustand?</summary>

Copying server data into `useState` or Zustand creates a second, disconnected source of truth. Your copy will not automatically update when background refetches, window-focus refreshes, or mutations invalidate the query cache.
</details>

<details>
<summary>3. Where does `useQuery` belong in a layered React architecture?</summary>

In the `model/` layer (inside a `use*ViewModel` hook). Presentational `ui/` components should only receive plain data props and event callbacks so they remain decoupled from caching libraries and trivial to test.
</details>

<details>
<summary>4. How should you initialize an editable form from server data?</summary>

Treat the draft as **form state** seeded from server state: either mount the form component only after `data` is loaded and pass `defaultValues`, or use `reset()` / a `key={record.id}` when switching records. Never use `useState(data?.name)` expecting it to stay synced.
</details>

<details>
<summary>5. Why is deriving values better than storing them alongside server state?</summary>

Storing derived values (like `openCount`) risks drift whenever the underlying list refreshes. Computing them during render or via TanStack Query's `select` option guarantees consistency and leverages memoization/structural sharing.
</details>

<details>
<summary>6. How do you decide what `staleTime` to give a query?</summary>

Base it on how stale the data can be before the user notices: `Infinity` for static reference data (countries), minutes for user profiles, 10–60 seconds for collaborative lists, and `0` (plus WebSocket/SSE) for real-time feeds.
</details>

<details>
<summary>7. What happens to Redux or Zustand once you adopt a server-state cache?</summary>

Most global state disappears. Stores shrink to purely client-owned concerns such as UI preferences, multi-step wizard drafts, and transient client notifications.
</details>

<details>
<summary>8. How does React 19's `useSyncExternalStore` integration protect TanStack Query components?</summary>

`useSyncExternalStore` ensures every component subscribed to the same query key reads a consistent snapshot during a concurrent render pass, preventing UI tearing.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify 5 state items by layer</summary>

Classify each item into `Server State (api/ + model/)`, `URL State (state/)`, `Form State (model/)`, or `Local UI State (ui/)`:
1. Current page number in a paginated table
2. List of invoices fetched from `/api/invoices`
3. Whether a row's action dropdown is open
4. Unsaved text in a "Create Invoice" modal
5. Authenticated user's role permissions

**Solution:**
1. URL State (`state/` via `nuqs` or router search params)
2. Server State (`api/` `queryOptions` + `model/` `useQuery`)
3. Local UI State (`ui/` `useState`)
4. Form State (`model/` `react-hook-form` or local form state)
5. Server State (`api/` + `model/`, derived via `select`)
</details>

<details>
<summary>Exercise 2 (Easy): Replace stored derived state with `select`</summary>

Refactor a hook that copies `todos` into `useState` to count completed items so it uses `select` instead.

**Solution:**
```ts
import { useQuery } from "@tanstack/react-query";
import { todosQueryOptions, type TodosApiClient } from "../api/todosApi";

export function useCompletedTodoCount(client: TodosApiClient) {
  return useQuery({
    ...todosQueryOptions(client),
    select: (todos) => todos.filter((t) => t.completed).length,
  });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Refactor a fat component that copies server state into `useState`</summary>

Split a component that fetches `/api/tags`, copies them into `useState`, and renders a filterable list into `domain/`, `api/`, `state/`, `model/`, and `ui/`.

**Solution:**
```tsx
// domain/tag.ts
export interface Tag { id: string; label: string; }

// api/tagsApi.ts
import { queryOptions } from "@tanstack/react-query";
import type { Tag } from "../domain/tag";
export interface TagsApiClient { list(signal?: AbortSignal): Promise<Tag[]>; }
export const tagsQuery = (client: TagsApiClient) =>
  queryOptions({ queryKey: ["tags"], queryFn: ({ signal }) => client.list(signal) });

// model/useTagsViewModel.ts
import { useState } from "react";
import { useQuery } from "@tanstack/react-query";
import { tagsQuery, type TagsApiClient } from "../api/tagsApi";

export function useTagsViewModel(client: TagsApiClient) {
  const [search, setSearch] = useState("");
  const { data = [], isPending } = useQuery(tagsQuery(client));
  const filtered = data.filter((t) => t.label.toLowerCase().includes(search.toLowerCase()));
  return { tags: filtered, search, isPending, onSearchChange: setSearch };
}

// ui/TagsListView.tsx
import type { Tag } from "../domain/tag";
export function TagsListView({
  tags, search, isPending, onSearchChange,
}: {
  tags: readonly Tag[]; search: string; isPending: boolean; onSearchChange: (v: string) => void;
}) {
  if (isPending) return <p>Loading…</p>;
  return (
    <div>
      <input aria-label="Search tags" value={search} onChange={(e) => onSearchChange(e.target.value)} />
      <ul>{tags.map((t) => <li key={t.id}>{t.label}</li>)}</ul>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix an editable profile form that ignores refetched user data</summary>

A `ProfileEditor` uses `useState(user?.email ?? "")` and shows an empty input after `user` loads. Fix it cleanly.

**Solution:**
```tsx
// Render the form only after user data is available, keyed by user.id
function ProfileForm({ initialEmail, onSave }: { initialEmail: string; onSave: (email: string) => void }) {
  const [email, setEmail] = useState(initialEmail);
  return (
    <form onSubmit={(e) => { e.preventDefault(); onSave(email); }}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
      <button type="submit">Save</button>
    </form>
  );
}

export function ProfileEditorContainer({ user, isPending, onSave }: {
  user?: { id: string; email: string }; isPending: boolean; onSave: (email: string) => void;
}) {
  if (isPending || !user) return <p>Loading profile…</p>;
  return <ProfileForm key={user.id} initialEmail={user.email} onSave={onSave} />;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Vitest unit test for `ProjectBoardView` without any QueryClient</summary>

Verify that `ProjectBoardView` renders loading, error, and data states using pure props.

**Solution:**
```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ProjectBoardView } from "./ProjectBoardView";

describe("ProjectBoardView states", () => {
  it("renders status on pending and alert on error", () => {
    const { rerender } = render(
      <ProjectBoardView projects={[]} filter="all" isPending={true} isError={false} onFilterChange={vi.fn()} />,
    );
    expect(screen.getByRole("status")).toHaveTextContent("Loading projects");

    rerender(
      <ProjectBoardView projects={[]} filter="all" isPending={false} isError={true} onFilterChange={vi.fn()} />,
    );
    expect(screen.getByRole("alert")).toHaveTextContent("Failed to load");
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Design a staleness budget table for an e-commerce checkout app</summary>

Assign `staleTime` and invalidation triggers for: product catalog, cart items, shipping countries, and live inventory count.

**Solution:**
- **Shipping countries**: `staleTime: Infinity` (static reference data; refresh only on app reload).
- **Product catalog**: `staleTime: 5 * 60_000` (5 min; occasional price/copy edits).
- **Cart items**: `staleTime: 0` + explicit `invalidateQueries` on add/remove/quantity mutations.
- **Live inventory count**: `staleTime: 0`, `refetchOnWindowFocus: true`, and `refetchInterval: 15_000` (or WebSocket push) during checkout.
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Fetching Data →](./01-fetching-data.md)
