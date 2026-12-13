# OWASP Top 10:2025 Overview

> **Summary:** The OWASP Top 10:2025 is the industry-standard awareness document ranking the ten most critical web application security risk categories based on vulnerability data and expert consensus.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Security Foundations](../00-foundations/README.md) |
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
The **OWASP Top 10:2025** (published by the Open Worldwide Application Security Project) is a prioritised list of the ten most critical security risk categories affecting modern web applications. Rather than a comprehensive compliance standard, it serves as a shared baseline for developers, architects, and security teams to classify weaknesses (CWEs) and prioritise remediation:

1. **`A01:2025` — Broken Access Control** (now includes Server-Side Request Forgery / SSRF)
2. **`A02:2025` — Security Misconfiguration**
3. **`A03:2025` — Software Supply Chain Failures**
4. **`A04:2025` — Cryptographic Failures**
5. **`A05:2025` — Injection**
6. **`A06:2025` — Insecure Design**
7. **`A07:2025` — Authentication Failures**
8. **`A08:2025` — Software or Data Integrity Failures**
9. **`A09:2025` — Security Logging and Alerting Failures**
10. **`A10:2025` — Mishandling of Exceptional Conditions**

---

## 2. Why It Exists
Software teams face hundreds of distinct Common Weakness Enumerations (CWEs) across codebases, frameworks, and cloud infrastructure. Without a common taxonomy:
- Engineering teams struggle to decide which bug classes deserve immediate architectural investment.
- Security scanners, bug-bounty reports, and compliance questionnaires use inconsistent naming.
- Emerging systemic risks—such as compromised third-party dependencies (`A03:2025`) or fail-open exception handlers (`A10:2025`)—go under-prioritised compared to legacy bugs.

---

## 3. Intuition & Analogy
Think of the **OWASP Top 10** like a **hospital emergency triage chart** for web applications. It does not list every possible illness a human can get, nor is it a substitute for a full medical textbook. Instead, it tells clinicians the ten conditions most likely to cause severe harm if missed—updated every few years as real-world data shifts (for example, moving SSRF into Broken Access Control and elevating Supply Chain Failures and Exceptional Conditions in 2025).

---

## 4. How It Works
OWASP compiles the Top 10 using empirical vulnerability datasets (CVEs, CWE frequencies, exploitability, and impact metrics) combined with an industry survey to capture risks not yet fully represented in automated scanners.

```mermaid
flowchart TD
    A["Empirical Vulnerability Data (CWEs, CVEs)"] --> C["Scoring: Incidence, Exploitability & Impact"]
    B["Industry & Practitioner Survey"] --> C
    C --> D["OWASP Top 10:2025 Categories (A01–A10)"]
    D --> E["Mapped Controls: Design, Code, Config & Monitoring"]
```

Key structural shifts in **2025** compared to **2021**:
- **SSRF merged into `A01:2025` (Broken Access Control):** SSRF is fundamentally an access-control failure at the server's outbound network boundary.
- **`A02:2025` (Security Misconfiguration) rose to #2:** Cloud, container, and framework defaults remain pervasive.
- **`A03:2025` (Software Supply Chain Failures):** Expanded from "Vulnerable and Outdated Components" to cover CI/CD pipelines, build systems, and dependency provenance.
- **`A10:2025` (Mishandling of Exceptional Conditions):** Highlights fail-open error paths, unhandled exceptions, and information leakage during crashes.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **OWASP** | Open Worldwide Application Security Project, a non-profit foundation producing free security standards and tools. |
| **CWE** | Common Weakness Enumeration; a community-developed list of software and hardware weakness types (e.g., CWE-89 for SQLi). |
| **CVE** | Common Vulnerabilities and Exposures; a catalogue of publicly disclosed security vulnerabilities in specific products. |
| **ASVS** | OWASP Application Security Verification Standard; a detailed, testable checklist for verifying web app security controls. |
| **Fail-Open vs. Fail-Closed** | Whether a system grants access (fail-open, dangerous) or denies access (fail-closed, safe) when an error or exception occurs. |
| **Supply Chain Failure** | Compromise or weakness introduced via third-party libraries, package registries, container base images, or CI/CD tooling. |

---

## 6. Worked Example / Numerical
Suppose an organisation triages 200 findings from a security assessment and maps each CWE to **OWASP Top 10:2025** to allocate sprint capacity:

