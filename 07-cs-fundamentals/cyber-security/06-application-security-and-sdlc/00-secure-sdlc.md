# Secure SDLC (Software Development Lifecycle)

> **Summary:** A Secure SDLC integrates security activities, gates, and verification into every phase of software engineering—from requirements and design to deployment and maintenance—rather than treating security as a final pre-release audit.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Security Principles](../00-foundations/03-security-principles.md), [Threats, Vulnerabilities, and Risk](../00-foundations/01-threats-vulnerabilities-and-risk.md) |
| **Interview Importance** | Editorial judgement: Core |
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
A **Secure Software Development Lifecycle (SSDLC / Secure SDLC)** embeds security practices—such as threat modelling, secure coding standards, automated static/dynamic analysis, dependency auditing, and incident response readiness—directly into the standard software engineering lifecycle (Requirements, Design, Implementation, Verification, Release, and Maintenance).

Rather than running a single penetration test right before launch, a Secure SDLC **shifts security left** (catching flaws earlier when they are cheaper to fix) while also extending **right** into production monitoring and patch management.

## 2. Why It Exists
Historically, security was treated as a compliance gate at the end of development ("bolt-on security"). That approach failed for three reasons:
1. **Exponential Remediation Cost:** Fixing a flawed authentication architecture discovered in production costs orders of magnitude more than fixing it during design review.
2. **Release Bottlenecks:** Finding critical vulnerabilities two days before a launch forces teams to either delay business releases or accept dangerous risk waivers.
3. **OWASP `A06:2025` (Insecure Design):** Many severe vulnerabilities are architectural—missing rate limits, broken trust boundaries, or unsafe defaults—which code-level scanners cannot detect without early design review.

## 3. Intuition & Analogy
Building software without a Secure SDLC is like constructing a skyscraper and only inviting the fire marshal to inspect it after the drywall is painted and tenants are moving in. If the stairwells are too narrow or the fireproofing was omitted from the steel beams, retrofitting the building requires tearing down walls. A Secure SDLC puts fire codes into the blueprints, inspects the steel during framing, tests the sprinklers before occupancy, and schedules annual drills afterward.

## 4. How It Works
Each SDLC phase pairs engineering deliverables with concrete security gates and artefacts.

```mermaid
flowchart LR
    A["1. Requirements<br/>(Security Stories & Compliance)"] --> B["2. Design<br/>(Threat Modelling & Arch Review)"]
    B --> C["3. Implementation<br/>(Secure Coding & Secrets Scan)"]
    C --> D["4. Verification<br/>(SAST, SCA, DAST, Pentest)"]
    D --> E["5. Release<br/>(Signed Artefacts & SBOM)"]
    E --> F["6. Maintenance<br/>(Monitoring, Patching, IR)"]
    F -. "Feedback Loop" .-> A
```

Phase-by-phase breakdown:
1. **Requirements:** Define abuse cases, data classification (PII, payment data), regulatory constraints (GDPR, PCI-DSS), and security acceptance criteria.
2. **Design:** Conduct threat modelling (e.g., STRIDE), establish trust boundaries, select vetted cryptographic primitives, and apply Least Privilege and Fail-Safe Defaults.
3. **Implementation:** Enforce secure coding guidelines, peer code reviews with security checklists, pre-commit secret scanning, and IDE security linters.
4. **Verification:** Run automated SAST, SCA, and DAST in CI/CD; perform manual penetration testing for high-risk or major releases.
5. **Release:** Harden deployment configurations, generate an SBOM, cryptographically sign build artefacts, and obtain formal release sign-off.
6. **Maintenance:** Monitor telemetry/alerts, triage bug bounty or CVE reports, apply patches within SLA, and feed lessons learned back into requirements.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Shift Left** | Moving security testing and design review earlier in the SDLC to reduce remediation cost and rework. |
| **Security Gate** | A measurable pass/fail criterion (e.g., zero unmitigated Critical CVEs) that must be satisfied before advancing to the next SDLC stage. |
| **Abuse Case** | A specification of how a malicious actor could misuse a legitimate feature, used to derive defensive requirements. |
| **NIST SSDF (SP 800-218)** | NIST's Secure Software Development Framework defining outcome-based practices (Prepare, Protect, Produce, Respond). |
| **OWASP SAMM** | Software Assurance Maturity Model; a measurable framework for assessing and improving an organisation's Secure SDLC maturity. |
| **BSIMM** | Building Security In Maturity Model; an empirical benchmark of real-world software security initiatives. |

