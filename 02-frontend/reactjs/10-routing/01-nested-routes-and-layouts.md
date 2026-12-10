# Nested Routes and Layouts

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<Outlet />` composes nested route trees without remounting persistent layout shells; React Compiler 1.0 preserves layout subtree memoization across child route transitions.

---

## 1. Concept Overview

Most applications wrap changing page content inside persistent chrome—a top bar, sidebar, or tab strip. React Router models this hierarchy directly with **nested routes**: URL segments map to a tree of route containers, and each parent renders its matched child through `<Outlet />`.

```text
/dashboard/projects/42

RootContainer            ← "/"
 └─ DashboardContainer   ← "dashboard"      (sidebar stays mounted)
     └─ ProjectContainer ← "projects/:id"   (inner content swaps)
```

Navigating between `/dashboard` and `/dashboard/settings` **does not remount** `RootContainer` or `DashboardContainer`. Sidebar scroll position, open accordion groups, and layout state remain intact.

In our layered architecture:
- **`model/`** owns the layout containers (`DashboardContainer`) that render `<Outlet />`, read `useOutletContext`, or compute active nav items.
- **`ui/`** owns the pure layout shell (`DashboardShellView`) accepting `{ sidebarItems, onNavigate, children }`—zero `react-router` imports.

---

## 2. Key Mechanics & Architecture

### Index Routes vs. Pathless Layout Routes

1. **Index Routes (`index: true`)**: Render inside the parent's `<Outlet />` when the URL matches the parent path *exactly* (`/dashboard` → `DashboardShellView` + `OverviewView`). Without an index route, `/dashboard` renders an empty outlet. Index routes have no `path` and no `children`.
2. **Pathless Layout Routes**: A route object with **no `path`** wraps a group of child routes in a shared shell or auth guard *without adding a URL segment* (e.g., `/pricing` uses `MarketingLayout` while `/dashboard` uses `AppLayout`).

### Layout Lifecycle Across Navigations

| Navigation | Parent Layout | Matched Child Page |
| :--- | :--- | :--- |
| `/dashboard` → `/dashboard/settings` | Stays mounted | Swaps (`Overview` unmounts, `Settings` mounts) |
| `/projects/1` → `/projects/2` | Stays mounted | **Same component instance re-renders with new params** |
| `/dashboard/settings` → `/pricing` | Unmounts | Swaps |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Parent and child routes match in a single pass; `<Outlet />` resolves the next matched route from `RouteContext` during render. |
| **Batching Semantics** | Child swaps inside `<Outlet />` batch with parent state updates; persistent layout DOM nodes are reused in place. |
| **StrictMode Behavior** | Only newly mounted child routes double-invoke effects in dev; persistent parent layouts do not re-run mount effects on child navigation. |
| **React Compiler Impact** | React Compiler 1.0 memoizes unchanged sidebar/header props in `DashboardShellView`, avoiding DOM diffing on the persistent shell when `<Outlet />` swaps. |

---

## 3. Real-World Code Examples

### Example 1: Basic Nested Route Tree with Index & Pathless Layouts

```tsx
// app/router.tsx (model / app wiring)
import { createBrowserRouter } from 'react-router';
import { RootContainer } from '../features/shell/model/RootContainer';
import { MarketingShell } from '../features/marketing/model/MarketingShell';
import { DashboardContainer } from '../features/dashboard/model/DashboardContainer';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootContainer />,
    children: [
      {
        element: <MarketingShell />, // Pathless: URLs stay / and /pricing
        children: [
          { index: true, element: <h1>Landing Page</h1> },
          { path: 'pricing', element: <h1>Pricing</h1> },
        ],
      },
      {
        path: 'dashboard',
        element: <DashboardContainer />,
        errorElement: <p role="alert">Dashboard failed to load.</p>,
        children: [
          { index: true, element: <h1>Overview</h1> },
          { path: 'projects', element: <h1>Projects</h1> },
          { path: 'settings', element: <h1>Settings</h1> },
        ],
      },
    ],
  },
]);
```

### Example 2: Realistic Layered Layout — `ui/` Shell + `model/` Container

```tsx
// features/dashboard/ui/DashboardShellView.tsx (UI ONLY — zero router imports)
import type { ReactNode } from 'react';

