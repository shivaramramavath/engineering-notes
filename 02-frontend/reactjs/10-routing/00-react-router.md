# React Router Fundamentals

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Unified `react-router` package (~12 KB gzipped in Library Mode); React Compiler 1.0 auto-memoizes layout shells and route callbacks; Vite 8 Rolldown tree-shakes unused framework adapters.

---

## 1. Concept Overview

Client-side routing maps browser URLs to React component trees and synchronizes the browser's History API (`window.history.pushState`, `popstate`) without triggering full-page document reloads. Instead of hand-rolling `window.location` checks, scroll restoration, and back-button listeners, React Router provides:

- **Deep links**: Opening `/projects/42` in a new tab renders that exact view immediately.
- **Native Back/Forward**: Browser history entries stay synchronized with UI state.
- **Persistent Layouts**: Shared shells stay mounted while inner route segments swap.
- **Route-Coupled Data Loading**: Data routers fetch data in parallel with navigation.

```mermaid
flowchart LR
  U["URL Change (/projects/42)"] --> M["Rank Route Patterns by Specificity"]
  M --> L["Run Matched Loaders (Parallel)"]
  L --> VM["model/: Route Container + View-Model Hooks"]
  VM --> UI["ui/: Pure Presentational Shell + Children"]
```

In our layered architecture, **routing lives in `model/` (and app-level `routes/`)**, never inside `ui/`. Presentational components in `ui/` receive plain props (`items`, `isActive`, `onNavigate`, `children`) and stay 100% decoupled from `react-router`.

---

## 2. Key Mechanics & Architecture

### Data Router vs. Declarative `<BrowserRouter>`

React Router offers two client-side setup styles:
1. **Data Router (`createBrowserRouter` + `RouterProvider`)**: Routes are plain JS objects (`path`, `element` or `Component`, `children`, `loader`, `action`, `errorElement`, `lazy`). Enables parallel loaders, actions, `useNavigation`, `useBlocker`, and `<ScrollRestoration />`.
2. **Declarative (`<BrowserRouter>` + `<Routes>`)**: JSX-only route matching. Valid for tiny widgets, but **loaders, actions, `useNavigation`, and `errorElement` are ignored**. Starting with `createBrowserRouter` avoids a later migration.

### Specificity-Based Matching

React Router ranks all route patterns by **specificity, not declaration order**:
- Static segments (`/projects/new`) outrank dynamic segments (`/projects/:id`), which outrank splats (`*`).
- Child paths are relative to their parent (`"projects"` under `"/"`, not `"/projects"`).
- Matching is case-insensitive and ignores trailing slashes by default.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Route matching and loader dispatch start in the navigation event *before* React commits the new route tree; `<Outlet />` reconciliation happens during render. |
| **Batching Semantics** | History updates and matched route state transitions are batched via React 19 `startTransition` so the previous screen stays interactive while pending. |
| **StrictMode Behavior** | Double-invokes route component renders and effects in dev; router instances created at module scope are unaffected, whereas routers created inside a component reset on every render. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes `RootShell` JSX and `onNavigate` handlers passed from `model/` containers to `ui/` views without manual `useCallback`. |

---

## 3. Real-World Code Examples

### Example 1: Basic Setup — Unified `react-router` Data Router

Create the router **once at module scope** outside any component. In React Router v7/v8, `createBrowserRouter` comes from `react-router` and `RouterProvider` comes from `react-router/dom`.

```tsx
// app/router.tsx (model / app wiring layer)
import { createBrowserRouter } from 'react-router';
import { RootContainer } from '../features/shell/model/RootContainer';
import { HomePage } from '../features/home/ui/HomePage';
import { ProjectsContainer } from '../features/projects/model/ProjectsContainer';
import { NotFoundView } from '../shared/ui/NotFoundView';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootContainer />,
    children: [
      { index: true, element: <HomePage /> },
      { path: 'projects', element: <ProjectsContainer /> },
      { path: '*', element: <NotFoundView /> },
    ],
  },
]);
```

```tsx
// app/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { RouterProvider } from 'react-router/dom';
import { router } from './router';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>
);
```

### Example 2: Realistic Layered Navigation — `domain/` + `model/` + `ui/`

