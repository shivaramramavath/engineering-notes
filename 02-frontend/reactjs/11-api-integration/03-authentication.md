# Authentication in React SPAs

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Auth state uses native React 19 `<Context value={...}>` + `use()` or Zustand v5.1 `useSyncExternalStore` in `state/`, keeping `ui/` components free of auth libraries.

---

## 1. Concept Overview

Authentication answers **"who is this user?"** (*authorization* answers "what may they do?"). On the frontend, your responsibilities are collecting credentials, holding identity proof safely, attaching it to requests, and synchronizing UI state. **The server enforces security** on every request; frontend auth checks only decide what to render.

In a layered architecture:
- **`domain/`** defines `User`, `Credentials`, and the tri-state `AuthState` (`loading | unauthenticated | authenticated`).
- **`api/`** defines `AuthApiClient` and `TokenStorage` interfaces (+ real HTTP and in-memory fakes).
- **`state/`** owns `AuthStore` (client session state, never raw server caches).
- **`model/`** owns `useAuthViewModel` / `useLoginViewModel` (orchestrates login, bootstrap, logout + `queryClient.clear()`).
- **`ui/`** renders `<LoginForm>` or `<UserBadge>` strictly from props.

```mermaid
sequenceDiagram
  participant UI as ui/LoginForm
  participant Model as model/useLoginViewModel
  participant Api as api/AuthApiClient
  participant Store as state/AuthStore + TokenStorage
  UI->>Model: onSubmit(email, password)
  Model->>Api: login(credentials)
  Api-->>Model: { accessToken, user }
  Model->>Store: tokenStorage.set(accessToken) & authStore.setAuthenticated(user)
  Model-->>UI: renders authenticated state
```

---

## 2. Key Mechanics & Architecture

### Cookie Sessions vs. Bearer Tokens (and the Hybrid Pattern)

| Storage | XSS Can Steal It? | CSRF Risk? | Survives Refresh? |
| :--- | :--- | :--- | :--- |
| **`localStorage` / `sessionStorage`** | **Yes** (persistent exfiltration) | No | Yes |
| **JS Memory (`MemoryTokenStorage`)** | Only while tab is open; not persistently exfiltrable | No | **No** (must silently refresh) |
| **`HttpOnly; Secure; SameSite` Cookie** | **No** (invisible to `document.cookie`) | **Yes** (needs `SameSite` / CSRF token) | Yes |

**Recommended SPA Pattern:** Store a short-lived **access token in JS memory** (`MemoryTokenStorage`) and a longer-lived **refresh token in an `HttpOnly; Secure; SameSite=Lax` cookie**. On page load, silently refresh to obtain a fresh access token ([04 — Refresh Token Flow](./04-refresh-token-flow.md)).

### Tri-State Auth (`loading | unauthenticated | authenticated`)
Never model auth as `user | null`. On initial page load, you don't yet know if a valid refresh cookie exists; collapsing `loading` into `unauthenticated` bounces logged-in users to `/login` on every reload ([Route Protection](../10-routing/04-route-protection.md)).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Session bootstrap runs in `useEffect` after mount; login/logout run in event/Action handlers. |
| **Batching Semantics** | `tokenStorage.set` + `authStore.setAuthenticated` + `queryClient.clear` batch cleanly in React 19. |
| **StrictMode Behavior** | Dev double-mount runs bootstrap twice; use a `cancelled` flag or `AbortController` so unmounted runs don't commit state. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `login` and `logout` callbacks in `model/` without manual `useCallback`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` -> `state/` -> `model/` -> `ui/`

#### 1. `domain/auth.ts` (Pure TypeScript)
```ts
import { z } from "zod";

export const UserSchema = z.object({
  id: z.string(),
  email: z.string().email(),
  role: z.enum(["member", "admin"]),
});

export type User = z.infer<typeof UserSchema>;
export type Credentials = { email: string; password: string };

export type AuthState =
  | { status: "loading" }
  | { status: "unauthenticated" }
  | { status: "authenticated"; user: User };
```

