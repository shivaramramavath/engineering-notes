# Asymmetric Encryption: RSA and ECC

> **Summary:** Asymmetric (public-key) cryptography uses a mathematically linked key pair—a public key and a private key—to enable secure encryption and key transport without a pre-shared secret, with Elliptic Curve Cryptography (ECC) achieving equivalent security to RSA at much smaller key sizes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Symmetric Encryption & Modes](./00-symmetric-encryption-and-modes.md) |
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
Asymmetric cryptography replaces the single shared secret of symmetric ciphers with a **key pair**: a **public key** $pk$ distributed openly and a **private key** $sk$ kept strictly secret. Anyone can use the recipient's public key to encrypt a message (or verify a signature), while only the holder of the matching private key can decrypt it (or create a signature). The two dominant classical families are **RSA** (based on the difficulty of factoring large integers) and **ECC** (Elliptic Curve Cryptography, based on the Elliptic Curve Discrete Logarithm Problem).

## 2. Why It Exists
Symmetric encryption requires both parties to already share a secret key—creating a chicken-and-egg problem on open networks like the internet, where a browser connects to millions of websites it has never met before. Asymmetric cryptography solves this key-distribution problem by allowing strangers to establish confidentiality and identity over an untrusted channel without first meeting in person.

## 3. Intuition & Analogy
Imagine a padlock with an open snap-lock mechanism:
- You manufacture thousands of identical open padlocks (**public key**) and hand them out to anyone in the world, while keeping the single metal key (**private key**) locked in your safe.
- Anyone can place a document in a box and snap your padlock shut. Once snapped, not even the sender can reopen it—only your private metal key can unlock the box.

## 4. How It Works
```mermaid
flowchart LR
    M["Small Secret / Session Key (K)"] --> Enc["Asymmetric Encrypt / Encapsulate with Recipient Public Key"]
    PK["Recipient Public Key (pk)"] --> Enc
    Enc --> C["Ciphertext (C)"]
    C --> Dec["Asymmetric Decrypt with Recipient Private Key"]
    SK["Recipient Private Key (sk)"] --> Dec
    Dec --> M2["Recovered Session Key (K)"]
```

1. **RSA (Rivest-Shamir-Adleman):**
   - **Key Generation:** Choose two large primes $p, q$, compute modulus $n = p \cdot q$ and $\phi(n) = (p-1)(q-1)$. Choose public exponent $e$ (commonly $65537$) and compute private exponent $d \equiv e^{-1} \pmod{\phi(n)}$.
   - **Encryption / Decryption:** Textbook RSA computes $c \equiv m^e \pmod n$ and $m \equiv c^d \pmod n$. In practice, **RSA-OAEP** (Optimal Asymmetric Encryption Padding) adds randomness and hashing before exponentiation so encrypting the same message twice yields different ciphertexts.
2. **ECC (Elliptic Curve Cryptography):**
   - Operates over points $(x, y)$ satisfying an elliptic curve equation (e.g., $y^2 = x^3 + ax + b \pmod p$ for NIST P-256, or Montgomery curve Curve25519).
   - **Scalar Multiplication:** Given a public base point $G$ and a secret integer $d$ (private key), computing $Q = d \cdot G$ is fast via double-and-add. Given $Q$ and $G$, recovering $d$ (the **ECDLP**) is computationally infeasible for classical computers.
3. **Hybrid Encryption:**
   - Because RSA/ECC are slow and size-limited (RSA-2048 with OAEP can encrypt at most ~190 bytes), real systems generate a random symmetric key $K$, encrypt the bulk data with AES-GCM/ChaCha20-Poly1305, and encrypt only $K$ with the recipient's public key (or use ECDH/KEM to derive $K$).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Public Key** | The non-secret half of an asymmetric key pair used by senders to encrypt data or verify signatures. |
