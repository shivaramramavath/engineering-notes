# PKI & Digital Certificates (X.509, CAs, Revocation)

> **Summary:** Public Key Infrastructure (PKI) binds cryptographic public keys to real-world identities (domains, users, servers) using signed **X.509 certificates** chained back to trusted **Certificate Authorities (CAs)**, with revocation checked via CRLs or OCSP Stapling.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [HTTPS and the TLS Handshake](../04-application-layer/02-https-and-tls-handshake.md) |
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
**Public Key Infrastructure (PKI)** is the system of roles, policies, and cryptographic standards that enables trust on untrusted networks. Its core artifact is the **X.509 digital certificate** (RFC 5280), which binds a **Subject** (e.g., `example.com` via Subject Alternative Name / SAN) and its **Public Key** together via the digital signature of a trusted **Certificate Authority (CA)**.

---

## 2. Why It Exists
Asymmetric encryption and Diffie-Hellman key exchange solve eavesdropping, *but* they do not prove *who* owns a public key. Without PKI, an active Man-in-the-Middle (MitM) attacker could intercept your connection to `bank.com`, hand you *their* public key, and decrypt everything. PKI solves this **identity-binding** problem using a **Chain of Trust**.

---

## 3. Intuition & Analogy
PKI works just like a **government passport**:
- **Root CA:** The national government—everyone already trusts its seal (pre-installed in your OS/browser **Trust Store**).
- **Intermediate CA:** A regional passport office authorized by the government to issue passports on its behalf.
- **Leaf Certificate:** Your personal passport—containing your photo (**Public Key**), your name (**Domain/SAN**), an expiration date, and the regional office's official cryptographic stamp (**CA Signature**).
- **Revocation (CRL/OCSP):** A stolen-passport hotlist—even if the expiration date hasn't passed, the border officer checks if the passport was revoked.

---

## 4. How It Works

### Chain of Trust & Validation
```mermaid
flowchart TB
    Root["Root CA (Self-Signed)\nStored offline; pre-installed in OS/Browser Trust Store"]
    Inter["Intermediate CA\nSigned by Root CA (protects Root from compromise)"]
    Leaf["Leaf / Server Certificate (example.com)\nSigned by Intermediate CA; sent during TLS Handshake"]

    Root -- "Signs" --> Inter
    Inter -- "Signs" --> Leaf
```

### Step-by-Step Verification (What the Browser Checks)
1. **Chain Verification:** Walks from the **Leaf** cert -> **Intermediate** cert(s) -> a **Root CA** pre-installed in the client's local Trust Store, verifying every cryptographic signature along the chain.
2. **Domain Match (SAN):** Checks that the requested hostname matches the certificate's **Subject Alternative Name (SAN)** (e.g., `*.example.com`).
3. **Validity Window:** Ensures current time is between `Not Before` and `Not After`.
4. **Key Usage:** Confirms the cert is authorized for `TLS Web Server Authentication` (and not a leaf pretending to be a CA).
5. **Revocation Check:**
   - **CRL (Certificate Revocation List):** A downloadable list of revoked serial numbers (grows huge and slow).
   - **OCSP (Online Certificate Status Protocol):** Real-time query to the CA ("is serial #123 valid?")—adds latency and leaks browsing history to the CA!
   - **OCSP Stapling (Best Practice):** The *web server* periodically fetches a signed, timestamped OCSP response from the CA and **staples** it into the TLS handshake (0 extra RTT, full privacy).
6. **Certificate Transparency (CT):** Public append-only logs where CAs must publish every issued certificate so domain owners can detect unauthorized certs immediately.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **X.509 Certificate** | Standard format binding a public key to an identity, signed by a CA. |
| **Root CA / Intermediate CA** | Offline trust anchor (in OS trust store) vs online signing CA that limits blast radius if compromised. |
| **CSR (Certificate Signing Request)** | Unsigned request containing your public key and domain name sent to a CA to obtain a cert. |
| **SAN (Subject Alternative Name)** | X.509 extension listing all valid hostnames/IPs for a certificate (replaces legacy `CN`). |
| **OCSP Stapling** | Server attaches a CA-signed revocation proof directly inside the TLS handshake. |
| **mTLS (Mutual TLS)** | Both server *and* client present X.509 certificates to authenticate each other (common in Zero Trust / microservices). |
| **ACME Protocol** | Automated Certificate Management Environment (RFC 8555) used by Let's Encrypt to issue/renew certs automatically. |

---

## 6. Worked Example / Numerical

