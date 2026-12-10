# Route Data Loading: Loaders, Actions, Fetchers & TanStack Query

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`, TanStack Query v5)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Data routers eliminate fetch-on-render waterfalls by running matched `loader`s in parallel at navigation start; pair with `queryClient.ensureQueryData` in `api/`/`model/` for full caching.

---

## 1. Concept Overview

Traditional React data fetching (`render → useEffect → fetch → setState`) creates **network waterfalls**: a parent layout fetches, mounts a child, and only then does the child start fetching. Data routers (`createBrowserRouter`) invert this by running all matched route `loader`s **in parallel as soon as navigation begins**, before rendering the new screen.

```mermaid
sequenceDiagram
  participant User
  participant Router
  participant Loaders as Parallel Loaders (Root + Project)
  participant Model as model/: ProjectContainer
  participant UI as ui/: ProjectView
  User->>Router: Click /projects/42
  Router->>Loaders: Match routes & run loaders in parallel
  Note over User,Router: Previous screen stays visible (navigation.state === 'loading')
  Loaders-->>Router: Resolved data (or thrown 404 Response)
  Router->>Model: Render with useLoaderData() / query cache
  Model->>UI: Pass plain props
```

**Architecture Rule:** Loaders, actions, `useLoaderData`, `useActionData`, `useFetcher`, and `useNavigation` belong strictly in `model/` (and `api/`). Presentational `ui/` components receive plain props (`project`, `isSubmitting`, `errorMessage`, `onToggleFavorite`).

---

## 2. Key Mechanics & Architecture

### Loaders, Actions, Fetchers & Deferring

1. **Loaders (`loader`)**: Receive `{ request, params }`. Forward `request.signal` to `fetch` so abandoned navigations abort automatically. Throw a `Response` (e.g., 404) to render the route's `errorElement`.
2. **Actions (`action`)**: Handle mutations via `<Form method="post">`. Returning data exposes it via `useActionData()`; returning `redirect()` navigates. After an action succeeds, React Router **automatically revalidates** active loaders.
3. **Fetchers (`useFetcher`)**: Run loaders or actions **without navigating** (e.g., inline favorite toggle or row delete). Reading `fetcher.formData` while in flight provides instant optimistic UI.
4. **Streaming Slow Data**: Return an **unawaited promise** alongside critical awaited data and render it with `<Suspense>` + `<Await>` (v7/v8 no longer requires `defer()`).
5. **Loaders + TanStack Query**: Warm the cache with `queryClient.ensureQueryData(queryOptions)` in the loader and read via `useSuspenseQuery` in the `model/` container.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Loaders execute *before* the target route renders; actions execute on `<Form>`/`useSubmit` submission before revalidation. |
| **Batching Semantics** | All matched nested loaders dispatch concurrently via `Promise.all`; revalidation after an action batches into one transition commit. |
| **StrictMode Behavior** | Loaders run outside React's render cycle and are not double-invoked by `<StrictMode>`. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `ui/` views receiving `useLoaderData` / `useSuspenseQuery` props from `model/`. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Parallel Loader with `request.signal` & `errorElement`

```tsx
// features/projects/model/projectLoader.ts
import { isRouteErrorResponse, useLoaderData, useRouteError, type LoaderFunctionArgs } from 'react-router';
import { ProjectDetailView } from '../ui/ProjectDetailView';

export interface ProjectData {
  id: string;
  name: string;
  status: 'active' | 'archived';
}

export async function projectLoader({ params, request }: LoaderFunctionArgs): Promise<ProjectData> {
  const res = await fetch(`/api/projects/${params.projectId}`, { signal: request.signal });
  if (res.status === 404) throw new Response('Not Found', { status: 404 });
  if (!res.ok) throw new Response('Failed to load project', { status: res.status });
  return res.json() as Promise<ProjectData>;
}

export function ProjectRouteContainer() {
  const project = useLoaderData() as ProjectData;
  return <ProjectDetailView id={project.id} name={project.name} status={project.status} onEditClick={() => {}} />;
}

