# Refresh Token Flow

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Single-flight refresh logic lives in plain TypeScript (`api/`) with zero React bundle overhead; `model/` bridges session expiry to `AuthStore` and TanStack Query.

---

## 1. Concept Overview

Access tokens should be **short-lived** (5–15 minutes) so a stolen token has a tiny blast radius. A longer-lived **refresh token** stored in an `HttpOnly` cookie silently obtains new access tokens so users stay signed in.

```mermaid
sequenceDiagram
  participant Model as model/ + TanStack Query
  participant Client as api/RefreshingApiClient
  participant Refresher as api/SingleFlightRefresher
  participant Server as Auth / Resource Server
  Model->>Client: GET /projects (expired access token)
  Client->>Server: Request
  Server-->>Client: 401 Unauthorized
  Client->>Refresher: refresh() (single-flight lock)
  Refresher->>Server: POST /auth/refresh (HttpOnly cookie, bypasses Client)
  Server-->>Refresher: 200 { accessToken } + rotated cookie
  Refresher-->>Client: new accessToken
  Client->>Server: Retry GET /projects ONCE
  Server-->>Client: 200 OK
```

| Strategy | Trigger | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Reactive (Recommended)** | Request fails with `401` | Simple, no clock-skew logic | One extra round trip on expiry |
| **Proactive** | Timer fires before `exp` | Fewer `401`s | Background tabs throttle timers; clock skew |

---

## 2. Key Mechanics & Architecture

A naive "on 401, refresh and retry" breaks in three ways:
1. **Stampede**: 10 concurrent `401`s trigger 10 `/auth/refresh` calls—breaking **refresh token rotation** (the server sees reuse and revokes the session).
2. **Infinite loop**: The retry also returns `401`, or `/auth/refresh` itself `401`s and triggers another refresh.
3. **Failed refresh**: The refresh token is revoked/expired, leaving the app stuck.

**Solution:**
- **Single-flight promise**: Cache the active `refreshPromise` in `api/` and reset it in `.finally()`. Concurrent `401`s await the exact same promise.
- **Retry once & bypass**: The refresh call uses raw `fetch` (or a separate Axios instance), never the `RefreshingApiClient`. Original requests retry **at most once**, and login/refresh endpoints pass `skipAuthRefresh: true`.
- **Event bridge**: When refresh fails, emit on an `AuthEventBus` interface so `model/` clears `TokenStorage`, calls `queryClient.clear()`, and transitions `AuthStore` to `unauthenticated` (never `window.location.href = "/login"`, which wipes in-memory state).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Async network recovery inside `api/`; expiry listener runs in `model/` `useEffect`. |
| **Batching Semantics** | `tokens.set(null)` + `queryClient.clear()` + `authStore.setUnauthenticated()` batch in React 19. |
| **StrictMode Behavior** | Double-mounted expiry listener must return its unsubscribe cleanup (`authEvents.on(...)`). |
| **React Compiler Impact** | Compiler 1.0 stabilizes `onReauthenticate` callbacks passed to `ui/SessionExpiredBanner`. |

---

## 3. Real-World Code Examples

### Layered Example: `api/` (`TokenRefresher` + `RefreshingApiClient` + `FakeTokenRefresher`) -> `model/` -> `ui/`

#### 1. `api/token-refresher.ts` (Interfaces + Single-Flight Real & Fake)
```ts
import type { TokenStorage } from "./auth-client";

export class RefreshFailedError extends Error {
  constructor(message = "Refresh token expired or revoked") {
    super(message);
    this.name = "RefreshFailedError";
  }
}

export interface TokenRefresher {
  refresh(): Promise<string>;
}

export interface AuthEventBus {
  subscribe(listener: () => void): () => void;
  emitSessionExpired(): void;
}

export function createAuthEventBus(): AuthEventBus {
  const listeners = new Set<() => void>();
  return {
    subscribe: (l) => {
      listeners.add(l);
      return () => { listeners.delete(l); };
    },
    emitSessionExpired: () => listeners.forEach((l) => l()),
  };
}

export class SingleFlightRefresher implements TokenRefresher {
  private inFlight: Promise<string> | null = null;
  private readonly baseUrl: string;
  private readonly tokens: TokenStorage;

  constructor(baseUrl: string, tokens: TokenStorage) {
    this.baseUrl = baseUrl;
    this.tokens = tokens;
  }

  refresh(): Promise<string> {
    this.inFlight ??= (async () => {
      // Raw fetch bypasses ApiClient's 401 handler to prevent infinite loops
      const res = await fetch(`${this.baseUrl}/auth/refresh`, {
        method: "POST",
        credentials: "include",
      });
      if (!res.ok) throw new RefreshFailedError();
      const { accessToken } = (await res.json()) as { accessToken: string };
      this.tokens.set(accessToken);
      return accessToken;
    })().finally(() => {
      this.inFlight = null;
    });

    return this.inFlight;
  }
}

export class FakeTokenRefresher implements TokenRefresher {
  calls = 0;
  private shouldFail = false;
  private readonly tokens: TokenStorage;

  constructor(tokens: TokenStorage) { this.tokens = tokens; }
  failNext() { this.shouldFail = true; }

  async refresh(): Promise<string> {
    this.calls += 1;
    if (this.shouldFail) throw new RefreshFailedError();
    const next = `refreshed-token-${this.calls}`;
    this.tokens.set(next);
    return next;
  }
}
```

