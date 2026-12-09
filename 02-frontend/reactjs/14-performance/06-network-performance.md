# Network Performance

- **Topic**: `14-performance`
- **React version**: React 19+ (`preload`/`preinit`, `<Suspense>`, Transitions)
- **Tested with**: React 19.3, TanStack Query v5.108, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite emits content-hashed filenames for immutable CDN caching and adds `modulepreload` hints automatically; React 19 provides native `preload()` / `preinit()` resource APIs.

---

## 1. Concept Overview

Even a tiny bundle waits on the network: HTML, JS, CSS, fonts, images, and API calls all cross the wire. Network performance comes down to three levers—**fewer requests**, **smaller requests**, and **starting critical requests earlier**—plus **perceived performance** so unavoidable latency feels fast.

```text
Queueing ──► DNS ──► TCP/TLS Connect ──► Request Sent ──► Waiting (TTFB) ──► Download
```

In our layered architecture:
- **`api/`** owns `ApiClient` interfaces, `AbortSignal` cancellation, `queryOptions` (`staleTime`, `gcTime`), and parallel fetching.
- **`model/`** owns route-level prefetching, debounced search queries, and `keepPreviousData` / optimistic updates.
- **`ui/`** renders layout-matched skeletons, `fetchPriority="high"` hero images, and pure event callbacks (`onPrefetchIntent`).

---

## 2. Key Mechanics & Architecture

| Slow Phase (DevTools) | Typical Root Cause | Primary Fix |
| :--- | :--- | :--- |
| **Waiting (TTFB)** | Slow backend, cold start, no CDN | Edge/CDN caching, faster API, `stale-while-revalidate` |
| **Content Download** | Uncompressed JSON, oversized payload | Brotli (`br`), pagination, sparse fields |
| **Connect (DNS/TLS)** | Extra third-party origins | `<link rel="preconnect">`, self-host fonts/assets |
| **Waterfall (Staircase)** | Sequential `await`s or fetch-on-mount chains | Route loaders, `Promise.all`, hover prefetching |

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Resource hints (`preconnect`, `preload`) execute during HTML parse; `queryClient.prefetchQuery` runs on hover/route-match before render. |
| **Batching Semantics** | TanStack Query v5 automatically deduplicates simultaneous identical `queryKey` fetches into one HTTP request. |
| **StrictMode Behavior** | Dev `<StrictMode>` double-mounts effects; forwarding `AbortSignal` to `fetch` cancels redundant in-flight dev requests cleanly. |
| **React Compiler Impact** | React Compiler 1.0 stabilizes `onPrefetchIntent` callbacks passed to `ui/` links without manual `useCallback`. |

---

## 3. Real-World Code Examples

### Layered `api/` Query Options with `AbortSignal` & `staleTime`

```ts
// src/features/projects/domain/project.ts
export interface ProjectSummary {
  id: string;
  name: string;
  updatedAt: string;
}
```

```ts
// src/features/projects/api/projectQueries.ts
import { keepPreviousData, queryOptions } from "@tanstack/react-query";
import type { ProjectSummary } from "../domain/project";

export interface ProjectApiClient {
  list(search: string, signal?: AbortSignal): Promise<ProjectSummary[]>;
  getById(id: string, signal?: AbortSignal): Promise<ProjectSummary>;
}

export const projectKeys = {
  all: ["projects"] as const,
  list: (search: string) => ["projects", "list", search] as const,
  detail: (id: string) => ["projects", "detail", id] as const,
};

export const projectListQuery = (client: ProjectApiClient, search: string) =>
  queryOptions({
    queryKey: projectKeys.list(search),
    queryFn: ({ signal }) => client.list(search, signal),
    staleTime: 60_000,
    gcTime: 5 * 60_000,
    placeholderData: keepPreviousData,
  });

export const projectDetailQuery = (client: ProjectApiClient, id: string) =>
  queryOptions({
    queryKey: projectKeys.detail(id),
    queryFn: ({ signal }) => client.getById(id, signal),
    staleTime: 60_000,
  });
```

### Hover Prefetching Without Coupling `ui/` to TanStack Query