#### 2. `api/auth-client.ts` (`TokenStorage` + `AuthApiClient` interfaces + Real & Fake)
```ts
import type { Credentials, User } from "../domain/auth";

export interface TokenStorage {
  get(): string | null;
  set(token: string | null): void;
}

export class MemoryTokenStorage implements TokenStorage {
  private token: string | null = null;
  get() { return this.token; }
  set(token: string | null) { this.token = token; }
}

export interface AuthApiClient {
  login(credentials: Credentials): Promise<{ accessToken: string; user: User }>;
  refresh(signal?: AbortSignal): Promise<{ accessToken: string; user: User }>;
  logout(): Promise<void>;
}

export class HttpAuthApiClient implements AuthApiClient {
  private readonly baseUrl: string;
  constructor(baseUrl = "/api") { this.baseUrl = baseUrl; }

  async login(credentials: Credentials) {
    const res = await fetch(`${this.baseUrl}/auth/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      credentials: "include",
      body: JSON.stringify(credentials),
    });
    if (!res.ok) throw new Error("Invalid email or password");
    return res.json() as Promise<{ accessToken: string; user: User }>;
  }

  async refresh(signal?: AbortSignal) {
    const res = await fetch(`${this.baseUrl}/auth/refresh`, {
      method: "POST",
      credentials: "include",
      signal,
    });
    if (!res.ok) throw new Error("Session expired");
    return res.json() as Promise<{ accessToken: string; user: User }>;
  }

  async logout() {
    await fetch(`${this.baseUrl}/auth/logout`, { method: "POST", credentials: "include" });
  }
}

export class FakeAuthApiClient implements AuthApiClient {
  private activeSession = false;
  async login(c: Credentials) {
    if (c.password !== "secret") throw new Error("Invalid email or password");
    this.activeSession = true;
    return { accessToken: "fake-jwt-1", user: { id: "u-1", email: c.email, role: "member" as const } };
  }
  async refresh() {
    if (!this.activeSession) throw new Error("No session");
    return { accessToken: "fake-jwt-2", user: { id: "u-1", email: "ada@acme.test", role: "member" as const } };
  }
  async logout() { this.activeSession = false; }
}
```

#### 3. `state/auth-store.ts` (`AuthStore` interface + In-Memory/Zustand v5.1 implementation)
```ts
import { createStore } from "zustand/vanilla";
import type { AuthState, User } from "../domain/auth";

export interface AuthStore {
  getState(): AuthState;
  subscribe(listener: () => void): () => void;
  setAuthenticated(user: User): void;
  setUnauthenticated(): void;
}

export function createAuthStore(): AuthStore {
  const store = createStore<AuthState>(() => ({ status: "loading" }));
  return {
    getState: () => store.getState(),
    subscribe: (listener) => store.subscribe(listener),
    setAuthenticated: (user) => store.setState({ status: "authenticated", user }),
    setUnauthenticated: () => store.setState({ status: "unauthenticated" }),
  };
}
```

#### 4. `model/useAuthViewModel.ts` & `ui/LoginForm.tsx`
```tsx
// model/useAuthViewModel.ts
import { useEffect, useState, useSyncExternalStore } from "react";
import { useQueryClient } from "@tanstack/react-query";
import type { AuthApiClient, TokenStorage } from "../api/auth-client";
import type { AuthStore } from "../state/auth-store";
import type { Credentials } from "../domain/auth";