## 6. Worked Example / Numerical
**Scenario:** Comparing remediation cost across SDLC phases using an illustrative industry cost-escalation model (relative cost units: Design = `1×`, Implementation = `5×`, QA/Staging = `15×`, Production = `60×`).

Suppose a team ships 20 features per year, and on average 2 architectural/security flaws occur per quarter (8 flaws/year).
- **Without Secure SDLC (all 8 caught in Production or late QA):**
  - 4 caught in QA (`4 × 15 = 60` units) + 4 caught in Production (`4 × 60 = 240` units) = **300 cost units/year** (plus incident response and reputational impact).
- **With Secure SDLC (5 caught in Design, 2 in Implementation, 1 in QA, 0 in Production):**
  - Design: `5 × 1 = 5` units
  - Implementation: `2 × 5 = 10` units
  - QA: `1 × 15 = 15` units
  - Production: `0 × 60 = 0` units
  - Total = **30 cost units/year** — a **90% reduction** in remediation effort.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Details |
| :--- | :--- |
| **Advantages** | Lower remediation cost; fewer production incidents; predictable release schedules; audit readiness (SOC 2, ISO 27001, PCI-DSS). |
| **Disadvantages** | Upfront investment in tooling, training, and threat modelling time; potential friction if security gates are poorly tuned (high false positives). |
| **Trade-Offs** | Strict blocking gates maximise assurance but can slow velocity if noisy; risk-based gates (blocking only High/Critical exploitable issues) balance speed and safety. |

## 8. Comparison Table
| Framework | Primary Focus | Structure | Best For |
| :--- | :--- | :--- | :--- |
| **NIST SSDF (SP 800-218)** | Outcome-based secure development practices | 4 groups: PO, PS, PW, RV | Government suppliers, compliance-driven orgs |
| **OWASP SAMM** | Measuring and maturing AppSec programs | 5 business functions, 15 practices (Levels 1–3) | Engineering orgs building a roadmap |
| **Microsoft SDL** | Prescriptive engineering practices | Training, Requirements, Design, Impl, Verify, Release, Response | Enterprise product teams |
| **BSIMM** | Observational benchmark across peers | 12 practices across 4 domains | Large enterprises benchmarking maturity |

## 9. Real-World Usage
- **Financial & Healthcare SaaS:** Require threat modelling before epics enter sprint development, automated SAST/SCA on every pull request, and annual third-party penetration tests for PCI-DSS/HIPAA compliance.
- **US Federal Procurement:** Executive Order 14028 and NIST SP 800-218 (SSDF) require software vendors selling to federal agencies to attest to secure development practices and supply-chain controls.
- **Open-Source Foundations:** Projects use OpenSSF Best Practices badges, automated dependency bots, and reproducible/signed releases to establish Secure SDLC hygiene.

## 10. Common Misconceptions
- **"Secure SDLC means buying a SAST tool."** Tooling is only part of Verification; it cannot catch missing authorisation designs (`A01:2025` / `A06:2025`) that require threat modelling.
- **"Shift Left means developers do all security work alone."** Security teams must provide paved roads, curated templates, training, and fast feedback loops—not dump raw scanner output on developers.
- **"Once we pass the release gate, the app is secure."** New CVEs emerge daily in dependencies and base images; continuous monitoring and patching (Maintenance) are mandatory.

## 11. Quick Revision
- A Secure SDLC integrates security into Requirements, Design, Implementation, Verification, Release, and Maintenance.
- Fixing a flaw in Design/Requirements is dramatically cheaper than fixing it in Production.
- **Abuse cases** translate attacker goals into concrete defensive requirements.
- **NIST SSDF (SP 800-218)** and **OWASP SAMM** are the two most cited Secure SDLC frameworks.
- Security gates must be risk-based and low-noise to avoid developer bypasses.
- **1-Minute Spoken Interview Answer:** "A Secure SDLC embeds security into every stage of software development rather than treating it as a last-minute penetration test. In requirements and design, we define abuse cases and run threat modelling to catch architectural flaws early. During implementation and verification, we use secure coding standards, peer review, and automated SAST, SCA, and DAST gates in CI/CD. Finally, at release and in maintenance, we sign artefacts, generate SBOMs, monitor production telemetry, and patch vulnerabilities continuously. Frameworks like NIST SSDF and OWASP SAMM help teams measure and mature these practices."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does "Shift Left" mean in a Secure SDLC, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** "Shift Left" means moving security activities—such as requirements review, threat modelling, and automated code scanning—earlier into the development lifecycle rather than waiting until QA or pre-production. Fixing a design or coding flaw during design or IDE coding is far cheaper and faster than refactoring a deployed system. It also prevents last-minute release delays caused by surprise penetration test findings.
- **Go Deeper:** Shifting left includes IDE plugins, pre-commit secret hooks, PR-level SAST/SCA, and design-phase threat modelling. However, modern AppSec pairs "shift left" with "shield right" (runtime monitoring, WAF, EDR) because no pre-release check catches zero-day vulnerabilities discovered after launch.
- **Likely Follow-Up:** Does shifting left mean we no longer need penetration testing? No—automated early checks miss complex business-logic and multi-step authorisation flaws that human testers uncover.
- **Common Trap:** Treating "Shift Left" as simply running SAST in CI without addressing design-phase security or developer enablement.
</details>

