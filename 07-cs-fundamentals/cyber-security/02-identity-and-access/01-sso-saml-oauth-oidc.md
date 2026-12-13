# SSO, SAML, OAuth, and OIDC

> **Summary:** Single Sign-On (SSO) centralises authentication at a trusted Identity Provider using SAML 2.0 for enterprise XML assertions or OAuth 2.0/2.1 + OpenID Connect (OIDC) for modern JSON/JWT authorisation and authentication.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Authentication Factors and MFA](./00-authentication-factors-and-mfa.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Single Sign-On (SSO):** An architecture where a user authenticates once with a central **Identity Provider (IdP)** and gains access to multiple independent applications (**Service Providers / Relying Parties**) without re-entering credentials.
- **SAML 2.0 (Security Assertion Markup Language):** An XML-based enterprise federation standard for exchanging signed authentication and attribute **assertions** between an IdP and a Service Provider (SP).
- **OAuth 2.0 / OAuth 2.1:** An **authorisation** framework (not authentication!) that lets a user grant a third-party client scoped access to protected APIs via an **Access Token** without sharing their password.
- **OpenID Connect (OIDC):** A thin **authentication** identity layer built on top of OAuth 2.0/2.1 that adds a signed **ID Token** (JWT) and `/userinfo` endpoint so the client knows *who* authenticated.

## 2. Why It Exists
Without SSO and OAuth:
- Users create dozens of passwords across SaaS apps (password reuse + slow offboarding when an employee leaves).
- Third-party integrations used to ask for your raw username and password ("password anti-pattern"), granting full account control instead of limited scopes.

Federated identity centralises MFA, conditional access, and instant offboarding at the IdP while keeping passwords away from individual apps.

## 3. Intuition & Analogy
- **SAML / OIDC (Authentication):** Like a **government passport**. You prove your identity once at the passport office (IdP); airlines and hotels (SPs) trust the signed passport without calling the passport office for your password.
- **OAuth 2.0 (Authorisation):** Like a **hotel valet key**. You hand the valet a limited key that starts the car and unlocks the driver's door (**scoped access token**), but cannot open the glovebox or trunk. It proves *what the valet is allowed to do*, not *who you are*.

## 4. How It Works

### OIDC / OAuth 2.1 Authorization Code Flow with PKCE
```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant C as Client App (RP)
    participant AS as Auth Server / IdP
    participant RS as Resource Server (API)

    C->>C: 1. Generate code_verifier & code_challenge = SHA256(verifier)
    U->>AS: 2. Redirect /authorize?response_type=code&code_challenge=...&state=...
    AS->>U: 3. User authenticates (+ MFA) & consents
    AS->>U: 4. Redirect back to callback?code=AUTH_CODE&state=...
    U->>C: 5. Deliver code + state (C verifies state matches)
    C->>AS: 6. Back-channel POST /token (code + code_verifier + client_secret)
    AS->>C: 7. Return Access Token (+ Refresh Token + OIDC ID Token)
    C->>RS: 8. Call API with Authorization: Bearer <Access Token>
```

### Key Security Mechanisms in This Flow
- **PKCE (Proof Key for Code Exchange, RFC 7636):** Prevents authorisation-code interception attacks on SPAs and mobile apps (mandatory in OAuth 2.1).
- **`state` parameter:** Prevents CSRF on the OAuth callback URL.
- **`nonce` parameter (OIDC):** Binds the ID Token to the client session to prevent token replay.
- **Back-channel `/token` exchange:** Keeps Access/ID/Refresh tokens out of browser URL history.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **IdP (Identity Provider)** | Central system that authenticates users and issues assertions/tokens (e.g., Okta, Entra ID, Keycloak). |
| **SP / RP (Service Provider / Relying Party)** | Application that trusts the IdP to authenticate users. |
| **SAML Assertion** | Signed (and optionally encrypted) XML document asserting identity and attributes/groups. |
| **OAuth 2.1** | Consolidated OAuth specification mandating PKCE, exact redirect URI matching, and removing Implicit & ROPC flows. |
| **Access Token** | Credential (JWT or opaque) sent to a Resource Server to authorise API calls according to `scope`. |
| **ID Token (OIDC)** | Signed JWT proving the user's identity (`sub`, `iss`, `aud`, `exp`, `nonce`) meant for the *Client*, not APIs. |
| **PKCE** | Proof Key for Code Exchange (`code_verifier` / `code_challenge`) binding the `/authorize` request to `/token`. |
| **JWKS** | JSON Web Key Set—public keys published by the IdP so clients/APIs can verify token signatures. |

## 6. Worked Example / Numerical
**Why OAuth 2.1 Removed the Implicit Flow (Token Exposure Analysis):**
- In legacy **OAuth 2.0 Implicit Flow** (`response_type=token`), the Access Token was returned directly in the URL fragment (`#access_token=...`), exposing it to browser history, `Referer` leaks, malicious browser extensions, and XSS scripts—with zero sender confirmation.
- In **Authorization Code + PKCE**:
  - Even if an attacker intercepts `AUTH_CODE` in transit on a mobile device, they cannot exchange it at `/token` without the secret `code_verifier` (a 43–128 char high-entropy random string kept in memory by the legitimate client).
  - With a 32-byte (256-bit) `code_verifier`, guessing it requires $2^{256}$ attempts—computationally infeasible.

## 7. Advantages, Disadvantages & Trade-Offs
- **SSO Pros:** Consistent MFA enforcement, instant enterprise-wide offboarding, fewer password-reuse incidents.
- **SSO Cons:** **Single point of failure / high-value target**—if the IdP is down, users can't log in anywhere; if an IdP admin account is compromised, all connected apps are at risk.
- **SAML vs. OIDC:** SAML is deeply entrenched in B2B enterprise SaaS; OIDC is lighter, JSON-native, and works seamlessly across web, mobile SPAs, and APIs.

## 8. Comparison Table
| Dimension | SAML 2.0 | OAuth 2.0 / 2.1 | OpenID Connect (OIDC) |
| :--- | :--- | :--- | :--- |
| **Primary Purpose** | Enterprise Authentication (SSO) | API **Authorisation** (delegated access) | Modern **Authentication** (built on OAuth) |
| **Data Format** | XML (Assertions) | JSON / HTTP (tokens can be JWT or opaque) | JSON + **JWT** (ID Token) |
| **Typical Use Case** | Workforce SSO to B2B SaaS | "Allow App X to read my calendar" | "Sign in with Google / Corporate IdP" |
| **Mobile / SPA Fit** | Awkward (browser-centric XML POST) | Native (Auth Code + PKCE) | Native (Auth Code + PKCE) |
| **Key Security Risk** | XML Signature Wrapping (XSW) | Open redirects, missing PKCE/state | Using ID Token as Access Token, `aud` bypass |

## 9. Real-World Usage
- **Workforce SSO:** Okta, Microsoft Entra ID, or Google Workspace authenticating employees into GitHub, Jira, and AWS via SAML 2.0 or OIDC.
- **Consumer & Microservice Auth:** OIDC + OAuth 2.1 for web/mobile login and scoped API access.
- **Cross-Link:** For concrete implementation patterns (PKCE, `state`, account linking pitfalls), see [Auth Patterns — OAuth 2.1 & OIDC](../../../06-project-patterns/auth/README.md).

## 10. Common Misconceptions
- **"OAuth 2.0 is an authentication protocol."** False. OAuth 2.0 is an **authorisation** protocol. Using an OAuth Access Token alone as proof of login without OIDC (or checking `aud`/token ownership) leads to confused-deputy vulnerabilities.
- **"PKCE is only for public clients (SPAs/mobile)."** False. OAuth 2.1 recommends/mandates PKCE for **all** Authorization Code clients, including confidential backend web apps, as defence in depth.
- **"Never validate `aud` (Audience) on an ID Token."** False. If App A accepts an ID Token issued for App B from the same IdP, an attacker can replay tokens across apps.

## 11. Quick Revision
- **SSO:** Authenticate once at IdP, access multiple SPs/RPs; centralises MFA & offboarding.
- **SAML 2.0:** XML-based enterprise SSO (`IdP` $\leftrightarrow$ `SP`), watch out for XML Signature Wrapping.
- **OAuth 2.0/2.1:** Delegated **authorisation** (Access Token + Scopes); OAuth 2.1 mandates **PKCE** and drops Implicit/ROPC flows.
- **OIDC:** **Authentication** layer on top of OAuth; returns a signed **ID Token (JWT)** for the client.
- **Critical Parameters:** `state` (CSRF protection), `nonce` (ID token replay protection), `code_challenge`/`code_verifier` (PKCE code-interception protection).
- **1-Minute Spoken Interview Answer:** "SSO lets users authenticate once at a central Identity Provider to access multiple applications, centralising MFA and instant offboarding. SAML 2.0 is the classic XML-based standard for enterprise workforce SSO, exchanging signed assertions between an IdP and Service Provider. OAuth 2.0 and 2.1 handle delegated authorisation—issuing scoped Access Tokens so an app can call APIs without knowing the user's password—while OpenID Connect builds an authentication layer on top of OAuth by adding a signed JWT ID Token. Modern implementations use the Authorization Code flow with PKCE, `state` for CSRF protection, and strict validation of `iss`, `aud`, `exp`, and `nonce`."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between OAuth 2.0 and OpenID Connect (OIDC)?</summary>

- **Concise Answer (2–5 sentences):** OAuth 2.0 is an **authorisation** framework that grants a client scoped Access Tokens to call APIs on a user's behalf. OpenID Connect (OIDC) is an **authentication** layer built on top of OAuth 2.0 that adds a standardised, signed JWT **ID Token** and `/userinfo` endpoint so the client reliably knows who the user is.
- **Go Deeper:** In pure OAuth 2.0, the Access Token's format is opaque to the client (meant only for the Resource Server); OIDC defines the ID Token specifically for the Client.
- **Likely Follow-Up:** Can you use an OIDC ID Token as a `Bearer` token to call backend APIs? *Answer:* No—ID Tokens are audience-bound to the client app (`aud = client_id`), whereas APIs must validate Access Tokens scoped and audience-bound to the API.
- **Common Trap:** Saying "OAuth 2.0 is for login."
</details>

<details>
<summary>2. [Basic] Compare SAML 2.0 and OIDC.</summary>

- **Concise Answer (2–5 sentences):** Both provide federated authentication (SSO), but SAML 2.0 uses XML assertions and browser form-POST redirects primarily for enterprise B2B web apps, while OIDC uses lightweight JSON/JWT tokens over RESTful OAuth 2.0/2.1 flows suited for web, mobile, and API ecosystems.
- **Go Deeper:** SAML supports IdP-initiated and SP-initiated flows; OIDC is strictly SP-initiated (or uses a third-party login initiation endpoint) and handles mobile/SPA clients cleanly via PKCE.
- **Likely Follow-Up:** Which is better for a modern mobile app? *Answer:* OIDC with Authorization Code + PKCE.
- **Common Trap:** Thinking SAML is obsolete—it remains pervasive in enterprise SaaS.
</details>

<details>
<summary>3. [Basic] What is the purpose of the `state` parameter in OAuth 2.0/OIDC?</summary>

- **Concise Answer (2–5 sentences):** The `state` parameter is an unguessable, per-session random value generated by the client before redirecting to the IdP and verified when the IdP redirects back. It prevents **Cross-Site Request Forgery (CSRF)** on the OAuth callback URL, stopping an attacker from tricking a victim into linking or logging into the attacker's account.
- **Go Deeper:** Without `state`, an attacker could start an OAuth flow on their own account, capture their callback URL, and force a victim's browser to visit it (Login CSRF).
- **Likely Follow-Up:** What does `nonce` protect against in OIDC? *Answer:* ID Token replay attacks.
- **Common Trap:** Using a static or predictable `state` value, or forgetting to verify it against the user's current browser session.
</details>

<details>
<summary>4. [Intermediate] Explain how PKCE works and why OAuth 2.1 requires it.</summary>

- **Concise Answer (2–5 sentences):** Before redirecting to `/authorize`, the client generates a random `code_verifier` and sends its SHA-256 hash (`code_challenge`). When exchanging the returned `code` at `/token`, the client must supply the original `code_verifier`. Even if an attacker intercepts the `code`, they cannot exchange it for tokens without `code_verifier`.
- **Go Deeper:** PKCE replaces the insecure Implicit flow for SPAs and protects mobile apps against custom-URL-scheme hijacking.
- **Likely Follow-Up:** What `code_challenge_method` should be used? *Answer:* `S256` (SHA-256); `plain` should be avoided.
- **Common Trap:** Thinking PKCE replaces `client_secret` for confidential server-side apps (confidential clients should use *both* `client_secret` and PKCE).
</details>

<details>
<summary>5. [Intermediate] What are the four critical claims a Relying Party must validate in an OIDC ID Token?</summary>

- **Concise Answer (2–5 sentences):** The client must verify: (1) the cryptographic **signature** against the IdP's JWKS, (2) **`iss` (Issuer)** matches the expected IdP, (3) **`aud` (Audience)** matches this client's `client_id`, and (4) **`exp` (Expiration)** is in the future (plus **`nonce`** matches the session).
- **Go Deeper:** Skipping `aud` validation allows a "token confusion" attack where an attacker takes a valid token issued for a different app on the same IdP and replays it to yours.
- **Likely Follow-Up:** How should the client handle key rotation at the IdP? *Answer:* Fetch and cache the IdP's public keys from its `jwks_uri`, refreshing on an unknown `kid` (with rate-limiting).
- **Common Trap:** Only checking the signature and expiry while ignoring `iss` and `aud`.
</details>

<details>
<summary>6. [Intermediate] What is the main operational risk of SSO, and how do enterprises mitigate it?</summary>

- **Concise Answer (2–5 sentences):** SSO concentrates risk at the Identity Provider: an IdP outage blocks logins across all apps (Availability), and compromising a high-privilege IdP account or signing key compromises every connected SP (Blast Radius). Enterprises mitigate this with multi-region IdP redundancy, break-glass local admin accounts (hardware-MFA protected), and AAL3 phishing-resistant MFA on the IdP.
- **Go Deeper:** Keep 1–2 tightly audited "break-glass" accounts outside SSO in a physical safe/vault for emergency recovery if the IdP fails.
- **Likely Follow-Up:** What is SCIM, and how does it pair with SSO? *Answer:* System for Cross-domain Identity Management (SCIM) automates user provisioning and *deprovisioning* (offboarding) in connected SaaS apps, whereas SAML/OIDC only handles login.
- **Common Trap:** Assuming SAML/OIDC automatically deletes a user's account in a SaaS app when they leave the company (without SCIM, existing sessions/API keys in the app may persist).
</details>

<details>
<summary>7. [Advanced] What is an XML Signature Wrapping (XSW) attack in SAML 2.0, and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** In XSW, an attacker exploits parsers that validate an XML signature on one part of a SAML document while the application's business logic extracts the `<Subject>`/`<NameID>` from a different, unsigned injected XML element. Prevention requires using hardened, up-to-date SAML libraries that perform strict schema validation, canonicalisation, and extract assertions *only* from the exact signed node referenced by the verified `<Signature>`.
- **Go Deeper:** Never roll your own XML signature verification or query `//NameID` with a loose XPath anywhere in the document.
- **Likely Follow-Up:** Does encrypting the SAML assertion prevent XSW? *Answer:* It raises the bar if the attacker lacks valid assertions, but strict signed-node extraction is still mandatory.
- **Common Trap:** Checking "is there a valid signature somewhere in this XML?" instead of "is the exact assertion node I am reading signed by the trusted IdP?"
</details>

<details>
<summary>8. [Advanced] Explain the "OAuth Account Linking" vulnerability when trusting unverified email claims.</summary>

- **Concise Answer (2–5 sentences):** If an app automatically links an incoming OIDC/OAuth login to an existing local account solely by matching `email` without checking `email_verified: true` (or without requiring re-authentication), an attacker can register an account at a lax IdP using the victim's email address and take over the victim's local account.
- **Go Deeper:** Always key federated identities on the immutable `(iss, sub)` pair—never mutable `email`—and require explicit authenticated confirmation before linking a new IdP to an existing password account.
- **Likely Follow-Up:** Why is `(iss, sub)` better than `email`? *Answer:* `sub` is unique and permanent per user at that issuer, whereas emails can be recycled or unverified.
- **Common Trap:** Using `email` as the primary foreign key for OAuth/OIDC users.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A mobile app uses OAuth 2.0 Implicit Flow (`response_type=token`) without `state` to log users into a banking API. Identify two vulnerabilities and state the OAuth 2.1 replacement.

<details>
<summary>Solution</summary>

1. **Token Exposure in Redirects:** Implicit flow returns the Access Token in the URL redirect, risking interception by malicious apps or browser history.
2. **Login CSRF / Code Injection:** Missing `state` allows CSRF on the callback.
- **Replacement:** Use **OAuth 2.1 Authorization Code Flow + PKCE (`S256`)** with a cryptographically random `state` and OIDC `nonce`.
</details>

**Problem 2:** Why is `iss` + `sub` (not `email`) the right identifier for storing federated OIDC users in your database?

<details>
<summary>Solution</summary>

`sub` is guaranteed to be unique and immutable within a given `iss` (Issuer), whereas `email` can change over time, may not be verified (`email_verified: false`), and could allow account takeover if auto-linked across providers.
</details>

## 14. Further Reading
- [IETF RFC 9700 / OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [OpenID Connect Core 1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html)
- [Auth Patterns (`06-project-patterns/auth/`)](../../../06-project-patterns/auth/README.md)

---
**Navigation:** [Previous: Authentication Factors and MFA](./00-authentication-factors-and-mfa.md) | [Module Index](./README.md) | [Next: Sessions and JWT](./02-sessions-and-jwt.md)
