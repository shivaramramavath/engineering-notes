# Message Authentication Codes (MAC) and HMAC

> **Summary:** A Message Authentication Code (MAC) uses a shared secret key to produce an authentication tag proving both data integrity and sender authenticity, with HMAC providing a provably secure hash-based construction immune to length extension attacks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Cryptographic Hashing & Integrity](./03-hashing-and-integrity.md) |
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
A **Message Authentication Code (MAC)** is a symmetric cryptographic primitive that takes a secret key $K$ and an arbitrary message $m$ and outputs a short, fixed-length **tag** $t = \text{MAC}_K(m)$. Anyone who holds the same shared secret key $K$ can recompute the tag and verify that:
1. **Integrity:** The message was not altered in transit.
2. **Authenticity:** The message originated from a party possessing $K$.

**HMAC (Hash-based MAC)**—defined in RFC 2104—is the most widely deployed MAC construction, wrapping a cryptographic hash function (such as SHA-256) in a double-hashing structure with inner and outer padded keys.

## 2. Why It Exists
A bare cryptographic hash (`SHA256(m)`) detects accidental bit flips, not an active attacker—because anyone can compute `SHA256(m')` for a forged message $m'$. Naively prepending a key (`SHA256(K || m)`) fails for Merkle-Damgård hashes due to **length extension attacks**. HMAC was designed to turn any standard hash function into a secure keyed authenticator that resists length extension and remains secure even if the underlying hash has minor collision weaknesses.

## 3. Intuition & Analogy
Imagine a tamper-evident courier pouch locked with a **shared combination seal**:
- Anyone can weigh a plain unlocked box (a bare **hash**), and if a thief swaps the contents, the thief can just write the new weight on the outside label.
- With a **MAC**, the sender and receiver share a secret formula to stamp a wax seal on the box. A thief who changes the contents cannot forge a matching wax seal without knowing the secret formula—and if they try to guess the seal byte-by-byte, the receiver checks the entire seal at once (**constant-time comparison**) so no timing clues leak.

## 4. How It Works
```mermaid
flowchart LR
    K["Secret Key K"] --> Pad["Pad/Hash K to Block Size B -> K'"]
    Pad --> I["Inner Hash: H((K' XOR ipad) || Message)"]
    M["Message (m)"] --> I
    I --> O["Outer Hash: H((K' XOR opad) || Inner_Digest)"]
    Pad --> O
    O --> Tag["HMAC Tag (e.g., 256 bits)"]
```

**HMAC Formula (RFC 2104):**
$$\text{HMAC}(K, m) = H\Big((K' \oplus \text{opad}) \;\parallel\; H\big((K' \oplus \text{ipad}) \;\parallel\; m\big)\Big)$$
- $B$: Block size of the hash function (64 bytes for SHA-256; 128 bytes for SHA-512).
- $K'$: If $|K| > B$, $K' = H(K)$; then zero-padded on the right to $B$ bytes.
- `ipad`: Byte `0x36` repeated $B$ times.
- `opad`: Byte `0x5c` repeated $B$ times.
- **Verification:** The receiver recomputes $\text{HMAC}(K, m)$ and compares it to the received tag using a **constant-time comparison** (e.g., `hmac.compare_digest` / `crypto.timingSafeEqual`).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MAC Tag** | Short fixed-length authentication value computed from a secret key and message. |
| **HMAC** | Hash-based Message Authentication Code (RFC 2104); double-nested keyed hash construction. |
| **Poly1305 / GMAC** | Fast, polynomial-evaluation one-time MACs used inside ChaCha20-Poly1305 and AES-GCM. |
| **Constant-Time Comparison** | Comparing two byte arrays in fixed time regardless of where the first mismatch occurs, preventing timing side-channels. |
| **Non-Repudiation** | Proof to a third party that a specific sender created a message; **MACs do NOT provide this** because both parties share $K$. |

## 6. Worked Example / Numerical
**Key Normalization and Block Sizing in HMAC-SHA256:**
- SHA-256 internal block size $B = 64$ bytes (512 bits); output digest size = 32 bytes (256 bits).
1. **Case A (32-byte key $K$):** Since $32 \le 64$, $K'$ is formed by appending 32 `0x00` bytes to $K$ (total 64 bytes).
2. **Case B (100-byte key $K$):** Since $100 > 64$, $K'$ is first hashed: $H(K)$ (32 bytes), then padded with 32 `0x00` bytes to 64 bytes.
3. **Why constant-time comparison matters:**
   - Naive `==` stops at the first mismatched byte. If an attacker measures response times over thousands of requests, they can guess byte 0 (256 tries), then byte 1 (256 tries), etc.—reducing a $2^{256}$ brute-force search to $32 \times 256 = 8,192$ guesses! Constant-time XOR-accumulator comparison inspects *all* 32 bytes every time.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Much faster than asymmetric digital signatures; immune to length extension attacks; relies only on the pseudorandomness (PRF) of the compression function rather than strict collision resistance (even HMAC-MD5 was not broken by MD5 collisions, though HMAC-SHA256 is standard).