<details>
<summary>2. [Basic] Name the key phases of a Secure SDLC and one security activity in each.</summary>

- **Concise Answer (2–5 sentences):** In Requirements, teams define security stories and abuse cases. In Design, they perform threat modelling and architecture review. In Implementation, they apply secure coding standards and pre-commit secret scanning; in Verification, they run SAST, SCA, DAST, and penetration testing; in Release, they harden configurations and sign artefacts; and in Maintenance, they monitor logs and patch CVEs.
- **Go Deeper:** Each phase produces an auditable artefact—for example, a threat model diagram in Design, a SARIF scan report in Verification, and an SBOM plus provenance attestation at Release.
- **Likely Follow-Up:** Which phase catches broken business logic best? Design (via threat modelling) and late Verification (via manual penetration testing).
- **Common Trap:** Listing only testing tools (SAST/DAST) and forgetting Design, Release, and Maintenance.
</details>

<details>
<summary>3. [Intermediate] How do you design security gates in CI/CD so developers don't bypass them?</summary>

- **Concise Answer (2–5 sentences):** Security gates should be fast, accurate, and risk-tiered. Block builds only on high-confidence, Critical/High findings (such as confirmed leaked secrets or reachable Critical CVEs), while routing medium/low or noisy findings to dashboards or async tickets. Provide clear remediation guidance and a documented, time-bound exception workflow for false positives.
- **Go Deeper:** Measure false-positive rate and mean time to remediate (MTTR). Tuning rulesets and suppressing verified false positives builds developer trust; un-tuned scanners that block every PR lead to shadow pipelines or blanket rule disables.
- **Likely Follow-Up:** How should you handle a Critical CVE that has no upstream patch yet? Verify reachability, apply compensating controls (e.g., WAF rule or feature flag), and issue a time-boxed risk acceptance signed by engineering and security leadership.
- **Common Trap:** Blocking every PR on all Medium/Low informational alerts from day one.
</details>

<details>
<summary>4. [Intermediate] What is the difference between NIST SSDF and OWASP SAMM?</summary>

- **Concise Answer (2–5 sentences):** NIST SSDF (SP 800-218) is an outcome-based set of secure development practices organised into four groups (Prepare the Organisation, Protect the Software, Produce Well-Secured Software, Respond to Vulnerabilities), often used for regulatory attestation. OWASP SAMM is a prescriptive maturity model with scored levels (0–3) across five business functions, designed to help organisations benchmark and plan incremental improvements.
- **Go Deeper:** Many teams map OWASP SAMM activities to NIST SSDF outcomes so they can both measure internal engineering maturity and satisfy external compliance attestations.
- **Likely Follow-Up:** What is an "abuse case" and where does it fit? An abuse case describes how an attacker exploits a feature; it fits into the Requirements/Design phase (OWASP SAMM Design -> Threat Assessment / Security Requirements).
- **Common Trap:** Confusing SSDF (software development) with NIST CSF 2.0 (enterprise cybersecurity risk management).
</details>

<details>
<summary>5. [Intermediate] Why can't automated testing alone satisfy the Verification phase of a Secure SDLC?</summary>

- **Concise Answer (2–5 sentences):** Automated scanners (SAST, DAST, SCA) excel at known signatures, taint-flow patterns, and known CVEs, but they lack business-context understanding. They routinely miss broken object-level authorisation (IDOR), multi-step race conditions, and flawed workflow assumptions. Manual code review and targeted penetration testing are required to validate business logic.
- **Go Deeper:** For example, a scanner cannot know that `/api/invoices/{id}` should only return invoices belonging to the authenticated tenant unless that policy is explicitly modelled.
- **Likely Follow-Up:** How do you decide which features get a manual penetration test? Use risk tiering—features handling authentication, payments, PII, or new external APIs receive mandatory manual review.
- **Common Trap:** Claiming 100% SAST/DAST coverage means an application has zero vulnerabilities.
</details>