| Finding | Count | Mapped Category | Action |
| :--- | :---: | :--- | :--- |
| Missing object-level ownership checks (IDOR) | 28 | `A01:2025` Broken Access Control | Centralise policy middleware |
| Server fetches arbitrary user-supplied URLs (SSRF) | 6 | `A01:2025` Broken Access Control | Egress allowlist + metadata block |
| Default admin console & verbose stack traces | 34 | `A02:2025` Security Misconfiguration | Hardened baseline + CI config lint |
| Unpinned npm/pip dependencies with known CVEs | 52 | `A03:2025` Software Supply Chain Failures | Lockfiles, SBOM, automated SCA |
| Unparameterised SQL query | 12 | `A05:2025` Injection | Parameterised queries everywhere |
| Exception handler returns `allow = true` on timeout | 8 | `A10:2025` Mishandling of Exceptional Conditions | Enforce fail-closed defaults |

Notice how 34 IDOR + SSRF findings (17% of total) consolidate under `A01:2025`, justifying a dedicated access-control architecture sprint.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Provides a universal, vendor-neutral vocabulary across developers, auditors, and leadership.
  - Updated to reflect modern architectures (supply chain, cloud misconfiguration, exception handling).
- **Disadvantages / Limitations:**
  - **Not a complete standard:** Passing an OWASP Top 10 check does not mean an app is secure; deeper verification requires **OWASP ASVS**.
  - **High-level grouping:** Each category bundles dozens of CWEs with different root causes and fixes.
  - **Awareness vs. Enforcement:** Reading the list does not prevent bugs without automated checks (SAST/DAST/SCA) and secure design reviews.

---

## 8. Comparison Table
| Category (`2025`) | Primary Root Cause | Key Defensive Control |
| :--- | :--- | :--- |
| `A01:2025` Broken Access Control | Missing/bypassed authorisation or outbound URL checks (SSRF) | Deny-by-default server-side policy + egress allowlists |
| `A02:2025` Security Misconfiguration | Insecure defaults, open cloud storage, verbose errors | Immutable hardened baselines, automated config scanning |
| `A03:2025` Software Supply Chain Failures | Unverified dependencies, compromised build pipelines | Lockfiles, SBOMs, signed artefacts, SCA in CI |
| `A04:2025` Cryptographic Failures | Weak algorithms, plaintext secrets, missing TLS | TLS 1.3, AES-GCM, Argon2id/bcrypt, KMS key management |
| `A05:2025` Injection | Untrusted data interpreted as code/commands | Parameterised queries, context-aware encoding, safe APIs |
| `A06:2025` Insecure Design | Missing threat modelling or flawed business logic | STRIDE threat modelling, abuse-case testing |
| `A07:2025` Authentication Failures | Weak passwords, broken session handling, missing MFA | NIST SP 800-63B Rev. 4, phishing-resistant MFA, secure cookies |
| `A08:2025` Software or Data Integrity Failures | Unverified updates, insecure deserialisation, unsigned CI/CD | Cryptographic signatures, safe data formats (JSON) |
| `A09:2025` Security Logging and Alerting Failures | Missing audit trails or unmonitored security events | Structured logs, tamper-evident SIEM, actionable alerts |
| `A10:2025` Mishandling of Exceptional Conditions | Fail-open catches, leaked stack traces, resource exhaustion | Fail-closed error handling, global safe error pages |

---

## 9. Real-World Usage
- **Secure SDLC Gates:** Engineering teams tag pull-request checklists and Jira security tickets with `A01:2025`–`A10:2025` labels to track recurring weakness classes.
- **Compliance & Vendor Assessments:** Enterprises routinely ask SaaS vendors how their SDLC addresses the OWASP Top 10:2025.
- **Developer Training:** Onboarding curricula use the Top 10 as a structured syllabus before diving into language-specific secure coding.

---

## 10. Common Misconceptions
1. **"OWASP Top 10 is a compliance standard."** — It is an *awareness document*. For formal verification and engineering requirements, use **OWASP ASVS**.
2. **"SSRF is still a separate `A10` category."** — In **OWASP Top 10:2025**, SSRF was merged into **`A01:2025` Broken Access Control**, while **`A10:2025`** became **Mishandling of Exceptional Conditions**.
3. **"Only `A05:2025` Injection matters for coders."** — Access control (`A01`), insecure design (`A06`), supply chain (`A03`), and exception handling (`A10`) cause the majority of modern breaches.

---

