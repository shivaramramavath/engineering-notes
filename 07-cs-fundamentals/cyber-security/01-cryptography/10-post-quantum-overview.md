# Post-Quantum Cryptography (PQC) Overview

> **Summary:** Post-Quantum Cryptography (PQC) replaces quantum-vulnerable public-key algorithms (RSA, DH, ECC) with quantum-resistant standards—NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA)—ahead of NIST IR 8547's 2030 deprecation and 2035 disallowance timeline.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Advanced |
| **Prerequisites** | [Asymmetric Encryption](./01-asymmetric-encryption-rsa-and-ecc.md), [Key Exchange](./02-key-exchange.md), [Digital Signatures](./05-digital-signatures.md) |
| **Interview Importance** | Editorial judgement: Advanced |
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
**Post-Quantum Cryptography (PQC)** consists of classical cryptographic algorithms—running on ordinary CPUs and existing networks—that are mathematically designed to resist attacks by both classical computers and future **Cryptographically Relevant Quantum Computers (CRQCs)**. In August 2024, NIST finalized its first three PQC standards:
- **FIPS 203 (ML-KEM):** Module-Lattice-Based Key-Encapsulation Mechanism (replaces RSA/ECDH key exchange).
- **FIPS 204 (ML-DSA):** Module-Lattice-Based Digital Signature Algorithm (replaces RSA/ECDSA signatures).
- **FIPS 205 (SLH-DSA):** Stateless Hash-Based Digital Signature Algorithm (`SHA2`/`SHAKE` backup signature standard).

## 2. Why It Exists
Two quantum algorithms threaten classical cryptography differently:
1. **Shor's Algorithm (Catastrophic for Public-Key Crypto):** Solves integer factorization and discrete logarithms in polynomial time—completely breaking **RSA, DH, ECDH, ECDSA, and Ed25519**.
2. **Grover's Algorithm (Quadratic Speedup for Symmetric/Hash):** Searches an unstructured $N$-item space in $\sqrt{N}$ steps—halving effective symmetric key bits (AES-128 drops to 64-bit quantum work, while **AES-256** retains **128-bit** quantum security; **SHA-256/SHA-3** remain strong).

Even though large-scale CRQCs do not yet exist, adversaries can execute **"Harvest Now, Decrypt Later" (HNDL)** attacks: recording encrypted TLS/VPN traffic today and decrypting it once a CRQC arrives. To counter this, **NIST IR 8547** designates classical public-key algorithms (RSA/ECC) for **deprecation after 2030** and **disallowance after 2035**.

## 3. Intuition & Analogy
Imagine a locked safe whose combination relies on factoring a giant number (**RSA**). A classical computer tries combinations slowly, whereas a quantum computer using Shor's algorithm has a "harmonic tuning fork" that resonates directly with the prime factors and pops the lock open. **Lattice-based PQC (ML-KEM / ML-DSA)** changes the lock to finding the shortest vector inside a noisy 500+ dimensional crystal grid—a problem where quantum interference gives no known shortcut.

## 4. How It Works
```mermaid
flowchart LR
    subgraph Classical ["Classical (Broken by Shor)"]
        R["RSA / ECDHE / ECDSA"]
    end
    subgraph PQC ["NIST PQC Standards (Quantum-Resistant)"]
        KEM["FIPS 203: ML-KEM (Key Encapsulation)"]
        DSA["FIPS 204: ML-DSA (Primary Signatures)"]
        SLH["FIPS 205: SLH-DSA (Hash-Based Backup Signatures)"]
    end
    subgraph Hybrid ["Near-Term Deployment (TLS 1.3)"]
        HYB["Hybrid Key Exchange: X25519 + ML-KEM-768"]
    end
    Classical -->|NIST IR 8547: Deprecate >2030, Disallow >2035| PQC
    PQC --> Hybrid
```

1. **ML-KEM (FIPS 203 — formerly CRYSTALS-Kyber):**
   - Based on the **Module Learning With Errors (MLWE)** problem.
   - Works as a **KEM** (not Diffie-Hellman): Alice generates an ephemeral ML-KEM key pair $(pk, sk)$ and sends $pk$. Bob runs `Encapsulate(pk)` to produce a shared secret $K$ and ciphertext $ct$, returning $ct$. Alice runs `Decapsulate(sk, ct)` to recover $K$.
   - **ML-KEM-768** (default Category 3 / ~192-bit classical equivalent): **1,184-byte** public key, **1,088-byte** ciphertext, **32-byte** shared secret.