export function ProjectErrorBoundary() {
  const error = useRouteError();
  if (isRouteErrorResponse(error) && error.status === 404) {
    return <p role="alert">Project not found.</p>;
  }
  return <p role="alert">Could not load project.</p>;
}
```

### Example 2: Realistic — Loader + TanStack Query (`ensureQueryData`)

Keep `queryOptions` in `api/`, warm the cache in the `model/` loader, and read via `useSuspenseQuery` in the `model/` container:

```ts
// features/projects/api/projectQueries.ts
import { queryOptions } from '@tanstack/react-query';
import type { ProjectApiClient } from './projectClient';

export const projectDetailQuery = (client: ProjectApiClient, id: string) =>
  queryOptions({
    queryKey: ['projects', 'detail', id] as const,
    queryFn: ({ signal }) => client.getById(id, signal),
    staleTime: 30_000,
  });
```

```tsx
// features/projects/model/ProjectSuspenseContainer.tsx
import type { QueryClient } from '@tanstack/react-query';
import { useSuspenseQuery } from '@tanstack/react-query';
import { useParams, type LoaderFunctionArgs } from 'react-router';
import { projectDetailQuery } from '../api/projectQueries';
import type { ProjectApiClient } from '../api/projectClient';
import { ProjectDetailView } from '../ui/ProjectDetailView';

export const makeProjectLoader =
  (queryClient: QueryClient, client: ProjectApiClient) =>
  async ({ params }: LoaderFunctionArgs) => {
    await queryClient.ensureQueryData(projectDetailQuery(client, params.projectId ?? ''));
    return null;
  };

export function ProjectSuspenseContainer({ client }: { client: ProjectApiClient }) {
  const { projectId = '' } = useParams();
  const { data } = useSuspenseQuery(projectDetailQuery(client, projectId));
  return <ProjectDetailView id={data.id} name={data.name} status={data.status} onEditClick={() => {}} />;
}
```

### Example 3: Edge Case — Optimistic Non-Navigating Mutation (`useFetcher`)

```tsx
// features/projects/ui/FavoriteButtonView.tsx (UI ONLY — zero router imports)
export function FavoriteButtonView({
  isFavorite,
  onToggle,
}: {
  isFavorite: boolean;
  onToggle: () => void;
}) {
  return (
    <button type="button" aria-pressed={isFavorite} onClick={onToggle}>
      {isFavorite ? '★ Favorited' : '☆ Favorite'}
    </button>
  );
}
```

```tsx
// features/projects/model/FavoriteButtonContainer.tsx (model owns useFetcher)
import { useFetcher } from 'react-router';
import { FavoriteButtonView } from '../ui/FavoriteButtonView';

export function FavoriteButtonContainer({ projectId, initialFavorite }: { projectId: string; initialFavorite: boolean }) {
  const fetcher = useFetcher();
  const optimisticFavorite = fetcher.formData
    ? fetcher.formData.get('favorite') === 'true'
    : initialFavorite;

  return (
    <FavoriteButtonView
      isFavorite={optimisticFavorite}
      onToggle={() =>
        fetcher.submit(
          { favorite: String(!optimisticFavorite) },
          { method: 'post', action: `/projects/${projectId}/favorite` }
        )
      }
    />
  );
}
```

### Example 4: Failure Mode & Fix — Copying Loader Data into `useState`

```tsx
// ❌ BAD: Copies loader data into local state, going stale after action revalidation
function BrokenPage() {
  const initial = useLoaderData() as ProjectData;
  const [project, setProject] = useState(initial); // Never updates when loader revalidates!
  return <h1>{project.name}</h1>;
}

// ✅ GOOD: Read useLoaderData() directly; it updates automatically on revalidation
function CleanPage() {
  const project = useLoaderData() as ProjectData;
  return <h1>{project.name}</h1>;
}
```

### Example 5: Modern React 19 Pattern — Streaming Slow Data with `<Suspense>` + `<Await>`

In React Router v7/v8, return unawaited promises directly from the loader (no `defer()` wrapper needed):

```tsx
// features/dashboard/model/DashboardLoaderContainer.tsx
import { Suspense } from 'react';
import { Await, useLoaderData } from 'react-router';

