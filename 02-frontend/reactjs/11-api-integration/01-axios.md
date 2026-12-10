# Axios in React

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Adds ~13–15 kB gzipped over zero-cost `fetch`; keep Axios isolated in `api/` behind an `ApiClient` interface so it stays replaceable and tree-shakable out of `ui/` tests.

---

## 1. Concept Overview

Axios is a promise-based HTTP client that smooths over the ergonomics of [`fetch`](./00-fetch.md): it automatically serializes/parses JSON, rejects on non-`2xx` status codes, supports upload progress events (`onUploadProgress`), and provides **request/response interceptors**.

Modern `fetch` plus a small [`ApiClient`](./02-api-client.md) wrapper covers most React apps. Choose Axios when you specifically need upload progress, built-in interceptor chains, or team consistency—and always hide it in `api/` behind an interface so `model/` and `ui/` never import `axios`.

```mermaid
flowchart LR
  UI["ui/UploadPanel (props in, events out)"] --> Model["model/useUploadViewModel"]
  Model --> Port["api/UploadClient (interface)"]
  Port -.->|prod| AxiosImpl["api/AxiosUploadClient (axios.create + interceptors)"]
  Port -.->|test| FakeImpl["api/FakeUploadClient (in-memory)"]
```

---

## 2. Key Mechanics & Architecture

- **Configured instance**: Never mutate the global `axios` default. Call `axios.create({ baseURL, timeout, withCredentials })` once in `api/`. Note that `timeout: 0` (the default) means no timeout.
- **Request interceptors**: Attach `Authorization` headers or correlation IDs before dispatch. Register once at module initialization—never inside React components or `useEffect`.
- **Response interceptors**: Centralize `401` refresh or error mapping, and **always `return Promise.reject(error)`** in the failure branch; omitting it swallows the error and resolves callers with `undefined`.
- **Three-shape error model**:
  1. `err.response`: server replied with non-`2xx` (`status`, `data`).
  2. `err.request`: no reply received (offline, CORS, timeout `ECONNABORTED`, cancel `ERR_CANCELED`).
  3. Neither: request setup bug in client code.
- **Cancellation & progress**: Pass standard `AbortController.signal` (`CancelToken` is deprecated). Use `onUploadProgress` for file upload bars (where `fetch` has no built-in equivalent).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Async side effect in `api/` called by `model/` view-models, TanStack Query `queryFn`, or mutations. |
| **Batching Semantics** | State updates in `then`/`catch` or React Query `onSuccess`/`onError` are automatically batched in React 18/19. |
| **StrictMode Behavior** | Double-mounted effects cancel the first Axios request if `signal` is forwarded; ignore `ERR_CANCELED` (`axios.isCancel(err)`). |
| **React Compiler Impact** | Compiler 1.0 stabilizes upload/retry handlers in `model/` without manual `useCallback`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`AxiosApiClient` + `FakeApiClient`) -> `model/` -> `ui/`

#### 1. `domain/upload.ts` (Pure TypeScript)
```ts
export type UploadResult = { id: string; url: string };

export class HttpClientError extends Error {
  readonly status: number;
  readonly code: string;
  constructor(status: number, code: string, message: string) {
    super(message);
    this.name = "HttpClientError";
    this.status = status;
    this.code = code;
  }
}
```

