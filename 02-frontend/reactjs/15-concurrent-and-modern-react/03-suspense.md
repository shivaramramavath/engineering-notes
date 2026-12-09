# Suspense

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 18+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<Suspense>` and `use()` are core React primitives. With `React.lazy`, Vite 8 splits each lazy module into a separate chunk loaded on demand.

---

## 1. Concept Overview

`<Suspense>` lets a component say **"I'm not ready yet"** while waiting for code or data, and lets a parent declare **what fallback UI to show in the meantime**. Loading states become declarative: instead of threading `if (isLoading)` booleans through every component, you wrap a meaningful region in `<Suspense fallback={...}>`:

```text
<ErrorBoundary fallback={<LoadError />}>       ◄── catches rejected promises / render errors
  <Suspense fallback={<PanelSkeleton />}>      ◄── shows skeleton while child suspends
    <ProjectPanel />                           ◄── reads lazy chunk or useSuspenseQuery / use()
  </Suspense>
</ErrorBoundary>
```

In our layered architecture:
- **`api/`** defines `ApiClient` interfaces and TanStack Query v5 `queryOptions` (using `useSuspenseQuery`, since `suspense: true` on `useQuery` was removed in v5).
- **`model/`** calls `useSuspenseQuery` or `use(stablePromise)` and pairs updates with `useTransition` or `useDeferredValue` so existing UI stays visible instead of flashing skeletons.
- **`ui/`** renders `<Suspense>` boundaries and lightweight, accessible skeleton fallbacks—with zero data-fetching imports.

---

## 2. Key Mechanics & Architecture

A component suspends **only** when reading from a Suspense-compatible source:
1. **`React.lazy(() => import("./HeavyView"))`**: Code-split chunks.
2. **`use(promise)` (React 19+)**: Reads a cached/stable promise during render (can be called conditionally).
3. **Suspense-enabled data libraries**: TanStack Query v5 `useSuspenseQuery` (guaranteed `data: T`), or framework loaders.

> **Important:** `useEffect` + `fetch` + `useState` does **not** trigger `<Suspense>`.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Suspension unwinds the current render slice and renders the nearest ancestor `<Suspense>` `fallback`. |
| **Batching Semantics** | Transition updates (`startTransition`) keep **already-revealed** Suspense boundaries visible until new data resolves. |
| **StrictMode Behavior** | Double-renders in dev; promises passed to `use()` must be cached/stable outside the component render body. |
| **React Compiler Impact** | React Compiler 1.0 preserves component memoization across Suspense boundaries; `use()` calls are tracked cleanly. |

---

## 3. Real-World Code Examples

### Example 1: Basic `React.lazy` + `<Suspense>`

```tsx
// src/features/reports/ui/ReportsShell.tsx
import { lazy, Suspense } from "react";

const ReportsChart = lazy(() => import("./ReportsChart"));

export function ReportsShell() {
  return (
    <Suspense fallback={<div role="status" aria-busy="true">Loading chart…</div>}>
      <ReportsChart />
    </Suspense>
  );
}
```

### Example 2: Layered `api/` + `model/` + `ui/` with `useSuspenseQuery` (TanStack Query v5)

```ts
// src/features/projects/api/projectsApi.ts
import { queryOptions } from "@tanstack/react-query";

export interface ProjectSummary {
  readonly id: string;
  readonly name: string;
}

export interface ProjectsApi {
  listProjects(): Promise<readonly ProjectSummary[]>;
}

export const fakeProjectsApi: ProjectsApi = {
  async listProjects() {
    return [{ id: "p1", name: "React 19 Migration" }];
  },
};

export const projectsQueryOptions = (api: ProjectsApi) =>
  queryOptions({
    queryKey: ["projects"],
    queryFn: () => api.listProjects(),
  });
```

```ts
// src/features/projects/model/useProjectsViewModel.ts
import { useSuspenseQuery } from "@tanstack/react-query";
import { projectsQueryOptions, type ProjectsApi } from "../api/projectsApi";

export function useProjectsViewModel(api: ProjectsApi) {
  // v5 guarantees `data` is defined (no `undefined` check needed)
  const { data } = useSuspenseQuery(projectsQueryOptions(api));
  return { projects: data };
}
```

```tsx
// src/features/projects/ui/ProjectsListView.tsx (UI ONLY)
export interface ProjectsListViewProps {
  projects: readonly { id: string; name: string }[];
}

