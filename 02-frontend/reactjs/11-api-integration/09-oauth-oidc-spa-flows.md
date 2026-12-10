# OAuth 2.0 & OIDC Flows for React SPAs

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: PKCE (`SHA-256` + `getRandomValues`) uses native Web Crypto (`0 kB` dependencies); keep OAuth exchange, `PkceStorage`, and `TokenStorage` in `api/`/`state/`, leaving `ui/` strictly props-in/events-out.

---

## 1. Concept Overview

In OAuth 2.0, a React SPA is a **Public Client**—it cannot hold a `client_secret` because any value in client JS is inspectable. The legacy **Implicit Grant** (`#access_token=...` in the URL) is **deprecated** by OAuth 2.0 Security BCP due to token leakage in browser history and referrer headers.

The modern standard for SPAs is **Authorization Code Flow with PKCE (RFC 7636)**—or, for maximum security, a **Backend-for-Frontend (BFF)** that keeps all OAuth tokens on the server and issues `HttpOnly` session cookies to the SPA.

```mermaid
sequenceDiagram
  participant UI as ui/OAuthLoginButton & CallbackView
  participant Model as model/useOAuthCallbackViewModel
  participant Api as api/OAuthClient (Web Crypto PKCE)
  participant IdP as Identity Provider (Auth0 / Okta)
  UI->>Model: click Sign In
  Model->>Api: startLogin() -> stores verifier & state, redirects to /authorize?code_challenge=...
  IdP-->>UI: redirects to /auth/callback?code=...&state=...
  Model->>Api: exchangeCode(code, state) (verifies state + sends code_verifier)
  Api-->>Model: { accessToken, idToken } -> stored in MemoryTokenStorage
```

---

## 2. Key Mechanics & Architecture

- **PKCE (`S256`)**: Before redirecting to `/authorize`, generate a high-entropy `code_verifier` (`crypto.getRandomValues`) and send its Base64URL `SHA-256` hash (`code_challenge`). Even if an attacker intercepts the authorization `code`, they cannot exchange it without `code_verifier`.
- **`state` (CSRF protection)**: Generate a random `state` per login attempt, store it temporarily in `PkceStorage` (`sessionStorage` or memory), and verify an exact match on `/auth/callback` before exchanging the code.
- **`id_token` vs `access_token`**: `id_token` (OIDC) carries identity claims (`sub`, `name`, `email`) for the client UI; `access_token` authorizes API calls. Never use client-decoded JWT claims for access control.
- **StrictMode double-invoke protection**: Authorization `code`s are **single-use**. Guard the callback exchange with a ref (`exchangedRef.current`) so React 19 StrictMode does not submit the same `code` twice.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Redirect initiated by user click; callback code exchange runs in `model/` `useEffect`. |
| **Batching Semantics** | Token storage + `AuthStore.setAuthenticated` + navigation batch in React 19. |
| **StrictMode Behavior** | Double-mounted `/auth/callback` must guard `exchangeCode` with a ref or single-flight promise. |
| **React Compiler Impact** | Compiler 1.0 stabilizes `onSignIn` and `onRetry` callbacks passed to `ui/`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`PkceStorage` + `OAuthClient` + Fake) -> `model/` -> `ui/`

#### 1. `domain/pkce.ts` (Pure TS + Web Crypto RFC 7636 Helpers)
```ts
export function generateRandomString(length = 64): string {
  const charset = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~";
  const bytes = new Uint8Array(length);
  crypto.getRandomValues(bytes);
  return Array.from(bytes, (b) => charset[b % charset.length]).join("");
}

function toBase64Url(buffer: ArrayBuffer): string {
  const bytes = new Uint8Array(buffer);
  let binary = "";
  for (const byte of bytes) binary += String.fromCharCode(byte);
  return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}

export async function generateCodeChallenge(verifier: string): Promise<string> {
  const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(verifier));
  return toBase64Url(digest);
}

export type OidcUser = { sub: string; name: string; email: string };
```

