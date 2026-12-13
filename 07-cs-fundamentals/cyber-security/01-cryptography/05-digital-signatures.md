# Digital Signatures (RSA-PSS, ECDSA, Ed25519)

> **Summary:** A digital signature uses a signer's private key to bind an asymmetric cryptographic proof to a message hash, providing integrity, authenticity, and non-repudiation that anyone can verify with the signer's public key.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Asymmetric Encryption](./01-asymmetric-encryption-rsa-and-ecc.md), [MAC & HMAC](./04-mac-and-hmac.md) |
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
A **digital signature** is an asymmetric cryptographic mechanism consisting of three algorithms: key generation $(pk, sk)$, signing $\sigma = \text{Sign}(sk, m)$, and verification $\text{Verify}(pk, m, \sigma) \in \{\text{true}, \text{false}\}$. It simultaneously guarantees:
1. **Integrity:** Any modification to $m$ invalidates $\sigma$.
2. **Authenticity:** Only the holder of private key $sk$ could have produced $\sigma$.
3. **Non-Repudiation:** Because verifiers hold only the public key $pk$ (and cannot forge $\sigma$), the signer cannot plausibly deny having signed $m$ (assuming $sk$ was not compromised).

## 2. Why It Exists
Symmetric MACs (like HMAC) require every verifier to hold the exact same secret key as the signer—which breaks down when millions of browsers need to verify a website's identity, or when users verify an OS update without being able to forge updates themselves. Digital signatures separate the **signing capability** (private key) from the **verification capability** (public key).

## 3. Intuition & Analogy
Think of a notary's unique wax signet ring vs a shared secret password:
- A **MAC** is like a shared password between two friends; either friend could have written the note.
- A **digital signature** is like a tamper-evident holographic seal pressed by a unique ring that only the author owns, bonded to a fingerprint of the entire document. Anyone in the public can inspect the seal against the author's published reference pattern (**public key**), verify the document wasn't altered, and know only the ring owner could have stamped it.

## 4. How It Works
```mermaid
flowchart LR
    subgraph Sign ["Signing (Private Key)"]
        M1["Message (m)"] --> H1["Hash: h = H(m)"]
        H1 --> S1["Sign with Private Key (sk)"]
        S1 --> Sig["Signature (sigma)"]
    end
    subgraph Verify ["Verification (Public Key)"]
        M2["Received Message (m')"] --> H2["Hash: h' = H(m')"]
        Sig --> V["Verify(pk, h', sigma)"]
        H2 --> V
        V --> Res["Valid / Invalid"]
    end
```

1. **Hash-then-Sign Paradigm:**
   - Rather than signing a 100 MB binary directly, the signer first computes a compact cryptographic digest $h = H(m)$ (e.g., SHA-256 or SHA-512) and signs $h$.
2. **Modern Signature Algorithms:**
   - **RSA-PSS (Probabilistic Signature Scheme):** Modern RSA signature standard (required in TLS 1.3). Injects random salt into padding before applying the RSA private key, replacing older deterministic PKCS#1 v1.5 signatures.
   - **ECDSA (Elliptic Curve Digital Signature Algorithm):** Signs over NIST curves (e.g., P-256). **Critical hazard:** Requires a fresh, cryptographically random per-signature nonce $k$; reusing $k$ across two signatures leaks the private key $sk$ immediately.
   - **Ed25519 (EdDSA over Curve25519):** Modern Edwards-curve signature scheme. Derives $k$ **deterministically** from the private key and message hash (`RFC 8032`), completely eliminating ECDSA's nonce-reuse catastrophe while offering very fast signing and verification.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Hash-then-Sign** | Hashing an arbitrary-length message first and signing the fixed-size digest. |
| **Non-Repudiation** | Cryptographic assurance to a third party that only the private-key holder could have produced the signature. |
| **RSA-PSS** | Probabilistic Signature Scheme; modern randomized RSA signature padding standard. |
| **ECDSA** | Elliptic Curve Digital Signature Algorithm; widely used on P-256, sensitive to nonce $k$ quality. |
| **Ed25519** | Modern EdDSA signature scheme using deterministic nonces over Curve25519; fast and misuse-resistant. |

## 6. Worked Example / Numerical
**Why Reusing Nonce $k$ in ECDSA Leaks the Private Key $d$:**
In ECDSA, a signature $(r, s)$ on message hash $z$ uses a random nonce $k$ where $r = (k \cdot G)_x \bmod n$ and:
$$s \equiv k^{-1}(z + r \cdot d) \pmod n$$
Suppose a buggy RNG reuses the **same nonce $k$** for two different messages with hashes $z_1$ and $z_2$ (producing the **same $r$** in both signatures $(r, s_1)$ and $(r, s_2)$):
1. Subtracting the equations gives:
   $$s_1 - s_2 \equiv k^{-1}(z_1 - z_2) \pmod n \implies k \equiv \frac{z_1 - z_2}{s_1 - s_2} \pmod n$$
