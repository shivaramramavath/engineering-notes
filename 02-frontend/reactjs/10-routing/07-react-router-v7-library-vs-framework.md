# React Router v7/v8: Library Mode vs. Framework Mode

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, `react-router` 8.5
- **Bundle / compiler notes**: Unifies Remix and React Router under `react-router`; Library Mode ships ~12 KB gzipped for Vite SPAs, while Framework Mode adds `@react-router/dev/vite` for SSR, SSG, and automatic `./+types/*` route typegen.

---

## 1. Concept Overview

React Router v7/v8 represents the official unification of **Remix** and **React Router** into a single package (`react-router`):
- **Library Mode**: A client-side SPA router (`createBrowserRouter` + `RouterProvider` + `@vitejs/plugin-react`) deployed to static CDNs.
- **Framework Mode**: The full-stack Remix architecture (`@react-router/dev/vite` + `app/routes.ts`) providing SSR, static pre-rendering, server `loader`/`action` functions, automatic route code-splitting, and generated TypeScript types (`./+types/route`).

```text
                       react-router (v7/v8)
          ┌─────────────────────┴─────────────────────┐
          ▼                                           ▼
   Library Mode (SPA)                        Framework Mode (Full-Stack)
   • @vitejs/plugin-react                    • @react-router/dev/vite
   • createBrowserRouter()                   • app/routes.ts + file routes
   • clientLoader / clientAction             • Server loader + clientLoader
   • Static CDN deploy                       • SSR / SSG / Streaming + Typegen
```

In our layered architecture, **Framework Mode route files (`app/routes/*.tsx`) act as thin `model/` route containers**: they export `loader`/`action`, read `loaderData`, and render pure `ui/` views.

---

## 2. Key Mechanics & Architecture

### Library Mode vs. Framework Mode

| Dimension | Library Mode | Framework Mode |
| :--- | :--- | :--- |
| **Vite Plugin** | `@vitejs/plugin-react` | `@react-router/dev/vite` |
| **Route Definition** | Code-based (`createBrowserRouter`) | Config (`app/routes.ts`) or file-based |
| **Rendering Strategy** | Client-side rendering (CSR) | SSR, SSG pre-rendering, or SPA mode |
| **Data Loading** | `loader` / `action` (browser) | Server `loader`/`action` + `clientLoader`/`clientAction` |
| **Type Safety** | Manual or `domain/` Zod schemas | Auto-generated `./+types/<route>` (`Route.LoaderArgs`, `Route.ComponentProps`) |
| **Code Splitting** | Explicit `lazy` on route objects | Automatic per-route bundle splitting |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | In Framework Mode, `loader` runs on the server during SSR and via fetch on client navigations; `clientLoader` runs in the browser. |
| **Batching Semantics** | Navigation transitions run inside React 19 `startTransition`; streamed server promises resolve into `<Suspense>` boundaries. |
| **StrictMode Behavior** | Client hydration and dev double-rendering work identically in both modes; server `loader`s execute once per request. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `ui/` components receiving `loaderData` props from Framework Mode route containers. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Library Mode Setup (Vite SPA)

```tsx
// app/router.tsx (Library Mode)
import { createBrowserRouter } from 'react-router';
import { RootContainer } from '../features/shell/model/RootContainer';
import { HomeView } from '../features/home/ui/HomeView';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootContainer />,
    children: [{ index: true, element: <HomeView /> }],
  },
]);
```

### Example 2: Realistic — Framework Mode Route Container + Pure `ui/` View

In Framework Mode, `app/routes.ts` maps URLs to route modules, and each route module delegates rendering to a pure `ui/` view:

```ts
// app/routes.ts (Framework Mode route config)
import { type RouteConfig, index, layout, route } from '@react-router/dev/routes';

export default [
  layout('routes/app-shell.tsx', [
    index('routes/home.tsx'),
    route('projects/:projectId', 'routes/project-details.tsx'),
  ]),
] satisfies RouteConfig;
```

```tsx
// features/projects/ui/ProjectSummaryView.tsx (UI ONLY — zero router imports)
export interface ProjectSummaryViewProps {
  projectId: string;
  loadedAt: string;
}

export function ProjectSummaryView({ projectId, loadedAt }: ProjectSummaryViewProps) {
  return (
    <section className="rounded-lg border p-6">
      <h1 className="text-xl font-bold">Project: {projectId}</h1>
      <p className="text-xs text-zinc-500">Loaded at: {loadedAt}</p>
    </section>
  );
}
```