Keep `ui/` completely free of `react-router` imports. The `model/` container reads `useLocation` and `useNavigate`, then passes plain props to `ui/`.

```ts
// features/shell/domain/routes.ts (pure TS — zero React, zero router)
export const APP_ROUTES = {
  home: '/',
  projects: '/projects',
} as const;

export interface NavItem {
  id: string;
  label: string;
  href: string;
  isActive: boolean;
}

export function buildNavItems(pathname: string): NavItem[] {
  return [
    { id: 'home', label: 'Home', href: APP_ROUTES.home, isActive: pathname === '/' },
    {
      id: 'projects',
      label: 'Projects',
      href: APP_ROUTES.projects,
      isActive: pathname.startsWith(APP_ROUTES.projects),
    },
  ];
}
```

```tsx
// features/shell/ui/RootShellView.tsx (UI ONLY — zero router hooks)
import type { ReactNode } from 'react';
import type { NavItem } from '../domain/routes';

export interface RootShellViewProps {
  navItems: NavItem[];
  onNavigate: (href: string) => void;
  children: ReactNode;
}

export function RootShellView({ navItems, onNavigate, children }: RootShellViewProps) {
  return (
    <div className="min-h-screen bg-zinc-50 text-zinc-900">
      <nav aria-label="Primary navigation" className="flex gap-4 border-b bg-white p-4">
        {navItems.map((item) => (
          <a
            key={item.id}
            href={item.href}
            aria-current={item.isActive ? 'page' : undefined}
            className={item.isActive ? 'font-semibold text-blue-600' : 'text-zinc-600'}
            onClick={(e) => {
              if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
              e.preventDefault();
              onNavigate(item.href);
            }}
          >
            {item.label}
          </a>
        ))}
      </nav>
      <main className="p-6">{children}</main>
    </div>
  );
}
```

```tsx
// features/shell/model/RootContainer.tsx (thin container owning router hooks)
import { Outlet, useLocation, useNavigate } from 'react-router';
import { buildNavItems } from '../domain/routes';
import { RootShellView } from '../ui/RootShellView';

export function RootContainer() {
  const { pathname } = useLocation();
  const navigate = useNavigate();

  return (
    <RootShellView navItems={buildNavItems(pathname)} onNavigate={(href) => navigate(href)}>
      <Outlet />
    </RootShellView>
  );
}
```

### Example 3: Edge Case — Subpath Hosting (`basename`) & Router Variants

When deploying under a subpath (e.g., `https://example.com/app/`), configure both Vite's `base` and React Router's `basename`:

```tsx
// app/router.tsx
import { createBrowserRouter, createHashRouter, createMemoryRouter } from 'react-router';

// 1. Standard web app under /app subpath
export const browserRouter = createBrowserRouter(routes, { basename: '/app' });

// 2. Static host without SPA index.html fallback (URLs look like /#/projects)
export const hashRouter = createHashRouter(routes);

// 3. Vitest / Storybook / non-browser environments
export const memoryRouter = createMemoryRouter(routes, {
  initialEntries: ['/projects'],
});
```

### Example 4: Failure Mode & Fix — Creating Router Inside Component

```tsx
// ❌ BAD: Recreates router on every render, wiping navigation history and resetting state
function BrokenApp() {
  const router = createBrowserRouter([{ path: '/', element: <HomePage /> }]);
  return <RouterProvider router={router} />;
}

// ✅ GOOD: Router created once at module scope
const appRouter = createBrowserRouter([{ path: '/', element: <HomePage /> }]);

export function App() {
  return <RouterProvider router={appRouter} />;
}
```

### Example 5: Modern React 19 Pattern — Route-Level `<title>` & `<meta>`

React 19 natively hoists `<title>` and `<meta>` rendered anywhere in a route component into `<head>`, removing the need for `react-helmet-async` in SPAs:

```tsx
// features/projects/ui/ProjectsView.tsx
export function ProjectsView({ count }: { count: number }) {
  return (
    <>
      <title>{`Projects (${count}) — Workspace`}</title>
      <meta name="description" content="Manage active workspace projects." />
      <section>
        <h1>Projects ({count})</h1>
      </section>
    </>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useLocation` / `useNavigate` inside `ui/`** | Couples presentational components to React Router, requiring router providers in every unit test. | Keep router hooks in `model/` containers/view-models; pass plain `navItems` and `onNavigate` to `ui/`. |