#### 2. `api/oauth-client.ts` (`PkceStorage` + `OAuthClient` interfaces + Real & Fake)
```ts
import { generateCodeChallenge, generateRandomString, type OidcUser } from "../domain/pkce";
import type { TokenStorage } from "./auth-client";

export interface PkceStorage {
  save(verifier: string, state: string): void;
  consume(): { verifier: string | null; state: string | null };
}

export class SessionPkceStorage implements PkceStorage {
  save(verifier: string, state: string) {
    sessionStorage.setItem("pkce_verifier", verifier);
    sessionStorage.setItem("oauth_state", state);
  }
  consume() {
    const verifier = sessionStorage.getItem("pkce_verifier");
    const state = sessionStorage.getItem("oauth_state");
    sessionStorage.removeItem("pkce_verifier");
    sessionStorage.removeItem("oauth_state");
    return { verifier, state };
  }
}

export interface OAuthClient {
  buildAuthorizeUrl(): Promise<string>;
  exchangeCode(code: string, returnedState: string): Promise<{ accessToken: string; user: OidcUser }>;
}

export class HttpOAuthClient implements OAuthClient {
  private readonly cfg: { clientId: string; authUrl: string; tokenUrl: string; redirectUri: string };
  private readonly pkce: PkceStorage;
  private readonly tokens: TokenStorage;

  constructor(
    cfg: { clientId: string; authUrl: string; tokenUrl: string; redirectUri: string },
    pkce: PkceStorage,
    tokens: TokenStorage,
  ) {
    this.cfg = cfg;
    this.pkce = pkce;
    this.tokens = tokens;
  }

  async buildAuthorizeUrl(): Promise<string> {
    const verifier = generateRandomString(96);
    const state = generateRandomString(32);
    const challenge = await generateCodeChallenge(verifier);
    this.pkce.save(verifier, state);

    const params = new URLSearchParams({
      response_type: "code",
      client_id: this.cfg.clientId,
      redirect_uri: this.cfg.redirectUri,
      scope: "openid profile email",
      code_challenge: challenge,
      code_challenge_method: "S256",
      state,
    });
    return `${this.cfg.authUrl}?${params.toString()}`;
  }

  async exchangeCode(code: string, returnedState: string) {
    const { verifier, state: expectedState } = this.pkce.consume();
    if (!returnedState || returnedState !== expectedState) {
      throw new Error("Security validation failed: OAuth state mismatch.");
    }
    if (!verifier) throw new Error("Missing PKCE verifier.");

    const res = await fetch(this.cfg.tokenUrl, {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: new URLSearchParams({
        grant_type: "authorization_code",
        client_id: this.cfg.clientId,
        code,
        redirect_uri: this.cfg.redirectUri,
        code_verifier: verifier,
      }),
    });
    if (!res.ok) throw new Error(`Token exchange failed: HTTP ${res.status}`);
    const data = (await res.json()) as { access_token: string; user: OidcUser };
    this.tokens.set(data.access_token);
    return { accessToken: data.access_token, user: data.user };
  }
}

export class FakeOAuthClient implements OAuthClient {
  private readonly tokens: TokenStorage;
  constructor(tokens: TokenStorage) { this.tokens = tokens; }
  async buildAuthorizeUrl() { return "https://idp.fake.test/authorize?state=ok"; }
  async exchangeCode(code: string, state: string) {
    if (state !== "valid-state" || !code) throw new Error("Invalid OAuth callback");
    this.tokens.set("fake-access-token");
    return { accessToken: "fake-access-token", user: { sub: "1", name: "Ada", email: "ada@acme.test" } };
  }
}
```

