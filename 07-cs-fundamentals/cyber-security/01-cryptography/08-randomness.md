# Randomness: TRNG, PRNG, and CSPRNG

> **Summary:** Cryptography depends on unpredictability; unlike standard PRNGs (which are deterministic and predictable), a Cryptographically Secure Pseudorandom Number Generator (CSPRNG) seeded from OS hardware entropy guarantees forward and backward unpredictability for keys, nonces, salts, and tokens.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Symmetric Encryption & Modes](./00-symmetric-encryption-and-modes.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
Random number generators fall into three distinct categories:
1. **TRNG (True Random Number Generator):** Harvests physical, non-deterministic noise (thermal resistor noise, ring-oscillator jitter, CPU `RDRAND`/TPM entropy).
2. **PRNG (Non-Cryptographic Pseudorandom Number Generator):** Deterministic math algorithms (like Mersenne Twister, `Math.random()`, `rand()`) designed for statistical uniformity in simulations and games—**completely predictable** once a few outputs are observed.
3. **CSPRNG (Cryptographically Secure PRNG):** Deterministic algorithms (such as ChaCha20-based DRBG or NIST `CTR_DRBG` using AES) seeded by OS hardware entropy, engineered so that observing gigabytes of output gives **zero practical ability** to predict future or past outputs.

## 2. Why It Exists
Every cryptographic primitive relies on unpredictable secrets: AES keys, ECDHE ephemeral secrets, AES-GCM nonces, password salts, CSRF tokens, and session IDs. If an attacker can predict the output of your random number generator (for instance, because you used `Math.random()` or seeded a PRNG with `time(NULL)`), they can reconstruct session tokens or private keys without ever breaking AES or ECC.

## 3. Intuition & Analogy
- **TRNG:** Flipping a physical coin in a sealed wind tunnel—genuinely unpredictable, but relatively slow to flip millions of times per second.
- **Standard PRNG (`Math.random()`):** Shuffling a deck using a simple, known formula—looks random at a glance, but if someone watches 5 cards come off the top, they can solve the formula and name every remaining card in the deck.
- **CSPRNG (`/dev/urandom`, `getrandom()`):** Using a few physical coin flips (**entropy seed**) to lock a secret key inside a ChaCha20/AES-CTR engine, which then produces an endless stream of cryptographically indistinguishable numbers at gigabytes per second.

## 4. How It Works
```mermaid
flowchart LR
    HW["Hardware Entropy (Jitter, RDRAND, Interrupts)"] --> Pool["OS Kernel Entropy Pool"]
    Pool -->|Initial 256-bit Seed| CSPRNG["CSPRNG Engine (ChaCha20 / CTR_DRBG)"]
    CSPRNG -->|Fast, Unpredictable Bytes| Apps["Apps: getrandom() / crypto.randomBytes() / secrets"]
    CSPRNG -->|Periodic Reseed| Pool
```

1. **Seeding from Entropy:** At boot, the OS kernel collects physical unpredictability (hardware RNG instructions, timing jitter, NVMe/interrupt timings) until the CSPRNG reaches 256 bits of cryptographic entropy.
2. **Expansion:** The CSPRNG uses a cryptographic primitive (e.g., ChaCha20 in modern Linux kernels, or AES-CTR_DRBG) to expand that 256-bit seed into arbitrary streams of random bytes.
3. **Backtracking & Prediction Resistance:** After generating output, the CSPRNG immediately overwrites/ratchets its internal state (**forward secrecy / backtracking resistance**), so even a future memory dump cannot recover previously generated keys or session tokens.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Entropy** | A measure of genuine physical unpredictability (measured in bits) used to seed a CSPRNG. |
| **TRNG** | True Random Number Generator; samples physical hardware noise. |
| **PRNG** | Non-cryptographic Pseudorandom Number Generator (e.g., Mersenne Twister, Xorshift); fast for simulations, unsafe for security. |
| **CSPRNG** | Cryptographically Secure PRNG; passes the "next-bit test" (polynomial-time attackers cannot predict the next bit with >50% probability). |
| **Next-Bit Test** | Formal criterion: given the first $k$ bits of a CSPRNG output, no efficient algorithm can predict bit $k+1$ better than a coin flip. |

## 6. Worked Example / Numerical
**Why `time()` Seeding and Standard PRNGs Fail (Quantified):**
Suppose a legacy service generates 128-bit password-reset tokens by seeding a 32-bit PRNG with the current Unix timestamp in seconds (`srand(time(NULL))`):
- Even if the token looks like 32 random hex characters, the entire search space is **not** $2^{128}$—it is the number of seconds in the window when the token was issued!
- A 1-hour window has only **3,600 possible seeds**. An attacker who triggers a password reset and records the approximate second can test all ~10 candidate seeds in microseconds and predict the exact token.
- Similarly, **Mersenne Twister (`MT19937`)** has a 624-word (19,937-bit) internal state: observing just **624 consecutive 32-bit outputs** allows an attacker to invert the tempering step and predict **every future and past output** with 100% accuracy.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Modern OS CSPRNGs (`getrandom()`, `/dev/urandom`, `BCryptGenRandom`, `SecRandomCopyBytes`) are both cryptographically strong and blazingly fast (hundreds of MB/s to GB/s), never blocking after initial boot seeding.
- **Disadvantages:** Early-boot embedded devices or freshly cloned VMs without hardware RNGs can suffer low initial entropy if not properly initialized (e.g., `getrandom()` blocks until seeded, preventing silent weak keys).
- **Trade-Offs:**
  - **`/dev/urandom` vs `/dev/random` (Linux):** Historically, people were told to use `/dev/random` for keys because it blocked when an "entropy counter" drained. Modern Linux kernels (5.6+) unified them around a ChaCha20 CSPRNG: once seeded, 256 bits of entropy never "wear out" cryptographically. Use `getrandom()` (or language wrappers like Python `secrets`, Node `crypto.randomBytes`, Go `crypto/rand`) rather than `/dev/random`.

## 8. Comparison Table
| Generator Type | Example | Deterministic? | Predictable from Output? | Speed | Safe for Security? |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **TRNG** | CPU `RDSEED`, ring oscillator | No | No | Slow–Moderate | Yes (used to seed CSPRNG) |
| **Non-Crypto PRNG** | `Math.random()`, `random` (MT19937), `rand()` | Yes | **Yes** (trivial to invert) | Very Fast | **No — NEVER use** |
| **OS CSPRNG** | `getrandom()`, `crypto.randomBytes()`, `secrets` | Yes (from secret seed) | **No** (computationally infeasible) | Very Fast | **Yes — always use** |

## 9. Real-World Usage
- **Language Standard Libraries (Always Use These for Security):**
  - Python: `secrets.token_bytes()` / `os.urandom()` (never `random`)
  - JavaScript / Node.js: `crypto.randomBytes()` / Web Crypto `crypto.getRandomValues()` (never `Math.random()`)
  - Java: `java.security.SecureRandom` (never `java.util.Random`)
  - Go: `crypto/rand` (never `math/rand`)
- **TLS, SSH, and Disk Encryption:** Rely on OS CSPRNGs for ephemeral ECDHE keys, session tickets, and master encryption keys.

## 10. Common Misconceptions
- **"Entropy in `/dev/urandom` 'runs out' after you read a few megabytes."** False. Once a 256-bit CSPRNG is properly seeded, it can output $2^{64}+$ bytes securely without losing cryptographic unpredictability (though kernels still mix in fresh hardware entropy periodically).
- **"UUIDv4 generated with `Math.random()` is secure for API keys."** False. A UUIDv4 is only unpredictable if generated by a **CSPRNG**; `Math.random()`-backed UUIDs can be predicted.
- **"Hashing `time.now()` with SHA-256 makes it a CSPRNG."** False. Hashing a low-entropy input (`time.now()`) does not add entropy—an attacker can hash the same candidate timestamps.

## 11. Quick Revision
- **TRNG** = physical noise; **PRNG** = fast statistical math (predictable); **CSPRNG** = cryptographic engine seeded by physical entropy.
- **Never** use `Math.random()`, Python `random`, `rand()`, or `java.util.Random` for keys, nonces, salts, or tokens.
- Always use the OS CSPRNG via `secrets` (Python), `crypto.randomBytes` / `crypto.getRandomValues` (JS), `crypto/rand` (Go), or `SecureRandom` (Java).
- **256 bits of entropy** in a CSPRNG does not "drain" with usage—use `getrandom()` / `/dev/urandom` instead of blocking `/dev/random`.
- **1-Minute Spoken Interview Answer:** "Cryptographic security collapses if keys, nonces, salts, or session tokens are predictable. Standard PRNGs like `Math.random()` or Mersenne Twister are built for statistical uniformity in simulations—if an attacker observes enough outputs, they can reconstruct the internal state and predict future values. Instead, security code must always use a CSPRNG, which is a cryptographic algorithm like ChaCha20 or AES-CTR_DRBG seeded from physical OS hardware entropy. In practice, that means calling `getrandom()`, `/dev/urandom`, or language wrappers like Python's `secrets` and Node's `crypto.randomBytes`—never rolling your own or seeding from timestamps."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a PRNG and a CSPRNG?</summary>

- **Concise Answer (2–5 sentences):** A standard PRNG (like Mersenne Twister or `Math.random()`) is designed for speed and statistical uniformity in simulations, not secrecy; observing its outputs allows an attacker to recover its internal state and predict future values. A CSPRNG uses cryptographic primitives seeded from physical entropy so that no efficient attacker can distinguish its output from true randomness or predict the next bit.
- **Go Deeper:** CSPRNGs also provide **backtracking resistance** (ratcheting state forward so a later compromise doesn't reveal past outputs).
- **Likely Follow-Up:** *Name the secure API in your primary language.* Python: `secrets`; Node/Browser: `crypto.randomBytes` / `crypto.getRandomValues`; Go: `crypto/rand`; Java: `SecureRandom`.
- **Common Trap:** Thinking `Math.random()` is safe for generating password-reset tokens or session IDs.
</details>

<details>
<summary>2. [Basic] Why is seeding a random generator with the current timestamp insecure?</summary>

- **Concise Answer (2–5 sentences):** Timestamps have very low entropy—an attacker who knows approximately when a key or token was created (e.g., within a few minutes or hours) only has to test a few thousand possible seeds to reproduce the exact same "random" output.
- **Go Deeper:** Even if you pass the timestamp through SHA-256, the output still only has ~12 bits of entropy if the attacker knows the hour, because SHA-256 is deterministic.
- **Likely Follow-Up:** *What should seed a CSPRNG instead?* Physical hardware entropy collected by the OS kernel (`RDRAND`/`RDSEED`, interrupt/clock jitter, TPM).
- **Common Trap:** Mixing `time()` + `PID` + `hostname` and assuming it's unpredictable; all three are often guessable or enumerable.
</details>

<details>
<summary>3. [Basic] What is the difference between `/dev/random` and `/dev/urandom` on modern Linux?</summary>

- **Concise Answer (2–5 sentences):** Historically, `/dev/random` blocked whenever the kernel's estimated entropy pool ran low, causing application stalls, while `/dev/urandom` never blocked (even at early boot before seeding). On modern Linux kernels (5.6+), both pull from the same ChaCha20 CSPRNG, and the `getrandom()` syscall blocks only until initial boot seeding completes and never blocks afterward.
- **Go Deeper:** The old myth that `/dev/urandom` "runs out of entropy" is false: once seeded with 256 bits of true entropy, a CSPRNG remains cryptographically secure indefinitely.
- **Likely Follow-Up:** *Which should applications call today?* `getrandom()` (which `secrets`, `crypto/rand`, and OpenSSL use automatically), or `/dev/urandom` if reading a device file.
- **Common Trap:** Using `/dev/random` in high-throughput services and causing unnecessary blocking/hangs.
</details>

<details>
<summary>4. [Intermediate] Why is an insecure PRNG particularly dangerous in ECDSA or AES-GCM?</summary>

- **Concise Answer (2–5 sentences):** In ECDSA, a predictable or repeated nonce $k$ immediately leaks the signer's permanent private key $d$. In AES-GCM, a repeated nonce leaks the XOR of two plaintexts and breaks GHASH authentication. Thus, a weak RNG doesn't just make tokens guessable—it can destroy the confidentiality and authenticity of the entire cryptosystem.
- **Go Deeper:** For this reason, modern standards prefer deterministic nonces where safe (Ed25519 for signatures) or hedged/counter-based nonces (AES-GCM with monotonic counters or XChaCha20).
- **Likely Follow-Up:** *Can you use `UUIDv4` as an AES-GCM nonce?* No—AES-GCM uses a 96-bit (12-byte) nonce, whereas UUIDv4 is 128 bits (with 122 random bits); truncating or misusing it risks collisions or format errors.
- **Common Trap:** Treating RNG quality as only relevant to key generation, forgetting that per-message nonces/IVs also depend on it.
</details>

<details>
<summary>5. [Intermediate] What happens when a Virtual Machine (VM) snapshot is cloned multiple times?</summary>

- **Concise Answer (2–5 sentences):** If a VM snapshot is captured with a frozen CSPRNG state and cloned into 10 running instances, all 10 clones start with the **exact same CSPRNG state**. If they immediately generate keys or nonces without mixing in fresh hardware entropy (e.g., via `virtio-rng` or VM-generation-ID reseeding), they can produce identical keys or collide on AES-GCM nonces.
- **Go Deeper:** Modern hypervisors expose `virtio-rng` and VM Generation IDs (`VMGENID`) so guest OS kernels detect snapshot restores and immediately reseed their CSPRNGs.
- **Likely Follow-Up:** *What about containers?* Containers share the host kernel's CSPRNG, so they don't suffer snapshot-cloning state duplication unless user-space libraries cache their own un-reseeded PRNG state across `fork()`.
- **Common Trap:** Caching a user-space PRNG state before `fork()` without `pthread_atfork` / PID-change reseeding.
</details>

<details>
<summary>6. [Intermediate] How can you generate an unbiased random integer in a range like $[0, 10)$ from random bytes?</summary>

- **Concise Answer (2–5 sentences):** Simply taking `random_byte % 10` introduces **modulo bias** because $256$ is not divisible by $10$ (values $0\text{–}5$ occur 26 times while $6\text{–}9$ occur 25 times). The correct method is **rejection sampling**: discard values $\ge 250$ (the largest multiple of 10 below 256) and retry, or use a built-in CSPRNG range function like `secrets.randbelow(10)` or `crypto.randomInt(10)`.
- **Go Deeper:** Modulo bias matters in cryptographic protocols, lotteries, and OTP/PIN generation where slight statistical skew can be exploited over many samples.
- **Likely Follow-Up:** *What is the rejection probability for `0..255` with modulus 10?* $6 / 256 \approx 2.3\%$.
- **Common Trap:** Writing `crypto.randomBytes(1)[0] % 10` in Node.js instead of `crypto.randomInt(0, 10)`.
</details>

<details>
<summary>7. [Advanced] What are "backtracking resistance" and "prediction resistance" in a CSPRNG?</summary>

- **Concise Answer (2–5 sentences):** **Backtracking resistance** (forward security) means that if an attacker compromises the CSPRNG's internal state *now*, they still cannot reconstruct any random numbers generated *in the past*. **Prediction resistance** means that if the internal state was compromised *in the past*, mixing in fresh physical entropy restores unpredictability for *future* outputs.
- **Go Deeper:** Linux's ChaCha20 CSPRNG achieves backtracking resistance via fast key-erasure (immediately overwriting the key after each block generation) and prediction resistance via continuous reseeding from hardware entropy.
- **Likely Follow-Up:** *How does NIST SP 800-90A standardize this?* In `CTR_DRBG`, `HMAC_DRBG`, and `Hash_DRBG` with explicit `reseed()` intervals.
- **Common Trap:** Assuming a CSPRNG without state ratcheting protects previously generated keys if memory is later dumped.
</details>

<details>
<summary>8. [Advanced] How did the 2008 Debian OpenSSL PRNG bug happen conceptually, and what lesson does it teach?</summary>

- **Concise Answer (2–5 sentences):** A Debian maintainer removed two lines of code that mixed uninitialized memory into OpenSSL's entropy pool to silence a Valgrind static-analysis warning—unintentionally removing almost all entropy seeding except the 15-bit process ID (`PID`). As a result, Debian OpenSSL could only generate $32,768$ distinct SSH/TLS keys!
- **Go Deeper:** The lesson is twofold: never patch cryptographic code without cryptographic review, and rely on well-tested OS CSPRNG syscalls (`getrandom()`) rather than complex user-space entropy-mixing hacks.
- **Likely Follow-Up:** *How was it mitigated once discovered?* Debian issued an advisory, blacklisted all 32,768 weak keys, and forced regeneration of affected SSH and TLS keys.
- **Common Trap:** Suppressing linter/sanitizer warnings inside crypto libraries without understanding the security invariant being satisfied.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A developer writes a password-reset feature in Node.js using:
```text
token = sha256(userId + ":" + Math.random().toString())
```
Explain why this is insecure and provide the exact secure replacement.
- **Solution:** `Math.random()` uses a non-cryptographic PRNG (xorshift128+), whose internal state can be recovered by observing a few outputs—and hashing it with `sha256` adds zero entropy. **Fix:** Generate at least 128–256 bits directly from a CSPRNG: `crypto.randomBytes(32).toString('base64url')` (and store only a SHA-256 hash of the token in the database).

**Problem 2:** You need to generate a random 6-digit numeric OTP (`000000` to `999999`) from a CSPRNG without modulo bias. How should you do it?
- **Solution:** Use a rejection-sampling CSPRNG integer helper such as Python's `f"{secrets.randbelow(1_000_000):06d}"` or Node.js `crypto.randomInt(0, 1_000_000).toString().padStart(6, '0')`. Avoid taking a 32-bit random integer `% 1_000_000` directly, which introduces slight modulo bias.

## 14. Further Reading
- [NIST SP 800-90A Rev. 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://csrc.nist.gov/publications/detail/sp/800-90a/rev-1/final)
- [Linux `random(4)` / `getrandom(2)` Man Pages](https://man7.org/linux/man-pages/man2/getrandom.2.html)
- [OWASP Cryptographic Storage Cheat Sheet (Random Number Generation)](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)

---
**Navigation:** [Previous: Password Storage & KDFs](./07-password-storage.md) | [Module Index](./README.md) | [Next: Cryptographic Failures (OWASP A04:2025)](./09-cryptographic-failures-concepts.md)
