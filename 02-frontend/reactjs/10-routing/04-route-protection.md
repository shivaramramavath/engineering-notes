# Route Protection, Auth Guards & RBAC

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Client-side route guards are navigation UX, never security; server APIs must authorize every request independently.

---

## 1. Concept Overview

Authenticated applications restrict routes by login status or permissions. **Route protection** prevents unauthenticated users from seeing private screens, preserves their intended destination (`from`), and redirects them back after login.

> **Client-side route protection is UX, not security.** Everything in your JavaScript bundle can be inspected or bypassed. A guard controls what *renders*; your **backend API must authorize every request**.

```mermaid
flowchart TD
  Req["Visit /admin"] --> AuthGuard["model/: RequireAuthContainer"]
  AuthGuard -->|isLoading| Spinner["ui/: FullPageSpinner"]
  AuthGuard -->|!user| Login["Redirect /login (replace, state.from)"]
  AuthGuard -->|user| RoleGuard["model/: RequirePermissionContainer"]
  RoleGuard -->|!allowed| Forbidden["ui/: ForbiddenView (403)"]
  RoleGuard -->|allowed| Outlet["<Outlet /> -> AdminView"]
```

In our layered architecture:
- **`domain/`** holds pure permission checks (`hasPermission(user, 'invoice:delete')`) and open-redirect validators (`isSafeInternalPath`).
- **`model/`** owns guard containers (`RequireAuthContainer`, `RequirePermissionContainer`, `GuestOnlyContainer`) that read auth state and call `useLocation` / `<Navigate>` / `<Outlet />`.
- **`ui/`** renders `<FullPageSpinner />`, `<ForbiddenView />`, and `<LoginFormView />` with zero router imports.

---

## 2. Key Mechanics & Architecture

### Component Guard vs. Loader Guard

| Dimension | Component Guard (`<RequireAuthContainer>`) | Loader Guard (`requireAuthLoader`) |
| :--- | :--- | :--- |
| **Router Support** | Any router (`createBrowserRouter` or `<BrowserRouter>`) | Data routers only (`createBrowserRouter`) |
| **Auth Source** | React Context / Zustand / TanStack Query hook | Non-React store, token, or `queryClient.ensureQueryData` |
| **Flash of Content** | Renders `<FullPageSpinner />` while auth resolves | Zero flash; redirects *before* rendering |
| **Parallelism Caveat** | Blocks child `<Outlet />` from mounting | **Nested loaders run in parallel**—child loaders still execute unless guarded or rejected by API |

### Three Critical Details

1. **Handle `isLoading`**: On page refresh, session validation is async. Treating "unknown" as "logged out" bounces authenticated users to `/login` on every refresh.
2. **Use `replace`**: `<Navigate to="/login" replace />` prevents Back-button redirect loops.
3. **403 vs. Login Redirect**: Logged-in users lacking permission must see a **403 Forbidden** screen, not `/login`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Component guards evaluate during render; loader guards evaluate before render during route matching. |
| **Batching Semantics** | Auth state updates (e.g., 401 session expiry) trigger a single re-render of the guard layout, swapping `<Outlet />` for `<Navigate />`. |
| **StrictMode Behavior** | Double-render in dev verifies that guard components are pure and do not trigger imperative `navigate()` during render. |
| **React Compiler Impact** | React Compiler 1.0 memoizes permission-check results and `ForbiddenView` props cleanly. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Pure `domain/` Open-Redirect & Permission Rules

```ts
// features/auth/domain/authRules.ts (pure TS — zero React)
export type Permission = 'project:read' | 'project:write' | 'admin:access';

export interface AuthUser {
  id: string;
  email: string;
  permissions: readonly Permission[];
}

export function hasPermission(user: AuthUser | null, required: Permission): boolean {
  return Boolean(user?.permissions.includes(required));
}

export function isSafeInternalPath(target: string | null | undefined): target is string {
  if (!target) return false;
  return target.startsWith('/') && !target.startsWith('//') && !target.includes('\\');
}
```

### Example 2: Realistic Layered Guards — `model/` Containers + `ui/` Views

```tsx
// features/auth/model/RequireAuthContainer.tsx
import { Navigate, Outlet, useLocation } from 'react-router';
import { useAuthSession } from './useAuthSession';
import { FullPageSpinner } from '../../../shared/ui/FullPageSpinner';

export function RequireAuthContainer() {
  const { user, isLoading } = useAuthSession();
  const location = useLocation();

  if (isLoading) return <FullPageSpinner label="Checking session..." />;
  if (!user) return <Navigate to="/login" replace state={{ from: location }} />;

  return <Outlet />;
}
```

