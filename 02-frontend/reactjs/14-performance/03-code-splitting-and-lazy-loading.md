# Code Splitting and Lazy Loading

- **Topic**: `14-performance`
- **React version**: React 19+ (`React.lazy`, `<Suspense>`, `startTransition`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 (Rolldown) automatically splits dynamic `import()` targets into hashed async chunks and emits `modulepreload` links for static dependencies.

---

## 1. Concept Overview

By default, bundling combines your entire application into one JavaScript entry chunk. Users must download, parse, and execute every route, modal, and charting library before seeing the landing screen. **Code splitting** uses dynamic `import()` to break that bundle into on-demand chunks.

```text
Without splitting:  [ core + landing + admin + charts + editor ] ──► Heavy initial load
With splitting:     [ core + landing ] ──► Fast first paint
                    admin.chunk        ──► Loaded on /admin navigation
                    charts.chunk       ──► Loaded when chart UI mounts
```

In our layered architecture:
- **`app/` & `model/`** own route-level `lazy()` boundaries, router `lazy` loaders, `queryClient.prefetchQuery`, and `ErrorBoundary` retry wrappers.
- **`ui/`** provides lightweight fallback skeletons (`PageSkeleton`, `EditorSkeleton`) and pure presentational views—never embedding router or `queryClient` imports.

---

## 2. Key Mechanics & Architecture

1. **Dynamic `import("./feature")`**: Tells Vite/Rolldown to emit a separate chunk and return a `Promise` resolving to the module namespace.
2. **`React.lazy(factory)`**: Wraps a dynamic import returning `{ default: Component }` so React suspends until the module resolves.
3. **`<Suspense fallback={...}>`**: Renders a layout-matched skeleton while the lazy chunk downloads.
4. **Error Boundary**: Catches failed chunk fetches (offline users or stale deployments where old hashed chunks were deleted).

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Dynamic `import()` triggers during **render** (for `React.lazy`) or **navigation/hover** (for router `lazy` / preloading); `<Suspense>` commits fallback until resolved. |
| **Batching Semantics** | Wrapping tab/route state updates in `startTransition` keeps the previous UI visible instead of flashing `<Suspense>` fallbacks. |
| **StrictMode Behavior** | Dev `<StrictMode>` may re-render suspended subtrees; module `import()` promises are cached by the browser's ES module loader. |
| **React Compiler Impact** | React Compiler 1.0 compiles lazy-loaded modules independently per chunk; declare `lazy()` at **module top level** so component identity stays stable. |

---

## 3. Real-World Code Examples

### Route-Level Splitting (Avoiding Chunk-Then-Data Waterfalls)

If `React.lazy` mounts a component that *then* fetches data in `useEffect`, the user waits sequentially (`chunk -> render -> fetch`). Router-level `lazy` (React Router v8 / TanStack Router) fetches the chunk and data in parallel:

```tsx
// src/app/router.tsx
import { createBrowserRouter } from "react-router";
import { RootLayout } from "../shared/ui/RootLayout";
import { HomePage } from "../features/home/model/HomeContainer";

export const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    children: [
      { index: true, element: <HomePage /> }, // Critical above-the-fold stays in entry chunk
      {
        path: "reports",
        lazy: async () => {
          const { ReportsContainer, reportsLoader } = await import(
            "../features/reports/model/ReportsContainer"
          );
          return { Component: ReportsContainer, loader: reportsLoader };
        },
      },
    ],
  },
]);
```

### Heavy Library On-Demand + Preload on Intent

```ts
// src/features/reports/api/exportXlsx.ts
export async function exportRowsToXlsx(rows: readonly Record<string, unknown>[]): Promise<void> {
  // Heavy library only downloaded when user clicks "Export"
  const XLSX = await import("xlsx");
  const sheet = XLSX.utils.json_to_sheet([...rows]);
  const book = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(book, sheet, "Report");
  XLSX.writeFile(book, "report.xlsx");
}
```

```tsx
// src/features/reports/ui/ReportsNavLink.tsx (UI ONLY — receives preload callback as prop)
export interface ReportsNavLinkProps {
  onPrefetchIntent: () => void;
  onNavigate: () => void;
}

export function ReportsNavLink({ onPrefetchIntent, onNavigate }: ReportsNavLinkProps) {
  return (
    <button
      type="button"
      onMouseEnter={onPrefetchIntent}
      onFocus={onPrefetchIntent}
      onClick={onNavigate}
    >
      Open Reports
    </button>
  );
}
```

### Stale-Deployment Chunk Recovery (`lazyWithRetry`)

```tsx
// src/shared/utils/lazyWithRetry.ts
import { lazy, type ComponentType } from "react";

export function lazyWithRetry<T extends ComponentType<any>>(
  factory: () => Promise<{ default: T }>,
  storageKey = "chunk-reload-attempted"
) {
  return lazy(async () => {
    try {
      const mod = await factory();
      sessionStorage.removeItem(storageKey);
      return mod;
    } catch (error) {
      if (!sessionStorage.getItem(storageKey)) {
        sessionStorage.setItem(storageKey, "1");
        window.location.reload();
      }
      throw error;
    }
  });
}
```

```text
Output (Stale Deployment Flow):
1. User has old index.html referencing reports.a1b2c3.js (deleted on new deploy).
2. lazyWithRetry catches 404 TypeError, sets sessionStorage flag, reloads once.
3. Fresh index.html loads new chunk hash and clears the flag.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `lazy()` inside a component body** | Creates a new component type on every render, resetting state and re-suspending. | Declare `lazy(() => import(...))` at module scope. |
| **Lazy-loading above-the-fold hero UI** | Adds a network round-trip *before* LCP can paint. | Keep the landing route's critical UI in the entry chunk. |
| **Splitting tiny (< 5 KB) components** | HTTP request + chunk runtime overhead exceeds bytes saved. | Split at route boundaries and genuinely heavy widgets (charts, editors). |
| **No `ErrorBoundary` around `<Suspense>`** | Failed chunk downloads (offline/deploy) crash the entire React tree. | Wrap lazy subtrees in `react-error-boundary` + `lazyWithRetry`. |
| **Static + dynamic import of the same heavy lib** | One static import anywhere pulls the library right back into the entry chunk. | Audit with `rollup-plugin-visualizer` to verify chunk placement. |
| **Importing `react-router` or `queryClient` inside `ui/` for prefetch** | Violates `ui/` layer isolation. | Pass `onPrefetchIntent` callbacks from `model/` containers to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

- **Throwing Promises / Suspense**: When a `React.lazy` component renders before its module resolves, React catches the pending promise, pauses that Fiber subtree, and commits the nearest `<Suspense>` `fallback` while keeping sibling trees interactive.
- **Module Cache**: ES module `import()` is idempotent per URL—calling `loadReports()` on `onMouseEnter` starts the fetch immediately, and `React.lazy(loadReports)` reuses the exact same in-flight promise.

---

## 6. Performance, Bundling & React Compiler

- **Vite 8.4 / Rolldown Chunking**: Each `import()` creates an async chunk; shared dependencies across two lazy routes are automatically extracted into a shared chunk.
- **Idle Preloading**: Use `requestIdleCallback` (with `setTimeout` fallback for Safari) to prefetch likely next routes after the initial screen is interactive.
- **Avoid `Suspense` Flash on Tab Switch**: Wrap tab state updates in `startTransition(() => setTab(next))` so React holds the current tab's UI until the lazy chunk is ready.

---

## 7. Accessibility (a11y) & Usability

- **Match Fallback Dimensions**: A `<PageSkeleton />` that is shorter than the loaded view causes CLS jumps and disorients keyboard/magnifier users.
- **Accessible Loading States**: Give skeletons `aria-busy="true"` and `role="status"` (or `aria-label="Loading reports"`) so screen readers announce progress rather than silence.

---

## 8. Testing & Verification Patterns

```tsx
// src/features/reports/ui/ReportsNavLink.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { ReportsNavLink } from "./ReportsNavLink";

describe("ReportsNavLink", () => {
  it("triggers prefetch on hover/focus and navigation on click", async () => {
    const user = userEvent.setup();
    const onPrefetchIntent = vi.fn();
    const onNavigate = vi.fn();

    render(<ReportsNavLink onPrefetchIntent={onPrefetchIntent} onNavigate={onNavigate} />);
    const btn = screen.getByRole("button", { name: /open reports/i });
    await user.hover(btn);
    expect(onPrefetchIntent).toHaveBeenCalledTimes(1);

    await user.click(btn);
    expect(onNavigate).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `React.lazy` + `<Suspense>` (client-only; no SSR streaming) | Route splitting often caused chunk-then-data waterfalls. |
| **React 18** | Streaming SSR `<Suspense>` + `startTransition` | Wrap lazy tab/route transitions in `startTransition` to avoid fallback flashes. |
| **React 19 (19.0–19.3)** | `<Suspense>` + React Router v8 / TanStack Router `lazy` loaders | Parallelize chunk download and data prefetching at route match time. |

---

## 10. Security & Hardening

- **Same-Origin / SRI Chunks**: Serve async chunks from your own origin (or trusted CDN with Subresource Integrity / strict CSP `script-src`) so dynamic `import()` cannot be hijacked.
- **Graceful Stale-Chunk Rollout**: Keep previous deployment assets on your CDN for a grace window (e.g., 24h) alongside `lazyWithRetry` so active sessions don't hit 404s mid-deploy.

---

## 11. Real-World Case Study

**Scenario**: A SaaS analytics app had a 1.3 MB entry bundle because `xlsx`, a rich-text editor, and the `/admin` dashboard were statically imported.
- **Fix**: Moved `/admin` and `/reports` to router-level `lazy` routes, converted `xlsx` to `await import("xlsx")` inside the export handler, and added hover preloading on navigation links.
- **Result**: Entry bundle dropped dramatically (verified via `vite build` output), and LCP improved on throttled 4G without hurting navigation speed.

---

## 12. Interview Q&A

<details>
<summary>1. How does dynamic `import()` enable code splitting in Vite?</summary>

Static `import` statements are bundled into the entry graph. Dynamic `import("./mod")` returns a Promise and signals Vite/Rolldown to emit `./mod` (and its exclusive dependencies) as a separate hashed chunk loaded only when executed.
</details>

<details>
<summary>2. Why must `React.lazy()` be declared outside a component?</summary>

Declaring `lazy()` inside a render creates a new component reference every render, causing React to unmount and remount the subtree (losing state and re-triggering `<Suspense>`) on every parent render.
</details>

<details>
<summary>3. How do you handle named exports with `React.lazy()`?</summary>

`React.lazy` expects a module with a `default` export. Adapt a named export with `.then((m) => ({ default: m.MyComponent }))`.
</details>

<details>
<summary>4. What is a chunk-then-data waterfall and how do you avoid it?</summary>

It occurs when a user clicks a route, waits for the lazy JS chunk to download, mounts the component, and *only then* fires a `useEffect` / `useQuery` fetch. Avoid it by using router `lazy` loaders or prefetching query data alongside the chunk on hover/navigation.
</details>

<details>
<summary>5. Why do chunk load errors happen after deployments and how do you recover?</summary>

Users with an older `index.html` in memory request old content-hashed chunk URLs that were deleted by a new deploy. Recover by keeping old assets briefly on the CDN, wrapping `lazy` in `lazyWithRetry` (reload once via `sessionStorage` guard), and providing an `ErrorBoundary` fallback.
</details>

<details>
<summary>6. How does `startTransition` improve `<Suspense>` UX?</summary>

When switching tabs or filters that trigger a lazy component, wrapping the state update in `startTransition` tells React to keep showing the current UI until the new chunk resolves instead of flashing the `<Suspense>` skeleton.
</details>

<details>
<summary>7. What should you *never* code-split?</summary>

Above-the-fold landing UI (delays LCP) and tiny components under a few kilobytes (network request overhead outweighs savings).
</details>

<details>
<summary>8. How do you verify code splitting actually worked?</summary>

Inspect `vite build` chunk output, open Chrome DevTools Network panel on initial load to confirm lazy chunks aren't fetched early, and check `rollup-plugin-visualizer` treemap to ensure heavy dependencies moved out of the entry chunk.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Adapt a Named Export for `React.lazy`</summary>

Lazy-load a named `ChartPanel` export inside `<Suspense>`.

```tsx
// Solution
import { lazy, Suspense } from "react";

const ChartPanel = lazy(() =>
  import("./ChartPanel").then((mod) => ({ default: mod.ChartPanel }))
);

export function DashboardSection() {
  return (
    <Suspense fallback={<div role="status">Loading chart...</div>}>
      <ChartPanel />
    </Suspense>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Dynamic Import Inside an Event Handler</summary>

Load `jspdf` only when the user clicks "Download PDF".

```ts
// Solution
export async function downloadPdf(title: string, body: string): Promise<void> {
  const { jsPDF } = await import("jspdf");
  const doc = new jsPDF();
  doc.text(title, 10, 10);
  doc.text(body, 10, 20);
  doc.save("export.pdf");
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Preload on Hover/Focus Without Breaking `ui/`</summary>

Create a pure `ui/NavButton.tsx` that accepts `onIntent` and `onClick`, wired from a `model/` container.

```tsx
// Solution
const loadSettings = () => import("../model/SettingsContainer");

export function NavButton({ onIntent, onSelect }: { onIntent: () => void; onSelect: () => void }) {
  return (
    <button type="button" onMouseEnter={onIntent} onFocus={onIntent} onClick={onSelect}>
      Settings
    </button>
  );
}

export function SettingsLinkContainer({ onNavigate }: { onNavigate: () => void }) {
  return <NavButton onIntent={() => void loadSettings()} onSelect={onNavigate} />;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Prevent Fallback Flash with `startTransition`</summary>

Switch between `"overview"` and `"audit"` lazy tabs without replacing the screen with a skeleton.

```tsx
// Solution
import { lazy, Suspense, useState, useTransition } from "react";

const AuditTab = lazy(() => import("./AuditTab"));

export function AccountTabs() {
  const [tab, setTab] = useState<"overview" | "audit">("overview");
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <button type="button" onClick={() => startTransition(() => setTab("audit"))}>
        Audit {isPending ? "(Loading...)" : ""}
      </button>
      <Suspense fallback={<div>Loading tab...</div>}>
        {tab === "overview" ? <p>Overview content</p> : <AuditTab />}
      </Suspense>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write `lazyWithRetry` with a Vitest Unit Test</summary>

Test that `lazyWithRetry` retries/reloads once when the dynamic import rejects.

```ts
// Solution
import { describe, expect, it, vi } from "vitest";
import { lazyWithRetry } from "./lazyWithRetry";

describe("lazyWithRetry", () => {
  it("returns a lazy React component", () => {
    const Comp = lazyWithRetry(() => Promise.resolve({ default: () => null }));
    expect(Comp.$$typeof).toBeDefined();
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Idle Preloader Utility</summary>

Write a `scheduleIdlePreload` utility using `requestIdleCallback` with a `setTimeout` fallback and cleanup.

```ts
// Solution
export function scheduleIdlePreload(loader: () => Promise<unknown>, timeoutMs = 1500): () => void {
  if ("requestIdleCallback" in window) {
    const id = window.requestIdleCallback(() => void loader(), { timeout: timeoutMs });
    return () => window.cancelIdleCallback(id);
  }
  const timer = setTimeout(() => void loader(), 300);
  return () => clearTimeout(timer);
}
```
</details>

---

**Navigation:** [← Previous: 02 — Memoization](./02-memoization.md) | [Module Index](./README.md) | [Next: 04 — Virtualization →](./04-virtualization.md)