| **Private Key** | The secret half kept exclusively by the owner to decrypt data or sign messages. |
| **Trapdoor One-Way Function** | A mathematical function easy to compute in one direction, hard to invert without a secret "trapdoor" (e.g., prime factors of $n$). |
| **RSA-OAEP** | Optimal Asymmetric Encryption Padding; randomized padding scheme required for secure RSA encryption. |
| **ECDLP** | Elliptic Curve Discrete Logarithm Problem; finding scalar $d$ given points $G$ and $Q = d \cdot G$. |
| **Hybrid Encryption** | Combining asymmetric cryptography (to protect a symmetric key) with symmetric AEAD (to encrypt bulk data). |

## 6. Worked Example / Numerical
**Small-Scale Textbook RSA Walkthrough (Educational Illustration Only):**
1. Choose primes $p = 61$, $q = 53$.
2. Compute $n = 61 \times 53 = 3233$, and $\phi(n) = (61 - 1)(53 - 1) = 60 \times 52 = 3120$.
3. Choose $e = 17$ (coprime to $3120$).
4. Find $d$ such that $17 \cdot d \equiv 1 \pmod{3120}$: $17 \times 2753 = 46801 = 15 \times 3120 + 1$, so $d = 2753$.
   - Public key: $(n=3233, e=17)$; Private key: $(n=3233, d=2753)$.
5. **Encrypt** plaintext $m = 65$:
   $$c = 65^{17} \bmod 3233 = 2790$$
6. **Decrypt** ciphertext $c = 2790$:
   $$m = 2790^{2753} \bmod 3233 = 65$$

**Security-Level Key Size Comparison (Classical Security Bits):**
- **112-bit security:** RSA-2048 $\approx$ ECC-224
- **128-bit security:** RSA-3072 $\approx$ ECC-256 (e.g., P-256, Curve25519)
- **256-bit security:** RSA-15360 $\approx$ ECC-512

Notice why ECC dominates modern protocols: 128-bit security requires a **256-bit** ECC key versus a **3072-bit** RSA key (12x larger).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Eliminates pre-shared secret distribution; enables digital signatures and public-key infrastructure (PKI).
- **Disadvantages:** 100x–1000x slower than symmetric encryption; large key/ciphertext sizes (especially RSA); classical RSA and ECC are both vulnerable to quantum computers running Shor's algorithm (leading to NIST PQC migration under NIST IR 8547).
- **Trade-Offs:**
  - **RSA vs ECC:** RSA verification/encryption with small $e=65537$ is fast, while RSA signing/decryption and key generation are slow; ECC offers tiny keys, fast key generation, and fast signing, making it ideal for TLS, mobile, and IoT.
  - **Direct RSA Encryption vs Key Encapsulation / ECDH:** TLS 1.3 removed static RSA key transport entirely because it lacks Forward Secrecy; ephemeral ECDHE is used instead.

## 8. Comparison Table
| Property | Symmetric (AES-256) | RSA-3072 | ECC (P-256 / Curve25519) |
| :--- | :--- | :--- | :--- |
| **Classical Security Level** | 256-bit | ~128-bit | ~128-bit |
| **Key Size** | 256 bits (32 B) | 3,072 bits (384 B) | 256 bits (32 B) |
| **Speed** | Very Fast (GB/s) | Slow (ms) | Fast for asymmetric (sub-ms) |
| **Primary Use** | Bulk data encryption | Legacy key transport, signatures | Modern key exchange (ECDHE), signatures |
| **Quantum Resistance** | Strong (128-bit vs Grover) | Broken by Shor's algorithm | Broken by Shor's algorithm |

## 9. Real-World Usage
- **Hybrid Encryption in PGP / Cloud KMS / Envelope Encryption:** AWS KMS, GCP Cloud KMS, and Age/PGP encrypt large files with a random Data Encryption Key (DEK) using AES-GCM/ChaCha20, then wrap the DEK with an asymmetric or KMS Key Encryption Key (KEK).
- **TLS Certificates:** Web servers hold RSA-2048/3072 or ECDSA P-256 certificates to prove identity during handshakes.
- **SSH Keys:** Modern `ssh-keygen` defaults to Ed25519 (an ECC signature scheme) over legacy RSA.