**Scenario:** Why does **short-lived certificates + ACME** reduce revocation headaches?
- Suppose a CA issues 10,000,000 certificates per month with a **365-day** validity, and 1% are revoked early due to key compromise:
  - Active revoked certs in a CRL = $10,000,000 \times 12 \times 0.01 = \mathbf{1,200,000\text{ serials}}$ (~25 MB CRL download!).
- With **Let's Encrypt (90-day)** or **short-lived (47-day / 7-day)** certs via ACME:
  - Compromised certs expire naturally far sooner, shrinking CRLs (e.g., CRLite compressed bitfilters) and limiting exposure even if a client soft-fails OCSP.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Intermediate CAs:** Add 1 extra cert to the TLS handshake (~1 KB), *but* allow the Root CA private key to stay locked in an offline Hardware Security Module (HSM)—if an Intermediate is breached, it can be revoked without replacing OS trust stores worldwide.
- **mTLS vs API Keys:** mTLS provides cryptographic two-way identity without sending bearer secrets, *but* requires internal PKI automation (cert-manager, SPIFFE/SPIRE) to rotate client certs cleanly.
- **PQC Certificate Sizes (NIST FIPS 204):** Classical ECDSA signatures are ~64 B; post-quantum **ML-DSA-65** has a **1,952 B** public key and **3,309 B** signature, increasing TLS certificate chain sizes by several KB.

---

## 8. Comparison Table

| Revocation Mechanism | How It Works | Latency | Privacy | Reliability |
| :--- | :--- | :--- | :--- | :--- |
| **CRL** | Client downloads full list of revoked serials | High (large file) | Good (batched) | Often stale |
| **OCSP** | Client queries CA live per connection | High (+1 RTT) | **Poor** (CA sees visited site) | Soft-fail bypasses on timeout |
| **OCSP Stapling** | **Server** staples CA-signed OCSP proof in TLS | **Zero** | **Good** | High (with `Must-Staple`) |
| **Short-Lived Certs** | Certs expire in days/hours via ACME | **Zero** | **Good** | **Highest** (no revocation needed) |

---

## 9. Real-World Usage
- **Let's Encrypt & ACME:** Automated free 90-day TLS certificates via HTTP-01 or DNS-01 domain-validation challenges, eliminating manual CSR/renewal outages.
- **Service Meshes & Internal mTLS:** Kubernetes workloads (Istio, Linkerd) issue short-lived X.509 certs (e.g., 24-hour TTL) to every pod automatically for encrypted, mutually authenticated microservice traffic.
- **CA/Browser Forum Trend:** Industry validity limits are steadily shrinking (from years -> 398 days -> moving toward 47 days) to force automation and shrink blast radius.

---

## 10. Common Misconceptions
- **"A certificate contains the server's private key."** **Never!** An X.509 certificate is public and contains *only* the **public key**. The private key must never leave the server/HSM.
- **"Self-signed certificates are less encrypted than CA-signed certificates."** False. The *encryption strength* (AES-256-GCM) is identical; what a self-signed cert lacks is **third-party identity verification** (anyone can self-sign a cert claiming to be `google.com`).
- **"Standard OCSP protects against a MitM attacker who blocks OCSP."** False. Browsers historically "soft-fail" (allow the connection anyway) if the OCSP responder is unreachable—so an active attacker could simply drop OCSP packets unless **OCSP Must-Staple** is used.

---

## 11. Quick Revision
- **PKI** binds a public key to an identity via a CA-signed **X.509 certificate**.
- **Chain of Trust:** Root CA (offline, in OS Trust Store) -> Intermediate CA (online) -> Leaf Cert (sent by server).
- **SAN (Subject Alternative Name)** defines valid domain names (wildcards like `*.example.com` cover one subdomain level).
- **Revocation:** Avoid live OCSP (latency + privacy leak); prefer **OCSP Stapling** and **short-lived automated certs (ACME)**.
- **mTLS:** Both server and client authenticate with X.509 certificates.
- **1-Minute Spoken Interview Answer:** "PKI solves the identity problem in asymmetric cryptography by using X.509 digital certificates signed by trusted Certificate Authorities to bind a public key to a domain or identity. During a TLS handshake, the server sends its leaf certificate and intermediate CA chain, and the browser verifies the cryptographic signatures back to a Root CA pre-installed in its OS trust store, checks the expiration date, and matches the hostname against the Subject Alternative Name. Because live OCSP revocation checks add latency and leak browsing history to CAs, best practice is OCSP Stapling—where the server attaches a fresh CA-signed proof—paired with short-lived certificates automated via ACME."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is inside an X.509 certificate, and does it contain the private key?</summary>