```tsx
// app/routes/project-details.tsx (Framework Mode model/route container with +types)
import type { Route } from './+types/project-details';
import { ProjectSummaryView } from '../../features/projects/ui/ProjectSummaryView';

export async function loader({ params }: Route.LoaderArgs) {
  return {
    projectId: params.projectId,
    loadedAt: new Date().toISOString(),
  };
}

export default function ProjectDetailsRoute({ loaderData }: Route.ComponentProps) {
  return <ProjectSummaryView projectId={loaderData.projectId} loadedAt={loaderData.loadedAt} />;
}
```

### Example 3: Edge Case — `clientLoader` Cache Hydration in Framework Mode

When migrating a TanStack Query app or caching server data on the client, combine server `loader` with `clientLoader` (`clientLoader.hydrate = true`):

```tsx
// app/routes/projects.tsx
import type { Route } from './+types/projects';

let cachedProjects: { id: string; name: string }[] | null = null;

export async function loader() {
  return [{ id: 'p1', name: 'Core Engine' }];
}

export async function clientLoader({ serverLoader }: Route.ClientLoaderArgs) {
  if (cachedProjects) return cachedProjects;
  const data = await serverLoader();
  cachedProjects = data;
  return data;
}
clientLoader.hydrate = true as const;
```

### Example 4: Failure Mode & Fix — Legacy `react-router-dom` & Mixing Vite Plugins

```tsx
// ❌ BAD: Legacy v6 package import and wrong Vite plugin in Library Mode
import { useNavigate } from 'react-router-dom';
// vite.config.ts using reactRouter() plugin for a plain createBrowserRouter SPA

// ✅ GOOD: Unified react-router import + matching Vite plugin
import { useNavigate } from 'react-router';
// Library Mode -> @vitejs/plugin-react
// Framework Mode -> @react-router/dev/vite
```

### Example 5: Modern React 19 Pattern — Framework Mode Route `ErrorBoundary` + `Form`

Framework Mode route modules can export an `ErrorBoundary` and `action` directly alongside the default route container, using React 19 native `<title>` and `<meta>` inside the rendered JSX without separate `meta` boilerplate for simple cases.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Putting presentational JSX directly in `app/routes/*.tsx`** | Mixes data/router types (`./+types/*`) with `ui/` markup, making UI hard to test in isolation. | Keep `app/routes/*.tsx` as thin `model/` containers delegating to `features/*/ui/`. |
| **Importing from `react-router-dom` in v7/v8** | `react-router-dom` is a deprecated compatibility shim. | Import everything from `'react-router'` (`RouterProvider` from `'react-router/dom'`). |
| **Using `@react-router/dev/vite` in a plain Library Mode SPA** | Expects `app/root.tsx` and `app/routes.ts` conventions. | Use `@vitejs/plugin-react` for Library Mode SPAs. |
| **Leaking server secrets into `clientLoader`** | `clientLoader` bundles into browser JS, unlike server `loader`. | Keep DB clients and API secrets strictly inside server `loader`/`action`. |
| **Fetching in `useEffect` inside Framework Mode routes** | Recreates client waterfalls and loses SSR HTML data. | Fetch in `loader` (server) or `clientLoader` (browser). |
| **Forgetting `Route.ComponentProps` typegen** | Leads to manual `useLoaderData() as ...` casts that drift out of sync. | Run `react-router typegen` (or Vite dev) and import `Route` from `./+types/<name>`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Dual-Environment Pipeline**: In Framework Mode, Vite compiles two module graphs from `app/routes/*.tsx`: the server bundle keeps `loader`/`action` and strips client-only code; the client bundle strips server `loader`/`action` and keeps the component + `clientLoader`.
2. **React 19 Hydration**: The server streams rendered HTML plus serialized `loaderData` JSON; React 19 `hydrateRoot` attaches event listeners without re-fetching initial route data.

---

## 6. Performance, Bundling & React Compiler

- **Automatic Chunking**: Framework Mode splits every route into its own JS chunk automatically; Library Mode achieves the same via `lazy` route properties.
- **Intent Prefetching**: `<Link prefetch="intent">` preloads both the route's JS module and its `loader` data on hover/focus.
- **React Compiler 1.0**: Works out of the box with both `@vitejs/plugin-react` and `@react-router/dev/vite` via Babel/Rolldown transforms.

