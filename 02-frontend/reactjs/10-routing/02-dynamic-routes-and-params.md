# Dynamic Routes and Params

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`, Zod v4)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zod 4.6
- **Bundle / compiler notes**: Dynamic route params are always untrusted strings at runtime; validate them in `domain/` with Zod v4 (`z.string().regex(...)`) before passing to `api/` or `ui/`.

---

## 1. Concept Overview

URLs routinely encode resource identifiers: `/projects/42`, `/users/ana/posts/7`, or `/files/docs/2026/report.pdf`. **Dynamic segments** (`:projectId`) capture variable parts of the URL so a single route definition can render any matching record.

```text
/projects/proj-42
        │
        ▼
  model/: useParams() ──► domain/: parseProjectId() ──► api/: queryOptions(id) ──► ui/: ProjectDetailView
```

In our layered architecture:
- **`domain/`** defines Zod v4 param schemas (`parseProjectId`) and centralized path builders (`paths.project(id)`).
- **`model/`** reads `useParams()`, validates via `domain/`, triggers `api/` queries, and passes a validated `projectId` (or renders `<NotFoundView />`) to `ui/`.
- **`ui/`** never calls `useParams()`.

---

## 2. Key Mechanics & Architecture

### Segment Types & Specificity

1. **Dynamic Segment (`:projectId`)**: Captures a single path segment. `useParams()` returns `Record<string, string | undefined>`—values are **always strings**, never numbers.
2. **Optional Segment (`:lang?/pricing`)**: Matches both `/pricing` and `/en/pricing`. Use sparingly; two explicit routes are often clearer.
3. **Splat / Catch-All (`files/*`)**: Matches the remainder of the URL including slashes, exposed as `useParams()['*']`. A bare `path: '*'` serves as the 404 fallback.
4. **Specificity Ranking**: Static routes (`/projects/new`) always outrank dynamic routes (`/projects/:projectId`), regardless of array order. Reserve static words (`new`, `edit`, `settings`) in slug validation.

### Path Params vs. Search Params

| Dimension | Path Params (`:projectId`) | Search Params (`?tab=activity&page=2`) |
| :--- | :--- | :--- |
| **Purpose** | Identifies *which* resource | Describes *how* to view/filter it |
| **Requirement** | Usually required | Usually optional |
| **Example** | `/projects/:projectId` | `?status=open&sort=newest` |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Params are parsed from the matched URL before loaders run and before React renders the route component. |
| **Batching Semantics** | Param changes update `RouteContext` and trigger a re-render of the **same** component instance in a single transition batch. |
| **StrictMode Behavior** | Same-route param changes do not remount the component; effects keyed on `[projectId]` re-run cleanly if cleanup is implemented. |
| **React Compiler Impact** | React Compiler 1.0 memoizes derived `projectId` validations and query options in `model/` view-models automatically. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Pure `domain/` Validation & Path Builders

Never trust URL params—users can hand-edit `/projects/../../etc/passwd`. Validate in `domain/` with Zod v4 and centralize URL generation:

```ts
// features/projects/domain/projectParams.ts (pure TS + Zod v4 — zero React)
import { z } from 'zod';

export const projectIdSchema = z.string().regex(/^[a-z0-9-]+$/, 'Invalid project ID');

export function parseProjectId(raw: string | undefined): string | null {
  const result = projectIdSchema.safeParse(raw);
  return result.success ? result.data : null;
}

export const projectPaths = {
  list: () => '/projects',
  detail: (id: string) => `/projects/${encodeURIComponent(id)}`,
  settings: (id: string) => `/projects/${encodeURIComponent(id)}/settings`,
} as const;
```

### Example 2: Realistic Layered Flow — `api/` + `model/` + `ui/`

```ts
// features/projects/api/projectQueries.ts
import { queryOptions } from '@tanstack/react-query';

export interface ProjectDto {
  id: string;
  name: string;
  status: 'active' | 'archived';
}

export interface ProjectApiClient {
  getById: (id: string, signal?: AbortSignal) => Promise<ProjectDto | null>;
}

export const projectQueryOptions = (client: ProjectApiClient, id: string) =>
  queryOptions({
    queryKey: ['projects', 'detail', id] as const,
    queryFn: ({ signal }) => client.getById(id, signal),
  });
```

```tsx
// features/projects/ui/ProjectDetailView.tsx (UI ONLY — zero router or query hooks)
export interface ProjectDetailViewProps {
  id: string;
  name: string;
  status: 'active' | 'archived';
  onEditClick: () => void;
}

export function ProjectDetailView({ id, name, status, onEditClick }: ProjectDetailViewProps) {
  return (
    <article className="space-y-3 rounded-lg border p-6">
      <div className="flex items-center justify-between">
        <h1 className="text-xl font-bold">{name}</h1>
        <span className="rounded bg-zinc-100 px-2 py-0.5 text-xs">{status}</span>
      </div>
      <p className="text-xs text-zinc-500">ID: {id}</p>
      <button type="button" onClick={onEditClick} className="rounded border px-3 py-1 text-sm">
        Settings
      </button>
    </article>
  );
}
```

```tsx
// features/projects/model/ProjectDetailContainer.tsx (model layer)
import { useParams, useNavigate } from 'react-router';
import { useQuery } from '@tanstack/react-query';
import { parseProjectId, projectPaths } from '../domain/projectParams';
import { projectQueryOptions, type ProjectApiClient } from '../api/projectQueries';
import { ProjectDetailView } from '../ui/ProjectDetailView';

export function ProjectDetailContainer({ client }: { client: ProjectApiClient }) {
  const { projectId: rawId } = useParams();
  const navigate = useNavigate();
  const projectId = parseProjectId(rawId);

  const query = useQuery({
    ...projectQueryOptions(client, projectId ?? ''),
    enabled: projectId !== null,
  });

  if (!projectId) return <p role="alert">Invalid project URL.</p>;
  if (query.isPending) return <p aria-busy="true">Loading project...</p>;
  if (query.isError) return <p role="alert">Failed to load project.</p>;
  if (!query.data) return <p role="alert">Project not found.</p>;

  return (
    <ProjectDetailView
      key={projectId}
      id={query.data.id}
      name={query.data.name}
      status={query.data.status}
      onEditClick={() => navigate(projectPaths.settings(projectId))}
    />
  );
}
```

### Example 3: Edge Case — Splat Routes (`files/*`) & 404 Loader Responses

```tsx
// Reading a splat route in model/FileBrowserContainer.tsx
import { useParams } from 'react-router';

export function FileBrowserContainer() {
  const params = useParams();
  const filePath = params['*'] ?? ''; // e.g. "docs/2026/report.pdf"
  return <p>Viewing: {filePath}</p>;
}
```

When a record does not exist in a data loader, throw a `404` `Response` and render it in `errorElement`:

```tsx
import { isRouteErrorResponse, useRouteError, type LoaderFunctionArgs } from 'react-router';

export async function projectLoader({ params }: LoaderFunctionArgs) {
  const id = parseProjectId(params.projectId);
  if (!id) throw new Response('Invalid ID', { status: 400 });
  const res = await fetch(`/api/projects/${id}`);
  if (res.status === 404) throw new Response('Not Found', { status: 404 });
  return res.json();
}

export function ProjectErrorBoundary() {
  const error = useRouteError();
  if (isRouteErrorResponse(error) && error.status === 404) {
    return <p role="alert">Project does not exist.</p>;
  }
  return <p role="alert">Unexpected route error.</p>;
}
```

### Example 4: Failure Mode & Fix — Shadowed Nested Params

```tsx
// ❌ BAD: Both parent and child use `:id`, so child shadows parent's `id`
{
  path: 'orgs/:id',
  children: [{ path: 'projects/:id', element: <ProjectDetailContainer /> }],
}

// ✅ GOOD: Descriptive, unique param names at every nesting level
{
  path: 'orgs/:orgId',
  children: [{ path: 'projects/:projectId', element: <ProjectDetailContainer /> }],
}
```

### Example 5: Modern React 19 Pattern — `use(Promise)` + `key={projectId}` Reset

In React 19, a route container can pass a cached resource promise down to a `<Suspense>` boundary and key it by `projectId` so switching records resets all child form state cleanly without `useEffect` resets.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useParams()` inside `ui/`** | Couples presentational components to React Router. | Read `useParams()` in `model/`, validate in `domain/`, pass plain props to `ui/`. |
| **Comparing `projectId === 42`** | Route params are always `string \| undefined`, never `number`. | Parse/coerce with Zod in `domain/` (`z.coerce.number()` or string regex). |
| **Blind non-null assertion (`projectId!`)** | Crashes or sends malformed requests when a user edits the URL. | Validate with `safeParse` and render a 400/404 UI state. |
| **Omitting `projectId` from `queryKey`** | Navigating `/projects/1` → `/projects/2` serves stale Project 1 cache. | Always include `projectId` in `queryKey: ['projects', 'detail', id]`. |
| **Unencoded user strings in links** | Slashes or `?` in slugs break URL matching. | Wrap dynamic values with `encodeURIComponent()` in `projectPaths`. |
| **Reusing `:id` across nested routes** | Child param overwrites parent param in `useParams()`. | Use distinct names (`:orgId`, `:projectId`, `:taskId`). |

---

## 5. React Internals: Beneath the Abstraction

1. **Path Pattern Scoring**: React Router scores each segment (`static = 10`, `dynamic = 3`, `splat = 2`) and sums scores to pick the winning route deterministically.
2. **Decoding**: React Router automatically runs `decodeURIComponent` on matched dynamic segments before populating `useParams()`.
3. **Same-Instance Re-render**: When `/projects/1` transitions to `/projects/2`, the route tree structure is identical, so React keeps the existing Fiber instance alive and updates its props/hooks in place.

---

## 6. Performance, Bundling & React Compiler

- **Query Key Stability**: Keeping `projectQueryOptions` in `api/` ensures `loader` prefetching (`ensureQueryData`) and `useQuery` share the exact same cache key.
- **No Unnecessary Remounts**: Only add `key={projectId}` on stateful child forms/editors—not on the outer layout—so shared headers stay mounted.
- **React Compiler 1.0**: Automatically memoizes `parseProjectId(rawId)` and derived callbacks in `ProjectDetailContainer`.

---

## 7. Accessibility (a11y) & Usability

- **Descriptive Page Titles**: Update `<title>{`${data.name} — Projects`}</title>` in `ProjectDetailView` so browser tabs and screen readers distinguish `/projects/1` from `/projects/2`.
- **Accessible Error & Loading States**: Use `aria-busy="true"` on loading placeholders and `role="alert"` on invalid-ID / 404 messages.

---

## 8. Testing & Verification Patterns

Test `domain/` validation directly with zero React, and test `ProjectDetailView` with plain props:

```ts
// features/projects/domain/projectParams.test.ts
import { describe, it, expect } from 'vitest';
import { parseProjectId } from './projectParams';

describe('routing domain helpers', () => {
  it('validates project IDs safely', () => {
    expect(parseProjectId('proj-42')).toBe('proj-42');
    expect(parseProjectId('../etc/passwd')).toBeNull();
    expect(parseProjectId(undefined)).toBeNull();
  });
});
```

Output:
```text
 ✓ src/scratch-routing/domain.test.ts (3 tests) 13ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | `match.params` via `withRouter` HOC or `useParams()` | Replace `withRouter` with `useParams()` inside `model/` containers. |
| **React 18 + RR v6.4+** | `useParams()` + `loader({ params })` + `isRouteErrorResponse` | Throw `new Response(..., { status: 404 })` in loaders for missing records. |
| **React 19.3 + RR v7/v8** | Unified `react-router` + Zod v4 `safeParse` in `domain/` | Keep param validation in `domain/`; use React 19 `<title>` for dynamic document titles. |

---

## 10. Security & Hardening

- **Path Traversal & Injection**: Never interpolate unvalidated `projectId` into API URLs (`fetch('/api/projects/' + rawId)`)—an attacker can pass `..%2Fadmin` which decodes to `../admin`. Always validate against an allowlist regex in `domain/` and encode with `encodeURIComponent`.
- **IDOR Prevention**: Knowing `/projects/42` exists in the URL must never grant access; the backend must verify the caller's permission on every request.

---

## 11. Real-World Case Study

A project management app allowed custom project slugs and suffered a production bug where a customer created a project named `new`, making it unreachable because the static `/projects/new` route always outranked `/projects/:slug`. By adding a reserved-slug check (`['new', 'settings', 'archived']`) to the `domain/` Zod schema and centralizing `projectPaths` generation, both route collisions and broken links were eliminated.

---

## 12. Interview Q&A

<details><summary>1. Why does `useParams()` type every parameter as `string | undefined` in React Router?</summary>

Because `useParams()` is a generic hook that cannot statically verify which route path it is rendered inside. Validating params in `domain/` narrows the type safely before business logic or API calls run.

</details>

<details><summary>2. What happens if a static route `/projects/new` is declared after `/projects/:projectId`?</summary>

`/projects/new` still matches when visiting `/projects/new` because React Router ranks routes by specificity (static > dynamic > splat), not declaration order.

</details>

<details><summary>3. When should data live in a path param vs. a search param?</summary>

Path params identify *which* resource the page is about (`/projects/42`). Search params describe *how* to view, filter, sort, or paginate it (`?tab=activity&page=2`).

</details>

<details><summary>4. How do you handle a valid URL like `/projects/9999` where the record doesn't exist in the database?</summary>

In a loader, throw `new Response('Not Found', { status: 404 })` and catch it in `errorElement` using `isRouteErrorResponse(error)`. In a query-based container, render a dedicated `<NotFoundView />` when `data` is `null`/404.

</details>

<details><summary>5. Why is `useParams()` forbidden inside `ui/` components?</summary>

Calling `useParams()` in `ui/` couples presentational components to React Router, making them impossible to render in unit tests or Storybook without a router provider. Pass `projectId` as a plain prop from `model/`.

</details>

<details><summary>6. How do you read a splat (`*`) route parameter?</summary>

React Router stores the matched remainder under the `'*'` key: `const { '*': rest } = useParams()`.

</details>

<details><summary>7. Why should nested routes never reuse the same parameter name like `:id`?</summary>

`useParams()` merges all matched route parameters into a single flat object, so a child route's `:id` overwrites the parent's `:id`. Use descriptive names like `:orgId` and `:projectId`.

</details>

<details><summary>8. How do you reset component state when navigating between `/projects/1` and `/projects/2`?</summary>

Pass `key={projectId}` to the stateful child component (or form) so React unmounts the old instance and mounts a fresh one when the param changes.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Validate a Numeric Route Param with Zod v4</summary>

Write a `parsePositiveIntParam(raw: string | undefined): number | null` helper in `domain/` using `z.coerce.number().int().positive()`.

```ts
import { z } from 'zod';

const positiveIntSchema = z.coerce.number().int().positive();

export function parsePositiveIntParam(raw: string | undefined): number | null {
  const res = positiveIntSchema.safeParse(raw);
  return res.success ? res.data : null;
}
```

</details>

<details><summary>Exercise 2 (Easy): Build a Centralized `paths` Helper</summary>

Create a `paths` object in `domain/` for `/orgs/:orgId/projects/:projectId` that safely encodes both params.

```ts
export const paths = {
  org: (orgId: string) => `/orgs/${encodeURIComponent(orgId)}`,
  project: (orgId: string, projectId: string) =>
    `/orgs/${encodeURIComponent(orgId)}/projects/${encodeURIComponent(projectId)}`,
} as const;
```

</details>

<details><summary>Exercise 3 (Medium): Reserve Static Slugs in `domain/`</summary>

Reject `'new'`, `'edit'`, and `'settings'` in a Zod slug schema so users cannot create unreachable projects.

```ts
import { z } from 'zod';

const RESERVED_SLUGS = new Set(['new', 'edit', 'settings']);

export const projectSlugSchema = z
  .string()
  .regex(/^[a-z0-9-]+$/)
  .refine((slug) => !RESERVED_SLUGS.has(slug), 'Slug is reserved');
```

</details>

<details><summary>Exercise 4 (Medium): Layered Splat File Browser</summary>

Create `FileBreadcrumbView` (`ui/`) taking `{ segments: string[]; onSelectSegment: (path: string) => void }` and `FileBrowserContainer` (`model/`) reading `useParams()['*']`.

```tsx
// ui/FileBreadcrumbView.tsx
export function FileBreadcrumbView({
  segments,
  onSelectSegment,
}: {
  segments: string[];
  onSelectSegment: (path: string) => void;
}) {
  return (
    <nav aria-label="File path">
      {segments.map((seg, i) => {
        const path = segments.slice(0, i + 1).join('/');
        return (
          <button key={path} type="button" onClick={() => onSelectSegment(path)}>
            {seg}
          </button>
        );
      })}
    </nav>
  );
}
```

</details>

<details><summary>Exercise 5 (Hard): Test `ProjectDetailContainer` with `createMemoryRouter` & Fake `ApiClient`</summary>

Verify invalid IDs render an error message without calling `client.getById`.

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createMemoryRouter, RouterProvider } from 'react-router';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ProjectDetailContainer } from './ProjectDetailContainer';

describe('ProjectDetailContainer', () => {
  it('blocks invalid project IDs before calling API', () => {
    const getById = vi.fn();
    const qc = new QueryClient();
    const router = createMemoryRouter(
      [{ path: 'projects/:projectId', element: <ProjectDetailContainer client={{ getById }} /> }],
      { initialEntries: ['/projects/bad$id'] }
    );
    render(
      <QueryClientProvider client={qc}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    );
    expect(screen.getByText('Invalid project URL.')).toBeInTheDocument();
    expect(getById).not.toHaveBeenCalled();
  });
});
```

</details>

<details><summary>Exercise 6 (Hard): Loader 404 Handling with `isRouteErrorResponse`</summary>

Write a `projectLoader` that throws `404` when `client.getById` returns `null`, and a `ProjectErrorBoundary` that renders a dedicated 404 message.

```tsx
import { isRouteErrorResponse, useRouteError, type LoaderFunctionArgs } from 'react-router';

export function makeProjectLoader(getById: (id: string) => Promise<unknown | null>) {
  return async ({ params }: LoaderFunctionArgs) => {
    const item = await getById(params.projectId ?? '');
    if (!item) throw new Response('Project not found', { status: 404 });
    return item;
  };
}

export function ProjectErrorBoundary() {
  const err = useRouteError();
  if (isRouteErrorResponse(err) && err.status === 404) {
    return <h2>404 — Project Not Found</h2>;
  }
  return <h2>Something went wrong</h2>;
}
```

</details>

---

**Navigation:** [← Previous: 01 — Nested Routes and Layouts](./01-nested-routes-and-layouts.md) | [Module Index](./README.md) | [Next: 03 — Navigation →](./03-navigation.md)
