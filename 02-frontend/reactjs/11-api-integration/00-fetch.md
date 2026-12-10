# Fetch API in React

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero-dependency browser/Node primitive (`0 kB` bundle cost); React Compiler 1.0 auto-memoizes view-model callbacks passed to pure `ui/` components.

---

## 1. Concept Overview

`fetch` is the browser's built-in promise-based HTTP primitive. Unlike higher-level libraries, `fetch` is **intentionally low-level**: it resolves as soon as response headers arrive, treats `4xx`/`5xx` HTTP responses as resolved promises, and exposes the response body as a single-use stream.

In a layered React architecture, `fetch` belongs **exclusively in `api/`** behind an [`ApiClient`](./02-api-client.md) interface—never inside `ui/` components or `domain/` business rules.

```mermaid
flowchart LR
  UI["ui/ (Props in, Events out)"] -->|calls action| Model["model/ (useProjectViewModel)"]
  Model -->|depends on interface| Port["api/ApiClient (interface)"]
  Port -.->|prod| FetchImpl["api/FetchApiClient (fetch + AbortSignal)"]
  Port -.->|test| FakeImpl["api/FakeApiClient (in-memory / MSW v2)"]
  FetchImpl -->|validates DTO| Domain["domain/ (Zod v4 schemas)"]
```

**Why wrap `fetch` instead of calling it in components?**
1. Repeating `res.ok`, `JSON.stringify`, `AbortController`, and error normalization in every component creates inconsistent bugs.
2. Direct `fetch` calls couple UI components to network URLs and make unit testing require global stubs instead of injecting a fake `ApiClient`.

---

## 2. Key Mechanics & Architecture

- **Two-step resolution**: `await fetch(url)` resolves when headers arrive. Reading the body (`res.json()`, `res.text()`, `res.blob()`, `res.formData()`, `res.arrayBuffer()`) consumes the underlying stream once; call `res.clone()` first if you must read twice.
- **`res.ok` contract**: `fetch` rejects **only** on network failure (offline, DNS, CORS block, or `AbortError`/`TimeoutError`). A `404` or `500` resolves with `res.ok === false` (`status` outside `200–299`).
- **Payloads & `FormData`**: Plain objects passed to `body` coerce to `"[object Object]"`. Serialize JSON explicitly with `JSON.stringify` + `"Content-Type": "application/json"`. For `FormData` uploads, **omit `Content-Type`** so the browser generates the `multipart/form-data; boundary=...` header.
- **Query strings**: Build with `URLSearchParams` (converting numbers/booleans and skipping `undefined`/`null` so they never serialize as `"undefined"`).
- **Cancellation & timeouts**: `fetch` has no default timeout. Combine `AbortController` with `AbortSignal.timeout(8000)` via `AbortSignal.any([callerSignal, AbortSignal.timeout(8000)])`. Distinguish `AbortError` (normal cancellation) from `TimeoutError` (reportable failure).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Imperative async side effect triggered in event handlers, TanStack Query `queryFn`, or `useEffect` (never during render). |
| **Batching Semantics** | `setState` calls after `await fetch(...)` are automatically batched in React 18/19. |
| **StrictMode Behavior** | Dev double-mount runs effect setup → cleanup (`controller.abort()`) → setup; aborted first request must be ignored, not toasted. |
| **React Compiler Impact** | Compiler 1.0 stabilizes event handlers in `model/`, preventing unnecessary `useEffect` re-subscriptions when callbacks are passed down. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`ApiClient` + `FetchApiClient` + `FakeApiClient`) -> `model/` -> `ui/`

#### 1. `domain/project.ts` (Pure TypeScript + Zod v4)
```ts
import { z } from "zod";

export const ProjectSchema = z.object({
  id: z.string(),
  name: z.string().min(1),
  status: z.enum(["open", "closed"]),
});

export type Project = z.infer<typeof ProjectSchema>;

export class NetworkError extends Error {
  readonly status: number;
  constructor(status: number, message: string) {
    super(message);
    this.name = "NetworkError";
    this.status = status;
  }
}
```