#### 3. `model/useOAuthCallbackViewModel.ts` & `ui/OAuthCallbackView.tsx`
```tsx
// model/useOAuthCallbackViewModel.ts
import { useEffect, useRef, useState } from "react";
import type { OAuthClient } from "../api/oauth-client";

export function useOAuthCallbackViewModel(
  oauth: OAuthClient,
  params: { code: string | null; state: string | null; error: string | null },
  onSuccess: () => void,
) {
  const [errorMessage, setErrorMessage] = useState<string | null>(null);
  const startedRef = useRef(false);

  useEffect(() => {
    if (startedRef.current) return;
    startedRef.current = true;

    if (params.error) {
      setErrorMessage(`OAuth error: ${params.error}`);
      return;
    }
    if (!params.code || !params.state) {
      setErrorMessage("Missing authorization code or state.");
      return;
    }

    oauth
      .exchangeCode(params.code, params.state)
      .then(() => onSuccess())
      .catch((err: unknown) => {
        setErrorMessage(err instanceof Error ? err.message : "Authentication failed");
      });
  }, [oauth, params.code, params.state, params.error, onSuccess]);

  return { errorMessage, isProcessing: errorMessage === null };
}
```

```tsx
// ui/OAuthCallbackView.tsx — Pure UI: Props in, Events out
type OAuthCallbackViewProps = {
  isProcessing: boolean;
  errorMessage: string | null;
  onReturnToLogin: () => void;
};

export function OAuthCallbackView({ isProcessing, errorMessage, onReturnToLogin }: OAuthCallbackViewProps) {
  if (errorMessage) {
    return (
      <div role="alert">
        <h2>Authentication Failed</h2>
        <p>{errorMessage}</p>
        <button type="button" onClick={onReturnToLogin}>Return to Sign In</button>
      </div>
    );
  }
  return <p aria-busy={isProcessing}>Completing secure sign-in...</p>;
}
```

