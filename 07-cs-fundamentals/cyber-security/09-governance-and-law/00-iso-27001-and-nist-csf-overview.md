# ISO/IEC 27001 and NIST CSF 2.0 Overview

> **Summary:** ISO/IEC 27001 is a certifiable international standard for establishing an Information Security Management System (ISMS), while NIST CSF 2.0 is a voluntary cybersecurity risk-management framework organized around six functions—Govern, Identify, Protect, Detect, Respond, and Recover.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [CIA Triad](../00-foundations/00-cia-triad.md), [Threats, Vulnerabilities, and Risk](../00-foundations/01-threats-vulnerabilities-and-risk.md) |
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
**ISO/IEC 27001** (current edition: ISO/IEC 27001:2022) is the international standard specifying requirements for establishing, implementing, maintaining, and continually improving an **Information Security Management System (ISMS)**. An organization can be formally audited by an accredited third-party certification body and earn an ISO/IEC 27001 certificate.

**NIST Cybersecurity Framework (CSF) 2.0** (published February 2024 by the U.S. National Institute of Standards and Technology) is a voluntary, outcome-oriented framework for managing cybersecurity risk across organizations of any size or sector. CSF 2.0 expanded the original five functions (Identify, Protect, Detect, Respond, Recover) by adding a sixth overarching function: **Govern (GV)**.

## 2. Why It Exists
- **Shared Language Across Stakeholders:** Boards, regulators, engineers, and third-party vendors need a common vocabulary to discuss cybersecurity posture without drowning in vendor-specific jargon.
- **Systemic vs. Ad-Hoc Security:** Buying point tools (firewalls, EDR) without governance leads to blind spots, unowned risks, and stale policies. Both ISO/IEC 27001 and NIST CSF 2.0 turn security into a repeatable, risk-driven management cycle.
- **Enterprise Trust & Procurement:** B2B customers increasingly require objective evidence of security governance (such as an ISO 27001 certificate or a NIST CSF profile) before sharing sensitive data or signing contracts.
- **Strategic Alignment (NIST CSF 2.0 Govern):** Earlier frameworks often treated cybersecurity as a purely technical IT problem. Adding **Govern (GV)** explicitly ties cybersecurity strategy, risk appetite, roles, and supply-chain oversight to enterprise governance.

## 3. Intuition & Analogy
Think of **ISO/IEC 27001** as a **building code with a formal occupancy certificate**: it prescribes the management structure (clauses 4–10) and a catalog of reference controls (Annex A) you must consider, and an independent inspector verifies your compliance to issue a certificate.

Think of **NIST CSF 2.0** as an **architectural blueprint and maturity compass**: it does not force a single rigid checklist or issue a government certificate; instead, it defines *outcomes* (Functions, Categories, Subcategories) so you can measure where you are today (**Current Profile**), decide where you need to be (**Target Profile**), and prioritize the gap-closing roadmap.

## 4. How It Works
ISO/IEC 27001 operates on a continual improvement **Plan-Do-Check-Act (PDCA)** management cycle (Clauses 4–10), supported by **Annex A** (93 controls grouped into 4 themes in the 2022 revision: Organizational, People, Physical, and Technological). NIST CSF 2.0 centers **Govern (GV)** as the strategic hub that directs and informs the other five operational functions.

```mermaid
flowchart TB
    subgraph NIST["NIST CSF 2.0 Core Functions"]
        GV["Govern (GV): Strategy, Risk Appetite, Roles, Policy, Supply Chain"]
        ID["Identify (ID): Assets, Risks, Improvement"]
        PR["Protect (PR): Identity/Access, Awareness, Data, Platform, Resilience"]
        DE["Detect (DE): Continuous Monitoring, Adverse Event Analysis"]
        RS["Respond (RS): Incident Management, Analysis, Reporting, Mitigation"]
        RC["Recover (RC): Recovery Execution & Communication"]
        GV --> ID
        GV --> PR
        GV --> DE
        GV --> RS
        GV --> RC
        ID --> PR --> DE --> RS --> RC
    end
```