export async function dashboardLoader() {
  const summary = await fetch('/api/summary').then((r) => r.json()); // Critical: awaited
  const activity = fetch('/api/activity').then((r) => r.json());      // Slow: unawaited promise
  return { summary, activity };
}

export function DashboardLoaderContainer() {
  const { summary, activity } = useLoaderData() as { summary: { total: number }; activity: Promise<string[]> };
  return (
    <div>
      <h1>Total: {summary.total}</h1>
      <Suspense fallback={<p>Loading activity...</p>}>
        <Await resolve={activity} errorElement={<p>Failed to load activity.</p>}>
          {(items) => <ul>{items.map((item) => <li key={item}>{item}</li>)}</ul>}
        </Await>
      </Suspense>
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useLoaderData` / `useFetcher` inside `ui/`** | Couples presentational components to a data router, breaking isolated unit tests. | Read router data in `model/` containers and pass plain props to `ui/`. |
| **Using loaders with `<BrowserRouter>`** | Declarative `<BrowserRouter>` ignores `loader` and `action` functions. | Use `createBrowserRouter` + `RouterProvider`. |
| **Ignoring `request.signal` in `fetch`** | Superseded navigations continue wasting bandwidth and can race. | Pass `{ signal: request.signal }` to `fetch` or `queryFn`. |
| **Awaiting slow secondary data in loaders** | Blocks the entire page transition until the slowest endpoint resolves. | Return non-critical promises unawaited and wrap `<Await>` in `<Suspense>`. |
| **Storing `useLoaderData()` in `useState`** | Creates a stale snapshot that misses automatic action revalidation. | Derive directly from `useLoaderData()`. |
| **Assuming parent loaders finish before child loaders** | Nested loaders run in parallel; child loaders cannot read parent loader results. | Fetch independent data per route or share via `queryClient.ensureQueryData`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Automatic Revalidation**: After any `action` or `fetcher.submit` completes, React Router compares active route `shouldRevalidate` predicates and re-runs matching loaders before committing the updated tree.
2. **Await + React 19 `use()` Semantics**: `<Await>` tracks the promise's settled state and suspends to the nearest `<Suspense>` boundary until resolved, or throws to its `errorElement` if rejected.

---

## 6. Performance, Bundling & React Compiler

- **Route `lazy` Splitting**: Combine code splitting with loader splitting via `lazy: async () => ({ Component, loader })` so a route's JS and data-fetching logic load on demand.
- **Cache Warming**: `queryClient.ensureQueryData` resolves synchronously from cache on repeat visits, making Back/Forward navigation instantaneous.

---

## 7. Accessibility (a11y) & Usability

- **Action Validation Errors**: Render returned `useActionData()` errors with `role="alert"` and wire `aria-invalid={Boolean(error)}` + `aria-describedby` on the invalid input.
- **Optimistic Toggle Semantics**: Use `aria-pressed={isFavorite}` on `FavoriteButtonView` so screen readers announce the immediate optimistic toggle state.

---

## 8. Testing & Verification Patterns

Test `loader` functions directly as plain async functions, and test route integration with `createMemoryRouter`:

```tsx
// features/projects/model/projectLoader.test.tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createMemoryRouter, RouterProvider } from 'react-router';

describe('Data router loader + errorElement', () => {
  it('renders errorElement when loader throws 404 Response', async () => {
    const router = createMemoryRouter(
      [
        {
          path: 'projects/:id',
          loader: async () => {
            throw new Response('Not Found', { status: 404 });
          },
          element: <p>Loaded</p>,
          errorElement: <p role="alert">Project not found.</p>,
        },
      ],
      { initialEntries: ['/projects/missing'] }
    );
    render(<RouterProvider router={router} />);
    expect(await screen.findByRole('alert')).toHaveTextContent('Project not found.');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | No built-in loaders/actions; `useEffect` fetch-on-render | Migrate to `createBrowserRouter` + `loader`s to eliminate waterfalls. |
| **React 18 + RR v6.4+** | `defer()` required for streaming promises | Replace `defer({ ... })` with plain object `{ summary, activity }` in v7+. |
| **React 19.3 + RR v7/v8** | Direct promise returns from loaders, TanStack Query v5 `ensureQueryData` | Pair `queryOptions` (`api/`) with `loader` cache warming (`model/`). |

---

## 10. Security & Hardening

- **Loaders Run in the Browser**: In Library Mode SPAs, `loader` and `action` functions execute in the client browser—never embed API secrets or private keys in them.
- **Validate Action Payloads**: Treat `request.formData()` as untrusted user input; validate with a `domain/` Zod schema before calling mutations.

---

## 11. Real-World Case Study

A CRM dashboard suffered a 3-second waterfall on `/accounts/42`: `RootLayout` fetched user permissions, then `AccountLayout` mounted and fetched account metadata, then `DealsTab` mounted and fetched deals. Moving all three queries into route `loader`s backed by `queryClient.ensureQueryData` parallelized all three requests at link-click time, cutting Time-to-Interactive by 1.8 seconds while preserving TanStack Query caching.

---

## 12. Interview Q&A

<details><summary>1. How do React Router loaders eliminate fetch-on-render waterfalls?</summary>

React Router matches the entire route tree as soon as navigation starts and runs all matched loaders concurrently before rendering the new components, instead of waiting for parent components to mount and trigger `useEffect`.

</details>

<details><summary>2. Why should you forward `request.signal` to `fetch` inside a loader?</summary>

If the user clicks a different link before the current loader finishes, React Router aborts `request.signal`, allowing `fetch` to cancel the obsolete in-flight network request.

</details>

<details><summary>3. What is the difference between an `action` and `useFetcher`?</summary>

A route `<Form>` + `action` represents a navigation-level mutation (often ending in `redirect()`). `useFetcher` executes a loader or action in the background *without* changing the URL, ideal for inline toggles or row edits.

</details>

<details><summary>4. How does automatic revalidation work after an action?</summary>

Once an `action` (or `fetcher.submit`) resolves, React Router automatically re-runs the loaders for all currently active routes so lists and counts stay fresh without manual refetching.

</details>

<details><summary>5. Why combine React Router loaders with TanStack Query's `ensureQueryData`?</summary>

Loaders provide optimal *timing* (prefetching at navigation start), while TanStack Query provides *caching, background refetching, deduplication, and optimistic mutations*. Together they eliminate waterfalls without losing client cache features.

</details>

<details><summary>6. How do you defer slow data in React Router v7/v8 without blocking navigation?</summary>

Await critical data, return slow promises *unawaited* in the loader's return object, and render them inside `<Suspense>` + `<Await resolve={promise}>`. (`defer()` is no longer needed in v7+.)

</details>

<details><summary>7. Why should you never copy `useLoaderData()` into `useState()`?</summary>

`useState(initialData)` ignores subsequent updates to `initialData`. When an action triggers loader revalidation, `useLoaderData()` updates automatically, whereas `useState` stays frozen on stale data.

</details>

<details><summary>8. Where do `useLoaderData` and `useFetcher` belong in our layered architecture?</summary>

They belong in `model/` containers or view-model hooks. Presentational `ui/` components must remain router-agnostic and receive plain data and event callbacks via props.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Abortable Loader Fetch</summary>

Write a `usersLoader` that forwards `request.signal` and throws a 500 `Response` on non-OK status.

```ts
import type { LoaderFunctionArgs } from 'react-router';

export async function usersLoader({ request }: LoaderFunctionArgs) {
  const res = await fetch('/api/users', { signal: request.signal });
  if (!res.ok) throw new Response('Failed to fetch users', { status: res.status });
  return res.json();
}
```

</details>

<details><summary>Exercise 2 (Easy): Lazy Route Splitting</summary>

Configure a `/reports` route using `lazy` so `ReportsContainer` and `reportsLoader` split into their own chunk.

```ts
const reportsRoute = {
  path: 'reports',
  lazy: async () => {
    const { ReportsContainer, reportsLoader } = await import('./features/reports/model/ReportsContainer');
    return { Component: ReportsContainer, loader: reportsLoader };
  },
};
```

</details>

<details><summary>Exercise 3 (Medium): Validated Action with Zod v4</summary>

Parse `formData` in a `newProjectAction` using a `domain/` Zod schema and return field errors on failure.

```ts
import { redirect, type ActionFunctionArgs } from 'react-router';
import { z } from 'zod';

const createSchema = z.object({ name: z.string().trim().min(2, 'Name too short') });

export async function newProjectAction({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const parsed = createSchema.safeParse({ name: formData.get('name') });
  if (!parsed.success) {
    return { error: parsed.error.issues[0]?.message ?? 'Invalid input' };
  }
  return redirect('/projects');
}
```

</details>

<details><summary>Exercise 4 (Medium): Optimistic Delete Row with `useFetcher`</summary>

Hide a deleted row optimistically in `model/` while `fetcher.state !== 'idle'` and `fetcher.formData?.get('intent') === 'delete'`.

```tsx
import { useFetcher } from 'react-router';

export function ProjectRowContainer({ id, name }: { id: string; name: string }) {
  const fetcher = useFetcher();
  const isDeleting = fetcher.formData?.get('intent') === 'delete';
  if (isDeleting) return null;

  return (
    <li>
      <span>{name}</span>
      <button type="button" onClick={() => fetcher.submit({ intent: 'delete' }, { method: 'post', action: `/projects/${id}` })}>
        Delete
      </button>
    </li>
  );
}
```

</details>

<details><summary>Exercise 5 (Hard): Loader + TanStack Query Cache Warming</summary>

Write a `projectsListLoader(queryClient, client)` that warms `['projects', 'list']` via `ensureQueryData` and cancels via `signal` if supported.

```ts
import { queryOptions, type QueryClient } from '@tanstack/react-query';

export const projectsListQuery = (fetchList: (signal?: AbortSignal) => Promise<unknown[]>) =>
  queryOptions({
    queryKey: ['projects', 'list'] as const,
    queryFn: ({ signal }) => fetchList(signal),
  });

export const makeProjectsListLoader = (queryClient: QueryClient, fetchList: (signal?: AbortSignal) => Promise<unknown[]>) =>
  async () => {
    await queryClient.ensureQueryData(projectsListQuery(fetchList));
    return null;
  };
```

</details>

<details><summary>Exercise 6 (Hard): Test Optimistic `useFetcher` UI</summary>

Write a Vitest test with `createMemoryRouter` verifying `FavoriteButtonContainer` immediately flips `aria-pressed` when clicked before the action resolves.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createMemoryRouter, RouterProvider } from 'react-router';
import { FavoriteButtonContainer } from './FavoriteButtonContainer';

describe('FavoriteButtonContainer optimistic UI', () => {
  it('updates aria-pressed optimistically while action is pending', async () => {
    const user = userEvent.setup();
    let resolveAction!: () => void;
    const router = createMemoryRouter([
      { path: '/', element: <FavoriteButtonContainer projectId="1" initialFavorite={false} /> },
      {
        path: '/projects/1/favorite',
        action: () => new Promise<null>((res) => { resolveAction = () => res(null); }),
      },
    ]);
    render(<RouterProvider router={router} />);
    const btn = screen.getByRole('button');
    await user.click(btn);
    expect(btn).toHaveAttribute('aria-pressed', 'true');
    resolveAction();
  });
});
```

</details>

---

**Navigation:** [← Previous: 04 — Route Protection](./04-route-protection.md) | [Module Index](./README.md) | [Next: 06 — Search, Filter, and URL State →](./06-search-filter-and-url-state.md)
