# Cryptographic Failures (OWASP A04:2025)

> **Summary:** Cryptographic Failures (`A04:2025` in the OWASP Top 10:2025) occur when sensitive data is exposed or tampered with due to missing encryption, deprecated algorithms, weak key management, or broken implementation practices.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Symmetric Encryption](./00-symmetric-encryption-and-modes.md), [Password Storage](./07-password-storage.md), [Randomness](./08-randomness.md) |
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
**Cryptographic Failures**—ranked **#4 (`A04:2025`)** in the **OWASP Top 10:2025**—is the category of vulnerabilities involving the failure to properly protect sensitive data (passwords, PII, payment data, tokens, health records) both **in transit** and **at rest**. Rather than mathematical breaks in AES-256 or SHA-256, nearly all real-world cryptographic failures stem from engineering mistakes: transmitting plaintext over HTTP, using broken algorithms (MD5, SHA-1, RC4, DES/3DES), misusing modes (ECB, unauthenticated CBC), hardcoding keys, reusing nonces, or using non-cryptographic PRNGs.

## 2. Why It Exists
Modern cryptography provides rock-solid building blocks, yet applications still leak millions of records every year because developers treat cryptography like an opaque black box—copy-pasting legacy snippets (`AES/ECB/PKCS5Padding`), committing API/encryption keys to Git, disabling TLS certificate validation (`verify=False`), or storing passwords with unsalted MD5. Categorizing these failure patterns helps engineers systematically audit and prevent them.

## 3. Intuition & Analogy
Imagine building a bank vault with a 2-foot-thick titanium door (**AES-256**), but:
- Leaving the key taped to the front porch (**hardcoded key in source code**),
- Shipping cash across town in an open-top pickup truck (**unencrypted HTTP**), or
- Using a cardboard padlock on the side entrance (**MD5 / ECB mode**).
Attackers don't saw through the titanium door—they walk through the weakest misconfiguration.

## 4. How It Works
```mermaid
flowchart TD
    Root["Cryptographic Failure (OWASP A04:2025)"] --> Transit["In-Transit Failures (Plaintext HTTP, TLS 1.0/1.1, Disabled Cert Check)"]
    Root --> Rest["At-Rest Failures (Plaintext DB, Fast/Unsalted Password Hashes)"]
    Root --> Algo["Weak Algorithms & Modes (MD5, SHA-1, RC4, 3DES, AES-ECB)"]
    Root --> Keys["Key & RNG Failures (Hardcoded Secrets, Nonce Reuse, Math.random)"]
    Root --> Side["Implementation Side-Channels (Padding Oracles, Non-Constant-Time)"]
```

**Defensive Mapping (Failure Pattern $\rightarrow$ Prevention):**
1. **Cleartext Transmission:** Enforce **HTTPS (TLS 1.3 / 1.2)** everywhere, enable **HSTS** (`Strict-Transport-Security`), and never disable certificate verification in HTTP clients.
2. **Weak / Deprecated Algorithms:** Ban MD5, SHA-1, DES, 3DES, RC4, and RSA-1024. Use **AES-GCM / ChaCha20-Poly1305**, **SHA-256 / SHA-3**, and **ECDHE + Ed25519 / ECDSA**.
3. **Insecure Modes & Nonce Reuse:** Never use **ECB** or unauthenticated **CBC**; use **AEAD** with strictly unique nonces per key.
4. **Weak Password Storage:** Never store plaintext or fast hashes; use **Argon2id** with unique per-user salts.
5. **Hardcoded Keys & Weak RNG:** Store keys in KMS/HSM/secrets managers (never in Git), rotate keys periodically, and generate all keys/tokens/salts from a **CSPRNG**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **OWASP A04:2025** | Cryptographic Failures category in the OWASP Top 10:2025 standard. |
| **Data Classification** | Identifying which data is sensitive (PII, credentials, tokens, payment) so appropriate encryption/hashing controls are applied. |
| **Downgrade Attack** | Forcing a client and server to negotiate an older, weaker protocol (e.g., TLS 1.0 or export ciphers) instead of TLS 1.3. |
| **Side-Channel Leak** | Information leaked through timing, error messages (padding oracles), or cache behavior rather than breaking the cipher mathematically. |
| **Secrets Sprawl** | Encryption keys, DB credentials, or JWT secrets accidentally committed to source control, logs, or CI/CD artifacts. |