#### 2. `api/axios-instance.ts` & `api/upload-client.ts` (Interface + Axios + Fake)
```ts
import axios from "axios";
import { HttpClientError, type UploadResult } from "../domain/upload";
import type { TokenStorage } from "./token-storage"; // interface { get(): string | null }

export interface UploadClient {
  uploadFile(file: File, onProgress: (pct: number) => void, signal?: AbortSignal): Promise<UploadResult>;
}

export function createAxiosInstance(tokenStorage: TokenStorage) {
  const http = axios.create({
    baseURL: import.meta.env.VITE_API_URL ?? "/api",
    timeout: 10_000,
    headers: { Accept: "application/json" },
    withCredentials: true,
  });

  http.interceptors.request.use((config) => {
    const token = tokenStorage.get();
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;
  });

  http.interceptors.response.use(
    (res) => res,
    (error: unknown) => {
      if (axios.isAxiosError(error)) {
        if (error.code === "ERR_CANCELED") return Promise.reject(error);
        const status = error.response?.status ?? 0;
        const code = error.code ?? "HTTP_ERROR";
        return Promise.reject(new HttpClientError(status, code, error.message));
      }
      return Promise.reject(error);
    },
  );

  return http;
}

export class AxiosUploadClient implements UploadClient {
  private readonly http: ReturnType<typeof axios.create>;
  constructor(http: ReturnType<typeof axios.create>) {
    this.http = http;
  }

  async uploadFile(
    file: File,
    onProgress: (pct: number) => void,
    signal?: AbortSignal,
  ): Promise<UploadResult> {
    const form = new FormData();
    form.append("file", file);
    const { data } = await this.http.post<UploadResult>("/upload", form, {
      signal,
      onUploadProgress: (e) => {
        if (e.total) onProgress(Math.round((e.loaded / e.total) * 100));
      },
    });
    return data;
  }
}

export class FakeUploadClient implements UploadClient {
  async uploadFile(file: File, onProgress: (pct: number) => void): Promise<UploadResult> {
    onProgress(50);
    onProgress(100);
    return { id: "u-1", url: `https://cdn.fake.test/${encodeURIComponent(file.name)}` };
  }
}
```

#### 3. `model/useUploadViewModel.ts` & `ui/UploadPanel.tsx`
```tsx
// model/useUploadViewModel.ts
import { useRef, useState } from "react";
import axios from "axios";
import type { UploadClient } from "../api/upload-client";

export function useUploadViewModel(client: UploadClient) {
  const [progress, setProgress] = useState(0);
  const [error, setError] = useState<string | null>(null);
  const [isUploading, setIsUploading] = useState(false);
  const controllerRef = useRef<AbortController | null>(null);

  async function startUpload(file: File) {
    controllerRef.current?.abort();
    const controller = new AbortController();
    controllerRef.current = controller;
    setIsUploading(true);
    setError(null);
    setProgress(0);

    try {
      await client.uploadFile(file, setProgress, controller.signal);
    } catch (err: unknown) {
      if (!axios.isCancel(err)) {
        setError(err instanceof Error ? err.message : "Upload failed");
      }
    } finally {
      setIsUploading(false);
    }
  }

  function cancelUpload() {
    controllerRef.current?.abort();
  }

  return { progress, error, isUploading, startUpload, cancelUpload };
}
```

```tsx
// ui/UploadPanel.tsx — Props in, Events out (zero axios/api imports)
type UploadPanelProps = {
  progress: number;
  isUploading: boolean;
  error: string | null;
  onSelectFile: (file: File) => void;
  onCancel: () => void;
};

export function UploadPanel({ progress, isUploading, error, onSelectFile, onCancel }: UploadPanelProps) {
  return (
    <section>
      <input
        type="file"
        disabled={isUploading}
        onChange={(e) => {
          const file = e.target.files?.[0];
          if (file) onSelectFile(file);
        }}
      />
      {isUploading && (
        <div>
          <progress value={progress} max={100} aria-label="Upload progress" />
          <button type="button" onClick={onCancel}>Cancel</button>
        </div>
      )}
      {error && <p role="alert">{error}</p>}
    </section>
  );
}
```

```text
Output:
- Selecting avatar.png invokes AxiosUploadClient -> progress updates 0 -> 50 -> 100.
- Clicking Cancel triggers controller.abort() -> Axios rejects with ERR_CANCELED, ignored by model/.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using global `axios.get(...)` in components | No shared `baseURL`, timeout, or interceptors; leaks transport into `ui/` | Create a single `axios.create(...)` instance inside `api/` behind an interface |
| Registering interceptors inside `useEffect` | Every mount/StrictMode pass stacks duplicate interceptors | Register interceptors once at client creation time |
| Omitting `return Promise.reject(error)` in error interceptor | Swallows the failure and resolves callers with `undefined` | Always re-reject (or return a retried `http(originalConfig)` promise) |
| Assuming `error.response` is always defined | Network failures and timeouts have `error.request`, not `error.response` | Guard with `axios.isAxiosError(err)` and check `err.response` before reading `.status` |
| Using deprecated `CancelToken` | Legacy API removed/deprecated in modern Axios | Pass standard `AbortController.signal` |
| Mixing `axios` and raw `fetch` across features | Produces two incompatible error shapes and auth header paths | Standardize on one HTTP transport inside `api/` |

---

## 5. React Internals: Beneath the Abstraction

