# Public Key Infrastructure (PKI) and Digital Certificates

> **Summary:** Public Key Infrastructure (PKI) binds public keys to verified identities using X.509 digital certificates issued through a hierarchical chain of trust anchored in Certificate Authorities (CAs).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Digital Signatures](./05-digital-signatures.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**Public Key Infrastructure (PKI)** is the framework of roles, policies, hardware, and standards used to create, distribute, verify, and revoke **X.509 digital certificates**. An X.509 certificate is a structured document containing an entity's identity (e.g., `example.com` in Subject Alternative Name), its **public key**, validity dates, and a **digital signature** from a trusted **Certificate Authority (CA)** attesting that the public key genuinely belongs to that entity.

## 2. Why It Exists
Asymmetric encryption and digital signatures solve confidentiality and authentication *only if* you know you have the right public key. Without PKI, an active attacker on a Wi-Fi network could hand your browser their own public key claiming to be `bank.example.com`. PKI solves this bootstrap trust problem by having a small set of pre-installed **Root CAs** in your OS/browser vouch for intermediate CAs and website certificates.

## 3. Intuition & Analogy
Think of a **passport**:
- Your face and name on the passport are your **public key and domain identity**.
- You don't trust a stranger's handwritten ID card; you trust a passport because it carries an unforgeable watermark and cryptographic signature from a **government passport office (CA)**.
- Your browser ships with a list of trusted national passport offices (**Root Trust Store**) so it can verify a passport from any website it has never visited before.

## 4. How It Works
```mermaid
flowchart TD
    Root["Root CA (Self-Signed, Offline in OS/Browser Trust Store)"] -->|Signs| Inter["Intermediate CA (Online Issuing CA)"]
    Inter -->|Signs| Leaf["Leaf Certificate (e.g., api.example.com)"]
    Client["Browser / TLS Client"] -->|1. Checks Chain & Signatures| Leaf
    Client -->|2. Checks Validity, SAN, Revocation| Inter
    Client -->|3. Anchors Trust| Root
```

1. **Certificate Issuance:**
   - The server generates a key pair locally (the private key never leaves the server) and creates a **CSR (Certificate Signing Request)** containing its public key and domain name.
   - The CA validates domain ownership (e.g., via ACME HTTP-01 or DNS-01 challenges) and signs an X.509 leaf certificate using an **Intermediate CA** key.
2. **Chain of Trust Verification (Client Side):**
   - Server sends `[Leaf Cert, Intermediate Cert]` during the TLS handshake.
   - Client verifies: (a) Leaf's Subject Alternative Name (SAN) matches the requested hostname; (b) current time is within `NotBefore`–`NotAfter`; (c) Intermediate's signature on Leaf is valid; (d) Root's signature on Intermediate is valid, and Root exists in the client's local Trust Store; (e) server proves possession of Leaf's private key by signing the TLS handshake transcript; (f) certificate is not revoked.
3. **Revocation & Transparency:**
   - **CRL (Certificate Revocation List):** Periodic list of revoked serial numbers downloaded by clients (can grow large and stale).
   - **OCSP / OCSP Stapling:** Client queries CA's OCSP responder (privacy/latency issue) — solved by **OCSP Stapling**, where the server fetches a fresh, CA-signed OCSP response and attaches ("staples") it to the TLS handshake.
   - **Certificate Transparency (CT):** Public append-only logs where CAs must log issued certificates (embedded as SCTs) so domain owners can detect unauthorized certificate issuance.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **X.509 Certificate** | Standard format binding a public key to an identity, validity period, and CA signature. |
| **Root CA** | Top-level trust anchor pre-installed in OS/browser trust stores; kept offline for security. |
| **Intermediate CA** | CA signed by a Root CA that issues leaf certificates, isolating the Root key from daily exposure. |
| **CSR** | Certificate Signing Request; unsigned bundle of public key + identity sent to a CA. |
| **SAN** | Subject Alternative Name; the X.509 extension listing valid hostnames/IPs (replaces legacy CN). |
| **OCSP Stapling** | Server-side caching and delivery of a CA-signed revocation status during TLS handshakes. |
| **Certificate Transparency (CT)** | Public, auditable logs of issued certificates preventing undetected rogue CA issuance. |

## 6. Worked Example / Numerical
**Chain Validation & Expiration Timeline Scenario:**
Suppose a TLS server presents a 3-certificate chain on `2026-12-13`:
- **Root CA:** Valid `2020-01-01` to `2035-01-01` (in browser trust store).
- **Intermediate CA:** Valid `2024-06-01` to `2029-06-01` (signed by Root CA).
- **Leaf Cert (`app.example.com`):** Valid `2026-10-01` to `2026-12-30` (90-day ACME cert, signed by Intermediate CA).
- **SAN:** `DNS:app.example.com, DNS:www.example.com`.

If a client connects to `https://api.example.com` on `2026-12-13`:
- Cryptographic chain signatures? **Valid.**
- Dates? **Valid.**
- Hostname check? **FAILS** (`api.example.com` is not in SAN, and `*.example.com` is not listed). The client aborts the TLS connection with a hostname mismatch error.

*(Note: Industry-wide CA/Browser Forum schedules are progressively shortening maximum public TLS leaf certificate lifetimes—from 398 days toward 47 days by 2029—making automated renewal like ACME essential.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Scales trust to billions of websites without pre-shared keys; supports automated issuance and 90-day (or shorter) rotation via ACME (Let's Encrypt).
- **Disadvantages:** Relies on hundreds of global CAs (a single compromised or rogue CA could issue fraudulent certs, mitigated by CT logs and CAA DNS records); revocation checking has historically been brittle.
- **Trade-Offs:**
  - **Root vs Intermediate CAs:** Using intermediates adds ~1 KB to the TLS handshake, but allows rotating compromised issuing keys without shipping OS updates to billions of devices.
  - **HPKP / Certificate Pinning vs Agility:** Hardcoding a specific leaf/intermediate key hash in mobile apps stops rogue CAs, but causes catastrophic outages when keys rotate unexpectedly; modern best practice prefers **Certificate Transparency** + **CAA DNS records** over brittle pinning.

## 8. Comparison Table
| Revocation / Trust Mechanism | How It Works | Privacy | Latency / Bandwidth | Current Guidance |
| :--- | :--- | :--- | :--- | :--- |
| **CRL** | Client downloads full list of revoked serials | Good (batch) | Poor (multi-MB lists) | Legacy / CRLite compressed variants |
| **Online OCSP** | Client queries CA responder per connection | **Poor** (CA sees visited sites) | High (extra RTT) | Deprecated in browsers |
| **OCSP Stapling** | Server attaches CA-signed status to TLS handshake | **Excellent** | Zero extra RTT | **Recommended** |
| **Short-Lived Certs (ACME)** | Rotate certs every few days/90 days | Excellent | None | **Best structural defense** |

## 9. Real-World Usage
- **HTTPS / Web PKI:** Every `https://` website relies on X.509 chains verified against Mozilla/Apple/Microsoft/Google root stores, with automated renewal via **ACME (RFC 8555)**.
- **Mutual TLS (mTLS) in Microservices:** Service meshes (Istio, Envoy, SPIFFE) run an internal private PKI so both client and server pods present short-lived X.509 certificates.
- **Code Signing:** Apple, Microsoft, and Linux package ecosystems use PKI certificates to sign binaries and drivers.

## 10. Common Misconceptions
- **"A valid HTTPS padlock means the website is safe and honest."** False. A DV (Domain Validated) certificate only proves the server controls that domain name—phishing sites routinely obtain valid HTTPS certificates.
- **"The CA sees your encrypted traffic or holds your private key."** False. You generate the private key locally and only send the **public key** in the CSR; the CA never sees your private key.
- **"Certificate pinning is always good security practice."** False. Pinning leaf certificates without backup pins frequently bricks mobile apps during routine key rotations; Certificate Transparency + CAA records are preferred for web PKI.

## 11. Quick Revision
- **PKI** binds public keys to identities via **X.509 certificates** signed by **CAs**.
- **Chain of Trust:** Offline **Root CA** $\rightarrow$ Online **Intermediate CA** $\rightarrow$ **Leaf Certificate**.
- Clients verify: signature chain, validity dates, **SAN** hostname match, proof of private-key possession, and revocation status.
- **OCSP Stapling** solves online OCSP's privacy and latency flaws; **Certificate Transparency (CT)** detects rogue certificates.
- Never share your **private key** when generating a CSR; automate rotation with **ACME**.
- **1-Minute Spoken Interview Answer:** "PKI solves the problem of knowing whether a public key genuinely belongs to a domain or service. A server generates its key pair locally, sends a CSR with its public key to a Certificate Authority, and receives a signed X.509 certificate. During TLS, the server sends its leaf and intermediate certificates, and the client verifies the cryptographic signature chain up to a pre-installed Root CA, checks the expiration dates and Subject Alternative Name, and verifies revocation—ideally via OCSP stapling. To prevent rogue CAs from silently issuing fake certificates, modern browsers also enforce Certificate Transparency logs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do CAs use Intermediate CAs instead of signing website certificates directly with the Root CA?</summary>

- **Concise Answer (2–5 sentences):** Root CA private keys are the ultimate trust anchors pre-installed in billions of devices, so they are kept strictly offline in air-gapped vaults. Intermediate CAs handle day-to-day online signing; if an intermediate is compromised, the Root CA can revoke it and issue a new intermediate without requiring OS updates worldwide.
- **Go Deeper:** Intermediate CAs also allow CAs to compartmentalize policies (e.g., separate intermediates for TLS vs code signing, or RSA vs ECDSA).
- **Likely Follow-Up:** *What happens if a Root CA itself is compromised?* OS and browser vendors must push an emergency trust-store update to remove that Root CA.
- **Common Trap:** Forgetting to configure the server to send the Intermediate certificate in the TLS chain (causing "unable to verify first certificate" errors on clients that don't cache intermediates).
</details>

<details>
<summary>2. [Basic] What is the difference between a CSR, a Private Key, and an X.509 Certificate?</summary>

- **Concise Answer (2–5 sentences):** The **private key** is your secret kept strictly on your server. A **CSR (Certificate Signing Request)** is an unsigned request containing your public key and domain identity sent to a CA. The **X.509 certificate** is the final CA-signed document binding your public key to that identity.
- **Go Deeper:** The CSR itself is self-signed by your private key (proof of possession) so the CA knows you actually hold the private key corresponding to the public key in the CSR.
- **Likely Follow-Up:** *Should you ever send your private key to a CA?* Never—if a CA or vendor generates your private key, they had a copy of it.
- **Common Trap:** Confusing a `.csr` file with a `.crt`/`.pem` certificate.
</details>

<details>
<summary>3. [Basic] Does a valid HTTPS certificate mean a website is not a phishing site?</summary>

- **Concise Answer (2–5 sentences):** No. A Domain Validated (DV) certificate only proves that whoever runs the server demonstrated control over that specific domain name (e.g., `paypa1-secure-login.com`). Attackers routinely obtain free automated certificates for lookalike phishing domains.
- **Go Deeper:** HTTPS guarantees confidentiality and integrity between your browser and that domain, not the moral trustworthiness of the domain owner.
- **Likely Follow-Up:** *What about EV (Extended Validation) certificates?* Modern browsers removed the green EV company-name bar because users didn't understand it and attackers could still register misleadingly named entities.
- **Common Trap:** Treating the browser padlock as a "site is safe/legitimate" badge rather than "connection is encrypted to the domain in the address bar."
</details>

<details>
<summary>4. [Intermediate] How does OCSP Stapling improve over standard OCSP and CRLs?</summary>

- **Concise Answer (2–5 sentences):** Standard OCSP forces the client's browser to contact the CA's OCSP server during a TLS handshake, adding latency and leaking the user's browsing history to the CA. With OCSP Stapling, the *web server* periodically fetches a fresh CA-signed OCSP response and attaches it directly to the TLS handshake, preserving user privacy and avoiding extra round trips.
- **Go Deeper:** CRLs avoid per-connection queries but can grow to tens of megabytes; browsers now use compressed CRL filters (like Mozilla's CRLite) alongside short-lived certificates.
- **Likely Follow-Up:** *What if an attacker blocks OCSP responses in "soft-fail" mode?* Browsers historically soft-failed if OCSP timed out; `OCSP Must-Staple` (or short-lived certs) closes that gap.
- **Common Trap:** Thinking OCSP Stapling lets the server forge its own "good" status; the stapled response is cryptographically signed by the CA and has a short validity window.
</details>

<details>
<summary>5. [Intermediate] What is Certificate Transparency (CT), and what problem does it solve?</summary>

- **Concise Answer (2–5 sentences):** Certificate Transparency is a public, append-only cryptographic log ecosystem where CAs must submit every issued TLS certificate. Domain owners monitor CT logs to immediately detect if a compromised or misbehaving CA issued an unauthorized certificate for their domain.
- **Go Deeper:** CAs receive Signed Certificate Timestamps (SCTs) from multiple independent CT logs and embed them in the certificate (or TLS extension); major browsers reject public TLS certs lacking valid SCTs.
- **Likely Follow-Up:** *What DNS record helps prevent unauthorized CA issuance in the first place?* **CAA (Certification Authority Authorization)** DNS records, which specify which CAs are permitted to issue certs for a domain.
- **Common Trap:** Thinking CT prevents issuance before it happens; CT is a **detective** control (making rogue issuance publicly visible), whereas CAA is a **preventive** policy check.
</details>

<details>
<summary>6. [Intermediate] What is Mutual TLS (mTLS), and how does it differ from standard TLS?</summary>

- **Concise Answer (2–5 sentences):** In standard TLS, only the server presents an X.509 certificate to prove its identity to the client. In **mTLS**, *both* the server and the client present X.509 certificates and sign the handshake transcript, authenticating both sides cryptographically.
- **Go Deeper:** mTLS is standard in Zero Trust architectures, service-to-service communication (service meshes), and high-security B2B APIs.
- **Likely Follow-Up:** *Who acts as the CA in internal microservice mTLS?* An internal private CA (such as Vault PKI, cert-manager, or SPIRE), not a public WebPKI CA like Let's Encrypt.
- **Common Trap:** Confusing mTLS with sending an API key or Bearer token over standard HTTPS.
</details>

<details>
<summary>7. [Advanced] Why has certificate pinning largely fallen out of favor for public web and mobile apps?</summary>

- **Concise Answer (2–5 sentences):** Pinning a specific leaf or intermediate certificate in client code or HTTP headers (`HPKP`) creates severe availability risk: if a server rotates its key early (e.g., due to a Heartbleed-style incident or ACME renewal), pinned clients brick and cannot connect until patched. Certificate Transparency and short-lived certificates provide better protection without availability fragility.
- **Go Deeper:** HTTP Public Key Pinning (`HPKP`) was deprecated and removed from browsers because attackers could even weaponize it as a "ransom" DoS mechanism if they briefly injected headers.
- **Likely Follow-Up:** *When is pinning still reasonable?* In controlled environments (like embedded IoT devices talking to a private internal CA) where you pin a **Root CA** or multiple backup SPKI hashes rather than a single leaf cert.
- **Common Trap:** Pinning a 90-day Let's Encrypt leaf certificate without an automated update path.
</details>

<details>
<summary>8. [Advanced] How does the ACME protocol (RFC 8555) automate certificate issuance safely?</summary>

- **Concise Answer (2–5 sentences):** ACME (used by Let's Encrypt) lets a server prove domain control programmatically without human intervention—for example, by placing a CA-issued token at a `/.well-known/acme-challenge/` HTTP URL (`HTTP-01`) or in a `_acme-challenge` DNS TXT record (`DNS-01`). Once validated, the CA signs the CSR and returns the certificate, enabling automated 60-to-90-day renewals.
- **Go Deeper:** `DNS-01` is required for **wildcard** certificates (`*.example.com`) and works for internal servers not exposed to the public internet on port 80.
- **Likely Follow-Up:** *Why are shorter certificate lifetimes (e.g., 47 days) better for security?* They shrink the exposure window of a compromised key and reduce reliance on brittle revocation infrastructure.
- **Common Trap:** Assuming ACME `HTTP-01` can issue wildcard certificates; wildcards require `DNS-01`.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A company wants to prevent any CA other than `letsencrypt.org` from issuing TLS certificates for `example.com`, and wants immediate alerts if any cert is ever issued. Which two controls should they deploy?
- **Solution:**
  1. Publish a **DNS CAA record** (`example.com. IN CAA 0 issue "letsencrypt.org"`) to instruct compliant CAs not to issue certificates for the domain.
  2. Subscribe to **Certificate Transparency (CT) log monitors** for `example.com` to receive real-time alerts whenever any certificate is logged.

**Problem 2:** A developer configures Nginx with only `leaf.crt` and `priv.key`, omitting `intermediate.crt`. Desktop Chrome loads the site fine (because it cached the intermediate earlier), while `curl` and API clients fail with `unable to get local issuer certificate`. Why?
- **Solution:** Clients only pre-install **Root CAs** in their trust store. Without `intermediate.crt` sent by the server (`fullchain.pem`), clients that haven't cached the intermediate cannot build a complete signature chain from `leaf.crt` to the trusted Root CA. **Fix:** Serve the full chain (`leaf.crt` + `intermediate.crt`).

## 14. Further Reading
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://datatracker.ietf.org/doc/html/rfc5280)
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://datatracker.ietf.org/doc/html/rfc8555)
- [RFC 9162: Certificate Transparency Version 2.0](https://datatracker.ietf.org/doc/html/rfc9162)

---
**Navigation:** [Previous: Digital Signatures](./05-digital-signatures.md) | [Module Index](./README.md) | [Next: Password Storage & KDFs](./07-password-storage.md)
