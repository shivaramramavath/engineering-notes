# E2E Testing with Playwright

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright 1.65 (`@playwright/test`)
- **Bundle / compiler notes**: E2E tests execute against the compiled production bundle (`vite build && vite preview`), verifying React Compiler 1.0 output, code-split chunks, CSS, and routing end to end.

---

## 1. Concept Overview

An **end-to-end (E2E) test** drives your real application—built and served—in a **real browser** the way a user would: navigating, clicking, typing, and asserting what appears on screen. It is the only layer in the [Testing Trophy](./00-testing-fundamentals.md) that verifies the *entire system* together: Vite production bundle, React 19 hydration/rendering, CSS layout, browser APIs, routing, and backend persistence.

Because E2E tests are the slowest and most expensive layer, keep them **few and focused on critical user journeys** (authentication, core CRUD, checkout), leaving component presentation to `ui/` unit tests and seam wiring to [integration tests](./05-integration-testing.md).

```mermaid
flowchart LR
    Test["Playwright Test Runner"] -->|CDP / WebSocket| Browser["Real Browser (Chromium / Firefox / WebKit)"]
    Browser -->|HTTP| Preview["Vite Preview (Production Bundle)"]
    Preview -->|API / Auth| Backend["Dedicated Test Backend"]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **E2E tests sit above all layers**: they never import React components, hooks, or stores—they interact solely through accessible roles, labels, and URLs.

---

## 2. Key Mechanics & Architecture

### Locators, Auto-Waiting, and Web-First Assertions
- **Lazy Locators**: `page.getByRole("button", { name: "Save" })` is a query descriptor, not a cached DOM reference. Playwright re-resolves it on every action so React re-renders never cause stale-element errors.
- **Actionability Checks**: Before clicking or filling, Playwright automatically waits for the target to be attached, visible, stable (not animating), enabled, and receiving pointer events.
- **Web-First Assertions**: `await expect(locator).toBeVisible()` retries until the condition passes or times out (default 5s), eliminating manual `waitForTimeout` sleeps.

### Technical Characteristics Table

| Characteristic | Behavior in Playwright 1.65 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Runs out-of-process in Node.js, driving Chromium, Firefox, or WebKit over browser automation protocols. |
| **Batching Semantics** | Observes settled DOM commits after React 19 Transitions and Actions complete; web-first assertions poll across frames. |
| **StrictMode Behavior** | Tests run against the production build (`vite preview`), where StrictMode double-invocations are stripped. |
| **React Compiler Impact** | Verifies the actual Compiler-memoized production bundle, catching any runtime issues hidden in dev mode. |

---

## 3. Real-World Code Examples

### 1. Basic: Production-Build Configuration (`playwright.config.ts`)

```ts
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: [["html"], ["list"]],

  use: {
    baseURL: "http://localhost:4173",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
  },

  projects: [
    { name: "setup", testMatch: /.*\.setup\.ts/ },
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"], storageState: ".auth/user.json" },
      dependencies: ["setup"],
    },
    {
      name: "webkit",
      use: { ...devices["Desktop Safari"], storageState: ".auth/user.json" },
      dependencies: ["setup"],
    },
  ],

  webServer: {
    command: "npm run build && npm run preview -- --port 4173",
    url: "http://localhost:4173",
    reuseExistingServer: !process.env.CI,
  },
});
```

### 2. Realistic: Reusable Auth Setup & API-Seeded CRUD Flow

Log in **once** in a setup project and save `storageState` (cookies + `localStorage`) so feature tests skip repetitive UI logins. Seed test data via `request` for speed and isolation.

```ts
// e2e/auth.setup.ts
import { test as setup, expect } from "@playwright/test";

const authFile = ".auth/user.json";

setup("authenticate test user", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill(process.env.E2E_USER_EMAIL!);
  await page.getByLabel("Password").fill(process.env.E2E_USER_PASSWORD!);
  await page.getByRole("button", { name: "Sign in" }).click();

  await expect(page).toHaveURL("/dashboard");
  await page.context().storageState({ path: authFile });
});
```

```ts
// e2e/projects.spec.ts
import { test, expect } from "@playwright/test";

