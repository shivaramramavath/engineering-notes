# Error Handling Architecture

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `react-error-boundary` integrates cleanly with React 19 transitions and React Compiler 1.0; centralized `AppError` normalization in `shared/lib/errors/` avoids duplicating status-code switch statements across feature bundles.

---

## 1. Concept Overview

Without an explicit error architecture, every feature invents its own failure handling: three incompatible error shapes, a silent `catch {}`, a toast in one place, and a white screen crash in another.

An **error handling architecture** connects four layers into one predictable pipeline:
1. **Normalize** unknown thrown values into one typed `AppError` at the `api/` boundary.
2. **Classify** expected (operational) errors vs. unexpected (bugs/outages).
3. **Route** expected errors to `model/` → `ui/` inline states, and unexpected errors to `<ErrorBoundary>` + central monitoring.
4. **Recover** without losing user work (retries, session refresh, reload-latest on 409 conflicts).

```mermaid
flowchart TD
    Throw["Thrown Error / HTTP Failure"]
    API["api/ (Normalize to AppError + attach requestId)"]
    Query["QueryClient (Retry transient kinds; report unexpected)"]
    Model["model/ (Map AppError -> errorMessage / fieldErrors)"]
    UI["ui/ (Pure props: inline ErrorState / FormError)"]
    RouteEB["routes/ ErrorBoundary (Page fallback; nav intact)"]
    RootEB["app/ Root ErrorBoundary (App crash fallback)"]

    Throw --> API
    API --> Query
    Query --> Model
    Model --> UI
    Query -. unhandled / unexpected .-> RouteEB
    RouteEB -. uncaught .-> RootEB
```

---

## 2. Key Mechanics & Architecture

### Expected vs. Unexpected Failures

| Dimension | Expected (Operational) | Unexpected (Programmer / System) |
| :--- | :--- | :--- |
| **Examples** | 400/422 validation, 404 deleted record, 403 forbidden, 409 conflict, offline, 429 | `TypeError`, Zod `contract` mismatch, unhandled 500, impossible state |
| **Owner** | `model/` maps to props; `ui/` renders helpful inline feedback | `ErrorBoundary` in `routes/` or `app/` + central monitoring |
| **Report to Monitoring?** | **No** (creates alert noise) | **Yes** (once, centrally, with `requestId`) |

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + `react-error-boundary` |
| :--- | :--- |
| **Execution Phase** | Synchronous render errors trigger React's error boundary phase (`getDerivedStateFromError` / `componentDidCatch`). Async query errors require `throwOnError` or explicit `model/` handling. |
| **Batching Semantics** | React 19 batches error boundary state transitions cleanly with concurrent `useTransition` updates. |
| **StrictMode Behavior** | React 19 logs caught boundary errors cleanly in dev; avoid side effects inside `fallbackRender` (log in `onError` instead). |
| **React Compiler Impact** | Pure `<ErrorStateView />` and `<PageErrorView />` components in `shared/ui/` are auto-memoized by React Compiler 1.0. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Centralized `AppError` & `toAppError`

```ts
// shared/lib/errors/app-error.ts
import { ZodError } from 'zod';

export type AppErrorKind =
  | 'network'
  | 'unauthenticated'
  | 'forbidden'
  | 'not_found'
  | 'validation'
  | 'conflict'
  | 'rate_limited'
  | 'server'
  | 'contract'
  | 'unknown';

export class AppError extends Error {
  readonly kind: AppErrorKind;
  readonly status?: number;
  readonly code?: string;
  readonly fields?: Record<string, string[]>;
  readonly requestId?: string;
  readonly retryable: boolean;

  constructor(init: {
    kind: AppErrorKind;
    message: string;
    status?: number;
    code?: string;
    fields?: Record<string, string[]>;
    requestId?: string;
    retryable?: boolean;
    cause?: unknown;
  }) {
    super(init.message, { cause: init.cause });
    this.name = 'AppError';
    this.kind = init.kind;
    this.status = init.status;
    this.code = init.code;
    this.fields = init.fields;
    this.requestId = init.requestId;
    this.retryable =
      init.retryable ??
      (init.kind === 'network' || init.kind === 'server' || init.kind === 'rate_limited');
  }
}

export function toAppError(error: unknown): AppError {
  if (error instanceof AppError) return error;
  if (error instanceof ZodError) {
    return new AppError({
      kind: 'contract',
      message: 'Unexpected response format from server.',
      cause: error,
    });
  }
  if (error instanceof DOMException && error.name === 'AbortError') {
    throw error; // Cancellations are not failures
  }
  return new AppError({
    kind: 'unknown',
    message: error instanceof Error ? error.message : 'Unknown error',
    cause: error,
  });
}
```