## 6. Worked Example / Numerical
**Case Study Audit — Identifying 4 `A04:2025` Failures in a Legacy Config:**
Suppose an internal service uses the following (illustrative) configuration:
1. `cipher = "AES/ECB/PKCS5Padding"` $\rightarrow$ **Failure:** ECB leaks plaintext block patterns and lacks integrity. **Fix:** `AES-256-GCM` (AEAD).
2. `key = "MySuperSecretKey1234"` (committed in `config.py`) $\rightarrow$ **Failure:** Hardcoded low-entropy key in Git. **Fix:** 256-bit CSPRNG key managed via KMS/Vault.
3. `password_hash = md5(password)` $\rightarrow$ **Failure:** Unsalted fast broken hash. **Fix:** `Argon2id` with 128-bit random salt.
4. `requests.get(url, verify=False)` $\rightarrow$ **Failure:** Disables X.509 certificate validation, allowing trivial MitM interception despite HTTPS. **Fix:** Keep `verify=True` and install the internal CA root if needed.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of Systematic `A04:2025` Audits:** Eliminates the most common root causes of data breaches using standard, off-the-shelf primitives (TLS 1.3, AEAD, Argon2id, KMS).
- **Disadvantages / Operational Friction:** Strict TLS and KMS enforcement requires certificate automation (ACME), secret rotation tooling, and careful migration of legacy clients.
- **Trade-Offs:**
  - **Application-Layer Encryption vs Disk/DB TDE:** Transparent Data Encryption (TDE) protects against stolen physical drives, **not** against SQL injection or compromised DB admins. Truly sensitive fields (SSNs, OAuth refresh tokens) benefit from **envelope encryption** at the application layer using KMS.
  - **Custom Crypto vs High-Level Libraries:** Using low-level primitives (`EVP_EncryptInit`) invites nonce/padding mistakes; high-level misuse-resistant libraries (`libsodium`, `Tink`, `Fernet`) trade minor flexibility for massive safety gains.

## 8. Comparison Table
| Cryptographic Failure | Risk / Impact | Root Cause | Defensive Fix |
| :--- | :--- | :--- | :--- |
| **ECB Mode** | Pattern leakage, block swapping | Deterministic block encryption | Use **AES-GCM** or **ChaCha20-Poly1305** |
| **Nonce Reuse (GCM/CTR)** | Plaintext recovery ($P_1 \oplus P_2$), tag forgery | Static IV or weak RNG | Counter-based nonces or **XChaCha20-Poly1305** |
| **Unauthenticated CBC** | Bit-flipping & padding oracles | Missing MAC / MAC-then-Encrypt | Switch to **AEAD** |
| **Fast / Unsalted Password Hash** | Instant GPU cracking of leaked DB | `MD5`/`SHA-256` used for passwords | **Argon2id** + per-user salt |
| **Disabled TLS Cert Check** | Active MitM interception | `verify=False` left from dev/testing | Enforce strict cert & hostname verification |
| **Hardcoded Keys in Repo** | Anyone with repo/CI access decrypts data | Secrets committed to Git | KMS / Vault + secret scanning in CI |

## 9. Real-World Usage
- **Automated Secret Scanning (GitHub Secret Scanning, Gitleaks, TruffleHog):** Blocks accidental commits of private keys and API tokens before they reach repositories.
- **SAST Rules (Semgrep / CodeQL):** Flag `ECB`, `MD5`, `SHA-1`, `Math.random()`, and `verify=False` automatically in CI/CD pipelines.
- **TLS Policy Enforcement (Mozilla SSL Configuration Generator):** Standardizes server configs on TLS 1.3 / modern TLS 1.2 AEAD + ECDHE suites.