test("creates and deletes an isolated project", async ({ page, request }) => {
  const uniqueName = `Launch-${Date.now()}`;
  const seeded = await request.post("/api/projects", { data: { name: uniqueName } });
  expect(seeded.ok()).toBe(true);

  await page.goto("/projects");
  const row = page.getByRole("row", { name: uniqueName });
  await expect(row).toBeVisible();

  await row.getByRole("button", { name: "Delete" }).click();
  await page.getByRole("button", { name: "Confirm" }).click();
  await expect(row).toHaveCount(0);
});
```

### 3. Edge Case: Sparingly Intercepting Network Failures (`page.route`)

Use `page.route()` only for conditions hard to reproduce against a real test backend (e.g., 500 outages, slow 3rd-party webhooks).

```ts
test("renders error banner when projects API returns 500", async ({ page }) => {
  await page.route("**/api/projects", (route) =>
    route.fulfill({ status: 500, json: { message: "Service unavailable" } })
  );

  await page.goto("/projects");
  await expect(page.getByRole("alert")).toContainText(/something went wrong/i);
});
```

### 4. Failure Mode & Fix: Plain `expect` Race vs. Web-First Assertion

```ts
// BAD: Evaluates immediately once — races with React async state commit
expect(await page.getByText("Saved").isVisible()).toBe(true);

// GOOD: Retries until visible or timeout expires
await expect(page.getByText("Saved")).toBeVisible();
```

### 5. Modern React 19: Page Object + Custom Fixture with Optimistic UI

```ts
// e2e/pages/projects-page.ts
import type { Page } from "@playwright/test";

export class ProjectsPage {
  constructor(private readonly page: Page) {}

  async goto() {
    await this.page.goto("/projects");
  }

  async createProject(name: string) {
    await this.page.getByRole("button", { name: "New project" }).click();
    await this.page.getByLabel("Name").fill(name);
    await this.page.getByRole("button", { name: "Create" }).click();
  }

  row(name: string | RegExp) {
    return this.page.getByRole("row", { name });
  }
}
```

```bash
npx playwright test --project=chromium
```

Output:
```text
Running 4 tests using 2 workers
  ✓  1 [setup] › e2e/auth.setup.ts:6:1 › authenticate test user (842ms)
  ✓  2 [chromium] › e2e/projects.spec.ts:4:1 › creates and deletes an isolated project (615ms)
  ✓  3 [chromium] › e2e/projects.spec.ts:18:1 › renders error banner when projects API returns 500 (310ms)
  4 passed (2.1s)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `page.waitForTimeout(2000)` | Arbitrary sleep is slow when fast and flaky under CI load. | Wait on web-first assertions (`toBeVisible`), `waitForURL`, or `waitForResponse`. |
| Extracting values (`isVisible()`, `textContent()`) into plain `expect` | Evaluates once without retrying against async renders. | Always pass the `Locator` to `await expect(locator).*`. |
| Brittle CSS/XPath selectors (`.btn-primary`, `nth-child`) | Breaks on styling refactors and ignores accessibility. | Use `getByRole`, `getByLabel`, `getByText`; `getByTestId` as last resort. |
| Logging in via UI in every test | Adds seconds per test and couples suite to login UI. | Authenticate once in `auth.setup.ts` and reuse `storageState`. |
| Committing `.auth/` or hardcoding credentials | Leaks session tokens and breaks CI environment isolation. | Gitignore `.auth/` and read credentials from CI env vars. |
| Testing dev server (`vite dev`) only | Misses minification, chunk-splitting, and env-var bugs. | Point `webServer` at `npm run build && npm run preview`. |
| Mocking the entire backend in E2E | Duplicates MSW integration tests while paying browser cost. | Test real backend integration; reserve `page.route` for fault injection. |

---

## 5. React Internals: Beneath the Abstraction

Playwright interacts with the committed browser DOM after React 19's reconciler flushes its work-in-progress Fiber tree and runs passive effects (`useEffect`). Because React 19 batches state updates and wraps `<form action={...}>` transitions concurrently, a button click may trigger a pending `useTransition` state before the final DOM node appears. Playwright's **actionability + web-first retry loop** naturally bridges those async micro-frames without needing React-specific `act()` wrappers.

---

## 6. Performance, Bundling & React Compiler

- **Production Bundle Verification**: Running against `vite preview` validates tree-shaking, Rolldown chunk loading, and React Compiler 1.0 auto-memoized components in real browser conditions.
- **CI Speed**: Install only required browsers (`npx playwright install --with-deps chromium`), shard large suites (`--shard=1/4`), and run the full browser matrix on nightly/release schedules.

---

