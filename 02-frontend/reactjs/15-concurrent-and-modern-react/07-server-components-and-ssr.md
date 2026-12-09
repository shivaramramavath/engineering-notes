# Server Components and SSR

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 18+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Server Components (RSC) run exclusively on the server and ship **zero component JS** to the browser. Client Components (`"use client"`) are SSR'd for initial HTML and hydrated in the client bundle.

---

## 1. Concept Overview

Traditional Vite SPAs use **Client-Side Rendering (CSR)**: the browser downloads an empty HTML shell + JS bundle, executes React, fetches data, and paints. **SSR (Server-Side Rendering)** and **RSC (React Server Components)** move rendering work to the server for faster First Contentful Paint (FCP), SEO, and smaller client bundles:

```text
CSR: request ─► empty HTML + JS ─► download JS ─► render ─► fetch ─► paint
SSR: request ─► server renders HTML ─► paint immediately ─► download JS ─► hydrateRoot ─► interactive
RSC: server runs Server Components (0 KB JS) + serializes Flight payload ─► client hydrates "use client" islands
```

In our layered architecture:
- **`domain/`** stays 100% pure TypeScript—safe to run on **both** server and client.
- **`api/`** splits cleanly: server-only DB/SDK calls stay in Server Components or `"use server"` Server Functions (guarded by `import "server-only"`), while client `ApiClient` interfaces run in the browser.
- **`model/`** & **`state/`** live in `"use client"` interactive islands (pushed as deep in the tree as possible).
- **`ui/`** stays purely presentational—display-only components can be Server Components with zero client JS!

---

## 2. Key Mechanics & Architecture

| Strategy | HTML Produced | JS Shipped for Component | Interactive Without JS? |
|---|---|---|---|
| **CSR** | Empty `<div id="root">` | 100% | No |
| **SSR / Streaming SSR** | Full HTML (or streamed `<Suspense>` chunks) | 100% (needed for `hydrateRoot`) | Read-only until hydrated |
| **RSC (Server Components)** | Serialized RSC Flight payload (+ SSR HTML) | **0%** for Server Components | Server `<form action={fn}>` works progressively |

### Boundary Rules (`"use client"` & `"use server"`)
1. **`"use client"`**: Marks the entry point into the client bundle. Everything it imports becomes client code.
2. **Serializable Props**: Server -> Client props must be serializable (strings, numbers, plain objects/arrays, Dates, Promises)—never functions or class instances (except `"use server"` Server Functions).
3. **Composition via `children`**: A Client Component cannot `import` a Server Component directly, but a Server Component can pass a `<ServerWidget />` into `<ClientSidebar>{children}</ClientSidebar>`.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Server Components execute once per request/build on the server; Client Components render on server (SSR) and hydrate on client. |
| **Batching Semantics** | Streaming SSR flushes `<Suspense>` boundaries independently as promises resolve. |
| **StrictMode Behavior** | Double-renders Client Components in dev; detects hydration mismatches with detailed diffs in React 19. |
| **React Compiler Impact** | Compiler 1.0 optimizes Client Components; Server Components run once per render on the server. |

---

## 3. Real-World Code Examples

### Example 1: SSR Streaming & `hydrateRoot`

```tsx
// Server entry (framework-managed)
import { renderToPipeableStream } from "react-dom/server";

const stream = renderToPipeableStream(<App />, {
  onShellReady() {
    stream.pipe(res);
  },
});

// Client entry
import { hydrateRoot } from "react-dom/client";
hydrateRoot(document.getElementById("root")!, <App />);
```

### Example 2: Server Component Composing a Client Island

```tsx
// src/features/posts/ui/PostArticle.tsx (Server Component — 0 KB client JS)
import { LikeButton } from "./LikeButton";
import { parseMarkdown } from "../domain/markdown"; // Heavy parser stays on server!

export async function PostArticle({ postId }: { postId: string }) {
  const post = await db.posts.findById(postId);
  const htmlSummary = parseMarkdown(post.summary);

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{htmlSummary}</p>
      <LikeButton initialLikes={post.likes} />
    </article>
  );
}
```

```tsx
// src/features/posts/ui/LikeButton.tsx (Client Island)
"use client";

import { useState } from "react";

export function LikeButton({ initialLikes }: { initialLikes: number }) {
  const [likes, setLikes] = useState(initialLikes);
  return (
    <button type="button" onClick={() => setLikes((n) => n + 1)}>
      Likes: {likes}
    </button>
  );
}
```

### Example 3: Server Function (`"use server"`) with Auth & Zod Validation

Every `"use server"` function is a public HTTP endpoint—always authenticate, authorize, and validate with `domain/` Zod schemas.

```ts
// src/features/projects/api/createProjectAction.ts
"use server";

import { z } from "zod";

const schema = z.object({ name: z.string().trim().min(2).max(80) });

export async function createProjectAction(formData: FormData) {
  const session = await requireAuthSession(); // Authenticate + authorize
  const parsed = schema.parse({ name: formData.get("name") }); // Validate untrusted input
  await db.projects.create({ name: parsed.name, ownerId: session.userId });
}
```

