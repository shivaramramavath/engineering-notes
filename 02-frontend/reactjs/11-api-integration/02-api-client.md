# Centralized API Client

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero external HTTP dependency (~1.5 kB typed wrapper); Zod v4 `zod/mini` or `z.compile()` keeps boundary validation fast and tree-shakable.

---

## 1. Concept Overview

Scattering raw `fetch("/api/...")` calls across components duplicates base URLs, `Authorization` headers, `res.ok` checks, `204` handling, and error parsing. A centralized **API client** encapsulates transport concerns in `api/` behind a typed `ApiClient` interface, while `domain/` owns `ApiError` and Zod v4 schemas, `model/` composes TanStack Query `queryOptions`, and `ui/` stays strictly **props in, events out**.

```mermaid
flowchart LR
  UI["ui/ProjectList (props in, events out)"] --> Model["model/useProjectsViewModel (TanStack Query v5.108)"]
  Model --> Port["api/ApiClient (interface)"]
  Port -.->|prod| FetchClient["api/FetchApiClient (fetch + TokenStorage)"]
  Port -.->|test| FakeClient["api/FakeApiClient (in-memory)"]
  FetchClient -->|parses| Domain["domain/ApiError + ProjectSchema (Zod v4)"]
```

| Concern | Owned By | Not Its Job |
| :--- | :--- | :--- |
| Base URL, query params, JSON/`FormData`, `204` | `api/FetchApiClient` | Caching, retries, loading state ([TanStack Query](../12-server-state/03-tanstack-query.md)) |
| Consistent `ApiError` & Zod v4 DTO validation | `domain/` + `api/` | Toast notifications or form field mapping ([05](./05-api-error-handling.md)) |
| Token attachment via `TokenStorage` | `api/` + `state/` | Rendering login screens ([03](./03-authentication.md)) |

---

## 2. Key Mechanics & Architecture

- **Dependency Inversion**: Define `ApiClient` and `TokenStorage` as TypeScript interfaces in `api/`. Inject them into resource factories and `model/` hooks so tests swap in `FakeApiClient` with zero `fetch` stubs.
- **`erasableSyntaxOnly` compatibility**: Vite's TypeScript 7.0 templates enable `erasableSyntaxOnly`, which forbids constructor parameter properties (`constructor(public status: number)`). Declare class fields explicitly.
- **Defensive error parsing**: Proxies and CDNs often return HTML `502` pages or empty bodies. Parse response text safely and catch JSON parse failures so they never mask the real HTTP status code.
- **Signal & timeout pass-through**: Preserve `AbortError` and `TimeoutError` instead of wrapping them into `status: 0` network errors, so TanStack Query recognizes cancellations.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Async I/O invoked from `model/` (`queryOptions` / `mutationFn` / event handlers). |
| **Batching Semantics** | Responses resolve in microtasks; React 19 batches all resulting state/cache updates. |
| **StrictMode Behavior** | Double-invoked effects or queries abort the first request when `signal` is forwarded. |
| **React Compiler Impact** | Compiler 1.0 memoizes callbacks returned from `model/` view-models consuming `ApiClient`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`ApiClient` + `FetchApiClient` + `FakeApiClient` + `queryOptions`) -> `model/` -> `ui/`

#### 1. `domain/api-error.ts` & `domain/project.ts` (Pure TS + Zod v4)
```ts
import { z } from "zod";

export class ApiError extends Error {
  readonly status: number; // 0 = network failure
  readonly code?: string;
  readonly details?: unknown;

  constructor(init: { status: number; message: string; code?: string; details?: unknown }) {
    super(init.message);
    this.name = "ApiError";
    this.status = init.status;
    this.code = init.code;
    this.details = init.details;
  }
}

export const ProjectSchema = z.object({
  id: z.string(),
  name: z.string(),
  status: z.enum(["open", "closed"]),
});

export type Project = z.infer<typeof ProjectSchema>;
export type ProjectFilters = { q?: string; status?: "open" | "closed"; page?: number };
```