## 10. Common Misconceptions
- **"Asymmetric encryption is used to encrypt entire files or HTTP responses."** False. Asymmetric algorithms are too slow and size-limited; systems use **hybrid encryption** where asymmetric crypto only protects a symmetric session key.
- **"Textbook RSA ($m^e \bmod n$) is secure."** False. Without randomized padding like OAEP, textbook RSA is deterministic and malleable, leaking equality and allowing chosen-ciphertext attacks.
- **"RSA-2048 is equivalent to AES-256."** False. RSA-2048 provides roughly 112 bits of classical security; you need RSA-3072 (or ECC-256) to match AES-128, and RSA-15360 to match AES-256.

## 11. Quick Revision
- Asymmetric crypto uses a **public key** (encrypt/verify) and **private key** (decrypt/sign).
- **RSA** relies on integer factorization; **ECC** relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP).
- **ECC-256** provides ~128-bit security—the same as **RSA-3072**—with 12x smaller keys.
- Never use raw/textbook RSA; always use **RSA-OAEP** for encryption (and **RSA-PSS** for signatures).
- Real systems use **hybrid encryption**: asymmetric crypto protects a symmetric key, and AEAD encrypts the payload.
- Both RSA and ECC are broken by Shor's algorithm on a cryptographically relevant quantum computer (targeted for deprecation after 2030 per NIST IR 8547).
- **1-Minute Spoken Interview Answer:** "Asymmetric encryption uses a public-private key pair so strangers can communicate securely without a pre-shared secret. RSA relies on the difficulty of factoring large integers, while ECC relies on the elliptic curve discrete logarithm problem, giving us equivalent 128-bit security with a 256-bit ECC key instead of a 3072-bit RSA key. Because asymmetric operations are orders of magnitude slower than symmetric ciphers, we almost never encrypt bulk data directly with RSA or ECC. Instead, we use hybrid encryption: asymmetric crypto exchanges or wraps a random symmetric session key, and AES-GCM or ChaCha20-Poly1305 encrypts the actual payload."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do we use hybrid encryption instead of encrypting everything with RSA or ECC?</summary>

- **Concise Answer (2–5 sentences):** Asymmetric algorithms are 100 to 1,000 times slower than symmetric ciphers like AES and can only process small inputs (e.g., RSA-2048 with OAEP is capped at ~190 bytes). Hybrid encryption solves this by using asymmetric crypto to securely establish or wrap a small symmetric key, then using fast symmetric AEAD for the bulk data.
- **Go Deeper:** In envelope encryption (used by cloud KMS systems), each file gets a fresh 256-bit Data Encryption Key (DEK), and only that 32-byte DEK is wrapped by the asymmetric or master Key Encryption Key (KEK).
- **Likely Follow-Up:** *What happens if you rotate the KEK?* You only need to re-wrap the small DEKs, not re-encrypt terabytes of data.
- **Common Trap:** Thinking hybrid encryption is less secure than pure asymmetric encryption; the overall security is bounded by the weaker of the two, and AES-256 is actually *stronger* against quantum attacks than RSA-2048.
</details>

<details>
<summary>2. [Basic] Why does ECC use much smaller keys than RSA for the same security level?</summary>