```tsx
// src/features/projects/ui/ProjectLinkItem.tsx (UI ONLY — zero Query/Router imports)
export interface ProjectLinkItemProps {
  id: string;
  name: string;
  onPrefetch: (id: string) => void;
  onOpen: (id: string) => void;
}

export function ProjectLinkItem({ id, name, onPrefetch, onOpen }: ProjectLinkItemProps) {
  return (
    <li>
      <button
        type="button"
        onMouseEnter={() => onPrefetch(id)}
        onFocus={() => onPrefetch(id)}
        onClick={() => onOpen(id)}
      >
        {name}
      </button>
    </li>
  );
}
```

```tsx
// src/features/projects/model/useProjectListViewModel.ts
import { useQuery, useQueryClient } from "@tanstack/react-query";
import { projectDetailQuery, projectListQuery, type ProjectApiClient } from "../api/projectQueries";

export function useProjectListViewModel(client: ProjectApiClient, search: string) {
  const queryClient = useQueryClient();
  const listQuery = useQuery(projectListQuery(client, search));

  const prefetchProject = (id: string) => {
    void queryClient.prefetchQuery(projectDetailQuery(client, id));
  };

  return {
    projects: listQuery.data ?? [],
    isFetching: listQuery.isFetching,
    prefetchProject,
  };
}
```

### HTTP Caching & Resource Hints (`index.html` + CDN)

```http
# Hashed JS/CSS assets (e.g. /assets/index-a1b2c3.js)
Cache-Control: public, max-age=31536000, immutable

# index.html (must revalidate so users discover new chunk hashes)
Cache-Control: no-cache
```

```html
<!-- index.html -->
<link rel="preconnect" href="https://api.example.com" crossorigin />
<link rel="preload" href="/fonts/inter-latin.woff2" as="font" type="font/woff2" crossorigin />
```

```text
Output (Network behavior):
1. Hovering ProjectLinkItem calls prefetchProject(id), warming TanStack Query cache before click.
2. Typing fast aborts previous in-flight `client.list` requests via `AbortSignal`.
3. `placeholderData: keepPreviousData` keeps existing rows visible instead of flashing empty.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Long `max-age` on `index.html`** | Users stay stuck on stale HTML referencing old chunk hashes. | Set `Cache-Control: no-cache` on `index.html` and `immutable` on hashed assets. |
| **Missing `crossorigin` on font `<link rel="preload">`** | Browser fetches the font twice (anonymous preload + CORS font request). | Always add `crossorigin` to font preloads. |
| **Fetching inside `ui/` list items (N+1 waterfall)** | Triggers one HTTP request per row on mount. | Batch-fetch in `api/`/`model/` and pass plain data props to `ui/`. |
| **Preloading too many non-critical assets** | Competes with LCP image and main JS for bandwidth. | Preload only 1–2 critical fonts or the LCP image. |
| **Firing un-debounced, un-canceled search requests** | Out-of-order responses overwrite newer results. | Debounce input in `model/` and forward `AbortSignal` in `api/`. |
| **Caching user-specific API responses in shared CDNs** | Leaks private data across users. | Use `Cache-Control: private` or `no-store` for authenticated endpoints. |

---

## 5. React Internals: Beneath the Abstraction

- **React 19 Resource Hints (`preload`, `preinit`)**: `import { preload, preinit } from "react-dom"` lets components/containers declaratively inject `<link rel="preload">` or `<link rel="stylesheet">` hoisted to `<head>` with deduplication.
- **TanStack Query `gcTime` vs. `staleTime`**: `staleTime` controls how long cached data is considered fresh (skipping network refetches); `gcTime` (formerly `cacheTime` in v4) controls how long inactive cache entries stay in memory before garbage collection.

---

## 6. Performance, Bundling & React Compiler

- **HTTP/2 & HTTP/3 Multiplexing**: Requests share one connection, making old HTTP/1.1 hacks (domain sharding, sprites, single-giant-bundle) counterproductive.
- **Compression**: Verify `content-encoding: br` (Brotli) or `gzip` on HTML, JS, CSS, SVG, and API JSON; never re-compress binary formats (`woff2`, `avif`, `webp`).
- **Perceived Speed**: Combine layout-matched skeletons, `keepPreviousData`, and optimistic mutations so 400 ms network latency feels instantaneous.

---

## 7. Accessibility (a11y) & Usability

- **Skeletons & Status Announcements**: Mark loading skeletons with `aria-busy="true"` and provide a polite `aria-live="polite"` region when background updates complete.
- **Offline / Slow Network Resilience**: Surface clear retry actions (`onRetry`) in `ui/` error banners rather than silent spinners when `navigator.onLine` or requests fail.

---

## 8. Testing & Verification Patterns

```ts
// src/features/projects/model/useProjectListViewModel.test.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { ReactNode } from "react";
import type { ProjectApiClient } from "../api/projectQueries";
import { useProjectListViewModel } from "./useProjectListViewModel";

