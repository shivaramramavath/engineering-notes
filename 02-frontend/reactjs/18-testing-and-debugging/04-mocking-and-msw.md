# Mocking and MSW

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, MSW v2
- **Bundle / compiler notes**: `msw` and `src/test/` handlers live in `devDependencies` and are excluded from production Vite/Rolldown bundles (unless explicitly enabled for browser dev mocking).

---

## 1. Concept Overview

Real applications talk to things tests must control: HTTP servers, clocks, random IDs, and browser APIs. **Mocking** replaces those external dependencies with deterministic stand-ins so suites run fast and can simulate 500 errors, slow networks, or offline states.

The golden rule: **mock at the boundaries, never your own internal modules.**

```mermaid
flowchart LR
    UI["ui/"] --> Model["model/"] --> Api["api/ (HttpClient + Zod)"] --> Fetch["fetch()"]
    Fetch --> MSW["MSW v2 (msw/node) — Network Boundary"]
    MSW --> Handler["http.get / HttpResponse.json"]
```

By intercepting at the network boundary with **Mock Service Worker (MSW v2)**, your real `api/` client, URL builders, headers, Zod response parsing, and TanStack Query cache all execute unchanged.

---

## 2. Key Mechanics & Architecture

### Boundary Mocking Matrix

| Boundary | Tool | What Stays Real |
| :--- | :--- | :--- |
| **Network (HTTP)** | MSW v2 (`setupServer` in `msw/node`) | `api/` client, `fetch`, headers, Zod parsing, TanStack Query |
| **Clock / Timers** | `vi.useFakeTimers()` + `vi.setSystemTime()` | Debounce, polling, date formatting |
| **Randomness / IDs** | `vi.spyOn(crypto, "randomUUID")` | Idempotency keys, optimistic temp IDs |
| **Missing `jsdom` APIs** | Stubs in `src/test/setup.ts` | `ResizeObserver`, `IntersectionObserver`, `matchMedia` |
| **Third-party SDKs** | `vi.mock("sdk-pkg")` | Your `model/` and `ui/` callers |

### Technical Characteristics Table

| Characteristic | Details in MSW v2 + Vitest 5.1 |
| :--- | :--- |
| **Execution Phase** | `setupServer(...handlers)` intercepts Node `fetch` / `http` via `@mswjs/interceptors` before any request leaves the process. |
| **Batching Semantics** | `delay(ms)` simulates real network latency so React 19 Transitions and loading skeletons can be observed before resolution. |
| **StrictMode Behavior** | Double-invoked `useEffect` fetches in StrictMode hit MSW twice cleanly; stateful fakes should handle idempotent `GET`s safely. |
| **React Compiler Impact** | None—MSW operates at the network transport layer below React. |

---

## 3. Real-World Code Examples

### Basic: MSW v2 Handlers, Server & Setup Lifecycle

```ts
// src/test/handlers.ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/projects", () =>
    HttpResponse.json({ items: [{ id: "1", name: "Roadmap" }], total: 1 }),
  ),

  http.post("/api/projects", async ({ request }) => {
    const body = (await request.json()) as { name: string };
    return HttpResponse.json({ id: "2", name: body.name }, { status: 201 });
  }),
];
```

```ts
// src/test/server.ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

```ts
// src/test/setup.ts
import "@testing-library/jest-dom/vitest";
import { afterAll, afterEach, beforeAll } from "vitest";
import { server } from "./server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Realistic: Testing `api/` Client Error & Offline States with `server.use()`

```ts
// features/projects/api/projectApi.test.ts
import { delay, http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/server";
import { fetchProjects } from "./projectApi";

describe("fetchProjects (api/ contract)", () => {
  it("parses valid project list from server", async () => {
    const result = await fetchProjects();
    expect(result.items).toEqual([{ id: "1", name: "Roadmap" }]);
  });

  it("throws typed error on 500 response", async () => {
    server.use(
      http.get("/api/projects", () => HttpResponse.json({ message: "Down" }, { status: 500 })),
    );
    await expect(fetchProjects()).rejects.toThrow(/500|down/i);
  });

  it("handles network failure", async () => {
    server.use(http.get("/api/projects", () => HttpResponse.error()));
    await expect(fetchProjects()).rejects.toThrow();
  });

  it("supports simulated latency", async () => {
    server.use(
      http.get("/api/projects", async () => {
        await delay(50);
        return HttpResponse.json({ items: [], total: 0 });
      }),
    );
    const result = await fetchProjects();
    expect(result.total).toBe(0);
  });
});
```

```text
Output:
 ✓ features/projects/api/projectApi.test.ts (4 tests) 71ms
```

### Edge Case: Typed Test Factories & Stateful Fakes

