# Symmetric Encryption and Block Cipher Modes

> **Summary:** Symmetric encryption uses a single shared secret key to encrypt and decrypt data, with modern Authenticated Encryption with Associated Data (AEAD) modes like AES-GCM and ChaCha20-Poly1305 providing both confidentiality and integrity.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Foundations Module](../00-foundations/README.md) |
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
Symmetric encryption is a cryptographic primitive in which the same secret key $K$ is shared between sender and receiver to transform plaintext $P$ into ciphertext $C = E_K(P)$ and back into plaintext $P = D_K(C)$. Because a block cipher like AES operates only on fixed-size 128-bit (16-byte) blocks, a **mode of operation** (such as GCM, CTR, or CBC) defines how to securely process arbitrary-length messages. Modern systems use **AEAD (Authenticated Encryption with Associated Data)** modes—specifically **AES-GCM** and **ChaCha20-Poly1305**—which simultaneously encrypt the payload and compute an authentication tag over both the ciphertext and unencrypted metadata (AAD).

## 2. Why It Exists
Symmetric ciphers exist because asymmetric (public-key) cryptography is orders of magnitude too slow and mathematically constrained for bulk data such as HTTPS web traffic, disk encryption, or database backups. A bare block cipher alone cannot safely encrypt messages longer than one block or repeated messages: if the same plaintext block always maps to the same ciphertext block, an observer can detect patterns. Modes of operation introduce randomness (via an Initialization Vector or Nonce) and chaining or counter structures so identical plaintexts produce indistinguishable ciphertexts, while AEAD prevents active attackers from tampering with ciphertext in transit.

## 3. Intuition & Analogy
Think of a locked steel briefcase where both you and your colleague hold identical copies of the same physical key:
- **ECB (Electronic Codebook)** is like putting each page of a document into an identical, transparent-silhouette envelope: if page 2 and page 5 are identical, anyone looking at the stack sees two identical envelopes and knows those pages match.
- **CTR / AES-GCM** is like generating a unique, unpredictable one-time pad stream for every single letter using a fresh page number (**nonce**), then sealing the briefcase with a tamper-evident wax stamp (**authentication tag**) that breaks if anyone alters even a single bit.

## 4. How It Works
```mermaid
flowchart LR
    K["Shared Secret Key (128/256-bit)"] --> AEAD["AEAD Cipher (AES-GCM or ChaCha20-Poly1305)"]
    N["Unique Nonce (96-bit)"] --> AEAD
    P["Plaintext"] --> AEAD
    AAD["Associated Data (Headers, Unencrypted)"] --> AEAD
    AEAD --> C["Ciphertext"]
    AEAD --> T["Authentication Tag (128-bit)"]
```

1. **AES-GCM (Galois/Counter Mode):**
   - Uses AES in **Counter (CTR) mode** to turn a block cipher into a stream cipher: it encrypts `Nonce || Counter` with key $K$ to produce a keystream, then XORs the keystream with plaintext blocks.
   - Uses **GHASH** (multiplication in $GF(2^{128})$) over the AAD and resulting ciphertext to produce a 128-bit authentication tag.
   - Decryption verifies the tag *before* releasing plaintext; if verification fails, the entire message is rejected.
2. **ChaCha20-Poly1305:**
   - Uses the **ChaCha20** ARX (Add-Rotate-XOR) stream cipher to generate a keystream from a 256-bit key, 96-bit nonce, and 32-bit block counter.
   - Uses **Poly1305** as a one-time MAC over the AAD and ciphertext. It runs fast in pure software and resists cache-timing side channels on CPUs lacking AES-NI hardware instructions.
3. **Why ECB Leaks:**
   - Electronic Codebook (ECB) encrypts each 16-byte block independently: $C_i = E_K(P_i)$. Identical plaintext blocks produce identical ciphertext blocks, leaking structural patterns (famously demonstrated by the "ECB Penguin" image remaining recognizable after encryption).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Symmetric Key** | A single secret key (typically 128 or 256 bits) shared by both encrypting and decrypting parties. |
