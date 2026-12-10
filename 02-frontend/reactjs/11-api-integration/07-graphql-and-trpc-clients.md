# GraphQL & tRPC Clients in React

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: tRPC (`@trpc/react-query`) adds ~8 kB over TanStack Query v5.108 with zero codegen; Apollo Client adds ~35 kB+ (`urql` ~12 kB). Keep both behind `api/` interfaces so `ui/` remains framework-agnostic.

---

## 1. Concept Overview

As applications grow, plain REST often suffers from **over-fetching/under-fetching** and **type drift** between backend responses and frontend TypeScript types. Two paradigms solve this cleanly:
- **GraphQL (Apollo Client / urql)**: Schema-driven query language where clients request exact field shapes and Apollo maintains a normalized entity cache (`__typename` + `id`). Best for polyglot, multi-platform APIs (web + mobile + third parties).
- **tRPC (v11+)**: End-to-end TypeScript RPC for fullstack TS monorepos. The client imports **only types** (`import type { AppRouter }`), getting instant autocomplete and compile-time safety over TanStack Query v5.108 with zero runtime schema or codegen.

```mermaid
flowchart LR
  UI["ui/ProjectManager (props in, events out)"] --> Model["model/useProjectViewModel"]
  Model --> Port["api/ProjectGateway (interface)"]
  Port -.->|TS monorepo| Trpc["api/TrpcProjectGateway (tRPC + httpBatchLink)"]
  Port -.->|Multi-platform| Gql["api/ApolloProjectGateway (Apollo InMemoryCache)"]
  Port -.->|test| Fake["api/FakeProjectGateway (in-memory)"]
```

| Dimension | GraphQL (Apollo / urql) | tRPC (v11+ + TanStack Query v5.108) |
| :--- | :--- | :--- |
| **Target Ecosystem** | Polyglot backends & public APIs | Fullstack TypeScript monorepos |
| **Type Safety** | GraphQL Code Generator (build step) | Native TS inference (`import type { AppRouter }`) |
| **Caching** | Normalized entity cache (`__typename:id`) | Document/key cache via TanStack Query |
| **Batching** | Batch link / DataLoader | Built-in `httpBatchLink` |

---

## 2. Key Mechanics & Architecture

- **Zero server code leak in tRPC**: Always use `import type { AppRouter } from "..."` so Vite's bundler strips server imports at build time.
- **Keep clients out of `ui/`**: Never call `trpc.*.useQuery()` or Apollo `useQuery(GQL)` directly inside presentational `ui/` components. Wrap data access in `api/` (`ProjectGateway` interface or `queryOptions`) and call it from `model/` view-models.
- **Auth header injection**: Inject `TokenStorage` (in-memory access token) into tRPC `httpBatchLink.headers()` or Apollo `setContext` link—never read tokens from `localStorage`.
- **Cache updates**: In tRPC/TanStack Query, use `utils.*.cancel()` -> snapshot -> `setData()` -> `onSettled` `invalidate()`. In Apollo, returning `{ id, __typename, ...updatedFields }` from a mutation updates the normalized `InMemoryCache` automatically.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Async RPC/GraphQL calls execute in `api/`/`model/` (queries, mutations, or router loaders). |
| **Batching Semantics** | tRPC `httpBatchLink` coalesces simultaneous queries in the same microtask into one HTTP POST. |
| **StrictMode Behavior** | Double-invoked effects/queries cancel cleanly when `AbortSignal` is forwarded. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes optimistic mutation callbacks in `model/` view-models. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`ProjectGateway` + tRPC/Apollo + Fake) -> `model/` -> `ui/`

#### 1. `domain/project.ts` (Pure TypeScript)
```ts
export type ProjectStatus = "ACTIVE" | "ARCHIVED";
export type Project = { id: string; title: string; status: ProjectStatus };
```

#### 2. `api/project-gateway.ts` (Interface + tRPC Setup + Fake)
```ts
import { createTRPCReact } from "@trpc/react-query";
import { httpBatchLink } from "@trpc/client";
import type { Project } from "../domain/project";
import type { TokenStorage } from "./auth-client";

// Example AppRouter type (in a monorepo: import type { AppRouter } from "../../server/router")
export type AppRouter = {
  project: {
    list: { _def: unknown };
    archive: { _def: unknown };
  };
};

export interface ProjectGateway {
  listProjects(signal?: AbortSignal): Promise<Project[]>;
  archiveProject(id: string): Promise<Project>;
}

export function createTrpcClientInstance(baseUrl: string, tokens: TokenStorage) {
  const trpc = createTRPCReact<AppRouter>();
  const client = trpc.createClient({
    links: [
      httpBatchLink({
        url: `${baseUrl}/trpc`,
        headers() {
          const token = tokens.get();
          return token ? { Authorization: `Bearer ${token}` } : {};
        },
      }),
    ],
  });
  return { trpc, client };
}

export class FakeProjectGateway implements ProjectGateway {
  private items: Project[] = [
    { id: "p-1", title: "API Layer", status: "ACTIVE" },
    { id: "p-2", title: "Auth PKCE", status: "ACTIVE" },
  ];

  async listProjects(): Promise<Project[]> {
    return [...this.items];
  }

  async archiveProject(id: string): Promise<Project> {
    const found = this.items.find((p) => p.id === id);
    if (!found) throw new Error("Project not found");
    const updated: Project = { ...found, status: "ARCHIVED" };
    this.items = this.items.map((p) => (p.id === id ? updated : p));
    return updated;
  }
}
```