#### 2. `api/api-client.ts` (Interfaces + `FetchApiClient` + `FakeApiClient`)
```ts
import { ApiError } from "../domain/api-error";

export type Params = Record<string, string | number | boolean | null | undefined>;
export type RequestOptions = Omit<RequestInit, "body" | "method"> & { params?: Params; body?: unknown };

export interface TokenStorage {
  get(): string | null;
  set(token: string | null): void;
}

export interface ApiClient {
  get<T>(path: string, options?: RequestOptions): Promise<T>;
  post<T>(path: string, body?: unknown, options?: RequestOptions): Promise<T>;
  patch<T>(path: string, body?: unknown, options?: RequestOptions): Promise<T>;
  delete<T = void>(path: string, options?: RequestOptions): Promise<T>;
}

export class FetchApiClient implements ApiClient {
  private readonly baseUrl: string;
  private readonly tokenStorage: TokenStorage;

  constructor(baseUrl: string, tokenStorage: TokenStorage) {
    this.baseUrl = baseUrl;
    this.tokenStorage = tokenStorage;
  }

  private buildUrl(path: string, params?: Params): URL {
    const url = new URL(`${this.baseUrl}${path}`, window.location.origin);
    if (params) {
      for (const [k, v] of Object.entries(params)) {
        if (v !== undefined && v !== null) url.searchParams.set(k, String(v));
      }
    }
    return url;
  }

  private async request<T>(method: string, path: string, options: RequestOptions = {}): Promise<T> {
    const { params, body, headers, ...init } = options;
    const finalHeaders = new Headers(headers);
    finalHeaders.set("Accept", "application/json");

    const token = this.tokenStorage.get();
    if (token && !finalHeaders.has("Authorization")) {
      finalHeaders.set("Authorization", `Bearer ${token}`);
    }

    let payload: BodyInit | undefined;
    if (body instanceof FormData) {
      payload = body;
    } else if (body !== undefined) {
      finalHeaders.set("Content-Type", "application/json");
      payload = JSON.stringify(body);
    }

    let res: Response;
    try {
      res = await fetch(this.buildUrl(path, params), { ...init, method, headers: finalHeaders, body: payload });
    } catch (err) {
      if (err instanceof DOMException && (err.name === "AbortError" || err.name === "TimeoutError")) throw err;
      throw new ApiError({ status: 0, code: "NETWORK_ERROR", message: "Network error. Check your connection." });
    }

    const text = res.status === 204 ? "" : await res.text().catch(() => "");
    const isJson = res.headers.get("content-type")?.includes("json");
    let data: unknown;
    try {
      data = text && isJson ? JSON.parse(text) : text || undefined;
    } catch {
      data = undefined;
    }

    if (!res.ok) {
      const problem = (data ?? {}) as { message?: string; code?: string; errors?: unknown };
      throw new ApiError({
        status: res.status,
        code: problem.code,
        message: problem.message ?? (res.statusText || `Request failed (${res.status})`),
        details: problem.errors ?? data,
      });
    }
    return data as T;
  }

  get<T>(path: string, options?: RequestOptions) { return this.request<T>("GET", path, options); }
  post<T>(path: string, body?: unknown, options?: RequestOptions) { return this.request<T>("POST", path, { ...options, body }); }
  patch<T>(path: string, body?: unknown, options?: RequestOptions) { return this.request<T>("PATCH", path, { ...options, body }); }
  delete<T = void>(path: string, options?: RequestOptions) { return this.request<T>("DELETE", path, options); }
}

export class FakeApiClient implements ApiClient {
  private readonly routes = new Map<string, unknown>();
  seed(path: string, value: unknown) { this.routes.set(path, value); }

  async get<T>(path: string): Promise<T> {
    if (!this.routes.has(path)) throw new ApiError({ status: 404, message: `Missing ${path}` });
    return this.routes.get(path) as T;
  }
  async post<T>(_path: string, body?: unknown): Promise<T> { return body as T; }
  async patch<T>(_path: string, body?: unknown): Promise<T> { return body as T; }
  async delete<T = void>(): Promise<T> { return undefined as T; }
}
```

