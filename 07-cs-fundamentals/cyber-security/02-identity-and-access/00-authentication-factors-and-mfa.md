# Authentication Factors and MFA

> **Summary:** Multi-Factor Authentication (MFA) combines two or more independent factor categories—something you know, have, or are—to stop credential-stuffing and phishing attacks, guided by NIST SP 800-63B Rev. 4.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Security Principles](../00-foundations/03-security-principles.md) |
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
**Authentication** verifies that an entity is who it claims to be using one or more **factor categories**:
1. **Knowledge Factor ("Something you know"):** Passwords, passphrases, PINs.
2. **Possession Factor ("Something you have"):** Hardware security keys (FIDO2/WebAuthn), authenticator apps (TOTP), smart cards, or SMS/phone (weakest possession factor).
3. **Inherence Factor ("Something you are"):** Biometrics (fingerprint, face recognition, iris scan)—verified locally on-device in modern systems like WebAuthn.

**Multi-Factor Authentication (MFA)** requires at least **two distinct categories** (e.g., Password + FIDO2 key, or Hardware Key + Device Biometric). Two passwords or two SMS numbers are *two-step*, not true MFA.

### NIST SP 800-63B Rev. 4 (July 2025) Password Rules
Modern password policy under **NIST SP 800-63B Rev. 4** eliminates counterproductive complexity theatre:
- **Minimum length:** At least **15 characters** for single-factor passwords (or **8 characters** when paired with MFA).
- **Maximum length & character support:** Must support **at least 64 characters**, including **spaces** and **Unicode** characters.
- **No arbitrary composition rules:** Do *not* force "1 uppercase, 1 symbol, 1 digit" (which pushes users toward predictable patterns like `Password1!`).
- **No forced periodic rotation:** Do *not* expire passwords every 60/90 days unless a compromise is suspected.
- **Mandated blocklists:** Screen new/changed passwords against **breached/common password lists** and dictionary words.
- **Rate limiting:** Throttle consecutive failed login attempts rather than locking accounts permanently (which enables DoS).

## 2. Why It Exists
Passwords alone fail at scale due to:
- **Credential Stuffing:** Attackers replay leaked username/password pairs from unrelated breaches.
- **Phishing & AiTM (Adversary-in-the-Middle):** Users type passwords (and even TOTP codes) into lookalike login pages.
- **Brute Force / Weak Choices:** Users pick short, guessable passwords when forced to rotate them frequently.

MFA—especially **phishing-resistant MFA (FIDO2/WebAuthn)**—breaks credential replay and lookalike-domain phishing.

## 3. Intuition & Analogy
Think of withdrawing cash from an ATM:
- **Card ("Something you have") + PIN ("Something you know")** = true 2FA. Someone who steals your card still lacks your PIN; someone who shoulders-surfs your PIN still lacks your card.
- **Two different PINs** = weak single-category check (both are Knowledge).
- **FIDO2/WebAuthn Passkey** is like a physical key that *refuses to fit* into any lock except the exact genuine bank branch (origin-bound cryptography), so even a clever fake storefront cannot trick you into handing over a usable secret.

## 4. How It Works
Compare **TOTP (Shared Secret)** vs. **FIDO2/WebAuthn (Phishing-Resistant Asymmetric Key)**:

```mermaid
sequenceDiagram
    participant U as User / Authenticator
    participant B as Browser
    participant S as Relying Party (Server)

    S->>B: 1. Send random challenge + rpId ("example.com")
    B->>U: 2. Pass challenge + actual TLS origin
    Note over U: Biometric/PIN unlocks device private key.<br/>Origin MUST match rpId!
    U->>B: 3. Sign(challenge + origin) with Private Key
    B->>S: 4. Return Assertion + Signature
    S->>S: 5. Verify Signature with stored Public Key
```