```ts
// src/test/factories.ts
import type { Project } from "@/features/projects/domain/types";

let seq = 0;
export function buildProject(overrides: Partial<Project> = {}): Project {
  seq += 1;
  return { id: String(seq), name: `Project ${seq}`, status: "open", ...overrides };
}
```

### Failure Mode & Fix: Mocking `global.fetch` Directly

```ts
// Bad: bypasses URL construction, headers, status checks, and Zod parsing
// global.fetch = vi.fn().mockResolvedValue({ ok: true, json: async () => [] });

// Good: MSW runs your real fetch() + api/ client + error handling
server.use(http.get("/api/projects", () => HttpResponse.json({ items: [], total: 0 })));
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mocking `global.fetch` with `vi.fn()` | Bypasses your real `api/` client, headers, and error parsing | Use MSW v2 (`setupServer`) at the network boundary |
| Using `onUnhandledRequest: "warn"` or `"bypass"` | Unmocked requests fail silently or hit real servers | Set `onUnhandledRequest: "error"` in `beforeAll` |
| Using MSW v1 syntax (`rest.get`, `res(ctx.json())`) | Removed in MSW v2 | Use `http.get` and `HttpResponse.json()` |
| Forgetting `server.resetHandlers()` in `afterEach` | Per-test `server.use()` overrides leak into later tests | Always call `server.resetHandlers()` in `afterEach` |
| Sharing mutable stateful arrays without `beforeEach` reset | `POST` in test A pollutes `GET` results in test B | Reset in-memory fake arrays in `beforeEach` |
| Relying on `jsdom` stubs (`ResizeObserverStub`) to test layout | Stubs prevent crashes only; they return `0x0` geometry | Test layout/measurement in [Vitest Browser Mode](./08-vitest-browser-mode.md) |

---

## 5. React Internals: Beneath the Abstraction

MSW v2 in Node (`msw/node`) patches Node's `fetch` (`undici`) and `http`/`https` modules via `@mswjs/interceptors` using standard Web `Request` and `Response` objects. Because React 19 `use(promise)` and TanStack Query v5 consume standard `Promise`s from `fetch()`, MSW's `delay()` and `HttpResponse` integrate seamlessly with Suspense boundaries and Error Boundaries without any React-specific mocking hooks.

---

## 6. Performance, Bundling & React Compiler

- **Node-only interceptors**: `msw/node` adds zero browser bundle weight; `npx msw init` service workers are only needed if you also use MSW in browser dev mode.
- **Fast `model/` alternative**: Use MSW for `api/` contract tests and container integration tests; use lightweight in-memory `FakeApiClient` classes for fast `model/` `renderHook` unit tests.

---

## 7. Accessibility (a11y) & Usability

MSW makes it trivial to test accessible error and loading UX: override a handler with `delay(150)` to assert `role="progressbar"` / `aria-busy="true"`, or return `500` to assert `role="alert"` announces the failure to screen readers.

---

## 8. Testing & Verification Patterns

1. **`api/` contract test**: Verify `fetchProjects()` parses valid JSON with Zod v4, attaches `Authorization` headers, and maps `401`/`500` responses to typed domain errors.
2. **Container integration test**: Combine `server.use(...)` with `renderApp()` to verify loading skeletons, inline validation errors, and retry buttons.
3. **Browser API stubs in `setup.ts`**:

```ts
class ResizeObserverStub { observe() {} unobserve() {} disconnect() {} }
vi.stubGlobal("ResizeObserver", ResizeObserverStub);
Element.prototype.scrollIntoView ??= () => {};
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **MSW v1** | `rest.get(url, (req, res, ctx) => res(ctx.json(...)))` | Legacy API; incompatible with standard Web Fetch `Response` |
| **MSW v2** | `http.get(url, ({ request, params }) => HttpResponse.json(...))` | Standard Web `Request`/`Response`, `HttpResponse.error()`, `delay()` |

---

## 10. Security & Hardening

- **`onUnhandledRequest: "error"`**: Guarantees tests never leak requests to staging or production endpoints.
- **Response schema validation**: Validate MSW responses through the same `domain/` Zod v4 schemas your app uses in production so mock drift is caught immediately.

---

## 11. Real-World Case Study

An engineering team discovered a production bug where `401` responses returned HTML from a proxy instead of JSON, crashing `response.json()`. Because they had previously mocked `global.fetch` with `{ ok: false, json: async () => ({}) }`, tests never caught it. Switching to MSW v2 (`HttpResponse.text("<html>Bad Gateway</html>", { status: 502 })`) reproduced the crash in seconds and verified the safe parser fix.

---

## 12. Interview Q&A