- **Concise Answer (2–5 sentences):** The best known classical algorithms for factoring RSA moduli (the General Number Field Sieve) run in sub-exponential time, whereas the best known classical attacks on the Elliptic Curve Discrete Logarithm Problem (Pollard's rho) run in exponential time relative to key size. Therefore, RSA keys must grow much faster than ECC keys to maintain the same resistance.
- **Go Deeper:** For 128 bits of classical security, ECC needs a 256-bit key ($2^{128}$ work via Pollard's rho), while RSA needs a 3,072-bit key.
- **Likely Follow-Up:** *What are the practical benefits of smaller keys?* Smaller TLS certificates, lower bandwidth overhead during handshakes, faster mobile/IoT computation, and less battery drain.
- **Common Trap:** Thinking a 256-bit ECC key has "less security" than a 2048-bit RSA key just because 256 < 2048; 256-bit ECC (~128-bit security) is actually stronger than 2048-bit RSA (~112-bit security).
</details>

<details>
<summary>3. [Basic] Can you encrypt with a private key and decrypt with a public key?</summary>

- **Concise Answer (2–5 sentences):** No—that is a common misconception. Encrypting with a private key would provide zero confidentiality because anyone with the public key could "decrypt" it. Instead, private keys are used to create **digital signatures**, which anyone can verify with the public key.
- **Go Deeper:** In RSA, the math looks superficially symmetric ($m^d \bmod n$ vs $m^e \bmod n$), which fuels this confusion, but padding schemes differ completely: encryption uses **OAEP**, while signatures use **PSS** (and ECC signing/encryption algorithms are entirely distinct).
- **Likely Follow-Up:** *What happens if you use the same RSA key for both encryption and signing?* It can introduce cross-protocol vulnerabilities; best practice is separate keys for encryption and signing.
- **Common Trap:** Saying "signing is just encrypting a hash with your private key"—accurate only as a loose mental model for textbook RSA, and dangerously wrong for modern schemes like RSA-PSS, ECDSA, and Ed25519.
</details>

<details>
<summary>4. [Intermediate] Why is padding like RSA-OAEP mandatory for RSA encryption?</summary>

- **Concise Answer (2–5 sentences):** Textbook RSA is deterministic: encrypting the same message with the same public key always yields the same ciphertext, allowing attackers to guess short plaintexts (like "YES" or "NO") by encrypting candidates themselves. OAEP injects fresh randomness and hash-based structure so every encryption is unique and non-malleable.
- **Go Deeper:** Textbook RSA is also homomorphic ($E(m_1) \cdot E(m_2) \equiv E(m_1 \cdot m_2) \pmod n$), allowing attackers to manipulate ciphertexts algebraically. OAEP provides IND-CCA2 security (indistinguishability under adaptive chosen-ciphertext attack).
- **Likely Follow-Up:** *Why was PKCS#1 v1.5 RSA padding deprecated in favor of OAEP?* PKCS#1 v1.5 is vulnerable to Bleichenbacher's adaptive chosen-ciphertext oracle attack.
- **Common Trap:** Thinking padding in RSA is just to fill bytes to the modulus size like PKCS#7 in CBC; in RSA, padding is a core security defense.
</details>

<details>
<summary>5. [Intermediate] What is the difference between encryption with ECC and key exchange with ECC?</summary>

- **Concise Answer (2–5 sentences):** Standard ECC protocols rarely "encrypt" a message directly onto an elliptic curve point. Instead, ECC is almost always used for **ECDH/ECDHE key agreement** (deriving a shared symmetric key) or **ECDSA/EdDSA signatures**, while schemes like ECIES wrap ECDH + HKDF + AEAD into an encryption interface.
- **Go Deeper:** Mapping arbitrary plaintext onto an elliptic curve point is awkward, whereas multiplying a scalar by a curve point to derive a shared secret (ECDH) is clean, fast, and naturally integrates with AEAD.
- **Likely Follow-Up:** *Why did TLS 1.3 remove static RSA key encryption?* Static RSA lacks forward secrecy: if the server's private key is compromised years later, all past recorded traffic can be decrypted.
- **Common Trap:** Assuming ECC has a drop-in equivalent to `RSA_encrypt(msg)` without an underlying ECDH + AEAD construction.
</details>

<details>
<summary>6. [Intermediate] Why is $e = 65537$ ($2^{16} + 1$) almost universally chosen as the RSA public exponent?</summary>

- **Concise Answer (2–5 sentences):** $65537$ is prime, large enough to avoid small-exponent attacks (such as $e=3$ when padding is weak or messages are small), and has only two `1` bits in binary (`10000000000000001`), making modular exponentiation very fast during encryption and signature verification.
- **Go Deeper:** Square-and-multiply exponentiation for $e = 65537$ takes just 16 squarings and 1 multiplication, keeping public-key operations (like verifying certificates in a browser) rapid.
- **Likely Follow-Up:** *Can $d$ (the private exponent) also be chosen to be small for speed?* No—if $d$ is small ($d < N^{0.25}$), Wiener's attack can recover $d$ from the public key.
- **Common Trap:** Thinking $e$ must be kept secret; $e$ is part of the public key and is standard across millions of keys.
</details>

<details>
<summary>7. [Advanced] How does quantum computing affect RSA and ECC compared to symmetric ciphers like AES?</summary>

- **Concise Answer (2–5 sentences):** A large-scale fault-tolerant quantum computer running **Shor's algorithm** can factor large integers and solve discrete logarithms in polynomial time, completely breaking RSA and ECC. In contrast, **Grover's algorithm** only provides a quadratic speedup for unstructured search, effectively halving symmetric key strength (so AES-256 retains 128-bit quantum security).
- **Go Deeper:** Because of "Harvest Now, Decrypt Later" threats, NIST published FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA), and NIST IR 8547 designates classical RSA and ECC for deprecation after 2030 and disallowance after 2035.
- **Likely Follow-Up:** *What replaces RSA/ECC key exchange?* ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism), often deployed in hybrid mode alongside X25519.
- **Common Trap:** Saying quantum computers break *all* cryptography equally; symmetric crypto (AES-256) and hashes (SHA-256/SHA-3) remain viable with larger parameters, whereas RSA/ECC are fundamentally broken.
</details>