### 3.2 Realistic: User-Facing Message Mapping (`shared/lib/errors/messages.ts`)

```ts
// shared/lib/errors/messages.ts
import type { AppError } from './app-error';

export function messageFor(error: AppError): string {
  switch (error.kind) {
    case 'network':
      return 'Cannot reach the server. Check your connection and try again.';
    case 'unauthenticated':
      return 'Your session expired. Please sign in again.';
    case 'forbidden':
      return 'You do not have permission to perform this action.';
    case 'not_found':
      return 'We could not find the requested resource.';
    case 'conflict':
      return 'This record was updated by someone else. Reload to see the latest.';
    case 'rate_limited':
      return 'Too many requests. Please wait a moment and retry.';
    case 'validation':
      return error.message;
    case 'contract':
    case 'server':
    case 'unknown':
      return 'Something went wrong on our side. Please try again.';
  }
}
```

### 3.3 Edge Case: Global `QueryClient` Retry & Monitoring Policy

```ts
// app/query-client.ts
import { MutationCache, QueryCache, QueryClient } from '@tanstack/react-query';
import { toAppError } from '@/shared/lib/errors/app-error';

function isUnexpected(kind: string): boolean {
  return kind === 'contract' || kind === 'server' || kind === 'unknown';
}

export function createAppQueryClient(reportError: (err: unknown) => void) {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: (count, error) => toAppError(error).retryable && count < 2,
      },
    },
    queryCache: new QueryCache({
      onError: (error) => {
        const appError = toAppError(error);
        if (isUnexpected(appError.kind)) reportError(appError);
      },
    }),
    mutationCache: new MutationCache({
      onError: (error, _vars, _ctx, mutation) => {
        if (mutation.options.onError) return; // Handled locally in model/
        const appError = toAppError(error);
        if (isUnexpected(appError.kind)) reportError(appError);
      },
    }),
  });
}
```

### 3.4 Failure Mode & Fix: Swallowing Errors or Exposing Raw Server Text

**Failure Mode:** A component catches an error and renders `{error.message}` directly—leaking raw SQL errors or `Cannot read properties of undefined` to end users—or catches and ignores the error (`catch {}`), leaving the button stuck.

**Fix:** Normalize to `AppError` in `api/`, map to safe copy via `messageFor(appError)` in `model/`, and pass `errorMessage: string | null` + `onRetry: () => void` as plain props to a pure `ui/` `<ErrorStateView />`.

### 3.5 Modern React 19: Layered `ErrorBoundary` with `resetKeys`

```tsx
// shared/ui/ErrorStateView.tsx (Pure UI — zero error-client imports)
export interface ErrorStateViewProps {
  title: string;
  message: string;
  requestId?: string;
  onRetry?: () => void;
}

export function ErrorStateView({ title, message, requestId, onRetry }: ErrorStateViewProps) {
  return (
    <section role="alert" aria-live="assertive">
      <h2>{title}</h2>
      <p>{message}</p>
      {requestId ? <p>Reference: {requestId}</p> : null}
      {onRetry ? (
        <button type="button" onClick={onRetry}>
          Try again
        </button>
      ) : null}
    </section>
  );
}
```