- **Concise Answer (2–5 sentences):** An X.509 certificate contains the subject's **public key**, identity metadata (Subject Alternative Name / domain), validity dates (`Not Before` / `Not After`), issuer CA name, serial number, and the **CA's digital signature** over all of those fields. It **never** contains the private key, which stays strictly secret on the server.
- **Go Deeper:** The certificate is public—the server sends it in the open (or encrypted in TLS 1.3 `Certificate`) to every client that connects.
- **Likely Follow-Up:** How does the server prove it owns the private key matching the certificate? (By signing the TLS handshake transcript in `CertificateVerify`.)
- **Common Trap:** Confusing the `.crt`/`.pem` certificate file with the `.key` private key file.
</details>

<details>
<summary>2. [Basic] Why do CAs use Intermediate Certificates instead of signing every website directly with the Root CA?</summary>

- **Concise Answer (2–5 sentences):** Root CA keys are pre-installed in billions of devices and are nearly impossible to replace quickly. Keeping the Root CA offline in an air-gapped vault and using **Intermediate CAs** for day-to-day signing limits the blast radius: if an Intermediate CA is compromised, the Root CA simply revokes that Intermediate without breaking global trust stores.
- **Go Deeper:** Forgetting to configure the Intermediate certificate on a web server is a classic bug—desktop browsers might cache intermediates, while mobile clients or `curl` fail with `unable to verify the first certificate`.
- **Likely Follow-Up:** Does the server send the Root CA in the TLS handshake? (No—sending the Root CA wastes bytes because the client must already have it in its local Trust Store.)
- **Common Trap:** Installing only the leaf cert on Nginx/ALB without the full intermediate chain (`fullchain.pem`).
</details>

<details>
<summary>3. [Intermediate] Explain how OCSP Stapling fixes the problems of CRLs and standard OCSP.</summary>

- **Concise Answer (2–5 sentences):** CRLs require downloading massive lists of revoked serials, while standard OCSP forces the browser to query the CA live—adding 1 RTT latency and leaking which site the user is visiting to the CA. With **OCSP Stapling**, the *web server* periodically fetches a CA-signed, timestamped OCSP response and attaches ("staples") it directly inside the TLS handshake.
- **Go Deeper:** Because the OCSP response is signed by the CA, the server cannot forge it, and the client verifies revocation with zero extra network round trips and zero privacy leak.
- **Likely Follow-Up:** What is `OCSP Must-Staple`? (A certificate extension instructing browsers to reject the connection if a valid stapled OCSP response is missing.)
- **Common Trap:** Thinking the web server signs its own OCSP staple (the *CA* signs it; the server just caches and delivers it).
</details>

<details>
<summary>4. [Intermediate] What is Certificate Transparency (CT), and what threat does it mitigate?</summary>

