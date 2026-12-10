# React Router v8 & URL State Cheatsheet

> **Version baseline:** `react-router` v8.5.3 (unified package) | `@tanstack/react-router` v1.171.x | `nuqs` v2.10.3 | **Layer:** `app/` & `model/` (NEVER `ui/`)

---

## 1. Unified `react-router` v8 Route Configuration

React Router v7/v8 consolidates `react-router-dom` into the single `react-router` package (supporting both Library Mode and Framework Mode).

```tsx
import { createBrowserRouter, RouterProvider } from 'react-router';

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <RouteErrorPage />,
    children: [
      { index: true, element: <HomePage /> },
      {
        path: 'projects/:projectId',
        loader: async ({ params }) => {
          const res = await fetch(`/api/projects/${params.projectId}`);
          if (!res.ok) throw new Response('Not Found', { status: 404 });
          return res.json();
        },
        action: async ({ request, params }) => {
          const formData = await request.formData();
          return { ok: true, id: params.projectId, name: formData.get('name') };
        },
        element: <ProjectContainer />,
      },
    ],
  },
]);

export function AppRouter() {
  return <RouterProvider router={router} />;
}
```

---

## 2. Navigation & Data Hooks

| Hook | Usage | Purpose |
| :--- | :--- | :--- |
| `useNavigate()` | `const navigate = useNavigate(); navigate('/dashboard');` | Programmatic navigation (keep in `model/`) |
| `useParams()` | `const { projectId } = useParams<'projectId'>();` | Read dynamic route segments |
| `useSearchParams()` | `const [params, setParams] = useSearchParams();` | Read/write query strings (`?status=open`) |
| `useLoaderData()` | `const data = useLoaderData<Project>();` | Access loader return value |
| `useActionData()` | `const result = useActionData<ActionResult>();` | Access action return value / errors |
| `useNavigation()` | `const { state } = useNavigation();` | Global `'idle' \| 'loading' \| 'submitting'` state |

---

## 3. Declarative Links & Active Styling

```tsx
import { NavLink } from 'react-router';

export function SidebarLink({ to, label }: { to: string; label: string }) {
  return (
    <NavLink
      to={to}
      className={({ isActive, isPending }) =>
        isActive ? 'font-semibold text-sky-600' : isPending ? 'opacity-60' : 'text-slate-600'
      }
    >
      {label}
    </NavLink>
  );
}
```

---

## 4. Type-Safe URL Search Params with `nuqs` v2.10

```tsx
// state/useProjectFilters.ts
import { parseAsInteger, parseAsString, useQueryStates } from 'nuqs';

export function useProjectFilters() {
  return useQueryStates({
    q: parseAsString.withDefault(''),
    page: parseAsInteger.withDefault(1),
  });
}
```

---

## 5. TanStack Router v1.171 Quick Compare

```tsx
// File-based route with Zod search validation + TanStack Query prefetch
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

const searchSchema = z.object({ page: z.number().int().min(1).catch(1) });

export const Route = createFileRoute('/projects/')({
  validateSearch: searchSchema,
  loader: ({ context: { queryClient }, deps }) =>
    queryClient.ensureQueryData(projectQueries.list(deps)),
});
```

---

## 6. Layer Rule: Keep Router Hooks Out of `ui/`

- **Forbidden in `ui/`:** `useNavigate`, `useParams`, `useSearchParams`, `useLoaderData`.
- **Clean pattern:** `model/ProjectContainer.tsx` reads `useParams()` / `useNavigate()`, passes `projectId` to `useProjectViewModel(projectId)`, and renders `<ProjectView project={vm.project} onBack={vm.goBack} />`.

---

**Navigation:** [← Previous: TypeScript with React](./02-typescript-react.md) | [Module Index](./README.md) | [Next: TanStack Query v5 →](./04-tanstack-query.md)
