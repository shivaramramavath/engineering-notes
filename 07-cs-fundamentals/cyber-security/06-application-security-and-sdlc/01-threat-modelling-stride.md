# Threat Modelling & STRIDE

> **Summary:** Threat modelling is a structured design-phase exercise to identify what can go wrong in a system, prioritise threats using frameworks like STRIDE, and define mitigations before code is written.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Secure SDLC](./00-secure-sdlc.md), [CIA Triad](../00-foundations/00-cia-triad.md) |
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
**Threat modelling** is a systematic process for analysing a system's architecture—its components, data flows, and trust boundaries—to enumerate potential threats and design appropriate countermeasures.

**STRIDE** (developed at Microsoft) is the most widely used threat-categorisation mnemonic, mapping six threat types to the security properties they violate:
- **S**poofing (violates Authenticity)
- **T**ampering (violates Integrity)
- **R**epudiation (violates Non-Repudiation)
- **I**nformation Disclosure (violates Confidentiality)
- **D**enial of Service (violates Availability)
- **E**levation of Privilege (violates Authorisation)

## 2. Why It Exists
Code scanners cannot tell you that an API trusts a client-supplied `user_id` header, or that an internal microservice lacks authentication after crossing a network boundary. Threat modelling exists to:
1. **Prevent `A06:2025` (Insecure Design):** Catch architectural flaws on a whiteboard before engineering weeks are spent building them.
2. **Focus Defensive Effort:** Rather than guessing at random threats, STRIDE ensures every data flow and data store is systematically checked against all six threat categories.
3. **Create Shared Context:** Architects, developers, and security engineers align on what assets matter and which trust boundaries exist.

## 3. Intuition & Analogy
Threat modelling is like a bank architect reviewing blueprints before pouring concrete. The architect marks where the public lobby ends and the teller-only zone begins (**trust boundary**), traces how cash moves from the armoured truck to the vault (**data flow**), and asks six structured questions at every door: Can someone pretend to be a guard (**Spoofing**)? Alter a ledger (**Tampering**)? Deny taking cash (**Repudiation**)? Peek at PINs (**Information Disclosure**)? Jam the vault door (**DoS**)? Or walk into the manager's office (**Elevation of Privilege**)?

## 4. How It Works
Adam Shostack's **Four-Question Framework** structures any threat modelling session:
1. **What are we working on?** Draw a Data Flow Diagram (DFD) showing external entities, processes, data stores, data flows, and **trust boundaries**.
2. **What can go wrong?** Apply STRIDE to each element and data flow crossing a trust boundary.
3. **What are we going to do about it?** Choose a risk response for each threat: Mitigate (add control), Eliminate (remove feature), Transfer, or Accept.
4. **Did we do a good job?** Validate that mitigations are implemented and update the model when the architecture changes.