- **Disadvantages:** Requires a pre-shared secret key between sender and verifier; **does not provide non-repudiation** (since the verifier also holds $K$, the verifier could have forged the tag themselves).
- **Trade-Offs:**
  - **HMAC vs AEAD (AES-GCM / ChaCha20-Poly1305):** When you need *both* confidentiality and integrity, use an AEAD cipher rather than manually stitching CBC + HMAC. Use HMAC when you only need integrity/authenticity on plaintext data (e.g., webhook signatures, JWT `HS256`, HKDF).
  - **HMAC vs Digital Signatures:** Use HMAC for internal service-to-service or single-issuer tokens (where issuer = verifier); use digital signatures when third parties must verify without holding the signing secret.

## 8. Comparison Table
| Property | Bare Hash (SHA-256) | HMAC-SHA256 | Digital Signature (Ed25519 / RSA-PSS) |
| :--- | :---: | :---: | :---: |
| **Key Required** | None | Shared Secret Key ($K$) | Asymmetric Pair ($sk$ signs, $pk$ verifies) |
| **Integrity** | Accidental only | Yes (against attackers) | Yes (against attackers) |
| **Authenticity** | No | Yes (among key holders) | Yes (publicly verifiable) |
| **Non-Repudiation** | No | **No** | **Yes** |
| **Performance** | Very Fast | Very Fast | Slower (asymmetric math) |

## 9. Real-World Usage
- **Webhook Authentication:** GitHub, Stripe, and Slack sign HTTP webhook payloads with `HMAC-SHA256` using a shared webhook secret so the receiving server can verify the request came from them.
- **API Request Signing (AWS SigV4):** Authenticates REST API requests using HMAC-SHA256 chains over derived daily/service keys.
- **JWT (`HS256`) & Cookies:** Signs stateless session tokens when the same backend service both issues and verifies the token.
- **HKDF (RFC 5869) & PBKDF2:** Uses HMAC internally as a pseudorandom function (PRF) to derive keys.

## 10. Common Misconceptions
- **"HMAC provides non-repudiation."** False. Because both sender and receiver share the exact same key $K$, a malicious receiver can forge any message and claim the sender sent it. Only asymmetric **digital signatures** provide non-repudiation.
- **"Comparing HMAC tags with standard `==` string equality is fine."** False. Standard equality short-circuits on the first mismatched byte, creating a timing side-channel leak. Always use constant-time comparison (`timingSafeEqual` / `compare_digest`).
- **"HMAC is a form of encryption."** False. HMAC does **not** encrypt the message—the message remains in plaintext alongside the tag.

## 11. Quick Revision
- A **MAC** uses a shared secret key to prove **integrity + authenticity**, but **not** confidentiality or non-repudiation.
- **HMAC** computes `H((K' ^ opad) || H((K' ^ ipad) || m))` to defeat length extension attacks.
- Always verify MAC tags using **constant-time comparison** to prevent timing attacks.
- Use **HMAC-SHA256** (or AEAD if encryption is also needed); never invent `H(key || msg)`.
- If third parties need to verify without sharing the secret key (non-repudiation), use a **digital signature** instead of HMAC.
- **1-Minute Spoken Interview Answer:** "A Message Authentication Code, or MAC, uses a shared secret key to attach an authentication tag to a message, proving both integrity and authenticity—unlike a bare hash, which anyone can recompute. HMAC is the standard construction, nesting two hash passes with inner and outer padded keys (`ipad` and `opad`), which completely prevents length extension attacks on Merkle-Damgård hashes like SHA-256. When verifying an HMAC tag, you must always use constant-time comparison so timing differences don't leak valid tag bytes. Finally, remember that HMAC does not encrypt the data and does not provide non-repudiation, since both parties share the same secret key."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does HMAC provide that a plain SHA-256 hash does not?</summary>