describe("useProjectListViewModel", () => {
  it("loads projects via injected ApiClient fake", async () => {
    const fakeClient: ProjectApiClient = {
      list: vi.fn().mockResolvedValue([{ id: "1", name: "Roadmap", updatedAt: "2026-12-01" }]),
      getById: vi.fn(),
    };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useProjectListViewModel(fakeClient, ""), { wrapper });
    await waitFor(() => expect(result.current.projects).toHaveLength(1));
    expect(result.current.projects[0].name).toBe("Roadmap");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Query v4** | `cacheTime`, positional args, manual `<head>` tags | Upgrade to single-object Query v5 API (`gcTime`, `placeholderData: keepPreviousData`). |
| **React 18 + Query v5** | Concurrent transitions + `useSuspenseQuery` | Replace `suspense: true` in `useQuery` with `useSuspenseQuery`. |
| **React 19 (19.3)** | Native `preload`/`preinit` from `react-dom`; `<link precedence>` | Hoist critical stylesheets and font preloads cleanly without third-party head managers. |

---

## 10. Security & Hardening

- **Private Cache Headers**: Never cache authenticated or PII responses with `Cache-Control: public`; enforce `private, no-store` on sensitive endpoints.
- **Trusted Origins Only**: Only add `preconnect` for origins you control or strictly trust; every third-party origin adds DNS/TLS latency and privacy exposure.

---

## 11. Real-World Case Study

**Scenario**: A project portal felt sluggish when navigating between list and detail views on mobile 4G.
- **Root Cause**: `staleTime` defaulted to `0` (refetching on every back-navigation), detail fetches started only *after* lazy route mount, and search fired a request per keystroke without `AbortSignal`.
- **Fix**: Added `staleTime: 60_000`, `placeholderData: keepPreviousData`, `AbortSignal` forwarding in `api/`, and hover `prefetchQuery` wired through `model/`. Perceived navigation became near-instant.

---

## 12. Interview Q&A

<details>
<summary>1. Why should `index.html` use `Cache-Control: no-cache` while JS/CSS chunks use `immutable`?</summary>

Hashed JS/CSS filenames change whenever their content changes, so they can be cached for a year (`max-age=31536000, immutable`). `index.html` has a fixed URL and points to those hashed chunks, so browsers must revalidate it (`no-cache`) to discover new deploys.
</details>

<details>
<summary>2. What is the difference between `preload`, `prefetch`, and `preconnect`?</summary>

`preconnect` opens DNS + TCP + TLS early to an origin. `preload` fetches a high-priority resource needed for the *current* page (like a critical font or LCP image). `prefetch` fetches a low-priority resource likely needed for a *future* navigation.
</details>

<details>
<summary>3. Why does forgetting `crossorigin` on a font preload cause double downloads?</summary>

Fonts are always fetched in CORS mode by CSS `@font-face`. A `<link rel="preload" as="font">` without `crossorigin` uses non-CORS credentials mode, so the browser treats them as two different requests and downloads the font twice.
</details>

<details>
<summary>4. How does `staleTime` differ from `gcTime` in TanStack Query v5?</summary>

`staleTime` determines how long cached data is considered fresh (avoiding background refetches). `gcTime` (formerly `cacheTime`) determines how long inactive query data remains in memory before garbage collection.
</details>

<details>
<summary>5. How do you eliminate request waterfalls in React apps?</summary>

Hoist fetches to route loaders or parent containers, run independent requests in parallel (`Promise.all` / `useQueries`), avoid nested fetch-on-mount components, and prefetch data alongside lazy chunks on hover/focus.
</details>

<details>
<summary>6. Why should `api/` functions accept and forward `AbortSignal`?</summary>

Forwarding `AbortSignal` lets TanStack Query and the browser cancel superseded requests (like rapid search-as-you-type or unmounted views), saving bandwidth and preventing race conditions.
</details>

<details>
<summary>7. What is `stale-while-revalidate` in HTTP caching?</summary>

`Cache-Control: max-age=60, stale-while-revalidate=300` lets the browser/CDN serve a slightly stale response immediately for instant UX while asynchronously refreshing it in the background.
</details>

<details>
<summary>8. How does `keepPreviousData` improve perceived performance?</summary>

In TanStack Query v5, `placeholderData: keepPreviousData` keeps the previous page or search results visible while the next queryKey fetches, preventing jarring blank states or skeleton flashes.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure Font Preload & API Preconnect</summary>

Write the `<head>` tags to preconnect to `https://api.myapp.com` and preload `/fonts/app.woff2`.

```html
<!-- Solution -->
<link rel="preconnect" href="https://api.myapp.com" crossorigin />
<link rel="preload" href="/fonts/app.woff2" as="font" type="font/woff2" crossorigin />
```
</details>

<details>
<summary>Exercise 2 (Easy): Forward `AbortSignal` in an `ApiClient` Method</summary>

Update a `fetchProjects` method so TanStack Query can cancel stale requests.

```ts
// Solution
export async function fetchProjects(query: string, signal?: AbortSignal) {
  const res = await fetch(`/api/projects?q=${encodeURIComponent(query)}`, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Parallel Fetching in `api/`</summary>

Replace two sequential `await` calls with `Promise.all` for a dashboard loader.

```ts
// Solution
export async function loadDashboardSummary(api: { getStats: () => Promise<unknown>; getAlerts: () => Promise<unknown> }) {
  const [stats, alerts] = await Promise.all([api.getStats(), api.getAlerts()]);
  return { stats, alerts };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `queryOptions` with `keepPreviousData` & `staleTime`</summary>

Create a paginated `queryOptions` factory that avoids skeleton flashes on page change.

```ts
// Solution
import { keepPreviousData, queryOptions } from "@tanstack/react-query";

export const usersPageQuery = (page: number, fetchPage: (p: number, s?: AbortSignal) => Promise<unknown>) =>
  queryOptions({
    queryKey: ["users", page] as const,
    queryFn: ({ signal }) => fetchPage(page, signal),
    staleTime: 30_000,
    placeholderData: keepPreviousData,
  });
```
</details>

<details>
<summary>Exercise 5 (Hard): React 19 `preload` Inside a `model/` Container</summary>

Use `preload` from `react-dom` to hint a hero image when a feature container mounts.

```tsx
// Solution
import { preload } from "react-dom";

export function HeroContainer() {
  preload("/images/hero-main.avif", { as: "image", fetchPriority: "high" });
  return <img src="/images/hero-main.avif" width={1200} height={600} alt="Dashboard" />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `prefetchQuery` Wiring in `model/`</summary>

Write a Vitest test verifying `prefetchProject` populates the `QueryClient` cache.

```ts
// Solution
import { QueryClient } from "@tanstack/react-query";
import { expect, it, vi } from "vitest";
import { projectDetailQuery, type ProjectApiClient } from "./projectQueries";

it("warms the query cache on prefetch", async () => {
  const qc = new QueryClient();
  const fake: ProjectApiClient = {
    list: vi.fn(),
    getById: vi.fn().mockResolvedValue({ id: "p1", name: "Core", updatedAt: "2026-12-01" }),
  };
  await qc.prefetchQuery(projectDetailQuery(fake, "p1"));
  expect(qc.getQueryData(["projects", "detail", "p1"])).toEqual({
    id: "p1",
    name: "Core",
    updatedAt: "2026-12-01",
  });
});
```
</details>

---

**Navigation:** [← Previous: 05 — Bundle Optimization](./05-bundle-optimization.md) | [Module Index](./README.md) | [Next: 07 — React Compiler in Practice →](./07-react-compiler-in-practice.md)