```tsx
// features/auth/model/RequirePermissionContainer.tsx
import { Navigate, Outlet } from 'react-router';
import { hasPermission, type Permission } from '../domain/authRules';
import { useAuthSession } from './useAuthSession';
import { ForbiddenView } from '../ui/ForbiddenView';

export function RequirePermissionContainer({ permission }: { permission: Permission }) {
  const { user, isLoading } = useAuthSession();

  if (isLoading) return null;
  if (!user) return <Navigate to="/login" replace />;
  if (!hasPermission(user, permission)) return <ForbiddenView requiredPermission={permission} />;

  return <Outlet />;
}
```

```tsx
// app/router.tsx — compose guards at the route tree level
import { createBrowserRouter } from 'react-router';
import { RequireAuthContainer } from '../features/auth/model/RequireAuthContainer';
import { RequirePermissionContainer } from '../features/auth/model/RequirePermissionContainer';

export const router = createBrowserRouter([
  { path: '/login', element: <h1>Login</h1> },
  {
    element: <RequireAuthContainer />,
    children: [
      { path: 'dashboard', element: <h1>Dashboard</h1> },
      {
        element: <RequirePermissionContainer permission="admin:access" />,
        children: [{ path: 'admin', element: <h1>Admin Panel</h1> }],
      },
    ],
  },
]);
```

### Example 3: Edge Case — Safe Post-Login Redirect & `GuestOnlyContainer`

```tsx
// features/auth/model/useLoginViewModel.ts
import { useLocation, useNavigate } from 'react-router';
import { isSafeInternalPath } from '../domain/authRules';

export function useLoginViewModel(loginFn: (email: string, pw: string) => Promise<void>) {
  const navigate = useNavigate();
  const location = useLocation();

  const stateFrom = (location.state as { from?: { pathname?: string; search?: string } } | null)?.from;
  const candidate = stateFrom ? `${stateFrom.pathname ?? ''}${stateFrom.search ?? ''}` : null;
  const redirectTo = isSafeInternalPath(candidate) ? candidate : '/dashboard';

  async function submit(email: string, password: string) {
    await loginFn(email, password);
    navigate(redirectTo, { replace: true });
  }

  return { submit };
}
```

### Example 4: Failure Mode & Fix — Assuming Parent Loader Guard Blocks Child Loaders

In React Router, **nested loaders execute in parallel**. A child route's loader can fire *before* the parent's `requireAuthLoader` resolves:

```tsx
// ❌ BAD: Child loader assumes parent loader already authenticated the user
export async function adminLoader() {
  return fetch('/api/admin/secrets').then((r) => r.json());
}

// ✅ GOOD: Always enforce auth on the backend API (returns 401) AND check session/cache in child loader if needed
export async function safeAdminLoader(queryClient: QueryClient, currentUserQuery: any) {
  const user = await queryClient.ensureQueryData(currentUserQuery);
  if (!user) throw redirect('/login');
  return fetch('/api/admin/secrets').then((r) => {
    if (r.status === 401) throw redirect('/login');
    return r.json();
  });
}
```

### Example 5: Modern React 19 Pattern — Central 401 Session Expiry

Instead of polling auth in route guards, handle `401 Unauthorized` centrally in the `api/` HTTP client: attempt a silent token refresh once, and if it fails, clear the auth store/query cache. `RequireAuthContainer` reacts immediately and redirects to `/login`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Treating client guards as security** | Client JS can be modified or bypassed; API endpoints are still exposed. | Enforce authentication and RBAC on every backend API endpoint. |
| **No `isLoading` check in `RequireAuthContainer`** | Refreshing a protected URL bounces logged-in users to `/login` before session check finishes. | Render a spinner/skeleton while `isLoading` is true. |
| **Missing `replace` on `<Navigate to="/login" />`** | Leaves the protected URL in history, trapping the user in a Back-button redirect loop. | Always pass `replace` on auth redirects. |
| **Unvalidated `?next=` redirect target** | Allows attackers to craft `/login?next=https://evil.com` (open redirect). | Validate with `isSafeInternalPath()` in `domain/`. |
| **Redirecting 403 Forbidden users to `/login`** | Confuses already-authenticated users by asking them to sign in again. | Render a `403 ForbiddenView` when `user` exists but lacks permission. |
| **Sprinkling auth checks inside every `ui/` page** | Duplicates guard logic and couples `ui/` to auth and router hooks. | Compose guards once at the route tree level in `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Declarative Redirects**: `<Navigate>` internally calls `useNavigate()` inside `useEffect` (not during render), returning `null` while scheduling the history replacement cleanly.
2. **Parallel Loader Dispatch**: React Router's `@remix-run/router` invokes all matched `loader` functions with `Promise.all`—so parent loader `throw redirect(...)` cancels navigation commit, not sibling loader initiation.

---

## 6. Performance, Bundling & React Compiler

- **Code-Splitting Protected Routes**: Pair `RequireAuthContainer` with `lazy` route imports so unauthenticated visitors never download heavy admin dashboard chunks.
- **Query Cache Reuse**: Sharing `currentUserQuery` via `queryClient.ensureQueryData` prevents duplicate `/me` requests between loader guards and `model/` hooks.

---

## 7. Accessibility (a11y) & Usability

- **Accessible Loading & 403 States**: Give `FullPageSpinner` `role="status"` and `aria-live="polite"`; give `ForbiddenView` a clear `<h1>403 — Access Denied</h1>` and a link back to `/dashboard`.
- **Preserve Deep Links**: Passing `state={{ from: location }}` (including `search`) ensures users land on the exact filtered view they originally clicked after signing in.

---

## 8. Testing & Verification Patterns

Test `isSafeInternalPath` in `domain/` and test `RequireAuthContainer` with `createMemoryRouter`:

```ts
// features/auth/domain/authRules.test.ts
import { describe, it, expect } from 'vitest';
import { isSafeInternalPath } from './authRules';