| **Block Cipher** | A deterministic algorithm operating on fixed-size blocks (e.g., AES uses 128-bit blocks with 128-, 192-, or 256-bit keys). |
| **Stream Cipher** | An algorithm that generates a pseudorandom keystream and XORs it bit-by-bit or byte-by-byte with plaintext (e.g., ChaCha20). |
| **Mode of Operation** | A construction defining how a block cipher encrypts multi-block messages (e.g., ECB, CBC, CTR, GCM). |
| **Nonce / IV** | A "number used once" (or Initialization Vector) ensuring that encrypting the same plaintext twice yields different ciphertexts. |
| **AEAD** | Authenticated Encryption with Associated Data; provides confidentiality, integrity, and authenticity in one primitive. |
| **AAD** | Additional Authenticated Data (e.g., packet headers) that is integrity-protected by the tag but transmitted in plaintext. |

## 6. Worked Example / Numerical
**Why Nonce Reuse Breaks Stream / CTR / GCM Ciphers (XOR Cancellation):**
Suppose a sender encrypts two 1-block messages $P_1$ and $P_2$ using the **same key $K$ and same nonce $N$** under AES-CTR or AES-GCM. Both produce the exact same keystream $S = E_K(N \parallel \text{counter})$:
1. $C_1 = P_1 \oplus S$
2. $C_2 = P_2 \oplus S$
3. An eavesdropper who captures $C_1$ and $C_2$ computes:
   $$C_1 \oplus C_2 = (P_1 \oplus S) \oplus (P_2 \oplus S) = P_1 \oplus P_2 \oplus (S \oplus S) = P_1 \oplus P_2$$
4. The keystream $S$ cancels out completely. With $P_1 \oplus P_2$ exposed, known-plaintext headers or statistical language structure allow recovery of both plaintexts—and in AES-GCM, nonce reuse also leaks the GHASH authentication key $H$, breaking integrity.