Why FIDO2/WebAuthn defeats phishing:
- The browser passes the **true TLS origin** (`https://evil-example.com`) to the authenticator.
- Because `evil-example.com` $\neq$ `example.com` (`rpId`), the authenticator **will not sign** the challenge—making AiTM proxy phishing ineffective.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MFA (Multi-Factor Authentication)** | Requiring two or more *independent* factor categories (Knowledge, Possession, Inherence). |
| **NIST SP 800-63B Rev. 4** | July 2025 NIST digital identity guideline defining password rules, AAL1/AAL2/AAL3, and phishing-resistant authenticators. |
| **AAL (Authenticator Assurance Level)** | NIST assurance tiers: AAL1 (single-factor), AAL2 (MFA), AAL3 (hardware-based, phishing-resistant MFA). |
| **TOTP (Time-based One-Time Password)** | RFC 6238 symmetric HMAC-based 6-digit code rotating every 30 seconds (`HMAC(secret, floor(time/30))`). |
| **FIDO2 / WebAuthn** | Open standard using device-bound or synced asymmetric keypairs (passkeys) bound to the exact RP origin. |
| **MFA Fatigue (Prompt Bombing)** | Flooding a user with push notifications until they accidentally tap "Approve." |
| **Credential Stuffing** | Automated login attempts using leaked username/password pairs from other breaches. |

## 6. Worked Example / Numerical
**Password Entropy & Brute-Force Resistance (Why Length Beats Arbitrary Complexity):**
Compare two passwords against an offline brute-force cluster testing $10^{10}$ guesses/second (if a weak hash were leaked):
1. **8-char mixed (`P@ssw0rd` style, 94 printable ASCII chars, though humans are far less random):**
   $$\text{Max keyspace} = 94^8 \approx 6.1 \times 10^{15}\text{ combinations}$$
   Worst-case time at $10^{10}$/s $\approx \frac{6.1 \times 10^{15}}{10^{10}} = 610,000\text{ s} \approx \mathbf{7\text{ days}}$ (and minutes with dictionary/mangling rules).
2. **4-word random passphrase (`correct-horse-battery-staple`, 27 chars from a 7,776-word EFF Diceware list):**
   $$\text{Keyspace} = 7,776^4 \approx 3.65 \times 10^{15},\quad \text{5 words} = 7,776^5 \approx 2.84 \times 10^{19}$$
   At $10^{10}$/s, a 5-word Diceware passphrase takes $\frac{2.84 \times 10^{19}}{10^{10}} \approx 2.84 \times 10^9\text{ s} \approx \mathbf{90\text{ years}}$—and is far easier for humans to remember without sticky notes!

