# Module 03: Web Security (`03-web-security/`)

> **Scope:** Defensive and educational web application security grounded in **OWASP Top 10:2025** and modern HTTP semantics (RFC 9110). Covers injection, cross-site vulnerabilities, access control, SSRF, misconfiguration, deserialisation, file uploads, clickjacking, browser security headers, and API security.

---

## Contents

| # | Topic | Interview Importance | Status |
| :-: | :--- | :--- | :---: |
| 00 | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md) | Editorial judgement: Core | Complete |
| 01 | [SQL Injection (SQLi)](./01-sql-injection.md) | Editorial judgement: Core | Complete |
| 02 | [Cross-Site Scripting (XSS)](./02-xss.md) | Editorial judgement: Core | Complete |
| 03 | [Cross-Site Request Forgery (CSRF)](./03-csrf.md) | Editorial judgement: Core | Complete |
| 04 | [Server-Side Request Forgery (SSRF)](./04-ssrf.md) | Editorial judgement: Common | Complete |
| 05 | [Broken Access Control & IDOR](./05-broken-access-control-and-idor.md) | Editorial judgement: Core | Complete |
| 06 | [Security Misconfiguration](./06-security-misconfiguration.md) | Editorial judgement: Common | Complete |
| 07 | [Insecure Deserialisation](./07-insecure-deserialisation.md) | Editorial judgement: Common | Complete |
| 08 | [File Upload Risks](./08-file-upload-risks.md) | Editorial judgement: Common | Complete |
| 09 | [Clickjacking](./09-clickjacking.md) | Editorial judgement: Common | Complete |
| 10 | [CORS, CSP & Security Headers](./10-cors-csp-and-security-headers.md) | Editorial judgement: Core | Complete |
| 11 | [API Security](./11-api-security.md) | Editorial judgement: Core | Complete |

---

## Learning Outcomes
By completing this module, you will be able to:
- Map web vulnerabilities to the **OWASP Top 10:2025** categories (`A01:2025` through `A10:2025`), including the consolidation of SSRF into `A01:2025`.
- Explain why parameterised queries (prepared statements) + least privilege—and not string escaping alone—eliminate SQL injection.
- Distinguish Stored, Reflected, and DOM-based XSS and select context-aware output encoding alongside a strict Content Security Policy (CSP).
- Design layered CSRF, SSRF, IDOR, file-upload, deserialisation, and clickjacking defences using server-side enforcement.
- Configure CORS, CSP, HSTS, `X-Content-Type-Options`, and `Referrer-Policy` headers without introducing bypasses.
- Apply OWASP API Security Top 10 controls (BOLA, BOPLA, rate limiting, and schema validation) to REST and GraphQL services.

---

## Prerequisites
- [Security Foundations](../00-foundations/README.md) (CIA triad, threat modelling, least privilege)
- [Identity & Access](../02-identity-and-access/README.md) (sessions, cookies, JWT, OAuth/OIDC, RBAC/ABAC)
- Basic HTTP request/response semantics (methods, headers, status codes)

---

**Next Module:** [04 — Network Security](../04-network-security/README.md)