#### 3. `api/projects-queries.ts` & `model/useProjectsViewModel.ts` & `ui/ProjectList.tsx`
```ts
// api/projects-queries.ts
import { queryOptions } from "@tanstack/react-query";
import { z } from "zod";
import { ProjectSchema, type ProjectFilters } from "../domain/project";
import type { ApiClient } from "./api-client";

const ProjectListSchema = z.array(ProjectSchema);

export const projectsQueryOptions = (api: ApiClient, filters: ProjectFilters) =>
  queryOptions({
    queryKey: ["projects", filters] as const,
    queryFn: async ({ signal }) => {
      const raw = await api.get<unknown>("/projects", { params: filters, signal });
      return ProjectListSchema.parse(raw);
    },
  });
```

```tsx
// model/useProjectsViewModel.ts
import { useQuery } from "@tanstack/react-query";
import type { ApiClient } from "../api/api-client";
import type { ProjectFilters } from "../domain/project";
import { projectsQueryOptions } from "../api/projects-queries";

export function useProjectsViewModel(api: ApiClient, filters: ProjectFilters) {
  const query = useQuery(projectsQueryOptions(api, filters));
  return {
    projects: query.data ?? [],
    isLoading: query.isPending,
    errorMessage: query.error instanceof Error ? query.error.message : null,
    refetch: () => void query.refetch(),
  };
}
```

```tsx
// ui/ProjectList.tsx — Pure UI: Props in, Events out
type ProjectItem = { id: string; name: string; status: "open" | "closed" };

type ProjectListProps = {
  projects: ProjectItem[];
  isLoading: boolean;
  errorMessage: string | null;
  onRetry: () => void;
};

export function ProjectList({ projects, isLoading, errorMessage, onRetry }: ProjectListProps) {
  if (isLoading) return <p aria-busy="true">Loading projects...</p>;
  if (errorMessage) {
    return (
      <div role="alert">
        <p>{errorMessage}</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }
  return (
    <ul>
      {projects.map((p) => (
        <li key={p.id}>{p.name} ({p.status})</li>
      ))}
    </ul>
  );
}
```

```text
Output:
- FakeApiClient.seed("/projects", [{ id: "1", name: "Core", status: "open" }]) -> ProjectList renders "Core (open)".
- HTML 502 error body -> JSON.parse fallback yields status 502 ApiError instead of SyntaxError.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing concrete `api` singleton inside `ui/` | Violates layer boundaries and prevents pure props-only component tests | Pass `ApiClient` to `model/` view-models and plain props to `ui/` |
| Hardcoding `http://localhost:3000` | Breaks staging and production deployments | Read `import.meta.env.VITE_API_URL ?? "/api"` at app composition root |
| Throwing plain `Error("failed")` | Callers cannot tell `404` from `500` from offline (`status: 0`) | Throw `ApiError` with `status`, `code`, and `details` |
| Unchecked `JSON.parse` on error responses | An HTML `502` page throws `SyntaxError`, hiding the real HTTP `502` | Guard JSON parsing in `try/catch` and fall back to `res.statusText` |
| Converting `AbortError` into `ApiError(0)` | Triggers false "Network error" alerts on route transitions | Re-throw `AbortError` and `TimeoutError` before network-error wrapping |
| Putting secrets in `VITE_*` env vars | Vite embeds all `VITE_*` variables into the public client bundle | Keep API keys/secrets on the server or BFF |

---

## 5. React Internals: Beneath the Abstraction

The `ApiClient` itself is framework-free TypeScript, so it can be called from TanStack Query `queryFn`, router loaders, or React 19 Actions (`useActionState`). Keeping `TokenStorage` out of React Context allows `FetchApiClient` to read the latest token synchronously without forcing component re-renders when a token rotates silently in the background.

---

## 6. Performance, Bundling & React Compiler