### Example 4: Failure Mode & Fix — Hydration Mismatch

```tsx
// BAD: Server and client produce different values on initial render
function BadClock() {
  return <p>{typeof window !== "undefined" ? new Date().toLocaleTimeString() : "Loading"}</p>;
}

// GOOD: Render deterministic placeholder first, then update in useEffect (or useId for IDs)
function GoodClock() {
  const [time, setTime] = useState<string | null>(null);
  useEffect(() => {
    setTime(new Date().toLocaleTimeString());
  }, []);
  return <p>{time ?? "—"}</p>;
}
```

```text
Output (React 19 hydration mismatch check):
BadClock  -> Console warning with React 19 diff: Server "Loading" !== Client "12:40:05 PM"
GoodClock -> Clean hydration, 0 warnings.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Putting `"use client"` at the top-level `App` or `Layout` | Forces the entire subtree into the client JS bundle | Push `"use client"` down to small interactive leaves |
| Calling `new Date()`, `Math.random()`, or `window` in initial render | Causes SSR/client hydration mismatches | Use `useId()` for IDs and `useEffect` for browser-only reads |
| Passing callback functions from Server Component to Client Component | Functions are not serializable across the RSC Flight boundary | Pass serializable data or `"use server"` Server Functions |
| Importing a Server Component inside a `"use client"` file | Pulls server code into the client bundle or fails build | Pass `<ServerChild />` via `children` from a server parent |
| Skipping auth/validation inside `"use server"` functions | Server Functions are public HTTP endpoints callable directly | Always verify session, permissions, and Zod schema inside every `"use server"` function |
| Using module-level mutable variables on the server | Shared across concurrent SSR requests (data leakage!) | Keep request state scoped per request/render |

---

## 5. React Internals: Beneath the Abstraction

1. **RSC Flight Protocol**: Server Components render to a streaming line-delimited payload (`react-server-dom`) containing serialized host elements, promises, and Client Component module references (`$$typeof`). See [Flight Protocol](../16-advanced-react/05-flight-protocol-server-dom.md).
2. **Selective Hydration**: During Streaming SSR, `<Suspense>` boundaries hydrate independently. If a user clicks a hydrated button inside Boundary B while Boundary A is still streaming, React prioritizes Boundary B's hydration immediately.

---

## 6. Performance, Bundling & React Compiler

- **Zero-JS Display Trees**: Moving heavy formatters (Markdown, syntax highlighters, date formatting) into Server Components removes tens or hundreds of kilobytes from the browser bundle.
- **When to Stick with CSR**: Authenticated dashboards, internal admin tools, and offline-first apps with zero SEO requirements are often simpler, cheaper, and faster to iterate on as a Vite CSR SPA.

---

## 7. Accessibility (a11y) & Usability

- **Immediate Semantic HTML**: SSR/RSC delivers real headings, landmarks, and links before JS loads—improving screen reader readiness and progressive enhancement for `<form action={serverFn}>`.
- **Stable Hydration IDs**: Always use `useId()` for `htmlFor` / `aria-labelledby` pairs so server and client IDs match deterministically.

---

## 8. Testing & Verification Patterns

### 1. Testing Async Server Components & Client Islands (Vitest)
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it } from "vitest";
import { LikeButton } from "./LikeButton";

describe("LikeButton (Client Island)", () => {
  it("increments likes on click", async () => {
    render(<LikeButton initialLikes={3} />);
    await userEvent.click(screen.getByRole("button", { name: /likes: 3/i }));
    expect(screen.getByRole("button", { name: /likes: 4/i })).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | Synchronous `renderToString` + `hydrate`; all-or-nothing SSR. | Upgrade to `hydrateRoot` and streaming. |
| **React 18** | Added `renderToPipeableStream`, `hydrateRoot`, selective hydration with `<Suspense>`. | Wrap slow SSR sections in `<Suspense>`. |
| **React 19 (19.0–19.3)** | Stable Server Components & `"use server"` Server Functions, React 19 hydration diff warnings, `onRecoverableError`. | Enforce `server-only` guards and Zod validation on all Server Functions. |

---

## 10. Security & Hardening

- **Treat `"use server"` as Public API Endpoints**: Every Server Function must authenticate the caller, check resource ownership/authorization, and validate `FormData`/arguments with Zod.
- **Prevent Secret Leakage**: Use `import "server-only"` in DB/secret modules so accidental imports into `"use client"` fail at build time.
- **No Request-Global Singletons**: Never store user session tokens or request state in module-level `let` variables on an SSR/RSC server.

---

## 11. Real-World Case Study

**Scenario:** An e-commerce product page shipped 280 kB of Markdown, pricing, and review-formatting JS to the browser, hurting mobile LCP.
- **Layered Solution:**
  1. Kept `domain/pricing.ts` pure and shared.
  2. Rendered the product description, specs, and initial reviews as **Server Components** (0 kB client JS).
  3. Isolated the "Add to Cart" button and interactive variant selector into small `"use client"` islands (`ui/` + `model/`).
  4. Wrapped the slow "Recommended Products" query in `<Suspense>` for Streaming SSR.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between SSR and React Server Components (RSC)?</summary>

**SSR** renders your components to HTML on the server for fast first paint, then ships **all** component JS to hydrate in the browser. **RSC** runs Server Components *only* on the server and ships **zero** JS for them to the browser. They complement each other.

</details>

<details>
<summary>2. What does `"use client"` actually mean?</summary>

It marks the serialization boundary between server and client. Files with `"use client"` (and everything they import) are included in the browser JS bundle, can use hooks/event handlers, and are still SSR'd for initial HTML.

</details>

<details>
<summary>3. Can a Client Component render a Server Component?</summary>

Not by importing it directly, because that would pull server code into the client bundle. Instead, a Server Component parent can pass a rendered Server Component into a Client Component via `children` or a JSX prop.

</details>

<details>
<summary>4. What causes hydration mismatches and how does React 19 report them?</summary>

Mismatches occur when the client's first render produces different HTML than the server (e.g., `Date.now()`, `Math.random()`, `window` checks, invalid HTML nesting). React 19 shows a clear **diff** in the console and triggers `onRecoverableError`.

</details>

<details>
<summary>5. Why is `useId()` important for SSR?</summary>

`useId()` generates deterministic, unique IDs based on the component tree position so server HTML and client hydration produce matching `id` / `aria-*` attributes.

</details>

<details>
<summary>6. What security rules apply to `"use server"` Server Functions?</summary>

A `"use server"` function compiles to a public HTTP endpoint. You must independently authenticate the user, authorize the action, and validate all inputs with Zod—never rely on UI-only checks.

</details>

<details>
<summary>7. How does Streaming SSR improve Time to Interactive?</summary>

Instead of waiting for the slowest database query, the server sends the shell + `<Suspense>` fallbacks immediately and streams chunks as each boundary resolves, while React hydrates interactive regions selectively.

</details>

<details>
<summary>8. When is a plain Vite CSR SPA still the right choice?</summary>

For authenticated dashboards, internal tools, and apps without SEO or public first-load constraints, a Vite CSR SPA avoids server-runtime complexity and cost.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Hydration Mismatch</summary>

Update `Greeting` so it doesn't branch on `typeof window` during initial render.

```tsx
import { useEffect, useState } from "react";