export interface SidebarLink {
  id: string;
  label: string;
  href: string;
  isActive: boolean;
}

export interface DashboardShellViewProps {
  links: SidebarLink[];
  onNavigate: (href: string) => void;
  children: ReactNode;
}

export function DashboardShellView({ links, onNavigate, children }: DashboardShellViewProps) {
  return (
    <div className="grid min-h-screen grid-cols-[220px_1fr]">
      <aside aria-label="Dashboard sidebar" className="border-r bg-zinc-50 p-4">
        <ul className="space-y-1">
          {links.map((link) => (
            <li key={link.id}>
              <a
                href={link.href}
                aria-current={link.isActive ? 'page' : undefined}
                className={link.isActive ? 'block font-semibold text-blue-600' : 'block text-zinc-700'}
                onClick={(e) => {
                  if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
                  e.preventDefault();
                  onNavigate(link.href);
                }}
              >
                {link.label}
              </a>
            </li>
          ))}
        </ul>
      </aside>
      <section className="p-6">{children}</section>
    </div>
  );
}
```

```tsx
// features/dashboard/model/DashboardContainer.tsx (model layer owns Outlet & router hooks)
import { Outlet, useLocation, useNavigate } from 'react-router';
import { DashboardShellView, type SidebarLink } from '../ui/DashboardShellView';

const DASHBOARD_LINKS = [
  { id: 'overview', label: 'Overview', href: '/dashboard', exact: true },
  { id: 'projects', label: 'Projects', href: '/dashboard/projects', exact: false },
  { id: 'settings', label: 'Settings', href: '/dashboard/settings', exact: false },
];

export function DashboardContainer() {
  const { pathname } = useLocation();
  const navigate = useNavigate();

  const links: SidebarLink[] = DASHBOARD_LINKS.map((item) => ({
    id: item.id,
    label: item.label,
    href: item.href,
    isActive: item.exact ? pathname === item.href : pathname.startsWith(item.href),
  }));

  return (
    <DashboardShellView links={links} onNavigate={(href) => navigate(href)}>
      <Outlet />
    </DashboardShellView>
  );
}
```

### Example 3: Edge Case — Tabs as Nested Routes & `Outlet` Context

When each tab has its own URL (`/projects/42`, `/projects/42/activity`, `/projects/42/settings`), model the tab bar as a layout route and pass shared header data via `<Outlet context={...} />` (read in child `model/` containers, not `ui/`):

```tsx
// features/projects/model/ProjectLayoutContainer.tsx
import { Outlet, useParams } from 'react-router';

export interface ProjectOutletContext {
  projectId: string;
}

export function ProjectLayoutContainer() {
  const { projectId = '' } = useParams();
  return (
    <div>
      <header className="mb-4 border-b pb-2 font-semibold">Project #{projectId}</header>
      <Outlet context={{ projectId } satisfies ProjectOutletContext} />
    </div>
  );
}
```

### Example 4: Failure Mode & Fix — Stale Local State on Sibling Param Navigation

Navigating `/projects/1` → `/projects/2` reuses the **same** component instance. Local `useState` (like a draft note) leaks from Project 1 to Project 2 unless keyed by `projectId`:

```tsx
// ❌ BAD: Draft state from project 1 persists when navigating to project 2
<ProjectEditorView projectId={projectId} />

// ✅ GOOD: Keyed by route param so React resets internal state cleanly
<ProjectEditorView key={projectId} projectId={projectId} />
```

### Example 5: Modern React 19 Pattern — `<Activity>` + Nested Routes

React 19.2+ `<Activity mode={...}>` lets a layout keep an expensive filter drawer or secondary panel mounted in hidden state across tab switches without unmounting its DOM or state:

```tsx
// features/dashboard/model/DashboardContainer.tsx
import { Activity, useState } from 'react';
import { Outlet } from 'react-router';
import { FilterDrawerView } from '../ui/FilterDrawerView';

