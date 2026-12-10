# Integration Testing

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Testing Library 16.3, MSW v2
- **Bundle / compiler notes**: Integration tests (`*.integration.test.tsx`) exercise the full compiled feature tree (container + `model/` + `ui/`) while Vite excludes them from production builds.

---

## 1. Concept Overview

An **integration test** mounts a thin feature **Container** (or route tree) with its real providers—`QueryClientProvider`, `MemoryRouter` / `createMemoryRouter`, Zustand stores, `model/` view-models, and `ui/` components—and drives it like a user, faking **only the network** via MSW v2.

Why integration tests are the centerpiece of the Testing Trophy: `ui/` unit tests verify presentation, `model/` `renderHook` tests verify view-model logic, and `domain/` tests verify pure rules—but **container integration tests verify the seams** where they connect (query invalidation after mutation, route redirects, error banners, and form-to-API wiring).

```mermaid
flowchart LR
    User["userEvent"] --> Container["Feature Container"]
    Container --> Model["model/ View-Model"]
    Model --> Query["TanStack Query v5 + Router v8"]
    Query --> Api["api/ Client"]
    Api --> MSW["MSW v2 (Fake Network)"]
```

---

## 2. Key Mechanics & Architecture

### What Stays Real vs What Is Faked

- **Real**: `ui/` components, `model/` view-models, `state/` stores, `domain/` schemas, `api/` HTTP client, TanStack Query v5 (`gcTime: Infinity`, `retry: false`), and React Router v8 (`createMemoryRouter`).
- **Fake**: HTTP transport (MSW v2 stateful handlers), clock (`vi.useFakeTimers` if needed), and `jsdom` browser stubs.

### Technical Characteristics Table

| Characteristic | Details in React 19.3 + TanStack Query v5 + RTL 16.3 |
| :--- | :--- |
| **Execution Phase** | Renders full feature subtree into `jsdom`; async queries/mutations resolve through MSW and commit to React 19 root. |
| **Batching Semantics** | Query cache updates and React 19 Transitions batch cleanly; `findBy*` waits for settled DOM states. |
| **StrictMode Behavior** | Fresh `QueryClient` per test prevents cross-test cache pollution; `retry: false` surfaces errors immediately instead of waiting on exponential backoff. |
| **React Compiler Impact** | Compiled containers and `ui/` children behave identically; integration tests remain decoupled from memoization internals. |

---

## 3. Real-World Code Examples

### Basic: `renderApp` Helper with Fresh Providers

```tsx
// src/test/render-app.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { render } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { createMemoryRouter, RouterProvider } from "react-router";
import { routes } from "@/routes";

export function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: Infinity },
      mutations: { retry: false },
    },
  });
}

export function renderApp({ route = "/" }: { route?: string } = {}) {
  const queryClient = createTestQueryClient();
  const router = createMemoryRouter(routes, { initialEntries: [route] });
  const user = userEvent.setup();

  render(
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>,
  );

  return { user, router, queryClient };
}
```

### Realistic: Complete Create-and-List Container Flow

```tsx
// features/projects/projects.integration.test.tsx
import { screen, waitFor, within } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { renderApp } from "@/test/render-app";

describe("Projects feature integration", () => {
  it("lists projects, validates form, creates a project, and refreshes list", async () => {
    const { user } = renderApp({ route: "/projects" });

    expect(await screen.findByRole("row", { name: /roadmap/i })).toBeInTheDocument();

    await user.click(screen.getByRole("button", { name: /new project/i }));
    const dialog = await screen.findByRole("dialog", { name: /new project/i });

    await user.click(within(dialog).getByRole("button", { name: /create/i }));
    expect(await within(dialog).findByText(/name is required/i)).toBeInTheDocument();

    await user.type(within(dialog).getByLabelText(/name/i), "Launch plan");
    await user.click(within(dialog).getByRole("button", { name: /create/i }));

    await waitFor(() => expect(screen.queryByRole("dialog")).not.toBeInTheDocument());
    expect(await screen.findByRole("row", { name: /launch plan/i })).toBeInTheDocument();
  });
});
```

```text
Output:
 ✓ features/projects/projects.integration.test.tsx (1 test) 94ms
```

### Edge Case: Unhappy Path & Server Recovery (Retry)