2. Once $k$ is recovered from public values $(z_1, z_2, s_1, s_2)$, the attacker immediately solves for the private key $d$:
   $$d \equiv \frac{s_1 \cdot k - z_1}{r} \pmod n$$
This exact flaw historically compromised real-world systems (such as the 2010 PlayStation 3 ECDSA signing key and certain Bitcoin wallets), which is why **Ed25519** (deterministic nonce) or **RFC 6979** (deterministic ECDSA) are strongly preferred.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Publicly verifiable without sharing secrets; provides non-repudiation; compact signatures (64 bytes for Ed25519 / ECDSA P-256).
- **Disadvantages:** Slower than symmetric MACs; does not encrypt the message; requires a trust mechanism (such as PKI) to bind a public key to a real-world identity; classical RSA/ECDSA/Ed25519 will be broken by Shor's algorithm (motivating FIPS 204 ML-DSA and FIPS 205 SLH-DSA).
- **Trade-Offs:**
  - **Ed25519 vs ECDSA:** Ed25519 is faster, simpler to implement in constant time, and eliminates RNG-failure key leaks; ECDSA (P-256) is sometimes required by legacy FIPS 140-2/3 hardware modules (HSMs).
  - **RSA-PSS vs Ed25519:** RSA-2048/3072 verification is very fast, but signing is slow and keys/signatures are 256–384 bytes vs 32/64 bytes for Ed25519.

## 8. Comparison Table
| Algorithm | Key Size (Public) | Signature Size | Signing Speed | Nonce / Misuse Resistance | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ed25519 (EdDSA)** | 32 B | 64 B | Very Fast | High (deterministic nonce) | **Recommended modern default** |
| **ECDSA (P-256)** | 64 B (33 B comp.) | 64 B | Fast | Low if RNG fails (use RFC 6979) | Widely supported (FIPS/TLS) |
| **RSA-PSS (2048/3072)** | 256 / 384 B | 256 / 384 B | Slow | High (randomized PSS) | Supported (TLS 1.3) |
| **ML-DSA-65 (FIPS 204)** | 1,952 B | 3,309 B | Fast | Deterministic/hedged | **Post-Quantum standard** |

## 9. Real-World Usage
- **TLS 1.3 Certificates & Handshake:** Servers sign the handshake transcript using RSA-PSS or ECDSA/Ed25519 to prove possession of their certificate's private key.
- **Software & Container Signing:** Linux `apt`/`rpm` packages, Git commits (`ssh-keygen` Ed25519), and Sigstore/Cosign sign artifacts to prevent supply-chain tampering (`A03:2025` / `A08:2025`).
- **JWT (`ES256`, `EdDSA`, `RS256`):** Identity providers (OAuth 2.0 / OIDC) sign ID tokens so any microservice can verify them using the provider's public JWKS endpoint.

## 10. Common Misconceptions
- **"Digital signatures encrypt the message."** False. Signatures only authenticate and integrity-check the message; the message itself remains readable unless separately encrypted.
- **"Signing is just encrypting the hash with the private key."** False for modern algorithms. ECDSA, Ed25519, and even RSA-PSS are dedicated signature algorithms—you cannot "decrypt" an ECDSA or Ed25519 signature to get the hash back.
- **"A valid signature proves the signer is trustworthy."** False. A valid signature only proves *whoever* holds the corresponding private key signed it. You still need **PKI / certificates** to bind that public key to a real identity.

## 11. Quick Revision
- Digital signatures use a **private key** to sign and a **public key** to verify.
- They provide **integrity**, **authenticity**, and **non-repudiation** (unlike HMAC).
- Real systems use **Hash-then-Sign** (hash the message first, then sign the digest).
- **Ed25519** uses deterministic nonces (RFC 8032), avoiding **ECDSA's** catastrophic nonce-reuse key leak.
- **RSA-PSS** is the modern RSA signature standard; avoid legacy PKCS#1 v1.5 for new designs.
- Classical signatures (RSA, ECDSA, Ed25519) will transition to **FIPS 204 (ML-DSA)** and **FIPS 205 (SLH-DSA)** per NIST IR 8547.
- **1-Minute Spoken Interview Answer:** "A digital signature uses an asymmetric private key to sign a cryptographic hash of a message, and the matching public key allows anyone to verify it. Unlike a symmetric HMAC, digital signatures provide non-repudiation because verifiers don't hold the signing key and cannot forge signatures. Modern protocols use Hash-then-Sign with schemes like Ed25519, ECDSA, or RSA-PSS. Ed25519 is generally preferred today because it derives its per-signature nonce deterministically, avoiding ECDSA's famous failure mode where reusing a random nonce immediately leaks the private key."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What security properties does a digital signature provide, and what does it NOT provide?</summary>

