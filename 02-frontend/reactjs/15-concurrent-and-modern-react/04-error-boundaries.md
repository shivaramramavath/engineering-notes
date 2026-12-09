# Error Boundaries

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 16+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `react-error-boundary` (~2 kB gzipped) wraps React's class-based boundary lifecycle with hooks (`useErrorBoundary`), `resetKeys`, and `onReset`. React 19 adds centralized `onCaughtError`, `onUncaughtError`, and `onRecoverableError` root hooks.

---

## 1. Concept Overview

By default, an unhandled error thrown during React rendering **unmounts the entire component tree**, leaving users with a blank white screen. An **Error Boundary** catches render and commit errors within its subtree and displays a graceful fallback UI so a bug in one widget doesn't crash the whole application.

```text
<App>
 ├─ <Header />                       ◄── stays interactive
 ├─ <ErrorBoundary fallback={...}>   ◄── catches render / use() errors below
 │    └─ <Suspense>
 │         └─ <RevenueChart />       ◄── throws during render → isolated fallback
 └─ <Footer />                       ◄── stays interactive
```

In our layered architecture:
- **`api/`** and **`domain/`** surface typed errors (e.g., Zod validation failures or HTTP errors).
- **`model/`** handles event-handler/mutation errors with `try/catch` (boundaries don't catch event handlers!) or routes critical async errors via `showBoundary`, and integrates `QueryErrorResetBoundary` for retries.
- **`ui/`** renders declarative `<ErrorBoundary>` wrappers and simple, accessible `FallbackComponent` views (`role="alert"`, retry button).

---

## 2. Key Mechanics & Architecture

React still has **no hook equivalent** for catching render errors—Error Boundaries rely on class lifecycle methods (`getDerivedStateFromError` and `componentDidCatch`). In production apps, use **`react-error-boundary`** instead of hand-rolling class boilerplate.

### What Boundaries Catch vs. Ignore

| Caught by Error Boundary | NOT Caught by Error Boundary |
|---|---|
| Errors thrown during **render** (including hooks and `use(promise)` rejections) | Errors inside **event handlers** (`onClick`, `onSubmit`) |
| Errors in descendant **effects/lifecycles** during commit | Unhandled **async** callbacks (`setTimeout`, detached `Promise`) |
| Errors in child **constructors** | **SSR** render errors or errors **inside the boundary itself** |

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | `getDerivedStateFromError` runs during render to compute fallback state; `componentDidCatch` runs during commit for logging. |
| **Batching Semantics** | Resetting a boundary (`resetErrorBoundary` or `resetKeys` change) schedules a fresh render of its children. |
| **StrictMode Behavior** | React 19 logs caught errors once cleanly (eliminating duplicate dev logs from React 18). |
| **React Compiler Impact** | Compiler 1.0 preserves boundary semantics; fallback components remain simple and pure. |

---

## 3. Real-World Code Examples

### Example 1: Minimal Class Error Boundary (Under the Hood)

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

interface Props {
  fallback: ReactNode;
  onReport?: (error: Error, componentStack: string) => void;
  children: ReactNode;
}

export class ErrorBoundary extends Component<Props, { hasError: boolean }> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    this.props.onReport?.(error, info.componentStack ?? "");
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

### Example 2: Production `react-error-boundary` + `QueryErrorResetBoundary`

Pairing `react-error-boundary` with TanStack Query's `QueryErrorResetBoundary` ensures clicking "Try again" actually retries failed queries instead of re-throwing the cached error.

```tsx
// src/features/projects/ui/ProjectErrorFallback.tsx (UI ONLY)
export interface ProjectErrorFallbackProps {
  message: string;
  onRetry: () => void;
}

export function ProjectErrorFallback({ message, onRetry }: ProjectErrorFallbackProps) {
  return (
    <div role="alert" className="rounded border p-4">
      <p>Could not load project data.</p>
      <p>{message}</p>
      <button type="button" onClick={onRetry}>
        Try again
      </button>
    </div>
  );
}
```

```tsx
// src/features/projects/model/ProjectBoundaryContainer.tsx (Thin Container)
import { QueryErrorResetBoundary } from "@tanstack/react-query";
import { Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";
import { ProjectErrorFallback } from "../ui/ProjectErrorFallback";

export function ProjectBoundaryContainer({
  projectId,
  children,
}: {
  projectId: string;
  children: React.ReactNode;
}) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          resetKeys={[projectId]}
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <ProjectErrorFallback
              message={error instanceof Error ? error.message : "Unexpected error"}
              onRetry={resetErrorBoundary}
            />
          )}
        >
          <Suspense fallback={<p role="status">Loading project…</p>}>
            {children}
          </Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

### Example 3: Routing Async Errors to a Boundary (`model/`)

```ts
// src/features/widget/model/useWidgetLoader.ts
import { useEffect } from "react";
import { useErrorBoundary } from "react-error-boundary";

export function useWidgetLoader(load: () => Promise<void>) {
  const { showBoundary } = useErrorBoundary();

  useEffect(() => {
    load().catch(showBoundary);
  }, [load, showBoundary]);
}
```

### Example 4: React 19 Root-Level Error Hooks

Wire central telemetry once in `createRoot` instead of duplicating `onError` callbacks on every boundary.

```tsx
// src/main.tsx
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onCaughtError(error, info) {
    console.info("Caught by boundary:", error, info.componentStack);
  },
  onUncaughtError(error, info) {
    console.error("Uncaught render error:", error, info.componentStack);
  },
  onRecoverableError(error, info) {
    console.warn("Recoverable hydration error:", error, info.componentStack);
  },
}).render(<App />);
```

### Example 5: Failure Mode & Fix — Retry Without Resetting Cause

```tsx
// BAD: Clicking "Try again" re-renders with the same broken query/state -> throws again immediately
<ErrorBoundary fallback={<button onClick={retry}>Retry</button>}>
  <BrokenQueryComponent />