```tsx
import { http, HttpResponse } from "msw";
import { screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { server } from "@/test/server";
import { renderApp } from "@/test/render-app";

it("recovers when user retries after a 500 error", async () => {
  server.use(http.get("/api/projects", () => new HttpResponse(null, { status: 500 })));
  const { user } = renderApp({ route: "/projects" });

  expect(await screen.findByRole("alert")).toBeInTheDocument();

  server.resetHandlers();
  await user.click(screen.getByRole("button", { name: /try again/i }));
  expect(await screen.findByRole("row", { name: /roadmap/i })).toBeInTheDocument();
});
```

### Failure Mode & Fix: Shared `QueryClient` Leaking Between Tests

```tsx
// Bad: module-level singleton QueryClient leaks cached data from test 1 into test 2
// const sharedClient = new QueryClient();

// Good: createTestQueryClient() inside renderApp() per test
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mocking `useProjectsViewModel` inside an integration test | Turns an integration test into a disconnected unit test | Keep `model/`, `state/`, and `api/` real; fake only HTTP with MSW |
| Duplicating route definitions inside test files | Test routes drift from production `routes` | Export `routes` (or `createRoutes(queryClient)`) and reuse in `renderApp` |
| Sharing a `QueryClient` or Zustand store across tests | Causes order-dependent passes/failures | Create a fresh `QueryClient` and reset stores/`localStorage` per test |
| Logging in via UI before every integration test | Slows down every test and couples to login UI | Seed auth handler (`GET /api/auth/me`) in MSW; keep one dedicated login test |
| Testing 20 validation permutations in integration tests | Slow DOM/provider overhead for pure logic | Test validation rules in `domain/` pure Vitest; test 1–2 wiring cases here |
| Asserting on `queryClient.getQueryData(...)` | Couples test to internal cache keys | Assert on visible DOM (`findByRole`, `findByText`) |

---

## 5. React Internals: Beneath the Abstraction

During a container integration test, React Router v8 matches the `MemoryRouter` location, mounts the feature container, and triggers `model/` hooks. TanStack Query v5 initiates an async fetch through `api/`, suspending or returning `isPending: true`. When MSW responds, TanStack Query notifies its React `useSyncExternalStore` subscriber, scheduling a concurrent state update on the container's Fiber node and propagating new props down into `ui/`.

---

## 6. Performance, Bundling & React Compiler

- **Scope tightly**: Mount only the feature route or container needed instead of rendering an entire 50-route shell when testing a single feature.
- **Disable retries**: `retry: false` prevents TanStack Query's default 3x exponential backoff (~7s) from timing out error-state tests.
- **Separate glob**: Naming files `*.integration.test.tsx` lets you run fast unit tests (`vitest run --exclude "**/*.integration.*"`) during rapid refactoring.

---

## 7. Accessibility (a11y) & Usability

Integration tests verify **cross-component focus and live-region flows**:
- Opening a dialog moves focus inside it; submitting and closing returns focus or announces `"Project created"` in a `role="status"` region.
- Failed submissions display `role="alert"` without losing form input values.

---

## 8. Testing & Verification Patterns

1. **Happy path**: List loads -> open dialog -> submit -> cache invalidates -> new item renders.
2. **Validation wiring**: Invalid submit shows `domain/` Zod error message inside `ui/` without calling `POST`.
3. **Auth guard**: `GET /api/auth/me` returning `401` redirects `router.state.location.pathname` to `/login`.
4. **Error + recovery**: `500` shows `role="alert"` -> `server.resetHandlers()` -> clicking Retry loads data.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `cacheTime`, positional args `useQuery(key, fn)` | Upgrade to v5: single object `{ queryKey, queryFn }` and `gcTime` |
| **React Router v6** | `react-router-dom` separate package | React Router v8 unifies into `react-router` (`createMemoryRouter`) |
| **React 19.3 + RTL 16.3** | Async Transitions, `useActionState`, `use(promise)` | `findBy*` and `userEvent` handle React 19 async transitions out of the box |

---

## 10. Security & Hardening

- **Test route guards**: Explicitly test that unauthenticated (`401`) or unauthorized (`403`) responses redirect or show an access-denied screen, while noting that real authorization is enforced on the backend.
- **Clear storage**: Call `localStorage.clear()` and `sessionStorage.clear()` in `afterEach` so auth tokens or drafts never leak.

---

## 11. Real-World Case Study

A SaaS team had 100% unit test coverage on `CreateInvoiceForm` (`ui/`) and `useCreateInvoice` (`model/`), yet a production release broke invoice creation because the container forgot to pass `onSuccess: () => queryClient.invalidateQueries(...)`. Adding a single 25-line container integration test with `renderApp()` and stateful MSW handlers caught the missing cache invalidation before merge.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between a ui/ component test and a container integration test?</summary>

A `ui/` test renders a presentational component with plain props and zero providers. A container integration test mounts the feature container with real `QueryClientProvider`, `MemoryRouter`, `model/` hooks, and MSW to test the wiring seams.
</details>

<details>
<summary>2. Why should createTestQueryClient() set retry: false and gcTime: Infinity?</summary>

`retry: false` prevents TanStack Query from retrying failed requests 3 times with backoff (which would stall error tests). `gcTime: Infinity` prevents background garbage-collection timers from firing after a test finishes.
</details>

<details>
<summary>3. Why reuse the app's real routes array in renderApp()?</summary>

Rebuilding routes inside tests hides route-path typos, missing loaders, and broken auth guards. Reusing the real `routes` config guarantees routing tests match production.
</details>

<details>
<summary>4. How do you test an auth redirect in an integration test?</summary>

Override `GET /api/auth/me` with `server.use(...)` to return `401`, call `renderApp({ route: "/dashboard" })`, and assert that the Sign In heading appears and `router.state.location.pathname` is `"/login"`.
</details>

<details>
<summary>5. Why shouldn't you log in through the UI before every integration test?</summary>

Repeating the UI login flow in every test adds latency and couples unrelated tests to the login form. Seed authenticated state via MSW handlers and keep one dedicated login integration test.
</details>

<details>
<summary>6. What bugs do container integration tests catch that unit tests miss?</summary>

Missing query invalidations, wrong prop wiring between `model/` and `ui/`, broken route params, unmounted error boundaries, and mismatched API request/response shapes.
</details>

<details>
<summary>7. How do you keep integration tests from becoming slow and brittle?</summary>

Scope to one feature flow per test, keep edge-case permutations in `domain/` and `ui/` unit tests, use stateful MSW handlers, and avoid fixed `sleep` calls.
</details>

<details>
<summary>8. What can integration tests in jsdom NOT verify?</summary>

Real CSS layout, `getBoundingClientRect` geometry, responsive breakpoints, sticky positioning, and real browser navigation/cookies—those belong in Vitest Browser Mode or Playwright E2E.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a createTestQueryClient helper for TanStack Query v5</summary>

```ts
import { QueryClient } from "@tanstack/react-query";