export function useAuthViewModel(deps: {
  api: AuthApiClient;
  tokens: TokenStorage;
  authStore: AuthStore;
}) {
  const { api, tokens, authStore } = deps;
  const queryClient = useQueryClient();
  const authState = useSyncExternalStore(authStore.subscribe, authStore.getState, authStore.getState);
  const [loginError, setLoginError] = useState<string | null>(null);
  const [isSubmitting, setIsSubmitting] = useState(false);

  useEffect(() => {
    const controller = new AbortController();
    api
      .refresh(controller.signal)
      .then(({ accessToken, user }) => {
        tokens.set(accessToken);
        authStore.setAuthenticated(user);
      })
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === "AbortError") return;
        tokens.set(null);
        authStore.setUnauthenticated();
      });
    return () => controller.abort();
  }, [api, tokens, authStore]);

  async function login(credentials: Credentials) {
    setIsSubmitting(true);
    setLoginError(null);
    try {
      const { accessToken, user } = await api.login(credentials);
      tokens.set(accessToken);
      authStore.setAuthenticated(user);
    } catch (err: unknown) {
      setLoginError(err instanceof Error ? err.message : "Login failed");
    } finally {
      setIsSubmitting(false);
    }
  }

  async function logout() {
    try {
      await api.logout();
    } finally {
      tokens.set(null);
      queryClient.clear(); // Prevent leaking previous user's cached queries
      authStore.setUnauthenticated();
    }
  }

  return { authState, loginError, isSubmitting, login, logout };
}
```

```tsx
// ui/LoginForm.tsx — Pure UI: Props in, Events out
import { useState } from "react";

type LoginFormProps = {
  isSubmitting: boolean;
  error: string | null;
  onSubmit: (email: string, password: string) => void;
};

export function LoginForm({ isSubmitting, error, onSubmit }: LoginFormProps) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onSubmit(email, password);
      }}
    >
      {error && <p role="alert">{error}</p>}
      <label>
        Email
        <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} required />
      </label>
      <label>
        Password
        <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} required />
      </label>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Signing in..." : "Sign in"}
      </button>
    </form>
  );
}
```

```text
Output:
- Initial mount: authState.status === "loading"; FakeAuthApiClient.refresh() throws -> status transitions to "unauthenticated".
- login({ email: "ada@acme.test", password: "secret" }) -> MemoryTokenStorage holds "fake-jwt-1", status === "authenticated".
- logout() -> MemoryTokenStorage cleared, queryClient.clear() drops cached private queries, status === "unauthenticated".
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Modeling auth as `user \| null` | Treats initial unknown session as logged out, redirecting to `/login` on every refresh | Use tri-state `loading \| unauthenticated \| authenticated` |
| Storing long-lived JWTs in `localStorage` | Any XSS payload can read `localStorage` and exfiltrate tokens | Keep short-lived access tokens in `MemoryTokenStorage` + refresh token in `HttpOnly` cookie |
| Forgetting `queryClient.clear()` on logout | Next user on a shared browser briefly sees cached private data | Always clear `TokenStorage` and `queryClient.clear()` in `logout()` `finally` |
| Trusting client-side role checks or decoded JWTs | Anyone can edit JS state or craft an unsigned JWT payload | Use roles only to hide UI conveniences; enforce `403` on the server |
| Calling `useAuth` / `fetch` directly inside `ui/` | Couples presentational forms to auth transport and router | Keep `ui/LoginForm` props-in/events-out; orchestrate in `model/` |
| Redirecting to unvalidated `?next=` URLs | Enables open-redirect phishing attacks after login | Allow only relative same-origin paths (`next.startsWith("/") && !next.startsWith("//")`) |

---

## 5. React Internals: Beneath the Abstraction

Subscribing `model/` to `AuthStore` via `useSyncExternalStore` guarantees **tear-free reads** across concurrent transitions in React 19. Meanwhile, `MemoryTokenStorage` lives outside React's Fiber tree so `FetchApiClient` can read the latest token without triggering re-renders on background token refreshes. In React 19, if you inject `AuthStore` via context, use `<AuthContext value={deps}>` and `use(AuthContext)` rather than legacy `<AuthContext.Provider>`.

---

## 6. Performance, Bundling & React Compiler

- **Minimal bundle**: `zustand/vanilla` is ~1 kB gzipped; `MemoryTokenStorage` is 5 lines.
- **No unnecessary re-renders**: Separating `TokenStorage` from `AuthStore` means silent access-token refreshes do not re-render components that only display `user.email`.
- **React Compiler 1.0**: Auto-memoizes `login` and `logout` handlers passed to `LoginForm`.

---

## 7. Accessibility (a11y) & Usability