- **Concise Answer (2–5 sentences):** A digital signature provides **integrity** (detects tampering), **authenticity** (proves the private-key holder signed it), and **non-repudiation** (the signer cannot deny signing to a third party). It does **not** provide confidentiality—the message itself is not encrypted.
- **Go Deeper:** It also does not automatically prove *who* owns the public key; binding a public key to an identity requires a PKI certificate or trusted key directory.
- **Likely Follow-Up:** *How do you get both confidentiality and non-repudiation?* Sign the message first, then encrypt (or use authenticated encryption) for the recipient.
- **Common Trap:** Claiming digital signatures encrypt the payload.
</details>

<details>
<summary>2. [Basic] Why do we hash a message before signing it ("Hash-then-Sign")?</summary>

- **Concise Answer (2–5 sentences):** Asymmetric signing algorithms only operate on small fixed-size inputs (e.g., 256 bits) and are far too slow to process megabytes directly. Hashing the message first with SHA-256/SHA-512 reduces any arbitrary file to a compact, collision-resistant digest that can be signed quickly.
- **Go Deeper:** Hashing also breaks algebraic structure in schemes like RSA: without a hash/padding layer, textbook RSA signatures are existentially forgeable by multiplying signatures together.
- **Likely Follow-Up:** *What happens if the hash function is broken for collisions (like MD5 or SHA-1)?* An attacker can craft a benign document and a malicious document with the exact same hash, get the benign one signed, and transplant the signature onto the malicious one.
- **Common Trap:** Saying we hash "for extra encryption"; we hash for fixed-size compression and collision resistance.
</details>

<details>
<summary>3. [Basic] When should you choose a digital signature over an HMAC?</summary>

- **Concise Answer (2–5 sentences):** Choose a digital signature when the entity verifying the data should **not** be able to create valid tags itself, or when many untrusted third parties need to verify the data using a public key (e.g., TLS certificates, software updates, OIDC JWTs). Choose HMAC when a single trusted party or closed pair shares a secret.
- **Go Deeper:** For example, an OAuth Authorization Server signs JWTs with its private key (`ES256`/`EdDSA`), and dozens of downstream resource APIs verify them using the public JWKS without ever holding the signing key.
- **Likely Follow-Up:** *What is the performance trade-off?* HMAC is orders of magnitude faster than asymmetric signing and verification.
- **Common Trap:** Using asymmetric signatures between two tightly coupled internal services where HMAC-SHA256 is simpler and faster, or conversely using HMAC for public software distribution.
</details>

<details>
<summary>4. [Intermediate] Why is Ed25519 generally preferred over ECDSA today?</summary>

- **Concise Answer (2–5 sentences):** Ed25519 derives its per-signature nonce $k$ deterministically from the private key and message, completely eliminating ECDSA's fatal flaw where a weak RNG or repeated nonce leaks the private key. Ed25519 is also faster and designed for constant-time implementation.
- **Go Deeper:** While ECDSA can be made deterministic via RFC 6979, Ed25519 bakes deterministic nonces, cofactor-less subgroup safety, and simpler verification equations directly into the standard (RFC 8032).
- **Likely Follow-Up:** *Why do some enterprises still use ECDSA P-256?* Regulatory compliance (FIPS 140-2/3) and older HSMs historically supported NIST P-256 before Ed25519.
- **Common Trap:** Thinking Ed25519 requires a fresh random number during every `Sign()` call; only key generation needs a CSPRNG.
</details>

<details>
<summary>5. [Intermediate] What happens if an ECDSA implementation reuses the same random nonce $k$ twice?</summary>

- **Concise Answer (2–5 sentences):** Reusing the same nonce $k$ for two different messages produces the same $r$ value in both signatures. An attacker observing both signatures can solve two simple linear equations modulo $n$ to recover $k$ and immediately extract the signer's permanent private key $d$.
- **Go Deeper:** Even a partially predictable $k$ (e.g., biased by a few bits from a broken RNG) can leak the private key across multiple signatures via lattice reduction attacks.
- **Likely Follow-Up:** *How do you defend ECDSA if you must use it?* Use **RFC 6979** (deterministic $k$ derived via HMAC of the private key and message hash) or a CSPRNG.
- **Common Trap:** Thinking nonce reuse only compromises those two specific messages; it compromises the **entire private key** permanently.
</details>

<details>
<summary>6. [Intermediate] Why did TLS 1.3 mandate RSA-PSS over legacy PKCS#1 v1.5 signatures?</summary>

