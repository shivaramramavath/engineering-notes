# OAuth Redirect and PKCE in a SPA

1. Generate `code_verifier` (32 random bytes, base64url) + `code_challenge = BASE64URL(SHA256(code_verifier))` + random `state`.
2. Store `code_verifier` and `state` in short-lived `sessionStorage` before redirecting to `/authorize`.
3. On `/callback?code=...&state=...`, verify `state` matches, send `(code, code_verifier)` to backend/BFF `POST /auth/oauth/callback` (preferred) or token endpoint, and clear `sessionStorage` immediately.
