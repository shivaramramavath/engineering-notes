# Enterprise SSO & SAML / OIDC Overview

> **Intent:** Integrate enterprise Identity Providers (Okta, Entra ID, Google Workspace) safely via OIDC or SAML 2.0 while preventing XML signature-wrapping and domain-spoofing attacks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate → Advanced |
| **Area** | Both |
| **Prerequisites** | [OIDC](../06-oauth/02-oidc.md), [Account-Linking Defences](../06-oauth/08-account-linking-takeover-defences.md) |
| **Datastores** | SQL |
| **Estimated Time** | 20 min |

---

## 1. Key Enterprise SSO Patterns
- **Prefer OIDC** for new integrations; support **SAML 2.0** when enterprise IdPs require it.
- **Tenant-Scoped IdP Discovery:** Map verified email domains (`@acme.com`) or an explicit org slug (`acme`) to `tenant.idp_config_id`—never trust an unverified domain claim!
- **SAML Security Pitfalls:** Validate the IdP X.509 certificate pinned per tenant, enforce `InResponseTo` (reject unsolicited IdP-initiated assertions unless explicitly enabled), check `Audience` and `NotBefore`/`NotOnOrAfter` clock skew, and use a hardened XML parser immune to XXE and Signature Wrapping (XSW).

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Impersonation & Support Access](./02-impersonation-and-support-access.md) | [10 Advanced Flows](./README.md) | [Multi-Tenant Auth & Org Switching](./04-multi-tenant-auth-and-org-switching.md) |