#### 3. `api/apollo-gateway.ts` (Apollo Client Adapter implementing the same `ProjectGateway` interface)
```ts
import { ApolloClient, InMemoryCache, createHttpLink, gql } from "@apollo/client";
import { setContext } from "@apollo/client/link/context";
import type { Project } from "../domain/project";
import type { TokenStorage } from "./auth-client";
import type { ProjectGateway } from "./project-gateway";

const GET_PROJECTS = gql`
  query GetProjects { projects { id title status } }
`;

const ARCHIVE_PROJECT = gql`
  mutation ArchiveProject($id: ID!) { archiveProject(id: $id) { id title status } }
`;

export function createApolloGateway(uri: string, tokens: TokenStorage): ProjectGateway {
  const authLink = setContext((_, { headers }) => {
    const token = tokens.get();
    return { headers: { ...headers, ...(token ? { authorization: `Bearer ${token}` } : {}) } };
  });

  const client = new ApolloClient({
    link: authLink.concat(createHttpLink({ uri })),
    cache: new InMemoryCache(),
  });

  return {
    listProjects: async (signal) => {
      const res = await client.query<{ projects: Project[] }>({
        query: GET_PROJECTS,
        context: { fetchOptions: { signal } },
      });
      return res.data.projects;
    },
    archiveProject: async (id) => {
      const res = await client.mutate<{ archiveProject: Project }>({
        mutation: ARCHIVE_PROJECT,
        variables: { id },
      });
      if (!res.data) throw new Error("Mutation returned empty data");
      return res.data.archiveProject;
    },
  };
}
```

#### 4. `model/useProjectsViewModel.ts` & `ui/ProjectManager.tsx`
```tsx
// model/useProjectsViewModel.ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import type { ProjectGateway } from "../api/project-gateway";
import type { Project } from "../domain/project";

export function useProjectsViewModel(gateway: ProjectGateway) {
  const queryClient = useQueryClient();
  const query = useQuery({
    queryKey: ["projects"],
    queryFn: ({ signal }) => gateway.listProjects(signal),
  });

  const archiveMutation = useMutation({
    mutationFn: (id: string) => gateway.archiveProject(id),
    onMutate: async (id) => {
      await queryClient.cancelQueries({ queryKey: ["projects"] });
      const prev = queryClient.getQueryData<Project[]>(["projects"]);
      queryClient.setQueryData<Project[]>(["projects"], (old = []) =>
        old.map((p) => (p.id === id ? { ...p, status: "ARCHIVED" } : p)),
      );
      return { prev };
    },
    onError: (_err, _id, ctx) => {
      if (ctx?.prev) queryClient.setQueryData(["projects"], ctx.prev);
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: ["projects"] }),
  });

  return {
    projects: query.data ?? [],
    isLoading: query.isPending,
    archivingId: archiveMutation.isPending ? archiveMutation.variables : null,
    archive: (id: string) => archiveMutation.mutate(id),
  };
}
```

```tsx
// ui/ProjectManager.tsx — Pure UI: Props in, Events out (zero trpc/apollo imports)
type ProjectRow = { id: string; title: string; status: "ACTIVE" | "ARCHIVED" };

type ProjectManagerProps = {
  projects: ProjectRow[];
  isLoading: boolean;
  archivingId: string | null;
  onArchive: (id: string) => void;
};

export function ProjectManager({ projects, isLoading, archivingId, onArchive }: ProjectManagerProps) {
  if (isLoading) return <p aria-busy="true">Loading projects...</p>;
  return (
    <ul>
      {projects.map((p) => (
        <li key={p.id}>
          <span>{p.title} ({p.status})</span>
          {p.status === "ACTIVE" && (
            <button type="button" disabled={archivingId === p.id} onClick={() => onArchive(p.id)}>
              {archivingId === p.id ? "Archiving..." : "Archive"}
            </button>
          )}
        </li>
      ))}
    </ul>
  );
}
```

