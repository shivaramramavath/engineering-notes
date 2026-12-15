# Encryption at Rest & in Transit

> Protecting data across networks (**in transit**) and disks/backups (**at rest**) using **TLS 1.3** and **envelope encryption (KEK/DEK)**—without hitting cloud KMS rate limits at 100x scale.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`02-secrets-management-and-key-rotation.md`](./02-secrets-management-and-key-rotation.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Encryption in Transit:** Protecting bytes on the wire against eavesdropping and tampering using **TLS 1.3** (HTTPS, gRPC/TLS, mTLS, encrypted DB connections).
- **Encryption at Rest:** Protecting stored data on SSDs, object storage (S3), snapshots, and backups using **AES-256-GCM** (or ChaCha20-Poly1305) so stolen disks or leaked backups are unreadable.
- **Envelope Encryption:** A two-tier key hierarchy where a **Data Encryption Key (DEK)** encrypts the actual data locally at hardware speed, and a **Key Encryption Key (KEK)** inside a Hardware Security Module (HSM / Cloud KMS) encrypts only the tiny DEK.

---

## 2. Intuition & Mental Model
- **Direct KMS Encryption = Mailing Every Document to Fort Knox:** Secure, but Fort Knox can only stamp ~1,000 envelopes per second and charges per stamp.
- **Envelope Encryption = Locking a Briefcase (DEK) and Putting Only the Briefcase Key in the Vault (KEK):** You can lock/unlock millions of files per second locally in RAM using AES-NI, and only visit Fort Knox (KMS) once every 5 minutes to unwrap a fresh briefcase key.
- **Core Invariant:** **Plaintext data never leaves your memory to hit KMS; KMS only ever sees 32-byte DEKs.**

---

## 3. How It Works Inside
1. **In Transit (TLS 1.3):** Client and server perform a 1-RTT ECDHE key exchange (forward secrecy—compromise of the long-term cert key cannot decrypt past traffic), then stream data using **AEAD** (`AES-256-GCM` or `ChaCha20-Poly1305`).
2. **At Rest (Envelope Encryption):**
   - App asks KMS for `GenerateDataKey(KEK_id)` -> receives `(plaintext_DEK, encrypted_DEK)`.
   - App encrypts payload locally with `plaintext_DEK` (AES-256-GCM) and stores `(ciphertext, encrypted_DEK, KEK_version)` together.
   - App caches `plaintext_DEK` in memory for a bounded TTL / request count, then zeroes it out.
3. **Crypto-Shredding (GDPR "Right to be Forgotten"):** If each tenant/user has their own DEK (or KEK), deleting that key renders all their records across immutable backups and logs permanently unreadable.

```mermaid
flowchart LR
    APP[App Pod] -->|1. GenerateDataKey / Decrypt DEK| KMS[Cloud KMS / HSM]
    KMS -->|2. Plaintext DEK + Encrypted DEK| APP
    APP -->|3. Cache Plaintext DEK in RAM| CACHE[(DEK Cache 5m)]
    APP -->|4. AES-256-GCM Local Encrypt| PAYLOAD[Data + Encrypted DEK]
    PAYLOAD -->|5. Write| DB[(Storage / S3)]
```
*Legend: Step 1–2 = rare KMS RPC; Step 3–4 = nanosecond/microsecond local AES-NI encryption.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### KMS Quota Math: Uncached vs. Cached DEKs
Cloud KMS services enforce strict per-region API rate limits (typically **1,200–5,500 RPS** depending on operation/region).
- **Without DEK Caching (1 KMS call per request):**
  - At 1x (**100,000 RPS**): **100,000 KMS RPS** -> instant `ThrottlingException` (exceeds KMS quota by ~20x–80x!).
- **With DEK Caching (`300s` TTL per pod):**
  - 1x (**100 pods**): $100 / 300 = \mathbf{0.33\text{ KMS RPS}}$
  - 10x (**1,000 pods**): $1{,}000 / 300 = \mathbf{3.33\text{ KMS RPS}}$
  - 100x (**10,000 pods**): $10{,}000 / 300 = \mathbf{33.33\text{ KMS RPS}}$
- **Takeaway:** Caching DEKs in memory (with a max request cap, e.g., $2^{32}$ messages for AES-GCM nonce safety, and 5-minute TTL) reduces KMS traffic by **3,000,000x**!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | RPS / Scale | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 100k RPS | Negligible with AES-NI (~GB/s per core). | Storage-level encryption (EBS/S3 SSE-KMS) + TLS 1.3 at edge. |
| **10x (Spike)** | 1M RPS | Uncached per-row KMS calls throttle immediately; TLS termination CPU rises on non-KeepAlive traffic. | **DEK caching** (`aws-encryption-sdk` / Tink DataKey caching); HTTP/2 connection reuse. |
| **100x (Extreme)** | 10M RPS | Multi-tenant per-user DEK cache misses during a spike exceed KMS `Decrypt` quota. | **Regional KMS replicas** + **multi-region keys**; cache hot tenant DEKs in an encrypted in-memory LRU with jittered TTL; hardware TLS offload at edge. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **KMS Throttling Storm** | `429 / ThrottlingException` cascades into 500s across all writes/reads. | Per-request KMS `Encrypt`/`Decrypt` without local DEK caching. | Enable **local DEK caching** (TTL + max-bytes/messages limit) + exponential backoff with jitter. |
| **AES-GCM Nonce Reuse** | Catastrophic loss of confidentiality & integrity (authentication key recovery). | Reusing the same `(DEK, 96-bit IV/nonce)` across two encryptions (e.g., after VM snapshot rollback or random IV collision > $2^{32}$ msgs). | Rotate DEK well before $2^{32}$ encryptions, or use **AES-GCM-SIV** / **XChaCha20-Poly1305** (192-bit nonce). |
| **TLS Downgrade / Expired Cert** | Browsers/clients reject connections (`ERR_CERT_DATE_INVALID`). | Manual cert renewal missed or legacy TLS 1.0/1.1 still enabled. | Enforce **TLS 1.2+ / 1.3 only** and automate renewal via ACME / ACM / cert-manager. |
| **Cross-Region Failover KMS Lockout** | Failover region cannot decrypt data encrypted by primary region's KMS key. | Single-region KMS key used for replicated DB/S3 data. | Use **Multi-Region KMS Keys** or wrap each DEK with **both** primary and DR region KEKs. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Disk / Storage-Level (SSE-S3 / EBS)** | Zero app complexity; hardware-speed; transparent to queries. | Does not protect against SQL injection, DBA snooping, or compromised app memory. | Baseline compliance (PCI/SOC 2) for all disks & buckets. |
| **Application-Layer Envelope Encryption** | Protects PII even from DBAs, snapshots, and log leaks; enables per-tenant crypto-shredding. | Cannot run SQL `LIKE` / range queries on encrypted columns; key management in app/SDK. | Highly sensitive fields (SSNs, OAuth tokens, payment tokens). |
| **Blind Indexing / Deterministic Encryption** | Allows exact-match SQL `WHERE email_hash = ?` lookups on encrypted columns. | Leaks equality frequency (two users with same value have same hash). | Searching encrypted PII fields (`email`, `phone`) without decrypting the table. |

---

## 8. When to Use (and When NOT to Use)
- **Always enforce TLS 1.3 (or 1.2+)** for all external and internal traffic, and **storage-level encryption** for all disks/backups.
- **Add application-layer envelope encryption** for high-risk PII, credentials, and multi-tenant isolation.
- **Do NOT roll your own cryptography** (custom cipher modes, ECB mode, unauthenticated AES-CBC without HMAC); use **Google Tink** or **AWS Encryption SDK** with AEAD (`AES-256-GCM`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why doesn't Cloud KMS encrypt your 10 MB file directly?</summary>

- **Concise Answer:** KMS has small payload limits (typically 4 KB), high network latency (~1–10 ms), and strict API rate limits; instead, KMS encrypts a 32-byte DEK, and your app encrypts the 10 MB file locally.
- **Go Deeper:** This pattern is called **envelope encryption** and decouples data throughput (GB/s via local AES-NI) from key-management control (KMS/HSM).
- **Common Trap:** Calling `kms.Encrypt()` on every database row write, which hits KMS throttling at just a few thousand RPS.
</details>

<details>
<summary>2. [Intermediate] What is Forward Secrecy in TLS 1.3, and why does it matter?</summary>

- **Concise Answer:** Forward secrecy (via ephemeral ECDHE key exchange) ensures that even if a server's long-term private key is stolen later, an attacker who recorded past encrypted traffic **cannot** decrypt it.
- **Go Deeper:** TLS 1.3 removed static RSA key exchange entirely so every handshake has forward secrecy by default.
- **Common Trap:** Assuming TLS encryption alone protects recorded traffic if your static RSA private key is ever leaked.
</details>

<details>
<summary>3. [Intermediate] How do you implement GDPR "Right to be Forgotten" when data sits in immutable S3 backups and Kafka logs?</summary>

- **Concise Answer:** Use **crypto-shredding**: encrypt each user's PII with a user-specific DEK (or KEK), and delete that user's key upon deletion request—making all historical copies unreadable.
- **Go Deeper:** Store the user's key mapping in a fast, mutable key-store outside the immutable backups.
- **Common Trap:** Trying to rewrite 7 years of immutable Glacier/WORM backups to delete one user's rows.
</details>

<details>
<summary>4. [Advanced] Why is AES-GCM dangerous if you cache a single DEK forever?</summary>

- **Concise Answer:** AES-GCM uses a 96-bit nonce; if the same `(key, nonce)` pair is ever reused, an attacker can XOR ciphertexts and recover the GHASH authentication key, breaking both confidentiality and integrity.
- **Go Deeper:** With random 96-bit nonces, the birthday bound warns against encrypting more than ~$2^{32}$ messages (~4 billion) under one key. Envelope encryption SDKs enforce max message/byte limits per cached DEK.
- **Common Trap:** Ignoring nonce limits in high-throughput (100k+ RPS) streams where $2^{32}$ messages is reached in ~12 hours!
</details>

<details>
<summary>5. [Advanced] How do you search an encrypted `email` column in PostgreSQL without decrypting the whole table?</summary>

- **Concise Answer:** Store a **blind index** (`HMAC-SHA256(pepper, normalize(email))`) in an indexed column alongside the `AES-GCM` ciphertext.
- **Go Deeper:** Using HMAC with a secret server-side pepper prevents rainbow-table attacks on common email addresses if the database is dumped.
- **Common Trap:** Using plain `SHA-256(email)` without a secret pepper, which is trivially reversible for known/leaked email lists.
</details>

---

## 10. Further Reading
- [NIST SP 800-57 — Recommendation for Key Management](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final)
- [Google Tink — Envelope Encryption & AEAD](https://developers.google.com/tink)
- [AWS KMS Best Practices & Data Key Caching](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/data-key-caching.html)

---

**Navigation:** [Prev: 02 Secrets Management & Key Rotation](./02-secrets-management-and-key-rotation.md) | [Module Index](./README.md) | [Next: 04 Audit Logging & Compliance](./04-audit-logging-and-compliance.md)