<details>
<summary>6. [Intermediate] What security artefacts should be produced at the Release phase of a Secure SDLC?</summary>

- **Concise Answer (2–5 sentences):** At Release, a pipeline should produce a Software Bill of Materials (SBOM), cryptographic signatures and build provenance attestations for the artefact, verified infrastructure/container hardening checks, and a release readiness record showing all blocking security gates passed or have approved exceptions.
- **Go Deeper:** Generating an SBOM (CycloneDX or SPDX) at build time enables rapid impact assessment later when a new vulnerability like Log4Shell is disclosed—you can query which production services contain the affected package without rebuilding.
- **Likely Follow-Up:** Why sign artefacts at release? Signing ensures integrity and provenance, preventing tampering between CI build and production deployment (`A03:2025` / `A08:2025`).
- **Common Trap:** Treating "Release" as merely clicking deploy without verifying artefact integrity or configuration baselines.
</details>

<details>
<summary>7. [Advanced] How would you roll out a Secure SDLC in a fast-moving startup with zero existing AppSec tooling?</summary>

- **Concise Answer (2–5 sentences):** Start with high-signal, low-friction controls rather than heavy bureaucracy. In week 1–2, enable pre-commit/CI secret scanning, branch protection with mandatory peer review, and automated dependency alerts (SCA). Next, introduce lightweight 30-minute threat modelling for major architecture changes and a baseline SAST ruleset in PRs, then gradually formalise SLAs, security champions, and SBOM/signing.
- **Go Deeper:** Establish a "Security Champions" program by embedding one interested engineer per squad to scale design reviews and triage without creating an AppSec bottleneck.
- **Likely Follow-Up:** What metrics would you track to prove the rollout is working? Secret-leakage prevention count, Critical/High vulnerability MTTR, percentage of repos with automated SCA/SAST, and developer satisfaction/friction.
- **Common Trap:** Mandating a 50-page security questionnaire and blocking every PR on day one, causing leadership to roll back the initiative.
</details>

<details>
<summary>8. [Advanced] How does a Secure SDLC address OWASP Top 10:2025 `A06:2025` (Insecure Design) and `A03:2025` (Software Supply Chain Failures)?</summary>

- **Concise Answer (2–5 sentences):** A Secure SDLC addresses `A06:2025` (Insecure Design) during Requirements and Design through abuse cases, threat modelling, and secure reference architectures before any code is written. It addresses `A03:2025` (Software Supply Chain Failures) during Implementation, Verification, and Release through SCA dependency vetting, pinned/verified CI actions, SBOM generation, and signed build provenance.
- **Go Deeper:** Notice how two different OWASP categories map to completely different SDLC phases: you cannot fix `A06:2025` with a dependency scanner, and you cannot fix `A03:2025` with a design diagram alone.
- **Likely Follow-Up:** What happens in Maintenance if a supply-chain compromise is announced? The Maintenance phase uses stored SBOMs to locate affected services, revokes compromised credentials, and deploys patched/rebuilt artefacts under incident response procedures.
- **Common Trap:** Assuming OWASP Top 10 risks are all coding bugs fixed in Implementation.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A fintech team is building a "Password Reset via SMS/Email" feature. Identify two **abuse cases** for the Requirements phase and the corresponding security requirements.
- **Solution:**
  1. *Abuse Case 1 (Enumeration):* An attacker submits thousands of email addresses to the reset endpoint to learn which users have accounts. **Requirement:** Return a generic response ("If an account exists, a reset link was sent") with consistent timing and enforce IP/account rate limiting.
  2. *Abuse Case 2 (Token Brute-Force / Reuse):* An attacker guesses short reset codes or reuses an old link. **Requirement:** Use a cryptographically random token (>=128 bits entropy) or short-lived OTP with strict attempt lockouts, single-use invalidation upon use, and 15-minute expiry.

**Problem 2:** Map each control to its primary Secure SDLC phase: (a) STRIDE diagram, (b) Pre-commit secret hook, (c) SBOM signing, (d) Log4j CVE patch triage.
- **Solution:** (a) Design, (b) Implementation, (c) Release, (d) Maintenance.

## 14. Further Reading
- [NIST SP 800-218: Secure Software Development Framework (SSDF)](https://csrc.nist.gov/publications/detail/sp/800-218/final)
- [OWASP Software Assurance Maturity Model (SAMM)](https://owaspsamm.org/)
- [OWASP Top 10:2025](https://owasp.org/Top10/)
- [Microsoft Security Development Lifecycle (SDL)](https://www.microsoft.com/en-us/securityengineering/sdl/)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Threat Modelling & STRIDE](./01-threat-modelling-stride.md)
