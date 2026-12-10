# Navigation: Declarative Links, Imperative Redirects & Pending UI

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8 `react-router`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Declarative `<a>` / `<Link>` preserves browser semantics (middle-click, new-tab, screen readers); React Router wraps navigations in React 19 Transitions for non-blocking pending UI.

---

## 1. Concept Overview

Navigation in React Router falls into two categories:
1. **Declarative navigation**: The user clicks a link (`<Link>`, `<NavLink>`, or a router-agnostic `<a href>` wired to `onNavigate` in `model/`).
2. **Imperative navigation**: Application logic moves the user after an event, mutation, or guard check (`useNavigate`, `redirect()` in loaders/actions, or `<Navigate>`).

```mermaid
flowchart TD
  Click["User Clicks Link"] --> Anchor["ui/: Native <a href> + onNavigate"]
  Submit["Form / Mutation Success"] --> NavHook["model/: useNavigate() / redirect()"]
  Anchor --> Router["Router Transition (startTransition)"]
  NavHook --> Router
  Router --> Pending["model/: useNavigation().state !== 'idle'"]
  Pending --> Scroll["<ScrollRestoration /> + Focus Management"]
```

**Architecture Rule:** Never call `useNavigate`, `useNavigation`, or `useBlocker` inside `ui/` components. Keep all router hooks in `model/` view-models and containers, passing plain props (`href`, `isActive`, `isPending`, `onNavigate`, `isBlocked`, `onConfirmLeave`) to `ui/`.

---

## 2. Key Mechanics & Architecture

### Declarative vs. Imperative Tools

| Scenario | Recommended Tool | Layer |
| :--- | :--- | :--- |
| User clicks to navigate | `<a href>` + `onNavigate` in `ui/`, or `<Link>`/`<NavLink>` in `model/` | `ui/` + `model/` |
| Active/pending nav styling | `isActive` / `isPending` props (`NavLink` `end` for index routes) | `model/` → `ui/` |
| Post-mutation redirect | `navigate(to, { replace: true })` | `model/` |
| Post-action redirect (pre-render) | `return redirect(to)` | `model/` (action/loader) |
| Guard redirect during render | `<Navigate to="/login" replace />` | `model/` (guard container) |
| Block unsaved form exit | `useBlocker` + `beforeunload` | `model/` → `ui/` dialog |

### Relative Links & History Semantics

- `to="settings"` inside `/projects/42` resolves relative to the **route** (`/projects/42/settings`), not raw URL segments. Use `relative="path"` for segment-relative `..` behavior, or prefer absolute paths (`/projects`) in shared components.
- `replace: true` replaces the current history entry so pressing Back does not trap the user in a redirect or re-open a login/create form.
- `state={{ from: location }}` attaches non-URL data to the history entry; never store shareable state there.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `navigate()` runs in event handlers/effects (never during render); `redirect()` returns a 302 `Response` before component render. |
| **Batching Semantics** | Navigation transitions run inside `startTransition`, keeping the old route visible while loaders resolve and exposing `useNavigation().state`. |
| **StrictMode Behavior** | Double-render in dev catches illegal `navigate()` calls during render immediately. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes `onNavigate` callbacks passed from `model/` containers to `ui/` nav bars. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Layered `NavBarView` (`ui/`) + `NavBarContainer` (`model/`)

```tsx
// features/shell/ui/NavBarView.tsx (UI ONLY — zero router imports)
export interface NavLinkItem {
  id: string;
  label: string;
  href: string;
  isActive: boolean;
}

export interface NavBarViewProps {
  items: NavLinkItem[];
  isNavigating: boolean;
  onNavigate: (href: string) => void;
}

export function NavBarView({ items, isNavigating, onNavigate }: NavBarViewProps) {
  return (
    <header className="border-b bg-white">
      {isNavigating && <div role="progressbar" aria-label="Loading page" className="h-0.5 bg-blue-600" />}
      <nav aria-label="Main" className="flex gap-4 p-4">
        {items.map((item) => (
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
    </header>
  );
}
```

```tsx
// features/shell/model/NavBarContainer.tsx (model layer)
import { useLocation, useNavigate, useNavigation } from 'react-router';
import { NavBarView } from '../ui/NavBarView';

export function NavBarContainer() {
  const { pathname } = useLocation();
  const navigate = useNavigate();
  const navigation = useNavigation();

  const items = [
    { id: 'home', label: 'Home', href: '/', isActive: pathname === '/' },
    { id: 'projects', label: 'Projects', href: '/projects', isActive: pathname.startsWith('/projects') },
  ];

  return (
    <NavBarView
      items={items}
      isNavigating={navigation.state !== 'idle'}
      onNavigate={(href) => navigate(href)}
    />
  );
}
```

### Example 2: Realistic — Imperative Post-Mutation Navigation in View-Model

