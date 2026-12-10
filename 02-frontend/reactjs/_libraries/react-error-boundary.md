# React Error Boundary (`react-error-boundary`)

- **Category**: Error Handling / UI Primitives
- **Package**: `react-error-boundary`
- **Version tested**: `6.1.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `app/`

---

## 1. Purpose & When to Use (and Not Use)

React still requires class components (`getDerivedStateFromError` / `componentDidCatch`) to implement error boundaries. `react-error-boundary` wraps that class boundary in a modern declarative `<ErrorBoundary>` component with `fallbackRender`, `FallbackComponent`, `resetKeys`, `onReset`, and a `useErrorBoundary()` hook for imperatively surfacing async errors. Version `6.1.x` includes React 19 `useTransition` support.

**Use it when:**
- Isolating route sections, widgets, or third-party visualizations so a single render crash does not blank the entire app.
- Integrating with TanStack Query's `<QueryErrorResetBoundary>` to retry failed queries on reset.

**Do NOT use it when:**
- Handling expected form validation errors or HTTP 4xx responses — model those as typed `Result`/error states in `model/` and render inline feedback in `ui/`.
- Catching synchronous event-handler errors directly (React error boundaries only catch render/lifecycle/effect-via-hook errors, not `onClick` unless forwarded via `showBoundary(err)`).

---

## 2. Installation & Setup

```bash
npm install react-error-boundary
```

- Zero peer dependencies beyond `react`.
- Bundled TypeScript types included (`FallbackProps`).

---

## 3. Minimal Layered Example

Place the boundary in `app/` or a feature's `ui/` shell; pass an `onError` logger injected from `app/` so `ui/` never imports concrete telemetry SDKs.

```tsx
// src/shared/ui/FeatureErrorBoundary.tsx — UI only
import { ErrorBoundary, type FallbackProps } from 'react-error-boundary';
import type { ErrorInfo, ReactNode } from 'react';

function DefaultFallback({ error, resetErrorBoundary }: FallbackProps) {
  const message = error instanceof Error ? error.message : 'Unexpected rendering error';

  return (
    <div role="alert" className="rounded-lg border border-red-300 bg-red-50 p-4 text-red-900">
      <h2 className="font-semibold">Something went wrong</h2>
      <p className="mt-1 text-sm">{message}</p>
      <button
        type="button"
        onClick={resetErrorBoundary}
        className="mt-3 rounded bg-red-700 px-3 py-1.5 text-sm font-medium text-white"
      >
        Try again
      </button>
    </div>
  );
}

export interface FeatureErrorBoundaryProps {
  resetKeys?: unknown[];
  onError?: (error: unknown, info: ErrorInfo) => void;
  onReset?: () => void;
  children: ReactNode;
}

export function FeatureErrorBoundary({
  resetKeys,
  onError,
  onReset,
  children,
}: FeatureErrorBoundaryProps) {
  return (
    <ErrorBoundary
      FallbackComponent={DefaultFallback}
      resetKeys={resetKeys}
      onError={onError}
      onReset={onReset}
    >
      {children}
    </ErrorBoundary>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<ErrorBoundary>` | Declarative React error boundary | `ui/` / `app/` | Accepts `fallback`, `fallbackRender`, or `FallbackComponent` |
| `resetKeys` | Auto-resets boundary when values change | `ui/` | Pass `[routeKey]` or `[entityId]` so navigation recovers automatically |
| `onReset` | Cleanup callback when user clicks retry | `ui/` / `model/` | Pair with `queryReset()` from `QueryErrorResetBoundary` |
| `onError(error, info)` | Telemetry/logging callback | `app/` | Receives React `componentStack` in `info` |
| `useErrorBoundary()` | Returns `{ showBoundary, resetBoundary }` | `model/` / `ui/` | Forward caught async/event errors to nearest boundary |
| `FallbackProps` | Type `{ error: unknown; resetErrorBoundary }` | `ui/` | Note `error` is `unknown` in strict TS |

---

## 5. Gotchas & Common Mistakes

- **Assuming `error` is always `Error`:** TypeScript types `error` as `unknown` in `FallbackProps` because JavaScript can `throw "string"` or `throw null`. Always narrow with `error instanceof Error` before reading `.message`.
- **Omitting `resetKeys` on route-scoped boundaries:** Without `resetKeys={[location.pathname]}`, navigating to a different page leaves the error fallback stuck on screen.
- **Wrapping the entire `<App />` with only one boundary:** A single root boundary turns every widget bug into a full-page crash. Place granular boundaries around independent panels.
- **Forgetting `QueryErrorResetBoundary` with `useSuspenseQuery`:** Clicking "Try again" re-renders the boundary, which immediately re-throws the cached query error unless `QueryErrorResetBoundary` resets it first.

---

## 6. Layer Fit & Replaceability

`react-error-boundary` lives in `shared/ui/` and `app/` composition roots. Wrapping it in `<FeatureErrorBoundary>` isolates the library to a single file and lets you inject `onError` telemetry adapters from `app/` without coupling `ui/` components to Sentry, Datadog, or console loggers.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-error-boundary` on GitHub)](https://github.com/bvaughn/react-error-boundary)
- Deep dive in this track: [Error Boundaries](../15-concurrent-and-modern-react/04-error-boundaries.md) and [Error Handling Architecture](../20-frontend-architecture/03-error-handling-architecture.md)