### ISO/IEC 27001:2022 Structure at a Glance
1. **Clauses 4–10 (Mandatory Management System Requirements):**
   - **Clause 4 (Context of the Organization):** Define scope, internal/external issues, and interested parties.
   - **Clause 5 (Leadership):** Top management commitment, security policy, roles and responsibilities.
   - **Clause 6 (Planning):** Risk assessment methodology, risk treatment plan, security objectives, and the **Statement of Applicability (SoA)**.
   - **Clause 7 (Support):** Resources, competence, awareness, communication, documented information.
   - **Clause 8 (Operation):** Execute risk assessments and risk treatment plans.
   - **Clause 9 (Performance Evaluation):** Monitoring, measurement, internal audits, management review.
   - **Clause 10 (Improvement):** Nonconformities, corrective actions, continual improvement.
2. **Annex A (93 Reference Controls in 4 Themes):**
   - **Organizational (37 controls):** Policies, threat intelligence, supplier security, incident management.
   - **People (8 controls):** Screening, terms of employment, awareness training, disciplinary process.
   - **Physical (14 controls):** Perimeters, physical entry, equipment security, clear desk/screen.
   - **Technological (34 controls):** Endpoint security, access rights, cryptography, logging, secure coding.
3. **Statement of Applicability (SoA):** Lists all 93 Annex A controls, states whether each is included or excluded, justifies exclusions, and records implementation status.

### NIST CSF 2.0 Structure at a Glance
1. **CSF Core:** Organized hierarchically into **6 Functions** -> **Categories** -> **Subcategories** (specific security outcomes), mapped to informative references (such as ISO 27001 and NIST SP 800-53).
2. **CSF Organizational Profiles:** Compare a **Current Profile** (present state) against a **Target Profile** (desired risk-informed state) to build an action plan.
3. **CSF Implementation Tiers (Tier 1 Partial to Tier 4 Adaptive):** Describe the rigor and maturity of cybersecurity risk governance—*not* a pass/fail compliance grade.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **ISMS** | Information Security Management System; a systematic set of policies, processes, roles, and controls to manage information security risk under ISO/IEC 27001. |
| **Statement of Applicability (SoA)** | Mandatory ISO 27001 document listing all Annex A controls, their inclusion/exclusion justification, and implementation status. |
| **Annex A (2022)** | Reference catalog of 93 security controls in ISO/IEC 27001:2022 organized into Organizational, People, Physical, and Technological themes. |
| **Govern (GV)** | The sixth function introduced in NIST CSF 2.0 covering cybersecurity risk strategy, expectations, policy, roles, and supply-chain risk oversight. |
| **CSF Profile** | A representation of an organization's current cybersecurity outcomes (**Current Profile**) or desired outcomes (**Target Profile**). |
| **CSF Tiers** | Four levels (1: Partial, 2: Risk Informed, 3: Repeatable, 4: Adaptive) characterizing how maturely an organization integrates cybersecurity risk decisions. |
| **PDCA Cycle** | Plan-Do-Check-Act continual improvement loop underpinning management systems like ISO/IEC 27001. |
| **Surveillance Audit** | Annual interim audit conducted in years 1 and 2 of an ISO 27001 3-year certification cycle to verify ongoing compliance. |

## 6. Worked Example / Numerical
**Scenario:** A SaaS startup wants to align its security program with **NIST CSF 2.0** while preparing for **ISO/IEC 27001:2022** certification in 9 months.

1. **Scope Definition (ISO Clause 4 / NIST GV.OC):** Management defines the ISMS scope as *"Production SaaS platform, AWS cloud infrastructure, and engineering/corporate endpoints supporting customer data"* (excluding legacy marketing static sites with no customer data).
2. **Gap Assessment (NIST Current vs. Target Profile):**
   - `GV.RM` (Risk Management Strategy): Current = Ad-hoc; Target = Formal quarterly risk register review.
   - `PR.AA` (Identity Management & Access Control): Current = MFA on VPN only; Target = Phishing-resistant MFA on all IdP, cloud, and production systems.
   - `DE.CM` (Continuous Monitoring): Current = CloudTrail enabled, no alerting; Target = Centralized SIEM alerts routed to on-call within 15 minutes.
