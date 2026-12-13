# Bug Bounty Overview

> **Summary:** A crowdsourced vulnerability-disclosure model in which organizations invite external security researchers to find and privately report security flaws under clear scope, legal Safe Harbor, and reward rules.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Vulnerability Management](./03-vulnerability-management.md), [Penetration Testing Methodology](./04-penetration-testing-methodology.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–25 min |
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

A **Bug Bounty Program** is a formal **Coordinated Vulnerability Disclosure (CVD)** channel—often hosted on platforms like HackerOne or Bugcrowd, or self-hosted via `security.txt` (RFC 9116)—where organizations offer monetary rewards (bounties) or recognition to independent security researchers who responsibly report valid vulnerabilities within a defined scope.

Closely related is a **Vulnerability Disclosure Policy (VDP)**:
- A **VDP** provides a legal, safe reporting channel (*without* monetary rewards) so anyone who accidentally or ethically finds a bug knows how to report it safely.
- A **Bug Bounty** adds financial incentives on top of a VDP to attract continuous, proactive testing from a global researcher pool.

---

## 2. Why It Exists

Even organizations with strong internal AppSec teams and annual pentests face blind spots:
- **Continuous code velocity:** Modern CI/CD deploys changes daily, whereas annual pentests are point-in-time snapshots.
- **Diverse attacker perspectives:** Thousands of independent researchers bring varied specializations (mobile, cloud IAM, GraphQL, race conditions) that a single small team cannot match.
- **Safe alternative to silence or black markets:** Without a clear reporting channel and **Safe Harbor** legal protection, well-meaning researchers fear lawsuits and stay silent, while malicious actors exploit bugs covertly.

---

## 3. Intuition & Analogy

Think of a **neighborhood watch with a reward program** for building safety:
- Instead of hiring only one inspector once a year, the city publishes clear rules: *"If you notice an unlocked side gate or faulty fire escape on listed public buildings, report it privately to the safety office—don't enter private apartments, don't break anything—and we'll thank you (VDP) or pay a finder's fee based on severity (Bug Bounty)."*

---

## 4. How It Works

```mermaid
flowchart LR
    A["1. Researcher Reads Policy (Scope + Safe Harbor)"] --> B["2. Researcher Discovers & Privately Reports Bug"]
    B --> C["3. Triage Team Validates (Repro, In-Scope, Not Duplicate)"]
    C -->|"Invalid / OOS / Duplicate"| D["Closed (Informative / Duplicate / N/A)"]
    C -->|"Valid & Unique"| E["4. Severity & Impact Assessed -> Bounty Awarded"]
    E --> F["5. Engineering Fixes & Verifies"]
    F --> G["6. Coordinated Disclosure (Optional Public Write-Up)"]
```

### Core Program Pillars

1. **Scope Definition:** Explicitly lists in-scope domains, apps, and APIs, and out-of-scope items (e.g., third-party vendors, social engineering, automated noisy scanning, DoS).
2. **Safe Harbor:** A legal commitment that the organization will not pursue legal action against researchers who follow the policy in good faith.
3. **Triage & Deduplication:** Internal or platform triagers reproduce the report, check whether it is already known (**Duplicate**), and rate its real-world impact.
4. **Remediation & Payout:** Engineering fixes the root cause; the researcher receives a bounty scaled to severity/impact (often at triage or resolution).
5. **Coordinated Disclosure:** Public disclosure (if permitted) happens only *after* the fix is deployed and verified.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **VDP (Vulnerability Disclosure Policy)** | A public policy explaining how to report security bugs safely, typically without cash bounties. |
| **Safe Harbor** | Legal assurance protecting good-faith researchers who adhere to program rules from prosecution under anti-hacking laws. |
| **Coordinated Vulnerability Disclosure (CVD)** | Reporting flaws privately to the vendor and allowing a reasonable remediation window before public disclosure. |
| **`security.txt` (RFC 9116)** | A standardized file at `/.well-known/security.txt` listing security contact info, encryption keys, and VDP/bounty URLs. |
| **Triage** | The process of validating incoming reports for reproducibility, scope compliance, uniqueness, and severity. |
| **Duplicate** | A valid report describing a bug already submitted by another researcher or known internally; typically ineligible for a second bounty. |
| **Informative / N/A** | Report classifications for out-of-scope, non-reproducible, or theoretical issues without demonstrated security impact. |
| **Signal-to-Noise Ratio** | The proportion of valid, actionable reports versus spam/invalid submissions received by a program. |

---

## 6. Worked Example / Numerical

**Scenario (Program Triage & Cost-Efficiency):**
A mid-size SaaS company runs a public bug bounty program for 1 year and receives `200` submissions:
- `110` are **N/A or Informative** (automated scanner output, missing headers without impact, out-of-scope).
- `50` are **Duplicates** of previously reported bugs.
- `40` are **Valid & Unique**:
  - `22` Low (`$200` avg) = `$4,400`
  - `12` Medium (`$750` avg) = `$9,000`
  - `5` High (`$2,500` avg) = `$12,500`
  - `1` Critical (`$8,000`) = `$8,000`

```text
Total valid/unique rate = 40 / 200 = 20% (signal-to-noise ratio)
Total bounty payouts    = $4,400 + $9,000 + $12,500 + $8,000 = $33,900
Average cost per valid bug = $33,900 / 40 = $847.50
```

**Operational insight:** Pay-for-results economics mean the company paid `$0` for the `160` duplicate/invalid reports in bounties, *but* triage labor for `200` reports is still a real operational cost—which is why mature programs launch a **VDP** or **private invite-only bounty** first before going fully public.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Outcome-based pricing** | Pay only for valid, unique vulnerabilities discovered. | High volume of low-quality/AI-generated spam reports requires dedicated triage capacity. |
| **Continuous testing** | Researchers test newly deployed features 24/7. | Coverage is uneven—researchers gravitate toward "bounty-rich" areas and may ignore boring internal/legacy surfaces. |
| **Private vs. Public program** | Private programs limit noise and test maturity before public launch. | Public programs maximize researcher diversity and brand transparency. |

---

## 8. Comparison Table

| Dimension | Vulnerability Disclosure Policy (VDP) | Bug Bounty Program | Penetration Test |
| :--- | :--- | :--- | :--- |
| **Primary Purpose** | Provide a safe, legal reporting channel | Incentivize continuous external bug hunting | Systematic, time-boxed compliance/risk validation |
| **Financial Reward** | None (recognition / Hall of Fame) | Cash bounties tiered by severity | Fixed contract fee for time/scope |
| **Coverage Guarantee** | None (opportunistic reports) | None (researchers choose targets) | Structured coverage of agreed scope |
| **Best Starting Point?** | **Yes** — every org should have a VDP | After basic hygiene & triage capacity exist | Required for compliance & structured assurance |

---

## 9. Real-World Usage

- **Government & Critical Infrastructure VDPs:** Many governments and enterprises mandate `/.well-known/security.txt` and a VDP so researchers can report exposed portals safely without legal fear.
- **Private-to-Public Progression:** Companies typically fix obvious scanner findings first, run a pentest, launch a **private** bug bounty with 20–50 vetted researchers to tune triage, and only later open a **public** program.
- **Impact-based payout tables:** Mature programs publish clear bounty tables (e.g., Critical RCE/Account Takeover = `$10,000+`, Medium Stored XSS = `$1,000`) to set transparent expectations.

---

## 10. Common Misconceptions

- **"A Bug Bounty program replaces Penetration Testing."** — False. Bug bounties offer zero coverage guarantees (nobody may test a specific boring microservice), whereas pentests systematically evaluate a defined scope for compliance and assurance.
- **"Launch a public Bug Bounty on day one to get free security."** — False. Launching before fixing basic hygiene floods your team with hundreds of duplicates and simple misconfigurations, burning out engineers and draining budget.
- **"Finding a bug on any website and emailing them is automatically protected."** — False. Without an explicit VDP/Safe Harbor policy (or prior authorization), unsolicited testing—especially intrusive testing—can still trigger legal liability.
- **"Bounties are paid for theoretical missing headers."** — False. Programs reward *demonstrated security impact*, not raw scanner checklists.

---

## 11. Quick Revision

- **VDP vs. Bug Bounty:** VDP = safe legal reporting channel (no cash); Bug Bounty = VDP + monetary rewards for valid, unique findings.
- **Safe Harbor:** Protects good-faith researchers who stay within scope and follow rules.
- **Coordinated Vulnerability Disclosure (CVD):** Report privately $\rightarrow$ triage $\rightarrow$ fix $\rightarrow$ disclose after remediation.
- **`security.txt` (RFC 9116):** Standard `/.well-known/security.txt` file for publishing security contact and policy links.
- **Does NOT replace pentesting:** Bounties are opportunistic and continuous; pentests are systematic and compliance-ready.
- **1-Minute Spoken Interview Answer:** *"A bug bounty program is a structured crowdsourced security model where organizations invite external researchers to privately report vulnerabilities in exchange for monetary rewards, governed by explicit scope rules and legal Safe Harbor protections. It builds on a Vulnerability Disclosure Policy (VDP), which provides a safe reporting channel—often advertised via `/.well-known/security.txt`—without cash rewards. Reports go through triage for reproducibility, scope compliance, and deduplication, and bounties are paid based on demonstrated impact while engineering fixes the root cause prior to any coordinated public disclosure. Importantly, bug bounties complement rather than replace penetration testing, because bounties offer continuous, diverse perspectives but no systematic coverage guarantee."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Vulnerability Disclosure Policy (VDP) and a Bug Bounty program?</summary>

- **Concise Answer (2–5 sentences):** A VDP is a public policy that tells researchers how to privately report vulnerabilities and provides legal Safe Harbor, without offering financial rewards. A Bug Bounty program adds monetary payouts (and often structured severity tiers) on top of a VDP to actively incentivize researchers to hunt for bugs.
- **Go Deeper:** Every organization with a public web presence should have a VDP first; only organizations with mature triage and remediation workflows should launch a paid bug bounty.
- **Likely Follow-Up:** *What is RFC 9116 (`security.txt`)?* A standard file placed at `/.well-known/security.txt` so researchers can instantly find an organization's VDP, contact email, and PGP key.
- **Common Trap:** Thinking you must pay cash bounties just to have a vulnerability reporting email.
</details>

<details>
<summary>2. [Basic] Why is "Safe Harbor" essential for a bug bounty or VDP?</summary>

- **Concise Answer (2–5 sentences):** Safe Harbor is a legal commitment from the organization stating it will not pursue civil or criminal legal action against researchers who conduct good-faith testing within the program's published rules. Without Safe Harbor, ethical researchers risk prosecution under computer crime laws simply for trying to report a flaw.
- **Go Deeper:** Safe Harbor only covers authorized, good-faith actions within scope—it does not protect extortion, intentional data destruction, or out-of-scope attacks.
- **Likely Follow-Up:** *What happens if a researcher violates scope during testing?* Safe Harbor protections may no longer apply, and the report is typically rejected as out-of-scope.
- **Common Trap:** Assuming Safe Harbor gives researchers unlimited permission to test anything on the company's network.
</details>

<details>
<summary>3. [Basic] What is Coordinated Vulnerability Disclosure (CVD)?</summary>

- **Concise Answer (2–5 sentences):** CVD is the process where a finder privately reports a vulnerability to the affected organization, giving the vendor a reasonable window (commonly 90 days) to develop, test, and deploy a fix before public details are released. This protects users from active exploitation while still ensuring eventual transparency.
- **Go Deeper:** If a vulnerability is already being actively exploited in the wild, vendors and researchers often accelerate disclosure timelines (e.g., 7 days) so defenders can apply mitigations.
- **Likely Follow-Up:** *Why not keep vulnerabilities secret forever after patching?* Public advisories and CVEs help other organizations check if they are affected by the same library or pattern.
- **Common Trap:** Confusing CVD with "full disclosure" (publishing exploit details immediately with zero vendor notice).
</details>

<details>
<summary>4. [Intermediate] Why shouldn't an early-stage company replace its annual penetration test with a public Bug Bounty program?</summary>

- **Concise Answer (2–5 sentences):** A bug bounty provides no coverage guarantee—researchers only test what interests them or looks lucrative, leaving critical internal or complex workflows untested. Additionally, compliance frameworks (PCI-DSS, SOC 2) require structured, time-boxed penetration tests with formal attestation reports, which bug bounties do not provide.
- **Go Deeper:** Launching a public bounty too early also overwhelms small engineering teams with duplicate and low-severity noise.
- **Likely Follow-Up:** *When is the right time to start a bug bounty?* After automated scanning, basic hardening, a VDP, and at least one structured pentest are already in place—starting with a **private** invite-only bounty.
- **Common Trap:** Treating bug bounties as a cheap substitute for basic AppSec and pentesting.
</details>

<details>
<summary>5. [Intermediate] How do triage teams handle duplicate reports and low-quality "scanner spam"?</summary>

- **Concise Answer (2–5 sentences):** Triagers validate whether a report is reproducible, in-scope, and demonstrates real security impact before routing it to engineering. Obvious scanner output or theoretical best-practice complaints without impact are closed as Informative/N/A, while valid bugs already reported by someone else are linked and closed as Duplicates (first valid reporter receives the bounty).
- **Go Deeper:** Clear scope rules explicitly banning automated scanners and requiring a concise proof-of-concept help reduce spam volume.
- **Likely Follow-Up:** *Why do some programs pay a small bonus or handle duplicates carefully?* Fair, transparent triage maintains researcher goodwill; unfair duplicate closures drive top researchers away from the program.
- **Common Trap:** Paying bounties on unverified reports before reproducing them.
</details>

<details>
<summary>6. [Intermediate] Why are bug bounty payouts tied to *impact* rather than just vulnerability type?</summary>

- **Concise Answer (2–5 sentences):** The same technical bug class can have vastly different business impact depending on context. For example, an XSS on a static marketing blog has far lower impact than an XSS on an authenticated admin billing portal, so payouts scale with demonstrated risk to Confidentiality, Integrity, and Availability.
- **Go Deeper:** This mirrors CVSS Environmental metrics—context determines actual business risk.
- **Likely Follow-Up:** *How should a researcher prove impact safely?* Using benign proof (e.g., displaying a non-sensitive identifier or testing between two researcher-owned accounts) rather than accessing real customer data.
- **Common Trap:** Expecting a fixed "Critical" payout for every instance of a bug type regardless of context.
</details>

<details>
<summary>7. [Advanced] What operational risks must an organization prepare for before launching a public Bug Bounty?</summary>

- **Concise Answer (2–5 sentences):** Organizations must prepare for sudden triage volume spikes, potential automated traffic surges from researchers, clear legal Safe Harbor language, dedicated engineering SLAs to fix reported bugs promptly, and budget reserves for unexpected high-severity payouts. Without fast remediation, researchers may find and chain the same unpatched flaw repeatedly.
- **Go Deeper:** Many organizations use managed triage services (via HackerOne/Bugcrowd) and start in private mode with capped researcher counts to calibrate internal response capacity.
- **Likely Follow-Up:** *What happens if a critical bug is reported and engineering takes 6 months to fix it?* It damages researcher trust, risks external discovery by malicious actors, and can trigger public disclosure deadlines.
- **Common Trap:** Focusing only on the bounty budget while ignoring the engineering and triage bandwidth required to process reports.
</details>

<details>
<summary>8. [Advanced] How do Bug Bounty programs interact with Vulnerability Management and Threat Intelligence?</summary>

- **Concise Answer (2–5 sentences):** Valid bug bounty reports feed directly into the Vulnerability Management backlog with high priority because they represent proven, externally discoverable weaknesses. Over time, recurring bug patterns (e.g., multiple IDORs in one microservice) act as root-cause intelligence for AppSec teams to fix systemic framework flaws and add automated SAST/DAST checks.
- **Go Deeper:** Treating every bug bounty report as a symptom of a missing guardrail (rather than a one-off ticket) turns external findings into permanent engineering improvements.
- **Likely Follow-Up:** *How can SOC teams distinguish bug bounty traffic from real attackers?* By requiring researchers to include a specific HTTP header (e.g., `X-Bug-Bounty-Researcher: <handle>`) or register test accounts in the program rules.
- **Common Trap:** Fixing the single reported endpoint without auditing sibling endpoints for the same flaw pattern.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A company with zero prior AppSec testing wants to improve its security posture. Order these four steps from first to last:
- (A) Launch a public Bug Bounty program
- (B) Publish a VDP (`security.txt`) and run automated SAST/SCA/VM scanning
- (C) Launch a private, invite-only Bug Bounty program
- (D) Conduct a Gray-Box Penetration Test and remediate findings

<details>
<summary>Solution</summary>

1. **(B)** Publish a VDP (`security.txt`) and fix baseline hygiene via automated scanning.
2. **(D)** Conduct a structured Gray-Box Penetration Test and fix findings.
3. **(C)** Launch a private Bug Bounty to calibrate triage and engineering SLAs.
4. **(A)** Open a public Bug Bounty once triage and remediation are mature.

</details>

**Problem 2:** Two researchers submit the exact same valid IDOR vulnerability on `/api/v1/invoices/{id}`: Researcher A submits a clear, reproducible report on Monday at `09:00 UTC`; Researcher B submits it on Tuesday at `14:00 UTC`. How should triage classify each report?

<details>
<summary>Solution</summary>

- **Researcher A:** **Triaged / Valid (Unique)** — eligible for the bounty payout.
- **Researcher B:** **Duplicate** (linked to Researcher A's report) — thanked for responsible reporting, typically ineligible for a duplicate bounty.

</details>

---

## 14. Further Reading
- [IETF RFC 9116: A File Format to Aid in Security Vulnerability Disclosure (`security.txt`)](https://datatracker.ietf.org/doc/html/rfc9116)
- [CISA Coordinated Vulnerability Disclosure (CVD) Process](https://www.cisa.gov/coordinated-vulnerability-disclosure-process)
- [ISO/IEC 29147: Vulnerability Disclosure Overview](https://www.iso.org/standard/72311.html)

---
**Navigation:** [Previous: Penetration Testing Methodology](./04-penetration-testing-methodology.md) | [Module Index](./README.md) | [Next: Business Continuity and Disaster Recovery](./06-business-continuity-and-disaster-recovery.md)
