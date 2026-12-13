# Security Principles

> **Summary:** Foundational security design principles—such as Least Privilege, Defence in Depth, and Fail-Safe Defaults—guide engineers to build systems that remain resilient even when individual controls fail.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [CIA Triad](./00-cia-triad.md), [Attack Taxonomy](./02-attack-taxonomy.md) |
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
**Security design principles** (most famously formalised by Jerome Saltzer and Michael Schroeder in 1975 and expanded in NIST SP 800-160) are architecture-agnostic rules for building trustworthy systems. The core principles include:
1. **Least Privilege:** Every user, process, and service receives only the minimum permissions necessary to perform its intended task, for the shortest required duration.
2. **Defence in Depth:** Layer independent, heterogeneous controls so that if one control is bypassed, subsequent layers still prevent or detect compromise.
3. **Fail-Safe Defaults (Fail-Closed):** Base access decisions on explicit permission rather than exclusion—if an auth check crashes or times out, deny access by default.
4. **Economy of Mechanism:** Keep security-critical code and designs small, simple, and auditable.
5. **Complete Mediation:** Check every access to every object every time (do not cache authorisation decisions blindly).
6. **Open Design:** Security must not depend on keeping the algorithm or design secret (Kerckhoffs's principle); only keys/secrets are secret.
7. **Separation of Privilege:** Require multiple independent conditions or approvals (e.g., MFA, two-person rule) before granting sensitive access.
8. **Least Common Mechanism:** Minimise shared state/resources between users or tenants to prevent cross-tenant leakage.
9. **Psychological Acceptability:** Security controls must be intuitive enough that users don't bypass them out of frustration.

## 2. Why It Exists
Single-point defences always fail eventually: bugs appear in parsers, credentials get phished, and misconfigurations happen. Security principles ensure that a single failure does **not** become a total breach:
- **Least privilege** shrinks the blast radius of a compromised service.
- **Fail-safe defaults** prevent an exception or timeout from turning into an unauthenticated bypass.
- **Defence in depth** buys defenders time to detect and contain an intrusion.

## 3. Intuition & Analogy
Consider a medieval castle or modern bank vault:
- **Defence in Depth:** Moat, outer wall, gatehouse guards, inner keep, and locked vault—an intruder who crosses the moat still faces four more barriers.
- **Least Privilege:** The janitor's key opens supply closets, not the vault or CEO's office.
- **Fail-Safe Defaults:** If the electronic badge reader loses power on a vault door, the door stays **locked** (fail-closed), whereas a fire-exit door unlocks for human safety (fail-open where life safety overrides confidentiality).
- **Separation of Privilege:** Launching a critical action requires two separate keys turned simultaneously by two officers.

## 4. How It Works
In a modern web service, these principles layer together around every request:

```mermaid
flowchart LR
    U["Client Request"] --> WAF["Layer 1: Edge WAF & Rate Limit"]
    WAF --> TLS["Layer 2: TLS 1.3 + AuthN (MFA/Token)"]
    TLS --> AUTHZ["Layer 3: Complete Mediation + Fail-Closed AuthZ"]
    AUTHZ --> APP["Layer 4: Least-Privilege App Service"]
    APP --> DB["Layer 5: Parameterised Queries + Encrypted DB"]
    DB --> LOG["Layer 6: Immutable Audit Logs & Alerts"]
```

Notice how **independent** layers complement one another:
- If an attacker bypasses the WAF (Layer 1), TLS + AuthN (Layer 2) and AuthZ (Layer 3) still block them.
- If a bug exists in the app (Layer 4), the database user only has `SELECT`/`INSERT` on one schema (Least Privilege) and cannot `DROP TABLE` or read other tenants.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Least Privilege** | Granting only the minimum permissions needed for a specific task and duration. |
| **Defence in Depth** | Applying multiple independent layers of security controls across network, host, app, and data. |
| **Fail-Safe Defaults** | Default-deny posture where access is denied unless explicitly permitted, including on errors. |
| **Fail-Open vs. Fail-Closed** | Fail-open permits traffic/access on failure (prioritises availability/safety); fail-closed blocks on failure (prioritises confidentiality/integrity). |
| **Complete Mediation** | Verifying authorisation on every single access request rather than trusting prior checks. |
| **Separation of Duties (SoD)** | Splitting sensitive tasks across multiple roles/users so no single entity can abuse or conceal fraud. |
| **Kerckhoffs's Principle** | A cryptosystem should be secure even if everything about the system, except the key, is public knowledge. |
| **Security by Obscurity** | Relying on secrecy of design/implementation as the primary control (an anti-pattern). |

## 6. Worked Example / Numerical
**Blast-Radius Reduction via Least Privilege & Defence in Depth:**
Suppose an e-commerce platform has **4 microservices** (`auth`, `catalog`, `orders`, `payments`) sharing one database cluster:
- **Design A (Flat / Shared Admin):** All 4 services connect using a single `db_admin` credential with full read/write on all 4 schemas.
  - *Probability of compromise:* If any one service has an injection or SSRF bug, **100% (4/4)** of schemas—including payment tokens and password hashes—are exposed.
- **Design B (Least Privilege + Segmentation):** Each service has its own DB role restricted to its own schema, and `payments` sits in an isolated network segment requiring mTLS.
  - *Blast radius:* Compromising `catalog` exposes **only** public product listings (**1/4** schemas, zero PII/PCI data).
  - *Quantitative effect:* If independent layer bypass probabilities are $p_1 = 0.10$ (edge filter), $p_2 = 0.05$ (service AuthZ), and $p_3 = 0.02$ (DB role restriction), the combined probability of an unmitigated breach across all three independent layers drops to:
    $$P_{\text{breach}} = 0.10 \times 0.05 \times 0.02 = 0.0001\ (0.01\%)$$

## 7. Advantages, Disadvantages & Trade-Offs
- **Defence in Depth vs. Complexity:** Too many overlapping layers can violate **Economy of Mechanism**, creating misconfigurations (`A02:2025`), latency, and operational toil. Layers should be *independent and purposeful*, not redundant bloat.
- **Fail-Closed vs. Availability:** If an external authorisation service crashes and every API fails closed, a single dependency outage takes down the entire platform. Teams mitigate this with high-availability policy engines or local signed-policy evaluation.
- **Least Privilege vs. Velocity:** Overly granular IAM policies can slow down developers if there is no automated workflow for requesting temporary just-in-time (JIT) elevation.

## 8. Comparison Table
| Principle | Primary Goal | Concrete Example | Common Anti-Pattern |
| :--- | :--- | :--- | :--- |
| **Least Privilege** | Limit blast radius | Container runs as non-root; IAM role scoped to 1 S3 bucket | Running services as `root` or `AdministratorAccess` |
| **Defence in Depth** | Eliminate single point of failure | WAF + mTLS + RBAC + DB encryption + SIEM | Relying solely on a corporate VPN ("hard shell, soft centre") |
| **Fail-Safe Defaults** | Safe behaviour on error/unknown | `default: deny` in firewall & RBAC middleware | `try { checkAuth() } catch { allow() }` |
| **Open Design** | Avoid fragile secrecy | Standard AES-256-GCM / TLS 1.3 with strong keys | Custom XOR obfuscation ("nobody knows our algorithm") |
| **Complete Mediation** | Prevent stale/bypassed checks | Re-checking permissions on every API call | Checking role only at login and trusting client-side flags |

## 9. Real-World Usage
- **Kubernetes / Containers:** Non-root `SecurityContext`, read-only root filesystems, dropped Linux capabilities (`CAP_NET_RAW`, etc.), and `NetworkPolicy` default-deny rules implement Least Privilege and Defence in Depth.
- **Cloud IAM:** AWS/GCP/Azure recommend short-lived roles, permission boundaries, and Just-In-Time (JIT) privileged access instead of standing admin keys.
- **API Gateways & Auth Middleware:** Default-deny routing where every endpoint requires explicit authentication/authorisation annotations rather than opting in per route.

## 10. Common Misconceptions
- **"Defence in depth means buying two firewalls from the same vendor."** False. Homogeneous layers share the same bugs; true defence in depth uses **diverse, independent** controls across different layers (network, identity, application, data).
- **"Security by obscurity is completely useless."** Nuance: Obscurity must **never** be your *primary* control (violates Open Design), though reducing noisy exposure (e.g., not advertising exact server versions in HTTP headers) can be a minor secondary friction layer.
- **"Fail-closed is always better than fail-open."** False. In safety-critical or life-safety systems (e.g., hospital emergency access or physical fire doors), fail-open may be required so an outage does not endanger human life.

## 11. Quick Revision
- **Least Privilege:** Minimum permissions, minimum scope, minimum duration (JIT).
- **Defence in Depth:** Multiple independent layers (prevent, detect, respond) so one failure isn't fatal.
- **Fail-Safe Defaults:** Deny by default; on error/timeout, fail closed for security (unless life-safety requires fail-open).
- **Complete Mediation:** Check auth on *every* request, not just at login.
- **Open Design (Kerckhoffs):** Assume the attacker knows your architecture and algorithms; only cryptographic keys and credentials stay secret.
- **Economy of Mechanism & Psychological Acceptability:** Keep security simple and usable so engineers and users don't work around it.
- **1-Minute Spoken Interview Answer:** "Security design principles—originally formalised by Saltzer and Schroeder—help us build systems that survive individual failures. The three I apply most in architecture are Least Privilege, Defence in Depth, and Fail-Safe Defaults. Least Privilege ensures every service and user has only the minimum permissions needed, shrinking the blast radius if compromised. Defence in Depth layers independent controls—like edge rate-limiting, mTLS, application RBAC, parameterised queries, and audit logging—so no single bug causes a full breach. Finally, Fail-Safe Defaults means defaulting to deny, even when an auth check errors or times out, while keeping controls simple and usable so teams don't bypass them."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain Least Privilege and give two practical examples in backend engineering.</summary>

- **Concise Answer (2–5 sentences):** Least Privilege means granting a user, service, or process only the minimum permissions required to do its job, and only for as long as needed. Examples include running a web app's database connection with `SELECT/INSERT/UPDATE` on its own tables (no `DROP` or superuser rights), and scoping a CI/CD deploy role to a single staging bucket rather than full cloud admin.
- **Go Deeper:** Combine Least Privilege with **Just-In-Time (JIT)** access for engineers—no standing production write access; engineers request time-bound elevation with an audit ticket.
- **Likely Follow-Up:** How does Least Privilege relate to `A01:2025` Broken Access Control? *Answer:* Over-privileged roles and missing object-level checks are primary causes of Broken Access Control.
- **Common Trap:** Confusing Least Privilege (authorisation scope) with Authentication (verifying identity).
</details>

<details>
<summary>2. [Basic] What is Defence in Depth, and why isn't a strong perimeter firewall enough?</summary>

- **Concise Answer (2–5 sentences):** Defence in Depth layers multiple independent controls across network, host, identity, application, and data tiers so a single bypass doesn't lead to total compromise. A perimeter firewall isn't enough because legitimate web traffic (HTTPS) must pass through it, and threats can also arrive via phishing, compromised third-party dependencies, or malicious insiders.
- **Go Deeper:** Effective defence in depth pairs *preventive* controls (mTLS, RBAC) with *detective* controls (EDR, SIEM alerts) and *corrective* controls (immutable backups).
- **Likely Follow-Up:** What is the downside of excessive defence in depth? *Answer:* Added latency, operational complexity, and higher chance of misconfiguration.
- **Common Trap:** Stacking identical controls at the same layer (e.g., two identical WAF rulesets) instead of independent layers.
</details>

<details>
<summary>3. [Basic] Explain Fail-Safe Defaults (Fail-Closed vs. Fail-Open) with an example of each.</summary>

- **Concise Answer (2–5 sentences):** Fail-Safe Defaults means access is denied unless explicitly permitted, especially when a component fails or returns an unexpected error. An API authorisation middleware should **fail closed** (return `403`/`503`) if the policy service is unreachable, whereas a non-critical inline spam filter or a physical fire-exit door might **fail open** to preserve availability or human safety.
- **Go Deeper:** Always inspect `try/catch` blocks around auth checks—catching an exception and continuing execution is a classic fail-open bug (`A10:2025` Mishandling of Exceptional Conditions).
- **Likely Follow-Up:** Which OWASP Top 10:2025 category relates directly to fail-open error handling? *Answer:* `A10:2025` Mishandling of Exceptional Conditions.
- **Common Trap:** Claiming systems should *always* fail closed without considering availability/safety requirements.
</details>

<details>
<summary>4. [Intermediate] What is Complete Mediation, and how do JWTs challenge it?</summary>

- **Concise Answer (2–5 sentences):** Complete Mediation requires checking authorisation on every single access request rather than caching permission decisions indefinitely. Long-lived stateless JWTs challenge this because embedded claims (like `role: admin`) remain trusted until expiry even if the user's role was revoked on the server.
- **Go Deeper:** Teams restore Complete Mediation for JWTs by keeping access tokens very short-lived (e.g., 5–15 minutes), checking a fast revocation/session store for sensitive actions, or using opaque reference tokens.
- **Likely Follow-Up:** What is a TOCTOU (Time-of-Check to Time-of-Use) bug in relation to Complete Mediation? *Answer:* Checking permissions at time $T_1$ and performing the action at $T_2$ after the underlying state/permission has changed.
- **Common Trap:** Assuming checking authentication once at login satisfies Complete Mediation for subsequent API calls.
</details>

<details>
<summary>5. [Intermediate] Explain Kerckhoffs's Principle (Open Design) and why "Security by Obscurity" fails.</summary>

- **Concise Answer (2–5 sentences):** Kerckhoffs's Principle states that a security system should remain secure even if attackers know the full design and source code, provided the cryptographic keys remain secret. Security by obscurity fails because designs, client code, and internal endpoints are easily reverse-engineered or leaked, leaving zero protection once discovered.
- **Go Deeper:** Publicly scrutinised standards like AES and TLS 1.3 are far stronger than proprietary algorithms because thousands of cryptanalysts have tested them for flaws.
- **Likely Follow-Up:** Is hiding admin URLs (e.g., `/secret-admin-9x2a`) acceptable? *Answer:* Only as minor noise reduction; it must still be protected by full authentication, MFA, and network/RBAC controls.
- **Common Trap:** Confusing Open Design with making *keys* or *credentials* public.
</details>

<details>
<summary>6. [Intermediate] How does Separation of Privilege / Separation of Duties prevent insider fraud?</summary>

- **Concise Answer (2–5 sentences):** Separation of Duties splits a high-risk workflow across two or more independent roles so no single person can both execute and conceal an unauthorised action. For example, in software delivery, the engineer who writes code cannot approve their own pull request or deploy directly to production without peer review and automated CI checks.
- **Go Deeper:** In cloud environments, root/billing admins are separated from day-to-day infrastructure operators, and database admins are separated from application audit log admins.
- **Likely Follow-Up:** How does MFA embody Separation of Privilege? *Answer:* It requires two independent factors (e.g., password + hardware token) rather than one condition.
- **Common Trap:** Implementing Separation of Duties only on paper while sharing a single generic `admin` account among team members.
</details>

<details>
<summary>7. [Advanced] How do Economy of Mechanism and Psychological Acceptability conflict with naive security hardening?</summary>

- **Concise Answer (2–5 sentences):** Adding complex, rigid rules (like 16-character passwords rotated every 30 days with arbitrary symbol rules, or 10-step VPN approvals) violates both Economy of Mechanism and Psychological Acceptability. Users respond by writing passwords on sticky notes, reusing patterns, or routing around official tools ("shadow IT"), which lowers real-world security.
- **Go Deeper:** NIST SP 800-63B Rev. 4 explicitly applies Psychological Acceptability by banning forced periodic rotation and arbitrary composition rules, favouring long passphrases, password managers, and phishing-resistant MFA (passkeys/FIDO2).
- **Likely Follow-Up:** How can you maintain high security without hurting Psychological Acceptability? *Answer:* Use SSO + hardware passkeys/WebAuthn, automated secrets management, and secure-by-default frameworks.
- **Common Trap:** Designing security controls purely for compliance checkboxes without considering developer or user ergonomics.
</details>

<details>
<summary>8. [Advanced] What is Least Common Mechanism, and how does it apply to multi-tenant cloud architectures?</summary>

- **Concise Answer (2–5 sentences):** Least Common Mechanism means minimising shared infrastructure, memory, caches, or credentials between different users or tenants. In multi-tenant cloud systems, sharing a global cache key without tenant prefixing, sharing CPU/cache hardware without isolation, or sharing one database connection pool without tenant context can cause cross-tenant data leaks or noisy-neighbour DoS.
- **Go Deeper:** Strong isolation patterns include per-tenant encryption keys (envelope encryption), row-level security (RLS) or schema-per-tenant databases, and dedicated microVMs (e.g., Firecracker) for untrusted code execution.
- **Likely Follow-Up:** Give an example of a vulnerability caused by violating Least Common Mechanism. *Answer:* Cache poisoning / cross-tenant data leak when a CDN or Redis key omits the `tenant_id` or `user_id`.
- **Common Trap:** Assuming multi-tenant isolation only requires checking `tenant_id` in the application controller while sharing global caches or temp directories.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You review the following pseudocode for an API authorisation check. Which security principle(s) does it violate, and how do you fix it?
```pseudo
function canAccessDocument(user, docId):
    try:
        return policyService.check(user.id, docId)
    catch TimeoutException:
        log.warn("Policy service timed out, allowing temporarily")
        return true
```

<details>
<summary>Solution</summary>

- **Violated Principle:** **Fail-Safe Defaults (Fail-Closed)**. On a timeout, the function fails open (`return true`), allowing any attacker who can induce a timeout (or exploit a transient outage) to bypass authorisation (`A10:2025` Mishandling of Exceptional Conditions).
- **Fix:** Return `false` in the `catch` block (fail closed), and ensure `policyService` has high availability, short timeouts, and circuit breakers.
</details>

**Problem 2:** An engineering team deploys 12 microservices where every service connects to AWS S3 using the same shared IAM user with `s3:*` on `*`. Identify three violated principles.

<details>
<summary>Solution</summary>

1. **Least Privilege:** Services have `s3:*` on all buckets (`*`) instead of only the specific actions and bucket prefixes they need.
2. **Least Common Mechanism:** All 12 services share one static credential; if one service leaks it, all 12 are compromised and attribution in logs is impossible.
3. **Defence in Depth:** No per-service identity isolation or short-lived IAM roles (e.g., IRSA / workload identity).
</details>

## 14. Further Reading
- [Saltzer & Schroeder (1975): The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/)
- [NIST SP 800-160 Vol. 1 Rev. 1: Engineering Trustworthy Secure Systems](https://csrc.nist.gov/pubs/sp/800/160/v1/r1/final)
- [OWASP Top 10:2025 (`A10:2025` Mishandling of Exceptional Conditions)](https://owasp.org/Top10/)

---
**Navigation:** [Previous: Attack Taxonomy](./02-attack-taxonomy.md) | [Module Index](./README.md) | [Next: Threat Actors](./04-threat-actors.md)