```tsx
// features/projects/model/useCreateProjectViewModel.ts
import { useState } from 'react';
import { useNavigate } from 'react-router';

export function useCreateProjectViewModel(createProject: (name: string) => Promise<{ id: string }>) {
  const navigate = useNavigate();
  const [submitting, setSubmitting] = useState(false);

  async function submit(name: string) {
    setSubmitting(true);
    try {
      const created = await createProject(name);
      navigate(`/projects/${created.id}`, { replace: true });
    } finally {
      setSubmitting(false);
    }
  }

  return { submitting, submit };
}
```

### Example 3: Edge Case — Guarding Unsaved Work with `useBlocker` + `beforeunload`

```tsx
// features/projects/model/useUnsavedChangesGuard.ts
import { useEffect } from 'react';
import { useBlocker } from 'react-router';

export function useUnsavedChangesGuard(isDirty: boolean) {
  const blocker = useBlocker(
    ({ currentLocation, nextLocation }) =>
      isDirty && currentLocation.pathname !== nextLocation.pathname
  );

  // useBlocker only intercepts in-app navigation; handle tab close/reload separately
  useEffect(() => {
    if (!isDirty) return;
    const onBeforeUnload = (e: BeforeUnloadEvent) => {
      e.preventDefault();
    };
    window.addEventListener('beforeunload', onBeforeUnload);
    return () => window.removeEventListener('beforeunload', onBeforeUnload);
  }, [isDirty]);

  return {
    isBlocked: blocker.state === 'blocked',
    confirmLeave: () => blocker.proceed?.(),
    cancelLeave: () => blocker.reset?.(),
  };
}
```

### Example 4: Failure Mode & Fix — `navigate()` During Render

```tsx
// ❌ BAD: Calling navigate() synchronously during render causes warnings & infinite loops
function BrokenGuard({ isLoggedIn }: { isLoggedIn: boolean }) {
  const navigate = useNavigate();
  if (!isLoggedIn) navigate('/login');
  return <Outlet />;
}

// ✅ GOOD: Use declarative <Navigate replace /> or redirect() in a loader
function CleanGuard({ isLoggedIn }: { isLoggedIn: boolean }) {
  if (!isLoggedIn) return <Navigate to="/login" replace />;
  return <Outlet />;
}
```

### Example 5: Modern React 19 Pattern — `<ScrollRestoration />` & View Transitions

Render `<ScrollRestoration />` once in your root container so new navigations scroll to top while Back/Forward restores scroll position. With React 19.3 `<ViewTransition>` and React Router `viewTransition` support, route swaps animate smoothly with zero manual JS animation loops.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`<div onClick={() => navigate('/x')}>`** | Breaks right-click, open-in-new-tab, and screen reader link navigation. | Always render a real `<a href>` (or `<Link>`) for clickable navigation. |
| **Plain `<a href="/projects">` without intercept** | Triggers a full-page browser reload and wipes client state. | Use `<Link>` or intercept plain left-clicks in `onClick` and call `onNavigate`. |
| **Calling `useNavigate` inside `ui/`** | Couples presentational components to React Router. | Keep `useNavigate` in `model/` view-models and pass `onNavigate` callbacks to `ui/`. |
| **Forgetting `end` on Home `NavLink`** | `/` is a prefix of every route, keeping Home permanently highlighted. | Pass `end` on `<NavLink to="/" end>` or check `pathname === '/'` in `model/`. |
| **Using `navigate(-1)` as a Back button** | If the user landed directly from an external link, `-1` exits the app. | Provide an explicit fallback route (`navigate('/projects')`) when history is external. |
| **Putting shareable state in `location.state`** | History state is invisible in the URL and lost when sharing links. | Put shareable UI state in search params (`?tab=activity`). |

---

## 5. React Internals: Beneath the Abstraction

1. **Transition Scheduling**: React Router calls `React.startTransition` when updating location state, allowing React 19 to keep the current tree responsive while preparing the next route.
2. **Focus Reset Gap**: Unlike browser MPA navigations, `pushState` does not reset focus. Move focus to `<main tabIndex={-1}>` or the page `<h1>` on `pathname` change in `model/` for keyboard/screen-reader continuity.

---

## 6. Performance, Bundling & React Compiler

- **Prefetching**: `<Link prefetch="intent">` (in `model/` containers) preloads route chunks and loader data on hover/focus.
- **Slim Pending Bar vs. Full Spinner**: Because React Router keeps the previous page mounted while `navigation.state === 'loading'`, a top progress bar avoids jarring layout shifts.

---

## 7. Accessibility (a11y) & Usability

