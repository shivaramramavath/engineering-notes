# React `use()`: Conditional Context & Promise Unwrapping in React 19

- **Topic**: `03-hooks`
- **React version**: React 19+ (Standard in React 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Built into `'react'`; unlike traditional hooks, `use()` can be called conditionally inside `if` blocks, after early returns, and inside loops. React Compiler 1.0 treats `use()` as a suspension/context read boundary.

---

## 1. Concept Overview

Traditional hooks (`useState`, `useEffect`, `useContext`) must be called unconditionally at the top level of a component because React tracks them via a positional linked list on the Fiber node. Calling them inside an `if` branch shifts hook indices and corrupts state.

React 19's `use(resource)` is a render-phase API (not stored in the hook linked list) that reads **Promises** and **React Contexts**—and **can be called conditionally** after early returns or inside `if` statements and loops.

```text
use(resource)
  ├── Context ──► Reads nearest <Context value={...}> (even inside `if`!)
  └── Promise
        ├── pending   ──► Suspends to nearest <Suspense fallback={...}>
        ├── fulfilled ──► Returns resolved value T
        └── rejected  ──► Bubbles error to nearest <ErrorBoundary>
```

- **Architecture Layer Fit**: `api/` owns cached Promise loaders (`ApiClient` + cache/query layer); `model/` (thin container or view-model boundary) unwraps `use(promise)` or `use(Context)` inside `<Suspense>` + `<ErrorBoundary>` and passes resolved plain data down to pure `ui/` components.

---

## 2. Key Mechanics & Architecture

```ts
import { use } from 'react';

const value = use<T>(resource: Promise<T> | React.Context<T>): T;
```

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Render phase (synchronous context lookup or promise status inspection) |
| **Batching Semantics** | Suspense resolution batches multiple resolved siblings in one commit |
| **StrictMode Behavior** | Double-renders in dev; Promises MUST be cached outside render to avoid infinite loops |
| **React Compiler Impact** | Preserves suspension boundaries; memoizes downstream `ui/` JSX |
| **Conditional Rules** | Allowed inside `if`, loops, and after early returns (must still run inside a Component or Custom Hook) |

---

## 3. Real-World Code Examples

### Example 1: Basic Pattern — Conditional Context Reading (`<Context value={...}>`)

```tsx
import { createContext, use } from 'react';

const AdminConfigContext = createContext<{ debugMode: boolean } | null>(null);

export function FeaturePanel({ isAdmin }: { isAdmin: boolean }) {
  if (!isAdmin) {
    return <p className="text-sm text-zinc-500">Standard User View</p>;
  }

  // ✅ Allowed: conditional Context read after an early return!
  const config = use(AdminConfigContext);
  return (
    <div className="p-3 border rounded text-xs">
      Admin Debug Mode: {config?.debugMode ? 'ON' : 'OFF'}
    </div>
  );
}
```

### Example 2: Realistic Layered Promise Unwrapping (`api/` + `model/` + pure `ui/`)

```tsx
// features/users/api/userApi.ts (Cached Promise Loader)
export interface UserProfile {
  id: string;
  name: string;
  role: string;
}

export interface UserApi {
  getUserPromise(id: string): Promise<UserProfile>;
}

export function createCachedUserApi(fetcher: (id: string) => Promise<UserProfile>): UserApi {
  const cache = new Map<string, Promise<UserProfile>>();
  return {
    getUserPromise(id: string) {
      if (!cache.has(id)) cache.set(id, fetcher(id));
      return cache.get(id)!;
    },
  };
}

// features/users/ui/UserCard.tsx (Pure UI — zero React `use()` or `api/` imports)
export function UserCard({ name, role }: { name: string; role: string }) {
  return (
    <article className="p-4 border rounded-xl">
      <h3 className="font-bold">{name}</h3>
      <p className="text-xs text-zinc-500">{role}</p>
    </article>
  );
}

// features/users/model/UserProfileContainer.tsx (Thin container boundary)
import { Suspense, use } from 'react';
import type { UserApi, UserProfile } from '../api/userApi';
import { UserCard } from '../ui/UserCard';

function UserLoader({ promise }: { promise: Promise<UserProfile> }) {
  const user = use(promise);
  return <UserCard name={user.name} role={user.role} />;
}

export function UserProfileContainer({ userId, api }: { userId: string; api: UserApi }) {
  const promise = api.getUserPromise(userId);
  return (
    <Suspense fallback={<div role="status" aria-busy="true">Loading profile...</div>}>
      <UserLoader promise={promise} />
    </Suspense>
  );
}
```

### Example 3: Edge Case — Server-to-Client Promise Streaming

A React Server Component can start an async query and pass the unresolved `Promise<Metrics>` as a prop to a Client Component (`'use client'`), which unwraps it inside `<Suspense>` using `use(metricsPromise)` without blocking initial HTML streaming.

### Example 4: Failure Mode & Fix — Creating an Uncached Promise During Render

```tsx
// ❌ WRONG: fetch() inside render creates a brand-new Promise on every render -> INFINITE LOOP!
function BrokenUser({ id }: { id: string }) {
  const user = use(fetch(`/api/users/${id}`).then((r) => r.json()));
  return <div>{user.name}</div>;
}

// ✅ FIXED: Read a cached Promise from api/ or a prop passed from a parent/server
function FixedUser({ userPromise }: { userPromise: Promise<{ name: string }> }) {
  const user = use(userPromise);
  return <div>{user.name}</div>;
}
```

Output:

```text
1. Initial render (pending): "Loading..."
2. Promise resolves: "Ready!"
```

### Example 5: Modern React 19 Pattern — Conditional Context + Conditional Promise

```tsx
import { createContext, Suspense, use } from 'react';

const FlagsContext = createContext({ liveMetrics: false });

function MetricsContent({ metricsPromise }: { metricsPromise: Promise<{ uptime: number }> }) {
  const flags = use(FlagsContext);
  if (!flags.liveMetrics) return <p>Live metrics disabled.</p>;

  const metrics = use(metricsPromise);
  return <p>Uptime: {metrics.uptime}%</p>;
}

export function MetricsPanel({ metricsPromise }: { metricsPromise: Promise<{ uptime: number }> }) {
  return (
    <Suspense fallback={<p>Loading metrics...</p>}>
      <MetricsContent metricsPromise={metricsPromise} />
    </Suspense>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `use(fetch(...))` inline in render** | Creates a new Promise every render, causing an infinite suspension loop | Cache Promises in `api/` (`Map`, TanStack Query `useSuspenseQuery`, or RSC prop) |
| **Using `use(promise)` without `<Suspense>`** | Uncaught suspension throws a runtime error | Always wrap with `<Suspense fallback={...}>` |
| **Omitting `<ErrorBoundary>` around `use(promise)`** | Rejected Promises crash the entire React tree | Pair `<Suspense>` with `<ErrorBoundary>` |
| **Wrapping `use(promise)` in `try/catch`** | `catch` intercepts the thrown Promise and breaks Suspense | Let React catch the suspension; handle rejections via `<ErrorBoundary>` |
| **Calling `use()` in plain utility functions** | `use()` requires an active Component or Custom Hook Fiber | Only call inside components or custom hooks |
| **Putting `use(apiPromise)` inside pure `ui/` leaves** | Couples `ui/` to async/Suspense orchestration | Unwrap in `model/` containers and pass plain props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`:
1. **Context**: `use(Context)` calls `readContext(Context)` directly on the current Fiber's dependency list—no hook slot is allocated on `fiber.memoizedState`.
2. **Promise**: React instruments the Promise with `status` (`'pending' | 'fulfilled' | 'rejected'`), `value`, and `reason`.
   - If `'fulfilled'`, returns `promise.value` synchronously.
   - If `'rejected'`, throws `promise.reason` to the nearest `<ErrorBoundary>`.
   - If `'pending'`, attaches a `.then()` listener and throws the Promise to unwind to the nearest `<Suspense>` boundary, resuming render once settled.

---

## 6. Performance, Bundling & React Compiler

- **Streaming SSR**: Eliminates client waterfalls by letting Server Components stream Promises directly into Client `<Suspense>` boundaries.
- **Zero Extra Bundle Cost**: Built into `'react'`.
- **React Compiler 1.0**: Understands `use()` suspension points and safely memoizes post-unwrap computations.

---

## 7. Accessibility (a11y) & Usability

- Give `<Suspense fallback={...}>` elements `role="status"` and `aria-busy="true"` so screen readers announce loading states.
- Avoid shifting keyboard focus abruptly when a Suspense fallback swaps to resolved content.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen, act } from '@testing-library/react';
import { Suspense, use } from 'react';
import { describe, it, expect } from 'vitest';