```tsx
// routes/ProjectsRoute.tsx (Composes ErrorBoundary around feature container)
import { ErrorBoundary } from 'react-error-boundary';
import { messageFor } from '@/shared/lib/errors/messages';
import { toAppError } from '@/shared/lib/errors/app-error';
import { ErrorStateView } from '@/shared/ui/ErrorStateView';
import { ProjectsPageContainer } from '@/features/projects';

export function ProjectsRoute() {
  return (
    <ErrorBoundary
      fallbackRender={({ error, resetErrorBoundary }) => {
        const appError = toAppError(error);
        return (
          <ErrorStateView
            title="Unable to load projects"
            message={messageFor(appError)}
            requestId={appError.requestId}
            onRetry={resetErrorBoundary}
          />
        );
      }}
    >
      <ProjectsPageContainer />
    </ErrorBoundary>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Branching on `error.message.includes('404')` in `ui/` | Fragile string matching couples UI to HTTP text | Switch on `AppError.kind` and `AppError.code` in `model/` |
| Rendering raw `error.message` for 500s | Leaks stack traces or backend internals | Map `server`/`unknown` to generic safe copy in `messageFor()` |
| One root `<ErrorBoundary>` with no route boundaries | A failing chart crashes the entire app navigation | Place boundaries at root, routes, and risky widgets |
| Reporting 400/404/401 errors to Sentry | Floods monitoring with normal user/session events | Report only unexpected kinds (`contract`, `server`, `unknown`) |
| Clearing form inputs when a mutation fails | Forces users to retype work on transient network errors | Preserve form state in `model/`; show inline `FormError` |
| Catching `AbortError` as a failure toast | StrictMode or fast navigation triggers abort warnings | Re-throw `AbortError` in `toAppError()` so queries ignore it |

---

## 5. React Internals: Beneath the Abstraction

1. **Boundary Propagation in Fiber**: When a component throws during render (or `useSuspenseQuery` throws a rejected promise), React walks up the `return` pointer of the Fiber tree until it finds the nearest Fiber with `getDerivedStateFromError` / `componentDidCatch`. Sibling subtrees outside that boundary remain mounted and interactive.
2. **Async Event Handlers**: Errors thrown inside `onClick` or `async` callbacks do **not** trigger `<ErrorBoundary>` automatically. `model/` hooks catch or observe them via `useMutation` / `useActionState` and expose `errorMessage` props to `ui/`.

---

## 6. Performance, Bundling & React Compiler

- **Lazy Boundary Fallbacks**: Keep `ErrorStateView` in `shared/ui/` lightweight with zero heavy icon packs or analytics SDKs so the root fallback still renders even if a lazy chunk fails to load (e.g., `ChunkLoadError` after a new deploy).
- **Scoped Retries**: Configuring `retry` on `QueryClient` by `AppError.retryable` avoids wasting bandwidth retrying 400/403/404 responses.

---

## 7. Accessibility (a11y) & Usability

- **Live Region Announcements**: Inline error banners use `role="alert"` (`aria-live="assertive"`), while background refetch warnings use `role="status"` (`aria-live="polite"`).
- **Focus & Recovery**: Every error state provides an actionable next step (`Try again`, `Reload page`, or `Go back`), and form errors link to inputs via `aria-describedby` and `aria-invalid="true"`.

---

## 8. Testing & Verification Patterns

- **Domain/Error Unit Tests**: Table-driven `test.each` verifying `toAppError` and `messageFor` across all `AppErrorKind` variants.
- **Boundary Isolation Tests**: Render a throwing child inside `<ErrorBoundary>` and assert the fallback renders while sibling navigation remains intact.
- **Model Failure Tests**: Configure an `InMemoryProjectsApiClient` to reject with `new AppError({ kind: 'network', message: 'Offline' })` and verify `useProjectsViewModel` exposes `errorMessage`.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class-based `ErrorBoundary` boilerplate | Wrap with `react-error-boundary` for declarative `resetKeys` |
| **React 18** | Concurrent rendering + `useTransition` | Ensure async errors in transitions propagate or are surfaced via `useMutation` |
| **React 19.3** | `onCaughtError` / `onUncaughtError` root options on `createRoot`, `useActionState` | Wire `onUncaughtError` in `createRoot` directly to central monitoring |

---

## 10. Security & Hardening

- **No Internal Details in UI**: Never expose stack traces, SQL queries, or internal hostnames in `ErrorStateView`. Show only `messageFor(error)` and an opaque `requestId` correlation token.
- **Auth Redirect Safety**: When `kind === 'unauthenticated'` triggers a login redirect, validate any `returnTo` query parameter as a relative path (`/projects`) to prevent open-redirect vulnerabilities.

---

## 11. Real-World Case Study

**Scenario:** A multi-tenant B2B app suffered from silent failures and noisy Sentry alerts (80% of alerts were 401s and 422 validation errors).

1. **Introduced `AppError` + `toAppError`** in `shared/lib/errors/`, attaching `X-Request-Id` from API responses.
2. **Filtered Monitoring**: Updated `QueryCache.onError` and `createRoot({ onUncaughtError })` to report only `contract`, `server`, and `unknown` kinds.
3. **Standardized UI**: Replaced 14 custom error banners with `shared/ui/ErrorStateView`.
4. **Outcome**: Sentry noise dropped by 75%, and support engineers could trace user-reported issues in seconds using the displayed `Reference: <requestId>`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between expected (operational) errors and unexpected errors?</summary>

Expected errors (400 validation, 404, 403, 409 conflict, offline) are normal product states handled in `model/` and `ui/` with specific user actions, and are not reported to error monitoring. Unexpected errors (bugs, `contract` mismatches, unhandled 500s) are caught by error boundaries, shown with a generic fallback, and reported once to monitoring.

</details>

<details>
<summary>2. Why normalize all thrown values into a single AppError class?</summary>

Without normalization, every component inspects `AxiosError`, `Response`, `ZodError`, and `Error` differently. Normalizing once at the `api/` boundary lets `QueryClient`, `model/`, and `ErrorBoundary` fallbacks switch on a single `error.kind` discriminant.

</details>

<details>
<summary>3. Why do errors inside async event handlers not trigger React ErrorBoundary?</summary>

React Error Boundaries only catch errors thrown during **rendering**, lifecycle methods, and constructors of child components. Async callbacks (`onClick`, `setTimeout`, Promises) run outside React's render stack, so `model/` must handle them via `try/catch`, `useMutation`, or `useActionState`—or explicitly rethrow into render state if a boundary should catch them.

</details>

<details>
<summary>4. How should AbortError be treated in toAppError()?</summary>

`AbortError` represents an intentional cancellation (unmount, navigation, StrictMode remount, or superseded search), not a failure. Re-throwing it or ignoring it ensures TanStack Query does not show error toasts or retry cancelled requests.

</details>

<details>
<summary>5. Where should Error Boundaries be placed in a React application?</summary>

In three tiers: a **Root boundary** in `app/` (last-resort app crash recovery), **Route boundaries** in `routes/` (so one broken page keeps navigation intact), and **Widget boundaries** around risky third-party embeds or non-critical panels.

</details>

<details>
<summary>6. What is a correlation / request ID, and how does it help debugging?</summary>

It is a unique ID (`X-Request-Id`) generated per request or returned by the backend. Attaching it to `AppError.requestId`, monitoring events, and optionally displaying it as `Reference: <id>` in `ErrorStateView` lets support match a user screenshot directly to backend logs.

</details>

<details>
<summary>7. How does React 19 improve root-level error reporting?</summary>

React 19's `createRoot(container, { onCaughtError, onUncaughtError, onRecoverableError })` provides first-class hooks to report boundary-caught and uncaught errors centrally without custom monkey-patching.

</details>

<details>
<summary>8. Why should you never clear form inputs when a submit mutation fails?</summary>

Clearing form state on a 409 conflict, 422 validation error, or 503 outage destroys the user's work. Keep form state intact in `model/`, map `AppError.fields` to inline field errors, and let the user fix or retry immediately.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify Error Kinds into Retryable vs. Non-Retryable</summary>

Which `AppErrorKind` values should set `retryable: true` by default in `AppError`?

**Solution:**
`network`, `server` (5xx), and `rate_limited` (429). Never auto-retry `validation`, `forbidden`, `not_found`, `conflict`, or `contract`.

</details>

<details>
<summary>Exercise 2 (Easy): Map HTTP Status Codes to AppErrorKind</summary>

Write a pure `kindFromStatus(status: number): AppErrorKind` function handling `401`, `403`, `404`, `409`, `422`, `429`, and `>= 500`.

**Solution:**
```ts
export function kindFromStatus(status: number): AppErrorKind {
  if (status === 401) return 'unauthenticated';
  if (status === 403) return 'forbidden';
  if (status === 404) return 'not_found';
  if (status === 409) return 'conflict';
  if (status === 400 || status === 422) return 'validation';
  if (status === 429) return 'rate_limited';
  if (status >= 500) return 'server';
  return 'unknown';
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Unit-Test messageFor Across All Error Kinds</summary>

Write a Vitest `it.each` test ensuring `messageFor` returns a non-empty user-friendly string and never leaks raw internal text for `server` errors.

**Solution:**
```ts
import { describe, expect, it } from 'vitest';
import { AppError } from './app-error';
import { messageFor } from './messages';

describe('messageFor', () => {
  it.each([
    ['network', 'connection'],
    ['forbidden', 'permission'],
    ['server', 'Something went wrong'],
  ] as const)('formats %s safely', (kind, expectedSubstring) => {
    const err = new AppError({ kind, message: 'INTERNAL_SQL_STACK_TRACE' });
    const msg = messageFor(err);
    expect(msg).toContain(expectedSubstring);
    expect(msg).not.toContain('INTERNAL_SQL_STACK_TRACE');
  });
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Isolate a Failing Widget with ErrorBoundary</summary>

Wrap `<AnalyticsChartContainer />` so its failure shows `<ErrorStateView />` without crashing `<DashboardSummaryContainer />`.

**Solution:**
```tsx
import { ErrorBoundary } from 'react-error-boundary';
import { ErrorStateView } from '@/shared/ui/ErrorStateView';

export function DashboardRoute() {
  return (
    <div>
      <DashboardSummaryContainer />
      <ErrorBoundary
        fallbackRender={({ resetErrorBoundary }) => (
          <ErrorStateView
            title="Chart unavailable"
            message="Could not render analytics right now."
            onRetry={resetErrorBoundary}
          />
        )}
      >
        <AnalyticsChartContainer />
      </ErrorBoundary>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Map Validation Field Errors in model/</summary>

Given `AppError` with `fields: { email: ['Already taken'] }`, write a `model/` helper that extracts `emailError` for a pure `ui/` form component.

**Solution:**
```ts
import type { AppError } from '@/shared/lib/errors/app-error';

export function extractFieldError(error: AppError | null, field: string): string | null {
  if (!error || error.kind !== 'validation') return null;
  return error.fields?.[field]?.[0] ?? null;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Handle Stale Chunk Errors After Deployment</summary>

Write a handler for Vite dynamic import failures (`Failed to fetch dynamically imported module`) that reloads the page at most once per session using `sessionStorage` to prevent infinite reload loops.

**Solution:**
```ts
export function recoverFromChunkError(error: unknown, storage: Storage = window.sessionStorage): boolean {
  const message = error instanceof Error ? error.message : String(error);
  const isChunkError =
    message.includes('Failed to fetch dynamically imported module') ||
    message.includes('Importing a module script failed');

  if (!isChunkError) return false;
  if (storage.getItem('chunk_reload_attempted') === '1') return false;

  storage.setItem('chunk_reload_attempted', '1');
  window.location.reload();
  return true;
}
```

</details>

---

**Navigation:** [← Previous: API Architecture](./02-api-architecture.md) | [Module Index](./README.md) | [Next: Scaling Large Applications →](./04-scaling-large-applications.md)