## 11. Quick Revision
- **OWASP Top 10:2025** ranks the 10 most critical web application security risk categories.
- **`A01:2025` Broken Access Control** holds #1 and now absorbs **SSRF**.
- **`A02:2025` Security Misconfiguration** and **`A03:2025` Software Supply Chain Failures** reflect modern cloud and CI/CD realities.
- **`A05:2025` Injection** (SQLi, XSS, command injection) remains critical and is solved by separating code from data.
- **`A10:2025` Mishandling of Exceptional Conditions** highlights fail-closed error handling.
- Use **OWASP ASVS** (not just the Top 10) when you need testable security requirements.
- **1-Minute Spoken Interview Answer:** "The OWASP Top 10:2025 is OWASP's awareness baseline ranking the ten most critical web application risks. Broken Access Control remains A01 and now includes SSRF, followed by Security Misconfiguration at A02 and Software Supply Chain Failures at A03. Injection is A05, and A10 covers Mishandling of Exceptional Conditions such as fail-open error paths. It's a prioritisation and communication tool rather than a complete standard—for full verification checklists, teams pair it with OWASP ASVS."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the OWASP Top 10, and is it a formal compliance standard?</summary>

- **Concise Answer (2–5 sentences):** The OWASP Top 10 is a prioritised awareness document listing the ten most critical web application security risk categories. It is not a formal compliance or verification standard; rather, it helps teams build shared vocabulary and prioritise remediation. For testable engineering requirements, organisations use the OWASP Application Security Verification Standard (ASVS).
- **Go Deeper:** Each Top 10 category aggregates multiple CWEs based on incidence, exploitability, and impact data.
- **Likely Follow-Up:** *What is the difference between OWASP Top 10 and OWASP ASVS?* — Top 10 is a 10-item awareness list; ASVS is a multi-level (L1/L2/L3) technical verification standard with hundreds of concrete controls.
- **Common Trap:** Claiming "our app is OWASP Top 10 certified." There is no official OWASP Top 10 certification.
</details>

<details>
<summary>2. [Basic] Which category ranks #1 in OWASP Top 10:2025, and what notable risk was merged into it?</summary>

- **Concise Answer (2–5 sentences):** `A01:2025` Broken Access Control ranks #1, and Server-Side Request Forgery (SSRF) was merged into it. Both issues stem from failing to enforce trust boundaries on what an authenticated or unauthenticated caller is permitted to access—whether an internal database record or an internal network endpoint.
- **Go Deeper:** Consolidating SSRF into `A01:2025` reinforces that outbound server requests to user-influenced destinations require strict allowlisting just like inbound API routes.
- **Likely Follow-Up:** *Why is Broken Access Control so common?* — Because authorisation logic is often scattered across controllers rather than enforced centrally with deny-by-default policies.
- **Common Trap:** Listing Injection as #1 (it dropped to `A05:2025` as frameworks adopted parameterised queries by default).
</details>

<details>
<summary>3. [Basic] How does `A05:2025` Injection differ from `A06:2025` Insecure Design?</summary>

- **Concise Answer (2–5 sentences):** Injection (`A05:2025`) is an implementation-level flaw where untrusted input is concatenated into an interpreter (SQL, HTML, OS shell) and executed as code. Insecure Design (`A06:2025`) is an architectural flaw where security controls were never designed into the workflow—for example, allowing unlimited password-reset attempts or trusting client-side price calculations.
- **Go Deeper:** You cannot "patch" Insecure Design with a one-line input sanitiser; it requires redesigning the feature using threat modelling (e.g., STRIDE).
- **Likely Follow-Up:** *Give an example of Insecure Design.* — An e-commerce checkout that reads the item price from a hidden HTML form field instead of looking it up server-side.
- **Common Trap:** Treating every vulnerability as an implementation bug that a WAF can fix.
</details>

<details>
<summary>4. [Intermediate] What changed in `A03:2025` Software Supply Chain Failures compared to older component-risk categories?</summary>

- **Concise Answer (2–5 sentences):** `A03:2025` expands beyond merely running outdated libraries with known CVEs to cover the entire software supply chain: package managers, transitive dependencies, build pipelines, container base images, and CI/CD secrets. A single compromised build plugin or typosquatted package can compromise an otherwise secure codebase.
- **Go Deeper:** Controls include lockfiles with integrity hashes, Software Bills of Materials (SBOMs), signed builds (e.g., SLSA principles), and least-privilege CI runners.
- **Likely Follow-Up:** *How does SCA help here?* — Software Composition Analysis scans dependency trees for known CVEs and licence/provenance risks during CI.
- **Common Trap:** Thinking `npm audit` alone secures the supply chain while ignoring CI/CD pipeline permissions.
</details>

<details>
<summary>5. [Intermediate] Why is `A10:2025` Mishandling of Exceptional Conditions a dedicated category?</summary>

