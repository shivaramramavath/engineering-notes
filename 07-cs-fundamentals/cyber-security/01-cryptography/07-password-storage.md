# Password Storage and Key Derivation Functions

> **Summary:** Passwords must never be stored in plaintext or hashed with fast digests like SHA-256; instead, they must be hashed using a slow, memory-hard Key Derivation Function (KDF) such as Argon2id with a unique per-user salt, aligned with NIST SP 800-63B Rev. 4.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Cryptographic Hashing & Integrity](./03-hashing-and-integrity.md) |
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
Secure password storage transforms a low-entropy human password into an irreversible verifier using a **password hashing / Key Derivation Function (KDF)**—specifically **Argon2id** (preferred), **scrypt**, or **bcrypt**—combined with a unique, random **per-user salt** (and optionally a server-side **pepper**). Unlike general-purpose hashes (SHA-256), password KDFs are deliberately **slow** and **memory-hard** (consuming megabytes of RAM per guess) to make offline brute-force attacks prohibitively expensive if a database is leaked.

## 2. Why It Exists
Humans choose predictable passwords with far less entropy than a 128-bit cryptographic key. If an attacker obtains a database dump containing unsalted hashes or fast `SHA-256` hashes, modern GPUs and ASICs can test **billions of guesses per second**, cracking common passwords in minutes. Furthermore, without per-user salts, identical passwords produce identical hashes—exposing password reuse across users and enabling precomputed **rainbow table** lookups.

## 3. Intuition & Analogy
- **Fast hash (SHA-256):** Like checking a padlock with an automated robot that tries 10 billion combinations per second.
- **Salt:** Like adding a unique, random 16-digit serial number to each user's lock so an attacker cannot reuse a precomputed cheat-sheet (**rainbow table**) across multiple accounts.
- **Memory-hard KDF (Argon2id):** Like requiring the attacker to build a 19 MB maze in RAM for *every single guess*—a legitimate login server handles a few logins per second effortlessly, while a GPU trying to run thousands of parallel guesses immediately runs out of memory bandwidth.

## 4. How It Works
```mermaid
flowchart LR
    PW["User Password"] --> KDF["Argon2id (t=iterations, m=memory, p=parallelism)"]
    Salt["Unique 128-bit Random Salt"] --> KDF
    Pepper["Optional Secret Pepper (HSM / KMS)"] -.-> KDF
    KDF --> PHC["Stored String: $argon2id$v=19$m=19456,t=2,p=1$salt$hash"]
```

1. **Registration / Password Change:**
   - Generate a fresh 128-bit (16-byte) cryptographically random **salt** from a CSPRNG.
   - Optionally combine a server-wide secret **pepper** (stored outside the database, e.g., in an HSM/KMS or environment secret) via HMAC or Argon2id's secret key parameter.
   - Run **Argon2id** with tuned parameters (e.g., OWASP minimum baseline: `m=19 MiB, t=2, p=1` or `m=46 MiB, t=1, p=1`, targeting ~100–300 ms on the auth server).
   - Store the algorithm ID, version, cost parameters, salt, and output hash in a self-describing PHC string.
2. **Verification:**
   - Parse the salt and cost parameters from the stored PHC string, recompute Argon2id on the submitted password, and compare the resulting digest in **constant time**.

**NIST SP 800-63B Rev. 4 (July 2025) Password Policy Rules:**
- **Length:** Minimum **15 characters** for single-factor (password-only) accounts; minimum **8 characters** when paired with MFA. Must support at least **64 characters** (including spaces and Unicode).
- **No Arbitrary Composition Rules:** Do **not** force uppercase + lowercase + symbol + digit rules (they lead to predictable substitutions like `P@ssw0rd1`).
- **No Forced Periodic Rotation:** Do **not** expire passwords on a fixed 90-day schedule unless a compromise is suspected.
- **Breached Password Blocklists:** Check new/changed passwords against lists of known breached, dictionary, and context-specific passwords.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Salt** | A unique, random, non-secret value (at least 128 bits) generated per user and stored alongside the hash to defeat rainbow tables and identical-hash detection. |
| **Pepper** | A secret, application-wide value stored *separately* from the database (e.g., in KMS/HSM) so a SQL-injection database dump alone cannot crack hashes offline. |
| **Memory-Hard KDF** | A KDF whose evaluation requires significant RAM (e.g., Argon2id, scrypt), neutralizing GPU/ASIC massive parallelism. |
| **Argon2id** | Winner of the Password Hashing Competition; hybrid of Argon2i (side-channel resistant) and Argon2d (GPU/ASIC resistant). |
| **bcrypt** | Classic adaptive password hash using Blowfish key setup; 72-byte password truncation limit and fixed ~4 KB memory footprint. |
| **Rainbow Table** | Precomputed time-memory trade-off table mapping hashes back to plaintexts; completely defeated by unique per-user salts. |