export function ProjectsListView({ projects }: ProjectsListViewProps) {
  return (
    <ul>
      {projects.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

### Example 3: React 19 `use(promise)` with a Cached Promise

`use(promise)` can be called inside `if` blocks, unlike hooks. The promise **must** be created outside the suspending component (e.g., passed from a parent, route loader, or cache).

```tsx
import { Suspense, use } from "react";

function Comments({ commentsPromise }: { commentsPromise: Promise<string[]> }) {
  const comments = use(commentsPromise);
  return <ul>{comments.map((c, i) => <li key={i}>{c}</li>)}</ul>;
}

export function PostThread({ commentsPromise }: { commentsPromise: Promise<string[]> }) {
  return (
    <Suspense fallback={<p>Loading comments…</p>}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

### Example 4: Failure Mode & Fix — Infinite Suspend Loop with `use()`

```tsx
// BAD: Creates a brand-new promise on every render -> infinite suspend loop!
function BadUser({ id }: { id: string }) {
  const user = use(fetch(`/api/users/${id}`).then((r) => r.json()));
  return <p>{user.name}</p>;
}

// GOOD: Promise created once in parent/loader/query cache and passed down
function GoodUser({ userPromise }: { userPromise: Promise<{ name: string }> }) {
  const user = use(userPromise);
  return <p>{user.name}</p>;
}
```

### Example 5: Avoiding Waterfalls & Resetting with `key`

Start fetches in parallel at the route loader or parent level, and change `key={userId}` on `<Suspense>` only when switching to a genuinely new entity that *should* show a fresh skeleton.

```tsx
<Suspense key={userId} fallback={<ProfileSkeleton />}>
  <ProfilePanel userId={userId} />
</Suspense>
```

```text
Output (Vitest Suspense boundary render):
1st render: fallback="Loading comments…"
Promise resolves -> 2nd render: <li>Great post!</li>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Creating `fetch(...)` inside the component calling `use()` | Produces a new promise every render, causing an infinite suspend loop | Cache promises in `api/` (TanStack Query, route loader, or `Map`) |
| Expecting `useEffect` + `fetch` to trigger `<Suspense>` | Effects run post-commit; Suspense only tracks `lazy`, `use()`, or Suspense queries | Use `useSuspenseQuery` or `use(cachedPromise)` in `model/` |
| Putting `<ErrorBoundary>` *inside* `<Suspense>` | A rejected promise bubbles out of Suspense; inner boundary won't catch or leaves skeleton stuck | Always wrap `<ErrorBoundary>` **outside** `<Suspense>` |
| Using `suspense: true` in TanStack Query v5 `useQuery` | Removed in v5 | Use `useSuspenseQuery` in `model/` |
| Sequential `useSuspenseQuery` calls in parent then child | Creates a network waterfall (child doesn't mount until parent resolves) | Prefetch in route loaders or use `useSuspenseQueries` in parallel |
| Placing `<Suspense>` *inside* the component that suspends | A component cannot catch its own suspension | Place `<Suspense>` in the parent or layout shell |

---

## 5. React Internals: Beneath the Abstraction

1. **Throw / Wakeup Mechanism**: When `use(promise)` or `useSuspenseQuery` encounters a pending promise, React marks the current Fiber as suspended, unwinds to the nearest `<Suspense>` boundary Fiber, renders its `fallback` tree, and attaches a `.then()` listener to the promise.
2. **Pre-warming Siblings**: In React 19, when a child suspends, React may yield or defer sibling work depending on whether it's in a transition or initial mount—so never rely on sibling components to parallelize waterfalls; always prefetch at the loader/`model/` level.
3. **Selective Hydration (SSR)**: On the server, `<Suspense>` emits placeholder HTML (`<!--$?-->`) and streams out-of-order `<template>` chunks + inline scripts as each boundary resolves.

---

## 6. Performance, Bundling & React Compiler

- **Code Splitting**: Pair `React.lazy` with `<Suspense>` at route and heavy-widget boundaries (charts, rich-text editors, PDF viewers) to shrink the initial JS bundle.
- **Preventing Skeleton Flashes**: Wrap state updates that re-suspend an existing boundary in `startTransition` or `useDeferredValue` so the user sees the current content dimmed rather than a jarring skeleton flash.
- **Cheap Fallbacks**: Keep fallback skeletons lightweight (plain CSS/HTML) so rendering the fallback itself never stalls the main thread.

---

## 7. Accessibility (a11y) & Usability

- **Match Layout Dimensions**: Size skeletons to match the final content to prevent Cumulative Layout Shift (CLS).
- **Announce Loading Politely**: Mark fallback containers with `role="status"` and `aria-busy="true"`, and avoid stealing focus when the real content swaps in.
- **Minimum Flash Avoidance**: Use transitions for updates so fast responses (<200 ms) don't flash a skeleton for 1 frame.

---

## 8. Testing & Verification Patterns

### 1. Testing `<Suspense>` with `use()` (Vitest + RTL)
```tsx
import { render, screen } from "@testing-library/react";
import { Suspense } from "react";
import { describe, expect, it } from "vitest";

function AsyncGreeting({ promise }: { promise: Promise<string> }) {
  const { use } = require("react");
  return <p>{use(promise)}</p>;
}

describe("Suspense with use()", () => {
  it("renders fallback then resolved content", async () => {
    let resolve!: (v: string) => void;
    const promise = new Promise<string>((r) => { resolve = r; });

    render(
      <Suspense fallback={<p>Loading…</p>}>
        <AsyncGreeting promise={promise} />
      </Suspense>
    );

    expect(screen.getByText("Loading…")).toBeInTheDocument();
    resolve("Hello React 19");
    expect(await screen.findByText("Hello React 19")).toBeInTheDocument();
  });
});
```

### 2. Testing `ui/` Presentational Component (Zero Suspense/Query Needed)
```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { ProjectsListView } from "./ProjectsListView";

describe("ProjectsListView", () => {
  it("renders project names from props", () => {
    render(<ProjectsListView projects={[{ id: "1", name: "Alpha" }]} />);
    expect(screen.getByText("Alpha")).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | `<Suspense>` supported `React.lazy` only on the client; no SSR streaming. | Upgrade to React 18+ for data Suspense and streaming SSR. |
| **React 18** | Added streaming SSR Suspense, selective hydration, and transition integration. | Wrap route chunks and data boundaries in `<Suspense>`. |
| **React 19 (19.0–19.3)** | Added stable `use(promise \| context)`, better streaming preloading, and `<ViewTransition>` integration for Suspense reveals (19.3). | Replace ad-hoc `throw promise` wrappers with `use()` or TanStack Query v5 `useSuspenseQuery`. |

---

## 10. Security & Hardening

- **Validate Resolved Payloads in `api/`**: Even when using `useSuspenseQuery` or `use()`, parse API responses with Zod in `api/`/`domain/` before rendering so malformed server payloads fail cleanly into the outer `<ErrorBoundary>`.
- **Do Not Leak Sensitive Fallback Details**: Keep `<Suspense>` fallback skeletons generic; never embed user PII or internal IDs in loading placeholders.

---

## 11. Real-World Case Study

**Scenario:** A project workspace page loads user permissions, project metadata, and a heavy Gantt chart.
- **Problem:** A single top-level `<Suspense>` blocked the entire page for 1.8 s until the Gantt chart and its lazy bundle finished loading.
- **Layered Solution:**
  1. `api/workspaceQueries.ts` defines `queryOptions` for permissions, metadata, and tasks, prefetched in parallel by the route loader.
  2. `model/useWorkspaceViewModel.ts` reads `useSuspenseQuery` and wraps filter changes in `useTransition`.
  3. `ui/WorkspaceLayout.tsx` places independent `<Suspense>` boundaries around the header and Gantt chart, each wrapped by an outer `<ErrorBoundary>`.

---

## 12. Interview Q&A

<details>
<summary>1. Why doesn't `useEffect` + `fetch` trigger `<Suspense>`?</summary>

`useEffect` runs **after** the component has already committed to the DOM. `<Suspense>` only intercepts render-time suspensions from `React.lazy`, `use(promise)`, or Suspense-enabled libraries like `useSuspenseQuery`.

</details>

<details>
<summary>2. Why must a promise passed to `use(promise)` be cached or created outside the component?</summary>

If you create the promise inside the component that calls `use()`, every retry render creates a brand-new pending promise, causing an infinite suspend loop.

</details>

<details>
<summary>3. In what order should `<ErrorBoundary>` and `<Suspense>` be nested?</summary>

`<ErrorBoundary>` **outside**, `<Suspense>` **inside**. If a suspended promise rejects, it throws during render; the outer `<ErrorBoundary>` catches it and replaces the skeleton with an error fallback.

</details>

<details>
<summary>4. How do you prevent `<Suspense>` from flashing a skeleton when paginating or filtering?</summary>

Wrap the state update in `startTransition` or derive the query key from `useDeferredValue`. React keeps the already-revealed UI visible while the new data loads in the background.

</details>

<details>
<summary>5. What is a Suspense waterfall and how do you fix it?</summary>

When Component A suspends, React stops rendering its children—so Component B's fetch doesn't start until A finishes. Fix it by prefetching in route loaders, hoisting fetches to a parallel `useSuspenseQueries` call, or combining endpoints.

</details>

<details>
<summary>6. How can you force an existing `<Suspense>` boundary to show its fallback again when switching records?</summary>

Pass a unique `key` (e.g., `<Suspense key={projectId} fallback={...}>`) so React treats it as a new boundary mount rather than an update to an already-revealed one.

</details>

<details>
<summary>7. Can `use()` be called conditionally inside an `if` statement?</summary>

Yes. Unlike traditional hooks (`useState`, `useEffect`), `use(promise)` and `use(Context)` can be called inside conditionals, loops, and after early returns.

</details>

<details>
<summary>8. What changed for Suspense in TanStack Query v5?</summary>

The `suspense: true` option on `useQuery` was removed. Use `useSuspenseQuery` instead, which guarantees `data` is non-nullable (`T`, never `undefined`).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Wrap a Lazy Component with `<Suspense>`</summary>

Lazy-load `MarkdownPreview` and provide an accessible fallback.

```tsx
import { lazy, Suspense } from "react";

const MarkdownPreview = lazy(() => import("./MarkdownPreview"));

export function PreviewPane() {
  return (
    <Suspense fallback={<p role="status" aria-busy="true">Loading preview…</p>}>
      <MarkdownPreview />
    </Suspense>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Nest `<ErrorBoundary>` and `<Suspense>` Correctly</summary>

Combine `ErrorBoundary` and `Suspense` so rejected data shows an alert instead of a stuck skeleton.

```tsx
import { Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";

export function SafePanel({ children }: { children: React.ReactNode }) {
  return (
    <ErrorBoundary fallback={<p role="alert">Failed to load panel.</p>}>
      <Suspense fallback={<p role="status">Loading panel…</p>}>
        {children}
      </Suspense>
    </ErrorBoundary>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Conditional `use(Context)` and `use(Promise)`</summary>

Read an optional `detailsPromise` only when `showDetails` is `true`.

```tsx
import { use } from "react";

export function DetailDrawer({
  showDetails,
  detailsPromise,
}: {
  showDetails: boolean;
  detailsPromise: Promise<string>;
}) {
  if (!showDetails) return null;
  const details = use(detailsPromise);
  return <aside>{details}</aside>;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Prevent Skeleton Flash on Page Change</summary>

Use `useTransition` in a pagination view-model so switching pages keeps the current table visible until the next page resolves.

```ts
import { useState, useTransition } from "react";

export function usePaginatedViewModel() {
  const [page, setPage] = useState(1);
  const [isPending, startTransition] = useTransition();

  function goToPage(next: number) {
    startTransition(() => setPage(next));
  }

  return { page, isPending, goToPage };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Eliminate a Parent-Child Suspense Waterfall</summary>

Refactor sequential `useSuspenseQuery` calls into parallel `useSuspenseQueries` in `model/`.

```ts
import { useSuspenseQueries } from "@tanstack/react-query";

export function useDashboardData(userId: string, fetchUser: (id: string) => Promise<unknown>, fetchStats: (id: string) => Promise<unknown>) {
  const [userResult, statsResult] = useSuspenseQueries({
    queries: [
      { queryKey: ["user", userId], queryFn: () => fetchUser(userId) },
      { queryKey: ["stats", userId], queryFn: () => fetchStats(userId) },
    ],
  });
  return { user: userResult.data, stats: statsResult.data };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test a Suspending Component with Vitest</summary>

Verify that `<Suspense>` displays its fallback first and swaps to the resolved text once the promise settles.

```tsx
import { render, screen } from "@testing-library/react";
import { Suspense, use } from "react";
import { describe, expect, it } from "vitest";

function Reader({ p }: { p: Promise<string> }) {
  return <span>{use(p)}</span>;
}

describe("Reader", () => {
  it("shows fallback then resolved value", async () => {
    let resolve!: (v: string) => void;
    const p = new Promise<string>((r) => { resolve = r; });
    render(
      <Suspense fallback={<span>Waiting</span>}>
        <Reader p={p} />
      </Suspense>
    );
    expect(screen.getByText("Waiting")).toBeInTheDocument();
    resolve("Ready");
    expect(await screen.findByText("Ready")).toBeInTheDocument();
  });
});
```

</details>

---

**Navigation:** [← Previous: 02 — useDeferredValue](./02-useDeferredValue.md) | [Module Index](./README.md) | [Next: 04 — Error Boundaries →](./04-error-boundaries.md)