- Always associate `<label>` elements with `<input type="email">` and `<input type="password">`, and set `autoComplete="email"` / `autoComplete="current-password"`.
- Render authentication failures in an inline `role="alert"` banner with generic wording ("Invalid email or password")—never reveal whether the email exists.
- Disable the submit button while `isSubmitting` is true to prevent duplicate submissions.

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<LoginForm isSubmitting={false} error="Invalid email or password" onSubmit={vi.fn()} />` and assert the alert text and form submission callback.
2. **View-model test**: Inject `FakeAuthApiClient`, `MemoryTokenStorage`, and `createAuthStore()` into `renderHook(() => useAuthViewModel(...))`; verify `loading` -> `unauthenticated`, `login`, and `logout` clearing both token and query cache.
3. **Store unit test**: Test `createAuthStore()` directly without React.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `<AuthContext.Provider>` + `useContext`; unbatched async `setState`. | Upgrade to React 18+ for automatic batching. |
| **React 18** | `useSyncExternalStore` introduced for tear-free external auth stores. | Move auth state to `AuthStore` interface + `useSyncExternalStore`. |
| **React 19.3** | `<Context value={...}>`, `use(AuthContext)`, and `useActionState` for login forms. | Prefer `<Context value={...}>` and `use()` for DI; keep `ui/` props-only. |

---

## 10. Security & Hardening

- **XSS & Token Storage**: Never persist access or refresh tokens in `localStorage` or `sessionStorage`. Use `MemoryTokenStorage` + `HttpOnly; Secure; SameSite=Lax` cookies.
- **CSRF Protection**: Cookies sent automatically need `SameSite=Lax/Strict`, server `Origin` validation, or a double-submit CSRF header.
- **Open Redirect Prevention**: Validate post-login redirect targets so attackers cannot craft `/login?next=https://evil.test`.
- **Log Redaction**: Never log `Authorization` headers, cookies, passwords, or JWTs to console or error-monitoring tools.

---

## 11. Real-World Case Study

An internal admin portal stored JWTs in `localStorage` and modeled auth as `user | null`. Users were bounced to `/login` on every hard reload, and an XSS vulnerability in a markdown previewer exposed long-lived admin tokens. Migrating to `MemoryTokenStorage` + `HttpOnly` refresh cookies, tri-state `AuthState`, and `queryClient.clear()` on logout eliminated persistent token theft and stopped reload redirects.

---

## 12. Interview Q&A

<details>
<summary>1. Why is storing an access token in JS memory + refresh token in an <code>HttpOnly</code> cookie preferred for SPAs?</summary>
JavaScript (including XSS payloads) cannot read <code>HttpOnly</code> cookies, and in-memory access tokens cannot be persistently exfiltrated from <code>localStorage</code>. On page load, a silent refresh restores the in-memory token.
</details>

<details>
<summary>2. Why model auth state as <code>loading | unauthenticated | authenticated</code> instead of <code>user | null</code>?</summary>
Before the initial session bootstrap completes, you don't know whether the user is logged in. Treating <code>loading</code> as <code>null</code>/logged-out triggers premature redirects to <code>/login</code>.
</details>

<details>
<summary>3. Why must <code>logout()</code> call <code>queryClient.clear()</code>?</summary>
TanStack Query caches private server responses in memory. Without clearing the cache, the next user on a shared machine could briefly see the previous user's data.
</details>

<details>
<summary>4. Can you trust claims decoded from a JWT on the frontend?</summary>
Only for UI display (like showing a name). Never use client-decoded JWTs for security decisions—only the server can verify the cryptographic signature.
</details>

<details>
<summary>5. What cross-origin settings are required when sending <code>HttpOnly</code> cookies?</summary>
Client requests need <code>credentials: "include"</code>, and the server must return <code>Access-Control-Allow-Credentials: true</code> with an exact <code>Access-Control-Allow-Origin</code> (never <code>*</code>).
</details>

<details>
<summary>6. Why separate <code>TokenStorage</code> from <code>AuthStore</code>?</summary>
<code>ApiClient</code> reads <code>TokenStorage</code> without importing React, and background token rotation doesn't force unrelated UI components to re-render.
</details>