#### 2. `api/refreshing-client.ts` (Wraps `ApiClient` with 1x retry + `skipAuthRefresh`)
```ts
import type { ApiClient, RequestOptions } from "./api-client";
import type { AuthEventBus, TokenRefresher } from "./token-refresher";
import { ApiError } from "../domain/api-error";

export type RefreshRequestOptions = RequestOptions & { skipAuthRefresh?: boolean };

export class RefreshingApiClient implements ApiClient {
  private readonly inner: ApiClient;
  private readonly refresher: TokenRefresher;
  private readonly events: AuthEventBus;

  constructor(inner: ApiClient, refresher: TokenRefresher, events: AuthEventBus) {
    this.inner = inner;
    this.refresher = refresher;
    this.events = events;
  }

  private async withRefresh<T>(fn: () => Promise<T>, skip?: boolean): Promise<T> {
    try {
      return await fn();
    } catch (err) {
      if (err instanceof ApiError && err.status === 401 && !skip) {
        try {
          await this.refresher.refresh();
        } catch {
          this.events.emitSessionExpired();
          throw err;
        }
        return fn(); // Retry exactly once with updated TokenStorage
      }
      throw err;
    }
  }

  get<T>(path: string, options?: RefreshRequestOptions) {
    return this.withRefresh(() => this.inner.get<T>(path, options), options?.skipAuthRefresh);
  }
  post<T>(path: string, body?: unknown, options?: RefreshRequestOptions) {
    return this.withRefresh(() => this.inner.post<T>(path, body, options), options?.skipAuthRefresh);
  }
  patch<T>(path: string, body?: unknown, options?: RefreshRequestOptions) {
    return this.withRefresh(() => this.inner.patch<T>(path, body, options), options?.skipAuthRefresh);
  }
  delete<T = void>(path: string, options?: RefreshRequestOptions) {
    return this.withRefresh(() => this.inner.delete<T>(path, options), options?.skipAuthRefresh);
  }
}
```

#### 3. `model/useSessionExpiryBridge.ts` & `ui/SessionExpiredBanner.tsx`
```tsx
// model/useSessionExpiryBridge.ts
import { useEffect } from "react";
import { useQueryClient } from "@tanstack/react-query";
import type { AuthEventBus } from "../api/token-refresher";
import type { TokenStorage } from "../api/auth-client";
import type { AuthStore } from "../state/auth-store";

export function useSessionExpiryBridge(deps: {
  events: AuthEventBus;
  tokens: TokenStorage;
  authStore: AuthStore;
}) {
  const { events, tokens, authStore } = deps;
  const queryClient = useQueryClient();

  useEffect(() => {
    return events.subscribe(() => {
      tokens.set(null);
      queryClient.clear();
      authStore.setUnauthenticated();
    });
  }, [events, tokens, authStore, queryClient]);
}
```

```tsx
// ui/SessionExpiredBanner.tsx — Pure UI: Props in, Events out
type SessionExpiredBannerProps = {
  isExpired: boolean;
  onSignInAgain: () => void;
};

export function SessionExpiredBanner({ isExpired, onSignInAgain }: SessionExpiredBannerProps) {
  if (!isExpired) return null;
  return (
    <div role="alert">
      <p>Your session expired. Sign in again to continue.</p>
      <button type="button" onClick={onSignInAgain}>Sign in</button>
    </div>
  );
}
```