export function Greeting() {
  const [host, setHost] = useState("app");
  useEffect(() => {
    setHost(window.location.hostname);
  }, []);
  return <span>Welcome to {host}</span>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Push `"use client"` to the Leaf</summary>

Keep `ArticlePage` as a Server Component and isolate only the interactive `BookmarkButton` with `"use client"`.

```tsx
// BookmarkButton.tsx
"use client";
import { useState } from "react";
export function BookmarkButton() {
  const [saved, setSaved] = useState(false);
  return <button onClick={() => setSaved((s) => !s)}>{saved ? "Saved" : "Save"}</button>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Compose a Server Component Inside a Client Drawer</summary>

Pass `<ServerSummary />` as `children` into `<ClientDrawer>`.

```tsx
// ServerPage.tsx
export function ServerPage() {
  return (
    <ClientDrawer>
      <ServerSummary />
    </ClientDrawer>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Harden a `"use server"` Function</summary>

Add session authentication and Zod validation to a Server Function.

```ts
"use server";
import { z } from "zod";

const deleteSchema = z.object({ id: z.string().uuid() });

export async function deleteNote(input: unknown, getUser: () => Promise<{ id: string } | null>) {
  const user = await getUser();
  if (!user) throw new Error("Unauthorized");
  const { id } = deleteSchema.parse(input);
  return { deletedId: id, actor: user.id };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Streaming SSR with Independent `<Suspense>` Boundaries</summary>

Structure a page shell so a slow `Recommendations` query never blocks `ProductDetails`.

```tsx
import { Suspense } from "react";

export function ProductPageShell({
  details,
  recommendations,
}: {
  details: React.ReactNode;
  recommendations: React.ReactNode;
}) {
  return (
    <main>
      <Suspense fallback={<p>Loading details…</p>}>{details}</Suspense>
      <Suspense fallback={<p>Loading recommendations…</p>}>{recommendations}</Suspense>
    </main>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): External Store with `getServerSnapshot`</summary>

Provide a deterministic `getServerSnapshot` to `useSyncExternalStore` for SSR safety.

```ts
import { useSyncExternalStore } from "react";

export function useOnlineStatus() {
  return useSyncExternalStore(
    (cb) => {
      window.addEventListener("online", cb);
      window.addEventListener("offline", cb);
      return () => {
        window.removeEventListener("online", cb);
        window.removeEventListener("offline", cb);
      };
    },
    () => navigator.onLine,
    () => true // Deterministic server snapshot
  );
}
```

</details>

---

**Navigation:** [← Previous: 06 — React Compiler](./06-react-compiler.md) | [Module Index](./README.md) | [Next: 08 — View Transitions API →](./08-view-transitions-api.md)