## 7. Accessibility (a11y) & Usability

Combine role-based locators with automated `@axe-core/playwright` scans on live rendered pages:

```ts
import AxeBuilder from "@axe-core/playwright";
import { test, expect } from "@playwright/test";

test("projects page has no detectable WCAG violations", async ({ page }) => {
  await page.goto("/projects");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

Automated scans catch ~30–40% of issues; pair them with keyboard-only navigation tests (`page.keyboard.press("Tab")`, `"Escape"`) to verify focus traps and skip links.

---

## 8. Testing & Verification Patterns

### Debugging Flaky E2E Runs
- **Trace Viewer**: `npx playwright test --trace on` and `npx playwright show-trace trace.zip` inspect every DOM snapshot, network call, and console log.
- **Interactive UI Mode**: `npx playwright test --ui` lets you time-travel through steps.
- **Reproduce CI Flakes**: Run `npx playwright test --project=chromium --repeat-each=20` locally and upload `playwright-report/` as a CI artifact on failure.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy synchronous event pooling; manual waits often needed for batched updates. | Upgrade to React 18/19 automatic batching; remove legacy `waitForTimeout` workarounds. |
| **React 18** | Concurrent rendering + `createRoot` hydration; streaming SSR. | Ensure Playwright waits on hydrated interactive elements (`toBeEnabled()` / `toBeVisible()`). |
| **React 19** | Actions (`useActionState`, `useOptimistic`), `<ViewTransition>` (19.3), React Compiler 1.0. | Playwright's stability check waits for CSS/ViewTransition animations before clicking; test optimistic rollbacks via `page.route` 500s. |

---

## 10. Security & Hardening

- **Dedicated Test Account & Backend**: Never point Playwright at production or use real user credentials.
- **Credential Hygiene**: Store `E2E_USER_EMAIL` / `E2E_USER_PASSWORD` in CI secrets and add `.auth/` to `.gitignore`.
- **In-Memory Tokens**: When access tokens live in memory (and refresh tokens in `HttpOnly` cookies), `storageState` restores cookies so the app's silent-refresh path is exercised on every page load.

---

## 11. Real-World Case Study

A SaaS team had 180 flaky E2E tests taking 28 minutes per PR because every test logged in through the UI, asserted with `isVisible()`, and mocked half the API. They refactored:
1. Moved 140 validation/error-state permutations down to Vitest + MSW [integration tests](./05-integration-testing.md).
2. Kept 25 critical-path E2E tests (auth, workspace creation, billing checkout, RBAC).
3. Added `auth.setup.ts` with `storageState`, API-seeded fixtures, and `vite preview` production builds.
Result: CI E2E runtime dropped from 28 minutes to **3.5 minutes** with zero flaky retries over 30 days.

---

## 12. Interview Q&A

<details>
<summary>1. Why keep the E2E suite small compared to unit and integration tests?</summary>

E2E tests boot a real browser, build/serve the bundle, and hit a backend, making them orders of magnitude slower and more prone to environment flakiness. Following the Testing Trophy, reserve E2E for critical end-to-end journeys and browser-only behaviors (layout, focus, real navigation), while covering permutations in Vitest + MSW.
</details>

<details>
<summary>2. How do Playwright locators differ from storing a DOM element reference?</summary>

A Playwright `Locator` is a lazy query recipe, not a resolved element. Every action or assertion re-queries the DOM fresh, so React re-renders or DOM node replacements between steps never throw stale-element reference errors.
</details>

<details>
<summary>3. Why is `expect(await locator.isVisible()).toBe(true)` an anti-pattern?</summary>

`locator.isVisible()` returns a boolean immediately at a single instant, racing with async rendering or network responses. Web-first assertions like `await expect(locator).toBeVisible()` automatically retry until the condition holds or the timeout expires.
</details>

<details>
<summary>4. How does `storageState` speed up E2E suites, and what caveat applies to in-memory tokens?</summary>

`storageState` serializes browser cookies and `localStorage` from a single setup login so subsequent tests start authenticated. However, it does not persist JavaScript heap memory; if your app stores access tokens in memory, the app must perform its silent refresh using the restored `HttpOnly` cookie on load.
</details>

<details>
<summary>5. Why test against `vite preview` instead of `vite dev`?</summary>

`vite preview` serves the minified, tree-shaken, code-split production bundle. It catches production-only bugs such as missing `import.meta.env` variables, broken dynamic chunk paths, React Compiler transform edge cases, and CSS purge issues.
</details>

<details>
<summary>6. When should you use `page.route()` in an E2E test?</summary>

Use `page.route()` sparingly—primarily for fault injection (500 responses, timeouts) or stubbing external third-party services (payment gateways, maps). Mocking your own entire backend in E2E defeats the purpose of end-to-end verification.
</details>

<details>
<summary>7. How do you diagnose a test that passes locally but fails intermittently in CI?</summary>

Enable `trace: "on-first-retry"`, upload `playwright-report/` as a CI artifact, and inspect the Trace Viewer timeline (DOM snapshots, network, console). Locally, reproduce with `npx playwright test --repeat-each=20` under the exact same browser project.
</details>

<details>
<summary>8. What is the role of Page Objects and Fixtures in Playwright?</summary>

Page Objects encapsulate repeated locators and multi-step UI actions (keeping assertions in the test files), while custom Fixtures (`test.extend`) provide per-test setup and automatic teardown such as seeded database records or pre-authenticated pages.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure a production-build Chromium project</summary>

Write a `playwright.config.ts` that builds and previews the app on port `4173`, enables `trace: "on-first-retry"`, and forbids `test.only` in CI.

```ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  forbidOnly: !!process.env.CI,
  use: { baseURL: "http://localhost:4173", trace: "on-first-retry" },
  projects: [{ name: "chromium", use: { ...devices["Desktop Chrome"] } }],
  webServer: {
    command: "npm run build && npm run preview -- --port 4173",
    url: "http://localhost:4173",
    reuseExistingServer: !process.env.CI,
  },
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Rewrite a flaky assertion into a web-first assertion</summary>