```text
Output:
- Valid callback (?code=abc&state=valid-state) -> FakeOAuthClient exchanges once -> MemoryTokenStorage holds "fake-access-token" -> onSuccess() navigates.
- State mismatch -> PkceStorage cleared, OAuthCallbackView renders role="alert" with "Return to Sign In".
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using OAuth Implicit Flow (`response_type=token`) | Access token leaks in URL fragment, browser history, and referrers | Use Authorization Code + PKCE (`S256`) or a BFF |
| Embedding `client_secret` in `VITE_*` env vars | SPAs are public clients; bundled secrets are visible to anyone | Never ship `client_secret` to the browser; use PKCE |
| Skipping `state` verification on `/auth/callback` | Allows CSRF login-injection attacks | Always validate `state` against `PkceStorage` and consume it once |
| Exchanging `code` without a StrictMode ref guard | React 19 StrictMode double-mounts `useEffect`, failing the second exchange | Guard with `startedRef.current` or single-flight promise |
| Storing OAuth `access_token` / `refresh_token` in `localStorage` | Persistent XSS exfiltration target | Hold access token in `MemoryTokenStorage` (or use a BFF with `HttpOnly` cookies) |
| Calling `useSearchParams` / `useNavigate` inside `ui/` | Couples presentational view to router library | Read URL params in `model/` container and pass plain props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Because `useEffect` in React 19 StrictMode runs setup -> cleanup -> setup in development, an unguarded `exchangeCode(code)` call would fire two `POST /oauth/token` requests with the same single-use authorization code, causing the second request to fail with `invalid_grant`. Using `startedRef.current = true` ensures the exchange runs exactly once per mount.

---

## 6. Performance, Bundling & React Compiler

- **Zero crypto dependencies**: `crypto.getRandomValues` and `crypto.subtle.digest("SHA-256", ...)` are built into all modern browsers.
- **Lazy callback route**: Code-split `/auth/callback` with `React.lazy` so unauthenticated landing pages don't parse callback logic upfront.
- **React Compiler 1.0**: Auto-memoizes `onSuccess` and `onReturnToLogin` callbacks passed to `ui/OAuthCallbackView`.

---

## 7. Accessibility (a11y) & Usability

- Use `aria-busy="true"` while exchanging the authorization code and `role="alert"` if the callback fails.
- Provide a clear keyboard-focusable **Return to Sign In** button on failure.

---

## 8. Testing & Verification Patterns

1. **Domain PKCE unit test**: Verify `generateRandomString(96)` length/charset and `generateCodeChallenge` produces a valid Base64URL string (no `+`, `/`, or `=`).
2. **Callback view-model test**: Inject `FakeOAuthClient` into `renderHook(() => useOAuthCallbackViewModel(...))` and test valid state, mismatched state, and IdP `error=access_denied`.
3. **UI props-only test**: Render `<OAuthCallbackView isProcessing={false} errorMessage="State mismatch" onReturnToLogin={vi.fn()} />`—zero router or `sessionStorage` mocks.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Implicit flow still seen in legacy SPAs; `useEffect` ran once in dev. | Migrate to Auth Code + PKCE. |
| **React 18** | StrictMode double-mount broke unguarded `/callback` `useEffect`s. | Add `startedRef` or single-flight lock on `exchangeCode`. |
| **React 19.3** | Compiler 1.0 + Web Crypto PKCE + BFF `HttpOnly` cookie pattern standard. | Isolate OAuth in `api/` behind `OAuthClient` and keep `ui/` props-only. |

---

## 10. Security & Hardening

- **BFF (Backend-for-Frontend) for high-security apps**: If your threat model cannot tolerate even in-memory tokens in the browser, terminate OAuth on a BFF server that stores tokens server-side and issues a `SameSite=Lax; HttpOnly; Secure` cookie to the React SPA.
- **Strict `redirect_uri` allow-list**: Register exact callback URLs on the IdP—never wildcards.
- **Clean temporary PKCE state immediately**: `PkceStorage.consume()` must delete `pkce_verifier` and `oauth_state` right after reading them.

---

## 11. Real-World Case Study

An enterprise SaaS SPA migrated from Implicit Grant to PKCE, but StrictMode in React 18/19 caused `/auth/callback` to fail randomly in development because the authorization code was exchanged twice, and `localStorage` still held the access token. Isolating `HttpOAuthClient` behind `OAuthClient`, adding `startedRef` in `model/useOAuthCallbackViewModel`, and switching to `MemoryTokenStorage` fixed dev/prod parity and passed security audit.

---

## 12. Interview Q&A

<details>
<summary>1. Why is the OAuth 2.0 Implicit Grant deprecated for React SPAs?</summary>
Returning <code>access_token</code> in the URL hash fragment exposes it to browser history, referrer headers, and XSS without sender-constraining. Authorization Code + PKCE (or BFF) replaces it.
</details>

<details>
<summary>2. How does PKCE protect a Public Client that has no <code>client_secret</code>?</summary>
The SPA generates a secret <code>code_verifier</code> per login and sends its SHA-256 hash (<code>code_challenge</code>) to <code>/authorize</code>. Exchanging the returned <code>code</code> at <code>/oauth/token</code> requires the original <code>code_verifier</code>, blocking intercepted codes.
</details>

<details>
<summary>3. What is the purpose of the <code>state</code> parameter?</summary>
<code>state</code> prevents Cross-Site Request Forgery (CSRF) on the callback URL by ensuring the browser that receives the authorization code is the exact session that initiated login.
</details>

<details>
<summary>4. Why does React 19 StrictMode break naive OAuth callback <code>useEffect</code>s?</summary>
StrictMode runs effects twice in dev, sending the single-use authorization <code>code</code> to <code>/oauth/token</code> twice—causing an <code>invalid_grant</code> error. Guard with a ref or single-flight promise.
</details>

<details>
<summary>5. What is the difference between <code>id_token</code> and <code>access_token</code>?</summary>
<code>id_token</code> (OIDC) is for the client to identify the user (<code>sub</code>, <code>name</code>, <code>email</code>); <code>access_token</code> is sent to Resource APIs as a bearer credential.
</details>

<details>
<summary>6. When should you choose a BFF (Backend-for-Frontend) over in-browser PKCE?</summary>
For banking, healthcare, or zero-trust apps where keeping all OAuth tokens completely out of browser JavaScript memory behind <code>HttpOnly; Secure; SameSite</code> cookies is required.
</details>

<details>
<summary>7. Why should <code>PkceStorage.consume()</code> delete <code>pkce_verifier</code> and <code>oauth_state</code> immediately?</summary>
Temporary PKCE secrets are single-use per login attempt; leaving them in <code>sessionStorage</code> increases replay surface.
</details>

<details>
<summary>8. Can you decode an <code>id_token</code> in React to check admin permissions?</summary>
Only for UI display convenience. Backend APIs must always verify signatures and enforce authorization on every request.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Base64URL encoder for PKCE digests</summary>

```ts
export function base64UrlEncode(buffer: ArrayBuffer): string {
  const bytes = new Uint8Array(buffer);
  let binary = "";
  for (const b of bytes) binary += String.fromCharCode(b);
  return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Validate OAuth callback query parameters</summary>

```ts
export function validateCallbackParams(code: string | null, state: string | null, expectedState: string | null) {
  if (!state || state !== expectedState) return { ok: false as const, reason: "State mismatch" };
  if (!code) return { ok: false as const, reason: "Missing code" };
  return { ok: true as const, code };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Fake <code>PkceStorage</code> for Vitest</summary>

```ts
import type { PkceStorage } from "../api/oauth-client";

export class MemoryPkceStorage implements PkceStorage {
  private verifier: string | null = null;
  private state: string | null = null;
  save(verifier: string, state: string) { this.verifier = verifier; this.state = state; }
  consume() {
    const res = { verifier: this.verifier, state: this.state };
    this.verifier = null;
    this.state = null;
    return res;
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify Web Crypto PKCE challenge generation</summary>

```ts
import { describe, expect, it } from "vitest";
import { generateCodeChallenge, generateRandomString } from "../domain/pkce";

describe("PKCE Web Crypto", () => {
  it("generates URL-safe verifier and SHA-256 challenge", async () => {
    const verifier = generateRandomString(64);
    const challenge = await generateCodeChallenge(verifier);
    expect(verifier).toHaveLength(64);
    expect(challenge).not.toMatch(/[+/=]/);
  });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Test <code>useOAuthCallbackViewModel</code> state mismatch handling</summary>

```tsx
import { renderHook, waitFor } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { FakeOAuthClient } from "../api/oauth-client";
import { MemoryTokenStorage } from "../api/auth-client";
import { useOAuthCallbackViewModel } from "../model/useOAuthCallbackViewModel";

describe("useOAuthCallbackViewModel", () => {
  it("surfaces error on invalid state and does not call onSuccess", async () => {
    const onSuccess = vi.fn();
    const oauth = new FakeOAuthClient(new MemoryTokenStorage());
    const { result } = renderHook(() =>
      useOAuthCallbackViewModel(oauth, { code: "c1", state: "bad", error: null }, onSuccess),
    );
    await waitFor(() => expect(result.current.errorMessage).toBe("Invalid OAuth callback"));
    expect(onSuccess).not.toHaveBeenCalled();
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Thin container connecting URL params to <code>OAuthCallbackView</code></summary>

```tsx
import { useNavigate, useSearchParams } from "react-router";
import type { OAuthClient } from "../api/oauth-client";
import { useOAuthCallbackViewModel } from "../model/useOAuthCallbackViewModel";
import { OAuthCallbackView } from "../ui/OAuthCallbackView";

export function OAuthCallbackContainer({ oauth }: { oauth: OAuthClient }) {
  const [searchParams] = useSearchParams();
  const navigate = useNavigate();
  const vm = useOAuthCallbackViewModel(
    oauth,
    { code: searchParams.get("code"), state: searchParams.get("state"), error: searchParams.get("error") },
    () => navigate("/dashboard", { replace: true }),
  );
  return (
    <OAuthCallbackView
      isProcessing={vm.isProcessing}
      errorMessage={vm.errorMessage}
      onReturnToLogin={() => navigate("/login")}
    />
  );
}
```
</details>

---

**Navigation:** [← Previous: SSE and Streaming](./08-sse-and-streaming.md) | [Module Index](./README.md) | Next: —