```text
Output:
- 3 concurrent 401 responses -> SingleFlightRefresher executes 1 POST /auth/refresh; all 3 callers retry once and resolve.
- Refresh returns 401 -> events.emitSessionExpired() -> tokens cleared, queryClient.clear(), AuthStore set to "unauthenticated".
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| No single-flight lock on refresh | N concurrent `401`s fire N refresh requests, triggering rotation-reuse revocation | Share one `inFlight` promise and reset in `.finally()` |
| Calling `/auth/refresh` through the same `ApiClient` | A `401` from `/auth/refresh` triggers another refresh in an infinite loop | Use raw `fetch` (or an unintercepted client) inside `TokenRefresher` |
| Retrying more than once | Recursive retries hammer the server when a token lacks permissions | Retry **at most once**, then throw the `401` `ApiError` |
| Hard redirect `window.location.href = "/login"` | Destroys all React state and unsaved form input | Emit `sessionExpired`, transition `AuthStore` to `unauthenticated`, and let router guards navigate |
| Storing refresh tokens in `localStorage` | Exposes long-lived credentials to XSS | Keep refresh tokens in `HttpOnly; Secure; SameSite=Lax` cookies |
| Multi-tab rotation collision | Two tabs refresh with the same cookie simultaneously | Use server-side rotation grace windows or `navigator.locks.request("auth-refresh", ...)` |

---

## 5. React Internals: Beneath the Abstraction

Because `SingleFlightRefresher` and `AuthEventBus` live outside React's Fiber tree in `api/`, concurrent `useQuery` hooks from different subtrees all share the same in-flight refresh promise without extra context renders. When refresh fails, `useSessionExpiryBridge` updates `AuthStore` (subscribed via `useSyncExternalStore`) and clears TanStack Query in one batched commit.

---

## 6. Performance, Bundling & React Compiler

- **Zero extra dependencies**: `SingleFlightRefresher` and `navigator.locks` are native browser APIs.
- **No wasted retries**: Single-flight ensures 10 parallel queries on page wake-up trigger exactly 1 refresh round trip instead of 10.
- **React Compiler 1.0**: Automatically memoizes `onSignInAgain` callbacks in `model/` containers.

---

## 7. Accessibility (a11y) & Usability

- Render session-expiry notices in `role="alert"` so screen readers announce why work paused.
- Avoid hard page reloads so users don't lose keyboard focus context or unsaved draft state; preserve the current path for post-login return.

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<SessionExpiredBanner isExpired onSignInAgain={vi.fn()} />` and assert the alert and button click.
2. **Single-flight unit test**: Mock slow `fetch` in `SingleFlightRefresher`, call `Promise.all([refresher.refresh(), refresher.refresh(), refresher.refresh()])`, and assert `fetch` was called **1 time**.
3. **Bridge `renderHook` test**: Trigger `events.emitSessionExpired()` inside `renderHook(() => useSessionExpiryBridge(...))` and assert `tokens.get() === null`, `queryClient` is empty, and `authStore.getState().status === "unauthenticated"`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Expiry callbacks outside React events were unbatched. | Upgrade to React 18+ for automatic batching. |
| **React 18** | StrictMode double-mounts `useSessionExpiryBridge` `useEffect`. | Always return `events.subscribe(...)` cleanup. |
| **React 19.3** | Compiler 1.0 + `useSyncExternalStore` + `navigator.locks` widely available. | Keep refresh mechanics in `api/` and bridge to `state/` via `model/`. |

---

## 10. Security & Hardening

- **Refresh token rotation**: Server issues a new `HttpOnly` refresh cookie on each `/auth/refresh` and invalidates the old one; single-flight prevents accidental false-positive reuse alarms.
- **Cross-tab coordination**: Use `navigator.locks.request("auth-refresh", ...)` + `BroadcastChannel("auth")` so two tabs don't race on rotation and logout propagates across all tabs.
- **Skip refresh on auth endpoints**: Pass `skipAuthRefresh: true` on `/auth/login` so a `401` (wrong password) never attempts a token refresh.

---

## 11. Real-World Case Study

A collaborative analytics app experienced random user logouts every 15 minutes when dashboards mounted 6 parallel widgets. Each widget's `401` fired its own `/auth/refresh`, and the second request tripped the server's refresh-token reuse detector, revoking the entire session family. Wrapping `ApiClient` with `SingleFlightRefresher` and adding `navigator.locks` for multi-tab refreshes reduced refresh calls by 85% and eliminated false revocations.

---

## 12. Interview Q&A

<details>
<summary>1. What is a "refresh stampede" and how do you prevent it?</summary>
When multiple concurrent requests fail with 401 at once, each tries to refresh the token independently. Prevent it by caching a single in-flight promise (<code>this.inFlight ??= ...</code>) and clearing it in <code>.finally()</code>.
</details>

<details>
<summary>2. Why must the refresh call bypass the main <code>ApiClient</code> 401 interceptor?</summary>
If <code>/auth/refresh</code> returns 401 and goes through the same 401 handler, it will try to refresh itself infinitely.
</details>