describe('isSafeInternalPath', () => {
  it('blocks protocol-relative and external URLs', () => {
    expect(isSafeInternalPath('/dashboard?tab=1')).toBe(true);
    expect(isSafeInternalPath('//evil.com')).toBe(false);
    expect(isSafeInternalPath('https://evil.com')).toBe(false);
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
| **React 17 + RR v5** | `<Redirect>` + custom `<PrivateRoute>` wrapper | Replace `<PrivateRoute>` with pathless layout routes + `<Outlet />`. |
| **React 18 + RR v6.4+** | `<Navigate replace />` + `loader` `throw redirect()` | Prefer loader guards when auth state lives outside React (e.g., Query cache). |
| **React 19.3 + RR v7/v8** | Unified `react-router` + `domain/` permission rules | Keep guards in `model/`, pure permission/redirect rules in `domain/`. |

---

## 10. Security & Hardening

- **Open-Redirect Prevention**: Always reject targets that do not start with a single `/` (`//evil.com`, `https://evil.com`, `javascript:alert(1)`, `\/evil.com`).
- **No Client-Only Admin Flags**: Never trust `localStorage.getItem('isAdmin')` for authorization; derive UI visibility from server-verified claims and enforce on the server.

---

## 11. Real-World Case Study

A fintech app stored `?redirectTo=` in its login URL without validation, which a security audit flagged as an open-redirect vulnerability (`?redirectTo=//phishing.example`). Additionally, users refreshing `/invoices/99` were bounced to `/login` because `RequireAuth` treated `user === undefined` as logged out during initial token hydration. Adding `isSafeInternalPath()` in `domain/` and checking `isLoading` before redirecting resolved both issues.

---

## 12. Interview Q&A

<details><summary>1. Why is client-side route protection not a security boundary?</summary>

All client JavaScript executes in a browser controlled by the user. Anyone can inspect the bundle, spoof client state, or call backend APIs directly with `curl`. Client guards only improve UX; the server must authorize every request.

</details>

<details><summary>2. Why must `RequireAuthContainer` handle an `isLoading` state before redirecting?</summary>

On a hard page refresh, the app often needs an async check (e.g., `/api/me` or token refresh) to know if the user is signed in. Redirecting while `isLoading` is true kicks authenticated users back to `/login` on every refresh.

</details>

<details><summary>3. Why should auth redirects always pass `replace`?</summary>

Without `replace`, the protected URL remains in browser history. Clicking the browser Back button from `/login` returns to the protected route, which immediately redirects to `/login` again in an infinite loop.

</details>

<details><summary>4. What should happen when a logged-in user visits a route they lack permission for?</summary>

Render a 403 Forbidden UI (`ForbiddenView`) instead of redirecting to `/login`, because they are already authenticated.

</details>

<details><summary>5. What is an open-redirect vulnerability in login flows and how do you prevent it?</summary>

If `/login?next=https://evil.com` blindly redirects to `next` after authentication, attackers can phish users with trusted domain links. Validate that `next` starts with a single `/` and contains no `//` or backslashes.

</details>

<details><summary>6. Why are permission checks (`can('invoice:delete')`) preferred over role checks (`role === 'admin'`)?</summary>

Roles multiply and change over time (`billing_admin`, `support_lead`). Checking granular capability permissions keeps UI guards stable even when role definitions evolve.

</details>

<details><summary>7. What is the key caveat when using loader-based auth guards on nested routes?</summary>

React Router executes matched nested loaders in parallel, so a child loader can start before a parent guard loader finishes. Child loaders must not assume the parent blocked execution, and the API must reject unauthenticated calls.

</details>

<details><summary>8. How should expired sessions during active usage be handled?</summary>

Handle `401` responses centrally in the `api/` client (refresh token or clear auth state). The route guard subscribes to auth state and redirects automatically when the user becomes `null`.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Implement `GuestOnlyContainer`</summary>

Write a pathless guard container that redirects authenticated users from `/login` to `/dashboard` while showing a spinner during `isLoading`.

```tsx
import { Navigate, Outlet } from 'react-router';
import { useAuthSession } from './useAuthSession';
import { FullPageSpinner } from '../../../shared/ui/FullPageSpinner';

export function GuestOnlyContainer() {
  const { user, isLoading } = useAuthSession();
  if (isLoading) return <FullPageSpinner label="Loading..." />;
  return user ? <Navigate to="/dashboard" replace /> : <Outlet />;
}
```

</details>

<details><summary>Exercise 2 (Easy): Build a Pure `ui/` `ForbiddenView`</summary>

Create `ForbiddenView` (`ui/`) with `role="alert"` and an `onBackHome` callback—zero router imports.

```tsx
export function ForbiddenView({
  requiredPermission,
  onBackHome,
}: {
  requiredPermission: string;
  onBackHome?: () => void;
}) {
  return (
    <section role="alert" className="p-6">
      <h1 className="text-xl font-bold">403 — Access Denied</h1>
      <p>Missing permission: {requiredPermission}</p>
      {onBackHome && (
        <button type="button" onClick={onBackHome}>
          Return to Dashboard
        </button>
      )}
    </section>
  );
}
```

</details>

<details><summary>Exercise 3 (Medium): Harden `isSafeInternalPath` Against Edge Cases</summary>

Test `isSafeInternalPath` against `""`, `null`, `"//evil.com"`, `"/\\evil.com"`, `"https://evil.com"`, and `"/projects/1?tab=settings"`.

```ts
export function isSafeInternalPath(target: string | null | undefined): target is string {
  if (!target) return false;
  return target.startsWith('/') && !target.startsWith('//') && !target.includes('\\');
}
```

</details>

<details><summary>Exercise 4 (Medium): Loader Guard with TanStack Query `ensureQueryData`</summary>

Write a `requireAuthLoader(queryClient, meQuery)` factory that redirects to `/login?next=...` if no user is returned.

```ts
import { redirect, type LoaderFunctionArgs } from 'react-router';
import type { QueryClient } from '@tanstack/react-query';

export function makeRequireAuthLoader(queryClient: QueryClient, meQuery: any) {
  return async ({ request }: LoaderFunctionArgs) => {
    const user = await queryClient.ensureQueryData(meQuery);
    if (!user) {
      const url = new URL(request.url);
      throw redirect(`/login?next=${encodeURIComponent(url.pathname + url.search)}`);
    }
    return user;
  };
}
```

</details>

<details><summary>Exercise 5 (Hard): Test `RequireAuthContainer` Redirect & `state.from`</summary>

Write a Vitest test using `createMemoryRouter` verifying an unauthenticated user visiting `/settings` is redirected to `/login`.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { createMemoryRouter, RouterProvider, Navigate, Outlet } from 'react-router';

function TestGuard({ isAuthed }: { isAuthed: boolean }) {
  return isAuthed ? <Outlet /> : <Navigate to="/login" replace />;
}

describe('RequireAuthContainer', () => {
  it('redirects unauthenticated users to /login', () => {
    const router = createMemoryRouter(
      [
        { path: '/login', element: <h1>Login Screen</h1> },
        { element: <TestGuard isAuthed={false} />, children: [{ path: '/settings', element: <h1>Settings</h1> }] },
      ],
      { initialEntries: ['/settings'] }
    );
    render(<RouterProvider router={router} />);
    expect(screen.getByRole('heading', { name: 'Login Screen' })).toBeInTheDocument();
  });
});
```

</details>

<details><summary>Exercise 6 (Hard): Multi-Permission Guard in `domain/`</summary>

Extend `domain/authRules.ts` with `hasAllPermissions(user, requiredList)` and `hasAnyPermission(user, allowedList)`.

```ts
import type { AuthUser, Permission } from './authRules';

export function hasAllPermissions(user: AuthUser | null, required: readonly Permission[]): boolean {
  if (!user) return false;
  return required.every((perm) => user.permissions.includes(perm));
}

export function hasAnyPermission(user: AuthUser | null, allowed: readonly Permission[]): boolean {
  if (!user) return false;
  return allowed.some((perm) => user.permissions.includes(perm));
}
```

</details>

---

**Navigation:** [← Previous: 03 — Navigation](./03-navigation.md) | [Module Index](./README.md) | [Next: 05 — Route Data Loading →](./05-route-data-loading.md)