<details>
<summary>8. [Advanced] What is a Bleichenbacher-style attack conceptually, and how does TLS 1.3 eliminate it?</summary>

- **Concise Answer (2–5 sentences):** Bleichenbacher's attack exploits RSA PKCS#1 v1.5 decryption oracles where a server leaks whether decrypted ciphertext starts with the valid `0x00 0x02` padding bytes. Over thousands of adaptive queries, an attacker can decrypt a target ciphertext or forge a signature. TLS 1.3 eliminates it completely by removing RSA key transport and PKCS#1 v1.5 encryption.
- **Go Deeper:** Even when servers try to return generic errors, subtle timing differences in fallback random-key generation have repeatedly resurrected Bleichenbacher variants (e.g., ROBOT).
- **Likely Follow-Up:** *If an older system must use RSA encryption, what should it use?* RSA-OAEP, and ideally migrate to ECDHE or ML-KEM.
- **Common Trap:** Assuming TLS 1.3 still uses RSA for key exchange because servers still have RSA certificates; in TLS 1.3, RSA certificates are used *only* for signing the handshake transcript (RSA-PSS), never for encrypting the pre-master secret.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You need to choose an asymmetric key size for a new IoT sensor fleet that requires at least 128 bits of classical security, minimal flash storage, and fast handshake computation. Compare RSA-3072 vs ECC (P-256 / Curve25519).
- **Solution:** Choose **ECC (Curve25519 or P-256)**. Both RSA-3072 and ECC-256 provide ~128 bits of classical security, but ECC-256 keys are **32 bytes** compared to **384 bytes** for RSA-3072 (12x smaller), and ECC signing/key-agreement operations are drastically faster and lower-power than 3072-bit modular exponentiation.

**Problem 2:** Using the small textbook RSA key from Section 6 ($n = 3233, e = 17, d = 2753$), encrypt the message $m = 10$ and verify that decryption recovers $10$.
- **Solution:**
  1. Encrypt: $c = 10^{17} \bmod 3233$. Computing via square-and-multiply:
     - $10^2 = 100$
     - $10^4 = 10000 \equiv 301 \pmod{3233}$
     - $10^8 \equiv 301^2 = 90601 \equiv 77 \pmod{3233}$
     - $10^{16} \equiv 77^2 = 5929 \equiv 2696 \pmod{3233}$
     - $10^{17} \equiv 2696 \times 10 = 26960 \equiv \mathbf{1096} \pmod{3233}$.
  2. Decrypt: $1096^{2753} \bmod 3233 = \mathbf{10}$.

## 14. Further Reading
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management (Key Size Equivalences)](https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final)
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://datatracker.ietf.org/doc/html/rfc8017)
- [RFC 7748: Elliptic Curves for Security (Curve25519 / Curve448)](https://datatracker.ietf.org/doc/html/rfc7748)

---
**Navigation:** [Previous: Symmetric Encryption & Modes](./00-symmetric-encryption-and-modes.md) | [Module Index](./README.md) | [Next: Key Exchange & Forward Secrecy](./02-key-exchange.md)