**Block Count Calculation for AES:**
- AES block size = 128 bits = 16 bytes.
- A 100-byte payload under **CBC** (requires PKCS#7 padding) needs $\lceil 100 / 16 \rceil = 7$ blocks = 112 bytes (padded with 12 bytes of value `0x0C`).
- Under **AES-GCM** (stream-like CTR encryption), no padding is needed: ciphertext length = 100 bytes + 16-byte authentication tag = 116 bytes (+ 12-byte nonce).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Extremely fast (gigabytes per second with AES-NI hardware acceleration); compact ciphertexts with minimal overhead; strong security margins against classical and quantum brute-force (AES-256 retains 128-bit security against Grover's algorithm).
- **Disadvantages:** Requires a secure out-of-band or asymmetric mechanism to distribute the shared key; scales poorly to $N$ parties without a key-exchange protocol ($N(N-1)/2$ pairwise keys).
- **Trade-Offs:**
  - **AES-GCM vs ChaCha20-Poly1305:** AES-GCM dominates on x86/ARM servers with AES-NI / ARMv8 Crypto extensions; ChaCha20-Poly1305 is faster and constant-time on mobile or IoT CPUs without hardware AES.
  - **96-bit Random Nonce Limits in AES-GCM:** Because birthday-bound collisions occur around $2^{48}$ messages, NIST SP 800-38D limits random 96-bit nonces to $2^{32}$ invocations per key; high-volume systems must use a deterministic counter or rotate keys (or use XChaCha20-Poly1305 with 192-bit nonces).

## 8. Comparison Table
| Mode / Cipher | Confidentiality | Integrity / Auth | Parallelizable | Padding Needed | Status / Guidance |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **AES-GCM** | Yes | Yes (AEAD) | Yes | No | Recommended default (hardware AES) |
| **ChaCha20-Poly1305** | Yes | Yes (AEAD) | Yes | No | Recommended default (software / mobile) |
| **AES-CTR + HMAC** | Yes | Yes (Encrypt-then-MAC) | Yes | No | Safe if implemented carefully |
| **AES-CBC** | Yes | No (needs separate MAC) | Encrypt: No / Decrypt: Yes | Yes (PKCS#7) | Legacy; vulnerable to padding oracles without MAC |
| **AES-ECB** | Weak (leaks patterns) | No | Yes | Yes | **Insecure** — never use for multi-block data |

## 9. Real-World Usage
- **TLS 1.3 (RFC 8446):** Permits only AEAD cipher suites—primarily `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, and `TLS_CHACHA20_POLY1305_SHA256`. Legacy CBC and RC4 suites are removed.
- **WireGuard VPN:** Uses ChaCha20-Poly1305 exclusively for fast, constant-time packet encryption across diverse hardware.
- **Full-Disk Encryption:** BitLocker, FileVault, and LUKS use AES-XTS (a specialized tweakable block cipher mode for random-access disk sectors where tags cannot easily be stored per sector).

## 10. Common Misconceptions
- **"AES-CBC is secure by itself."** False. Without an authentication tag (Encrypt-then-MAC), CBC ciphertext can be modified in transit and is vulnerable to padding oracle attacks.
- **"Encryption guarantees the data wasn't tampered with."** False. Unauthenticated encryption (CTR, CBC) provides confidentiality only; an attacker can flip bits in ciphertext to predictably alter plaintext. Only AEAD or Encrypt-then-MAC provides integrity.
- **"ECB is fine for short or random-looking data."** False. Even structured records, UUIDs, or repeated headers leak equality patterns under ECB; always use an AEAD mode.

## 11. Quick Revision
- Symmetric encryption uses **one shared secret key** for both encryption and decryption.
- **AES** is a 128-bit block cipher (keys: 128, 192, or 256 bits); **ChaCha20** is a 256-bit stream cipher.
- **ECB mode** encrypts identical plaintext blocks to identical ciphertext blocks—never use it.
- **CBC mode** requires an unpredictable IV and padding, and lacks built-in integrity.
- **AEAD** (AES-GCM, ChaCha20-Poly1305) provides confidentiality + integrity + authenticity in one step.
- **Nonce reuse** in CTR/GCM/ChaCha20 catastrophically leaks $P_1 \oplus P_2$ and breaks GCM authentication.
- **1-Minute Spoken Interview Answer:** "Symmetric encryption uses a single shared secret key to encrypt and decrypt data at high speed. Because a block cipher like AES only transforms fixed 16-byte blocks, we wrap it in a mode of operation. We never use ECB because identical plaintext blocks produce identical ciphertext blocks, leaking patterns. Instead, modern protocols like TLS 1.3 mandate AEAD modes—specifically AES-GCM or ChaCha20-Poly1305—which combine counter-mode or stream encryption with an authentication tag so any tampering is rejected before decryption. The most critical operational rule is never reusing a nonce with the same key."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is AES-ECB mode considered insecure?</summary>

- **Concise Answer (2–5 sentences):** ECB encrypts every 16-byte plaintext block independently with the same key. As a result, identical plaintext blocks always produce identical ciphertext blocks. An attacker observing the ciphertext can detect repeated fields, headers, or visual patterns without knowing the key.
- **Go Deeper:** In structured protocols or images (like the classic ECB penguin), repeated blocks reveal the outline and structure of the underlying data. Furthermore, ECB offers no integrity protection, allowing an attacker to reorder or replay blocks undetected.
- **Likely Follow-Up:** *When is a single-block ECB operation ever acceptable?* Only as an internal building block inside another construction (such as AES-CTR encrypting a unique counter) or encrypting a single random 128-bit key—never for arbitrary user data.
- **Common Trap:** Saying "ECB uses a weak key." The AES key itself is strong; the flaw is the deterministic block-by-block mode.
</details>

<details>
<summary>2. [Basic] What is AEAD, and why is it preferred over raw encryption modes like CBC?</summary>

- **Concise Answer (2–5 sentences):** AEAD (Authenticated Encryption with Associated Data) provides confidentiality, integrity, and authenticity in a single operation, while also authenticating unencrypted metadata such as packet headers. Raw modes like CBC only provide confidentiality, leaving ciphertexts vulnerable to bit-flipping and padding oracle attacks.
- **Go Deeper:** AES-GCM and ChaCha20-Poly1305 compute a 128-bit authentication tag over both the AAD and the ciphertext. During decryption, the tag is verified in constant time before any plaintext is returned.
- **Likely Follow-Up:** *What happens if you decrypt first and verify later?* You risk exposing timing or error side channels (such as padding oracle errors) before rejecting forged ciphertext.
- **Common Trap:** Confusing AEAD's authentication tag with non-repudiation; because both parties share the symmetric key, either party could have generated the tag.
</details>

<details>
<summary>3. [Basic] What is the difference between a block cipher and a stream cipher?</summary>

- **Concise Answer (2–5 sentences):** A block cipher (like AES) transforms fixed-size blocks of plaintext (128 bits) using a key, whereas a stream cipher (like ChaCha20) generates a pseudorandom keystream that is XORed with plaintext one byte or bit at a time. Stream ciphers do not require padding.
- **Go Deeper:** Interestingly, block ciphers in CTR or GCM mode effectively behave like stream ciphers because they encrypt an incrementing counter to produce a keystream, which is then XORed with the plaintext.
- **Likely Follow-Up:** *Does AES-GCM require PKCS#7 padding?* No, because its underlying CTR mode XORs only as many keystream bytes as the plaintext has.
- **Common Trap:** Claiming stream ciphers are always weaker than block ciphers; ChaCha20 is a modern, cryptographically strong stream cipher used alongside AES-GCM in TLS 1.3.
</details>

<details>
<summary>4. [Intermediate] What happens if you reuse a nonce with the same key in AES-GCM or ChaCha20-Poly1305?</summary>

- **Concise Answer (2–5 sentences):** Reusing a nonce with the same key causes both encryptions to generate the exact same keystream. XORing the two ciphertexts cancels out the keystream and reveals the XOR of the two plaintexts ($P_1 \oplus P_2$). In AES-GCM, nonce reuse also leaks the GHASH authentication key, allowing attackers to forge tags.
- **Go Deeper:** This is often called the "two-time pad" failure. Even if the attacker only knows a small header or common phrasing in one message, they can recover the other message directly.
- **Likely Follow-Up:** *How do we prevent nonce reuse in distributed systems?* Use a deterministic counter per key, derive per-message keys via a KDF, or use XChaCha20-Poly1305 (192-bit random nonces) and rotate keys well before birthday bounds.
- **Common Trap:** Thinking nonce reuse only affects the two colliding messages; in AES-GCM it compromises authentication for the entire key session.
</details>

<details>
<summary>5. [Intermediate] When would you choose ChaCha20-Poly1305 over AES-GCM?</summary>

- **Concise Answer (2–5 sentences):** Choose ChaCha20-Poly1305 on devices without hardware AES acceleration (such as low-power IoT microcontrollers or older mobile ARM CPUs). On those platforms, ChaCha20-Poly1305 is significantly faster and naturally constant-time, avoiding table-lookup cache-timing side channels.
- **Go Deeper:** On modern x86_64 servers and modern ARM64 CPUs with AES-NI / ARMv8 Crypto extensions, AES-GCM achieves higher throughput via dedicated silicon instructions.
- **Likely Follow-Up:** *Do both provide 256-bit key options?* Yes: AES-256-GCM and ChaCha20-Poly1305 both use 256-bit keys.
- **Common Trap:** Saying ChaCha20 is "more secure" than AES; both have strong security margins, and the choice is primarily about hardware support and side-channel resistance.
</details>

<details>
<summary>6. [Intermediate] Why is Encrypt-then-MAC preferred over MAC-then-Encrypt when combining CBC with HMAC?</summary>

- **Concise Answer (2–5 sentences):** In Encrypt-then-MAC, the MAC is computed over the ciphertext, so the receiver verifies the MAC before ever attempting decryption or unpadding. This completely blocks chosen-ciphertext and padding oracle attacks.
- **Go Deeper:** In MAC-then-Encrypt (used in older TLS versions), the receiver must decrypt and strip padding before checking the MAC, which historically leaked padding validity through error messages or timing differences.
- **Likely Follow-Up:** *How does AES-GCM handle this?* GCM natively computes GHASH over the ciphertext (Encrypt-then-MAC style) and verifies the tag before releasing plaintext.
- **Common Trap:** Mixing up Encrypt-and-MAC (where MAC is over plaintext, potentially leaking plaintext equality) with Encrypt-then-MAC.
</details>

<details>
<summary>7. [Intermediate] What is a padding oracle attack conceptually, and how do we prevent it?</summary>

- **Concise Answer (2–5 sentences):** A padding oracle attack occurs when a server decrypting CBC-mode ciphertext reveals—via distinct error messages or response times—whether the decrypted PKCS#7 padding is valid. An attacker can exploit this feedback to recover plaintext bytes without knowing the key.
- **Go Deeper:** The defense is structural: stop using unauthenticated CBC mode and switch to an AEAD mode like AES-GCM or ChaCha20-Poly1305, or apply Encrypt-then-MAC with constant-time verification.
- **Likely Follow-Up:** *Is hiding the error message enough to fix CBC?* Not reliably, because timing differences during padding checks can still create a side-channel oracle.
- **Common Trap:** Thinking changing padding schemes (e.g., from PKCS#7 to zero-padding) solves the problem; any unauthenticated padding check can leak information.
</details>

<details>
<summary>8. [Advanced] Why does NIST limit random 96-bit nonces in AES-GCM to $2^{32}$ encryptions per key?</summary>

- **Concise Answer (2–5 sentences):** By the birthday paradox, a randomly chosen 96-bit value has a $2^{-32}$ collision probability after about $2^{32}$ messages, and a near-certain collision around $2^{48}$ messages. Because even a single nonce collision in AES-GCM breaks both confidentiality and integrity, NIST SP 800-38D caps random-nonce invocations at $2^{32}$ per key.
- **Go Deeper:** If a system uses a strict monotonic counter (never repeating) for the 96-bit nonce, it can safely encrypt up to $2^{96}-1$ blocks under one key, though TLS 1.3 rotates keys much earlier (e.g., via `KeyUpdate`) to stay well within safety limits.
- **Likely Follow-Up:** *What if you need random nonces in a stateless distributed fleet?* Use AES-GCM-SIV (nonce-misuse resistant) or XChaCha20-Poly1305 (192-bit nonce, birthday bound $2^{96}$), or derive a fresh per-message key using HKDF.
- **Common Trap:** Assuming 96 bits means you can safely pick $2^{96}$ random nonces before a collision happens; the birthday bound is the square root ($2^{48}$).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You are designing a high-throughput telemetry service that encrypts 200-byte JSON payloads over UDP. You want confidentiality, integrity, and authentication of the unencrypted 16-byte packet header. Which mode should you choose, and what is the total overhead per packet (excluding the header)?
- **Solution:** Choose **AES-GCM** (or **ChaCha20-Poly1305**). Pass the 16-byte packet header as **AAD** so it is authenticated without being encrypted. Overhead per packet = 12 bytes (96-bit nonce) + 16 bytes (128-bit authentication tag) = **28 bytes**. Ciphertext remains 200 bytes (no padding).

**Problem 2:** An engineer encrypts a 48-byte database record using AES-128-CBC with PKCS#7 padding. How many bytes long is the resulting ciphertext (excluding the IV)?
- **Solution:** AES block size is 16 bytes. Since 48 bytes is an exact multiple of 16 ($48 = 3 \times 16$), PKCS#7 **must** append a full extra block of 16 padding bytes (each `0x10`) so unpadding is unambiguous. Total ciphertext = $48 + 16 = \mathbf{64\text{ bytes}}$.

## 14. Further Reading
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://csrc.nist.gov/publications/detail/sp/800-38d/final)
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://datatracker.ietf.org/doc/html/rfc8439)
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: Asymmetric Encryption (RSA & ECC)](./01-asymmetric-encryption-rsa-and-ecc.md)