- **Concise Answer (2–5 sentences):** A plain SHA-256 hash is keyless, so an attacker who modifies a message can simply recompute a new SHA-256 hash to match. HMAC incorporates a shared secret key, ensuring that only parties possessing the key can generate or verify a valid tag.
- **Go Deeper:** Thus, plain hashes protect only against accidental corruption (or tampering when the hash itself is fetched over an authenticated channel), whereas HMAC provides cryptographic authenticity.
- **Likely Follow-Up:** *Does HMAC encrypt the message?* No—HMAC only produces an authentication tag; the message itself stays readable unless you also encrypt it.
- **Common Trap:** Saying HMAC makes the hash "stronger against brute force"; without the key, an attacker cannot verify guesses at all.
</details>

<details>
<summary>2. [Basic] Why can't HMAC provide non-repudiation?</summary>

- **Concise Answer (2–5 sentences):** Non-repudiation means proving to a neutral third party that only one specific sender could have created a message. Because HMAC uses a symmetric key shared by both sender and receiver, either party could have generated the tag, so neither can prove the other created it.
- **Go Deeper:** For non-repudiation (such as signing legal contracts, code releases, or TLS certificates), you must use asymmetric digital signatures (e.g., Ed25519, ECDSA, RSA-PSS) where only the signer holds the private key.
- **Likely Follow-Up:** *When is HMAC preferred over digital signatures?* In high-throughput symmetric contexts like API webhooks, session cookies, or internal microservices where sharing a secret is simpler and much faster.
- **Common Trap:** Using `HS256` (HMAC) JWTs when external third-party services need to verify tokens without being able to mint tokens themselves; external verification requires `RS256`/`ES256`/`EdDSA`.
</details>

<details>
<summary>3. [Basic] Why must HMAC tags be compared in constant time?</summary>

- **Concise Answer (2–5 sentences):** Standard equality operators (`==`) return `false` immediately upon finding the first differing byte. Over a network, an attacker can measure tiny response-time differences to guess the valid tag one byte at a time. Constant-time comparison always inspects every byte, taking identical time regardless of where a mismatch occurs.
- **Go Deeper:** In Python this is `hmac.compare_digest(a, b)`, in Node.js `crypto.timingSafeEqual(a, b)`, and in Go `hmac.Equal(a, b)`.
- **Likely Follow-Up:** *What if the two tags have different lengths?* Constant-time functions typically check length first (tag length is public metadata, e.g., always 32 bytes for HMAC-SHA256) and reject immediately if lengths differ.
- **Common Trap:** Writing a custom `for` loop that breaks early on mismatch.
</details>

<details>
<summary>4. [Intermediate] Why does HMAC use two nested hash passes with `ipad` and `opad` instead of `H(K || m)`?</summary>