## 10. Common Misconceptions
- **"Base64 encoding protects sensitive tokens or URLs."** False. Base64 is an encoding, not encryption—anyone can decode it instantly with zero key.
- **"Our database has Disk Encryption (TDE), so our columns are safe from SQL injection."** False. TDE only encrypts bytes on physical storage; the running DB engine transparently decrypts data for every SQL query.
- **"SSL/TLS 1.0 or 1.1 is 'good enough' because it's encrypted."** False. TLS 1.0/1.1 are formally deprecated (RFC 8996) due to BEAST/POODLE/weak cipher risks and fail compliance audits.

## 11. Quick Revision
- **OWASP A04:2025 (Cryptographic Failures)** covers missing encryption, weak algorithms, bad modes, and broken key management.
- **In transit:** Enforce TLS 1.3 (or modern TLS 1.2 AEAD + ECDHE), HSTS, and strict certificate validation.
- **At rest:** Use **AES-GCM / ChaCha20-Poly1305** for data, **Argon2id** for passwords, and **KMS/HSM** for keys.
- **Never** roll your own crypto, use ECB, reuse nonces, hardcode keys, or use `Math.random()` for secrets.
- Remember **Encoding (Base64) $\neq$ Hashing (SHA-256) $\neq$ Encryption (AES-GCM)**.
- **1-Minute Spoken Interview Answer:** "OWASP A04:2025, Cryptographic Failures, happens not because attackers break AES-256 mathematically, but because systems misconfigure or misuse cryptography. The most common failures are transmitting data over unencrypted HTTP or disabling TLS certificate validation, using deprecated primitives like MD5, SHA-1, or AES-ECB, reusing nonces in GCM/CTR, storing passwords with fast hashes instead of Argon2id, hardcoding keys in source code, and using non-cryptographic PRNGs like `Math.random()`. Preventing A04:2025 means enforcing TLS 1.3, using high-level AEAD libraries, managing keys in a KMS, and automating SAST and secret scanning in CI."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between encoding, hashing, and encryption?</summary>

- **Concise Answer (2–5 sentences):** **Encoding** (like Base64 or URL-encoding) is a reversible, keyless format conversion that provides zero security. **Hashing** (like SHA-256) is a one-way, keyless transformation used for integrity fingerprints and cannot be reversed. **Encryption** (like AES-GCM) is a two-way, keyed transformation that protects confidentiality so only key holders can decrypt.
- **Go Deeper:** Mixing these up is a classic root cause of `A04:2025`—for example, Base64-encoding an ID and treating it as "encrypted," or trying to "decrypt" a password hash.
- **Likely Follow-Up:** *Which one should you use for user passwords?* Neither encoding nor encryption—use a slow, salted, memory-hard **hashing** KDF (Argon2id).
- **Common Trap:** Calling Base64 or JWT payload encoding "encryption." Standard signed JWTs (`JWS`) are only Base64url-encoded and signed, so anyone can read their claims!
</details>

<details>
<summary>2. [Basic] Why is disabling TLS certificate verification (`verify=False` / `InsecureSkipVerify: true`) a critical vulnerability?</summary>

- **Concise Answer (2–5 sentences):** Encryption without authentication does not stop an active Machine-in-the-Middle (MitM) attacker. If a client skips certificate validation, an attacker on the network can present any self-signed certificate, intercept the TLS connection, and read or modify all traffic in plaintext.
- **Go Deeper:** Developers often add `verify=False` during local testing with self-signed certs and accidentally ship it to production.
- **Likely Follow-Up:** *How should you handle internal services with private CAs?* Distribute and pin/trust the internal Root CA certificate in the client's trust bundle rather than disabling verification.
- **Common Trap:** Thinking "the traffic is still encrypted with TLS, so it's fine." Encryption to an unverified attacker key gives zero confidentiality.
</details>

<details>
<summary>3. [Basic] Does Database Transparent Data Encryption (TDE) protect against SQL injection or compromised application credentials?</summary>