<details>
<summary>3. Why is <code>navigator.locks</code> useful with refresh token rotation across browser tabs?</summary>
Tabs share the <code>HttpOnly</code> refresh cookie. Without cross-tab locking, two tabs refreshing simultaneously can cause the second tab to present an already-rotated token, triggering reuse revocation.
</details>

<details>
<summary>4. Why should you avoid <code>window.location.href = "/login"</code> when refresh fails?</summary>
A hard reload wipes all in-memory state and unsaved user work. Emit an event to transition <code>AuthStore</code> to <code>unauthenticated</code> and let the router guard redirect cleanly.
</details>

<details>
<summary>5. Why retry a 401-failed request at most once?</summary>
If the retried request with a brand-new token still returns 401, the issue is permissions or server rejection—retrying again would loop.
</details>

<details>
<summary>6. What is the difference between reactive and proactive refresh?</summary>
Reactive refreshes only when a request returns 401; proactive schedules a timer before JWT <code>exp</code>. Reactive is simpler and immune to background-tab timer throttling and clock skew.
</details>

<details>
<summary>7. Why pass <code>skipAuthRefresh: true</code> on login requests?</summary>
A 401 from <code>/auth/login</code> means invalid credentials, not an expired access token.
</details>

<details>
<summary>8. What must happen in the UI/cache layer when refresh fails?</summary>
Clear <code>TokenStorage</code>, call <code>queryClient.clear()</code> to drop private cached data, and set <code>AuthStore</code> to <code>unauthenticated</code>.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Single-flight promise wrapper</summary>

```ts
export function createSingleFlight<T>(fn: () => Promise<T>): () => Promise<T> {
  let pending: Promise<T> | null = null;
  return () => {
    pending ??= fn().finally(() => { pending = null; });
    return pending;
  };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Guard against retrying <code>/auth/login</code></summary>

```ts
export function shouldAttemptRefresh(status: number, skipAuthRefresh?: boolean): boolean {
  return status === 401 && !skipAuthRefresh;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Cross-tab lock using <code>navigator.locks</code></summary>

```ts
export async function refreshWithTabLock(refreshFn: () => Promise<string>): Promise<string> {
  if (!("locks" in navigator)) return refreshFn();
  return navigator.locks.request("auth-refresh", () => refreshFn());
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Multi-tab logout sync with <code>BroadcastChannel</code></summary>

```ts
export function createLogoutSync(onRemoteLogout: () => void) {
  const channel = new BroadcastChannel("auth");
  channel.onmessage = (e) => {
    if (e.data === "logout") onRemoteLogout();
  };
  return {
    broadcastLogout: () => channel.postMessage("logout"),
    close: () => channel.close(),
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Vitest test verifying single-flight deduplication</summary>

```ts
import { describe, expect, it, vi } from "vitest";
import { createSingleFlight } from "./single-flight";

describe("single-flight refresh", () => {
  it("runs underlying refresh once for concurrent callers", async () => {
    const spy = vi.fn(async () => "new-token");
    const refresh = createSingleFlight(spy);
    const results = await Promise.all([refresh(), refresh(), refresh()]);
    expect(results).toEqual(["new-token", "new-token", "new-token"]);
    expect(spy).toHaveBeenCalledTimes(1);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Test <code>RefreshingApiClient</code> 401 -> refresh -> retry once</summary>

```ts
import { describe, expect, it } from "vitest";
import { RefreshingApiClient } from "../api/refreshing-client";
import { createAuthEventBus, FakeTokenRefresher } from "../api/token-refresher";
import { MemoryTokenStorage } from "../api/auth-client";
import { ApiError } from "../domain/api-error";

describe("RefreshingApiClient", () => {
  it("refreshes and retries once on 401", async () => {
    const tokens = new MemoryTokenStorage();
    let attempts = 0;
    const inner = {
      get: async <T>() => {
        attempts += 1;
        if (attempts === 1) throw new ApiError({ status: 401, message: "Expired" });
        return { ok: true } as T;
      },
      post: async <T>() => ({} as T),
      patch: async <T>() => ({} as T),
      delete: async <T>() => undefined as T,
    };
    const client = new RefreshingApiClient(inner, new FakeTokenRefresher(tokens), createAuthEventBus());
    await expect(client.get("/me")).resolves.toEqual({ ok: true });
    expect(attempts).toBe(2);
    expect(tokens.get()).toBe("refreshed-token-1");
  });
});
```
</details>

---

**Navigation:** [← Previous: Authentication](./03-authentication.md) | [Module Index](./README.md) | [Next: API Error Handling →](./05-api-error-handling.md)