| **Creating `createBrowserRouter` inside a component** | Every parent re-render instantiates a new router, resetting history and unmounting children. | Define the router once at module scope outside any React component. |
| **Leading slash on child route paths (`path: "/projects"`)** | Makes the child path absolute instead of relative to its parent route. | Omit the leading slash in `children`: use `path: "projects"`. |
| **Importing from `react-router-dom` in v7/v8** | `react-router-dom` is a legacy shim; all APIs are unified in `react-router`. | Import from `'react-router'` (and `RouterProvider` from `'react-router/dom'`). |
| **Missing SPA fallback on production host** | Direct refreshes on `/projects/42` hit the server for a non-existent file and return 404. | Configure Nginx `try_files $uri /index.html` or Netlify/Vercel rewrites to `index.html`. |
| **Relying on route declaration order** | React Router ranks routes by static/dynamic/splat specificity, not array order. | Understand specificity rules and reserve static words (`new`, `settings`) in slug validation. |

---

## 5. React Internals: Beneath the Abstraction

1. **External Store Subscription**: `createBrowserRouter` creates a framework-agnostic `@remix-run/router` state machine that listens to `window.addEventListener('popstate', ...)` and intercepts `pushState`/`replaceState`.
2. **Transition Lanes**: `RouterProvider` subscribes to router state updates and schedules route transitions inside React 19 `startTransition` (Transition Lane), keeping the current UI responsive while async loaders resolve.
3. **Context Propagation**: Matched route segments and params are stored in internal React Contexts (`RouteContext`, `LocationContext`), which `<Outlet />` reads to render the next depth in the tree.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking**: Importing from `react-router` in Vite 8 lets Rolldown drop unused SSR/Framework Mode code in Library Mode SPAs (~12 KB gzipped).
- **Route Code Splitting**: Attach `lazy: () => import('./route')` on route objects so heavy feature bundles only download when matched.
- **React Compiler 1.0**: Auto-memoizes `RootShellView` props and inline `onNavigate` callbacks in `RootContainer`, preventing unnecessary sidebar re-renders on child route swaps.

---

## 7. Accessibility (a11y) & Usability