#### 2. `api/api-client.ts` (Interface + Real `fetch` + Fake)
```ts
import { ProjectSchema, NetworkError, type Project } from "../domain/project";

export interface ApiClient {
  getProject(id: string, signal?: AbortSignal): Promise<Project>;
  uploadAttachment(file: File, signal?: AbortSignal): Promise<{ url: string }>;
}

export class FetchApiClient implements ApiClient {
  private readonly baseUrl: string;
  constructor(baseUrl = "/api") {
    this.baseUrl = baseUrl;
  }

  async getProject(id: string, signal?: AbortSignal): Promise<Project> {
    const combined = signal
      ? AbortSignal.any([signal, AbortSignal.timeout(8000)])
      : AbortSignal.timeout(8000);

    const params = new URLSearchParams({ include: "summary" });
    const res = await fetch(`${this.baseUrl}/projects/${encodeURIComponent(id)}?${params}`, {
      headers: { Accept: "application/json" },
      credentials: "same-origin",
      signal: combined,
    });

    if (!res.ok) throw new NetworkError(res.status, `HTTP ${res.status}`);
    if (res.status === 204) throw new NetworkError(204, "Empty response");
    return ProjectSchema.parse(await res.json());
  }

  async uploadAttachment(file: File, signal?: AbortSignal): Promise<{ url: string }> {
    const form = new FormData();
    form.append("file", file);
    // Do NOT set Content-Type; browser adds multipart boundary automatically
    const res = await fetch(`${this.baseUrl}/upload`, { method: "POST", body: form, signal });
    if (!res.ok) throw new NetworkError(res.status, `Upload failed (${res.status})`);
    return res.json() as Promise<{ url: string }>;
  }
}

export class FakeApiClient implements ApiClient {
  private readonly projects = new Map<string, Project>([
    ["p-1", { id: "p-1", name: "React 19 Migration", status: "open" }],
  ]);

  async getProject(id: string): Promise<Project> {
    const found = this.projects.get(id);
    if (!found) throw new NetworkError(404, "Project not found");
    return found;
  }

  async uploadAttachment(file: File): Promise<{ url: string }> {
    return { url: `https://cdn.fake.test/${encodeURIComponent(file.name)}` };
  }
}
```

#### 3. `model/useProjectViewModel.ts` (Composes `ApiClient`, handles race conditions & React 19 `useEffect`)
```ts
import { useEffect, useState } from "react";
import type { ApiClient } from "../api/api-client";
import type { Project } from "../domain/project";

export function useProjectViewModel(projectId: string, api: ApiClient) {
  const [project, setProject] = useState<Project | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setIsLoading(true);
    setError(null);

    api
      .getProject(projectId, controller.signal)
      .then((data) => {
        setProject(data);
        setIsLoading(false);
      })
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === "AbortError") return;
        setError(err instanceof Error ? err.message : "Request failed");
        setIsLoading(false);
      });

    return () => controller.abort();
  }, [projectId, api]);

  return { project, error, isLoading };
}
```

#### 4. `ui/ProjectCard.tsx` (Pure UI: Props in, Events out)
```tsx
type ProjectCardProps = {
  name?: string;
  status?: "open" | "closed";
  isLoading: boolean;
  error: string | null;
  onRetry: () => void;
};

