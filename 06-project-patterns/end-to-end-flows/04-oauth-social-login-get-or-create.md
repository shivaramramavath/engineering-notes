# End-to-End Flow 04: OAuth Social Login (Get-or-Create)

1. Client generates PKCE `code_verifier`/`code_challenge` + `state`, redirects to IdP `/authorize`.
2. Callback verifies `state`, exchanges `(code, code_verifier)` server-side for verified OIDC ID token.
3. API checks `email_verified == true`, clears any unverified local password (pre-hijack defence), and resolves or creates `(provider, sub)` + `user` in **1 CTE statement**, then creates a rotated session.