- **Concise Answer (2–5 sentences):** RSA-PSS injects a fresh random salt into its padding and comes with a tight security proof reducing signature forgery to the RSA problem. Legacy PKCS#1 v1.5 padding is deterministic, lacks a tight proof, and has historically suffered parser-implementation bugs (such as Bleichenbacher's `e=3` signature forgery).
- **Go Deeper:** In TLS 1.3 (RFC 8446), all RSA handshake signatures must use `rsa_pss_rsae_*` or `rsa_pss_pss_*` schemes.
- **Likely Follow-Up:** *Do you need a different certificate for RSA-PSS?* Usually no—standard `rsaEncryption` certificates can sign with RSA-PSS in TLS 1.3.
- **Common Trap:** Confusing RSA-PSS (for **signatures**) with RSA-OAEP (for **encryption**).
</details>

<details>
<summary>7. [Advanced] What are the NIST Post-Quantum Digital Signature standards (FIPS 204 & FIPS 205), and how do they compare?</summary>

- **Concise Answer (2–5 sentences):** **FIPS 204 (ML-DSA)**, based on Module-LWE lattices (Dilithium), is the primary general-purpose post-quantum signature standard (ML-DSA-65 has 1,952 B public keys and 3,309 B signatures). **FIPS 205 (SLH-DSA)**, based on stateless hash trees (SPHINCS+), serves as a conservative backup relying solely on hash-function security (`SHA2`/`SHAKE`).
- **Go Deeper:** SLH-DSA has tiny keys (~32–64 B) but much larger signatures (8 KB–50 KB) and slower signing, making it ideal for long-lived root CAs or firmware signing, while ML-DSA is suited for general TLS and high-volume signing.
- **Likely Follow-Up:** *Why have a hash-based backup (SLH-DSA)?* In case an unexpected mathematical breakthrough weakens structured lattice assumptions in the future.
- **Common Trap:** Assuming PQC signatures are the same size as 64-byte Ed25519 signatures; ML-DSA-65 signatures are ~50x larger (3,309 bytes).
</details>

<details>
<summary>8. [Advanced] Why does Sign-then-Encrypt vs Encrypt-then-Sign matter for multi-recipient messages?</summary>

- **Concise Answer (2–5 sentences):** If you **Encrypt-then-Sign** a message for Bob, Alice signs the ciphertext—meaning Bob can strip Alice's signature and re-sign the ciphertext as his own (surreptitious forwarding), or an attacker can swap the outer signature without knowing the plaintext. **Sign-then-Encrypt** binds Alice's identity to the plaintext, and including the recipient's identity inside the signed payload prevents forwarding confusion.
- **Go Deeper:** Even better, modern protocols like TLS and Signal bind both parties' identities and ephemeral keys into the authenticated transcript or use signcryption.
- **Likely Follow-Up:** *Is there a case where Sign-then-Encrypt fails?* If Bob decrypts Alice's signed message and forwards the signed plaintext to Charlie, Charlie sees Alice's valid signature—so if Alice wants deniability (like in Signal), she avoids long-term non-repudiable signatures on chat messages and uses MACs/deniable auth instead.
- **Common Trap:** Treating signing and encryption order as arbitrary without considering recipient binding.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You are designing a CI/CD artifact-signing pipeline for container images. Compare **HMAC-SHA256** vs **Ed25519** for verifying images across customer Kubernetes clusters.
- **Solution:** Choose **Ed25519** (a digital signature). With HMAC-SHA256, every customer cluster would need the shared secret key—meaning any compromised cluster could **forge** signed malicious container images. With Ed25519, only the CI/CD KMS holds the private key, and customer clusters verify images using the public key (64-byte signatures, fast verification).

**Problem 2:** An audit of an embedded device reveals it signs firmware updates using ECDSA P-256 with a hardcoded constant $k = 42$ because the bootloader lacked a hardware RNG. What is the severity and impact?
- **Solution:** **Critical severity.** Because $k$ is constant across two different firmware hashes $z_1$ and $z_2$, anyone who obtains two signed firmware images can algebraically compute $k$ and extract the permanent ECDSA private signing key $d$, allowing them to sign arbitrary malicious firmware. Fix by migrating to **Ed25519** (deterministic nonce) or **RFC 6979** deterministic ECDSA.

## 14. Further Reading
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA / Ed25519)](https://datatracker.ietf.org/doc/html/rfc8032)
- [NIST FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/publications/detail/fips/186/5/final)
- [NIST FIPS 204 (ML-DSA) & FIPS 205 (SLH-DSA)](https://csrc.nist.gov/projects/post-quantum-cryptography)

---
**Navigation:** [Previous: MAC and HMAC](./04-mac-and-hmac.md) | [Module Index](./README.md) | [Next: PKI and Digital Certificates](./06-pki-and-certificates.md)