</ErrorBoundary>

// GOOD: Use `onReset={reset}` from QueryErrorResetBoundary + `resetKeys={[entityId]}`
```

```text
Output (Vitest ErrorBoundary recovery test):
1st render: child throws "Network timeout" -> renders role="alert" ("Try again")
User clicks "Try again" -> onReset() clears failure -> child renders "Loaded OK"
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Expecting `<ErrorBoundary>` to catch `onClick` handler errors | Event handlers run outside the React render phase | Use `try/catch` in `model/` handlers and show toast/inline feedback |
| Placing `<ErrorBoundary>` *inside* `<Suspense>` | Rejected `use()` / `useSuspenseQuery` throws at the Suspense boundary level | Always put `<ErrorBoundary>` **outside** `<Suspense>` |
| Omitting `resetKeys` on entity detail views | Navigating from broken `project/1` to healthy `project/2` stays stuck on the error UI | Pass `resetKeys={[projectId]}` to `<ErrorBoundary>` |
| Offering a "Try again" button without `onReset` | Re-rendering the exact same broken state/query cache throws immediately again | Clear the failing store/query via `onReset` + `QueryErrorResetBoundary` |
| Rendering complex components inside `FallbackComponent` | If the fallback itself throws, it crashes the parent boundary | Keep fallback UI dead-simple (plain text, `role="alert"`, retry button) |
| Exposing raw stack traces or internal API URLs to end users | Leaks internal architecture and confuses users | Show a safe, actionable message; log full stack to telemetry in `onCaughtError` |

---

## 5. React Internals: Beneath the Abstraction

1. **Unwinding the Fiber Stack**: When a Fiber throws during `renderUnitOfWork`, React walks up the `return` (parent) Fiber pointers until it finds a class Fiber implementing `getDerivedStateFromError` or `componentDidCatch`.
2. **Double-Render Prevention in React 19**: React 19 improved error handling so caught and uncaught errors are logged once with a clean component stack, and root-level `onCaughtError` / `onUncaughtError` hooks receive the exact `errorInfo.componentStack`.
3. **Transition Error Propagation**: Errors thrown inside `startTransition` or React 19 async Actions bubble to the nearest Error Boundary just like synchronous render errors.

---

## 6. Performance, Bundling & React Compiler

- **Boundary Granularity**: Place boundaries at **3 strategic levels**—Root (last resort), Route (isolates page failures while keeping nav working), and Risky Widgets (charts, third-party embeds). Wrapping every single button adds unnecessary Fiber overhead.
- **Bundle Size**: `react-error-boundary` is tiny (~2 kB gzipped) and tree-shakes cleanly in Vite 8.

---

## 7. Accessibility (a11y) & Usability

- **Use `role="alert"`**: Ensures screen readers announce the failure immediately when the fallback mounts.
- **Focus Recovery**: When the user clicks "Try again" and recovery succeeds, ensure focus lands logically (e.g., on the restored region heading) rather than being lost on `document.body`.
- **Match Region Size**: Render an inline error card sized like the failed widget so surrounding layout doesn't jump.