```mermaid
flowchart LR
    User(["External User"]) -->|"1. HTTPS Login<br/>(Crosses Trust Boundary)"| API["Auth API Process"]
    subgraph TrustBoundary["Internal Trusted Zone"]
        API -->|"2. Query User"| DB[("User Database")]
        API -->|"3. Write Audit Event"| Logs[("Audit Log Store")]
    end
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Data Flow Diagram (DFD)** | A visual map of External Entities, Processes, Data Stores, Data Flows, and Trust Boundaries. |
| **Trust Boundary** | A line where the level of trust or privilege changes (e.g., Internet to DMZ, browser to API, tenant A to tenant B). |
| **STRIDE** | Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. |
| **PASTA** | Process for Attack Simulation and Threat Analysis; a 7-stage risk-centric threat modelling methodology. |
| **LINDDUN** | A privacy-focused threat modelling framework (Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, Non-compliance). |
| **Attack Tree** | A hierarchical diagram with an attacker's goal at the root and AND/OR sub-goals as branches. |

## 6. Worked Example / Numerical
**Scenario:** Threat model a **File Upload Service** where authenticated users upload PDFs via an API Gateway to an Object Storage bucket, and metadata is saved in PostgreSQL.

| STRIDE Threat | Target Element | Concrete Threat Example | Defensive Mitigation |
| :--- | :--- | :--- | :--- |
| **Spoofing** | User -> API Gateway | Stolen/forged JWT used to upload as another user | Validate JWT signature (`RS256`/short expiry), enforce HTTPS/TLS 1.3 |
| **Tampering** | API -> Object Storage | Malicious script/polyglot disguised as `.pdf` | Validate magic bytes, re-encode/sanitise PDF, store with random UUID key |
| **Repudiation** | API -> Metadata DB | User denies uploading a prohibited file | Log immutable `(user_id, file_hash, timestamp, IP)` to append-only audit store |
| **Information Disclosure** | Object Storage | Public bucket or predictable URLs leak other users' PDFs | Block public bucket access; serve downloads via short-lived pre-signed URLs after authz check |
| **Denial of Service** | User -> API Gateway | Huge 10 GB uploads or zip-bombs exhaust disk/CPU | Enforce strict max file size at gateway, stream to storage, apply per-user rate limits |
| **Elevation of Privilege** | File Parser / API | Path traversal in filename (`../../etc/cron`) overwrites host files | Never use user-supplied filename on filesystem; run parser in sandboxed non-root container |

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Details |
| :--- | :--- |
| **Advantages** | Catches design-level flaws (`A06:2025`, `A01:2025`) early; builds security mindset in engineers; low cost (whiteboard + time). |
| **Disadvantages** | Requires practice to avoid getting lost in minutiae; models become stale if not updated with architecture changes. |
| **Trade-Offs** | **STRIDE** is fast and developer-friendly, whereas **PASTA** is more thorough and business-risk-aligned but takes much longer to run. |

## 8. Comparison Table
| Methodology | Primary Focus | Complexity | Best Use Case |
| :--- | :--- | :--- | :--- |
| **STRIDE** | Threat-type enumeration per DFD element | Low–Medium | Agile sprints, microservice design reviews |
| **PASTA** | Business impact & attacker simulation (7 stages) | High | High-value enterprise systems, formal risk programs |
| **Attack Trees** | Goal-oriented decomposition (AND/OR paths) | Medium | Analysing specific high-risk flows (e.g., auth bypass) |
| **LINDDUN** | Privacy threats & data-protection compliance | Medium–High | GDPR/DPDP-heavy systems handling sensitive PII |

## 9. Real-World Usage
- **Agile Design Reviews:** Engineering teams attach a 1-page DFD + STRIDE table to every Architecture Decision Record (ADR) or RFC before sprint implementation.
- **Threat-Modelling-as-Code:** Tools like `pytm` or OWASP Threat Dragon store DFDs in Git alongside code so threat models evolve in pull requests.
- **Cloud Architecture Reviews:** Teams model cross-account IAM assumptions, VPC boundaries, and S3 data flows before provisioning Terraform.

## 10. Common Misconceptions
- **"Threat modelling is only for security specialists."** Developers know the data flows and edge cases best; security coaches facilitate, while engineers own the model.
- **"We need a 40-page document for every feature."** A 30-minute whiteboard DFD and a 6-row STRIDE table per major feature is far more effective and sustainable.
- **"Once threats are listed, we must mitigate every single one."** Some low-likelihood/low-impact threats are legitimately accepted or transferred; threat modelling informs risk decisions.

## 11. Quick Revision
- Threat modelling answers four questions: *What are we building? What can go wrong? What will we do about it? Did we do a good job?*
- **DFDs** map External Entities, Processes, Data Stores, Data Flows, and **Trust Boundaries**.
- **STRIDE** = **S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, **E**levation of Privilege.
- Focus deepest STRIDE analysis where data flows cross a **trust boundary**.
- Threat modelling is the primary defence against **OWASP `A06:2025` (Insecure Design)**.
- **1-Minute Spoken Interview Answer:** "Threat modelling is a design-phase exercise where we map a system's architecture using a Data Flow Diagram and systematically identify risks before writing code. Using Adam Shostack's four questions, we draw components and trust boundaries, apply STRIDE—Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege—to every flow crossing a boundary, and decide whether to mitigate, eliminate, or accept each risk. It is our best defence against architectural flaws like OWASP Insecure Design, which automated code scanners cannot detect."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does the STRIDE acronym stand for, and what security property does each letter violate?</summary>

- **Concise Answer (2–5 sentences):** STRIDE stands for Spoofing (violates Authenticity), Tampering (violates Integrity), Repudiation (violates Non-Repudiation), Information Disclosure (violates Confidentiality), Denial of Service (violates Availability), and Elevation of Privilege (violates Authorisation). Each letter prompts the team to examine a specific class of threat against system components and data flows.
- **Go Deeper:** Notice that STRIDE extends the classic CIA triad by explicitly separating Authenticity (Spoofing), Non-Repudiation (Repudiation), and Authorisation (Elevation of Privilege), which are critical in application design.
- **Likely Follow-Up:** Which STRIDE categories apply most to a Data Store? Typically Tampering, Repudiation (if logs are missing), Information Disclosure, and Denial of Service.
- **Common Trap:** Confusing Spoofing (pretending to be someone else) with Elevation of Privilege (an authenticated user gaining admin actions they shouldn't have).
</details>

<details>
<summary>2. [Basic] What is a trust boundary in a Data Flow Diagram, and why is it so important?</summary>

- **Concise Answer (2–5 sentences):** A trust boundary is a demarcation where the level of trust or privilege changes—for example, between a user's browser and an API server, or between two different customer tenants. Whenever data crosses a trust boundary, the receiving component must authenticate, authorise, and validate that data. Most high-severity vulnerabilities occur at unguarded trust boundaries.
- **Go Deeper:** Trust boundaries are not only network boundaries; a process boundary (e.g., an API invoking a sandboxed PDF parser) or an identity boundary (standard user vs. admin) is also a trust boundary.
- **Likely Follow-Up:** Do internal microservice-to-microservice calls cross a trust boundary? Yes, in Zero Trust architectures, every service boundary is treated as a trust boundary requiring mTLS and service-level authorisation.
- **Common Trap:** Drawing a DFD with no trust boundaries, which makes it unclear where validation and authentication are mandatory.
</details>

<details>
<summary>3. [Basic] When in the SDLC should threat modelling happen?</summary>

- **Concise Answer (2–5 sentences):** Threat modelling should happen during the **Design** phase, right after requirements are understood and before implementation begins. Catching an architectural flaw on a whiteboard costs only a meeting, whereas fixing it after coding or deployment requires major refactoring. It should also be revisited whenever significant architectural changes occur.
- **Go Deeper:** Lightweight threat modelling can even happen at the epic/RFC stage in Agile teams so security requirements become sprint stories alongside functional ones.
- **Likely Follow-Up:** Can you threat model an existing legacy system? Yes—it helps prioritise where to add compensating controls, logging, and refactoring.
- **Common Trap:** Saying threat modelling is a QA or post-deployment testing activity.
</details>

<details>
<summary>4. [Intermediate] How does STRIDE differ from PASTA and Attack Trees?</summary>

- **Concise Answer (2–5 sentences):** STRIDE is a developer-friendly mnemonic focused on enumerating six threat categories against a Data Flow Diagram. PASTA (Process for Attack Simulation and Threat Analysis) is a comprehensive, seven-stage risk-centric methodology that ties threats directly to business objectives and attack simulation. Attack Trees model a single attacker goal hierarchically using AND/OR branches to show exact paths to compromise.
- **Go Deeper:** Teams often combine them: use STRIDE for routine feature reviews, and use Attack Trees when deep-diving into a critical asset like payment signing or key management.
- **Likely Follow-Up:** Which would you pick for a 2-week Agile sprint? STRIDE, because it fits comfortably into a 30–60 minute design review.
- **Common Trap:** Treating STRIDE as a quantitative risk-scoring formula (it categorises threats; scoring/prioritisation comes from risk assessment).
</details>

<details>
<summary>5. [Intermediate] Give an example of a threat that threat modelling catches which SAST/DAST tools usually miss.</summary>

- **Concise Answer (2–5 sentences):** Threat modelling catches architectural flaws such as missing rate limits on a password-reset flow, trusting a client-controlled price or role field, or lacking tenant isolation between two microservices. SAST and DAST tools check syntax, taint flows, and HTTP responses, but they do not understand business intent or whether an unauthenticated internal endpoint was supposed to require admin privileges.
- **Go Deeper:** This directly maps to OWASP `A06:2025` (Insecure Design) and `A01:2025` (Broken Access Control), where the code may be syntactically bug-free yet architecturally unsafe.
- **Likely Follow-Up:** How do you ensure the threat model's mitigations actually get built? Convert each chosen mitigation into a tracked engineering ticket with clear acceptance criteria.
- **Common Trap:** Naming SQL injection or XSS—those are classic implementation bugs that SAST/DAST *do* catch well.
</details>

<details>
<summary>6. [Intermediate] How do you handle Repudiation threats in a distributed web application?</summary>

- **Concise Answer (2–5 sentences):** Repudiation occurs when a user or system can deny performing an action because there is no reliable proof. You mitigate it by generating structured, tamper-evident audit logs recording *who* (verified identity), *what* (action and target), *when* (synchronised UTC timestamp), and *outcome*, shipped to an append-only, central log store that application admins cannot alter.
- **Go Deeper:** For high-assurance actions (e.g., financial transfers or code signing), digital signatures provide cryptographic non-repudiation beyond audit logs.
- **Likely Follow-Up:** Why must logs be shipped off-host immediately? If an attacker compromises the application host, they could delete local log files to cover their tracks.
- **Common Trap:** Logging sensitive secrets (passwords, JWTs, credit card numbers) in audit logs, which turns a Repudiation fix into an Information Disclosure vulnerability.
</details>

<details>
<summary>7. [Advanced] You have 45 minutes to threat model a new OAuth/OIDC SSO integration with a team of 5 engineers. How do you run the session?</summary>

- **Concise Answer (2–5 sentences):** Spend 10 minutes drawing a simple DFD/sequence diagram (Browser, App Backend, IdP, Token/Session Store) and marking trust boundaries. Spend 20 minutes walking the critical flows—redirect URI handling, `state`/PKCE validation, ID token signature/audience checks, and session creation—using STRIDE prompts. Spend the final 15 minutes assigning owners and severity to the top mitigations as Jira/GitHub tickets.
- **Go Deeper:** Keep the session focused on what is *changing* rather than re-modelling the entire company network. Use a pre-built checklist for common OIDC pitfalls (e.g., `state` CSRF, open redirect in `redirect_uri`, `aud`/`iss` validation).
- **Likely Follow-Up:** What is the most important output of that 45-minute meeting? Actionable, tracked mitigation tasks and an updated DFD stored with the design doc—not a lengthy prose report.
- **Common Trap:** Spending 40 minutes debating diagramming tool formatting and leaving zero time for mitigations.
</details>

<details>
<summary>8. [Advanced] What is LINDDUN, and when should a team use it alongside STRIDE?</summary>

- **Concise Answer (2–5 sentences):** LINDDUN is a privacy threat-modelling methodology covering Linkability, Identifiability, Non-repudiation, Detectability, Disclosure of information, Unawareness, and Non-compliance. While STRIDE focuses on security (protecting the system from attackers), LINDDUN focuses on data-subject privacy (protecting users from excessive tracking, re-identification, or regulatory violations like GDPR/DPDP).
- **Go Deeper:** Notice an interesting tension: **Non-repudiation** is a security *goal* in STRIDE (proving who acted), whereas in LINDDUN it can be a privacy *threat* (e.g., whistleblowers or anonymous voters needing deniability).
- **Likely Follow-Up:** Give an example of a Linkability threat. Combining anonymised telemetry logs with timestamped login events to re-identify a user.
- **Common Trap:** Assuming encryption alone solves privacy threats—data can be encrypted in transit and at rest yet still violate Unawareness or Linkability.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** In a microservice architecture, Service A calls Service B over an internal VPC network to fetch customer billing records. A developer says, "We don't need authentication between A and B because they're both inside our private VPC." Identify the STRIDE threats this exposes.
- **Solution:**
  - **Spoofing / Elevation of Privilege:** Any compromised pod or SSRF inside the VPC can impersonate Service A and query Service B for all customers' billing data.
  - **Information Disclosure / Tampering:** Unencrypted internal traffic can be sniffed or altered if an attacker gains network-level access inside the VPC.
  - **Mitigation:** Enforce Zero Trust with mTLS (service identity) and per-request authorisation scopes (e.g., Service A can only access billing records for the authenticated user's tenant).

**Problem 2:** Map each scenario to the correct STRIDE category: (a) An attacker replays a captured session cookie, (b) A user modifies the `price=100` hidden form field to `price=1`, (c) An error stack trace reveals database table names to the browser.
- **Solution:** (a) **S**poofing, (b) **T**ampering, (c) **I**nformation Disclosure.

## 14. Further Reading
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process)
- [Adam Shostack — Threat Modeling: Designing for Security](https://shostack.org/books/threat-modeling-book)
- [LINDDUN Privacy Threat Modeling](https://linddun.org/)

---
**Navigation:** [Previous: Secure SDLC](./00-secure-sdlc.md) | [Module Index](./README.md) | [Next: SAST, DAST, and SCA](./02-sast-dast-sca.md)