---

## 7. Accessibility (a11y) & Usability

- **SSR First Paint**: Framework Mode delivers semantic HTML on initial load before JS executes, improving assistive-tech readiness and Core Web Vitals.
- **Route Announcements**: Use `<ScrollRestoration />` and React 19 `<title>` in route views so screen readers announce page transitions cleanly.

---

## 8. Testing & Verification Patterns

Test `ProjectSummaryView` (`ui/`) with plain props, and test Framework/Library route containers using `createRoutesStub` or `createMemoryRouter`:

```tsx
// features/projects/ui/ProjectSummaryView.test.tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { ProjectSummaryView } from './ProjectSummaryView';

describe('ProjectSummaryView (props-only)', () => {
  it('renders project ID and timestamp without router', () => {
    render(<ProjectSummaryView projectId="proj-7" loadedAt="2026-12-10T00:00:00Z" />);
    expect(screen.getByRole('heading', { name: 'Project: proj-7' })).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + RR v6 / Remix v2** | Separate `react-router-dom` and `@remix-run/react` packages | Upgrade to unified `react-router` v7/v8. |
| **React 19.2+ + RR v7** | Unified `react-router`, Library Mode + Framework Mode | Replace `@remix-run/*` imports with `react-router` / `@react-router/*`. |
| **React 19.3 + RR v8.5** | Requires React 19.2.7+ and Node 22.22+; stable Typegen & ViewTransitions | Keep `app/routes/*.tsx` as thin `model/` wrappers over `ui/` components. |

---

## 10. Security & Hardening

- **Server vs. Client Boundary**: In Framework Mode, `loader` and `action` run on the server (safe for DB/secrets), whereas `clientLoader`, `clientAction`, and default component exports ship to the browser. Never import server-only modules into component bodies.
- **CSRF & Form Actions**: Validate `request.formData()` with Zod in server `action`s and verify session cookies/tokens on every mutation.

---

## 11. Real-World Case Study

A documentation and SaaS marketing site started in React Router Library Mode (`createBrowserRouter`) for its interactive app while struggling with poor SEO on public `/pricing` and `/docs` pages. Because all routes were already cleanly separated into `ui/` views and `model/` containers, migrating to Framework Mode required only swapping `@vitejs/plugin-react` for `@react-router/dev/vite`, adding `app/routes.ts`, and enabling SSR/pre-rendering for public routes—with zero rewrites to `ui/` components.

---

## 12. Interview Q&A

<details><summary>1. What is the relationship between Remix and React Router v7/v8?</summary>

Remix was merged into React Router starting in v7. Remix's full-stack Vite plugin, SSR/SSG pipeline, and file/config routing became **React Router Framework Mode**, unified under the `react-router` package.

</details>

<details><summary>2. When should you choose Library Mode over Framework Mode?</summary>

Choose Library Mode (`createBrowserRouter` + `@vitejs/plugin-react`) for pure client-side SPAs behind authentication where SEO and SSR are not needed and you deploy static files to a CDN.

</details>

<details><summary>3. How does Framework Mode achieve type safety for `loaderData` and `params`?</summary>

`@react-router/dev/vite` generates `./+types/<route>` files automatically from `app/routes.ts`, providing `Route.LoaderArgs` and `Route.ComponentProps` with inferred `params` and `loaderData` types.

</details>

<details><summary>4. What is the difference between `loader` and `clientLoader` in Framework Mode?</summary>

`loader` runs on the server (and can access databases or secrets). `clientLoader` runs in the browser (e.g., to read a client-side cache or `localStorage`) and is included in the client JS bundle.

</details>

<details><summary>5. Which package should you import `Link`, `useNavigate`, and `Outlet` from in v7/v8?</summary>

Import them directly from `'react-router'`. `react-router-dom` is an outdated shim; only `RouterProvider` for DOM apps is imported from `'react-router/dom'` in Library Mode.

</details>

<details><summary>6. How do you keep Framework Mode route files aligned with layered architecture?</summary>

Treat `app/routes/*.tsx` as `model/` route containers: they export `loader`/`action` and pass `loaderData` as plain props into pure `features/*/ui/*` components.

</details>

<details><summary>7. Can Framework Mode output a pure static SPA without a Node server?</summary>

Yes. Setting `ssr: false` in `react-router.config.ts` enables SPA Mode while keeping Framework Mode's file/config routing, automatic code-splitting, and `./+types/*` type generation.

</details>

<details><summary>8. How do you test Framework Mode route components that rely on `useLoaderData`?</summary>

Use `createRoutesStub` from `react-router` in Vitest to mock the route's `loader` and `action` without booting a full server.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Migrate a v6 Import to Unified `react-router`</summary>

Update legacy v6 imports (`react-router-dom`) to v7/v8 unified imports.

```tsx
// Before: import { createBrowserRouter, RouterProvider, Link } from 'react-router-dom';
// After:
import { createBrowserRouter, Link } from 'react-router';
import { RouterProvider } from 'react-router/dom';
```

</details>

<details><summary>Exercise 2 (Easy): Define a Framework Mode `app/routes.ts`</summary>

Map `/`, `/pricing`, and `/projects/:projectId` under a shared `app-shell.tsx` layout.

```ts
import { type RouteConfig, index, layout, route } from '@react-router/dev/routes';

export default [
  layout('routes/app-shell.tsx', [
    index('routes/home.tsx'),
    route('pricing', 'routes/pricing.tsx'),
    route('projects/:projectId', 'routes/project-details.tsx'),
  ]),
] satisfies RouteConfig;
```

</details>

<details><summary>Exercise 3 (Medium): Thin Framework Mode Route Container</summary>

Write `app/routes/users.tsx` that loads users in `loader` and renders a pure `UsersListView` (`ui/`) with zero router imports inside `UsersListView`.

```tsx
// app/routes/users.tsx
import type { Route } from './+types/users';
import { UsersListView } from '../../features/users/ui/UsersListView';

export async function loader() {
  return { users: [{ id: '1', name: 'Ada Lovelace' }] };
}

export default function UsersRoute({ loaderData }: Route.ComponentProps) {
  return <UsersListView users={loaderData.users} />;
}
```

</details>

<details><summary>Exercise 4 (Medium): Static Pre-rendering Config (`react-router.config.ts`)</summary>

Configure Framework Mode to pre-render `/` and `/pricing` at build time while server-rendering `/dashboard`.

```ts
import type { Config } from '@react-router/dev/config';

export default {
  ssr: true,
  prerender: ['/', '/pricing'],
} satisfies Config;
```

</details>

<details><summary>Exercise 5 (Hard): Hybrid `clientLoader` with TanStack Query</summary>

Write a Framework Mode `clientLoader` that seeds TanStack Query's cache from `serverLoader()` on initial hydration and serves cached data on client navigations.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function makeHybridClientLoader(queryClient: QueryClient, queryKey: readonly unknown[]) {
  return async ({ serverLoader }: { serverLoader: () => Promise<unknown> }) => {
    const cached = queryClient.getQueryData(queryKey);
    if (cached) return cached;
    const fresh = await serverLoader();
    queryClient.setQueryData(queryKey, fresh);
    return fresh;
  };
}
```

</details>

<details><summary>Exercise 6 (Hard): Test a Route Component with `createRoutesStub`</summary>

Write a Vitest test using `createRoutesStub` that simulates a `loader` returning `{ projectId: 'p-42', loadedAt: '2026-12-10' }`.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createRoutesStub, useLoaderData } from 'react-router';
import { ProjectSummaryView } from '../features/projects/ui/ProjectSummaryView';

function StubRoute() {
  const data = useLoaderData() as { projectId: string; loadedAt: string };
  return <ProjectSummaryView {...data} />;
}

describe('ProjectDetailsRoute', () => {
  it('renders loader data via createRoutesStub', async () => {
    const Stub = createRoutesStub([
      {
        path: '/projects/:projectId',
        Component: StubRoute,
        loader: () => ({ projectId: 'p-42', loadedAt: '2026-12-10' }),
      },
    ]);
    render(<Stub initialEntries={['/projects/p-42']} />);
    expect(await screen.findByText('Project: p-42')).toBeInTheDocument();
  });
});
```

</details>

---

**Navigation:** [← Previous: 06 — Search, Filter, and URL State](./06-search-filter-and-url-state.md) | [Module Index](./README.md) | [Next: 08 — TanStack Router (100% Type-Safe Routing) →](./08-tanstack-router-type-safe.md)
