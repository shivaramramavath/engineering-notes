# React Router — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, `react-router` v8.5, TanStack Query v5.108, Vite 8.4
- **Bundle / compiler notes**: Unified `react-router` package (no `react-router-dom` split needed in v7/v8+); supports both Library Mode and Framework Mode.

> React Router v8 architecture, Library Mode vs Framework Mode, parallel route loaders eliminating fetch waterfalls, TanStack Query `ensureQueryData` integration, error boundaries, and keeping router hooks out of `ui/`.

---

## Question 1: What is the architectural difference between React Router in "Library Mode" versus "Framework Mode"?

### Unified `react-router` Package
Since v7 (and continuing in v8.5), `react-router` unifies client-side routing and full-stack Remix capabilities into one package:

| Feature | Library Mode | Framework Mode |
| :--- | :--- | :--- |
| **Setup** | Standard Vite SPA (`createBrowserRouter` + `<RouterProvider />`) | React Router Vite plugin + `routes.ts` |
| **Rendering** | Client-side SPA | SSR, streaming, prerendering, or SPA mode |
| **Loaders / Actions** | Run in the browser before route render | Server `loader` (Node/Edge) + optional `clientLoader` |
| **Type Safety** | Manual / route params | Generated `+types/*` route module types |

---

## Question 2: How do Route Loaders and Actions eliminate "Fetch-on-Render" waterfalls?

### The Fetch-on-Render Waterfall (Anti-pattern)
In naive SPAs using `useEffect`:
1. `App` renders → fetches user (200ms).
2. `Dashboard` mounts → fetches projects (300ms).
3. `ProjectCard` mounts → fetches team (150ms).
**Total sequential blocking time: 650ms.**

### Render-as-You-Fetch with Parallel Route Loaders
React Router matches all nested route segments **in parallel** when navigation begins, executing every matched route's `loader` concurrently before rendering:

```ts
// app/routes/projectRoute.ts (routing/model layer)
import type { LoaderFunctionArgs } from 'react-router';

export async function projectLoader({ params }: LoaderFunctionArgs) {
  const projectId = params.id;
  if (!projectId) throw new Response('Missing project ID', { status: 400 });

  const [project, team] = await Promise.all([
    projectApi.getProject(projectId),
    projectApi.getTeam(projectId),
  ]);
  return { project, team };
}
```

---

## Question 3: How do you combine React Router Loaders with TanStack Query v5 (`ensureQueryData`)?

### Avoiding Cache Duplication
If you use React Router loaders *and* TanStack Query, `loader` should warm the QueryClient cache via `queryClient.ensureQueryData`, while `model/` reads live reactive data via `useSuspenseQuery`:

```ts
// api/projectQueries.ts (api/ layer)
import { queryOptions } from '@tanstack/react-query';
import type { ProjectApi } from './projectApi';

export const projectKeys = {
  detail: (id: string) => ['projects', id] as const,
};

export const projectDetailOptions = (api: ProjectApi, id: string) =>
  queryOptions({
    queryKey: projectKeys.detail(id),
    queryFn: ({ signal }) => api.getProject(id, { signal }),
    staleTime: 30_000,
  });
```

```ts
// model/projectRouteLoader.ts (model/ / app/ layer)
import type { QueryClient } from '@tanstack/react-query';
import type { ProjectApi } from '../api/projectApi';
import { projectDetailOptions } from '../api/projectQueries';

export const createProjectLoader =
  (queryClient: QueryClient, api: ProjectApi) =>
  async ({ params }: { params: { id?: string } }) => {
    const id = params.id ?? '';
    return queryClient.ensureQueryData(projectDetailOptions(api, id));
  };
```

**Why this works**:
- Navigation starts fetching immediately (zero waterfall).
- Subsequent visits within `staleTime` return instantly from TanStack Query's cache without re-fetching.
- Mutations still invalidate `projectKeys.detail(id)` cleanly.

---

## Question 4: How do nested Route Error Boundaries handle 404s vs unexpected runtime crashes?

### Scoped Recovery with `ErrorBoundary` & `isRouteErrorResponse`
```tsx
// model/ProjectErrorBoundary.tsx (route-level error container)
import { isRouteErrorResponse, useRouteError } from 'react-router';
import { ErrorStateView } from '../ui/ErrorStateView';

export function ProjectErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <ErrorStateView
        title={`${error.status} ${error.statusText}`}
        message={typeof error.data === 'string' ? error.data : 'Resource not found.'}
      />
    );
  }

  return (
    <ErrorStateView
      title="Unexpected Error"
      message={error instanceof Error ? error.message : 'Something went wrong.'}
    />
  );
}
```

Because errors bubble only to the nearest parent route `ErrorBoundary`, a crash in a sidebar widget does not wipe out the main navigation shell.

---

## Question 5: Why must `useNavigate`, `useParams`, and `useSearchParams` stay out of `ui/` components?

### Layer Boundary Rule
Importing `useNavigate` or `useParams` inside a `ui/` component couples a visual component to the router runtime:
- Unit tests in Vitest then require `<MemoryRouter>` wrappers even to test a button or header.
- Reusing the `ui/` component in Storybook, a modal, or a different router (e.g., TanStack Router) breaks.

**Clean Pattern**:
- `model/` container/view-model reads `useParams()` / `useNavigate()` and passes `href` strings or `onNavigate()` callbacks to `ui/`.
- `ui/` renders `<a href={...}>` or `<button onClick={onSelect}>` with zero router imports.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: What is the difference between `redirect()` in a loader vs `useNavigate()` in an effect?</summary>

`redirect()` aborts the loader *before* rendering the protected component, preventing any flash of unauthorized UI or wasted child queries. `useNavigate()` in `useEffect` renders the component first and redirects after commit.

</details>

<details>
<summary>Trap 2: Does `useLoaderData()` re-run when URL search params (`?sort=asc`) change?</summary>

Yes, by default React Router revalidates active loaders when search params change. Use `shouldRevalidate` on the route if a client-only search param shouldn't trigger a full loader refetch.

</details>

---

**Navigation:** [← Previous: TypeScript with React](./05-typescript-react.md) | [Module Index](./README.md) | [Next: TanStack Query →](./07-tanstack-query.md)