<details>
<summary>7. How do you prevent open-redirect vulnerabilities on <code>?next=</code> login redirects?</summary>
Reject absolute URLs or protocol-relative URLs (<code>//evil.com</code>). Only redirect to validated relative paths starting with a single <code>/</code>.
</details>

<details>
<summary>8. How does <code>useSyncExternalStore</code> help with auth state?</summary>
It provides tear-free, concurrent-safe subscriptions to <code>AuthStore</code> in React 18/19 without coupling <code>state/</code> to React Context re-renders.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Safe post-login redirect validator</summary>

```ts
export function sanitizeNextPath(next: string | null, fallback = "/dashboard"): string {
  if (!next || !next.startsWith("/") || next.startsWith("//")) return fallback;
  return next;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Tri-state route guard predicate in <code>domain/</code></summary>

```ts
import type { AuthState } from "../domain/auth";

export function getRouteDecision(state: AuthState): "spinner" | "redirect-login" | "allow" {
  if (state.status === "loading") return "spinner";
  return state.status === "authenticated" ? "allow" : "redirect-login";
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Fake <code>TokenStorage</code> + <code>AuthStore</code> unit test</summary>

```ts
import { describe, expect, it } from "vitest";
import { MemoryTokenStorage } from "../api/auth-client";
import { createAuthStore } from "../state/auth-store";

describe("Auth state", () => {
  it("transitions from loading to authenticated and back", () => {
    const tokens = new MemoryTokenStorage();
    const store = createAuthStore();
    expect(store.getState().status).toBe("loading");
    tokens.set("jwt-1");
    store.setAuthenticated({ id: "1", email: "a@b.com", role: "member" });
    expect(store.getState().status).toBe("authenticated");
    tokens.set(null);
    store.setUnauthenticated();
    expect(tokens.get()).toBeNull();
    expect(store.getState().status).toBe("unauthenticated");
  });
});
```
</details>

<details>
<summary>Exercise 4 (Medium): React 19 Context DI for auth dependencies</summary>

```tsx
import { createContext, use } from "react";
import type { AuthApiClient, TokenStorage } from "../api/auth-client";
import type { AuthStore } from "../state/auth-store";

export type AuthDeps = { api: AuthApiClient; tokens: TokenStorage; authStore: AuthStore };
const AuthDepsContext = createContext<AuthDeps | null>(null);

export function AuthDepsProvider({ value, children }: { value: AuthDeps; children: React.ReactNode }) {
  return <AuthDepsContext value={value}>{children}</AuthDepsContext>;
}

export function useAuthDeps(): AuthDeps {
  const ctx = use(AuthDepsContext);
  if (!ctx) throw new Error("Missing AuthDepsProvider");
  return ctx;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Thin container wiring <code>useAuthViewModel</code> to <code>LoginForm</code></summary>

```tsx
import { useAuthViewModel } from "../model/useAuthViewModel";
import { useAuthDeps } from "../model/useAuthDeps";
import { LoginForm } from "../ui/LoginForm";

export function LoginContainer() {
  const deps = useAuthDeps();
  const vm = useAuthViewModel(deps);
  return (
    <LoginForm
      isSubmitting={vm.isSubmitting}
      error={vm.loginError}
      onSubmit={(email, password) => void vm.login({ email, password })}
    />
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Redacting sensitive keys before error logging</summary>

```ts
const SENSITIVE_KEYS = new Set(["password", "authorization", "token", "accessToken", "refreshToken"]);

export function redactForLog(input: Record<string, unknown>): Record<string, unknown> {
  return Object.fromEntries(
    Object.entries(input).map(([k, v]) => [k, SENSITIVE_KEYS.has(k) ? "[REDACTED]" : v]),
  );
}
```
</details>

---

**Navigation:** [← Previous: API Client](./02-api-client.md) | [Module Index](./README.md) | [Next: Refresh Token Flow →](./04-refresh-token-flow.md)