export function DashboardWithActivity() {
  const [drawerOpen, setDrawerOpen] = useState(false);

  return (
    <div className="flex">
      <Activity mode={drawerOpen ? 'visible' : 'hidden'}>
        <FilterDrawerView onClose={() => setDrawerOpen(false)} />
      </Activity>
      <main className="flex-1">
        <button type="button" onClick={() => setDrawerOpen((v) => !v)}>
          Toggle Filters
        </button>
        <Outlet />
      </main>
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Putting `<Outlet />` or `useOutletContext` inside `ui/`** | Ties presentational shell components to React Router. | Pass `children` to `ui/` layout shells and render `<Outlet />` in `model/` containers. |
| **Forgetting `<Outlet />` in a layout route** | Child routes match in the router, but nothing renders inside the parent. | Always render `<Outlet />` inside parent route containers. |
| **Missing `index: true` child route** | Navigating to `/dashboard` renders the sidebar with a blank content area. | Define `{ index: true, element: <Overview /> }` for every layout route. |
| **Absolute path on a nested child (`path: "/settings"`)** | Escapes the parent route prefix instead of nesting under `/dashboard/settings`. | Use relative child paths (`path: "settings"`). |
| **Single root `errorElement` only** | A crash in one nested widget wipes out the entire app navigation shell. | Place `errorElement` on layout boundaries so the shell stays usable. |
| **Duplicating header/sidebar JSX in every page** | Forces full shell remounts on every navigation and scatters layout state. | Extract shared chrome into a parent layout route. |

---

## 5. React Internals: Beneath the Abstraction

1. **Matched Route Array**: React Router flattens the matched branch into an ordered array `[Root, Dashboard, Project]`.
2. **Depth Index via Context**: `RouterProvider` provides `RouteContext` with `matches` and `outlet`. Each `<Outlet />` reads the next match in the array and wraps it in a new `RouteContext` provider for deeper descendants.
3. **Fiber Reconciliation**: Because `DashboardContainer`'s Fiber node stays at the same position in the tree when only `<Outlet />`'s child changes, React preserves `DashboardContainer` and `DashboardShellView` Fibers without unmounting.

---

## 6. Performance, Bundling & React Compiler

- **Zero Redundant Remounts**: Persistent layouts avoid re-running mount effects, re-measuring DOM, or re-fetching layout-level data on child navigation.
- **Granular Error & Suspense Boundaries**: Placing `errorElement` and `<Suspense>` around `<Outlet />` isolates slow or failing child chunks from the shell.
- **React Compiler 1.0**: Automatically memoizes `links` arrays and `onNavigate` handlers in `DashboardContainer` when `pathname` hasn't changed relevantly.

---

## 7. Accessibility (a11y) & Usability

- **Landmark Regions**: Use `<aside aria-label="Dashboard sidebar">` and `<main>` inside `DashboardShellView` so screen reader users can jump directly to page content.
- **Skip Links**: Place a "Skip to main content" link at the top of `RootShellView` targeting `#main-content` so keyboard users don't tab through the sidebar on every route change.
- **Active Tab/Nav State**: Use `aria-current="page"` on active sidebar links and `role="tablist"` / `aria-selected` only for non-route tabs; route-based tabs should remain `<nav>` + `<a>` links with `aria-current="page"`.

---

## 8. Testing & Verification Patterns

Test `DashboardShellView` with plain props (no router) and test nested `<Outlet />` composition with `createMemoryRouter`:

```tsx
// features/dashboard/model/DashboardContainer.test.tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createMemoryRouter, RouterProvider } from 'react-router';
import { DashboardContainer } from './DashboardContainer';

describe('DashboardContainer nested routing', () => {
  it('renders index route at /dashboard and marks Overview active', () => {
    const router = createMemoryRouter(
      [
        {
          path: 'dashboard',
          element: <DashboardContainer />,
          children: [{ index: true, element: <h1>Overview Content</h1> }],
        },
      ],
      { initialEntries: ['/dashboard'] }
    );

    render(<RouterProvider router={router} />);
    expect(screen.getByRole('heading', { name: 'Overview Content' })).toBeInTheDocument();
    expect(screen.getByRole('link', { name: 'Overview' })).toHaveAttribute('aria-current', 'page');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | Nested `<Route>` rendered inside child components | Replace ad-hoc nested `<Switch>` blocks with centralized route trees + `<Outlet />`. |
| **React 18 + RR v6** | `<Outlet />`, `useOutletContext`, pathless layout routes | Adopt `index: true` and pathless `{ element: <Layout />, children: [...] }`. |
| **React 19.3 + RR v7/v8** | Unified `react-router`, `<Activity>` for hidden layout panels | Keep `<Outlet />` in `model/` containers; pair with React 19 `<Activity>` when preserving hidden panel state. |

---

## 10. Security & Hardening

- **Pathless Guard Layouts**: Wrapping authenticated child routes in a pathless `{ element: <RequireAuthContainer />, children: [...] }` centralizes UX redirects—but always enforce authorization on the backend API (see [04 — Route Protection](./04-route-protection.md)).
- **Scoped `Outlet` Context**: Never pass raw auth tokens or secrets through `<Outlet context={...} />`; pass only non-sensitive display metadata (`projectId`, `workspaceName`).

---

## 11. Real-World Case Study

An enterprise analytics portal had 20+ pages each rendering `<Sidebar />` and `<Topbar />` individually. Every navigation remounted the sidebar, collapsing expanded folders and re-fetching user workspace metadata. Moving the chrome into a single `DashboardContainer` (`model/`) wrapping `<DashboardShellView>` (`ui/`) + `<Outlet />` eliminated the flicker, preserved sidebar scroll position, and reduced per-navigation React commit time by over 60%.

---

## 12. Interview Q&A

<details><summary>1. What happens if a parent layout route has no `index: true` child and the user visits the parent URL?</summary>

The parent layout renders, and `<Outlet />` renders `null` (nothing), leaving an empty content region. Adding `{ index: true, element: <DefaultChild /> }` fills the outlet at the parent's exact URL.

</details>

<details><summary>2. What is a pathless layout route and why is it useful?</summary>

A route object without a `path` property wraps child routes in a shared layout or guard without adding a segment to the URL—for example, giving `/login` and `/register` a centered card shell while `/dashboard` gets a sidebar shell.

</details>

<details><summary>3. Why does local state persist when navigating from `/projects/1` to `/projects/2`?</summary>

Both URLs match the exact same route definition, so React reconciles the existing component instance with new `projectId` props/params instead of unmounting it. Pass `key={projectId}` to reset state on record change.

</details>

<details><summary>4. When should you use route-based tabs vs. a local state `<Tabs>` component?</summary>

Use nested routes when each tab has distinct data, should be bookmarkable/shareable, and should participate in browser Back/Forward history. Use a local `<Tabs>` component for lightweight, ephemeral UI switches.

</details>

<details><summary>5. How does `useOutletContext` differ from React Context?</summary>

`useOutletContext` is scoped specifically to the immediate `<Outlet />` boundary without creating a separate `createContext` provider. However, for server data, prefer loaders or TanStack Query so child routes don't depend on parent render order.

</details>

<details><summary>6. Why should `errorElement` be placed on layout routes rather than only at the root?</summary>

Errors bubble up to the nearest `errorElement`. Placing boundaries on layout routes keeps the surrounding navigation shell intact so users can still click away from a broken subpage.

</details>

<details><summary>7. How do you keep `ui/` layout shells decoupled from React Router?</summary>

Accept `children: ReactNode` and plain `links` / `onNavigate` props in the `ui/` shell component, and render `<Outlet />` inside a thin `model/` container that wraps the `ui/` shell.

</details>

<details><summary>8. In a nested route tree, why must child `path` values omit the leading `/`?</summary>

A leading slash marks a route path as absolute from the root rather than relative to its parent. Relative paths automatically compose onto the parent's URL segment.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Add an Index Route to a Dashboard Layout</summary>

Fix a route config where `/dashboard` renders an empty outlet by adding an `index: true` child route.

```tsx
const routes = [
  {
    path: 'dashboard',
    element: <DashboardContainer />,
    children: [
      { index: true, element: <OverviewView /> },
      { path: 'billing', element: <BillingView /> },
    ],
  },
];
```

</details>

<details><summary>Exercise 2 (Easy): Create a Pathless Marketing vs. App Split</summary>

Configure `/` and `/about` under `MarketingShell`, and `/app` and `/app/tasks` under `AppShell` without adding `/marketing` to the URL.

```tsx
const routes = [
  {
    element: <MarketingShell />,
    children: [
      { index: true, element: <LandingView /> },
      { path: 'about', element: <AboutView /> },
    ],
  },
  {
    path: 'app',
    element: <AppShell />,
    children: [
      { index: true, element: <WorkspaceHome /> },
      { path: 'tasks', element: <TasksView /> },
    ],
  },
];
```

</details>

<details><summary>Exercise 3 (Medium): Build a Layered Project Tabs Layout</summary>

Create `ProjectTabsView` (`ui/`) receiving `{ tabs, onNavigate, children }` and `ProjectTabsContainer` (`model/`) rendering `<Outlet />`.

```tsx
// ui/ProjectTabsView.tsx
export function ProjectTabsView({
  tabs,
  onNavigate,
  children,
}: {
  tabs: { label: string; href: string; isActive: boolean }[];
  onNavigate: (href: string) => void;
  children: React.ReactNode;
}) {
  return (
    <div>
      <nav aria-label="Project sections" className="flex gap-4 border-b pb-2">
        {tabs.map((t) => (
          <a
            key={t.href}
            href={t.href}
            aria-current={t.isActive ? 'page' : undefined}
            onClick={(e) => { e.preventDefault(); onNavigate(t.href); }}
          >
            {t.label}
          </a>
        ))}
      </nav>
      <div className="pt-4">{children}</div>
    </div>
  );
}
```

</details>

<details><summary>Exercise 4 (Medium): Reset Form State on Sibling Param Change</summary>

Wrap `<ProjectNotesForm />` with a `key` derived from `useParams()` in a `model/` container so switching `/projects/a` → `/projects/b` clears unsaved draft state.

```tsx
import { useParams } from 'react-router';
import { ProjectNotesForm } from '../ui/ProjectNotesForm';

export function ProjectNotesContainer() {
  const { projectId = '' } = useParams();
  return <ProjectNotesForm key={projectId} projectId={projectId} />;
}
```

</details>

<details><summary>Exercise 5 (Hard): Typed `Outlet` Context Helper in `model/`</summary>

Write a `useProjectOutletContext()` hook in `model/` that reads `useOutletContext<ProjectOutletContext>()` and throws a clear error if used outside `ProjectLayoutContainer`.

```ts
import { useOutletContext } from 'react-router';

export interface ProjectOutletContext {
  projectId: string;
  projectName: string;
}

export function useProjectOutletContext(): ProjectOutletContext {
  const ctx = useOutletContext<ProjectOutletContext | undefined>();
  if (!ctx) throw new Error('useProjectOutletContext must be used inside ProjectLayoutContainer');
  return ctx;
}
```

</details>

<details><summary>Exercise 6 (Hard): Test Layout Persistence Across Child Navigations</summary>

Write a Vitest test using `createMemoryRouter` that verifies a counter inside `DashboardContainer` is preserved when navigating from `/dashboard` to `/dashboard/settings`.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { useState } from 'react';
import { createMemoryRouter, RouterProvider, Outlet, Link } from 'react-router';

function Layout() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>Count: {count}</button>
      <Link to="/dashboard/settings">Settings</Link>
      <Outlet />
    </div>
  );
}

describe('Layout persistence', () => {
  it('preserves layout state when child route swaps', async () => {
    const user = userEvent.setup();
    const router = createMemoryRouter(
      [
        {
          path: 'dashboard',
          element: <Layout />,
          children: [
            { index: true, element: <p>Overview</p> },
            { path: 'settings', element: <p>Settings</p> },
          ],
        },
      ],
      { initialEntries: ['/dashboard'] }
    );
    render(<RouterProvider router={router} />);
    await user.click(screen.getByRole('button', { name: 'Count: 0' }));
    await user.click(screen.getByRole('link', { name: 'Settings' }));
    expect(screen.getByText('Settings')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: 'Count: 1' })).toBeInTheDocument();
  });
});
```

</details>

---

**Navigation:** [← Previous: 00 — React Router Fundamentals](./00-react-router.md) | [Module Index](./README.md) | [Next: 02 — Dynamic Routes and Params →](./02-dynamic-routes-and-params.md)