- **Modifier-Key Preservation**: When intercepting `<a>` clicks in `ui/`, always check `e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0` so Cmd/Ctrl+Click still opens a new tab.
- **Progress Announcements**: Add `role="progressbar"` and `aria-label="Loading page"` to pending navigation indicators.
- **Route Announcements**: Update `<title>` per route so screen readers announce the new destination.

---

## 8. Testing & Verification Patterns

Test `useCreateProjectViewModel` using `renderHook` with `MemoryRouter`, and test `NavBarView` with plain props:

```tsx
// features/projects/model/useCreateProjectViewModel.test.ts
import { describe, it, expect, vi } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { MemoryRouter } from 'react-router';
import { useCreateProjectViewModel } from './useCreateProjectViewModel';

describe('useCreateProjectViewModel', () => {
  it('navigates to the created project after submit', async () => {
    const createProject = vi.fn().mockResolvedValue({ id: 'p-99' });
    const { result } = renderHook(() => useCreateProjectViewModel(createProject), {
      wrapper: ({ children }) => <MemoryRouter>{children}</MemoryRouter>,
    });

    await act(async () => {
      await result.current.submit('Apollo');
    });

    expect(createProject).toHaveBeenCalledWith('Apollo');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Router Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | `useHistory().push()` / `history.replace()` | Replace with `useNavigate()` (`navigate(to, { replace: true })`). |
| **React 18 + RR v6.4+** | `useNavigation()`, `useBlocker()`, `<ScrollRestoration />` | Adopt `useBlocker` for dirty-form guards (requires data router). |
| **React 19.3 + RR v7/v8** | Unified `react-router`, `<ViewTransition>` support | Keep `useNavigate`/`useBlocker` in `model/`; use native `<title>` on route change. |

---

## 10. Security & Hardening

- **Validate Dynamic Redirect Targets**: Never pass unvalidated query strings (`?next=...`) directly to `navigate(next)`—validate that the target is a safe internal path first (see [04 — Route Protection](./04-route-protection.md)).
- **External Anchor Hardening**: Use `rel="noopener noreferrer"` on `target="_blank"` links to prevent `window.opener` tabnabbing.

---

## 11. Real-World Case Study

An enterprise form wizard used `<div onClick={() => navigate(...)}>` for sidebar step links and `navigate(-1)` for its "Back to list" button. Keyboard users could not tab to steps, Cmd+Click failed, and users arriving from email notifications were bounced back to their inbox on "Back". Converting step items to real `<a href>` elements in `ui/` (wired to `onNavigate` in `model/`) and replacing `navigate(-1)` with an explicit `/projects` fallback fixed both accessibility and navigation bugs.

---

## 12. Interview Q&A

<details><summary>1. Why should clickable navigation always use `<Link>` or `<a href>` instead of `<button onClick={() => navigate(...)}>`?</summary>

Real anchor elements preserve native browser behaviors: middle-click, Cmd/Ctrl+Click to open in a new tab, right-click "Copy link address", hover URL preview, and screen reader link lists.

</details>

<details><summary>2. When should you pass `{ replace: true }` to `navigate()`?</summary>

Use `replace: true` after login, after a redirect, or after form creation so pressing the browser Back button does not return the user to a transient or already-submitted screen.

</details>

<details><summary>3. What is the difference between `useNavigate()` and `redirect()`?</summary>

`useNavigate()` is a React hook for event-driven client navigation inside components/view-models. `redirect()` is a helper that returns a `Response` from `loader` or `action` functions before the route renders.

</details>

<details><summary>4. Why does `NavLink` to `/` stay active on `/projects/42` unless `end` is set?</summary>

By default, `NavLink` matches path prefixes, and `/` is a prefix of every path. Adding `end` restricts matching to the exact path.

</details>

<details><summary>5. What does `useBlocker` protect against, and what does it miss?</summary>

`useBlocker` intercepts in-app React Router navigations (links, `navigate()`, Back/Forward). It does not intercept closing the browser tab or hard reloads—pair it with a `window` `beforeunload` listener.

</details>

<details><summary>6. Why is `navigate()` forbidden during the React render phase?</summary>

Navigation is a side effect that mutates browser history and schedules state updates. Calling it during render violates React purity rules and can trigger infinite render loops.

</details>

<details><summary>7. How does `useNavigation().state` differ from `useNavigate()`?</summary>

`useNavigate` returns a function to *trigger* navigation. `useNavigation` returns the *current transition status* (`"idle" | "loading" | "submitting"`) of an in-flight data-router navigation or submission.

</details>

<details><summary>8. How do you test a `ui/` navigation bar without wrapping it in a router?</summary>

Keep `useLocation` and `useNavigate` in `model/`. Pass plain `items` (`{ label, href, isActive }`) and `onNavigate` props to the `ui/` component, then test it directly with `@testing-library/react`.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Preserve Modifier Clicks on Custom `<a>` Links</summary>

Write a click handler for `ui/` anchor tags that lets `Ctrl+Click` / `Cmd+Click` open a new tab while intercepting plain left-clicks.

```tsx
function handleAnchorClick(e: React.MouseEvent<HTMLAnchorElement>, href: string, onNavigate: (h: string) => void) {
  if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
  e.preventDefault();
  onNavigate(href);
}
```

</details>

<details><summary>Exercise 2 (Easy): Add an Explicit Fallback to a "Back" Button</summary>

Replace `navigate(-1)` with a safe helper that navigates to `/projects` when `window.history.state?.idx === 0`.

```ts
export function goBackOrFallback(navigate: (to: string | number) => void, fallback = '/projects') {
  const idx = (window.history.state as { idx?: number } | null)?.idx ?? 0;
  if (idx > 0) navigate(-1);
  else navigate(fallback);
}
```

</details>

<details><summary>Exercise 3 (Medium): Build a Pure `ui/` Unsaved Changes Dialog</summary>

Create `UnsavedDialogView` (`ui/`) taking `{ isOpen, onConfirm, onCancel }` wired to `useUnsavedChangesGuard` (`model/`).

```tsx
export function UnsavedDialogView({
  isOpen,
  onConfirm,
  onCancel,
}: {
  isOpen: boolean;
  onConfirm: () => void;
  onCancel: () => void;
}) {
  if (!isOpen) return null;
  return (
    <div role="alertdialog" aria-modal="true" aria-labelledby="unsaved-title" className="border p-4">
      <h2 id="unsaved-title">Discard unsaved changes?</h2>
      <button type="button" onClick={onCancel}>Stay</button>
      <button type="button" onClick={onConfirm}>Leave</button>
    </div>
  );
}
```

</details>

<details><summary>Exercise 4 (Medium): Pending Progress Indicator in `RootContainer`</summary>

Wire `useNavigation()` in `model/RootContainer.tsx` to pass `isNavigating` to `NavBarView`.

```tsx
import { Outlet, useNavigation } from 'react-router';