- **Concise Answer (2–5 sentences):** No. TDE encrypts database files on disk at the storage layer, protecting against stolen hard drives or raw backup media. However, the database server automatically decrypts pages in memory for any authenticated query, so an attacker exploiting SQL injection or stolen DB credentials still receives plaintext data.
- **Go Deeper:** To protect highly sensitive columns (like SSNs or third-party API secrets) even from DB dumps or read-only SQLi, use **application-layer envelope encryption** where the DB only sees ciphertext and the KMS key lives outside the DB.
- **Likely Follow-Up:** *What is the trade-off of application-layer column encryption?* You lose standard SQL `LIKE`/range queries on encrypted columns (unless using blind indexes via HMAC for exact-match lookups).
- **Common Trap:** Checking off "data at rest is encrypted" via TDE/EBS encryption and assuming application-layer threats are mitigated.
</details>

<details>
<summary>4. [Intermediate] What are the top cryptographic red flags you look for during a code review?</summary>

- **Concise Answer (2–5 sentences):** I look for: (1) hardcoded keys, secrets, or static IVs; (2) weak algorithms (`MD5`, `SHA1`, `DES`, `3DES`, `RC4`) or `ECB` / unauthenticated `CBC` modes; (3) fast hashes used for passwords instead of `Argon2id`/`bcrypt`; (4) non-crypto PRNGs (`Math.random()`, `random`) used for tokens or keys; and (5) disabled TLS cert verification or non-constant-time MAC comparisons (`==`).
- **Go Deeper:** I also check for **missing key rotation** mechanisms and **missing AAD/replay checks** in custom token formats.
- **Likely Follow-Up:** *How do you catch these automatically?* SAST rules (Semgrep/CodeQL) + pre-commit/CI secret scanning (Gitleaks).
- **Common Trap:** Reviewing only the cipher name (`AES`) while ignoring the mode (`ECB`), IV handling (static `0x00...`), or key storage (committed in `.env`).
</details>

<details>
<summary>5. [Intermediate] Why is "rolling your own cryptography" almost always an anti-pattern?</summary>

- **Concise Answer (2–5 sentences):** Even if individual primitives like AES and SHA-256 are strong, composing them safely requires avoiding subtle pitfalls: padding oracles, nonce collisions, length extension attacks, timing side-channels, and key-reuse interactions. Standard, peer-reviewed high-level libraries (such as `libsodium`, Tink, or TLS 1.3) handle these invariants in constant time.
- **Go Deeper:** "Don't roll your own crypto" applies both to inventing new ciphers *and* to stitching primitives together manually (e.g., custom Encrypt-then-MAC or custom token signing).
- **Likely Follow-Up:** *What should you use when you need simple symmetric encryption in Python or JS?* Use `libsodium` (`crypto_aead_xchacha20poly1305_ietf_encrypt`) or `cryptography` AES-GCM / Tink rather than raw block primitives.
- **Common Trap:** Thinking `AES-CBC + custom XOR obfuscation` adds security; it usually introduces bugs.
</details>

<details>
<summary>6. [Intermediate] How can an application suffer a timing side-channel even when using strong encryption or HMAC?</summary>

- **Concise Answer (2–5 sentences):** If verification logic short-circuits on the first mismatched byte (`==`), returns early when padding is invalid, or skips password hashing when a username doesn't exist, response latency leaks information about secrets or account existence. Defense requires constant-time byte comparisons and uniform execution paths.
- **Go Deeper:** Cache-timing attacks can also leak secret table indices in software AES implementations if hardware AES-NI isn't used—another reason to prefer ChaCha20-Poly1305 or hardware-accelerated AES-GCM.
- **Likely Follow-Up:** *Is timing jitter on the internet too noisy to exploit?* No—attackers can average thousands of samples or measure over low-jitter local/cloud networks (same-datacenter).
- **Common Trap:** Assuming side-channels are purely theoretical academic attacks.
</details>

<details>
<summary>7. [Advanced] How do you implement searchable exact-match lookups on encrypted database columns without exposing plaintext?</summary>

