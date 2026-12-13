# Cyber Security Quick-Reference Cheatsheets

> **Scope:** Defensive and educational reference only. Aligned with OWASP Top 10:2025, NIST SP 800-63B Rev. 4, NIST SP 800-61 Rev. 3, NIST CSF 2.0, NIST FIPS 203/204/205, NIST IR 8547, and IETF RFCs (TLS 1.3 RFC 8446).

## Table of Contents

- [1. OWASP Top 10:2025 Mapping Table](#1-owasp-top-102025-mapping-table)
- [2. Cryptographic Choices Table](#2-cryptographic-choices-table)
- [3. Attack-to-Defence Mapping Table](#3-attack-to-defence-mapping-table)
- [4. Incident-Response Checklist (NIST SP 800-61r3 & CSF 2.0)](#4-incident-response-checklist-nist-sp-800-61r3--csf-20)

---

## 1. OWASP Top 10:2025 Mapping Table

| Rank & ID | Category Name | Core Weakness / Risk | Primary Defensive Controls | Verification & Detection |
| :---: | :--- | :--- | :--- | :--- |
| **`A01:2025`** | **Broken Access Control** *(SSRF merged in)* | Users or services act outside intended permissions (IDOR/BOLA, privilege escalation, CORS misconfiguration, Server-Side Request Forgery). | Deny-by-default server-side authorization on every request; object-level ownership checks; disable unused HTTP methods; for SSRF, enforce URL allowlists, block link-local/metadata IPs (`169.254.169.254`), and use IMDSv2. | Automated integration tests for cross-tenant/role access; DAST/API fuzzing; egress proxy logs for unexpected internal requests. |
| **`A02:2025`** | **Security Misconfiguration** | Insecure defaults, verbose error stack traces, unnecessary open ports/features, unhardened cloud storage or HTTP headers. | Infrastructure-as-Code (IaC) baselines, CIS benchmarks, disable debug modes in production, least-privilege IAM, strict security headers (`CSP`, `HSTS`, `X-Content-Type-Options`). | CSPM/IaC scanning in CI/CD; automated configuration drift detection; periodic external attack-surface scans. |
| **`A03:2025`** | **Software Supply Chain Failures** | Compromised third-party packages, poisoned CI/CD pipelines, unverified build artifacts, typosquatting, or vulnerable transitive dependencies. | Generate and verify SBOMs (CycloneDX/SPDX); pin dependency hashes; use signed artifacts (Sigstore/cosign) and SLSA provenance; isolate CI/CD runners with least privilege. | Software Composition Analysis (SCA); dependency update automation; build-provenance attestation gates before deployment. |
| **`A04:2025`** | **Cryptographic Failures** | Plaintext sensitive data in transit/at rest, weak/deprecated algorithms (MD5, SHA-1, RC4, ECB, static RSA), poor key management, or predictable PRNGs. | Enforce TLS 1.3 (RFC 8446); use AEAD (`AES-256-GCM` or `ChaCha20-Poly1305`); hash passwords with `Argon2id`; use OS CSPRNG; store keys in KMS/HSM with rotation. | Secret scanning; TLS configuration scanners; static analysis rules flagging banned crypto primitives. |
| **`A05:2025`** | **Injection** | Untrusted input interpreted as commands or queries (SQLi, NoSQLi, OS command injection, LDAP/SSTI, XSS). | Parameterized queries / prepared statements; strict schema/type validation (allowlisting); context-aware output encoding (`CSP` as defence-in-depth for XSS); avoid shell invocation. | SAST taint analysis; DAST/IAST input fuzzing; WAF alerting on anomalous query/payload patterns. |
| **`A06:2025`** | **Insecure Design** | Missing security controls at the architecture/requirements phase (lack of rate limiting, missing threat model, flawed business-logic trust assumptions). | Perform threat modelling (STRIDE) before coding; establish secure design patterns, abuse-case stories, tenant isolation boundaries, and rate/resource quotas. | Architecture/design reviews; threat-model sign-off gates; business-logic abuse testing. |
| **`A07:2025`** | **Authentication Failures** | Weak passwords, credential stuffing, broken session invalidation, missing MFA, or insecure password recovery flows. | Phishing-resistant MFA (FIDO2/WebAuthn); follow NIST SP 800-63B Rev. 4 (min 15 chars single-factor / 8 chars with MFA, breached-password blocklists, no forced periodic rotation); `HttpOnly`/`Secure`/`SameSite` cookies. | Monitor anomalous login velocity, impossible travel, and MFA fatigue spikes; audit session timeout/revocation paths. |
| **`A08:2025`** | **Software or Data Integrity Failures** | Untrusted deserialization, unsigned auto-updates, unverified CI/CD plugins, or tampering with serialized state/tokens. | Never deserialize untrusted binary/pickle/Java streams—use JSON/Protobuf with strict schemas; verify cryptographic signatures (`Ed25519` / `ML-DSA`) and SRI (`integrity=`) for CDN scripts. | SAST checks for unsafe deserializers; integrity verification logs; runtime binary/file integrity monitoring (FIM). |
| **`A09:2025`** | **Security Logging and Alerting Failures** | Missing audit trails for auth/authz/high-value events, unmonitored logs, log injection, or alert fatigue causing missed breaches. | Log security-relevant events in structured JSON with UTC timestamps, actor ID, and correlation ID (never log secrets/PII); centralize in append-only SIEM with tuned detections. | Periodic log-pipeline health checks; purple-team/tabletop exercises verifying alerts actually fire and route to SOC. |
| **`A10:2025`** | **Mishandling of Exceptional Conditions** | Fail-open error paths, unhandled exceptions leaking stack traces/secrets, resource exhaustion on error loops, or inconsistent state after partial failure. | Fail closed (deny access on error); catch exceptions at boundaries and return generic client error IDs; enforce timeouts, circuit breakers, and transactional rollback on failure. | Chaos/fault-injection testing; SAST checks for empty catch blocks or fail-open auth branches; error-rate anomaly alerts. |

---

## 2. Cryptographic Choices Table

### Recommended Modern Primitives

| Use Case | Recommended Algorithm / Standard | Key / Parameter Guidance | Why This Choice |
| :--- | :--- | :--- | :--- |
| **Symmetric Encryption (AEAD)** | **AES-256-GCM** or **ChaCha20-Poly1305** | 256-bit key; unique 96-bit nonce per encryption (never reuse `(key, nonce)`). | Provides confidentiality + integrity/authenticity in one pass; hardware AES-NI accelerates AES-GCM, ChaCha20 excels on mobile/non-AES-NI CPUs. |
| **Transport Security** | **TLS 1.3** (RFC 8446) | Ephemeral key exchange (`X25519` or hybrid `X25519+ML-KEM-768`), AEAD ciphers only. | 1-RTT standard handshake, forward secrecy mandatory, removes legacy CBC/RC4/SHA-1/static RSA. |
| **Password Hashing (Storage)** | **Argon2id** (fallback: `scrypt`, `bcrypt`) | Memory-hard (e.g., ≥ 19 MiB–64 MiB), ≥ 2 iterations, unique 128-bit random salt per password + optional pepper. | Resists GPU/ASIC brute-force attacks far better than fast hashes or PBKDF2. |
| **Cryptographic Hashing** | **SHA-256 / SHA-512** or **SHA-3 (SHA3-256)** | 256-bit+ digest; use `SHA-256` or `BLAKE3` for content addressing/integrity. | Collision and preimage resistance; immune to length-extension in SHA-3 and truncated SHA-512/256. |
| **Message Authentication (MAC)** | **HMAC-SHA-256** (or `KMAC256`) | 256-bit secret key; verify with constant-time comparison. | Immune to length-extension attacks unlike raw `H(key \|\| msg)`. |
| **Key Derivation (from high-entropy secret)** | **HKDF-SHA-256** (RFC 5869) | Extract-then-expand with domain-separation `info` string. | Safely derives multiple independent subkeys from a shared secret (e.g., ECDH/ML-KEM output). |
| **Classical Digital Signatures** | **Ed25519** (EdDSA) or **ECDSA P-256** | Deterministic nonce generation (built into Ed25519, RFC 6979 for ECDSA). | Fast, small keys/signatures, avoids ECDSA random-nonce reuse catastrophe. |
| **Classical Key Exchange** | **X25519** (ECDH over Curve25519) | Ephemeral keys per session for Forward Secrecy. | Constant-time design, resists timing/twist attacks. |
| **Randomness (CSPRNG)** | OS CSPRNG (`getrandom()`, `/dev/urandom`, `BCryptGenRandom`, `crypto.randomBytes`) | 128–256 bits of entropy for keys/tokens/salts. | Cryptographically unpredictable; never use `Math.random()` or `random.random()`. |
| **PQC Key Encapsulation** | **FIPS 203 (ML-KEM)** | **ML-KEM-768** default (1,184 B public key, 1,088 B ciphertext). | Replaces RSA/ECDH key exchange; protects against Harvest Now, Decrypt Later (HNDL). |
| **PQC Digital Signatures** | **FIPS 204 (ML-DSA)** & **FIPS 205 (SLH-DSA)** | **ML-DSA-65** default (1,952 B public key, 3,309 B signature); SLH-DSA uses stateless `SHA2`/`SHAKE`. | Replaces RSA/ECDSA signatures; SLH-DSA provides conservative hash-based fallback. |

### Algorithms & Practices to Avoid (Deprecated / Broken)

| Deprecated / Broken | Replacement | Primary Risk |
| :--- | :--- | :--- |
| **DES, 3DES, RC4, Blowfish** | AES-256-GCM / ChaCha20-Poly1305 | Small block size (Sweet32), stream bias, or brute-forceable key length. |
| **AES-ECB mode** | AES-256-GCM | Deterministic encryption leaks plaintext patterns across blocks. |
| **MD5, SHA-1** | SHA-256 / SHA-3 | Practical collision attacks (e.g., SHAttered for SHA-1). |
| **Raw `SHA-256(password)` or unsalted hashes** | Argon2id | Fast GPU cracking and rainbow-table lookups. |
| **Static RSA key exchange** | Ephemeral ECDHE (`X25519`) / `ML-KEM` | No Forward Secrecy; private key compromise decrypts all past traffic. |
| **Classical RSA/ECC long-term (post-2030/2035)** | Hybrid (`X25519+ML-KEM-768`) -> pure PQC | **NIST IR 8547:** Classical RSA/ECC deprecated after **2030**, disallowed after **2035**. |

---

## 3. Attack-to-Defence Mapping Table

| Threat / Attack Category | Conceptual Mechanism | Primary Preventive Controls | Detective & Response Controls |
| :--- | :--- | :--- | :--- |
| **Credential Stuffing & Brute Force** | Replaying leaked username/password pairs or guessing weak passwords at scale. | Phishing-resistant MFA (FIDO2/WebAuthn); breached-password blocklists (NIST SP 800-63B Rev. 4); rate limiting & per-IP/account throttling. | Failed-login burst alerts, impossible-travel detection, credential-stuffing bot telemetry. |
| **Phishing & Social Engineering** | Tricking users into revealing credentials, approving MFA prompts, or running malicious payloads. | FIDO2/WebAuthn (origin-bound, stops credential replay); DMARC (`p=reject`), SPF, DKIM; least-privilege endpoints. | Email gateway URL/attachment sandboxing; user phishing-report button; anomalous OAuth consent alerts. |
| **Man-in-the-Middle (MitM) / Eavesdropping** | Intercepting or altering unencrypted or poorly authenticated network traffic. | TLS 1.3 everywhere with HSTS (`preload`); certificate validation & Certificate Transparency; SSH host-key verification; DNSSEC/DoH/DoT. | Rogue ARP/DHCP alerts (DAI, DHCP snooping); TLS certificate mismatch monitoring. |
| **Distributed Denial of Service (DDoS)** | Exhausting bandwidth (volumetric), connection state (SYN flood), or app CPU/DB (L7 flood). | Anycast CDN/scrubbing; SYN cookies; rate limiting, caching, and request timeouts; autoscaling with circuit breakers. | NetFlow/telemetry anomaly baselines; L7 latency/error-rate alerts; automated upstream BGP blackhole/scrubbing. |
| **SQL / Command Injection** | Mixing untrusted user data into executable query/shell syntax. | Parameterized queries / prepared statements; strict input allowlisting; least-privilege DB accounts; avoid OS shell calls. | WAF signature/anomaly alerts; RASP/EDR child-process spawn alerts (e.g., web server spawning `sh`/`cmd`). |
| **XSS (Cross-Site Scripting)** | Injecting untrusted scripts into a victim's browser origin. | Context-aware output encoding; modern framework auto-escaping; strict Content Security Policy (`CSP` with nonces); `HttpOnly` session cookies. | CSP violation reporting (`report-to`); DAST/SAST taint scanning. |
| **CSRF (Cross-Site Request Forgery)** | Coercing an authenticated browser into sending an unintended state-changing request. | `SameSite=Lax`/`Strict` cookies; anti-CSRF synchronizer tokens; verify `Origin`/`Referer` headers; require re-auth for sensitive actions. | Anomalous state-changing requests lacking expected CSRF headers/tokens. |
| **SSRF (Server-Side Request Forgery)** | Abusing server URL-fetch logic to reach internal services or cloud metadata (`169.254.169.254`). | Strict domain/IP allowlists; block private/loopback/link-local CIDRs after DNS resolution; disable HTTP redirects; enforce AWS IMDSv2. | Egress firewall/proxy deny logs; cloud metadata access anomaly alerts. |
| **Ransomware & Lateral Movement** | Initial access followed by privilege escalation, credential dumping, lateral spread, and mass encryption/extortion. | Network micro-segmentation; disable legacy SMBv1/LLMNR; MFA on all admin/remote access; EDR with behavioral blocking; immutable offline backups (3-2-1-1-0). | EDR alerts on LSASS access, mass file renames, shadow-copy deletion, and anomalous RDP/SMB lateral hops. |
| **Supply Chain Compromise** | Injecting malicious code into upstream dependencies, build pipelines, or container base images. | Signed commits & artifacts; pinned dependency hashes + SBOMs; minimal/distroless base images; isolated ephemeral CI/CD runners. | Continuous SCA/CVE scanning; runtime container drift detection; anomalous outbound network calls from build/prod pods. |

---

## 4. Incident-Response Checklist (NIST SP 800-61r3 & CSF 2.0)

> **Alignment:** NIST SP 800-61 Rev. 3 (April 2025) maps incident response activities directly onto the six **NIST CSF 2.0** functions: **Govern (GV)**, **Identify (ID)**, **Protect (PR)**, **Detect (DE)**, **Respond (RS)**, and **Recover (RC)**.

### Phase-by-Phase Defensive Checklist

- **Govern (`GV`) — Readiness & Authority**
  - [ ] Confirm incident severity matrix, escalation paths, and legal/regulatory notification SLAs (e.g., GDPR 72-hour window, India DPDP Act timelines).
  - [ ] Verify pre-approved containment authority (who can isolate a host, revoke prod keys, or take a service offline).
  - [ ] Ensure out-of-band communication channels exist in case corporate email/chat is compromised.

- **Identify (`ID`) & Protect (`PR`) — Preparation Before an Incident**
  - [ ] Maintain up-to-date asset inventory, data classification, and network architecture diagrams.
  - [ ] Verify centralized, tamper-evident logging (auth, DNS, firewall, EDR, cloud audit trails) with NTP-synchronized UTC timestamps.
  - [ ] Test immutable/offline backups regularly and verify Recovery Time Objective (RTO) and Recovery Point Objective (RPO).

- **Detect (`DE`) — Triage & Scoping**
  - [ ] Correlate alerts across SIEM, EDR, and cloud audit logs to confirm True Positive vs. False Positive.
  - [ ] Determine initial scope: affected hosts, user identities, blast radius, and whether sensitive data was accessed or exfiltrated.
  - [ ] Assign an Incident Commander (IC) and open a dedicated, access-controlled incident ticket/timeline.

- **Respond (`RS`) — Containment, Evidence & Eradication**
  - [ ] **Short-term containment:** Isolate affected endpoints via EDR/network ACLs, revoke compromised sessions/tokens/keys, and block malicious C2 indicators—**without** blindly rebooting (preserves volatile RAM).
  - [ ] **Evidence preservation:** Capture volatile memory, disk snapshots, and relevant logs with cryptographic hashes (`SHA-256`) and chain-of-custody records before remediation.
  - [ ] **Eradication:** Remove persistence mechanisms (scheduled tasks, rogue SSH keys, unauthorized IAM roles/OAuth apps), patch the root-cause vulnerability, and rotate all potentially exposed credentials.

- **Recover (`RC`) — Restoration & Post-Incident Learning**
  - [ ] Rebuild compromised systems from known-good golden images/IaC rather than trusting in-place cleanup.
  - [ ] Restore data from verified clean backups; gradually reintroduce services under heightened monitoring.
  - [ ] Conduct a blameless post-incident review (Lessons Learned): update detection rules, close architectural gaps, and feed improvements back into `GV`/`ID`/`PR`.