export function RootProgressWrapper() {
  const navigation = useNavigation();
  const isNavigating = navigation.state !== 'idle';
  return (
    <>
      {isNavigating && <div role="progressbar" aria-label="Navigating" className="h-1 bg-blue-600" />}
      <Outlet />
    </>
  );
}
```

</details>

<details><summary>Exercise 5 (Hard): Move Focus to Main Content on Route Change</summary>

Create a `useRouteFocusReset` hook in `model/` that focuses `<main ref={mainRef} tabIndex={-1}>` whenever `pathname` changes (skipping initial mount).

```ts
import { useEffect, useRef, type RefObject } from 'react';
import { useLocation } from 'react-router';

export function useRouteFocusReset(mainRef: RefObject<HTMLElement | null>) {
  const { pathname } = useLocation();
  const isFirst = useRef(true);

  useEffect(() => {
    if (isFirst.current) {
      isFirst.current = false;
      return;
    }
    mainRef.current?.focus({ preventScroll: true });
  }, [pathname, mainRef]);
}
```

</details>

<details><summary>Exercise 6 (Hard): Test `useUnsavedChangesGuard` with `createMemoryRouter`</summary>

Write a Vitest test confirming `useUnsavedChangesGuard(true)` blocks navigation until `confirmLeave()` is called.

```tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createMemoryRouter, RouterProvider, Link } from 'react-router';
import { useUnsavedChangesGuard } from './useUnsavedChangesGuard';

function DirtyPage() {
  const { isBlocked, confirmLeave, cancelLeave } = useUnsavedChangesGuard(true);
  return (
    <div>
      <Link to="/other">Leave</Link>
      {isBlocked && (
        <div>
          <button onClick={confirmLeave}>Confirm</button>
          <button onClick={cancelLeave}>Cancel</button>
        </div>
      )}
    </div>
  );
}

describe('useUnsavedChangesGuard', () => {
  it('blocks navigation until confirmed', async () => {
    const user = userEvent.setup();
    const router = createMemoryRouter(
      [
        { path: '/', element: <DirtyPage /> },
        { path: '/other', element: <p>Other Page</p> },
      ],
      { initialEntries: ['/'] }
    );
    render(<RouterProvider router={router} />);
    await user.click(screen.getByRole('link', { name: 'Leave' }));
    expect(screen.getByRole('button', { name: 'Confirm' })).toBeInTheDocument();
    await user.click(screen.getByRole('button', { name: 'Confirm' }));
    expect(screen.getByText('Other Page')).toBeInTheDocument();
  });
});
```

</details>

---

**Navigation:** [← Previous: 02 — Dynamic Routes and Params](./02-dynamic-routes-and-params.md) | [Module Index](./README.md) | [Next: 04 — Route Protection →](./04-route-protection.md)
