# Attack Taxonomy

> **Summary:** An attack taxonomy classifies cyber attacks by intent, interaction, origin, and target layer so defenders can design matching detection and prevention controls.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [CIA Triad](./00-cia-triad.md), [Threats, Vulnerabilities, and Risk](./01-threats-vulnerabilities-and-risk.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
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
An **attack taxonomy** is a structured classification of security attacks across multiple axes:
1. **Passive vs. Active:** Does the attacker merely observe data (**passive**, e.g., eavesdropping) or alter/disrupt state (**active**, e.g., injection, DoS, tampering)?
2. **Insider vs. Outsider:** Does the attack originate from an entity with authorised access (**insider**, malicious or negligent) or from outside the trust boundary (**outsider**)?
3. **Target Layer / Vector:** Network (spoofing, DDoS), Application (SQLi, XSS), Endpoint (malware), Supply Chain (compromised dependencies), or Human (phishing, pretexting).
4. **Targeted vs. Opportunistic:** Customised against a specific organisation vs. automated internet-wide scanning for known misconfigurations.

## 2. Why It Exists
Defenders cannot build effective controls if every incident is treated as a unique surprise. Classifying attacks reveals **which defensive layer stops which class**:
- **Passive eavesdropping** is defeated by encryption (TLS 1.3), not by firewalls alone.
- **Active tampering** requires integrity checks (AEAD/HMAC) and input validation.
- **Insider misuse** is not stopped by a perimeter firewall; it requires least privilege, RBAC, and behavioural auditing.

## 3. Intuition & Analogy
Think of securing a bank branch:
- A **passive attack** is someone across the street using binoculars to read PINs or count cash deliveries—nothing is broken, and alarms don't ring, so you need privacy blinds (**encryption**).
- An **active attack** is someone trying to pick the vault lock or jam the front doors—it leaves traces and requires locks, guards, and cameras (**authentication, integrity checks, availability controls**).
- An **insider attack** is a teller with a valid badge abusing their access—only **separation of duties** and **audit logs** catch it.

## 4. How It Works
Defenders map each attack category to a primary defensive strategy:

```mermaid
flowchart TD
    AT["Attack Taxonomy"]
    P["Passive: Eavesdropping, Traffic Analysis"]
    AC["Active: Modification, Replay, Injection, DoS"]
    IN["Origin: Insider vs Outsider"]
    LY["Layer: Network, App, Endpoint, Human, Supply Chain"]

    AT --> P --> P1["Defence: Encryption (TLS 1.3), Traffic Padding"]
    AT --> AC --> AC1["Defence: AEAD/HMAC, Input Validation, Rate Limiting"]
    AT --> IN --> IN1["Defence: Least Privilege, MFA, Separation of Duties, DLP"]
    AT --> LY --> LY1["Defence: Defence in Depth across Layers"]
```

### The Four Classic Network Attack Categories (RFC 4949 / Stallings)
- **Interception (Confidentiality):** Passive sniffing of unencrypted traffic.
- **Modification (Integrity):** Active alteration of messages in transit.
- **Fabrication / Masquerade (Authenticity):** Injecting forged packets or impersonating a legitimate entity.
- **Interruption (Availability):** Blocking or flooding communications so legitimate traffic cannot pass.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Passive Attack** | Attacker observes or monitors system/network data without altering system resources or state. |
| **Active Attack** | Attacker attempts to alter system resources, inject/modify data, or disrupt availability. |
| **Insider Threat** | Risk posed by employees, contractors, or partners who have legitimate access and misuse it (maliciously or accidentally). |
| **Attack Surface** | The sum of all exposed endpoints, ports, APIs, identities, and human processes an attacker can interact with. |
| **Attack Vector** | The specific path or mechanism used to reach and exploit a vulnerability. |
| **Replay Attack** | Active attack where valid captured data (e.g., an authentication token) is resent to impersonate the original sender. |
| **Supply Chain Attack** | Compromising a trusted upstream vendor, build pipeline, or third-party library to reach downstream targets. |

## 6. Worked Example / Numerical
**Attack Surface & Classification Exercise:**
Consider an internal HR portal moved to the public internet:
- **Before (Internal VPN only):** Exposed to ~500 employees (**Insider** surface).
- **After (Public internet, no WAF, password-only):** Exposed to millions of external scanners (**Outsider** surface) plus 500 insiders.

Classify three observed events on this portal:
1. *Event 1:* A rogue Wi-Fi hotspot captures unencrypted HTTP session cookies (if TLS were missing).
   - **Class:** Passive (Interception), Outsider, Network layer.
   - **Fix:** Enforce HTTPS (TLS 1.3) + `Secure`/`HttpOnly` cookie flags.
2. *Event 2:* An automated script replays a captured API request 10,000 times to exhaust database connections.
   - **Class:** Active (Interruption / Replay), Outsider, Application layer.
   - **Fix:** Nonces/timestamps or idempotency keys + rate limiting.
3. *Event 3:* An HR contractor exports the entire payroll CSV at 2:00 AM before their contract ends.
   - **Class:** Active (Exfiltration), Malicious Insider, Identity/Data layer.
   - **Fix:** Least privilege (row/column limits), DLP alerts on bulk exports, and timely offboarding.

## 7. Advantages, Disadvantages & Trade-Offs
- **Structured Taxonomies** (like OWASP Top 10:2025 or MITRE ATT&CK) prevent blind spots in architecture reviews.
- **Trade-Off:** Over-indexing on *outsider* perimeter attacks often leaves *insider* and *supply-chain* paths under-protected.

## 8. Comparison Table
| Dimension | Passive Attack | Active Attack |
| :--- | :--- | :--- |
| **Goal** | Observe / learn information | Alter data, impersonate, or disrupt service |
| **System State Changed?** | No | Yes |
| **Ease of Detection** | Very hard (no anomalies/logs on target) | Easier (leaves logs, errors, traffic spikes) |
| **Primary Defence** | Prevention via Encryption (TLS, VPN) | Prevention + Detection (Integrity checks, WAF, IDS, Rate limits) |
| **CIA Impact** | Confidentiality | Integrity, Availability, Authenticity |

## 9. Real-World Usage
- **OWASP Top 10:2025:** Categorises web application attacks (`A01:2025` Broken Access Control, `A03:2025` Software Supply Chain Failures, `A05:2025` Injection, etc.).
- **STRIDE Threat Modelling:** Maps system components to Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.
- **SOC Detection Rules:** Categorised by vector (email/phishing, identity/impossible travel, endpoint/process tree, network/anomalous egress).

## 10. Common Misconceptions
- **"Passive attacks are harmless because nothing was modified."** False. Stealing trade secrets, credentials, or PII passively can be catastrophic and often goes undetected for months.
- **"Firewalls stop insider threats and application-layer attacks."** False. A traditional network firewall allows HTTPS (port 443) to your web app; it does not inspect SQL injection inside encrypted payloads or stop a legitimate user from abusing their permissions.
- **"Zero-day attacks are the most common attack type."** False. Most real-world breaches use known unpatched vulnerabilities, misconfigurations (`A02:2025`), stolen credentials, or phishing.

## 11. Quick Revision
- **Passive vs. Active:** Passive = read-only observation (hard to detect, prevent with encryption); Active = state change/disruption (easier to detect, defend with integrity + validation + availability controls).
- **Four Classic Categories:** Interception, Modification, Fabrication, Interruption.
- **Insider vs. Outsider:** Insiders already sit inside the perimeter; require least privilege, separation of duties, and auditing.
- **Attack Surface vs. Vector:** Surface = total exposed entry points; Vector = specific path used.
- **Supply Chain (`A03:2025`):** Targets upstream dependencies/CI-CD to compromise many downstream victims at once.
- **1-Minute Spoken Interview Answer:** "An attack taxonomy groups cyber attacks along key axes—most fundamentally passive versus active, and insider versus outsider. Passive attacks, like traffic sniffing, only observe data without altering state; they are hard to detect, so we prevent them with encryption like TLS 1.3. Active attacks modify data, replay tokens, inject payloads, or disrupt availability; they leave traces we can detect and block using integrity checks, input validation, and rate limiting. We also separate outsider attacks from insider threats and supply-chain compromises, because perimeter controls alone don't stop compromised credentials or malicious upstream dependencies."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are passive attacks harder to detect than active attacks, and how do you defend against them?</summary>

- **Concise Answer (2–5 sentences):** Passive attacks merely copy or observe traffic without modifying packets, altering files, or generating error logs, so the target system behaves normally. Because detection is difficult, the primary defence is **prevention**—encrypting data in transit (TLS 1.3, IPsec) and at rest so intercepted bytes are useless.
- **Go Deeper:** Even with encryption, *traffic analysis* (packet sizes, timing, DNS queries) can leak metadata; Encrypted Client Hello (ECH) and DNS over HTTPS (DoH) help reduce metadata leakage.
- **Likely Follow-Up:** Does TLS prevent traffic analysis? *Answer:* Partially—it hides URLs and payloads, though IP addresses, connection timing, and approximate data volumes remain visible unless using padding or VPNs/Tor.
- **Common Trap:** Suggesting an IDS/WAF can detect someone passively sniffing traffic on an upstream network tap.
</details>

<details>
<summary>2. [Basic] Distinguish between Attack Surface and Attack Vector.</summary>

- **Concise Answer (2–5 sentences):** The **attack surface** is the entire set of exposed interfaces, ports, APIs, user accounts, and human entry points where an unauthorised party could try to enter or extract data. An **attack vector** is the specific route or technique an attacker uses to exploit one of those points (e.g., phishing, SQL injection, or an exposed SSH port).
- **Go Deeper:** Reducing the attack surface (disabling unused services, removing debug endpoints) shrinks the number of viable attack vectors before any code-level vulnerability even matters.
- **Likely Follow-Up:** How does Zero Trust affect the attack surface? *Answer:* It shrinks the network attack surface by removing implicit trust and requiring per-request authentication/authorisation.
- **Common Trap:** Using the two terms as synonyms.
</details>

<details>
<summary>3. [Basic] How do insider threats differ from outsider threats in terms of required controls?</summary>

- **Concise Answer (2–5 sentences):** Outsider threats must cross the external perimeter (firewalls, WAFs, VPNs, public authentication). Insider threats already possess valid credentials and network access, so perimeter controls don't stop them; defenders must rely on **least privilege**, **separation of duties**, **DLP**, and **immutable audit logging**.
- **Go Deeper:** Insider threats include both *malicious* insiders (sabotage, data theft) and *negligent* insiders (accidental misconfigurations or falling for phishing).
- **Likely Follow-Up:** What is separation of duties? *Answer:* Requiring two or more distinct individuals to complete a sensitive action (e.g., code author cannot self-approve production deployment).
- **Common Trap:** Assuming insider threats are always malicious employees; negligent mistakes are far more common.
</details>

<details>
<summary>4. [Intermediate] What is a Replay Attack, and how do protocols prevent it?</summary>

- **Concise Answer (2–5 sentences):** A replay attack is an active attack in which an adversary captures a valid message or authentication token and re-transmits it later to repeat the action or impersonate the user. Protocols prevent replay using **nonces** (cryptographic numbers used once), **timestamps** with tight skew windows, or **monotonically increasing sequence numbers** bound inside an integrity-protected payload.
- **Go Deeper:** TLS 1.3 0-RTT early data is famously vulnerable to replay because it lacks a fresh server-chosen nonce; therefore, 0-RTT must only be used for strictly idempotent requests.
- **Likely Follow-Up:** Why must the nonce or sequence number be covered by an HMAC or signature? *Answer:* Otherwise an attacker could just increment the sequence number or swap the nonce.
- **Common Trap:** Thinking encryption alone stops replay (an attacker can replay encrypted ciphertext without decrypting it).
</details>

<details>
<summary>5. [Intermediate] Why did OWASP Top 10:2025 elevate Software Supply Chain Failures (`A03:2025`)?</summary>

- **Concise Answer (2–5 sentences):** Modern applications rely heavily on third-party packages, container base images, and automated CI/CD pipelines. Compromising a single upstream dependency or build runner lets attackers affect thousands of downstream organisations simultaneously without attacking each target's perimeter directly.
- **Go Deeper:** Defences include Software Bills of Materials (SBOMs), lockfiles with cryptographic hashes, Software Composition Analysis (SCA), signed artifacts, and locked-down CI/CD permissions.
- **Likely Follow-Up:** What is dependency confusion? *Answer:* An attack where a package manager pulls a malicious public package with the same name as an internal private package.
- **Common Trap:** Thinking supply-chain security only means scanning `package.json` for old CVEs, ignoring CI/CD pipeline integrity.
</details>

<details>
<summary>6. [Intermediate] Map the four classic network attack types (Interception, Modification, Fabrication, Interruption) to the CIA triad.</summary>

- **Concise Answer (2–5 sentences):** Interception (sniffing) violates **Confidentiality**. Modification (tampering) violates **Integrity**. Fabrication (spoofing/forging messages) violates **Authenticity** and **Integrity**. Interruption (DoS/link cutting) violates **Availability**.
- **Go Deeper:** Only Interception is purely passive; Modification, Fabrication, and Interruption are all active attacks.
- **Likely Follow-Up:** Which of these does a Man-in-the-Middle (MitM) attack combine? *Answer:* Interception and Modification (and often Fabrication/impersonation).
- **Common Trap:** Classifying Interception as an active attack.
</details>

<details>
<summary>7. [Advanced] How does STRIDE help architects build a defence-in-depth taxonomy for a new microservice?</summary>

- **Concise Answer (2–5 sentences):** STRIDE systematically prompts teams to check every data-flow diagram element against six attack classes: **S**poofing (Authenticity), **T**ampering (Integrity), **R**epudiation (Non-Repudiation), **I**nformation Disclosure (Confidentiality), **D**enial of Service (Availability), and **E**levation of Privilege (Authorisation). This ensures threats at trust boundaries aren't missed.
- **Go Deeper:** For example, an internal gRPC call crossing a trust boundary gets checked for mTLS (Spoofing/Info Disclosure), schema validation (Tampering), audit logs (Repudiation), timeouts/rate limits (DoS), and RBAC scopes (Elevation of Privilege).
- **Likely Follow-Up:** When should STRIDE be applied in the SDLC? *Answer:* During the **design** phase before code is written, to catch `A06:2025` Insecure Design early.
- **Common Trap:** Doing threat modelling only after production deployment, when architectural fixes are expensive.
</details>

<details>
<summary>8. [Advanced] Why do volumetric DDoS attacks still succeed even when an application has strong authentication and encryption?</summary>

- **Concise Answer (2–5 sentences):** Authentication and TLS validation happen *after* or *during* connection establishment, which still consumes CPU, memory, and network bandwidth on the target. Volumetric and protocol-level floods exhaust link capacity or state tables before application-layer auth checks can reject the request.
- **Go Deeper:** Mitigation requires pushing filtering upstream—using Anycast CDNs, BGP blackholing/scrubbing centres, SYN cookies, and edge rate-limiting before traffic reaches origin servers.
- **Likely Follow-Up:** Does TLS make DoS easier or harder for the defender? *Answer:* TLS handshakes are CPU-intensive on the server, so TLS termination is typically offloaded to edge proxies/CDNs.
- **Common Trap:** Assuming an API key or JWT check stops DDoS at the network/transport layer.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each scenario as Passive vs. Active and Insider vs. Outsider:
1. A contractor downloads customer leads to a personal USB drive.
2. An external actor sends forged ARP replies on a local coffee-shop Wi-Fi to intercept traffic.
3. A rogue observer captures unencrypted Bluetooth Low Energy broadcasts from a distance.

<details>
<summary>Solution</summary>

1. **Active** (data exfiltration / policy violation) + **Insider**.
2. **Active** (spoofing/tampering) + **Outsider**.
3. **Passive** (eavesdropping) + **Outsider**.
</details>

**Problem 2:** An API endpoint accepts a signed webhook (`POST /webhook`) with an `HMAC-SHA256` header, but no timestamp or nonce. What attack is it still vulnerable to, and how do you fix it?

<details>
<summary>Solution</summary>

- **Vulnerability:** **Replay Attack**. An attacker who intercepts one valid signed request can resend the exact same body and HMAC header repeatedly.
- **Fix:** Include a timestamp (e.g., `X-Timestamp`) and/or unique event ID inside the HMAC-signed payload, reject requests older than a short window (e.g., 5 minutes), and store processed event IDs briefly to enforce idempotency.
</details>

## 14. Further Reading
- [OWASP Top 10:2025](https://owasp.org/Top10/)
- [IETF RFC 4949: Internet Security Glossary](https://datatracker.ietf.org/doc/html/rfc4949)
- [Microsoft STRIDE Threat Modeling Overview](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)

---
**Navigation:** [Previous: Threats, Vulnerabilities, and Risk](./01-threats-vulnerabilities-and-risk.md) | [Module Index](./README.md) | [Next: Security Principles](./03-security-principles.md)