- **Concise Answer (2–5 sentences):** Certificate Transparency requires CAs to publish every publicly trusted certificate they issue into public, cryptographically verifiable, append-only **CT logs**. Domain owners monitor CT logs to detect immediately if a rogue or compromised CA ever mis-issued a certificate for their domain.
- **Go Deeper:** Modern browsers (Chrome, Safari) reject public TLS certificates that lack embedded **Signed Certificate Timestamps (SCTs)** proving they were logged in CT.
- **Likely Follow-Up:** Can CT logs accidentally reveal internal infrastructure? (Yes—if you issue public Let's Encrypt certs for internal hostnames like `staging-db.company.com`, those hostnames appear in public CT logs; use an internal private CA for private names.)
- **Common Trap:** Assuming CT prevents mis-issuance upfront (it's a *detective* control that catches mis-issuance rapidly).
</details>

<details>
<summary>5. [Intermediate] How does ACME (Let's Encrypt) verify you own a domain before issuing a certificate?</summary>

- **Concise Answer (2–5 sentences):** The ACME protocol automates domain validation (DV) via cryptographic challenges: either **HTTP-01** (placing a specific token at `http://<domain>/.well-known/acme-challenge/...` to prove control of the web server) or **DNS-01** (publishing a specific `TXT` record at `_acme-challenge.<domain>` to prove control of DNS).
- **Go Deeper:** Wildcard certificates (`*.example.com`) require the **DNS-01** challenge because HTTP-01 only proves control of one specific host.
- **Likely Follow-Up:** What is the difference between DV, OV, and EV certificates? (DV verifies domain control only; OV/EV verify legal organization identity—though modern browsers removed the green EV address-bar badge.)
- **Common Trap:** Thinking EV certificates provide stronger encryption than free DV Let's Encrypt certificates.
</details>

<details>
<summary>6. [Intermediate] What is mTLS (Mutual TLS), and where is it commonly used?</summary>

- **Concise Answer (2–5 sentences):** In standard TLS, only the server presents a certificate. In **mTLS (Mutual TLS)**, the server also requests a client certificate (`CertificateRequest`) and verifies the client's chain and signature, providing strong cryptographic authentication for both sides.
- **Go Deeper:** mTLS is widely used in **service-to-service (microservice)** communication, Zero Trust device authentication, and B2B/open-banking APIs.
- **Likely Follow-Up:** Why do we rarely use mTLS for everyday consumer websites? (Managing and installing client certificates on billions of user browsers is a UX nightmare; passkeys/passwords + cookies are used instead.)
- **Common Trap:** Forgetting that an L7 load balancer terminating TLS must be explicitly configured to verify client certs (or pass client cert info) for mTLS.
</details>

<details>
<summary>7. [Advanced] Why did Certificate Pinning (HPKP) fall out of favor for public websites?</summary>

- **Concise Answer (2–5 sentences):** HTTP Public Key Pinning (HPKP) told browsers to reject any certificate for a domain unless it matched a pinned public key hash. If a company lost its backup key or forgot to update pins before an emergency cert rotation, they permanently bricked their own website for returning visitors until the pin TTL expired—so browsers removed HPKP in favor of **Certificate Transparency**.
- **Go Deeper:** Mobile apps occasionally still pin a **Root/Intermediate CA** (not a leaf cert) to prevent rogue corporate proxies from intercepting app traffic, though even that requires careful backup pins.
- **Likely Follow-Up:** What happens if you pin a *leaf* certificate inside a mobile app? (Every 90-day Let's Encrypt renewal breaks the app for users who haven't updated!)
- **Common Trap:** Pinning leaf certificates in mobile apps without backup pins.
</details>

<details>
<summary>8. [Advanced] How does Post-Quantum Cryptography (NIST FIPS 204 / ML-DSA) affect PKI and TLS?</summary>

- **Concise Answer (2–5 sentences):** Classical RSA and ECDSA signatures used in X.509 certificates will be vulnerable to future cryptographically relevant quantum computers (NIST IR 8547 designates them for deprecation after 2030 and disallowance after 2035). Migrating PKI to **ML-DSA (FIPS 204)** or **SLH-DSA (FIPS 205)** increases certificate chain sizes substantially (e.g., ML-DSA-65 has a 1,952 B public key and 3,309 B signature), requiring careful TLS handshake fragmentation and MTU testing.
- **Go Deeper:** Key exchange (**ML-KEM / FIPS 203**) is being deployed first (hybrid `X25519MLKEM768`) because "Harvest Now, Decrypt Later" threatens confidentiality today, whereas signatures only need to be secure at the *moment* of authentication.
- **Likely Follow-Up:** Why is key exchange more urgent to upgrade to PQC than certificate signatures? (Because attackers can record ECDHE traffic today and decrypt it in 10 years, whereas they cannot retroactively spoof a live TLS handshake in the past.)
- **Common Trap:** Assuming quantum computers only break symmetric encryption like AES-256 (AES-256 remains strong; it's RSA/ECC asymmetric crypto that breaks).
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A wildcard certificate has `SAN: *.api.example.com`. Which of the following hostnames will validate cleanly, and which will fail?
   - (a) `v1.api.example.com`
   - (b) `auth.v1.api.example.com`
   - (c) `api.example.com`
   - **Solution:**
     - **(a) `v1.api.example.com`:** **Valid** (matches one label `*`).
     - **(b) `auth.v1.api.example.com`:** **Fails** (wildcards only match a *single* subdomain label).
     - **(c) `api.example.com`:** **Fails** unless `api.example.com` is explicitly listed as a second entry in the `SAN` extension.

2. **Problem:** Your web server's TLS certificate expired at `00:00 UTC`. You renew it with ACME and reload Nginx, yet some API clients still fail with `unable to get local issuer certificate`. What did you likely configure wrong?
   - **Solution:** You configured Nginx with *only* the leaf certificate (`cert.pem`) instead of the full chain (`fullchain.pem` = leaf + intermediate CA), so clients without cached intermediates cannot build the chain to their Root CA trust store.

---

## 14. Further Reading
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555)
- [NIST Post-Quantum Cryptography Standards (FIPS 203, 204, 205 & IR 8547)](https://csrc.nist.gov/projects/post-quantum-cryptography)

---
**Navigation:** [Previous: VPNs & IPsec Overview](./01-vpn-and-ipsec-overview.md) | [Module Index](./README.md) | [Next: Common Network Attacks & Defences](./03-common-network-attacks-and-defences.md)