describe('use(promise)', () => {
  it('renders Suspense fallback then resolves content', async () => {
    let resolve!: (v: string) => void;
    const promise = new Promise<string>((r) => { resolve = r; });

    function Reader({ p }: { p: Promise<string> }) {
      return <span>{use(p)}</span>;
    }

    render(
      <Suspense fallback={<span>Loading...</span>}>
        <Reader p={promise} />
      </Suspense>
    );

    expect(screen.getByText('Loading...')).toBeInTheDocument();
    await act(async () => resolve('Loaded!'));
    expect(await screen.findByText('Loaded!')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | Conditional hooks forbidden; async data required `useEffect` or Suspense wrappers | Refactor conditional `useContext` reads to `use(Context)` |
| **React 19** | `use()` stabilized in `'react'` for Promises and Contexts | Use `<Context value={...}>` + `use()` for conditional reads and RSC streaming |

---

## 10. Security & Hardening

1. **RSC Promise Serialization**: Never resolve Promises passed from Server to Client Components with secrets, tokens, or internal stack traces.
2. **Error Boundary Sanitization**: Display generic user-safe messages in `<ErrorBoundary>` fallbacks instead of raw `error.message` from backend failures.

---

## 11. Real-World Case Study

An enterprise compliance dashboard used `use(TenantContext)` inside an early-return gate in `model/ComplianceContainer.tsx` so non-EU tenants skipped fetching EU regulatory rules entirely. EU tenants unwrapped a cached `api.getEuPoliciesPromise()` inside `<Suspense>` + `<ErrorBoundary>`, passing plain `policies: string[]` props into pure `ui/ComplianceList.tsx`.

---

## 12. Interview Q&A

<details>
<summary>1. Why can `use()` be called conditionally when `useContext` cannot?</summary>

`useContext` is a standard hook tied to the Fiber's positional hook linked list. `use()` does not allocate a hook node on `fiber.memoizedState`; it reads Context or inspects Promise status directly, so conditional calls never misalign hook indices.
</details>

<details>
<summary>2. What happens if you pass an uncached `fetch()` Promise created during render to `use()`?</summary>

Each render creates a new pending Promise, causing React to suspend, resolve, re-render, create a new Promise, and suspend again in an infinite loop.
</details>

<details>
<summary>3. Why must you never wrap `use(promise)` in a `try/catch` block?</summary>

React triggers `<Suspense>` by throwing the pending Promise. A `try/catch` block intercepts that thrown Promise and breaks Suspense.
</details>

<details>
<summary>4. How are rejected Promises handled by `use(promise)`?</summary>

React throws `promise.reason` during render, bubbling it to the nearest `<ErrorBoundary>`.
</details>

<details>
<summary>5. Can `use()` be called inside a plain JavaScript utility function?</summary>

No. `use()` must be called inside a React Component or a Custom Hook so React has an active Fiber context.
</details>

<details>
<summary>6. Does `use()` replace TanStack Query?</summary>

No. `use()` is a low-level Promise/Context unwrapping primitive without caching, invalidation, retries, or `gcTime` management. TanStack Query v5 provides `useSuspenseQuery` on top of Suspense.
</details>

<details>
<summary>7. How does `use()` enable Server-to-Client streaming?</summary>

A Server Component starts an async operation and passes the unresolved Promise as a prop to a Client Component, which unwraps it with `use(promise)` inside `<Suspense>` as data streams in.
</details>

<details>
<summary>8. What is the React 19 syntax for providing Context read by `use(Context)`?</summary>

`<MyContext value={val}>` replaces `<MyContext.Provider value={val}>` (though `.Provider` remains supported).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Conditional Theme Reader</summary>

```tsx
import { createContext, use } from 'react';

const ThemeContext = createContext<'light' | 'dark'>('dark');

export function ThemeBox({ useOverride }: { useOverride: boolean }) {
  const theme = useOverride ? use(ThemeContext) : 'system';
  return <div className="p-3 border rounded">Theme: {theme}</div>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Cached Announcement Loader</summary>

```tsx
import { Suspense, use } from 'react';

const announcementPromise = Promise.resolve('React 19.3 is live!');

function AnnouncementText() {
  return <p>{use(announcementPromise)}</p>;
}

export function AnnouncementBanner() {
  return (
    <Suspense fallback={<p>Loading announcement...</p>}>
      <AnnouncementText />
    </Suspense>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Conditional Permission Gate</summary>

```tsx
import { createContext, use, type ReactNode } from 'react';

const PermissionsContext = createContext<string[]>([]);

export function PermissionGate({
  isAuthenticated,
  required,
  children,
}: {
  isAuthenticated: boolean;
  required: string;
  children: ReactNode;
}) {
  if (!isAuthenticated) return <p>Please sign in.</p>;
  const perms = use(PermissionsContext);
  if (!perms.includes(required)) return <p role="alert">Missing permission: {required}</p>;
  return <>{children}</>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Generic Promise Cache Factory (`api/`) </summary>

```ts
export function createPromiseCache<K, V>(loader: (key: K) => Promise<V>) {
  const cache = new Map<K, Promise<V>>();
  return {
    get: (key: K) => {
      if (!cache.has(key)) cache.set(key, loader(key));
      return cache.get(key)!;
    },
    invalidate: (key: K) => cache.delete(key),
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Conditional Multi-Resource Suspense Reader</summary>

```tsx
import { Suspense, use } from 'react';

function Overview({
  userPromise,
  auditPromise,
  includeAudit,
}: {
  userPromise: Promise<{ name: string }>;
  auditPromise: Promise<string[]>;
  includeAudit: boolean;
}) {
  const user = use(userPromise);
  const audits = includeAudit ? use(auditPromise) : [];
  return (
    <div>
      <h3>{user.name}</h3>
      {includeAudit && <ul>{audits.map((a) => <li key={a}>{a}</li>)}</ul>}
    </div>
  );
}

export function OverviewBoundary(props: {
  userPromise: Promise<{ name: string }>;
  auditPromise: Promise<string[]>;
  includeAudit: boolean;
}) {
  return (
    <Suspense fallback={<p>Loading overview...</p>}>
      <Overview {...props} />
    </Suspense>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Retryable ErrorBoundary + Cache Invalidation</summary>

```tsx
import { Component, Suspense, use, useState, type ReactNode } from 'react';

class RetryBoundary extends Component<{ onRetry: () => void; children: ReactNode }, { failed: boolean }> {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  render() {
    if (this.state.failed) {
      return (
        <button type="button" onClick={() => { this.setState({ failed: false }); this.props.onRetry(); }}>
          Retry
        </button>
      );
    }
    return this.props.children;
  }
}

export function RetryableResource({ load }: { load: () => Promise<string> }) {
  const [promise, setPromise] = useState(load);
  return (
    <RetryBoundary onRetry={() => setPromise(load())}>
      <Suspense fallback={<p>Loading...</p>}>
        <DataView promise={promise} />
      </Suspense>
    </RetryBoundary>
  );
}

function DataView({ promise }: { promise: Promise<string> }) {
  return <p>{use(promise)}</p>;
}
```
</details>

---

**Navigation:** [← Previous: `useFormStatus`](./17-useFormStatus.md) | [Module Index](./README.md) | [Next: `useEffectEvent` →](./19-useEffectEvent.md)