- **Concise Answer (2–5 sentences):** Use a **blind index**: store the AEAD-encrypted value in one column (using a random nonce so identical plaintexts look different) and store a truncated **HMAC-SHA256** of the normalized plaintext (keyed with a *separate* secret key) in an indexed lookup column. Queries compute the HMAC of the search term and look up the blind index, then decrypt the matching row.
- **Go Deeper:** Keep the blind-index key separate from the encryption key, and be aware that low-entropy fields (like gender or US states) shouldn't use blind indexes because frequency analysis reveals distributions.
- **Likely Follow-Up:** *Why not just use deterministic AES-ECB for the lookup?* Deterministic encryption leaks equality directly in the ciphertext column itself and lacks integrity; a keyed blind index separates the lookup token from the encrypted payload.
- **Common Trap:** Using the same key for both AEAD encryption and the blind-index HMAC.
</details>

<details>
<summary>8. [Advanced] Why did OWASP promote "Cryptographic Failures" (formerly "Sensitive Data Exposure") in its Top 10?</summary>

- **Concise Answer (2–5 sentences):** Previously named "Sensitive Data Exposure," the category described a broad *symptom* rather than a root cause. Renaming it to **Cryptographic Failures** (`A02:2021` $\rightarrow$ `A04:2025`) focuses engineering teams directly on the specific cryptographic root causes—missing TLS, weak ciphers, broken key management, and improper hashing—that lead to data exposure.
- **Go Deeper:** In OWASP Top 10:2025, `A04:2025` sits alongside `A01:2025` Broken Access Control, `A02:2025` Security Misconfiguration, and `A03:2025` Software Supply Chain Failures.
- **Likely Follow-Up:** *How do you prioritize `A04:2025` fixes in a legacy codebase?* First fix **cleartext secrets/keys in Git** and **disabled TLS verification**, then upgrade **password hashing to Argon2id**, then migrate **ECB/CBC/MD5** to AEAD/SHA-256.
- **Common Trap:** Confusing `A04:2025` (cryptographic failures) with `A01:2025` (Broken Access Control—e.g., an IDOR where data is encrypted properly on disk/in transit, but the API serves it to the wrong authenticated user).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A mobile app stores user session tokens in local storage encrypted with `AES-128-ECB` using a hardcoded key `"0123456789abcdef"` inside the app binary. Identify three distinct `A04:2025` failures and how to fix them.
- **Solution:**
  1. **Hardcoded key in client binary:** Anyone can reverse-engineer the app and extract the key. Fix: Use OS-backed secure storage (**iOS Keychain / Android Keystore**) with hardware-backed keys.
  2. **ECB mode:** Leaks patterns and lacks integrity. Fix: Use **AES-GCM** or **ChaCha20-Poly1305** with a unique nonce.
  3. **Client-side token encryption without server binding:** Even better, keep session tokens opaque, CSPRNG-generated, short-lived, and stored securely in OS Keychain / `HttpOnly` `Secure` cookies.

**Problem 2:** An API sends `Base64(JSON.stringify({ userId: 42, role: "admin" }))` in a cookie and verifies nothing else. Is this a Cryptographic Failure (`A04:2025`) or Broken Access Control (`A01:2025`)—or both?
- **Solution:** **Both.** Using Base64 encoding without an HMAC/signature or encryption is a **Cryptographic Failure** (confusing encoding with authentication/encryption), which directly enables **Broken Access Control** (`A01:2025`) because any user can decode, change `role` to `"admin"`, and re-encode it. Fix by using server-side sessions or a properly signed/encrypted token (e.g., HMAC-SHA256 / EdDSA / AEAD).

## 14. Further Reading
- [OWASP Top 10:2025 — A04:2025 Cryptographic Failures](https://owasp.org/Top10/)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [NIST SP 800-175B Rev. 1: Guideline for Using Cryptographic Standards in the Federal Government](https://csrc.nist.gov/publications/detail/sp/800-175b/rev-1/final)

---
**Navigation:** [Previous: Randomness & CSPRNGs](./08-randomness.md) | [Module Index](./README.md) | [Next: Post-Quantum Cryptography Overview](./10-post-quantum-overview.md)
