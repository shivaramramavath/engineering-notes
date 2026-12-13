# Cryptographic Hashing and Integrity

> **Summary:** A cryptographic hash function deterministically maps an arbitrary-length input to a fixed-size digest via a one-way mathematical transformation—unlike encryption, hashing is irreversible and cannot be "decrypted."

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Key Exchange & Forward Secrecy](./02-key-exchange.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
A **cryptographic hash function** $H$ is a keyless, deterministic algorithm that compresses an input message $m$ of any length into a fixed-length bitstring called a **digest** (e.g., 256 bits for SHA-256). To be cryptographically secure, it must satisfy three properties:
1. **Preimage Resistance (One-Wayness):** Given digest $h$, it is infeasible to find any message $m$ such that $H(m) = h$.
2. **Second-Preimage Resistance:** Given $m_1$, it is infeasible to find a different $m_2 \neq m_1$ such that $H(m_1) = H(m_2)$.
3. **Collision Resistance:** It is infeasible to find *any* pair of distinct messages $m_1 \neq m_2$ such that $H(m_1) = H(m_2)$.

**Critical Distinction — Hashing $\neq$ Encryption:** Encryption is a **two-way**, keyed transformation designed to be reversed (decrypted) by someone holding the secret key. Hashing is a **one-way**, keyless compression designed to be **irreversible**—you cannot "decrypt" a SHA-256 hash back into the original file.

## 2. Why It Exists
Software downloads, Git commits, blockchain blocks, and digital signatures all need compact, tamper-evident fingerprints of data. Comparing a 4 GB ISO image byte-by-byte is impractical, and signing a 4 GB file directly with RSA/ECC is impossibly slow. A cryptographic hash reduces any file to a 32-byte digest where flipping even a single bit changes roughly half the output bits (the **avalanche effect**), making accidental corruption or unauthorized modification immediately detectable.

## 3. Intuition & Analogy
Think of turning a specific smoothie recipe into a single drop of liquid flavor extract:
- Every time you blend the exact same ingredients in the exact same amounts, you get the exact same drop (**deterministic**).
- If you add even one extra grain of sugar, the resulting drop changes completely (**avalanche effect**).
- Looking at the single drop, you can never reverse-engineer it back into whole strawberries and bananas (**one-way / irreversible**), whereas encryption is like putting the fruit into a locked box that can be opened later with a key.

## 4. How It Works
```mermaid
flowchart LR
    M["Arbitrary-Length Input (e.g., 4 GB ISO)"] --> Pad["Padding + Length Encoding"]
    Pad --> Comp["Compression / Sponge Rounds (SHA-256 or SHA-3)"]
    Comp --> D["Fixed-Length Digest (256 bits / 64 hex chars)"]
```

1. **SHA-2 Family (e.g., SHA-256, SHA-512 — Merkle-Damgård Construction):**
   - Pads the message to a multiple of 512 bits (or 1024 bits for SHA-512) and appends the message length.
   - Processes each block sequentially through a compression function $f$ that updates an internal state (chaining variable).
   - **Note:** Because the final internal state *is* the output digest, Merkle-Damgård hashes (MD5, SHA-1, SHA-256) are susceptible to **length extension attacks** when misused as naive keyed hashes `H(key || msg)`.
2. **SHA-3 Family (Keccak — Sponge Construction):**
   - Uses a fixed-size internal state (1600 bits) split into rate $r$ and capacity $c$.
   - **Absorb phase:** XORs message blocks into the rate portion and applies the Keccak-$f$ permutation.
   - **Squeeze phase:** Extracts output bits (224, 256, 384, or 512 bits, or arbitrary-length XOF via `SHAKE128`/`SHAKE256`).
   - Immune to length extension attacks because the hidden capacity $c$ is never directly exposed.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Digest / Hash Value** | The fixed-size output produced by a hash function (e.g., 256 bits for SHA-256). |
| **Avalanche Effect** | Changing 1 bit of input flips ~50% of the output bits unpredictably. |
| **Preimage Resistance** | Infeasibility of inverting a digest $h$ to recover an input $m$. |
| **Collision Resistance** | Infeasibility of finding any two distinct inputs $m_1 \neq m_2$ with $H(m_1) = H(m_2)$. |
| **Birthday Bound** | Because of the birthday paradox, a $b$-bit hash offers at most $b/2$ bits of collision resistance ($2^{128}$ work for SHA-256). |
| **Length Extension Attack** | An attack on Merkle-Damgård hashes where knowing $H(K \parallel m)$ lets an attacker compute $H(K \parallel m \parallel \text{pad} \parallel m')$ without knowing $K$. |

## 6. Worked Example / Numerical
**Birthday Bound Calculation for Collision Resistance:**
For an $n$-bit hash function, finding a **preimage** by brute force takes $\approx 2^n$ evaluations, whereas finding a **collision** takes $\approx 2^{n/2}$ evaluations (birthday paradox):
- **MD5 (128-bit digest):** Theoretical collision bound is $2^{64}$ (and practical chosen-prefix collisions take seconds on a laptop due to structural breaks). **Broken.**
- **SHA-1 (160-bit digest):** Theoretical collision bound is $2^{80}$, broken in practice (SHAttered collision in 2017; chosen-prefix collisions in 2020). **Broken.**
- **SHA-256 (256-bit digest):**
  - Preimage resistance: $2^{256}$ operations.
  - Collision resistance: $2^{256/2} = 2^{128}$ operations (infeasible classically; ~128-bit security).

**Avalanche Effect Illustration (Conceptual):**
```text
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("hellp") = 8f31c2e6... (completely different 256-bit hex string)
```
Changing `'o'` (`0x6f`) to `'p'` (`0x70`)—a single bit flip—scrambles the entire digest.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Fast, deterministic, compact fixed-size fingerprints; essential building block for HMAC, digital signatures, Merkle trees, and content-addressed storage.
- **Disadvantages:** Keyless hashes provide **integrity against accidental corruption**, not **authenticity against an active attacker** (an attacker who modifies a file can simply recompute and replace its public SHA-256 checksum unless the checksum is signed or protected by HTTPS/HMAC). Fast hashes like SHA-256 are **unsuitable for password hashing** because attackers can test billions of guesses per second on GPUs.
- **Trade-Offs:**
  - **SHA-256 vs SHA-512:** On 64-bit CPUs, SHA-512 (64-bit word operations) is often *faster* than SHA-256 (32-bit word operations).
  - **SHA-2 vs SHA-3:** SHA-256 has hardware acceleration (SHA-NI) on modern CPUs and remains secure; SHA-3 provides architectural diversity (sponge construction, immune to length extension) and extendable-output functions (`SHAKE`).

## 8. Comparison Table
| Algorithm | Output Size | Construction | Collision Resistance | Speed (Hardware) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MD5** | 128 bits | Merkle-Damgård | Broken (seconds) | Fast | **Insecure** (never use for security) |
| **SHA-1** | 160 bits | Merkle-Damgård | Broken (SHAttered) | Fast | **Deprecated / Insecure** |
| **SHA-256** | 256 bits | Merkle-Damgård | $2^{128}$ (Strong) | Very Fast (SHA-NI) | **Recommended standard** |
| **SHA-3-256** | 256 bits | Sponge (Keccak) | $2^{128}$ (Strong) | Moderate in SW | **Recommended standard** |
| **BLAKE3** | 256 bits (ext.) | Merkle tree + ChaCha | $2^{128}$ (Strong) | Extremely Fast (SIMD) | Modern high-speed choice |

## 9. Real-World Usage
- **Software Integrity Verification:** Linux distributions and package managers publish SHA-256 checksums signed with GPG/Sigstore so users can verify downloads.
- **Content-Addressed Storage & Git:** Git identifies commits, trees, and blobs by cryptographic hashes (migrating from SHA-1 to SHA-256).
- **Digital Signatures (Hash-then-Sign):** RSA-PSS, ECDSA, and ML-DSA hash arbitrarily large documents with SHA-256/SHA-512/SHAKE before signing the compact digest.

## 10. Common Misconceptions
- **"Hashing is a form of encryption."** False. Encryption is reversible with a key; hashing is a one-way mathematical compression. You cannot "decrypt" a hash.
- **"A bare SHA-256 checksum proves a file wasn't tampered with by an attacker."** False. If an attacker can alter the file on an unauthenticated server, they can also alter the `.sha256` file next to it. You need a **MAC/HMAC** or a **digital signature** for authenticity.
- **"SHA-256 is good for hashing user passwords."** False. SHA-256 is designed to be *fast*; passwords require slow, memory-hard KDFs like **Argon2id**.

## 11. Quick Revision
- **Hashing $\neq$ Encryption:** Hashing is **one-way** and keyless; encryption is **two-way** and keyed.
- Three core properties: **preimage resistance**, **second-preimage resistance**, and **collision resistance**.
- Due to the **birthday paradox**, an $n$-bit hash has at most $n/2$ bits of collision security (128-bit for SHA-256).
- **MD5** and **SHA-1** are broken for collision resistance—use **SHA-256**, **SHA-512**, **SHA-3**, or **BLAKE3**.
- Bare hashes detect accidental corruption; they do **not** authenticate against an active attacker without a key (HMAC) or signature.
- **1-Minute Spoken Interview Answer:** "A cryptographic hash function deterministically maps an arbitrary-length input to a fixed-size digest, like 256 bits in SHA-256. Unlike encryption—which is two-way and reversible with a key—hashing is strictly one-way; you cannot decrypt a hash. A secure hash must provide preimage, second-preimage, and collision resistance, and exhibit the avalanche effect where flipping one input bit scrambles half the output. We avoid MD5 and SHA-1 because practical collisions exist, and use SHA-256 or SHA-3 instead. Finally, remember that bare hashes are too fast for passwords—where we use Argon2id—and don't prove authenticity on their own without HMAC or a digital signature."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the fundamental difference between hashing and encryption?</summary>

- **Concise Answer (2–5 sentences):** Encryption is a two-way, keyed operation meant to protect confidentiality so authorized parties with the key can decrypt and recover the original plaintext. Hashing is a one-way, keyless transformation that maps arbitrary-length data to a fixed-size fingerprint and cannot be reversed.
- **Go Deeper:** Encoding (like Base64) is a third distinct concept: it is two-way and keyless, providing zero security—only data formatting.
- **Likely Follow-Up:** *Why do people sometimes think they can "decrypt" an MD5 hash using online lookup sites?* Those sites don't decrypt anything; they use precomputed rainbow tables or dictionaries of common inputs.
- **Common Trap:** Saying "we encrypt passwords in the database." Passwords must be **hashed** with a memory-hard KDF (Argon2id), never encrypted (unless a very rare legacy requirement forces reversible storage).
</details>

<details>
<summary>2. [Basic] What are the three security properties of a cryptographic hash function?</summary>

- **Concise Answer (2–5 sentences):** First, **preimage resistance** (one-wayness): given a hash $h$, you cannot find an input $m$ with $H(m)=h$. Second, **second-preimage resistance**: given $m_1$, you cannot find a different $m_2$ with the same hash. Third, **collision resistance**: you cannot find *any* two distinct inputs $m_1 \neq m_2$ that share the same hash.
- **Go Deeper:** Collision resistance implies second-preimage resistance, and is the hardest property to preserve because of the birthday paradox ($2^{n/2}$ bound).
- **Likely Follow-Up:** *Which property failed first in MD5 and SHA-1?* Collision resistance—attackers can craft two different PDFs or certificates with the exact same SHA-1 hash.
- **Common Trap:** Confusing second-preimage resistance (attacker is given a fixed $m_1$ and must match it) with collision resistance (attacker is free to choose *both* $m_1$ and $m_2$).
</details>

<details>
<summary>3. [Basic] Why should MD5 and SHA-1 no longer be used for security purposes?</summary>

- **Concise Answer (2–5 sentences):** Both MD5 and SHA-1 have suffered practical collision attacks, meaning attackers can generate two distinct files (such as a benign executable and a malicious one, or two certificates) that produce the exact same digest.
- **Go Deeper:** MD5 collisions can be generated in seconds on commodity hardware, and Google/CWI demonstrated the first practical SHA-1 collision (SHAttered) in 2017, followed by cheaper chosen-prefix collisions in 2020.
- **Likely Follow-Up:** *Is it ever okay to use MD5 for a non-security cache key or ETag?* For non-adversarial deduplication it won't cause a security breach, though using SHA-256 or BLAKE3 avoids any ambiguity in security audits.
- **Common Trap:** Thinking MD5 is still fine because "preimage attacks on MD5 aren't instant"—chosen-prefix collisions already break certificate and signature integrity.
</details>

<details>
<summary>4. [Intermediate] Why is a bare SHA-256 hash insufficient to authenticate a message or API payload?</summary>

- **Concise Answer (2–5 sentences):** Because SHA-256 is a public, keyless algorithm, anyone who intercepts and modifies a message can simply recompute the new SHA-256 hash and replace the old one. Authenticity requires a secret key (via HMAC or AEAD) or a private signing key (via a digital signature).
- **Go Deeper:** Even if you prepend a secret key as `SHA256(secret || message)`, Merkle-Damgård hashes like SHA-256 suffer from **length extension attacks**, allowing an attacker to append data and compute a valid new hash without knowing `secret`.
- **Likely Follow-Up:** *How do we fix `SHA256(secret || message)`?* Never construct a custom keyed hash—use **HMAC-SHA256**.
- **Common Trap:** Assuming a hash proves *who* sent the data; a bare hash only checks whether data matches a known digest.
</details>

<details>
<summary>5. [Intermediate] Why does SHA-256 only provide 128 bits of collision resistance instead of 256 bits?</summary>

- **Concise Answer (2–5 sentences):** Because of the birthday paradox: when searching for *any* two colliding inputs out of $2^{256}$ possible digests, the probability of a match crosses 50% after roughly $\sqrt{2^{256}} = 2^{128}$ evaluations.
- **Go Deeper:** Preimage resistance still requires $2^{256}$ classical work because the target digest is fixed in advance. Even against Grover's quantum search, preimage resistance drops to $2^{128}$, keeping SHA-256 strong.
- **Likely Follow-Up:** *When would you use SHA-384 or SHA-512 instead of SHA-256?* When a compliance profile requires 192-bit or 256-bit collision resistance (e.g., matching AES-256 security margins).
- **Common Trap:** Confusing collision resistance ($n/2$ bits) with preimage resistance ($n$ bits).
</details>

<details>
<summary>6. [Intermediate] Why is SHA-256 a bad choice for storing user passwords?</summary>

- **Concise Answer (2–5 sentences):** SHA-256 is engineered to be as fast as possible on CPUs and GPUs, allowing an attacker with modern GPU rigs to test tens of billions of password guesses per second. Password storage requires intentionally slow, **memory-hard** algorithms like **Argon2id** combined with unique per-user salts.
- **Go Deeper:** Even adding a salt to SHA-256 only stops precomputed rainbow tables; it does nothing to slow down targeted brute-force or dictionary attacks against a leaked database.
- **Likely Follow-Up:** *What does NIST SP 800-63B Rev. 4 recommend for password hashing?* Memory-hard key derivation functions such as Argon2id (or scrypt/PBKDF2 with high iteration counts where constrained).
- **Common Trap:** Thinking `SHA256(salt + password)` is "good enough" because it's salted.
</details>

<details>
<summary>7. [Advanced] How does SHA-3's sponge construction differ from SHA-2's Merkle-Damgård construction?</summary>

- **Concise Answer (2–5 sentences):** SHA-2 uses Merkle-Damgård, where the entire internal chaining state is output as the digest, enabling length extension attacks if naively keyed. SHA-3 (Keccak) uses a sponge construction with a large internal state split into a public *rate* and a hidden *capacity*; because the capacity is never directly output, SHA-3 is immune to length extension attacks.
- **Go Deeper:** The sponge construction also naturally supports **Extendable-Output Functions (XOFs)** like `SHAKE128` and `SHAKE256`, which can squeeze arbitrarily long pseudorandom outputs (used heavily in NIST PQC standards like ML-KEM and ML-DSA).
- **Likely Follow-Up:** *Does SHA-3 replace SHA-2 because SHA-2 is broken?* No—SHA-256/512 remain unbroken; SHA-3 was standardized for mathematical diversity in case a flaw is ever found in SHA-2.
- **Common Trap:** Assuming SHA-3 is always faster than SHA-2; on CPUs with SHA-NI hardware instructions, SHA-256 is significantly faster than SHA-3.
</details>

<details>
<summary>8. [Advanced] How does a length extension attack work conceptually on `SHA256(key || msg)`?</summary>

- **Concise Answer (2–5 sentences):** In Merkle-Damgård hashes, the output digest `SHA256(key || msg)` is literally the internal state of the compression function after processing `key || msg || padding`. An attacker who knows the digest and the length of `key || msg` can initialize SHA-256 with that digest as its starting state and continue feeding extra blocks `|| extra`, producing a valid `SHA256(key || msg || padding || extra)` without ever knowing `key`.
- **Go Deeper:** This is why naive API signature schemes like `hash = sha256(secret + query_string)` are vulnerable to parameter tampering.
- **Likely Follow-Up:** *How do HMAC and SHA-3 prevent this?* HMAC nests two hash passes with inner and outer padded keys (`H(K^opad || H(K^ipad || m))`), while SHA-3 hides its capacity bits.
- **Common Trap:** Thinking `SHA256(msg || key)` is equally vulnerable; appending the key at the end stops length extension, though **HMAC** is still far superior because it resists collision-based attacks on the inner hash.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You want at least 128 bits of **collision resistance** for a new document-fingerprinting system. Would SHA-1 (160-bit) or SHA-256 (256-bit) meet this requirement? Explain quantitatively.
- **Solution:** **SHA-256** meets the requirement. By the birthday bound, an $n$-bit hash has at most $n/2$ bits of collision resistance:
  - SHA-1: $160 / 2 = 80$ bits theoretical (and practically broken below that). Fails.
  - SHA-256: $256 / 2 = \mathbf{128\text{ bits}}$ of collision resistance. Meets the requirement.

**Problem 2:** A developer implements webhook verification by checking `SHA256(webhook_secret + request_body) == header_sig`. Identify the flaw and specify the exact fix.
- **Solution:** Because SHA-256 uses Merkle-Damgård, `SHA256(secret || body)` is vulnerable to **length extension attacks**, allowing an attacker to append data to `request_body` and forge `header_sig` without knowing `webhook_secret`. **Fix:** Replace it with **HMAC-SHA256** (`HMAC(webhook_secret, request_body)`) and compare tags using a **constant-time comparison** function.

## 14. Further Reading
- [NIST FIPS 180-4: Secure Hash Standard (SHS — SHA-2)](https://csrc.nist.gov/publications/detail/fips/180/4/final)
- [NIST FIPS 202: SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions](https://csrc.nist.gov/publications/detail/fips/202/final)
- [SHAttered: The First Practical Collision for SHA-1](https://shattered.io/)

---
**Navigation:** [Previous: Key Exchange & Forward Secrecy](./02-key-exchange.md) | [Module Index](./README.md) | [Next: MAC and HMAC](./04-mac-and-hmac.md)
