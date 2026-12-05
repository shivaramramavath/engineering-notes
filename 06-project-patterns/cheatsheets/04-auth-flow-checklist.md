# Auth Flow Checklist

- [ ] Passwords hashed with **Argon2id** (OWASP min 19 MiB, t=2, p=1; tuned to 100–500 ms).
- [ ] Constant-time dummy hash verification & async emails to prevent timing enumeration.
- [ ] Tokens/API keys stored as `SHA-256` digests, never raw secrets.
- [ ] Refresh rotation via atomic CAS; session cookies `HttpOnly; Secure; SameSite`.
- [ ] OAuth 2.1 uses **PKCE** + `state` + `email_verified` checks before account linking.