*(Combined with Argon2id memory-hard hashing and breached-password blocklists per NIST SP 800-63B Rev. 4, online/offline resistance rises dramatically.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **SMS OTP:** Easy rollout, works on any phone, but vulnerable to SIM-swapping, SS7 interception, and phishing.
- **TOTP Apps:** Offline-capable, no telco dependency, but still phishable via AiTM reverse proxies.
- **Push Notifications:** High usability, but vulnerable to **MFA fatigue** unless paired with **number matching**.
- **FIDO2/WebAuthn Passkeys:** Phishing-resistant and fast, but requires account recovery planning if a user loses all devices.

## 8. Comparison Table
| MFA Method | Factor Category | Phishing-Resistant? | Key Threat | NIST AAL Fit |
| :--- | :--- | :--- | :--- | :--- |
| **SMS / Voice OTP** | Possession (weak) | No | SIM swap, SS7, phishing | Restricted / Legacy |
| **TOTP (Authenticator App)** | Possession | No | AiTM proxy phishing, seed theft | AAL2 |
| **Push + Number Matching** | Possession | Partial (stops blind prompt bombing) | Real-time AiTM social engineering | AAL2 |
| **Synced Passkey (WebAuthn)** | Possession (+ Biometric) | **Yes** (origin-bound) | Compromised cloud sync account | AAL2 |
| **Hardware Security Key (FIDO2)** | Possession (+ PIN/Bio) | **Yes** (origin-bound, non-exportable) | Physical loss (needs backup key) | **AAL3** |

## 9. Real-World Usage
- **Enterprise Workforce Auth:** Requiring hardware FIDO2 keys for cloud admins and production SSH/VPN access, with number-matching push or passkeys for general employees.
- **Consumer Apps:** Supporting passkeys alongside password managers, checking new passwords against Have I Been Pwned (k-anonymity API), and using Argon2id for storage.
- **Cross-Link:** For implementation patterns (password hashing, MFA enrolment, recovery codes, passkey ceremonies), see [Auth Patterns](../../../06-project-patterns/auth/README.md).

## 10. Common Misconceptions
- **"Password + Security Question is MFA."** False. Both are Knowledge factors ("something you know"); it is single-factor authentication.
- **"Forcing 90-day password rotation improves security."** False. NIST SP 800-63B Rev. 4 explicitly forbids scheduled rotation because users make predictable incremental changes (`Winter2025!` $\rightarrow$ `Spring2026!`).
- **"TOTP MFA is unphishable."** False. An Adversary-in-the-Middle (AiTM) reverse proxy captures the password and the 6-digit TOTP code in real time and replays both within the 30-second window.

## 11. Quick Revision
- **Three Factor Categories:** Knowledge (know), Possession (have), Inherence (are). True MFA requires $\ge 2$ *different* categories.
- **NIST SP 800-63B Rev. 4 (July 2025):** Min **15 chars** single-factor (**8 chars** with MFA), max $\ge 64$ chars with spaces/Unicode, **no** forced periodic rotation, **no** arbitrary composition rules, **mandatory** breached-password blocklists, rate-limiting over permanent lockouts.
- **Phishing Resistance:** Only **origin-bound asymmetric cryptography** (FIDO2/WebAuthn passkeys, smart cards) resists AiTM phishing.
- **Push MFA Hardening:** Always enable **number matching** + location/app context to stop MFA fatigue.
- **1-Minute Spoken Interview Answer:** "Authentication verifies identity using Knowledge, Possession, or Inherence factors, and true MFA combines at least two distinct categories. Under NIST SP 800-63B Rev. 4, modern password policy requires at least 15 characters for single-factor—or 8 with MFA—supports up to 64+ characters with spaces and Unicode, bans forced periodic rotation and arbitrary symbol rules, and mandates checking against breached-password blocklists. For the second factor, SMS is vulnerable to SIM swapping and TOTP can be phished via Adversary-in-the-Middle proxies, whereas FIDO2/WebAuthn passkeys and hardware security keys provide true phishing resistance by cryptographically binding the signature to the exact TLS origin."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three authentication factor categories, and why isn't "Password + PIN" true MFA?</summary>

- **Concise Answer (2–5 sentences):** The three categories are **Knowledge** (something you know, like a password), **Possession** (something you have, like a hardware key or phone), and **Inherence** (something you are, like a fingerprint). "Password + PIN" uses two Knowledge factors from the same category, so it is multi-step authentication, not true MFA.
- **Go Deeper:** True MFA ensures that compromising one channel (e.g., a leaked password database) does not compromise the independent physical or biometric factor.
- **Likely Follow-Up:** Is a biometric stored in a central database a good idea? *Answer:* No—local device verification (like FIDO2/Secure Enclave) is preferred so raw biometric templates never leave the user's device.
- **Common Trap:** Calling two checks from the same category (e.g., password + mother's maiden name) "2FA."
</details>

<details>
<summary>2. [Basic] Summarise NIST SP 800-63B Rev. 4 password guidelines.</summary>

- **Concise Answer (2–5 sentences):** NIST SP 800-63B Rev. 4 (July 2025) requires a minimum of **15 characters** for single-factor passwords (or **8 characters** when MFA is enforced), support for **64+ characters** including spaces and Unicode, and **breached-password blocklisting**. It explicitly prohibits forced periodic password expiration and arbitrary character-composition rules.
- **Go Deeper:** It also recommends rate-limiting failed attempts rather than permanent lockouts, and permitting password managers (do not block paste in password fields!).
- **Likely Follow-Up:** Why does blocking paste in a password field hurt security? *Answer:* It breaks password managers, forcing users to type shorter, weaker, reused passwords.
- **Common Trap:** Reciting outdated 2003 advice ("8 chars with uppercase, lowercase, number, symbol, rotated every 90 days").
</details>

<details>
<summary>3. [Basic] Why is SMS OTP considered the weakest MFA method?</summary>

- **Concise Answer (2–5 sentences):** SMS OTP is vulnerable to **SIM-swapping** (social engineering a mobile carrier to port the victim's number), **SS7/routing interception**, malware reading notifications, and real-time phishing. It should only be used as a fallback when stronger options (passkeys, hardware keys, TOTP) are unavailable.
- **Go Deeper:** SMS also depends on telco delivery reliability, which can fail during travel or outages.
- **Likely Follow-Up:** Why is TOTP better than SMS, and what weakness do they still share? *Answer:* TOTP eliminates carrier/SIM-swap risk, but both TOTP and SMS are still vulnerable to AiTM phishing proxies.
- **Common Trap:** Assuming any 6-digit code over SMS makes an account "phishing-proof."
</details>

<details>
<summary>4. [Intermediate] How does FIDO2 / WebAuthn defeat Adversary-in-the-Middle (AiTM) phishing?</summary>

- **Concise Answer (2–5 sentences):** In WebAuthn, the browser sends the server's challenge *along with the actual TLS origin* of the current page to the authenticator. The authenticator only signs the challenge if the origin matches the registered Relying Party ID (`rpId`). On a lookalike phishing domain, the origin mismatch causes the authenticator to refuse signing, so the proxy captures nothing reusable.
- **Go Deeper:** This origin binding is enforced by the browser and authenticator hardware/OS—users cannot accidentally override it like they might ignore a subtle typo in a URL.
- **Likely Follow-Up:** What is the difference between a device-bound hardware key and a synced passkey? *Answer:* Synced passkeys replicate the private key across a user's cloud ecosystem (e.g., iCloud/Google) for convenience (AAL2), while non-exportable hardware keys stay on one physical token (AAL3).
- **Common Trap:** Thinking WebAuthn sends your biometric data to the server (only a cryptographic signature is sent).
</details>

<details>
<summary>5. [Intermediate] What is MFA Fatigue (Prompt Bombing), and how do you mitigate it?</summary>

- **Concise Answer (2–5 sentences):** MFA Fatigue occurs when an attacker who already has a user's password repeatedly triggers MFA push notifications—often late at night—until the exhausted user taps "Approve" just to stop the alerts. Defenders mitigate it with **number matching** (user must type a 2-digit code shown on the login screen), displaying geo/app context, rate-limiting push requests, or migrating to FIDO2 passkeys.
- **Go Deeper:** Number matching ensures the person holding the phone is actively looking at the login screen where the prompt originated.
- **Likely Follow-Up:** Why doesn't number matching completely stop an AiTM proxy? *Answer:* If the user is tricked into visiting the AiTM proxy directly, the proxy can relay the number from the real login screen to the victim.
- **Common Trap:** Relying on simple "Approve / Deny" push buttons for privileged accounts.
</details>

<details>
<summary>6. [Intermediate] How do you design secure MFA account recovery without creating a backdoor?</summary>

- **Concise Answer (2–5 sentences):** Strong MFA recovery avoids weak fallbacks like SMS or security questions; instead, provide **one-time backup recovery codes** generated at enrolment, encourage **multiple registered authenticators** (e.g., primary + backup hardware key), or require high-assurance identity proofing / helpdesk verification with a time delay for enterprise accounts.
- **Go Deeper:** If a system enforces FIDO2 for login but allows resetting MFA via a single email link, the account's real security drops to the security of that email inbox.
- **Likely Follow-Up:** How should backup recovery codes be stored on the server? *Answer:* Hashed (just like passwords), never in plaintext, and invalidated immediately upon single use.
- **Common Trap:** Leaving an unauthenticated or email-only "disable MFA" flow that undermines AAL2/AAL3.
</details>

<details>
<summary>7. [Advanced] Compare NIST AAL1, AAL2, and AAL3.</summary>

- **Concise Answer (2–5 sentences):** **AAL1** requires single-factor authentication (e.g., password). **AAL2** requires multi-factor authentication with replay-resistant protocols (e.g., password + TOTP or synced passkey). **AAL3** requires **hardware-based, verifier-impersonation-resistant (phishing-resistant)** MFA with non-exportable private keys (e.g., FIDO2 hardware security key or PIV smart card).
- **Go Deeper:** High-risk actions (cloud root access, financial wire approvals, production deployments) should require AAL3, not just AAL2.
- **Likely Follow-Up:** Does a password + TOTP qualify for AAL3? *Answer:* No—TOTP uses a shared symmetric secret that is not verifier-impersonation-resistant.
- **Common Trap:** Assuming all MFA methods automatically meet AAL3.
</details>

<details>
<summary>8. [Advanced] Why must breached-password checking use a privacy-preserving protocol like k-anonymity rather than sending plaintext passwords to an external API?</summary>

- **Concise Answer (2–5 sentences):** Sending a user's candidate plaintext password (or its raw full hash) to an external third-party API would leak the user's password to that service and its network logs. Using **k-anonymity** (e.g., sending only the first 5 hex characters of the SHA-1 hash and checking the returned suffix list locally) verifies against billions of leaked passwords without revealing the user's password.
- **Go Deeper:** Note that SHA-1 is used *only* as a lookup index for the public breach dataset here—the application still stores the actual user password using **Argon2id** (or scrypt/bcrypt).
- **Likely Follow-Up:** What if the external breach-check API is temporarily unreachable during signup? *Answer:* Apply a deliberate availability vs. security policy (typically short timeout + local top-100k common-password list fallback so signups don't stall completely).
- **Common Trap:** Confusing the SHA-1 prefix lookup for breach checking with how passwords should be hashed in your own database.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Audit this signup password policy against **NIST SP 800-63B Rev. 4**:
- Single-factor login (no MFA required)
- Minimum length: 8 characters; Maximum length: 16 characters
- Must contain 1 uppercase, 1 digit, 1 special character; spaces disallowed
- Expires every 90 days

<details>
<summary>Solution</summary>

Every rule violates NIST SP 800-63B Rev. 4:
1. Single-factor minimum must be **15 characters** (8 is only allowed *with* MFA).
2. Maximum length must be **$\ge 64$ characters** (16 blocks passphrases).
3. Arbitrary composition rules and banning spaces must be removed (allow spaces & Unicode).
4. Forced 90-day rotation must be removed; replace with **breached-password blocklisting**.
</details>

**Problem 2:** A user has a password + TOTP app enabled, yet an attacker still logs into their account without stealing their phone. Explain the most likely attack and the exact upgrade that stops it.

<details>
<summary>Solution</summary>

- **Most Likely Attack:** **AiTM (Adversary-in-the-Middle) phishing**—the user entered both their password and 6-digit TOTP code into a lookalike reverse-proxy site, which replayed them immediately to the real server.
- **Upgrade:** Migrate to **FIDO2/WebAuthn passkeys or hardware security keys**, which cryptographically bind signatures to the genuine TLS origin.
</details>

## 14. Further Reading
- [NIST SP 800-63B Rev. 4: Digital Identity Guidelines (Authentication & Lifecycle)](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [W3C WebAuthn / FIDO2 Overview](https://fidoalliance.org/fido2/)
- [Auth Patterns (`06-project-patterns/auth/`)](../../../06-project-patterns/auth/README.md)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: SSO, SAML, OAuth, and OIDC](./01-sso-saml-oauth-oidc.md)