2. **ML-DSA (FIPS 204 — formerly CRYSTALS-Dilithium):**
   - Based on Module-LWE / Module-SIS lattices.
   - **ML-DSA-65** (default Category 3): **1,952-byte** public key, **3,309-byte** signature.
3. **SLH-DSA (FIPS 205 — formerly SPHINCS+):**
   - Relies **only** on hash-function security (`SHA2` or `SHAKE`), providing a conservative fallback if lattice math is ever weakened. Tiny public keys (32–64 B), large signatures (~8–50 KB).
4. **Hybrid Key Exchange (`X25519MLKEM768`):**
   - Combines classical X25519 and ML-KEM-768 shared secrets via HKDF so security holds as long as *at least one* of the two remains unbroken.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Shor's Algorithm** | Quantum algorithm breaking RSA, DH, and ECC in polynomial time. |
| **Grover's Algorithm** | Quantum search algorithm providing a quadratic ($\sqrt{N}$) speedup, halving symmetric key strength. |
| **Harvest Now, Decrypt Later** | Threat model where adversaries record encrypted data today to decrypt with a future quantum computer. |
| **FIPS 203 (ML-KEM)** | NIST standard for lattice-based Key Encapsulation (replaces ECDH/RSA key exchange). |
| **FIPS 204 (ML-DSA)** | NIST standard for lattice-based Digital Signatures (replaces ECDSA/RSA signatures). |
| **FIPS 205 (SLH-DSA)** | NIST standard for stateless hash-based signatures (`SHA2`/`SHAKE`). |
| **NIST IR 8547** | NIST transition roadmap deprecating classical RSA/ECC after 2030 and disallowing them after 2035. |

## 6. Worked Example / Numerical
**TLS 1.3 Handshake Size Impact (Classical vs Hybrid ML-KEM-768):**
Compare key-share sizes sent in TLS 1.3 `ClientHello` / `ServerHello`:
- **Classical X25519 only:**
  - Client `KeyShare`: **32 bytes**
  - Server `KeyShare`: **32 bytes**
  - Total key-exchange payload: **64 bytes**
- **Hybrid `X25519MLKEM768` (Chrome / Cloudflare / OpenSSL):**
  - Client `KeyShare` = X25519 (32 B) + ML-KEM-768 public key (1,184 B) = **1,216 bytes**
  - Server `KeyShare` = X25519 (32 B) + ML-KEM-768 ciphertext (1,088 B) = **1,120 bytes**
  - Total key-exchange payload: **2,336 bytes** (~36x larger than X25519 alone, yet still fits comfortably within ~2 TCP packets / initial congestion window!).

**Grover's Algorithm Impact on Symmetric Keys:**
- AES-128: $2^{128} \xrightarrow{\text{Grover}} 2^{64}$ quantum work (marginally low).
- **AES-256:** $2^{256} \xrightarrow{\text{Grover}} 2^{128}$ quantum work (**strong**).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Protects long-lived secrets against Harvest Now, Decrypt Later today; ML-KEM and ML-DSA are surprisingly **fast** on modern CPUs (often faster than RSA-2048/ECDSA in software).
- **Disadvantages:** Much larger public keys and signatures than ECC (e.g., ML-DSA-65 signatures are 3,309 B vs 64 B for Ed25519), increasing TLS certificate-chain sizes and UDP fragmentation risk in DNSSEC/IKEv2.
- **Trade-Offs:**
  - **Key Exchange Urgency vs Signature Urgency:** Key exchange (ML-KEM) is urgent **now** because of Harvest Now, Decrypt Later. Signatures (ML-DSA) cannot be retroactively forged on past connections—only future impersonation matters once a CRQC exists—though long-lived root CAs and firmware need early migration.
  - **Crypto-Agility:** Designing systems so algorithms, key sizes, and certificates can be swapped via configuration without rewriting application logic.

## 8. Comparison Table
| Standard / Algorithm | Type | Replaces | Default Param | Public Key Size | Ciphertext / Sig Size |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **X25519** (Classical) | Key Exchange | — | Curve25519 | 32 B | 32 B |
| **FIPS 203 (ML-KEM)** | Key Encapsulation | ECDH / RSA-KE | `ML-KEM-768` | **1,184 B** | **1,088 B** (ct) |
| **Ed25519** (Classical) | Signature | — | Curve25519 | 32 B | 64 B (sig) |
| **FIPS 204 (ML-DSA)** | Signature | ECDSA / RSA-PSS | `ML-DSA-65` | **1,952 B** | **3,309 B** (sig) |
| **FIPS 205 (SLH-DSA)** | Hash Signature | Backup / Root CA | `SLH-DSA-SHA2-128s` | 32 B | 7,856 B (sig) |