By default in browsers, Axios uses `XMLHttpRequest` (which exposes `upload.onprogress` events), though modern Axios also supports `adapter: "fetch"` when streaming is needed. In React, `onUploadProgress` fires asynchronously from the browser's network task queue; React 19 batches any state updates inside the callback and schedules a normal-priority Fiber render. Passing TanStack Query's `({ signal })` into `http.get(url, { signal })` lets React Query abort superseded requests when a component unmounts or query keys change.

---

## 6. Performance, Bundling & React Compiler

- **Bundle impact**: Axios adds ~13–15 kB gzipped. Do not import `axios` in `ui/` files so component unit tests and lazy UI chunks stay lightweight.
- **TanStack Query integration**: Always forward `{ signal }` inside `queryFn` so inactive queries cancel in-flight XHRs immediately.
- **React Compiler 1.0**: Automatically memoizes `onSelectFile` and `onCancel` passed from `model/` to `UploadPanel`.

---

## 7. Accessibility (a11y) & Usability

- Use native `<progress value={progress} max={100} aria-label="Upload progress" />` or `role="progressbar"` with `aria-valuenow` / `aria-valuemax`.
- Disable the file `<input>` while `isUploading` is true and expose a keyboard-accessible **Cancel** button.
- Announce failed uploads via `role="alert"`.

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<UploadPanel progress={42} isUploading error={null} onSelectFile={vi.fn()} onCancel={vi.fn()} />` and assert the progress bar and Cancel button—zero Axios mocks.
2. **View-model test**: Call `renderHook(() => useUploadViewModel(new FakeUploadClient()))` and verify `progress` reaches `100` and `isUploading` resets to `false`.
3. **Interceptor & HTTP test**: Test `createAxiosInstance` with **MSW v2** to verify `Authorization` header injection, `timeout` handling, and `HttpClientError` mapping.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `onUploadProgress` state updates were unbatched outside React events. | Upgrade to React 18+ for automatic batching. |
| **React 18** | StrictMode double-effects expose leaked interceptors if registered in `useEffect`. | Move `axios.create` + interceptors to module/factory level in `api/`. |
| **React 19.3** | Native `fetch` + `AbortSignal.any` covers most apps; Axios remains useful for `onUploadProgress`. | Hide Axios behind `ApiClient` so switching transports never touches `ui/`. |

---

## 10. Security & Hardening

- **Same-origin & CSRF**: Setting `withCredentials: true` sends cookies cross-origin; combine with `SameSite=Lax/Strict` or a CSRF token header, and ensure the server never uses `Access-Control-Allow-Origin: *` with credentials.
- **Token injection**: Read the access token from an in-memory `TokenStorage` interface in the request interceptor—never `localStorage` for long-lived tokens.
- **Error redaction**: Map `AxiosError` to a sanitized `HttpClientError` before surfacing to `ui/` so internal URLs, headers, or `config` objects never leak into UI alerts or error logs.

---

## 11. Real-World Case Study

A media portal suffered duplicate `Authorization` headers and swallowed `500` errors because three teams each registered `axios.interceptors.response.use` inside a root `useEffect` without re-rejecting errors. Consolidating onto a single `createAxiosInstance(tokenStorage)` factory in `api/`, removing global `axios` imports via ESLint `no-restricted-imports`, and wrapping upload calls behind `UploadClient` eliminated the duplicate interceptors and made upload progress testable with `FakeUploadClient`.

---

## 12. Interview Q&A

<details>
<summary>1. When does Axios still have a clear advantage over native <code>fetch</code>?</summary>
When you need built-in upload progress (<code>onUploadProgress</code>) or out-of-the-box request/response interceptor chains without writing a custom wrapper.
</details>

<details>
<summary>2. Why should you never use the global <code>axios</code> import directly?</summary>
Mutating global defaults and interceptors couples unrelated parts of the app. Use <code>axios.create()</code> in <code>api/</code> for isolated base URLs, timeouts, and interceptors.
</details>

<details>
<summary>3. What happens if a response error interceptor forgets <code>return Promise.reject(error)</code>?</summary>
The rejected promise is converted into a resolved promise with <code>undefined</code>, causing callers to treat failed HTTP requests as successes.
</details>

<details>
<summary>4. What are the three failure shapes in Axios?</summary>
(1) <code>err.response</code> (server responded non-2xx), (2) <code>err.request</code> (network/timeout/cancel with no response), and (3) neither (code/config error before sending).
</details>

<details>
<summary>5. Why is registering interceptors inside <code>useEffect</code> an anti-pattern?</summary>
Each mount (and React StrictMode double-mount) adds another interceptor to the stack without removing the previous one, causing duplicate headers or refresh loops.
</details>

<details>
<summary>6. How do you cancel an Axios request in modern React?</summary>
Pass an <code>AbortController</code>'s <code>signal</code> in the request config (<code>http.get(url, { signal })</code>) and ignore <code>axios.isCancel(err)</code> in your error handler.
</details>

<details>
<summary>7. How do you keep Axios out of <code>ui/</code> components?</summary>
Define an <code>ApiClient</code> or <code>UploadClient</code> interface in <code>api/</code>, implement it with Axios, and inject it into a <code>model/</code> view-model hook that passes plain props to <code>ui/</code>.
</details>

<details>
<summary>8. How does Axios integrate with TanStack Query v5?</summary>
Forward the <code>signal</code> provided to <code>queryFn: async ({ signal }) => (await http.get("/items", { signal })).data</code> so stale queries abort automatically.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a configured Axios instance with timeout and credentials</summary>

```ts
import axios from "axios";

