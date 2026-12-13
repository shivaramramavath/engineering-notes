# Security Compliance and Audits (SOC 2, PCI-DSS, HIPAA)

> **Summary:** Security compliance translates regulatory, contractual, and industry requirements—such as SOC 2, PCI-DSS, and HIPAA—into auditable controls verified by independent assessors.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [ISO/IEC 27001 and NIST CSF 2.0 Overview](./00-iso-27001-and-nist-csf-overview.md), [Risk Management](./01-risk-management.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Security Compliance** is the process of meeting mandatory laws, industry standards, or contractual security obligations, while a **Security Audit** is an independent, evidence-based evaluation of whether controls are properly designed and operating effectively.

Three of the most common compliance regimes encountered by software and cloud engineering teams are:
- **SOC 2 (System and Organization Controls 2):** An AICPA attestation framework evaluating service organizations against five **Trust Services Criteria (TSC)**: Security (mandatory), Availability, Processing Integrity, Confidentiality, and Privacy.
- **PCI-DSS (Payment Card Industry Data Security Standard):** A mandatory contractual security standard (current version **v4.0.1**) for any entity that stores, processes, or transmits cardholder data (CHD) or sensitive authentication data (SAD).
- **HIPAA (Health Insurance Portability and Accountability Act):** A U.S. federal law (including the **HIPAA Security Rule** and **Privacy Rule**) protecting **Protected Health Information (PHI / ePHI)** handled by Covered Entities and Business Associates.

## 2. Why It Exists
- **Third-Party Assurance:** Enterprise buyers cannot personally inspect the codebases and AWS accounts of every SaaS vendor; independent audit reports (like SOC 2 Type II) provide standardized trust.
- **Consumer & Ecosystem Protection:** Payment networks (Visa, Mastercard, etc.) enforce PCI-DSS to prevent card fraud, while governments enact laws like HIPAA to protect sensitive medical records from misuse or exposure.
- **Legal & Financial Accountability:** Compliance creates enforceable baselines with penalties (fines, loss of card-processing privileges, breach notification mandates) for negligence.

## 3. Intuition & Analogy
Think of **financial accounting audits** vs. **restaurant health inspections**:
- **SOC 2** is like an **annual CPA financial audit**: an independent CPA firm checks your internal controls against the AICPA criteria and writes an attestation report for your B2B customers.
- **PCI-DSS** is like **airline safety certification**: if you want to operate in the payment card ecosystem, you must pass strict technical rules (encryption, segmentation, MFA, vulnerability scanning) or lose your license to process cards.
- **HIPAA** is like **medical confidentiality law**: it protects patient health data with statutory rules and requires a formal **Business Associate Agreement (BAA)** whenever a cloud vendor touches ePHI.

## 4. How It Works
Compliance audits follow a structured **Readiness -> Evidence Collection -> Sampling & Testing -> Attestation/Remediation** lifecycle:

```mermaid
flowchart LR
    A["1. Scope & Gap Analysis (CDE / ePHI / TSC)"] --> B["2. Control Implementation & Policy Alignment"]
    B --> C["3. Observation Window (Evidence Collection)"]
    C --> D["4. Independent Audit (Walkthroughs & Sampling)"]
    D --> E["5. Report / Attestation (Unqualified vs Qualified)"]
    E --> C
```

### Core Mechanics of Each Standard
1. **SOC 2 (AICPA Trust Services Criteria):**
   - **Security (Common Criteria / CC1–CC9)** is *always* required; Availability, Confidentiality, Processing Integrity, and Privacy are optional based on customer commitments.
   - **Type I vs. Type II:**
     - **Type I:** Point-in-time snapshot—evaluates whether controls are *suitably designed* on a single date.
     - **Type II:** Observation period (typically **3 to 12 months**)—evaluates both design *and* **operating effectiveness** over time through random evidence sampling.
2. **PCI-DSS (v4.0 / v4.0.1):**
   - Built around **12 high-level requirements** (network security, secure configurations, protecting stored account data, encrypting transmission, anti-malware, secure systems, access control, MFA, physical security, logging/monitoring, security testing, and security policies).
   - **Scope Reduction:** Isolating the **Cardholder Data Environment (CDE)** via network segmentation or outsourcing raw card handling to a PCI-validated tokenizer/processor dramatically shrinks audit scope.
   - Validated via **ROC** (Report on Compliance by a Qualified Security Assessor, QSA) for high-volume merchants/processors or **SAQ** (Self-Assessment Questionnaire) for smaller merchants.
3. **HIPAA (Security Rule & Privacy Rule):**
   - Applies to **Covered Entities** (hospitals, insurers, clinics) and **Business Associates** (SaaS/cloud vendors handling ePHI on their behalf).
   - Requires **Administrative**, **Physical**, and **Technical Safeguards** (e.g., unique user IDs, audit controls, integrity controls, transmission security), plus a signed **BAA** between Covered Entities and Business Associates.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Trust Services Criteria (TSC)** | The five AICPA criteria used in SOC 2: Security, Availability, Processing Integrity, Confidentiality, and Privacy. |
| **SOC 2 Type I vs. Type II** | Type I tests control *design* at a point in time; Type II tests design *and operating effectiveness* over an observation period (3–12 months). |
| **Unqualified vs. Qualified Opinion** | Unqualified = clean audit pass (controls met criteria); Qualified = passed *except* for noted material exceptions/deficiencies. |
| **Cardholder Data Environment (CDE)** | Systems, networks, and people that store, process, or transmit cardholder data—or connect directly to those systems. |
| **QSA / ASV** | Qualified Security Assessor (audits PCI-DSS ROC) and Approved Scanning Vendor (performs quarterly external PCI vulnerability scans). |
| **PHI / ePHI** | Protected Health Information (any health data linked to an individual identifier) and its electronic form under HIPAA. |
| **Business Associate Agreement (BAA)** | Legally binding contract under HIPAA defining how a vendor safeguards ePHI and reports breaches. |
| **Compensating Control** | Alternative control that achieves an equivalent security objective when a primary control is technically infeasible. |

## 6. Worked Example / Numerical
**Scenario:** A SaaS startup processes 150,000 card transactions/year and also sells a healthcare scheduling module handling ePHI. They want to minimize compliance cost while winning enterprise deals.

1. **PCI-DSS Scope Reduction Calculation:**
   - **Naive Architecture:** Frontend + Backend API + Postgres DB all handle raw 16-digit PANs (Primary Account Numbers). **Result:** 45 microservices, 120 AWS instances, and developer laptops touching production are in the **CDE** -> requires full QSA audit, quarterly ASV scans across all public endpoints, and strict segmentation.
   - **Tokenized Architecture:** Browser uses Stripe/Adyen hosted iframe (Elements) -> card data goes directly to the PCI Level 1 processor -> backend only receives an opaque token (`tok_123`). **Result:** Backend never stores, processes, or transmits raw PANs; startup qualifies for **SAQ A** (the smallest PCI self-assessment, ~20–30 controls instead of 300+ requirements).
2. **SOC 2 Type II + HIPAA Alignment:**
   - The startup selects **Security + Availability + Confidentiality** for its SOC 2 Type II (6-month observation window) and signs a **BAA** with AWS (using only HIPAA-eligible AWS services like encrypted RDS, S3, KMS).
   - **Evidence Sampling Example:** Over 180 days, the auditor requests a population list of all 40 production code deployments and 25 new hires, then randomly samples **10 deployments** (verifying PR approval + CI checks) and **5 new hires** (verifying background check + security training + least-privilege onboarding). Missing evidence on 2 of 5 hires can trigger an audit **exception** in the Type II report.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Formal Audits (SOC 2, PCI, HIPAA)** | Enforces baseline hygiene (MFA, logging, access reviews, encryption); unlocks enterprise and regulated markets. | Expensive ($20k–$150k+ in auditor fees + engineering hours); point-in-time or backward-looking snapshots can lag behind zero-day threats. |
| **Compliance Automation Platforms** | Continuous evidence collection (API integrations with AWS, GitHub, Okta) reduces manual screenshots. | Risk of false confidence—green dashboards do not replace threat modeling or secure architecture. |

## 8. Comparison Table
| Dimension | SOC 2 | PCI-DSS (v4.0.1) | HIPAA |
| :--- | :--- | :--- | :--- |
| **Type** | Voluntary attestation framework | Mandatory industry/contractual standard | U.S. federal law (statutory) |
| **Governing Body** | AICPA | PCI Security Standards Council | U.S. HHS (Office for Civil Rights) |
| **Protected Scope** | Customer/service data (5 TSCs) | Cardholder Data (PAN, CVV/SAD) | Protected Health Information (PHI/ePHI) |
| **Output / Proof** | SOC 2 Type I or Type II Report | ROC (via QSA) or SAQ + AOC | Internal Risk Analysis, Safeguards, BAA |
| **Prescriptiveness** | Principle-based (criteria, not fixed tools) | Highly prescriptive (specific technical rules) | Risk-based safeguards (Required vs. Addressable) |
| **Consequence of Failure** | Lost enterprise deals, audit exceptions | Fines, higher transaction fees, losing card processing | Civil/criminal penalties, mandatory breach reporting |

## 9. Real-World Usage
- **Enterprise Sales Acceleration:** B2B SaaS companies publish a **Trust Center** hosting their SOC 2 Type II report (under NDA) and ISO 27001 certificate to shorten procurement cycles from months to days.
- **Payment Architecture:** Virtually all modern startups avoid storing raw credit card numbers, delegating card capture to tokenized iframes so their application servers stay out of heavy PCI-DSS scope.
- **Healthcare Cloud:** Cloud providers (AWS, GCP, Azure) do *not* become "HIPAA certified" as a blanket status; instead, customers sign a **BAA** with the cloud provider and configure HIPAA-eligible services securely under the Shared Responsibility Model.

## 10. Common Misconceptions
- **"Compliance equals security."** False. Compliance is a *minimum baseline* of verifiable controls; an organization can be PCI-DSS compliant or hold a clean SOC 2 report and still be breached via an unpatched zero-day, social engineering, or a logic flaw.
- **"SOC 2 Type I and Type II are the same."** False. Type I only checks that controls exist on paper/configuration on a single day; Type II proves you actually followed them consistently for months.
- **"AWS/GCP being HIPAA-compliant means my app on AWS is automatically HIPAA-compliant."** False. Under the Shared Responsibility Model, you must still sign a BAA, encrypt ePHI, enforce IAM least privilege, and maintain audit logs in your application.
- **"PCI-DSS allows storing CVV/CVC if it is encrypted."** False. Sensitive Authentication Data (SAD)—including CVV2/CVC2 and full magnetic-stripe/chip track data—must **never** be stored after authorization, even if encrypted.

## 11. Quick Revision
- **SOC 2** (AICPA) evaluates **5 Trust Services Criteria**: Security (mandatory), Availability, Processing Integrity, Confidentiality, and Privacy.
- **SOC 2 Type I** = point-in-time design; **SOC 2 Type II** = operating effectiveness over an observation period (3–12 months).
- **PCI-DSS** protects cardholder data; **tokenization / hosted iframes** shrink the Cardholder Data Environment (CDE) scope.
- **CVV/SAD** must **never** be stored post-authorization, even encrypted.
- **HIPAA** protects **PHI/ePHI** via Administrative, Physical, and Technical Safeguards and requires a **BAA** for third-party vendors.
- Compliance is a **floor, not a ceiling**—it does not guarantee immunity from breaches.
- **1-Minute Spoken Interview Answer:** *"Security compliance aligns engineering controls with external standards like SOC 2, PCI-DSS, and HIPAA. SOC 2 is an AICPA attestation where an independent CPA audits the mandatory Security criterion—plus optional Availability, Confidentiality, Processing Integrity, and Privacy criteria—either at a point in time for Type I or over a 3-to-12-month observation window for Type II. PCI-DSS is a prescriptive payment standard protecting cardholder data, where teams use tokenization and network segmentation to shrink the Cardholder Data Environment. HIPAA is a U.S. law protecting electronic health records through administrative, physical, and technical safeguards plus a signed Business Associate Agreement. Crucially, compliance proves baseline governance, not complete security."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between SOC 2 Type I and SOC 2 Type II?</summary>

- **Concise Answer (2–5 sentences):** A **SOC 2 Type I** report evaluates whether an organization's security controls are suitably *designed* at a specific point in time (a single date). A **SOC 2 Type II** report evaluates both the design *and* the *operating effectiveness* of those controls over an observation period, typically 3 to 12 months. Enterprise buyers strongly prefer Type II because it proves controls are consistently followed, not just configured for audit day.
- **Go Deeper:** For a Type II audit, auditors pull population lists (e.g., all PRs, all terminated employees, all quarterly access reviews) across the window and sample items to verify zero gaps.
- **Likely Follow-Up:** *Which Trust Services Criterion is mandatory in every SOC 2 audit?* — **Security** (also called the Common Criteria).
- **Common Trap:** Saying Type II just has "more controls" than Type I—the controls are the same; the difference is point-in-time design vs. sustained operational proof.
</details>

<details>
<summary>2. [Basic] What are the five SOC 2 Trust Services Criteria?</summary>

- **Concise Answer (2–5 sentences):** The five Trust Services Criteria (TSC) are **Security** (mandatory), **Availability**, **Processing Integrity**, **Confidentiality**, and **Privacy**. Security covers protection against unauthorized access (Common Criteria CC1–CC9). Organizations add the other four based on their product—for example, Availability for SLA-backed SaaS or Confidentiality for sensitive B2B data.
- **Go Deeper:** Notice the overlap with the CIA triad: Confidentiality and Availability map directly, while Processing Integrity extends Integrity to accurate/timely system processing.
- **Likely Follow-Up:** *What is the difference between Confidentiality and Privacy in SOC 2?* — Confidentiality protects *business/organizational* secrets (source code, financial data, NDAs), whereas Privacy specifically governs *personal information* of individuals (collection, consent, retention).
- **Common Trap:** Assuming all five criteria are mandatory for every SOC 2 report.
</details>

<details>
<summary>3. [Basic] How do engineering teams minimize PCI-DSS scope?</summary>

- **Concise Answer (2–5 sentences):** The most effective way to minimize PCI-DSS scope is to **avoid touching raw cardholder data** by using a PCI-validated third-party processor's hosted payment fields or iframes (tokenization). If raw card data must enter your environment, you minimize scope through strict **network segmentation** (isolating the Cardholder Data Environment into dedicated subnets/VPCs with tightly controlled firewalls) so unrelated corporate and application systems are out of scope.
- **Go Deeper:** Under PCI-DSS, any system connected to or able to impact the CDE (including shared identity providers, logging servers, or jump hosts) can be pulled into scope if segmentation is weak.
- **Likely Follow-Up:** *Can you store a customer's CVV encrypted in your database for recurring billing?* — No; Sensitive Authentication Data (CVV/CVC) must never be stored after authorization, even if encrypted.
- **Common Trap:** Thinking that simply encrypting PANs in your main application database removes the server from PCI-DSS scope (the server still processes/encrypts it, so it remains in scope).
</details>

<details>
<summary>4. [Intermediate] What is a HIPAA Business Associate Agreement (BAA), and when is it required?</summary>

- **Concise Answer (2–5 sentences):** A **Business Associate Agreement (BAA)** is a legally binding contract required under HIPAA whenever a **Covered Entity** (like a hospital or insurer) uses a third-party vendor (**Business Associate**) that creates, receives, maintains, or transmits **Protected Health Information (PHI)**. The BAA obligates the vendor to implement HIPAA safeguards, restrict unauthorized uses of PHI, and report security breaches.
- **Go Deeper:** Even if a cloud provider only stores *encrypted* ePHI and claims it cannot read the data, the U.S. HHS considers it a Business Associate ("no-view" conduit exceptions are narrow), so a BAA is still required.
- **Likely Follow-Up:** *What if a vendor refuses to sign a BAA?* — You cannot legally send PHI/ePHI to that vendor; you must either switch vendors or strip/de-identify all 18 HIPAA identifiers before sending data.
- **Common Trap:** Assuming a SOC 2 Type II report replaces the need for a signed BAA.
</details>

<details>
<summary>5. [Intermediate] Why is "compliance != security" a critical principle for engineers?</summary>

- **Concise Answer (2–5 sentences):** Compliance frameworks define a minimum baseline of auditable controls, often updated slowly and tested via periodic sampling. Attackers do not stop at audit checklists—they exploit unpatched zero-days, business-logic flaws, social engineering, and misconfigurations introduced *between* annual audits. Treating compliance as the ceiling rather than the floor leads to a false sense of security.
- **Go Deeper:** Real security requires threat modeling, continuous detection, chaos/penetration testing, and rapid incident response—going beyond what a static compliance checklist demands.
- **Likely Follow-Up:** *If compliance doesn't guarantee security, why do we invest in it?* — It establishes baseline hygiene, enforces executive accountability, satisfies laws/contracts, and unlocks enterprise revenue.
- **Common Trap:** Treating compliance as useless bureaucracy instead of a useful baseline that must be paired with threat-driven engineering.
</details>

<details>
<summary>6. [Intermediate] What is an audit "exception" (or qualified opinion), and how do teams handle it?</summary>

- **Concise Answer (2–5 sentences):** An audit **exception** occurs when sampled evidence shows a control failed to operate as designed during the observation period (e.g., an offboarded employee's access wasn't revoked within the 24-hour SLA). Minor, isolated exceptions are noted in the report alongside management's remediation response; systemic failures across key controls can result in a **qualified** (or adverse) opinion. Teams handle exceptions by conducting root-cause analysis, automating the broken control, and documenting the fix.
- **Go Deeper:** In SOC 2 Type II, a single exception does not automatically mean "fail"—enterprise customers read Section 4 of the report to judge whether management's explanation and fix are credible.
- **Likely Follow-Up:** *How do you prevent offboarding access-revocation exceptions?* — Automate SCIM/IdP deprovisioning triggered directly from the HRIS termination event.
- **Common Trap:** Believing auditors will hide or delete a failed sample if you fix it during the audit.
</details>

<details>
<summary>7. [Advanced] What are "compensating controls" in PCI-DSS, and what makes one valid?</summary>

- **Concise Answer (2–5 sentences):** A **compensating control** is an alternative security measure used when an organization cannot meet a specific PCI-DSS requirement due to legitimate technical or business constraints (e.g., a legacy mainframe that cannot support MFA). To be valid, it must meet the **intent and rigor** of the original requirement, provide a similar level of defense, go *above and beyond* existing requirements, and be documented with a formal Compensating Control Worksheet.
- **Go Deeper:** Convenience or cost alone is rarely accepted as a valid business constraint; and under PCI-DSS v4.0, organizations also have a "Customized Approach" option for mature teams that design custom controls meeting the stated objective.
- **Likely Follow-Up:** *Give an example of a valid compensating control for a legacy system lacking native encryption at rest.* — Isolating the system on a dedicated VLAN, enforcing full-volume hardware encryption on the underlying storage array, restricting access via a jump host with MFA, and enabling strict file-integrity monitoring.
- **Common Trap:** Treating an existing baseline control (like a standard firewall) as a compensating control for a missing requirement.
</details>

<details>
<summary>8. [Advanced] How would you design an engineering workflow so SOC 2 / ISO 27001 evidence is generated automatically?</summary>

- **Concise Answer (2–5 sentences):** Embed controls directly into developer tooling so every normal action leaves an immutable audit trail. Use **GitHub/GitLab branch protection** (requiring 2 reviewers + passing CI SAST/SCA checks) for change-management evidence, **Terraform + Policy-as-Code (OPA)** for configuration management, **IdP + SCIM + automated access-review bots** for IAM evidence, and **centralized SIEM/log archiving** for monitoring. Compliance tools then pull this evidence via read-only APIs instead of engineers taking manual screenshots.
- **Go Deeper:** This "compliance-as-code" approach eliminates the annual pre-audit crunch and catches drift in real time rather than 6 months later during auditor sampling.
- **Likely Follow-Up:** *What evidence is hardest to automate?* — Human-centric processes like security incident tabletop exercises, vendor risk reviews, and executive risk-acceptance sign-offs still require structured ticketing/workflow records.
- **Common Trap:** Relying on manual spreadsheets and quarterly calendar reminders for high-frequency engineering controls like PR reviews and server patching.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A B2B healthcare analytics startup stores patient diagnostic PDFs in AWS S3 and processes hospital clinic subscriptions via Stripe. Identify which compliance regimes apply and explain why.
- **Solution:**
  - **HIPAA:** Applies directly because patient diagnostic PDFs are **ePHI**, making the startup a **Business Associate** of the hospital clinics (Covered Entities). They must sign BAAs with both the clinics and AWS, and implement HIPAA Administrative, Physical, and Technical Safeguards.
  - **PCI-DSS:** Applies to payment processing, but using Stripe's hosted checkout/elements minimizes scope to **SAQ A** because raw cardholder data never touches the startup's servers.
  - **SOC 2 (Type II):** Not legally mandated, but practically required by hospital procurement teams to prove ongoing Security, Availability, and Confidentiality controls.

**Problem 2:** During a SOC 2 Type II audit covering Jan 1–Dec 31, the auditor finds that 3 out of 20 sampled production deployments bypassed peer code review because an admin temporarily disabled branch protection during an outage. What is the audit impact, and how should the team fix it?
- **Solution:**
  - **Impact:** This will likely be recorded as a **control exception** in the Type II report (emergency change management did not follow documented approval/retroactive review rules).
  - **Fix:** Implement a formal **Emergency Change Procedure**: keep branch protection enforced, or if emergency break-glass access is used, trigger an automated PagerDuty/Slack alert and require a documented **post-deployment peer review within 24–48 hours** linked to the incident ticket.

## 14. Further Reading
- [AICPA SOC 2 Trust Services Criteria Overview](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [PCI Security Standards Council (PCI-DSS Standards)](https://www.pcisecuritystandards.org/document_library/)
- [U.S. HHS HIPAA Security Rule Summary](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)

---
**Navigation:** [Previous: Risk Management](./01-risk-management.md) | [Module Index](./README.md) | [Next: Privacy Law Overview](./03-privacy-law-overview.md)