- **Concise Answer (2–5 sentences):** Applications frequently fail in unsafe ways when unexpected inputs, timeouts, or resource exhaustion occur. Common failure modes include fail-open authentication checks in `catch` blocks, leaking stack traces or database schemas to users, and leaving partial transactions or locks open.
- **Go Deeper:** Safe exception handling requires a global exception handler that logs detailed context internally, returns a generic error to the client, and defaults to denying access.
- **Likely Follow-Up:** *What does "fail-closed" mean?* — If a security check (such as an auth service call) errors or times out, the system rejects the request rather than allowing it through.
- **Common Trap:** Catching all exceptions with `catch (Exception e) { return true; }` or returning raw exception messages in HTTP 500 JSON bodies.
</details>

<details>
<summary>6. [Intermediate] Distinguish `A07:2025` Authentication Failures from `A01:2025` Broken Access Control.</summary>

- **Concise Answer (2–5 sentences):** Authentication (`A07:2025`) verifies *who* the user is (passwords, MFA, session tokens). Access control (`A01:2025`) verifies *what* an already-identified user is allowed to do. An app can have strong MFA (`A07` passes) and still suffer from IDOR where User A reads User B's invoice (`A01` fails).
- **Go Deeper:** Both must be enforced server-side on every request; authentication establishes identity context, and authorisation evaluates policy against that context.
- **Likely Follow-Up:** *Where do session fixation and credential stuffing sit?* — Both fall under `A07:2025` Authentication Failures.
- **Common Trap:** Using "authentication" and "authorisation" interchangeably.
</details>

<details>
<summary>7. [Intermediate] How do `A04:2025` Cryptographic Failures and `A08:2025` Software or Data Integrity Failures relate?</summary>

- **Concise Answer (2–5 sentences):** `A04:2025` covers failures in protecting confidentiality and authenticity through cryptography—such as weak ciphers, hardcoded keys, or missing TLS. `A08:2025` focuses on trusting code or data whose integrity was never verified, such as unsigned auto-updates, unverified CI/CD artefacts, or insecure deserialisation.
- **Go Deeper:** Cryptographic primitives like HMAC or digital signatures (`A04`) are often the *mechanism* used to solve integrity failures (`A08`).
- **Likely Follow-Up:** *Why is insecure deserialisation under `A08:2025`?* — Because deserialising untrusted binary/object streams without integrity checks or strict type allowlists lets attackers manipulate object state or gadget chains.
- **Common Trap:** Assuming HTTPS (`A04`) protects against insecure deserialisation (`A08`)—HTTPS only protects bytes in transit, not maliciously crafted payloads from a client.
</details>

<details>
<summary>8. [Advanced] How would you operationalise the OWASP Top 10:2025 in a CI/CD pipeline?</summary>

- **Concise Answer (2–5 sentences):** Map automated controls to each category rather than relying on manual audits alone: SAST for `A05` Injection and `A10` exception handling, SCA/SBOM checks for `A03` Supply Chain, Infrastructure-as-Code scanning for `A02` Misconfiguration, and DAST/integration tests for `A01` Access Control. Pair automated gates with lightweight threat modelling (`A06`) for new features.
- **Go Deeper:** Access control (`A01`) and business-logic flaws (`A06`) are poorly detected by generic SAST tools, so automated unit/integration tests asserting negative authorisation cases (e.g., User A gets `403` on User B's resource) are essential.
- **Likely Follow-Up:** *Which Top 10 categories are hardest to catch with SAST alone?* — `A01` Broken Access Control, `A06` Insecure Design, and `A09` Logging/Alerting Failures.
- **Common Trap:** Buying a single SAST scanner and claiming full OWASP Top 10 coverage.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A web API catches a timeout from its external authorisation microservice and logs a warning, then proceeds to serve the requested user profile so customers aren't blocked. Which **OWASP Top 10:2025** category does this violate, and what is the fix?
- **Solution:** It violates **`A10:2025` Mishandling of Exceptional Conditions** (and results in **`A01:2025` Broken Access Control**). The fix is to **fail closed**: return HTTP `503 Service Unavailable` or `403 Forbidden` when the authorisation check cannot complete, and alert on the timeout (`A09:2025`).

**Problem 2:** An application allows users to upload a webhook URL, and the backend immediately sends an HTTP POST to that URL without validating whether it resolves to `169.254.169.254` or `10.0.0.0/8`. Which **OWASP Top 10:2025** category applies?
- **Solution:** **`A01:2025` Broken Access Control** (which absorbed SSRF in the 2025 edition).

---

## 14. Further Reading
- [OWASP Top 10:2025](https://owasp.org/Top10/)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [MITRE CWE Top 25](https://cwe.mitre.org/top25/)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: SQL Injection](./01-sql-injection.md)