<details>
<summary>1. Why is MSW preferred over mocking global.fetch in React tests?</summary>

MSW intercepts at the network transport layer, so your real `api/` client, URL builders, headers, error handling, and Zod response validation all run during tests.
</details>

<details>
<summary>2. What does onUnhandledRequest: "error" prevent?</summary>

It fails any test that triggers an HTTP request without a matching MSW handler, preventing silent mock gaps or accidental real network calls in CI.
</details>

<details>
<summary>3. How do you simulate a network outage vs a 500 server error in MSW v2?</summary>

Use `HttpResponse.error()` for a network-level failure (rejected `fetch` promise) and `HttpResponse.json({ message: "Error" }, { status: 500 })` for an HTTP 500 response.
</details>

<details>
<summary>4. Why must server.resetHandlers() run in afterEach?</summary>

`server.use(...)` prepends runtime handlers for a single test. Resetting in `afterEach` removes those overrides so they do not pollute subsequent tests.
</details>

<details>
<summary>5. How do you prevent MSW mocks from drifting away from the real backend?</summary>

Share TypeScript types or OpenAPI schemas with your factories (`buildProject`), validate responses with Zod at the `api/` boundary, and keep a small suite of real-backend E2E smoke tests.
</details>

<details>
<summary>6. Why do jsdom stubs like ResizeObserverStub not test real layout?</summary>

`jsdom` has no layout engine, so stubs only prevent `ReferenceError` crashes. Tests requiring real dimensions or intersection math belong in Vitest Browser Mode or Playwright.
</details>

<details>
<summary>7. How do you assert on the request payload sent by a form submission?</summary>

Capture `await request.json()` inside a `server.use(http.post(...))` handler and assert on the captured payload after the UI confirms submission.
</details>

<details>
<summary>8. When should you use vi.mock() instead of MSW?</summary>

Use `vi.mock()` for non-network side-effect SDKs (analytics, payment widgets, third-party loggers) or native modules—never for your own `domain/` or `model/` code or HTTP calls.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write an MSW v2 GET handler with query param filtering</summary>

```ts
import { http, HttpResponse } from "msw";

export const searchHandler = http.get("/api/users", ({ request }) => {
  const q = new URL(request.url).searchParams.get("q") ?? "";
  const users = [{ id: "1", name: "Ana" }, { id: "2", name: "Bob" }];
  return HttpResponse.json(users.filter((u) => u.name.toLowerCase().includes(q.toLowerCase())));
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Override a handler in a single test to return HTTP 404</summary>

```ts
import { http, HttpResponse } from "msw";
import { expect, it } from "vitest";
import { server } from "@/test/server";

it("handles 404 not found", async () => {
  server.use(http.get("/api/projects/999", () => new HttpResponse(null, { status: 404 })));
  const res = await fetch("/api/projects/999");
  expect(res.status).toBe(404);
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a stateful in-memory MSW handler pair for GET + POST</summary>

```ts
import { http, HttpResponse } from "msw";

let items = [{ id: "1", title: "Initial" }];
export const resetItems = () => { items = [{ id: "1", title: "Initial" }]; };

export const itemHandlers = [
  http.get("/api/items", () => HttpResponse.json(items)),
  http.post("/api/items", async ({ request }) => {
    const body = (await request.json()) as { title: string };
    const created = { id: String(items.length + 1), title: body.title };
    items.push(created);
    return HttpResponse.json(created, { status: 201 });
  }),
];
```
</details>

<details>
<summary>Exercise 4 (Medium): Capture and assert a POST body in MSW</summary>

```ts
import { http, HttpResponse } from "msw";
import { expect, it } from "vitest";
import { server } from "@/test/server";

it("sends expected JSON payload", async () => {
  let payload: unknown;
  server.use(
    http.post("/api/items", async ({ request }) => {
      payload = await request.json();
      return HttpResponse.json({ id: "2" }, { status: 201 });
    }),
  );

  await fetch("/api/items", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Ship it" }),
  });
  expect(payload).toEqual({ title: "Ship it" });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Test malformed non-JSON error responses from a proxy</summary>

Use `server.use(http.get("/api/projects", () => HttpResponse.text("<html>502</html>", { status: 502 })))` and verify your `api/` client throws a clean `ApiError` instead of an unhandled `SyntaxError`.
</details>

<details>
<summary>Exercise 6 (Hard): Write a typed factory with Zod v4 validation</summary>

Use `ProjectSchema.parse(buildProject(overrides))` inside your test factory so any schema drift fails immediately when building test data.
</details>

---

**Navigation:** [← Previous: 03 — Hook Testing](./03-hook-testing.md) | [Module Index](./README.md) | [Next: 05 — Integration Testing →](./05-integration-testing.md)
