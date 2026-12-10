# React Router (`react-router`)

- **Category**: Routing
- **Package**: `react-router` (unified package in v7/v8 — replaces `react-router-dom`)
- **Version tested**: `8.5.3` (v7/v8 unified architecture; verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `model/` | `app/` (never in `ui/` except `Link` or injected nav callbacks)

---

## 1. Purpose & When to Use (and Not Use)

React Router v7/v8 unifies `react-router` and Remix into a single `react-router` package supporting two modes: **Library Mode** (client-side SPA with `createBrowserRouter` + `RouterProvider` or `<BrowserRouter>`) and **Framework Mode** (Vite-powered SSR/SSG/RSC with typed route modules, `loader`s, and `action`s). React Router v8 requires **React 19.2.7+** and **Node 22.22+**.

**Use `react-router` when:**
- You need nested layouts (`<Outlet />`), route-level data loaders/actions, or fullstack SSR/streaming in Framework Mode.
- You are upgrading an existing React Router v6/v7 SPA to v8.

**Do NOT use `react-router` when:**
- You want compile-time, end-to-end type-safe search params and path params across every `<Link>` — consider `@tanstack/react-router`.
- You are tempted to call `useNavigate()`, `useParams()`, or `useLoaderData()` inside a `ui/` component — keep router hooks in `model/` or route containers and pass plain strings/callbacks into `ui/`.

---

## 2. Installation & Setup

In v7 and v8, install `react-router` directly (do **not** install `react-router-dom` for new projects):

```bash
npm install react-router
```

Requirements for React Router v8.5+:
- `react` and `react-dom` `>= 19.2.7`
- `node` `>= 22.22`

---

## 3. Minimal Layered Example

Keep route definitions, loaders, and router hooks (`useLoaderData`, `useNavigate`, `useParams`) in `app/` or `model/`, while `ui/` stays pure and testable with plain props:

```ts
// features/users/api/userRoutesApi.ts
export interface UserProfile {
  id: string;
  name: string;
  role: string;
}

export interface UserApiClient {
  getById(userId: string, signal?: AbortSignal): Promise<UserProfile>;
}
```

```tsx
// features/users/ui/UserProfileView.tsx
// Presentational UI ONLY — zero react-router imports
export interface UserProfileViewProps {
  userId: string;
  name: string;
  role: string;
  onBackToList: () => void;
}

export function UserProfileView({ userId, name, role, onBackToList }: UserProfileViewProps) {
  return (
    <section className="rounded-xl border p-6">
      <h2 className="text-xl font-bold">{name}</h2>
      <p className="text-sm text-slate-600">
        ID: {userId} · Role: {role}
      </p>
      <button type="button" onClick={onBackToList} className="mt-4 rounded border px-3 py-1.5 text-sm">
        Back to Users
      </button>
    </section>
  );
}
```

```tsx
// features/users/model/UserProfileRoute.tsx
// Thin route container in model/ — bridges react-router hooks to pure ui/
import { useLoaderData, useNavigate, useParams } from 'react-router';
import type { UserProfile } from '../api/userRoutesApi';
import { UserProfileView } from '../ui/UserProfileView';

export function UserProfileRoute() {
  const user = useLoaderData() as UserProfile;
  const { userId = user.id } = useParams();
  const navigate = useNavigate();

  return (
    <UserProfileView
      userId={userId}
      name={user.name}
      role={user.role}
      onBackToList={() => navigate('/users')}
    />
  );
}
```

```tsx
// app/router.tsx
import { createBrowserRouter, Link, Outlet } from 'react-router';
import { UserProfileRoute } from '../features/users/model/UserProfileRoute';

function RootLayout() {
  return (
    <div>
      <nav className="flex gap-4 border-b p-4">
        <Link to="/" className="font-semibold text-blue-600">Home</Link>
        <Link to="/users/1" className="text-blue-600">User 1</Link>
      </nav>
      <main className="p-4">
        <Outlet />
      </main>
    </div>
  );
}

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <h1>Home</h1> },
      {
        path: 'users/:userId',
        loader: async ({ params, request }) => {
          const res = await fetch(`/api/users/${params.userId}`, { signal: request.signal });
          if (!res.ok) throw new Response('Not Found', { status: 404 });
          return res.json();
        },
        element: <UserProfileRoute />,
      },
      { path: '*', element: <p>Page not found</p> },
    ],
  },
]);
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `createBrowserRouter(routes)` | Creates Data Router instance | `app/` | Enables `loader`, `action`, and `errorElement` |
| `<RouterProvider router={router} />` | Mounts router in `App` | `app/` | Replaces `<BrowserRouter>` for data-router features |
| `<Outlet />` | Renders matched child route | `app/` / `ui/` | Keeps parent layout mounted across child transitions |
| `<Link>` / `<NavLink>` | Client-side navigation | `app/` / `shared/ui/` | Supports `viewTransition` prop for native View Transitions |
| `useNavigate()` | Imperative navigation | `model/` | Never call inside `ui/` |
| `useParams()` / `useSearchParams()` | Reads path & query params | `model/` | Consider `nuqs` for typed search params |
| `useLoaderData()` | Reads route `loader` result | `model/` | Pair with `ensureQueryData` when using TanStack Query |

---

## 5. Gotchas & Common Mistakes

- **Installing `react-router-dom` in v7/v8:** `react-router-dom` is legacy; v7 and v8 consolidate everything into `react-router`.
- **Using `window.location.href` for internal links:** Triggers a full browser reload and wipes client memory state. Use `<Link>` or `useNavigate()`.
- **Fetching route data in `useEffect` instead of `loader` + `ensureQueryData`:** Creates request waterfalls (download JS -> render -> fetch).
- **Calling `useNavigate()` or `useParams()` in `ui/`:** Makes presentational components impossible to render in Storybook or Vitest without a `MemoryRouter`.

---

## 6. Layer Fit & Replaceability

React Router belongs in **`app/`** (route tree, `<RouterProvider>`) and **`model/`** (`useNavigate`, `useParams`, `useLoaderData` inside route containers / view-model hooks). `ui/` components receive plain values and `onNavigate`/`onBack` callbacks. This makes it straightforward to test `ui/` without a router or migrate between React Router and TanStack Router at the `app/` + `model/` boundary.

---

## 7. Official Links & Further Reading

- [Official Docs (reactrouter.com)](https://reactrouter.com/)
- Deep dive in this track: [Routing](../10-routing/README.md) & [Frontend Architecture](../20-frontend-architecture/README.md)