export function ProjectCard({ name, status, isLoading, error, onRetry }: ProjectCardProps) {
  if (isLoading) return <p aria-busy="true">Loading project...</p>;
  if (error) {
    return (
      <div role="alert">
        <p>{error}</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }
  return (
    <article>
      <h2>{name}</h2>
      <span>Status: {status}</span>
    </article>
  );
}
```

```text
Output:
- Initial mount: ProjectCard renders "Loading project..." with aria-busy="true".
- StrictMode dev double-mount: first fetch aborts cleanly (AbortError ignored); second resolves with "React 19 Migration".
- Rapid projectId change p-1 -> p-2: p-1 request is aborted, preventing stale-response race condition.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `fetch` inside `ui/` components | Mixes network transport, URLs, and presentation; impossible to test without global mocks | Put `fetch` in `api/FetchApiClient` behind `ApiClient` interface; pass props to `ui/` |
| Ignoring `res.ok` | `fetch` resolves on `404`/`500`; `res.json()` parses error payload as valid data | Always check `if (!res.ok)` and throw a typed domain/API error |
| Setting `Content-Type: multipart/form-data` on `FormData` | Overwrites the browser-generated `boundary=...` parameter, corrupting uploads | Omit `Content-Type` when `body instanceof FormData` |
| Missing `AbortController` cleanup in `useEffect` | Slow earlier requests overwrite newer state (race condition) | Abort in `useEffect` cleanup and ignore `AbortError` |
| Calling `res.json()` on `204 No Content` | Empty body causes `SyntaxError: Unexpected end of JSON input` | Guard `res.status === 204` or check `res.text()` length first |
| Treating `as Project` as validation | Type assertions are erased at compile time; server drift crashes UI later | Validate boundary payloads with Zod v4 (`ProjectSchema.parse`) |

---

## 5. React Internals: Beneath the Abstraction

When `useEffect` initiates a `fetch`, React schedules the effect to run **after commit** (passive effect phase) so network I/O never blocks paint. If `projectId` changes before the first `fetch` resolves, React runs the previous effect's cleanup (`controller.abort()`) before running the new effect. Calling `setProject` after `await` schedules a normal-priority lane update on the component's Fiber node; if the component already unmounted and aborted, the `AbortError` guard prevents a stale state update.

In production apps, prefer [TanStack Query](../12-server-state/03-tanstack-query.md) in `model/` rather than raw `useEffect`—it passes `({ signal })` into `queryFn` automatically and adds caching, deduplication, and retries.

---

## 6. Performance, Bundling & React Compiler

- **Zero bundle cost**: `fetch`, `AbortController`, `URLSearchParams`, and `FormData` are built into browsers and Node 22+.
- **Parallelism**: Use `Promise.all([api.getUser(signal), api.getProjects(signal)])` or `Promise.allSettled` to avoid request waterfalls.
- **React Compiler 1.0**: Automatically memoizes callbacks and derived view-model objects, so `ProjectCard` does not re-render when parent state unrelated to its props changes.

---

## 7. Accessibility (a11y) & Usability

- Mark async loading regions with `aria-busy="true"` or a polite `aria-live="polite"` status message so screen readers announce loading transitions.
- Render network errors in an element with `role="alert"` and always provide an actionable keyboard-focusable **Retry** `<button type="button">`.
- Never treat user-cancelled `AbortError`s as visible error alerts.

---

## 8. Testing & Verification Patterns

1. **UI props-only test (`ui/ProjectCard.test.tsx`)**: Render `<ProjectCard isLoading={false} error="HTTP 500" onRetry={vi.fn()} />` with `@testing-library/react`—zero `fetch` mocks, zero providers.
2. **View-model test (`model/useProjectViewModel.test.ts`)**: Use `renderHook(() => useProjectViewModel("p-1", new FakeApiClient()))` and assert loading -> resolved `project` state.
3. **Adapter contract test (`api/FetchApiClient.test.ts`)**: Intercept real `fetch` calls at the network boundary with **MSW v2** (`http.get("/api/projects/:id", ...)`), verifying `res.ok`, `204` handling, `AbortError` propagation, and Zod v4 parsing.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `setState` inside `fetch().then(...)` was **not** batched (2 renders per callback). | Upgrade to React 18+ for automatic batching of async callbacks. |
| **React 18** | Automatic batching; StrictMode double-invokes `useEffect` in dev. | Always pair `fetch` in `useEffect` with `AbortController` cleanup. |
| **React 19.3** | `use(promise)` + Suspense + Actions (`useActionState`) reduce manual `useEffect` fetching; `AbortSignal.any` widely supported. | Keep `fetch` in `api/` and pair with TanStack Query or `useActionState` in `model/`. |

---

## 10. Security & Hardening

- **CORS & `credentials`**: `"same-origin"` is the default. Using `credentials: "include"` cross-origin requires the server to return `Access-Control-Allow-Credentials: true` and an explicit `Access-Control-Allow-Origin` (never `*`). In dev, prefer Vite's `server.proxy` to stay same-origin.
- **URL encoding**: Always pass dynamic path segments through `encodeURIComponent(id)` and query params through `URLSearchParams` to prevent path-traversal and query-injection bugs.
- **Never put tokens in query strings**: Query params leak into browser history, server access logs, and `Referer` headers. Use `Authorization` headers or `HttpOnly` cookies.
- **Boundary validation**: Validate untrusted JSON responses with Zod v4 before rendering or storing.

---

## 11. Real-World Case Study

A dashboard originally called `fetch("/api/reports?id=" + id)` directly inside 14 `ui/` components. When `id` contained `&` or when users clicked tabs rapidly, reports rendered out of order and `404` HTML pages triggered `JSON.parse` crashes. Refactoring moved `fetch` into `api/FetchReportClient` (using `URLSearchParams`, `AbortSignal.any`, `res.ok`, and Zod v4), exposed an `ApiClient` interface, and moved orchestration into `model/useReportViewModel`. Component tests dropped from flaky global `fetch` spies to 100% deterministic props-only tests.

---

## 12. Interview Q&A

<details>
<summary>1. Why does <code>fetch</code> not reject on a 404 or 500 response?</summary>
By specification, <code>fetch</code> only rejects on network-level failures (DNS, offline, CORS, abort). A 404 or 500 is a valid HTTP response, so you must check <code>res.ok</code> (status 200–299).
</details>

<details>
<summary>2. Why should you omit <code>Content-Type</code> when uploading <code>FormData</code> with <code>fetch</code>?</summary>
The browser must automatically generate <code>Content-Type: multipart/form-data; boundary=----...</code>. Setting it manually drops the boundary, causing the server parser to fail.
</details>

<details>
<summary>3. How do you prevent race conditions when fetching in <code>useEffect</code>?</summary>
Create an <code>AbortController</code> per effect run, pass <code>controller.signal</code> to <code>fetch</code>, abort in the cleanup function, and ignore <code>AbortError</code> in the <code>catch</code> block.
</details>

<details>
<summary>4. What is the difference between <code>AbortError</code> and <code>TimeoutError</code>?</summary>
User/cleanup cancellation via <code>controller.abort()</code> rejects with <code>DOMException("...", "AbortError")</code> (usually ignored). <code>AbortSignal.timeout(ms)</code> rejects with <code>TimeoutError</code> (a real failure to surface or retry).
</details>

<details>
<summary>5. Why does <code>res.json()</code> fail if called twice or on a 204 response?</summary>
The response body is a single-use <code>ReadableStream</code>; reading it locks and drains it (use <code>res.clone()</code> first if needed twice). A <code>204 No Content</code> has an empty body, so <code>res.json()</code> throws a <code>SyntaxError</code>.
</details>

<details>
<summary>6. Why wrap <code>fetch</code> behind an <code>ApiClient</code> interface instead of calling it in <code>ui/</code>?</summary>
Dependency inversion keeps <code>ui/</code> pure (props in, events out), centralizes headers/auth/error normalization in <code>api/</code>, and lets <code>model/</code> tests inject a <code>FakeApiClient</code> without mocking globals.
</details>

<details>
<summary>7. How does <code>credentials: "include"</code> interact with CORS?</summary>
The server must respond with <code>Access-Control-Allow-Credentials: true</code> and an exact <code>Access-Control-Allow-Origin</code> origin—wildcards (<code>*</code>) are rejected by the browser.
</details>

<details>
<summary>8. Why is <code>await res.json() as User</code> unsafe at runtime?</summary>
TypeScript assertions are erased at compile time. If the backend renames or omits a field, the UI crashes downstream. Use a Zod v4 schema at the <code>api/</code> boundary.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Safe JSON wrapper with 204 and non-JSON error handling</summary>

```ts
export async function fetchJson<T>(url: string, init?: RequestInit): Promise<T | undefined> {
  const res = await fetch(url, init);
  if (!res.ok) {
    const text = await res.text().catch(() => "");
    throw new Error(`HTTP ${res.status}: ${text || res.statusText}`);
  }
  if (res.status === 204) return undefined;
  return (await res.json()) as T;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Build encoded query strings skipping nullish values</summary>

```ts
export function buildQuery(params: Record<string, string | number | boolean | null | undefined>): string {
  const search = new URLSearchParams();
  for (const [k, v] of Object.entries(params)) {
    if (v !== undefined && v !== null) search.set(k, String(v));
  }
  const qs = search.toString();
  return qs ? `?${qs}` : "";
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Combine caller AbortSignal with an 8-second timeout</summary>

```ts
export async function fetchWithTimeout(url: string, callerSignal?: AbortSignal): Promise<Response> {
  const timeoutSignal = AbortSignal.timeout(8000);
  const signal = callerSignal ? AbortSignal.any([callerSignal, timeoutSignal]) : timeoutSignal;
  const res = await fetch(url, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Blob file download with object URL cleanup</summary>

```ts
export async function downloadReport(url: string, filename: string): Promise<void> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`Download failed: ${res.status}`);
  const blob = await res.blob();
  const objectUrl = URL.createObjectURL(blob);
  try {
    const link = document.createElement("a");
    link.href = objectUrl;
    link.download = filename;
    link.click();
  } finally {
    URL.revokeObjectURL(objectUrl);
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered search view-model with FakeApiClient</summary>

```tsx
import { useEffect, useState } from "react";

export interface SearchClient {
  search(query: string, signal?: AbortSignal): Promise<string[]>;
}

export function useSearchViewModel(query: string, client: SearchClient) {
  const [results, setResults] = useState<string[]>([]);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!query.trim()) { setResults([]); return; }
    const controller = new AbortController();
    client
      .search(query, controller.signal)
      .then((items) => { setResults(items); setError(null); })
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === "AbortError") return;
        setError(err instanceof Error ? err.message : "Search failed");
      });
    return () => controller.abort();
  }, [query, client]);

  return { results, error };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Parallel fetch with partial-failure resilience</summary>

```ts
export async function loadDashboard(
  fetchSummary: () => Promise<{ total: number }>,
  fetchAlerts: () => Promise<string[]>,
) {
  const [summaryRes, alertsRes] = await Promise.allSettled([fetchSummary(), fetchAlerts()]);
  return {
    summary: summaryRes.status === "fulfilled" ? summaryRes.value : null,
    alerts: alertsRes.status === "fulfilled" ? alertsRes.value : [],
    hasPartialError: summaryRes.status === "rejected" || alertsRes.status === "rejected",
  };
}
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Axios →](./01-axios.md)