## 6. Worked Example / Numerical
**Why Memory Hardness Defeats GPU Parallelism (Illustrative Comparison):**
Suppose a modern GPU has 10,000 cores and 24 GB of VRAM:
- **SHA-256:** Needs negligible RAM per core. All 10,000 cores run at full speed ($\sim 10^{10}$ guesses/sec).
- **bcrypt:** Needs only ~4 KB per thread ($10,000 \times 4\text{ KB} = 40\text{ MB}$), easily fitting inside GPU SRAM/VRAM—so GPUs still parallelize well, and FPGAs/ASICs can accelerate it.
- **Argon2id (`m = 64 MiB`):**
  $$\text{Max concurrent threads in 24 GB VRAM} = \frac{24,576\text{ MiB}}{64\text{ MiB}} = 384\text{ threads}$$
  Even though the GPU has 10,000 cores, it is **memory-bound** to at most ~384 concurrent guesses—a >25x hardware bottleneck before even counting memory-bus contention.

**bcrypt 72-Byte Truncation Gotcha:**
- Standard bcrypt silently truncates passwords longer than **72 bytes** (UTF-8). If a user sets a 100-character passphrase (encouraged by NIST SP 800-63B Rev. 4's $\ge 64$-char requirement), `bcrypt` ignores characters 73–100 unless you pre-hash carefully (e.g., `SHA-512` + base64) or use **Argon2id** (which has no 72-byte limit).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Argon2id resists both GPU/ASIC cracking (memory hardness) and cache-timing side channels; salts neutralize rainbow tables; peppers protect against read-only database leaks.
- **Disadvantages:** High CPU/RAM cost per login creates a **Denial-of-Service (DoS)** vector if unauthenticated users can trigger thousands of Argon2id checks simultaneously (mitigate with rate limiting, IP/account throttling, and worker-pool caps).
- **Trade-Offs:**
  - **Argon2id vs scrypt vs bcrypt:** Argon2id is the modern gold standard (tunable time, memory, and parallelism); scrypt is also memory-hard; bcrypt is battle-tested for legacy systems (watch the 72-byte limit); PBKDF2-HMAC-SHA256 is *not* memory-hard and should only be used when strict FIPS 140-2/3 compliance requires it (with high iteration counts, e.g., 600,000+ per OWASP).

## 8. Comparison Table
| Algorithm | Memory-Hard | Configurable Parameters | Max Password Length | Primary Resistance | Current Guidance |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Argon2id** | **Yes** (tunable MiB) | `m` (memory), `t` (time), `p` (lanes) | Unlimited | GPUs, ASICs, side-channels | **First choice (OWASP / IETF RFC 9106)** |
| **scrypt** | **Yes** | `N` (CPU/mem), `r`, `p` | Unlimited | GPUs, ASICs | Strong alternative |
| **bcrypt** | No (~4 KB fixed) | `cost` ($2^{\text{cost}}$ rounds) | **72 bytes** | CPUs (weaker vs ASICs/FPGAs) | Acceptable legacy; avoid for new |
| **PBKDF2-HMAC-SHA256** | **No** | `iterations` | Unlimited | CPUs only (weak vs GPUs) | FIPS-only fallback (600k+ iters) |
| **SHA-256 (salted)** | **No** | None | Unlimited | None against brute force | **Insecure for passwords** |

## 9. Real-World Usage
- **Modern Auth Frameworks (Django, Ruby on Rails, ASP.NET, Spring Security, Auth0/Keycloak):** Support Argon2id as the primary or opt-in password hasher.
- **Password Managers (1Password, Bitwarden):** Use Argon2id (or PBKDF2-SHA256 with high iterations) to derive the master vault encryption key from the user's master password.
- **NIST SP 800-63B Rev. 4 (July 2025) Adoption:** Enterprise identity providers are phasing out 90-day forced password expiration and special-character checklists in favor of long passphrases, breached-password screening (e.g., k-anonymity HIBP checks), and MFA/passkeys.

## 10. Common Misconceptions
- **"Salts must be kept secret."** False. Salts are **not** secret—they are stored in plaintext right next to the hash in the database. Their job is to ensure uniqueness so precomputed tables fail and identical passwords don't match. (A **pepper** is the secret value stored outside the DB.)
- **"Encrypting passwords with AES is safer than hashing."** False. Encryption is reversible—if the AES key is compromised (or read from the same server), every user's plaintext password is exposed. Passwords must be **one-way hashed**.
- **"Forcing uppercase, numbers, symbols, and 90-day rotation makes passwords stronger."** False. NIST SP 800-63B Rev. 4 explicitly forbids arbitrary composition rules and forced periodic rotation because they push users toward predictable patterns (`Summer2026!`) and reuse.

## 11. Quick Revision
- Never store plaintext passwords or use fast hashes (`MD5`, `SHA-1`, `SHA-256`) for passwords.
- Use **Argon2id** (memory-hard, tunable `m`, `t`, `p`); fallback to `scrypt` or `bcrypt` (mind 72-byte limit).
- Every user gets a unique, CSPRNG-generated **salt** (128+ bits) stored with the hash to stop rainbow tables.
- A **pepper** is an optional server-side secret stored *outside* the DB (in KMS/HSM).
- **NIST SP 800-63B Rev. 4 (July 2025):** Min **15 chars** (single-factor) or **8 chars** (with MFA), support $\ge 64$ chars, no arbitrary composition rules, no forced periodic rotation, mandatory breached-password blocklists.
- **1-Minute Spoken Interview Answer:** "Passwords have low human entropy, so storing them with fast hashes like SHA-256 lets attackers crack billions of guesses per second on GPUs. Instead, we use a slow, memory-hard Key Derivation Function—specifically Argon2id—paired with a unique, random 128-bit per-user salt stored alongside the hash. The salt defeats precomputed rainbow tables and hides duplicate passwords, while Argon2id's memory requirement bottlenecks GPU and ASIC parallelism. We can also add a secret pepper stored in an HSM or KMS outside the database. For policy, NIST SP 800-63B Rev. 4 recommends 15+ characters for single-factor passwords (or 8+ with MFA), breached-password blocklists, and no arbitrary symbol rules or forced periodic rotation."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't we use SHA-256 with a salt to store user passwords?</summary>

- **Concise Answer (2–5 sentences):** While a salt stops precomputed rainbow tables, SHA-256 is designed to be extremely fast. If the database is leaked, an attacker with modern GPUs can compute billions of salted SHA-256 hashes per second against a single user's salt, cracking typical passwords quickly. Password storage requires a slow, memory-hard KDF like Argon2id.
- **Go Deeper:** Notice the difference in attacker work: a rainbow table targets *all* users at once, whereas salted fast-hash cracking targets one user at a time—which is still trivial when GPUs run at $10^{10}$ hashes/sec.
- **Likely Follow-Up:** *How slow should password hashing be?* Typically tuned to ~100–300 ms on your production auth server, balancing UX and DoS resilience against cracking cost.
- **Common Trap:** Saying "salted SHA-256 is fine because salts stop brute force." Salts stop *precomputation*, not *per-user brute force*.
</details>

<details>
<summary>2. [Basic] What is the difference between a salt and a pepper?</summary>

- **Concise Answer (2–5 sentences):** A **salt** is a unique, random, public value generated per user and stored in the database alongside the hash to prevent rainbow tables and duplicate-hash detection. A **pepper** is a single secret value shared across the application and stored *outside* the database (e.g., in an HSM or KMS) so a database-only leak cannot be cracked offline.
- **Go Deeper:** Because a pepper is kept separate from the DB, rotating a pepper requires re-hashing or versioning; in practice, encrypting the Argon2id hash with a KMS key or passing the pepper as Argon2's `secret` key achieves this cleanly.
- **Likely Follow-Up:** *If an attacker compromises the entire application server (both DB and env vars), does a pepper still help?* No—once the attacker has both the DB and the pepper, they can crack offline, which is why HSM/KMS separation is ideal.
- **Common Trap:** Using a static, hardcoded application-wide string *inside* the source code and calling it a "salt." A static value is a pepper (if secret) or useless against per-DB precomputation (if not unique per user).
</details>

<details>
<summary>3. [Basic] Why does NIST SP 800-63B Rev. 4 discourage forced 90-day password expiration and special-character rules?</summary>

- **Concise Answer (2–5 sentences):** Research shows that forcing periodic password rotation and rigid composition rules (uppercase + digit + symbol) leads users to pick predictable patterns—like incrementing `Spring2026!` to `Summer2026!`—which attackers easily guess. Instead, NIST SP 800-63B Rev. 4 mandates length (15+ chars single-factor, 8+ with MFA), spaces/Unicode support up to $\ge 64$ chars, and checking against breached-password blocklists.
- **Go Deeper:** Forced rotation should only happen when there is evidence or suspicion of a credential compromise.
- **Likely Follow-Up:** *What is the best way to check a user's password against a breached-password list without leaking the password to an external API?* Use a local bloom filter/set or the **k-anonymity** model (send only the first 5 hex chars of the SHA-1/SHA-256 hash to the API and check the returned suffix list locally).
- **Common Trap:** Quoting outdated 2003-era advice ("change passwords every 90 days and require 1 symbol").
</details>

<details>
<summary>4. [Intermediate] Why is Argon2id preferred over bcrypt and PBKDF2?</summary>

- **Concise Answer (2–5 sentences):** Argon2id is **memory-hard**, requiring megabytes of RAM per hash evaluation, which severely limits how many guesses GPUs and ASICs can run in parallel. PBKDF2 is purely CPU-bound (trivial to accelerate on GPUs), and bcrypt uses only ~4 KB of RAM and silently truncates passwords at 72 bytes.
- **Go Deeper:** Argon2id specifically combines **Argon2d** (data-dependent memory access, maximum GPU/ASIC resistance) and **Argon2i** (data-independent memory access, resisting cache-timing side channels).
- **Likely Follow-Up:** *When might you still see PBKDF2 in production?* In strict FIPS 140-2/3 environments where Argon2id is not yet an approved FIPS primitive (though NIST is evaluating memory-hard KDFs).
- **Common Trap:** Confusing Argon2i, Argon2d, and Argon2id—for password hashing, **Argon2id** is the recommended variant.
</details>

<details>
<summary>5. [Intermediate] How do you tune Argon2id parameters (`m`, `t`, `p`) in production without causing a DoS?</summary>

- **Concise Answer (2–5 sentences):** Benchmark Argon2id on your actual production auth hardware to find parameters (e.g., OWASP baseline `m=19 MiB, t=2, p=1` or `m=46 MiB, t=1, p=1`) that take ~100–300 ms without exhausting server RAM under peak concurrent logins. Protect the login endpoint with strict rate limiting, per-IP/account throttling, and a bounded worker queue so an attacker cannot OOM the server.
- **Go Deeper:** Remember: `concurrent_logins * m` equals total RAM reserved for password hashing. At `m = 64 MiB`, 100 simultaneous logins require 6.4 GB of RAM.
- **Likely Follow-Up:** *How do you upgrade Argon2id parameters for existing users?* Because the PHC string stores the parameters used at creation time, verify the user's password on login and transparently re-hash with the new parameters before updating the database.
- **Common Trap:** Setting `m = 1 GiB` on a web server with 2 GB RAM, allowing 3 simultaneous login requests to crash the process.
</details>

<details>
<summary>6. [Intermediate] What is the bcrypt 72-byte truncation issue, and why does it matter for passphrases?</summary>

- **Concise Answer (2–5 sentences):** Standard bcrypt only processes the first 72 bytes of the input password and silently discards the rest. If a user follows NIST guidance and enters a 90-character passphrase where the unique words are at the end, bcrypt ignores those trailing characters.
- **Go Deeper:** If migrating off bcrypt isn't immediately possible, some systems pre-hash with `HMAC-SHA512` or `SHA-256` (base64-encoded to 44 bytes) before passing to bcrypt—being careful to avoid null-byte truncation bugs in C libraries. Using **Argon2id** avoids the problem natively.
- **Likely Follow-Up:** *Can a user's Unicode emoji take more than 1 byte?* Yes—a 4-byte UTF-8 character consumes 4 of the 72 bytes.
- **Common Trap:** Enforcing a 64-byte minimum or encouraging long passphrases while still using raw bcrypt under the hood.
</details>

<details>
<summary>7. [Advanced] How do you safely migrate a legacy database from unsalted MD5 or salted SHA-256 passwords to Argon2id?</summary>

- **Concise Answer (2–5 sentences):** There are two clean strategies: (1) **Lazy migration on login**—when a user logs in, verify against the legacy hash, then immediately hash the plaintext password with Argon2id and overwrite the DB record; (2) **Offline wrapping**—for users who haven't logged in yet, immediately compute `Argon2id(legacy_hash)` across the entire database so even dormant accounts gain memory-hard protection right away, and unwrap/upgrade to pure Argon2id on next login.
- **Go Deeper:** The offline wrapping trick (`Argon2id(MD5(pw))`) means that if the DB leaks *before* a user logs in, the attacker still faces Argon2id's cost—and you never need to force-reset everyone's password unless a breach already occurred.
- **Likely Follow-Up:** *How do you distinguish wrapped legacy hashes from native Argon2id hashes?* Prefix or version the stored string (e.g., `legacy-md5-argon2id$...` vs `$argon2id$...`).
- **Common Trap:** Deleting or leaving legacy hashes unprotected for inactive accounts that never log in during a multi-year lazy migration.
</details>

<details>
<summary>8. [Advanced] Why does constant-time comparison still matter when verifying password hashes, even though the hash is slow?</summary>

- **Concise Answer (2–5 sentences):** Even though Argon2id takes 100+ ms, comparing the computed digest against the stored digest with a non-constant-time `==` could theoretically leak byte-level timing differences if an attacker submits a forged token or targets a fast path. Using constant-time comparison (`crypto.timingSafeEqual` / `hmac.compare_digest`) eliminates any comparison-phase timing oracle at zero cost.
- **Go Deeper:** Equally important is **username enumeration timing**: if a login endpoint returns in 2 ms for a nonexistent username and 200 ms for an existing username, attackers can enumerate valid accounts. Always run a dummy Argon2id hash when the username is not found so both paths take ~200 ms.
- **Likely Follow-Up:** *What else leaks account existence?* Different error messages ("User not found" vs "Wrong password")—always return a generic `"Invalid credentials"` message.
- **Common Trap:** Focusing only on `timingSafeEqual` for the hash bytes while skipping the dummy hash for unknown usernames.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Your auth service handles up to 50 concurrent login requests per second on a server with 8 GB RAM, and you want to reserve at most 2 GB RAM for password hashing. Using Argon2id with `m = 32 MiB`, what is the maximum number of concurrent Argon2id evaluations you can allow in your worker pool?
- **Solution:**
  $$\text{Max Concurrent Workers} = \frac{2,048\text{ MiB}}{32\text{ MiB}} = \mathbf{64\text{ concurrent evaluations}}$$
  Configure a bounded semaphore/worker pool of size $\le 64$ (and tune `t` so each evaluation completes in ~100–200 ms, sustaining 320–640 logins/sec).

**Problem 2:** Review this password policy against **NIST SP 800-63B Rev. 4 (July 2025)**:
*"Passwords must be 8–20 characters, contain at least 1 uppercase, 1 lowercase, 1 number, 1 special symbol, no spaces, and must be changed every 90 days."*
Identify all 5 violations of NIST SP 800-63B Rev. 4.
- **Solution:**
  1. **Minimum length:** 8 chars is only allowed *with MFA*; single-factor passwords require at least **15 characters**.
  2. **Maximum length too short:** Capping at 20 chars violates the requirement to support at least **64 characters**.
  3. **Forbidding spaces:** Spaces (and Unicode) must be permitted.
  4. **Composition rules:** Mandatory uppercase/lowercase/number/symbol rules are forbidden.
  5. **Forced 90-day rotation:** Periodic expiration without evidence of compromise is forbidden (and a **breached-password blocklist** check should be added).

## 14. Further Reading
- [NIST SP 800-63B Rev. 4: Digital Identity Guidelines — Authentication and Authenticator Management (July 2025)](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://datatracker.ietf.org/doc/html/rfc9106)

---
**Navigation:** [Previous: PKI and Digital Certificates](./06-pki-and-certificates.md) | [Module Index](./README.md) | [Next: Randomness & CSPRNGs](./08-randomness.md)