- **Concise Answer (2–5 sentences):** `H(K || m)` is vulnerable to length extension attacks on Merkle-Damgård hashes like SHA-256: an attacker can append data to `m` and compute a valid new hash without knowing `K`. HMAC's outer hash wraps the inner digest with `K' ^ opad`, hiding the inner state and blocking length extension completely.
- **Go Deeper:** Additionally, the double-hash construction proves security under the weaker assumption that the hash compression function is a Pseudorandom Function (PRF), rather than requiring full collision resistance.
- **Likely Follow-Up:** *Is `H(m || K)` also insecure?* While `H(m || K)` blocks length extension, it fails if the hash has collision weaknesses (an attacker can find two colliding messages $m_1, m_2$ offline and get the same tag for both).
- **Common Trap:** Rolling your own `SHA256(key + message)` instead of calling a standard HMAC library.
</details>

<details>
<summary>5. [Intermediate] How should you combine symmetric encryption (e.g., AES-CBC) with HMAC?</summary>

- **Concise Answer (2–5 sentences):** Always use **Encrypt-then-MAC** (and use two separate keys—one for encryption, one for HMAC—derived from a master key via HKDF). Verify the HMAC over the IV and ciphertext *before* decrypting so forged ciphertexts are rejected immediately.
- **Go Deeper:** Even better, avoid manual composition entirely and use an **AEAD** cipher like AES-GCM or ChaCha20-Poly1305, which handles encryption and authentication safely in one primitive.
- **Likely Follow-Up:** *Why must the encryption key and MAC key be independent?* Reusing the same key across two different primitives can cause subtle cross-primitive algebraic interactions.
- **Common Trap:** Computing the MAC over the plaintext and encrypting both (MAC-then-Encrypt), which leaves CBC vulnerable to padding oracle attacks.
</details>

<details>
<summary>6. [Intermediate] What happens if you use a very short HMAC key or a key that is longer than the hash block size?</summary>

- **Concise Answer (2–5 sentences):** A short key (e.g., 64 bits) weakens authentication against brute-force guessing; keys should match at least the desired security level (e.g., 128–256 bits). If a key is longer than the hash block size (64 bytes for SHA-256), HMAC first hashes the key down to the digest size (32 bytes) and zero-pads it to the block size.
- **Go Deeper:** Hashing overly long keys does not break HMAC, though keys above 256 bits provide no extra security for HMAC-SHA256.
- **Likely Follow-Up:** *Can you truncate an HMAC-SHA256 tag to 128 bits?* Yes—NIST SP 800-107 permits truncating HMAC tags (commonly to 128 bits), though never below 64–96 bits for general protocols.
- **Common Trap:** Using a human-memorizable password directly as an HMAC key without running it through a KDF.
</details>

<details>
<summary>7. [Advanced] Why does ChaCha20-Poly1305 use Poly1305 instead of HMAC-SHA256 for its MAC?</summary>

- **Concise Answer (2–5 sentences):** Poly1305 is a Carter-Wegman universal hash MAC that computes polynomial evaluation modulo $2^{130}-5$, making it dramatically faster than HMAC-SHA256 on CPUs without SHA hardware acceleration. Because Poly1305 requires a fresh one-time key per message, ChaCha20 derives a unique Poly1305 key from the first block of each nonce's keystream.
- **Go Deeper:** Similarly, AES-GCM uses GHASH (polynomial multiplication in $GF(2^{128})$) for speed and single-pass hardware pipelining.
- **Likely Follow-Up:** *What happens if a Poly1305 one-time key is reused across two messages?* Just like GCM nonce reuse, reusing a Poly1305 key allows an attacker to algebraically recover the authentication key and forge tags.
- **Common Trap:** Trying to use Poly1305 as a standalone MAC with a static key; Poly1305 is strictly a **one-time** MAC that must be paired with a cipher/nonce per message.
</details>

<details>
<summary>8. [Advanced] How do you prevent replay attacks when authenticating API requests or webhooks with HMAC?</summary>

- **Concise Answer (2–5 sentences):** HMAC proves a message wasn't altered, but an attacker can capture a valid signed request and resend it later (a replay attack). To prevent replays, include a **timestamp** (and optionally a unique **nonce / request ID**) inside the HMAC-signed payload, and reject requests outside a short time window (e.g., $\pm 5$ minutes) or with previously seen nonces.
- **Go Deeper:** Stripe's webhook header (`Stripe-Signature: t=...,v1=...`) binds the timestamp `t` directly into the HMAC input `t + "." + payload`, so an attacker cannot alter `t` to extend the replay window.
- **Likely Follow-Up:** *What if you only sign the JSON body and put the timestamp in an unsigned header?* An attacker can strip and replace the timestamp header to replay an old payload indefinitely.
- **Common Trap:** Relying on HMAC alone without timestamp/nonce binding in stateless HTTP protocols.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You are building a webhook receiver for a payment provider that sends `X-Signature: <hex_hmac_sha256>` and `X-Timestamp: <unix_ts>`. Describe the exact verification steps in order to prevent tampering, timing leaks, and replay attacks.
- **Solution:**
  1. Check that `X-Timestamp` is within an acceptable freshness window (e.g., within $\pm 300$ seconds of current server UTC time); reject if expired.
  2. Reconstruct the signed string exactly as specified (e.g., `timestamp + "." + raw_request_body`).
  3. Compute `expected = HMAC_SHA256(webhook_secret, signed_string)`.
  4. Compare `expected` against `X-Signature` using a **constant-time comparison** function (`timingSafeEqual` / `compare_digest`).
  5. Optionally track seen event IDs/nonces in Redis for the 5-minute window to block same-window replays.

**Problem 2:** In HMAC-SHA512 (block size $B = 128$ bytes, digest size = 64 bytes), how is a 150-byte secret key $K$ normalized into $K'$ before XORing with `ipad` and `opad`?
- **Solution:** Since $150 > 128$, HMAC first hashes $K$ with SHA-512 to produce a 64-byte digest, then appends $128 - 64 = 64$ `0x00` bytes on the right to form the 128-byte $K'$.

## 14. Further Reading
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://datatracker.ietf.org/doc/html/rfc2104)
- [NIST FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC)](https://csrc.nist.gov/publications/detail/fips/198/1/final)
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/publications/detail/sp/800-107/rev-1/final)

---
**Navigation:** [Previous: Cryptographic Hashing & Integrity](./03-hashing-and-integrity.md) | [Module Index](./README.md) | [Next: Digital Signatures](./05-digital-signatures.md)