- **Real Anchor Semantics**: Rendering `<a href={item.href}>` (or React Router's `<Link>`) preserves middle-click, open-in-new-tab, copy-link, and screen reader link lists.
- **`aria-current="page"`**: Mark the active navigation link with `aria-current="page"` so assistive technology announces the current location.
- **SPA Focus & Title**: Client-side navigation does not reset focus or announce page changes automatically; update `<title>` (React 19 native) and move focus to the main heading or skip target on route change.

---

## 8. Testing & Verification Patterns

Test `ui/` with **props only** (zero `MemoryRouter` needed) and test route wiring with `createMemoryRouter`:

```tsx
// features/shell/ui/RootShellView.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { RootShellView } from './RootShellView';

describe('RootShellView (props-only UI test)', () => {
  it('marks active item with aria-current="page" and calls onNavigate on click', async () => {
    const user = userEvent.setup();
    const onNavigate = vi.fn();

    render(
      <RootShellView
        navItems={[
          { id: 'home', label: 'Home', href: '/', isActive: false },
          { id: 'projects', label: 'Projects', href: '/projects', isActive: true },
        ]}
        onNavigate={onNavigate}
      >
        <p>Content</p>
      </RootShellView>
    );

    expect(screen.getByRole('link', { name: 'Projects' })).toHaveAttribute('aria-current', 'page');
    await user.click(screen.getByRole('link', { name: 'Home' }));
    expect(onNavigate).toHaveBeenCalledWith('/');
  });
});
```

Output:
```text
 ✓ src/scratch-routing/ui.test.tsx (1 test) 48ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | `<Switch>`, `<Route component={...}>`, `useHistory()` | Legacy; migrate to `Routes`/`createBrowserRouter` and `useNavigate()`. |
| **React 18 + RR v6.4+** | `createBrowserRouter` introduced; `react-router-dom` primary package | Adopt data routers (`loader`, `action`, `errorElement`). |
| **React 19.3 + RR v7/v8** | Unified `react-router` package; `RouterProvider` from `react-router/dom`; native `<title>`/`<meta>` | Replace `react-router-dom` imports with `react-router`; drop `react-helmet-async` for basic SPA head tags. |

---

## 10. Security & Hardening

- **No Sensitive Data in URLs**: Never put tokens, passwords, or PII in URLs—they leak into browser history, server access logs, and `Referer` headers.
- **SPA Fallback ≠ Auth**: Serving `index.html` for all routes means anyone can load your JS bundle; enforce authorization on every backend API endpoint.
- **External Links**: Always use `<a href="https://..." target="_blank" rel="noopener noreferrer">` for external destinations rather than router links.

---

## 11. Real-World Case Study

A multi-tenant SaaS dashboard started with `<BrowserRouter>` and `useLocation()` called directly inside 14 different `ui/` sidebar and header components. Unit tests required wrapping every UI component in `<MemoryRouter>`, and migrating to route loaders was blocked. By extracting `buildNavItems(pathname)` into `domain/`, moving `useLocation`/`useNavigate` into `RootContainer` (`model/`), and switching to `createBrowserRouter` at module scope, UI component tests dropped router boilerplate completely and route loaders were adopted incrementally.

---

## 12. Interview Q&A

<details><summary>1. Why does React Router match routes by specificity rather than array order?</summary>

Specificity-based ranking ensures static routes like `/projects/new` always win over dynamic routes like `/projects/:id` regardless of how routes are ordered in the config array, preventing subtle bugs when adding new routes.

</details>

<details><summary>2. What is the difference between `createBrowserRouter` and `BrowserRouter`?</summary>

`createBrowserRouter` creates a data router that runs `loader` and `action` functions, supports `errorElement`, `useNavigation`, `useBlocker`, and `<ScrollRestoration />`. `BrowserRouter` only performs declarative component matching and ignores all data APIs.

</details>

<details><summary>3. Why should `createBrowserRouter` never be called inside a React component?</summary>

Calling it during render creates a brand-new router instance on every re-render, resetting internal navigation state, discarding history subscriptions, and forcing child routes to remount.

</details>

<details><summary>4. Why does a direct browser refresh on `/projects/42` return 404 in production even when in-app links work?</summary>

In-app links use `history.pushState` on the client. A browser refresh sends a real HTTP `GET /projects/42` to the server, which must be configured with an SPA fallback to serve `index.html` for unknown paths.

</details>

<details><summary>5. Where do `useLocation` and `useNavigate` belong in a layered React architecture?</summary>

They belong in `model/` (view-model hooks or thin route containers). `ui/` components must remain router-agnostic and receive plain props (`navItems`, `onNavigate`) so they can be tested and reused without a router provider.

</details>

<details><summary>6. When would you choose `createHashRouter` over `createBrowserRouter`?</summary>

Use `createHashRouter` only when deploying to static hosting environments (like basic file servers or embedded webviews) where you cannot configure URL rewrites to `index.html`.

</details>

<details><summary>7. How does `createMemoryRouter` help with testing?</summary>

`createMemoryRouter` keeps the history stack in memory without touching `window.location`, allowing Vitest integration tests to pass `initialEntries: ['/projects/42']` and assert route container behavior deterministically.

</details>

<details><summary>8. What changed in React Router imports between v6 and v7/v8?</summary>

`react-router-dom` was merged into the single `react-router` package. Hooks and `createBrowserRouter` are imported from `'react-router'`, while DOM-specific `RouterProvider` is imported from `'react-router/dom'`.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Refactor a Router-Coupled Header to Layered `ui/` + `model/`</summary>

Extract `useLocation` out of a `<Header>` component so `<HeaderView>` only accepts `{ currentPath: string; onNavigate: (path: string) => void }`.

```tsx
// model/HeaderContainer.tsx
import { useLocation, useNavigate } from 'react-router';
import { HeaderView } from '../ui/HeaderView';

export function HeaderContainer() {
  const { pathname } = useLocation();
  const navigate = useNavigate();
  return <HeaderView currentPath={pathname} onNavigate={(p) => navigate(p)} />;
}

// ui/HeaderView.tsx
export function HeaderView({ currentPath, onNavigate }: { currentPath: string; onNavigate: (p: string) => void }) {
  return (
    <header className="flex gap-4 border-b p-4">
      <a
        href="/"
        aria-current={currentPath === '/' ? 'page' : undefined}
        onClick={(e) => { e.preventDefault(); onNavigate('/'); }}
      >
        Home
      </a>
    </header>
  );
}
```

</details>

<details><summary>Exercise 2 (Easy): Configure a Subpath Router with `basename`</summary>

Create a `createBrowserRouter` mounted at `/console` with an index route and a wildcard 404 fallback.

```tsx
import { createBrowserRouter } from 'react-router';

export const consoleRouter = createBrowserRouter(
  [
    { path: '/', element: <h1>Console Home</h1> },
    { path: '*', element: <h1>404 — Page Not Found</h1> },
  ],
  { basename: '/console' }
);
```

</details>

<details><summary>Exercise 3 (Medium): Build a Pure `domain/` Route Registry</summary>

Write a pure TypeScript `buildBreadcrumbs(pathname: string)` helper in `domain/` that maps `/projects/42` to `[{ label: 'Home', href: '/' }, { label: 'Projects', href: '/projects' }, { label: '42', href: '/projects/42' }]`.

```ts
// domain/breadcrumbs.ts
export interface Crumb {
  label: string;
  href: string;
}

export function buildBreadcrumbs(pathname: string): Crumb[] {
  const segments = pathname.split('/').filter(Boolean);
  const crumbs: Crumb[] = [{ label: 'Home', href: '/' }];
  let acc = '';
  for (const seg of segments) {
    acc += `/${seg}`;
    crumbs.push({ label: seg.charAt(0).toUpperCase() + seg.slice(1), href: acc });
  }
  return crumbs;
}
```

</details>

<details><summary>Exercise 4 (Medium): Write a Props-Only Vitest Test for `RootShellView`</summary>

Verify `RootShellView` renders children, sets `aria-current="page"` on the active link, and ignores `Ctrl+Click` so native new-tab behavior works.

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { RootShellView } from './RootShellView';

describe('RootShellView modifier clicks', () => {
  it('does not call onNavigate on ctrl+click', async () => {
    const user = userEvent.setup();
    const onNavigate = vi.fn();
    render(
      <RootShellView
        navItems={[{ id: 'home', label: 'Home', href: '/', isActive: true }]}
        onNavigate={onNavigate}
      >
        <div>Body</div>
      </RootShellView>
    );

    await user.keyboard('{Control>}');
    await user.click(screen.getByRole('link', { name: 'Home' }));
    await user.keyboard('{/Control}');
    expect(onNavigate).not.toHaveBeenCalled();
  });
});
```

</details>

<details><summary>Exercise 5 (Hard): Test Route Matching with `createMemoryRouter`</summary>

Write a Vitest integration test proving `/projects/new` matches `NewProjectView` rather than `ProjectDetailView` even when declared after `:projectId`.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createMemoryRouter, RouterProvider } from 'react-router';