```text
Output:
- FakeProjectGateway -> renders "API Layer (ACTIVE)" and "Auth PKCE (ACTIVE)".
- Clicking Archive on p-1 -> optimistic update flips status to "ARCHIVED" immediately; onSettled invalidates and confirms.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `trpc` or `gql`/`useQuery` inside `ui/` | Ties presentational components to GraphQL/tRPC providers | Hide behind a `ProjectGateway` interface in `api/` and pass props from `model/` |
| Importing runtime `AppRouter` value instead of `import type` | Bundles server database/secrets code into the browser | Always use `import type { AppRouter }` |
| Reading tokens from `localStorage` in `httpBatchLink`/`setContext` | Exposes tokens to XSS | Read from in-memory `TokenStorage` |
| Creating `QueryClient` / `trpcClient` directly in render without `useState` | Re-creates cache on every root re-render, wiping cached data | Initialize once with `useState(() => ...)` or outside render |
| Omitting `id` and `__typename` in GraphQL mutations | Apollo `InMemoryCache` cannot normalize or auto-update the entity | Always select `id` on GraphQL mutation return types |
| Using `httpBatchLink` for a slow endpoint alongside fast ones | One slow query delays the entire batched HTTP response | Split slow procedures onto a separate non-batched link (`splitLink`) |

---

## 5. React Internals: Beneath the Abstraction

tRPC's `@trpc/react-query` delegates subscriptions, structural sharing, and GC (`gcTime`) to TanStack Query v5.108, while Apollo Client maintains its own normalized `InMemoryCache` observable graph. By exposing both behind a `ProjectGateway` interface in `api/` and orchestrating in `model/`, React 19 components stay decoupled from whichever cache engine is underneath.

---

## 6. Performance, Bundling & React Compiler

- **Bundle footprint**: tRPC + TanStack Query (~8 kB + ~13 kB) is significantly smaller than Apollo Client (~35 kB+); `urql` (~12 kB) is a lighter GraphQL alternative.
- **Query batching**: `httpBatchLink` merges simultaneous mounts into one HTTP request, reducing TLS/HTTP overhead.
- **React Compiler 1.0**: Auto-memoizes `onArchive` callbacks in `model/` so unchanged `ProjectRow` items avoid extra work.

---

## 7. Accessibility (a11y) & Usability

- Disable only the specific row's **Archive** button (`disabled={archivingId === p.id}`) rather than locking the entire list during an optimistic mutation.
- Mark initial loading with `aria-busy="true"` and provide clear status labels (`ACTIVE` / `ARCHIVED`).

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<ProjectManager projects={[...]} isLoading={false} archivingId="p-1" onArchive={vi.fn()} />`—zero Apollo `MockedProvider` or tRPC provider needed.
2. **View-model test**: Test `useProjectsViewModel(new FakeProjectGateway())` with `renderHook` and assert optimistic rollback when `archiveProject` rejects.
3. **Gateway contract test**: Test `createApolloGateway` against MSW v2 `graphql.query(...)` / `graphql.mutation(...)` handlers.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Apollo v3 / tRPC v9 with separate `useQuery` wrappers. | Upgrade to tRPC v11 + TanStack Query v5. |
| **React 18** | Suspense + `useSuspenseQuery` introduced; StrictMode double-renders expose non-memoized `QueryClient`. | Wrap client creation in `useState(() => new QueryClient())`. |
| **React 19.3** | Compiler 1.0 + TanStack Query v5.108 (`gcTime`, single-object options). | Keep GraphQL/tRPC behind `api/` gateway interfaces. |

---

## 10. Security & Hardening

- **Authorization on every resolver/procedure**: Never rely on client-side query hiding. Validate session and ownership on every tRPC procedure and GraphQL resolver.
- **GraphQL query depth & introspection**: Disable introspection and enforce query depth/complexity limits in production to prevent DoS attacks.
- **Token safety**: Inject bearer tokens from `MemoryTokenStorage` (not `localStorage`) in `httpBatchLink` / `setContext`.

---

## 11. Real-World Case Study

A multi-team product used Apollo Client directly in 50+ UI components, making Vitest unit tests slow because every component test needed `<MockedProvider>` with brittle query mocks. Introducing a `ProjectGateway` interface in `api/` and moving queries to `model/` view-models allowed `ui/` tests to run in milliseconds with plain props while letting the backend team migrate internal endpoints from GraphQL to tRPC with zero UI changes.

---

## 12. Interview Q&A

<details>
<summary>1. Why must tRPC clients use <code>import type { AppRouter }</code>?</summary>
Using <code>import type</code> guarantees TypeScript erases the import at compile time so no server-side database, env, or business logic is bundled into the browser.
</details>

<details>
<summary>2. What is the key architectural difference between Apollo Client's cache and TanStack Query/tRPC?</summary>
Apollo's <code>InMemoryCache</code> normalizes entities globally by <code>__typename</code> + <code>id</code>, so updating an entity in one mutation updates every query displaying it. TanStack Query caches by <code>queryKey</code> and updates via invalidation or explicit <code>setQueryData</code>.
</details>