---

## 8. Testing & Verification Patterns

### 1. Boundary Catch & Reset Test (Vitest + RTL)
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { ErrorBoundary } from "react-error-boundary";
import { describe, expect, it, vi } from "vitest";
import { ProjectErrorFallback } from "./ProjectErrorFallback";

function Bomb({ shouldThrow }: { shouldThrow: boolean }) {
  if (shouldThrow) throw new Error("Boom");
  return <p>Healthy Widget</p>;
}

describe("ErrorBoundary recovery", () => {
  it("catches render error and recovers on retry", async () => {
    const spy = vi.spyOn(console, "error").mockImplementation(() => {});
    let shouldThrow = true;

    render(
      <ErrorBoundary
        onReset={() => { shouldThrow = false; }}
        fallbackRender={({ error, resetErrorBoundary }) => (
          <ProjectErrorFallback
            message={(error as Error).message}
            onRetry={resetErrorBoundary}
          />
        )}
      >
        <Bomb shouldThrow={shouldThrow} />
      </ErrorBoundary>
    );

    expect(screen.getByRole("alert")).toHaveTextContent("Boom");
    await userEvent.click(screen.getByRole("button", { name: "Try again" }));
    expect(screen.getByText("Healthy Widget")).toBeInTheDocument();
    spy.mockRestore();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | Class Error Boundaries only; uncaught errors unmounted tree silently in some edge cases. | Add a root Error Boundary + route boundaries. |
| **React 18** | Added `onRecoverableError` on `createRoot` for hydration mismatches. | Pair `react-error-boundary` with Suspense. |
| **React 19 (19.0–19.3)** | Added `onCaughtError` and `onUncaughtError` on `createRoot`; single-log error reporting; `use()` rejections caught by boundaries. | Move central Sentry/telemetry reporting into `createRoot` options. |

---

## 10. Security & Hardening

- **Sanitize Error Messages**: Never render raw `error.stack`, SQL errors, or internal hostnames in `ProjectErrorFallback`. Map known `domain/` error codes to user-safe strings.
- **Prevent Error-Loop DoS**: Ensure `onReset` doesn't immediately trigger an unguarded infinite retry loop; require explicit user click or bounded `resetKeys`.

---

## 11. Real-World Case Study

**Scenario:** A SaaS analytics workspace embeds a third-party markdown/chart widget that occasionally throws `TypeError` on malformed user JSON.
- **Problem:** One malformed widget crashed the entire workspace, wiping out unsaved work in adjacent panels.
- **Layered Solution:**
  1. `domain/parseWidgetConfig.ts` validates widget JSON with Zod before rendering.
  2. `ui/WidgetErrorFallback.tsx` renders an isolated, accessible `role="alert"` card with a "Reset widget" button.
  3. `model/WidgetBoundary.tsx` wraps each widget in `<ErrorBoundary resetKeys={[widgetId]}>` and logs full details via React 19's `createRoot({ onCaughtError })`.

---

## 12. Interview Q&A

<details>
<summary>1. Why are Error Boundaries still class components in React 19?</summary>

React has not shipped hook equivalents for `getDerivedStateFromError` and `componentDidCatch`. Using `react-error-boundary` lets you write functional components everywhere else while delegating the class wrapper to the library.

</details>

<details>
<summary>2. Why don't Error Boundaries catch errors inside `onClick` handlers?</summary>

Event handlers execute outside React's render and commit phases, so a failure there doesn't corrupt the component tree. Handle event errors with `try/catch` and user notifications.

</details>

<details>
<summary>3. How do you route an async `useEffect` error to an Error Boundary?</summary>

Use `const { showBoundary } = useErrorBoundary()` from `react-error-boundary` and pass `.catch(showBoundary)`, or re-throw the error inside a `setState(() => { throw err })` updater.

</details>

<details>
<summary>4. What is the purpose of `resetKeys` in `react-error-boundary`?</summary>

When any value in `resetKeys` changes (such as `projectId` on route navigation), the boundary automatically clears its error state and attempts to render its children again.

</details>

<details>
<summary>5. How does `QueryErrorResetBoundary` work with `ErrorBoundary`?</summary>

When a `useSuspenseQuery` fails, TanStack Query caches the error state. `QueryErrorResetBoundary` provides a `reset` callback to `ErrorBoundary`'s `onReset` prop so clicking "Try again" tells TanStack Query to re-fetch instead of immediately re-throwing.

</details>

<details>
<summary>6. What are React 19's `onCaughtError` and `onUncaughtError` root options?</summary>

Passed to `createRoot(el, { onCaughtError, onUncaughtError, onRecoverableError })`, they provide a single centralized hook for telemetry/logging regardless of which boundary caught (or missed) an error.

</details>

<details>
<summary>7. Should you wrap every component in its own Error Boundary?</summary>

No. Over-wrapping scatters inconsistent error UIs and adds Fiber overhead. Place boundaries at the **Root**, **Route**, and **independent risky widgets**.

</details>

<details>
<summary>8. What happens if an Error Boundary's own `fallback` throws an error?</summary>

An Error Boundary cannot catch errors thrown inside itself. The error bubbles up to the next ancestor Error Boundary (or crashes the app if none exists). Keep fallbacks minimal.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Minimal Accessible Fallback</summary>

Create a props-only `ui/ErrorCard.tsx` with `role="alert"` and a retry button.

```tsx
export function ErrorCard({ title, onRetry }: { title: string; onRetry: () => void }) {
  return (
    <section role="alert">
      <h2>{title}</h2>
      <button type="button" onClick={onRetry}>Retry</button>
    </section>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add `resetKeys` to Prevent Stale Errors on Navigation</summary>

Configure `<ErrorBoundary>` so changing `userId` clears any previous error.

```tsx
import { ErrorBoundary } from "react-error-boundary";

export function UserProfileBoundary({ userId, children }: { userId: string; children: React.ReactNode }) {
  return (
    <ErrorBoundary resetKeys={[userId]} fallback={<p role="alert">User failed to load.</p>}>
      {children}
    </ErrorBoundary>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Catch Async Errors with `useErrorBoundary`</summary>

Route a failed async fetch inside `useEffect` to the nearest Error Boundary.

```tsx
import { useEffect } from "react";
import { useErrorBoundary } from "react-error-boundary";

export function useSafeAsyncInit(init: () => Promise<void>) {
  const { showBoundary } = useErrorBoundary();
  useEffect(() => {
    init().catch(showBoundary);
  }, [init, showBoundary]);
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Wire React 19 Root Telemetry Hooks</summary>

Configure `createRoot` with `onCaughtError` and `onUncaughtError` forwarding to a `Logger` interface.

```tsx
import { createRoot } from "react-dom/client";

export function mountWithTelemetry(
  el: HTMLElement,
  app: React.ReactNode,
  report: (kind: string, err: unknown) => void
) {
  createRoot(el, {
    onCaughtError: (err) => report("caught", err),
    onUncaughtError: (err) => report("uncaught", err),
  }).render(app);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Pair `QueryErrorResetBoundary`, `ErrorBoundary`, and `Suspense`</summary>

Compose all three in the correct nesting order in a `model/` container.

```tsx
import { QueryErrorResetBoundary } from "@tanstack/react-query";
import { Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";

export function DataRegion({ children }: { children: React.ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary onReset={reset} fallback={<p role="alert">Load failed</p>}>
          <Suspense fallback={<p role="status">Loading…</p>}>{children}</Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test Error Boundary Isolation</summary>

Write a Vitest test proving that when one widget throws inside its boundary, a sibling widget remains rendered and interactive.

```tsx
import { render, screen } from "@testing-library/react";
import { ErrorBoundary } from "react-error-boundary";
import { describe, expect, it, vi } from "vitest";

function BadWidget(): React.ReactNode {
  throw new Error("Crash");
}

describe("Boundary isolation", () => {
  it("keeps sibling UI intact when one widget crashes", () => {
    const spy = vi.spyOn(console, "error").mockImplementation(() => {});
    render(
      <div>
        <ErrorBoundary fallback={<p role="alert">Widget failed</p>}>
          <BadWidget />
        </ErrorBoundary>
        <p>Sibling still works</p>
      </div>
    );
    expect(screen.getByRole("alert")).toHaveTextContent("Widget failed");
    expect(screen.getByText("Sibling still works")).toBeInTheDocument();
    spy.mockRestore();
  });
});
```

</details>

---

**Navigation:** [← Previous: 03 — Suspense](./03-suspense.md) | [Module Index](./README.md) | [Next: 05 — React 19 Features →](./05-react-19-features.md)