describe('Route specificity', () => {
  it('prefers static /projects/new over dynamic /projects/:id', () => {
    const router = createMemoryRouter(
      [
        { path: 'projects/:id', element: <p>Detail</p> },
        { path: 'projects/new', element: <p>New Project</p> },
      ],
      { initialEntries: ['/projects/new'] }
    );
    render(<RouterProvider router={router} />);
    expect(screen.getByText('New Project')).toBeInTheDocument();
  });
});
```

</details>

<details><summary>Exercise 6 (Hard): Native React 19 Document Title Per Route</summary>

Create a `useDocumentTitle` or declarative `<title>` integration in `RootContainer` using route handles (`useMatches`) so any route with `handle: { title: 'Projects' }` updates `<title>` without `react-helmet-async`.

```tsx
// model/RootContainer.tsx
import { Outlet, useMatches } from 'react-router';

export function RootContainer() {
  const matches = useMatches();
  const activeTitle = [...matches]
    .reverse()
    .map((m) => (m.handle as { title?: string } | undefined)?.title)
    .find(Boolean);

  return (
    <>
      <title>{activeTitle ? `${activeTitle} — App` : 'App'}</title>
      <Outlet />
    </>
  );
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Nested Routes and Layouts →](./01-nested-routes-and-layouts.md)