export const apiHttp = axios.create({
  baseURL: import.meta.env.VITE_API_URL ?? "/api",
  timeout: 10_000,
  headers: { Accept: "application/json" },
  withCredentials: true,
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Distinguish Axios error shapes safely</summary>

```ts
import axios from "axios";

export function classifyAxiosError(err: unknown): string {
  if (!axios.isAxiosError(err)) return "Unexpected client error";
  if (axios.isCancel(err)) return "Canceled";
  if (err.response) return `Server error ${err.response.status}`;
  if (err.request) return `Network error (${err.code ?? "UNKNOWN"})`;
  return err.message;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Response interceptor that always re-rejects</summary>

```ts
import type { AxiosInstance } from "axios";

export function attachLoggingInterceptor(http: AxiosInstance, log: (status: number) => void) {
  return http.interceptors.response.use(
    (res) => res,
    (error) => {
      if (error?.response?.status) log(error.response.status);
      return Promise.reject(error);
    },
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): TanStack Query queryFn with Axios and Zod v4 validation</summary>

```ts
import { queryOptions } from "@tanstack/react-query";
import { z } from "zod";
import type { AxiosInstance } from "axios";

const ItemSchema = z.object({ id: z.string(), title: z.string() });

export const itemsQueryOptions = (http: AxiosInstance) =>
  queryOptions({
    queryKey: ["items"],
    queryFn: async ({ signal }) => {
      const { data } = await http.get<unknown>("/items", { signal });
      return z.array(ItemSchema).parse(data);
    },
  });
```
</details>

<details>
<summary>Exercise 5 (Hard): Thin container wiring AxiosUploadClient to pure UploadPanel</summary>

```tsx
import { useMemo } from "react";
import { createAxiosInstance, AxiosUploadClient } from "../api/upload-client";
import { useUploadViewModel } from "../model/useUploadViewModel";
import { UploadPanel } from "../ui/UploadPanel";

export function UploadContainer({ getToken }: { getToken: () => string | null }) {
  const client = useMemo(
    () => new AxiosUploadClient(createAxiosInstance({ get: getToken })),
    [getToken],
  );
  const vm = useUploadViewModel(client);
  return (
    <UploadPanel
      progress={vm.progress}
      isUploading={vm.isUploading}
      error={vm.error}
      onSelectFile={vm.startUpload}
      onCancel={vm.cancelUpload}
    />
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): FakeUploadClient test verifying cancellation behavior</summary>

```ts
import { describe, it, expect } from "vitest";
import type { UploadClient } from "../api/upload-client";

describe("Upload cancellation contract", () => {
  it("aborts cleanly when signal is triggered", async () => {
    const controller = new AbortController();
    const slowClient: UploadClient = {
      uploadFile: (_file, _onProgress, signal) =>
        new Promise((_resolve, reject) => {
          signal?.addEventListener("abort", () => reject(new DOMException("Aborted", "AbortError")));
        }),
    };
    const promise = slowClient.uploadFile(new File(["a"], "a.txt"), () => {}, controller.signal);
    controller.abort();
    await expect(promise).rejects.toMatchObject({ name: "AbortError" });
  });
});
```
</details>

---

**Navigation:** [← Previous: Fetch](./00-fetch.md) | [Module Index](./README.md) | [Next: API Client →](./02-api-client.md)