<details>
<summary>3. Why should <code>QueryClient</code> be created inside <code>useState(() => new QueryClient())</code> when inside a component?</summary>
Creating it directly in the render body instantiates a brand-new cache on every render, losing all cached data and subscriptions.
</details>

<details>
<summary>4. When is GraphQL a better fit than tRPC?</summary>
When you have non-TypeScript backends, public/partner APIs, or native iOS/Android clients that need a language-agnostic schema (SDL).
</details>

<details>
<summary>5. What is a common pitfall of tRPC's <code>httpBatchLink</code>?</summary>
Because multiple concurrent queries share one HTTP request, one very slow query delays the response for all fast queries in the same batch. Use <code>splitLink</code> to isolate slow endpoints.
</details>

<details>
<summary>6. How do you test components cleanly without <code>MockedProvider</code>?</summary>
Keep GraphQL/tRPC calls in <code>api/</code> behind a gateway interface, orchestrate them in <code>model/</code> view-models, and keep <code>ui/</code> components pure props-in/events-out.
</details>

<details>
<summary>7. Why must GraphQL mutations return <code>id</code> for automatic cache updates?</summary>
Apollo's normalized cache keys records as <code>TypeName:id</code>. Without <code>id</code>, Apollo cannot match the mutation payload to the cached entity.
</details>

<details>
<summary>8. What security controls are critical for production GraphQL APIs?</summary>
Per-resolver authorization checks, query depth/complexity limiting (to prevent nested DoS queries), and disabling schema introspection in production.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define a framework-agnostic <code>UserGateway</code> interface</summary>

```ts
export type UserSummary = { id: string; name: string };
export interface UserGateway {
  getById(id: string, signal?: AbortSignal): Promise<UserSummary>;
  updateName(id: string, name: string): Promise<UserSummary>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Safe tRPC `headers()` reading from `TokenStorage`</summary>

```ts
import type { TokenStorage } from "../api/auth-client";

export function buildTrpcHeaders(tokens: TokenStorage): Record<string, string> {
  const token = tokens.get();
  return token ? { Authorization: `Bearer ${token}` } : {};
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Optimistic rollback helper for TanStack Query lists</summary>

```ts
import type { QueryClient } from "@tanstack/react-query";

export async function optimisticMapList<T extends { id: string }>(
  qc: QueryClient,
  queryKey: readonly unknown[],
  id: string,
  updater: (item: T) => T,
) {
  await qc.cancelQueries({ queryKey });
  const previous = qc.getQueryData<T[]>(queryKey);
  qc.setQueryData<T[]>(queryKey, (old = []) => old.map((x) => (x.id === id ? updater(x) : x)));
  return { previous };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): MSW v2 GraphQL handler for contract testing</summary>

```ts
import { graphql, HttpResponse } from "msw";

export const projectGqlHandlers = [
  graphql.query("GetProjects", () =>
    HttpResponse.json({ data: { projects: [{ id: "1", title: "Alpha", status: "ACTIVE" }] } }),
  ),
];
```
</details>

<details>
<summary>Exercise 5 (Hard): Test optimistic rollback in <code>useProjectsViewModel</code></summary>

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook, waitFor } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import type { ProjectGateway } from "../api/project-gateway";
import { useProjectsViewModel } from "../model/useProjectsViewModel";

describe("useProjectsViewModel rollback", () => {
  it("rolls back optimistic archive when mutation fails", async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const failingGateway: ProjectGateway = {
      listProjects: async () => [{ id: "p-1", title: "Core", status: "ACTIVE" }],
      archiveProject: async () => { throw new Error("Server 500"); },
    };
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useProjectsViewModel(failingGateway), { wrapper });
    await waitFor(() => expect(result.current.projects).toHaveLength(1));
    act(() => result.current.archive("p-1"));
    await waitFor(() => expect(result.current.projects[0]?.status).toBe("ACTIVE"));
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Thin container connecting <code>useProjectsViewModel</code> to <code>ProjectManager</code></summary>

```tsx
import type { ProjectGateway } from "../api/project-gateway";
import { useProjectsViewModel } from "../model/useProjectsViewModel";
import { ProjectManager } from "../ui/ProjectManager";

export function ProjectManagerContainer({ gateway }: { gateway: ProjectGateway }) {
  const vm = useProjectsViewModel(gateway);
  return (
    <ProjectManager
      projects={vm.projects}
      isLoading={vm.isLoading}
      archivingId={vm.archivingId}
      onArchive={vm.archive}
    />
  );
}
```
</details>

---

**Navigation:** [← Previous: Realtime Communication](./06-realtime-communication.md) | [Module Index](./README.md) | [Next: SSE and Streaming →](./08-sse-and-streaming.md)
