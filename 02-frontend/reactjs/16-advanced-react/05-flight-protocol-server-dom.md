# The React Flight Protocol & Server DOM

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (`react-server-dom-webpack` / `react-server-dom-vite` / `react-server-dom-esm`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Server Components are never shipped to the client bundle; React Compiler 1.0 optimizes both Server Components (per-request) and `"use client"` components.

---

## 1. Concept Overview

Traditional SSR sends **HTML strings**, requiring the browser to download and re-execute the entire JavaScript tree (hydration) and losing client state on full-document navigation.

The **React Flight Protocol** (`react-server-dom-*`) is the streaming wire format powering **React Server Components (RSC)**. Instead of HTML, the server streams a compact, newline-delimited **representation of the React element tree**, substituting `"use client"` components with module manifest pointers (`$L`) and pending async boundaries with Promise chunks (`$@`).

```mermaid
sequenceDiagram
    participant Client as Client (createFromReadableStream)
    participant Server as Server (renderToPipeableStream)
    participant DB as Database / API

    Client->>Server: GET /posts/42 (Accept: text/x-component)
    Server->>DB: Query Post + Comments
    DB-->>Server: Data rows
    Server-->>Client: 1:I["/assets/LikeButton.js",["LikeButton"],""]
    Server-->>Client: 0:["$","article",null,{"children":[["$","h1",null,{"children":"Flight"}],["$","$L1",null,{"id":"42"}]]}]
    Note over Client: Parses stream, loads LikeButton.js,<br/>reconciles Fiber tree without destroying shell state!
```

**Where it sits in the 6-layer architecture:** Put Flight stream fetching behind a **`FlightStreamPort`** interface in `api/`. Server Components act as the server-side composition layer (`model/` + `api/`), passing serialized DTOs as props to strictly presentational `"use client"` `ui/` leaf components.

---

## 2. Key Mechanics & Architecture

| Token / Prefix | Name | Meaning |
| :--- | :--- | :--- |
| `0:`, `1:`, `2:` | **Chunk ID** | Identifies each line-delimited payload chunk in the stream |
| `I` | **Client Reference** | Module manifest entry (`[chunkUrl, [exportName], ""]`) for `"use client"` |
| `$` | **React Element** | Tuple `["$", type, key, props]` representing a JSX element |
| `$L1` | **Lazy Client Ref** | Points to Client Reference chunk `1` so the client loads & mounts it |
| `$@2` | **Promise Chunk** | Placeholder for an unresolved async Promise resolved later in the stream |
| `$F3` | **Server Reference** | Action ID pointer for a `"use server"` Server Function |
| `$Sreact.suspense` | **Suspense Symbol** | Marks a `<Suspense>` boundary for out-of-order streaming |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Server Components execute on the **server** during request handling; Client parses chunks via `createFromReadableStream` and reconciles during **render** |
| **Batching Semantics** | Out-of-order Promise chunks (`$@`) resolve Suspense boundaries independently as chunks arrive |
| **StrictMode Behavior** | Client-side reconciled Flight trees follow standard React 19 StrictMode checks on `"use client"` subtrees |
| **React Compiler Impact** | Server Components execute once per request; Compiler 1.0 primarily eliminates redundant allocations in Client Components |

---

## 3. Real-World Code Examples

### 3.1 Basic: Inspecting a Flight Wire Payload

```text
1:I["/assets/LikeButton.js",["LikeButton"],""]
0:["$","div",null,{"children":[["$","h1",null,{"children":"Deep Dive"}],["$","$L1",null,{"initialLikes":42}]]}]
```

### 3.2 Realistic: Server Composition + Client Leaf (`api/` + `ui/`)

```ts
// features/posts/api/postFlightPort.ts — Flight stream consumer port
import type { ReactNode } from "react";

export interface FlightStreamPort {
  fetchTree: (url: string, signal?: AbortSignal) => Promise<ReactNode>;
}
```

```tsx
// features/posts/ui/LikeButtonView.tsx — "use client" pure UI component
"use client";

export interface LikeButtonViewProps {
  likes: number;
  isPending: boolean;
  onLike: () => void;
}

export function LikeButtonView({ likes, isPending, onLike }: LikeButtonViewProps) {
  return (
    <button type="button" disabled={isPending} onClick={onLike} className="rounded border px-3 py-1">
      ♥ {likes}
    </button>
  );
}
```

```tsx
// features/posts/model/PostServerView.tsx — Server Component (never bundled to client)
import { Suspense } from "react";
import { LikeButtonContainer } from "./LikeButtonContainer"; // "use client" wrapper

export async function PostServerView({ postId, loadPost }: { postId: string; loadPost: (id: string) => Promise<{ title: string; likes: number }> }) {
  const post = await loadPost(postId); // Runs on server; DB client never reaches browser
  return (
    <article className="rounded border p-6">
      <h1 className="text-2xl font-bold">{post.title}</h1>
      <Suspense fallback={<span>Loading actions...</span>}>
        <LikeButtonContainer postId={postId} initialLikes={post.likes} />
      </Suspense>
    </article>
  );
}
```

### 3.3 Edge Case: Out-of-Order Promise Streaming (`$@`)

```text
// Immediate shell:
0:["$","section",null,{"children":[["$","h2",null,{"children":"Dashboard"}],["$","$Sreact.suspense",null,{"fallback":"Loading...","children":"$@1"}]]}]

// Streamed 800ms later when DB resolves:
1:["$","p",null,{"children":"Revenue: $84,000"}]
```

### 3.4 Failure Mode & Fix: Passing Non-Serializable Props Across the Flight Boundary

```tsx
// ✗ Failure: functions/closures and class instances cannot cross the Flight wire!
<LikeButtonContainer onSave={() => console.log("saved")} emitter={new EventTarget()} />

// ✓ Fix: pass JSON-serializable primitives/plain objects or "use server" Server Action references ($F)
<LikeButtonContainer postId="42" initialLikes={10} saveAction={updateLikesAction} />
```

```text
Output (React Server DOM Serialization Error):
Error: Functions cannot be passed directly to Client Components unless you explicitly expose it by marking it with "use server".
```

### 3.5 Modern React 19: Unwrapping Flight Streams with `use(rscPromise)`

```tsx
// features/posts/model/RemoteFlightPanel.tsx
"use client";
import { Suspense, use, type ReactNode } from "react";

function FlightContent({ treePromise }: { treePromise: Promise<ReactNode> }) {
  const tree = use(treePromise); // Suspends until Flight stream shell resolves
  return <>{tree}</>;
}

export function RemoteFlightPanel({ treePromise }: { treePromise: Promise<ReactNode> }) {
  return (
    <Suspense fallback={<p>Streaming view...</p>}>
      <FlightContent treePromise={treePromise} />
    </Suspense>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Passing callbacks/closures from Server to Client Components** | Functions are not serializable over the Flight wire | Pass plain DTOs or `"use server"` Server Actions |
| **Parsing Flight responses with `JSON.parse()`** | Flight uses newline-delimited chunk prefixes (`0:`, `1:I`, `$@`) | Use `createFromReadableStream` from `react-server-dom-*` |
| **Passing secrets/tokens as props to `"use client"`** | All props crossing the `$L` boundary are serialized in plain text in the Flight payload | Filter DTOs in `domain/` before passing to Client Components |
| **Buffering responses in Nginx/Cloudflare** | Reverse-proxy buffering defeats progressive chunked streaming | Disable proxy buffering (`X-Accel-Buffering: no`) |
| **Using `window` or hooks inside Server Components** | Server Components have no DOM or interactive lifecycle | Move browser hooks/events to `"use client"` components |
| **Putting `"use client"` on top-level page shells** | Forces the entire subtree into the client JS bundle | Push `"use client"` down to interactive leaves (`ui/` + thin `model/`) |

---

## 5. React Internals: Beneath the Abstraction

- **Deduplication & Reference Map**: Unlike `JSON.stringify`, Flight tracks an internal Reference Map of serialized objects/elements, emitting back-references (`$0`, `$1`) for shared references to avoid payload bloat.
- **Bundler Manifests**: Bundlers (Vite RSC plugins, Webpack, Rspack) generate a Client Manifest mapping `"use client"` module IDs to chunk URLs so the server emits `1:I[...]` and the client triggers `<link rel="modulepreload">` + dynamic `import()` in parallel with the stream.
- **Reconciling updates**: On soft navigation, React merges the new Flight element tree into the existing Fiber tree—preserving Client Component state (scroll position, input drafts, audio playback).

---

## 6. Performance, Bundling & React Compiler

- **Zero-bundle Server Components**: Heavy libraries (markdown parsers, syntax highlighters, Zod validation on server) stay 100% out of the client JS bundle.
- **Parallel module preloading**: Frameworks scan `$L` chunks during streaming to emit `modulepreload` hints, eliminating network waterfalls.

---

## 7. Accessibility (a11y) & Usability

- **Streaming Suspense fallbacks**: Ensure Suspense fallbacks use `aria-busy="true"` or `role="status"` announcements sparingly so screen readers aren't flooded with live-region updates as out-of-order chunks stream in.
- **Focus preservation**: Because Flight soft navigations update Fibers in place without reloading the document, manage focus explicitly on route headings (`mainRef.current?.focus()`).

---

## 8. Testing & Verification Patterns

```ts
// features/posts/api/flightParser.test.ts — unit test Flight line framing
import { describe, it, expect } from "vitest";

function parseFlightChunks(payload: string) {
  return payload
    .trim()
    .split("\n")
    .map((line) => {
      const idx = line.indexOf(":");
      return { id: line.slice(0, idx), body: line.slice(idx + 1) };
    });
}

describe("Flight chunk parser", () => {
  it("splits chunk IDs and payloads", () => {
    const raw = '1:I["/LikeButton.js",["LikeButton"],""]\n0:["$","h1",null,{"children":"Hi"}]';
    const chunks = parseFlightChunks(raw);
    expect(chunks).toHaveLength(2);
    expect(chunks[0].id).toBe("1");
    expect(chunks[0].body.startsWith("I[")).toBe(true);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | No RSC / Flight protocol | Traditional SSR (`renderToString`) only |
| **React 18** | Experimental Flight protocol & `renderToPipeableStream` | Early Next.js App Router adoption |
| **React 19.3** | Stable RSC, Server Actions (`$F`), `use(Promise)` stream unwrapping | Use `use()` + `<Suspense>` for Flight promises; enforce serializable props |

---

## 10. Security & Hardening

- **Never leak secrets in Client Component props**: Everything in a `$L` prop object is visible in the browser's Network tab (`?_rsc=...`). Use Data Transfer Objects (DTOs) that strip internal fields (`passwordHash`, `internalNotes`).
- **Server Action authorization**: Always re-verify authentication and ownership inside `"use server"` functions—never trust hidden form fields (`postId`) without server-side session checks.
- **Taint APIs**: Use React's `experimental_taintObjectReference` / `taintUniqueValue` where supported to prevent accidental secret serialization.

---

## 11. Real-World Case Study

A documentation platform shipped a 420KB client bundle due to `marked`, `shiki` syntax highlighting, and `zod` schema docs. Moving article rendering to Server Components streamed via Flight:
- **Client JS**: Dropped from 420KB to 38KB (only interactive copy-code buttons and search modal remained `"use client"`).
- **Navigation**: Soft-navigating between docs pages streamed Flight chunks and preserved sidebar scroll state via Fiber reconciliation.

---

## 12. Interview Q&A

<details>
<summary>1. How does the React Flight Protocol differ from traditional SSR HTML?</summary>

Traditional SSR sends raw HTML strings, requiring full JS hydration and replacing the document on navigation. Flight streams a serialized React element tree (`["$", type, key, props]`) with Client Reference pointers (`$L`), allowing zero-JS Server Components and state-preserving Fiber updates on navigation.
</details>

<details>
<summary>2. What do $L, $@, and $F mean in a Flight stream?</summary>

`$L` is a Lazy Client Reference pointing to a `"use client"` module chunk (`I[...]`). `$@` is a placeholder for an unresolved async Promise that resolves in a later chunk. `$F` is a Server Reference pointing to a `"use server"` Server Action.
</details>

<details>
<summary>3. Why can't you pass a regular function prop from a Server Component to a Client Component?</summary>

JavaScript closures capture server-side scope and cannot be serialized over HTTP. Only JSON-serializable data, React elements, built-ins supported by Flight (like `Date`, `Map`, `Set`, `Promise`), and `"use server"` Server Actions can cross the boundary.
</details>

<details>
<summary>4. How does Flight stream out-of-order Suspense content?</summary>

The server immediately streams the outer shell with `$Sreact.suspense` and a `$@1` promise placeholder. When the slow async Server Component resolves, the server streams chunk `1:` on the same open HTTP connection, and the client swaps the fallback seamlessly.
</details>

<details>
<summary>5. Why is passing a full database record as a prop to a Client Component a security risk?</summary>

Flight serializes every prop passed to a `"use client"` component into the plain-text HTTP stream. Sensitive fields (API keys, PII, internal flags) would be exposed in the browser's Network inspector.
</details>

<details>
<summary>6. What happens if a reverse proxy buffers the Flight response?</summary>

Progressive streaming breaks: the browser receives nothing until the slowest async Server Component finishes, defeating Suspense streaming. Configure `X-Accel-Buffering: no` and chunked transfer encoding.
</details>

<details>
<summary>7. Can a Client Component import a Server Component directly?</summary>

No—importing a Server Component inside a `"use client"` file pulls it into the client bundle (and fails if it uses server-only APIs). Instead, pass a Server Component as `children` or a JSX prop from a parent Server Component.
</details>

<details>
<summary>8. How does React 19's use() hook work with Flight streams?</summary>

`createFromReadableStream` returns a Promise (thenable) representing the Flight tree. Calling `use(rscPromise)` inside a Client Component suspends until the stream shell is ready and renders the streamed elements inside `<Suspense>`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify Serializable vs. Non-Serializable Flight Props</summary>

Identify which props are valid across a Server -> Client boundary:

```tsx
<ClientCard
  id="post-1"                         // Valid (string)
  tags={["react", "rsc"]}             // Valid (array of strings)
  createdAt={new Date()}              // Valid (Date supported by Flight)
  onFormat={(s) => s.trim()}          // INVALID (plain closure)
  dbClient={prisma}                   // INVALID (server-only class instance)
/>
```
</details>

<details>
<summary>Exercise 2 (Easy): Parse Client Reference Chunks from Flight Text</summary>

Extract all `I[...]` Client Reference lines from a Flight payload string.

```ts
export function extractClientRefs(flightText: string): string[] {
  return flightText
    .split("\n")
    .filter((line) => /^\d+:I\[/.test(line));
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Safe DTO Mapper Before Crossing the $L Boundary</summary>

Write a `domain/` mapper that strips private server fields before passing props to a Client Component.

```ts
export interface DbUser {
  id: string;
  displayName: string;
  email: string;
  passwordHash: string;
}

export interface PublicUserDto {
  id: string;
  displayName: string;
}

export function toPublicUserDto(user: DbUser): PublicUserDto {
  return { id: user.id, displayName: user.displayName };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Composition Pattern — Server Child Inside Client Wrapper</summary>

Wrap a Server Component inside a Client interactive shell without bundling the Server Component on the client.

```tsx
// ClientAccordion.tsx ("use client")
"use client";
import { useState, type ReactNode } from "react";

export function ClientAccordion({ title, children }: { title: string; children: ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button type="button" onClick={() => setOpen((o) => !o)}>{title}</button>
      {open && <div>{children}</div>}
    </div>
  );
}

// Page.tsx (Server Component): <ClientAccordion title="Details"><ServerDetails /></ClientAccordion>
```
</details>

<details>
<summary>Exercise 5 (Hard): FlightStreamPort Adapter with AbortSignal</summary>

Implement a `FlightStreamPort` fetch wrapper that forwards `AbortSignal` and validates `res.body`.

```ts
import type { ReactNode } from "react";

export interface FlightStreamPort {
  fetchTree: (url: string, signal?: AbortSignal) => Promise<ReactNode>;
}

export function createFetchFlightPort(
  decodeStream: (body: ReadableStream<Uint8Array>) => Promise<ReactNode>
): FlightStreamPort {
  return {
    async fetchTree(url, signal) {
      const res = await fetch(url, { headers: { Accept: "text/x-component" }, signal });
      if (!res.ok || !res.body) throw new Error(`Flight request failed: ${res.status}`);
      return decodeStream(res.body);
    },
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Suspense Streaming Boundary with Error Fallback</summary>

Wrap `RemoteFlightPanel` in an `ErrorBoundary` + `Suspense` so a dropped chunk stream recovers gracefully.

```tsx
import { Suspense, type ReactNode } from "react";
import { ErrorBoundary } from "react-error-boundary";

export function SafeFlightRegion({
  children,
  onRetry,
}: {
  children: ReactNode;
  onRetry: () => void;
}) {
  return (
    <ErrorBoundary
      fallbackRender={({ resetErrorBoundary }) => (
        <div role="alert">
          <p>Stream interrupted.</p>
          <button type="button" onClick={() => { onRetry(); resetErrorBoundary(); }}>Retry</button>
        </div>
      )}
    >
      <Suspense fallback={<div aria-busy="true">Loading stream...</div>}>{children}</Suspense>
    </ErrorBoundary>
  );
}
```
</details>

---

**Navigation:** [← Previous: 04 — Custom Renderers (`react-reconciler`)](./04-custom-renderers-reconciler.md) | [Module Index](./README.md) | [Next: 06 — Micro-Frontends & Module Federation →](./06-micro-frontends-module-federation.md)