3. **Risk Treatment & SoA Mapping (ISO Clause 6):**
   - For the 93 Annex A controls, 85 are marked *Included* (e.g., `A.8.24` Use of cryptography, `A.5.24` Incident management planning) and 8 are marked *Excluded with justification* (e.g., physical data-center environmental controls `A.7.11`–`A.7.12` where AWS owns physical facility controls under shared responsibility, though the startup still tracks AWS's ISO 27001/SOC 2 report under supplier security `A.5.19`).
4. **PDCA Verification (ISO Clauses 9–10):**
   - Month 6: Internal audit identifies missing access-review evidence for 3 contractors -> Corrective action logged -> Quarterly automated IAM review enforced.
   - Month 8–9: Accredited auditor performs **Stage 1** (documentation review) and **Stage 2** (implementation & evidence sampling) audits -> Certification issued for 3 years (with annual surveillance audits).

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **ISO/IEC 27001** | Globally recognized third-party certification; reduces repetitive vendor questionnaires; enforces disciplined documentation and continual improvement. | High administrative overhead; audit fees and preparation time (often 6–12 months); risk of "paper compliance" if treated as a checkbox exercise. |
| **NIST CSF 2.0** | Free, flexible, outcome-based; **Govern (GV)** bridges executives and engineers; scales from startups to critical infrastructure. | No formal accredited certification; organizations must choose underlying technical controls (e.g., NIST SP 800-53 or ISO Annex A) themselves. |

## 8. Comparison Table
| Dimension | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| :--- | :--- | :--- |
| **Nature** | Certifiable international management standard | Voluntary cybersecurity risk framework |
| **Issuing Body** | ISO / IEC | NIST (U.S. Department of Commerce) |
| **Core Structure** | Clauses 4–10 (ISMS) + Annex A (93 controls) | 6 Functions (GV, ID, PR, DE, RS, RC), Categories, Subcategories |
| **Certification** | Yes (3-year cycle via accredited body) | No formal certification (self-assessed or third-party attested) |
| **Cost to Obtain Standard** | Paid standard document (copyrighted) | Free, public domain |
| **Primary Strength** | Auditable governance & global B2B trust signal | Strategic risk alignment, executive communication, gap analysis |

## 9. Real-World Usage
- **Enterprise SaaS Sales:** Cloud vendors obtain ISO/IEC 27001 certification to satisfy international enterprise procurement teams (especially in Europe, APAC, and global markets).
- **Board & Executive Reporting:** CISOs use **NIST CSF 2.0** functions and **Target Profiles** to present quarterly maturity progress to the board of directors in plain business terms.
- **Combined Adoption:** Many mature security teams run an ISO 27001 ISMS as their operational backbone while mapping their metrics and board reporting to NIST CSF 2.0's six functions.

## 10. Common Misconceptions
- **"ISO 27001 certifies that a company is unhackable."** False. Certification verifies that an organization operates a compliant ISMS and manages risks systematically—it is not a guarantee against breaches.
- **"Every organization must implement all 93 Annex A controls."** False. Controls are selected based on risk assessment; inapplicable controls can be excluded in the Statement of Applicability (SoA) with valid justification.
- **"NIST CSF Tier 4 is always the goal."** False. NIST explicitly states that Tiers are not maturity grades where everyone needs Tier 4; a small business may intentionally target Tier 2 or Tier 3 based on its risk appetite and budget.
- **"NIST CSF 2.0 only has 5 functions."** False. NIST CSF 1.x had 5 functions; **NIST CSF 2.0** added **Govern (GV)** as the sixth function.

## 11. Quick Revision
- **ISO/IEC 27001:2022** is a certifiable ISMS standard built on Clauses 4–10 (PDCA) and Annex A (93 controls across 4 themes).
- The **Statement of Applicability (SoA)** is mandatory in ISO 27001 and justifies which Annex A controls are included or excluded.
- **NIST CSF 2.0** is a free, voluntary framework with **6 Functions**: **Govern (GV)**, Identify (ID), Protect (PR), Detect (DE), Respond (RS), and Recover (RC).
- **Govern (GV)** connects cybersecurity risk strategy, policy, roles, and supply-chain oversight to business objectives.
- **CSF Profiles** compare Current vs. Target states; **CSF Tiers (1–4)** measure risk-governance rigor, not pass/fail compliance.
- ISO 27001 certification runs on a **3-year cycle** (Stage 1 + Stage 2 initial audit, followed by annual surveillance audits).
- **1-Minute Spoken Interview Answer:** *"ISO/IEC 27001 and NIST CSF 2.0 are complementary security governance standards. ISO 27001 is a certifiable international standard for running an Information Security Management System—requiring mandatory clauses 4 through 10 on a Plan-Do-Check-Act cycle plus a Statement of Applicability mapping 93 Annex A controls. NIST CSF 2.0 is a free, voluntary, outcome-focused framework organized around six functions—Govern, Identify, Protect, Detect, Respond, and Recover—where the new Govern function ties risk appetite, roles, and supply-chain oversight directly to executive leadership. Organizations often use NIST CSF 2.0 for strategic gap analysis and board reporting while pursuing ISO 27001 certification for external auditability."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between ISO/IEC 27001 and NIST CSF 2.0?</summary>

- **Concise Answer (2–5 sentences):** ISO/IEC 27001 is a certifiable international standard specifying requirements for an Information Security Management System (ISMS), verified by accredited third-party auditors. NIST CSF 2.0 is a free, voluntary cybersecurity risk-management framework organized around six outcome functions without a formal certification program. Organizations often use NIST CSF 2.0 to structure strategy and gap analysis, and ISO 27001 to prove governance to customers.
- **Go Deeper:** ISO 27001 mandates specific management processes (Clauses 4–10) and a Statement of Applicability against Annex A's 93 controls. NIST CSF 2.0 focuses on *what* outcomes to achieve (Functions, Categories, Subcategories) and lets you pick which underlying control catalog to use.
- **Likely Follow-Up:** *Can you be "NIST CSF certified"?* — No, NIST does not issue certifications; organizations can only self-assess or hire a third party for an attestation/gap assessment.
- **Common Trap:** Confusing ISO 27001 (requirements for an ISMS) with ISO 27002 (implementation guidance for controls).
</details>

<details>
<summary>2. [Basic] What are the six functions of NIST CSF 2.0, and why was Govern added?</summary>

- **Concise Answer (2–5 sentences):** The six functions are **Govern (GV)**, Identify (ID), Protect (PR), Detect (DE), Respond (RS), and Recover (RC). Govern was added in CSF 2.0 (2024) to emphasize that cybersecurity is an enterprise risk-management discipline requiring executive oversight, clear roles, policy, and supply-chain governance. It sits at the center and informs all five operational functions.
- **Go Deeper:** Govern includes categories such as Organizational Context (`GV.OC`), Risk Management Strategy (`GV.RM`), Roles/Responsibilities (`GV.RR`), Policy (`GV.PO`), Oversight (`GV.OV`), and Cybersecurity Supply Chain Risk Management (`GV.SC`).
- **Likely Follow-Up:** *Which NIST standard maps incident response onto CSF 2.0?* — NIST SP 800-61 Rev. 3 (April 2025) aligns incident response directly with CSF 2.0 functions and subcategories.
- **Common Trap:** Reciting only the five CSF 1.1 functions and forgetting **Govern (GV)**.
</details>

<details>
<summary>3. [Basic] What is a Statement of Applicability (SoA) in ISO/IEC 27001?</summary>

- **Concise Answer (2–5 sentences):** The Statement of Applicability (SoA) is a mandatory ISO/IEC 27001 document that lists all 93 controls from Annex A and states whether each control is included or excluded from the ISMS. For included controls, it records implementation status; for excluded controls, it must provide a documented justification. Auditors rely heavily on the SoA to verify that risk treatment aligns with the organization's actual environment.
- **Go Deeper:** You cannot simply omit controls silently. Even if you use a cloud provider and exclude physical perimeter controls for data centers, you must document *why* (e.g., hosted on AWS) and address vendor oversight under supplier controls.
- **Likely Follow-Up:** *Can you add custom controls not in Annex A?* — Yes, the SoA must include any necessary controls identified by your risk assessment, even if they come from outside Annex A.
- **Common Trap:** Claiming the SoA is optional or that all 93 controls must be marked "implemented."
</details>

<details>
<summary>4. [Intermediate] How does ISO/IEC 27001's scope definition affect an audit?</summary>

- **Concise Answer (2–5 sentences):** The ISMS scope (Clause 4.3) defines the exact boundaries—people, processes, systems, and locations—covered by the ISO 27001 certificate. Auditors only test controls within that declared scope, and the final certificate explicitly states the scope. Narrowing the scope initially (e.g., to a single core SaaS product) speeds up certification, provided interfaces with out-of-scope systems are controlled.
- **Go Deeper:** A misleadingly narrow scope (e.g., certifying only the corporate HR office while excluding the production SaaS platform) is a red flag for enterprise buyers, so scoping is both a technical and commercial decision.
- **Likely Follow-Up:** *What happens during Stage 1 vs. Stage 2 of an ISO 27001 audit?* — Stage 1 reviews ISMS documentation (scope, policies, risk methodology, SoA) for readiness; Stage 2 samples operational evidence to verify controls actually work in practice.
- **Common Trap:** Thinking an ISO 27001 certificate automatically covers the entire company regardless of the scope statement.
</details>

<details>
<summary>5. [Intermediate] What are NIST CSF Profiles and Implementation Tiers, and how do they differ?</summary>

- **Concise Answer (2–5 sentences):** **Profiles** represent the specific cybersecurity outcomes an organization currently achieves (**Current Profile**) versus what it aims to achieve (**Target Profile**) based on business risk. **Tiers** (Tier 1 Partial through Tier 4 Adaptive) describe the rigor and maturity of the organization's risk-governance practices. Profiles define *what* outcomes you target; Tiers describe *how maturely* you govern risk decisions.
- **Go Deeper:** Comparing Current and Target Profiles produces a prioritized roadmap of security projects. Tiers help leadership see whether risk management is ad-hoc (Tier 1) or continuously adapted with threat intelligence and business integration (Tier 4).
- **Likely Follow-Up:** *Should every startup aim for Tier 4?* — No; Tier 4 requires significant investment and is usually appropriate only for high-risk or critical-infrastructure environments.
- **Common Trap:** Treating NIST CSF Tiers as a compliance certification level (like PCI-DSS levels).
</details>

<details>
<summary>6. [Intermediate] What changed in ISO/IEC 27001:2022 compared to the 2013 edition?</summary>

- **Concise Answer (2–5 sentences):** ISO/IEC 27001:2022 reorganized Annex A from 114 controls across 14 domains into **93 controls across 4 themes** (Organizational, People, Physical, Technological). It merged redundant controls, introduced 11 new controls (such as threat intelligence, cloud security, configuration management, data masking, and secure coding), and added control attributes for easier filtering. Clauses 4–10 received minor updates for alignment with ISO's harmonized structure.
- **Go Deeper:** The 11 new controls reflect modern engineering realities—especially cloud services (`A.5.23`), information deletion (`A.8.10`), data leakage prevention (`A.8.12`), and web filtering (`A.8.23`).
- **Likely Follow-Up:** *Why did ISO add attributes (like NIST CSF function mappings) to controls in 27002:2022?* — To help organizations filter controls by cybersecurity concepts (Identify, Protect, Detect, Respond, Recover) and operational capabilities.
- **Common Trap:** Quoting "114 controls and 14 domains" from the deprecated 2013 version as current.
</details>

<details>
<summary>7. [Advanced] How would you integrate NIST CSF 2.0's Govern function with an existing ISO 27001 ISMS?</summary>

- **Concise Answer (2–5 sentences):** An existing ISO 27001 ISMS already satisfies most **Govern (GV)** outcomes through Clauses 4–6 (context, leadership, policy, risk assessment) and Annex A supplier/governance controls. Integration means mapping `GV.OC`, `GV.RM`, `GV.RR`, `GV.PO`, `GV.OV`, and `GV.SC` directly to ISMS artifacts (scope, risk register, RACI matrix, security policy, management review minutes, and vendor assessments). This lets teams use one set of evidence for both ISO audits and CSF-based board reporting.
- **Go Deeper:** Where ISO 27001 can feel internal and document-heavy, NIST CSF 2.0's `GV.OV` (Oversight) and `GV.SC` (Supply Chain) push teams to measure whether risk decisions actually align with executive risk appetite and third-party criticality.
- **Likely Follow-Up:** *How do you handle a gap where an ISO control is implemented but NIST `GV.OV` shows poor executive visibility?* — Introduce KPI/KRI dashboards into ISO Clause 9.3 (Management Review) so risk metrics reach leadership quarterly.
- **Common Trap:** Maintaining two separate, duplicated governance programs and spreadsheets instead of cross-mapping a single control library.
</details>

<details>
<summary>8. [Advanced] What is "paper compliance" in ISO 27001, and how do engineering teams prevent it?</summary>

- **Concise Answer (2–5 sentences):** "Paper compliance" occurs when an organization writes polished policies to pass an audit while actual engineering practices remain insecure—for example, documenting quarterly access reviews that are rubber-stamped without checking permissions. Teams prevent it by automating control evidence (e.g., IaC policy-as-code, automated IAM deprovisioning, CI/CD security gates) and tying controls to real risk reduction rather than audit theater.
- **Go Deeper:** Modern auditors increasingly sample live system configurations (AWS IAM, GitHub branch protection, SIEM alert logs) rather than accepting static PDFs. Embedding controls into developer workflows makes compliance a byproduct of good engineering.
- **Likely Follow-Up:** *Give an example of automating an ISO 27001 Annex A control.* — Automating `A.8.9` (Configuration management) via Terraform + OPA/Checkov checks in CI/CD, which both prevents misconfigurations and generates immutable audit logs.
- **Common Trap:** Assuming passing an annual audit means operational security posture is strong throughout the year.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A fintech company uses AWS for production, Okta for SSO, and GitHub for source code. List 3 NIST CSF 2.0 functions and map one concrete technical control in their stack to each.
- **Solution:**
  1. **Govern (`GV.SC` - Supply Chain):** Require annual SOC 2 Type II / ISO 27001 review of AWS, Okta, and GitHub and maintain a vendor risk register.
  2. **Protect (`PR.AA` - Identity & Access Management):** Enforce hardware-backed/phishing-resistant MFA (FIDO2/WebAuthn) in Okta and least-privilege IAM roles in AWS.
  3. **Detect (`DE.CM` - Continuous Monitoring):** Stream AWS CloudTrail, Okta system logs, and GitHub audit logs into a SIEM with automated alerting on anomalous privilege escalations.

**Problem 2:** During an ISO/IEC 27001:2022 gap assessment, a fully remote startup (no physical office or on-prem servers) asks whether it can exclude all 14 Physical controls (`A.7.1`–`A.7.14`) in its Statement of Applicability. Evaluate this decision.
- **Solution:** They **cannot** blindly exclude all 14 physical controls. While facility perimeter/environmental controls (`A.7.1`–`A.7.3`, `A.7.11`) may be excluded with justification because AWS/cloud providers own data-center facilities, **endpoint/remote-work physical controls** still apply—such as `A.7.7` (Clear desk and clear screen), `A.7.9` (Security of assets off-premises, e.g., laptop full-disk encryption and travel rules), and `A.7.14` (Secure disposal/re-use of equipment when offboarding employees).

## 14. Further Reading
- [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-61 Rev. 3 (Incident Response aligned to CSF 2.0)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [ISO/IEC 27001:2022 Overview (ISO)](https://www.iso.org/standard/27001)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: Risk Management](./01-risk-management.md)
