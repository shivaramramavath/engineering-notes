# Module 02: Identity and Access Management (`02-identity-and-access/`)

> **Scope:** Authentication factors & MFA (NIST SP 800-63B Rev. 4), federated identity & SSO (SAML 2.0, OAuth 2.0/2.1, OIDC), session management & JWT security, authorisation models (DAC, MAC, RBAC, ABAC), Kerberos architecture, and Zero Trust Architecture (NIST SP 800-207). Defensive and educational framing only.

## Contents

| # | Topic | File | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | Authentication Factors and MFA | [`00-authentication-factors-and-mfa.md`](./00-authentication-factors-and-mfa.md) | Editorial judgement: Core | Complete |
| 01 | SSO, SAML, OAuth, and OIDC | [`01-sso-saml-oauth-oidc.md`](./01-sso-saml-oauth-oidc.md) | Editorial judgement: Core | Complete |
| 02 | Sessions and JWT | [`02-sessions-and-jwt.md`](./02-sessions-and-jwt.md) | Editorial judgement: Core | Complete |
| 03 | Authorisation Models (DAC, MAC, RBAC, ABAC) | [`03-authorisation-models.md`](./03-authorisation-models.md) | Editorial judgement: Core | Complete |
| 04 | Kerberos Overview | [`04-kerberos-overview.md`](./04-kerberos-overview.md) | Editorial judgement: Common | Complete |
| 05 | Zero Trust | [`05-zero-trust.md`](./05-zero-trust.md) | Editorial judgement: Core | Complete |

## Learning Outcomes

By completing this module, you will be able to:
- Apply **NIST SP 800-63B Rev. 4 (July 2025)** password and authenticator rules, and compare SMS/TOTP/push vs. phishing-resistant FIDO2/WebAuthn passkeys.
- Trace end-to-end **SAML 2.0**, **OAuth 2.0/2.1 (Authorization Code + PKCE)**, and **OpenID Connect (OIDC)** flows and explain why OAuth alone is authorisation, not authentication.
- Design secure **server-side sessions** and **JWT + refresh token rotation** architectures, avoiding common pitfalls (`alg=none`, `localStorage` XSS exposure, missing revocation).
- Select and combine **DAC, MAC, RBAC, and ABAC** authorisation models for enterprise and cloud workloads.
- Explain **Kerberos** ticket exchanges (AS, TGS, TGT, service tickets) and why clock synchronisation matters.
- Articulate **Zero Trust Architecture (NIST SP 800-207)** principles: explicit verification, least-privilege access, micro-segmentation, and continuous evaluation.

## Prerequisites

- [`00-foundations`](../00-foundations/README.md) — CIA triad, risk, security principles.
- [`01-cryptography`](../01-cryptography/README.md) — Hashing, HMAC, digital signatures, PKI, TLS.

## Cross-Link

- For hands-on implementation patterns (passwords, atomic token rotation, sessions & CSRF, MFA/passkeys, OAuth 2.1, RBAC), see [Auth Patterns](../../../06-project-patterns/auth/README.md).

## Next Module

- [`03-web-security`](../03-web-security/README.md) — OWASP Top 10:2025, SQLi, XSS, CSRF, SSRF, Broken Access Control, CORS/CSP, and API security.