export function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: Infinity },
      mutations: { retry: false },
    },
  });
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Test an unauthenticated redirect with createMemoryRouter</summary>

```tsx
import { render, screen } from "@testing-library/react";
import { createMemoryRouter, RouterProvider, redirect } from "react-router";
import { expect, it } from "vitest";

const routes = [
  { path: "/secret", loader: () => redirect("/login"), element: <div>Secret</div> },
  { path: "/login", element: <h1>Sign in</h1> },
];

it("redirects /secret to /login", async () => {
  const router = createMemoryRouter(routes, { initialEntries: ["/secret"] });
  render(<RouterProvider router={router} />);
  expect(await screen.findByRole("heading", { name: /sign in/i })).toBeInTheDocument();
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test a 409 Conflict error keeping a create dialog open</summary>

Override `POST /api/projects` with `HttpResponse.json({ message: "Already exists" }, { status: 409 })`, submit the form, and assert both `findByText(/already exists/i)` and `getByRole("dialog")` remain visible.
</details>

<details>
<summary>Exercise 4 (Medium): Verify cache invalidation after deleting an item</summary>

Using stateful MSW handlers (`GET /api/projects` + `DELETE /api/projects/:id`), click Delete on `"Roadmap"`, confirm, and assert `waitForElementToBeRemoved(() => screen.queryByRole("row", { name: /roadmap/i }))`.
</details>

<details>
<summary>Exercise 5 (Hard): Test a 401 token-refresh retry flow end to end</summary>

Configure MSW so the first `GET /api/profile` returns `401`, `POST /api/auth/refresh` returns `200`, and the retried `GET /api/profile` returns `200 { name: "Ana" }`. Render the profile container and assert `"Ana"` renders.
</details>

<details>
<summary>Exercise 6 (Hard): Isolate Zustand + QueryClient + localStorage in afterEach</summary>

Write an `afterEach` hook that calls `localStorage.clear()`, `server.resetHandlers()`, and resets all Zustand stores to their initial state; verify with `it.only` and reversed test order.
</details>

---

**Navigation:** [← Previous: 04 — Mocking and MSW](./04-mocking-and-msw.md) | [Module Index](./README.md) | [Next: 06 — E2E Testing with Playwright →](./06-e2e-testing-playwright.md)