## 9. Real-World Usage
- **Chrome, Firefox, Edge, Cloudflare, AWS KMS, and OpenSSL 3.5+:** Already deploy **hybrid `X25519MLKEM768`** in TLS 1.3 to protect web traffic against Harvest Now, Decrypt Later.
- **Signal & Apple iMessage (PQ3):** Upgraded end-to-end encrypted messaging to hybrid post-quantum key agreement + ratcheting.
- **Enterprise PQC Inventory (NIST IR 8547):** Organizations are cataloging where RSA/ECC lives (TLS, SSH, code signing, JWTs, HSMs) to meet the **2030 deprecation / 2035 disallowance** milestones.

## 10. Common Misconceptions
- **"Quantum computers will break AES-256 and SHA-256."** False. Shor's algorithm only breaks number-theoretic public-key crypto (RSA, DH, ECC). Grover's algorithm only halves symmetric key strength, leaving **AES-256** and **SHA-256/SHA-3** secure.
- **"Post-Quantum Cryptography requires quantum hardware."** False. PQC runs on normal classical CPUs and existing fiber/Wi-Fi networks. (Don't confuse PQC with Quantum Key Distribution / QKD, which requires specialized optical hardware.)
- **"We can wait until a quantum computer is built before migrating."** False. Encrypted data with a 10–20 year confidentiality shelf life is vulnerable *today* to Harvest Now, Decrypt Later, and migrating global PKI/HSMs takes years.

## 11. Quick Revision
- **Shor's algorithm** breaks classical public-key crypto (**RSA, DH, ECC**); **Grover's algorithm** halves symmetric/hash bits (**AES-256** and **SHA-256+** stay strong).
- **Harvest Now, Decrypt Later** makes **key exchange** the most urgent PQC migration priority.
- **FIPS 203 (ML-KEM):** Key encapsulation (`ML-KEM-768`: 1,184 B pk, 1,088 B ct).
- **FIPS 204 (ML-DSA):** Digital signatures (`ML-DSA-65`: 1,952 B pk, 3,309 B sig).
- **FIPS 205 (SLH-DSA):** Stateless hash-based backup signatures (`SHA2`/`SHAKE`).
- **NIST IR 8547:** Deprecates classical RSA/ECC after **2030**, disallows them after **2035**.
- **1-Minute Spoken Interview Answer:** "A large-scale quantum computer running Shor's algorithm would completely break RSA, Diffie-Hellman, and ECC, while Grover's algorithm only halves symmetric key strength—meaning AES-256 and SHA-256 remain safe. Because adversaries can record encrypted traffic today to decrypt later, NIST standardized three Post-Quantum algorithms in 2024: FIPS 203 ML-KEM for key encapsulation, FIPS 204 ML-DSA for digital signatures, and FIPS 205 SLH-DSA as a hash-based signature backup. Under NIST IR 8547, classical RSA and ECC are slated for deprecation after 2030 and disallowance after 2035. Today, browsers and CDNs already deploy hybrid X25519+ML-KEM-768 in TLS 1.3 so traffic is protected by both classical and post-quantum math."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Which cryptographic algorithms are broken by quantum computers, and which ones survive?</summary>

- **Concise Answer (2–5 sentences):** Quantum computers running **Shor's algorithm** break classical asymmetric algorithms—RSA, Diffie-Hellman, ECDH, ECDSA, and Ed25519. Symmetric ciphers and hashes are only affected by **Grover's algorithm**, which provides a quadratic speedup, so **AES-256**, **ChaCha20**, **SHA-256**, and **SHA-3** remain secure.
- **Go Deeper:** For AES-128, Grover reduces brute-force search from $2^{128}$ to $2^{64}$ quantum queries, which is why long-term post-quantum profiles standardize on 256-bit symmetric keys (AES-256).
- **Likely Follow-Up:** *Does HMAC-SHA256 survive quantum computers?* Yes—with a 256-bit key, HMAC-SHA256 retains 128-bit quantum security.
- **Common Trap:** Claiming "quantum computers break all encryption."
</details>

<details>
<summary>2. [Basic] What is the "Harvest Now, Decrypt Later" (HNDL) threat?</summary>

- **Concise Answer (2–5 sentences):** Harvest Now, Decrypt Later is an attack strategy where an adversary intercepts and stores encrypted traffic today—even though they cannot decrypt it yet—with the expectation of decrypting it years later once a cryptographically relevant quantum computer becomes available.
- **Go Deeper:** Any data whose confidentiality must last 10+ years (state secrets, medical records, intellectual property, long-term financial data) is already at risk if protected only by classical RSA or ECDHE.
- **Likely Follow-Up:** *Which PQC primitive stops HNDL?* **ML-KEM (FIPS 203)** deployed in key exchange (e.g., hybrid `X25519MLKEM768` in TLS 1.3).
- **Common Trap:** Thinking HNDL also applies to digital signatures; an attacker cannot retroactively forge a signature that was verified years ago—only confidentiality is exposed retroactively.
</details>

<details>
<summary>3. [Basic] What are NIST FIPS 203, FIPS 204, and FIPS 205?</summary>

- **Concise Answer (2–5 sentences):** **FIPS 203 (ML-KEM)** is NIST's lattice-based Key Encapsulation Mechanism replacing RSA/ECDH key exchange. **FIPS 204 (ML-DSA)** is the primary lattice-based digital signature standard replacing RSA/ECDSA. **FIPS 205 (SLH-DSA)** is a stateless hash-based signature standard (`SHA2`/`SHAKE`) serving as a conservative backup to ML-DSA.
- **Go Deeper:** NIST also selected **HQC** as a future code-based KEM backup to ML-KEM so both key exchange and signatures have non-lattice alternatives.
- **Likely Follow-Up:** *What timeline does NIST IR 8547 set for retiring RSA and ECC?* Deprecation after **2030** and disallowance after **2035**.
- **Common Trap:** Mixing up ML-KEM (key encapsulation) and ML-DSA (signatures).
</details>

<details>
<summary>4. [Intermediate] Why are browsers and servers deploying *hybrid* key exchange (`X25519MLKEM768`) instead of pure ML-KEM right away?</summary>

- **Concise Answer (2–5 sentences):** Hybrid key exchange combines a battle-tested classical algorithm (X25519) with a newer post-quantum algorithm (ML-KEM-768) and mixes both shared secrets in HKDF. If ML-KEM ever turns out to have a subtle classical flaw, X25519 still protects the session; if a quantum computer breaks X25519, ML-KEM still protects it.
- **Go Deeper:** Hybridization also eases regulatory transitions while PQC implementations mature against side-channel attacks.
- **Likely Follow-Up:** *What is the bandwidth cost of `X25519MLKEM768`?* Roughly 1.2 KB from the client and 1.1 KB from the server—small enough for standard TLS 1.3 over TCP.
- **Common Trap:** Thinking hybrid means "half classical, half weak"—both secrets are combined in a KDF, so breaking one does not break the session.
</details>

<details>
<summary>5. [Intermediate] How does a Key Encapsulation Mechanism (KEM) like ML-KEM differ from Diffie-Hellman (ECDHE)?</summary>

- **Concise Answer (2–5 sentences):** In Diffie-Hellman, both parties generate key pairs and combine their private key with the other's public key to arrive at the same secret. In a KEM, one party generates an ephemeral public/private key pair, and the other party uses `Encapsulate(pk)` to generate a random shared secret *and* a ciphertext wrapping it, which the first party unlocks with `Decapsulate(sk, ct)`.
- **Go Deeper:** Notice that ML-KEM still fits seamlessly into TLS 1.3's 1-RTT `ClientHello` / `ServerHello` flow: the client sends its ephemeral `pk` in `ClientHello`, and the server returns `ct` in `ServerHello`.
- **Likely Follow-Up:** *Does ephemeral ML-KEM preserve Forward Secrecy?* Yes—generating a fresh ML-KEM key pair per connection and erasing `sk` afterward provides Forward Secrecy.
- **Common Trap:** Confusing a KEM with directly encrypting application payloads; a KEM only outputs a 32-byte symmetric key for HKDF + AEAD.
</details>

<details>
<summary>6. [Intermediate] Why did NIST standardize SLH-DSA (FIPS 205) alongside ML-DSA (FIPS 204)?</summary>

- **Concise Answer (2–5 sentences):** Both ML-KEM and ML-DSA rely on the mathematical hardness of structured module lattices. SLH-DSA relies *exclusively* on the security of standard cryptographic hash functions (`SHA2` or `SHAKE`), providing an independent fallback if a mathematical breakthrough ever weakens lattice cryptography.
- **Go Deeper:** Because SLH-DSA has tiny keys (32 B) but large signatures (8–50 KB) and slower signing, it is best suited for infrequent, high-value signatures like Root CAs or firmware images rather than per-connection TLS handshakes.
- **Likely Follow-Up:** *What about stateful hash-based signatures like XMSS/LMS?* Stateful schemes (SP 800-208) are also approved for specialized firmware signing, but require strict state management so a one-time signature index is never reused—SLH-DSA is stateless and misuse-resistant.
- **Common Trap:** Assuming SLH-DSA is intended to replace ML-DSA everywhere; its signature size makes it impractical for high-frequency TLS chains.
</details>

<details>
<summary>7. [Advanced] What practical challenges arise when migrating TLS certificates and PKI to ML-DSA?</summary>

- **Concise Answer (2–5 sentences):** An ML-DSA-65 public key is 1,952 bytes and its signature is 3,309 bytes—compared to 64 bytes for ECDSA/Ed25519. In a 3-tier PKI chain (Leaf + Intermediate + Root + OCSP/SCTs), certificate chains can swell from ~2 KB to 15+ KB, potentially exceeding initial TCP congestion windows (IW10) and breaking MTU limits in UDP protocols like DTLS or QUIC amplification limits.
- **Go Deeper:** Researchers mitigate this using Merkle-tree certificate compression, TLS certificate compression (RFC 8879), or keeping classical/KEM-based auth where appropriate.
- **Likely Follow-Up:** *What is "crypto-agility" and why is it the first step?* Crypto-agility is designing protocols, HSMs, and config schemas to discover and swap algorithms cleanly without hardcoding key/signature sizes.
- **Common Trap:** Hardcoding fixed 64-byte or 512-byte database columns or buffer sizes for public keys and signatures.
</details>

<details>
<summary>8. [Advanced] What is the difference between Post-Quantum Cryptography (PQC) and Quantum Key Distribution (QKD)?</summary>

- **Concise Answer (2–5 sentences):** **PQC** consists of mathematical algorithms (like ML-KEM and ML-DSA) that run in software on standard CPUs over existing internet infrastructure. **QKD** is a physical-layer hardware technique that transmits single photons over dedicated optical fiber to detect eavesdropping, which cannot authenticate endpoints on its own and does not scale over the general internet.
- **Go Deeper:** Agencies like NIST, NSA, and NCSC explicitly recommend **PQC** over QKD for general enterprise and internet security because QKD requires specialized trusted-repeater hardware and still needs classical/PQC authentication.
- **Likely Follow-Up:** *Can PQC be deployed via software updates?* Yes—TLS libraries, browsers, and OSes are already rolling out PQC via normal software updates.
- **Common Trap:** Thinking organizations must buy quantum-optics hardware to become "quantum-safe."
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A financial institution has a 20-year data-retention requirement for encrypted archives and currently uses `RSA-2048` + `AES-128-GCM` (envelope encryption). Evaluate this stack against quantum threats and NIST IR 8547, and propose the exact target stack.
- **Solution:**
  1. `RSA-2048` is broken by Shor's algorithm (Harvest Now, Decrypt Later) and will be deprecated after 2030 / disallowed after 2035 under **NIST IR 8547**.
  2. `AES-128-GCM` drops to 64-bit security under Grover's algorithm—insufficient for 20-year archives.
  3. **Target Stack:** Hybrid `X25519 + ML-KEM-768` (FIPS 203) for key encapsulation, **AES-256-GCM** (128-bit quantum security) for bulk encryption, and **ML-DSA-65** (FIPS 204) for signatures.

**Problem 2:** Calculate the total size of the public key + signature for a single **ML-DSA-65** certificate's key and CA signature, and compare it to **Ed25519**.
- **Solution:**
  - **ML-DSA-65:** $1,952\text{ B (pk)} + 3,309\text{ B (sig)} = \mathbf{5,261\text{ bytes}}$.
  - **Ed25519:** $32\text{ B (pk)} + 64\text{ B (sig)} = \mathbf{96\text{ bytes}}$.
  - ML-DSA-65's key + signature material is **~54.8x larger** than Ed25519, illustrating why buffer limits and chain sizes must be tested during PQC migration.

## 14. Further Reading
- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: Stateless Hash-Based Digital Signature Standard (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/ipd)

---
**Navigation:** [Previous: Cryptographic Failures (OWASP A04:2025)](./09-cryptographic-failures-concepts.md) | [Module Index](./README.md) | [Next: —](./README.md)