- **Zod v4 optimization**: Zod v4 parses strings ~14x faster than v3 and offers `z.compile()` / `zod/mini` for hot or size-constrained bundles.
- **Query key stability**: `queryOptions` in `api/` guarantees identical `queryKey` shapes across `useQuery`, `prefetchQuery`, and `invalidateQueries`.
- **React Compiler 1.0**: Automatically stabilizes `refetch` wrappers in `model/` so `ProjectList` avoids unnecessary re-renders.

---

## 7. Accessibility (a11y) & Usability

- Use `aria-busy="true"` during initial load and `role="alert"` with a keyboard-focusable **Retry** button on `errorMessage`.
- Preserve user input on failed mutations; only clear forms after the `ApiClient` promise resolves.

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<ProjectList projects={[]} isLoading={false} errorMessage="Offline" onRetry={vi.fn()} />` with zero `QueryClientProvider`.
2. **View-model test**: Wrap `renderHook(() => useProjectsViewModel(fakeApi, {}))` in a fresh `QueryClientProvider` (`retry: false`) and assert Zod v4 parsing and `errorMessage`.
3. **Contract test with MSW v2**: Test `FetchApiClient` against MSW v2 handlers for `200`, `204`, `422` Problem Details, HTML `502`, and network errors (`HttpResponse.error()`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `fetch` wrappers common; no automatic async batching. | Move data fetching into `api/` + TanStack Query. |
| **React 18** | StrictMode double-mount exposes missing `signal` forwarding. | Forward `{ signal }` from `queryFn` into `ApiClient.get`. |
| **React 19.3** | `erasableSyntaxOnly` TS 7.0 + `useActionState` + TanStack Query v5.108 `queryOptions`. | Use explicit class fields in `ApiError` and `ApiClient` ports in `api/`. |

---

## 10. Security & Hardening

- **Public env vars**: Never store private keys, client secrets, or signing tokens in `VITE_*` variables—they are readable in the shipped JS bundle.
- **Token isolation**: `FetchApiClient` reads from `TokenStorage` (in-memory) and only attaches `Authorization` if not already overridden.
- **Boundary validation**: Validate untrusted external/partner responses with Zod v4 in `api/` before they reach `model/` or `ui/`.

---

## 11. Real-World Case Study

An enterprise SaaS app had 40+ components calling `fetch` directly with inconsistent `Authorization` headers and no `204` guard. Introducing `ApiClient` (`FetchApiClient` + `FakeApiClient`), `ApiError`, and Zod v4 `queryOptions` in `api/` reduced network boilerplate by 70%, surfaced backend contract drift immediately at the boundary, and enabled deterministic `renderHook` tests in Vitest 5.1.

---

## 12. Interview Q&A

<details>
<summary>1. Why model <code>ApiClient</code> as an interface instead of exporting a concrete <code>fetch</code> function?</summary>
An interface decouples <code>model/</code> from HTTP transport, letting tests inject an in-memory <code>FakeApiClient</code> and allowing transport swaps (e.g., <code>fetch</code> to Axios) without touching view-models or UI.
</details>

<details>
<summary>2. Why should <code>TokenStorage</code> be plain TypeScript rather than React Context?</summary>
<code>ApiClient</code> is called from TanStack Query functions, router loaders, and non-React modules. A plain TS interface lets the client read tokens synchronously without React dependency or extra renders.
</details>

<details>
<summary>3. Why must <code>AbortError</code> and <code>TimeoutError</code> bypass network-error wrapping?</summary>
TanStack Query and <code>useEffect</code> cleanups rely on <code>AbortError</code> to detect intentional cancellation. Wrapping it as <code>status: 0</code> causes false offline error banners.
</details>

<details>
<summary>4. How do you handle an HTML 502 Bad Gateway response in a JSON API client?</summary>
Read <code>res.text()</code> and only call <code>JSON.parse</code> inside a <code>try/catch</code> when <code>content-type</code> includes <code>json</code>; otherwise fall back to <code>res.statusText</code> while preserving <code>status: 502</code>.
</details>

<details>
<summary>5. Why does <code>ApiError</code> assign fields explicitly instead of using TypeScript parameter properties?</summary>
Modern Vite + TypeScript 7.0 configs enable <code>erasableSyntaxOnly</code>, which disallows runtime-emitting TS syntax like constructor parameter properties and enums.
</details>

<details>
<summary>6. Where should Zod v4 response validation live?</summary>
Inside <code>api/</code> (e.g., in resource adapters or <code>queryOptions</code>) so contract mismatches fail loudly at the network boundary before entering <code>model/</code> or <code>ui/</code>.
</details>

<details>
<summary>7. What belongs in <code>VITE_*</code> environment variables?</summary>
Only public configuration such as <code>VITE_API_URL</code> or feature flags. Anything prefixed with <code>VITE_</code> is bundled into public client JavaScript.
</details>

<details>
<summary>8. How does <code>queryOptions</code> from TanStack Query v5.108 improve layering?</summary>
It co-locates the <code>queryKey</code>, <code>queryFn</code>, and Zod v4 parser in <code>api/</code> so <code>model/</code> hooks and router loaders share one type-safe definition.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define a minimal <code>ApiError</code> compatible with <code>erasableSyntaxOnly</code></summary>

```ts
export class ApiError extends Error {
  readonly status: number;
  readonly code?: string;
  constructor(status: number, message: string, code?: string) {
    super(message);
    this.name = "ApiError";
    this.status = status;
    this.code = code;
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Safe query parameter builder on <code>URL</code></summary>

```ts
export function buildApiUrl(base: string, path: string, params?: Record<string, string | number | undefined>) {
  const url = new URL(`${base}${path}`, window.location.origin);
  if (params) {
    for (const [k, v] of Object.entries(params)) {
      if (v !== undefined) url.searchParams.set(k, String(v));
    }
  }
  return url;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement an in-memory <code>FakeTokenStorage</code></summary>

```ts
import type { TokenStorage } from "../api/api-client";

export class MemoryTokenStorage implements TokenStorage {
  private token: string | null = null;
  get() { return this.token; }
  set(token: string | null) { this.token = token; }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Zod v4 boundary parser inside a resource query</summary>

```ts
import { z } from "zod";
import type { ApiClient } from "../api/api-client";

const UserSchema = z.object({ id: z.string(), email: z.string().email() });
export type User = z.infer<typeof UserSchema>;

export async function fetchUser(api: ApiClient, id: string, signal?: AbortSignal): Promise<User> {
  const raw = await api.get<unknown>(`/users/${encodeURIComponent(id)}`, { signal });
  return UserSchema.parse(raw);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Thin container connecting <code>useProjectsViewModel</code> to <code>ProjectList</code></summary>

```tsx
import { useProjectsViewModel } from "../model/useProjectsViewModel";
import { ProjectList } from "../ui/ProjectList";
import type { ApiClient } from "../api/api-client";

export function ProjectsContainer({ api }: { api: ApiClient }) {
  const vm = useProjectsViewModel(api, { status: "open" });
  return (
    <ProjectList
      projects={vm.projects}
      isLoading={vm.isLoading}
      errorMessage={vm.errorMessage}
      onRetry={vm.refetch}
    />
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): MSW v2 test verifying HTML 502 error resilience</summary>

```ts
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";
import { afterAll, afterEach, beforeAll, describe, expect, it } from "vitest";
import { FetchApiClient } from "../api/api-client";

const server = setupServer(
  http.get("/api/ping", () => new HttpResponse("<html>502 Bad Gateway</html>", { status: 502 })),
);
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe("FetchApiClient", () => {
  it("preserves HTTP 502 status when body is HTML", async () => {
    const client = new FetchApiClient("/api", { get: () => null, set: () => {} });
    await expect(client.get("/ping")).rejects.toMatchObject({ name: "ApiError", status: 502 });
  });
});
```
</details>

---

**Navigation:** [← Previous: Axios](./01-axios.md) | [Module Index](./README.md) | [Next: Authentication →](./03-authentication.md)