Convert `expect(await page.getByRole("status").textContent()).toBe("Saved")` to a retrying web-first assertion.

```tsx
await expect(page.getByRole("status")).toHaveText("Saved");
```
</details>

<details>
<summary>Exercise 3 (Medium): Seed data via API and verify deletion in UI</summary>

Use Playwright's `request` fixture to `POST /api/tasks` with a unique title, visit `/tasks`, delete it via the row's Delete button, and assert the row disappears.

```ts
test("deletes an API-seeded task", async ({ page, request }) => {
  const title = `Task-${Date.now()}`;
  const res = await request.post("/api/tasks", { data: { title } });
  expect(res.ok()).toBe(true);

  await page.goto("/tasks");
  const row = page.getByRole("row", { name: title });
  await row.getByRole("button", { name: "Delete" }).click();
  await expect(row).toHaveCount(0);
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Simulate a 503 outage with `page.route`</summary>

Intercept `**/api/tasks` to return HTTP `503` and verify an accessible alert banner renders with a retry button.

```ts
test("shows retry alert on 503", async ({ page }) => {
  await page.route("**/api/tasks", (route) => route.fulfill({ status: 503 }));
  await page.goto("/tasks");
  await expect(page.getByRole("alert")).toBeVisible();
  await expect(page.getByRole("button", { name: /retry/i })).toBeEnabled();
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Create a custom Playwright fixture for seeded projects</summary>

Extend `test` with a `seededProject` fixture that creates a project before the test and deletes it in teardown.

```ts
import { test as base } from "@playwright/test";

export const test = base.extend<{ seededProject: { id: string; name: string } }>({
  seededProject: async ({ request }, use) => {
    const name = `Proj-${Date.now()}`;
    const res = await request.post("/api/projects", { data: { name } });
    const project = await res.json();
    await use(project);
    await request.delete(`/api/projects/${project.id}`);
  },
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Run an `@axe-core/playwright` audit after opening a modal</summary>

Navigate to `/projects`, open the "New project" dialog, verify focus moves inside the dialog, and assert zero axe violations.

```ts
import AxeBuilder from "@axe-core/playwright";
import { test, expect } from "@playwright/test";

test("new project dialog is accessible", async ({ page }) => {
  await page.goto("/projects");
  await page.getByRole("button", { name: "New project" }).click();
  await expect(page.getByRole("dialog")).toBeVisible();

  const results = await new AxeBuilder({ page }).include("[role='dialog']").analyze();
  expect(results.violations).toEqual([]);
});
```
</details>

---

**Navigation:** [← Previous: 05 — Integration Testing](./05-integration-testing.md) | [Module Index](./README.md) | [Next: 07 — Debugging →](./07-debugging.md)
