# Threats, Vulnerabilities, and Risk

> **Summary:** Risk is the likelihood and impact of a threat exploiting a vulnerability to harm an asset, and security engineering exists to reduce risk to an acceptable level.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [CIA Triad](./00-cia-triad.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20 min |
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
Security risk management rests on five linked concepts:
- **Asset:** Anything of value to an organisation (data, servers, brand reputation, availability of a service).
- **Vulnerability:** A weakness in design, implementation, configuration, or process that can be exploited.
- **Threat:** Any circumstance or event (human or natural) with the potential to adversely impact an asset by exploiting a vulnerability.
- **Exploit:** A technique, action, or piece of code that takes advantage of a vulnerability.
- **Risk:** The potential for loss or harm when a threat exploits a vulnerability, expressed conceptually as:
  $$\text{Risk} = \text{Likelihood} \times \text{Impact}$$

## 2. Why It Exists
Perfect security is impossible and infinitely expensive. Organisations have finite budgets and engineering hours, so they cannot fix every bug or block every theoretical threat immediately. Risk analysis lets teams:
- Separate high-likelihood, high-impact issues (e.g., an internet-facing unauthenticated admin panel) from low-likelihood, low-impact ones (e.g., a local privilege bug on an air-gapped kiosk).
- Decide rationally whether to **mitigate**, **transfer**, **avoid**, or **accept** a risk.

## 3. Intuition & Analogy
Imagine a house by a river:
- **Asset:** The house and its furniture.
- **Vulnerability:** Ground-floor windows without flood barriers and a basement below the waterline.
- **Threat:** Heavy seasonal monsoon flooding.
- **Exposure:** The degree to which the house sits in the floodplain.
- **Risk:** The expected annual financial loss from flood damage.
- **Risk Treatments:** Install floodgates (**Mitigate**), buy flood insurance (**Transfer**), build on higher ground (**Avoid**), or keep cheap replaceable patio furniture in the basement (**Accept**).

## 4. How It Works
Risk emerges only where a **threat** meets an **exposed vulnerability** on a valuable **asset**. Removing any one of those elements reduces risk.

```mermaid
flowchart LR
    TA["Threat Actor / Event"] -->|"Uses"| EX["Exploit / Action"]
    EX -->|"Targets"| V["Vulnerability (Weakness)"]
    V -->|"Exposes"| A["Asset (Data / System)"]
    A -->|"Produces"| R["Risk = Likelihood x Impact"]
    C["Security Controls"] -.->|"Reduce Likelihood or Impact"| R
```

Once risk is assessed, organisations apply one of four **Risk Treatment** options:
1. **Mitigate (Reduce):** Apply technical or administrative controls (patching, MFA, WAF, segmentation).
2. **Transfer (Share):** Shift financial impact via cyber insurance or contractual SLAs (note: legal/reputational responsibility often cannot be fully transferred).
3. **Avoid:** Stop the risky activity (e.g., decommission a legacy service or stop storing raw credit card numbers).
4. **Accept:** Formally acknowledge the residual risk when the cost of mitigation exceeds the potential loss.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Asset** | Data, hardware, software, personnel, or reputation that has value and requires protection. |
| **Vulnerability** | A flaw or weakness in a system's design, implementation, or operation that could be exploited. |
| **Threat** | A potential cause of an unwanted incident that may harm a system or organisation. |
| **Threat Agent / Actor** | The entity (person, group, or automated process) that manifests a threat. |
| **Exposure** | An instance of being open to loss or attack due to a reachable vulnerability. |
| **Likelihood** | Probability that a threat will successfully exploit a vulnerability within a given timeframe. |
| **Impact** | Magnitude of harm (financial, operational, legal, reputational) if a threat succeeds. |
| **Residual Risk** | Risk that remains *after* security controls have been implemented. |
| **Inherent Risk** | Baseline risk *before* any controls are applied. |
| **ALE / SLE / ARO** | Annualised Loss Expectancy = Single Loss Expectancy $\times$ Annualised Rate of Occurrence. |

## 6. Worked Example / Numerical
**Quantitative Risk Analysis (ALE Calculation):**
An e-commerce company operates a payment API valued at **$500,000** (Asset Value, $AV$) in terms of outage + breach cost per major incident.
- Suppose a successful credential-stuffing breach compromises **40%** of the asset's value (**Exposure Factor**, $EF = 0.40$).
- Without MFA, historical industry data estimates this occurs once every 2 years (**Annualised Rate of Occurrence**, $ARO = 0.5\text{/year}$).

1. **Single Loss Expectancy ($SLE$):**
   $$SLE = AV \times EF = \$500,000 \times 0.40 = \$200,000$$
2. **Annualised Loss Expectancy ($ALE$) before control:**
   $$ALE_{\text{before}} = SLE \times ARO = \$200,000 \times 0.5 = \$100,000\text{/year}$$
3. **Evaluate Control (Enforce MFA + Rate Limiting):**
   - Control reduces $ARO$ from $0.5$ to $0.05$ (once every 20 years).
   - Annual cost of MFA service + engineering upkeep = **$15,000/year**.
   - **New $ALE$:**
     $$ALE_{\text{after}} = \$200,000 \times 0.05 = \$10,000\text{/year}$$
   - **Net Annual Benefit (Return on Security Investment):**
     $$\text{Savings} = (ALE_{\text{before}} - ALE_{\text{after}}) - \text{Control Cost} = (\$100,000 - \$10,000) - \$15,000 = \$75,000\text{/year}$$
   - **Decision:** Implement the control—it saves $75,000/year in expected risk.

## 7. Advantages, Disadvantages & Trade-Offs
- **Qualitative Risk Analysis** (High/Medium/Low matrices): Fast, intuitive, requires no hard actuarial data, but subjective and prone to bias.
- **Quantitative Risk Analysis** (SLE/ARO/ALE): Objective, speaks the language of finance/leadership, enables ROI comparisons, but estimating exact $ARO$ and $EF$ for rare cyber events is difficult.
- **Zero-Risk Fallacy:** Trying to drive residual risk to zero wastes budget and cripples usability.

## 8. Comparison Table
| Concept | What It Is | Example | Can You Eliminate It? |
| :--- | :--- | :--- | :--- |
| **Threat** | External/internal potential harm | Ransomware gang, hurricane, insider | Usually no (exists outside your control) |
| **Vulnerability** | Weakness in your system | Unpatched library, missing auth check | Often yes (patch, redesign, configure) |
| **Exposure** | Reachability of the weakness | Admin port open to `0.0.0.0/0` | Yes (firewall, VPN, network segmentation) |
| **Risk** | Likelihood $\times$ Impact of exploitation | Expected $100k/year breach loss | Never to zero; reduce to *acceptable* residual risk |

## 9. Real-World Usage
- **Vulnerability Management (CVSS + EPSS + KEV):** Teams don't patch solely by CVSS severity (impact/exploitability score); they combine CVSS with **EPSS** (Exploit Prediction Scoring System — likelihood) and **CISA KEV** (Known Exploited Vulnerabilities — active threat) to prioritise real risk.
- **NIST SP 800-30:** Standard guide for conducting risk assessments in enterprise IT.
- **Cyber Insurance Underwriting:** Insurers require MFA, EDR, and tested backups before issuing policies because those controls measurably lower $ARO$ and $EF$.

## 10. Common Misconceptions
- **"Threat and vulnerability mean the same thing."** False. A threat is *what could attack you* (e.g., an adversary or flood); a vulnerability is *the flaw in your system* (e.g., an unpatched server or unlocked door).
- **"A critical CVSS 9.8 vulnerability always means critical risk."** False. If the vulnerable service is unreachable behind a firewall or the vulnerable feature is disabled, **exposure** and **likelihood** are near zero, so actual risk may be Low.
- **"Risk acceptance means ignoring security."** False. Formal risk acceptance requires documented sign-off by an accountable business owner, time-bound review, and compensating controls where possible.

## 11. Quick Revision
- **Core Equation:** $\text{Risk} = \text{Likelihood} \times \text{Impact}$ (requires a Threat + Vulnerability + Asset).
- **Threat vs. Vulnerability:** Threat = external/internal danger; Vulnerability = internal weakness.
- **Quantitative Formulas:** $SLE = AV \times EF$; $ALE = SLE \times ARO$.
- **Four Risk Treatments:** Mitigate, Transfer, Avoid, Accept.
- **Inherent vs. Residual Risk:** Before controls vs. after controls.
- **Modern Prioritisation:** Severity (CVSS) alone is not risk; combine with reachability/exposure and active exploitation (EPSS/KEV).
- **1-Minute Spoken Interview Answer:** "In security, a vulnerability is a weakness in a system, a threat is an actor or event capable of exploiting it, and risk is the likelihood multiplied by the impact of that threat exploiting the vulnerability against a valuable asset. For example, an unpatched library is a vulnerability, an automated scanner is a threat, and if that service is internet-facing and holds customer PII, the risk is high. Organisations manage risk by mitigating it with controls, transferring it via insurance, avoiding it by removing the asset, or formally accepting the residual risk when mitigation costs outweigh the expected loss."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the difference between a threat, a vulnerability, and a risk with an example.</summary>

- **Concise Answer (2–5 sentences):** A vulnerability is a weakness in a system (e.g., an unvalidated SQL query). A threat is an agent or event that can take advantage of that weakness (e.g., an attacker scanning web forms). Risk is the likelihood and business impact of that threat exploiting the vulnerability (e.g., probability and cost of a customer database breach).
- **Go Deeper:** Notice that if the vulnerable code sits on an internal tool with no sensitive data, the threat and impact are low, so risk is low despite the same vulnerability.
- **Likely Follow-Up:** What is an *exploit*? *Answer:* The specific input, technique, or code used to trigger the vulnerability.
- **Common Trap:** Using "threat" and "vulnerability" interchangeably.
</details>

<details>
<summary>2. [Basic] What are the four standard risk treatment strategies?</summary>

- **Concise Answer (2–5 sentences):** The four strategies are **Mitigate** (implement controls to reduce likelihood or impact), **Transfer** (shift financial loss to a third party, such as cyber insurance), **Avoid** (eliminate the risk by discontinuing the risky process or technology), and **Accept** (acknowledge the risk formally when mitigation is not cost-effective).
- **Go Deeper:** Transferring risk never transfers regulatory accountability or reputational damage—if customer data leaks, the company still faces legal scrutiny even if insurance pays the ransom or forensic fees.
- **Likely Follow-Up:** When is *risk acceptance* appropriate? *Answer:* When the annualised cost of a control exceeds the annualised loss expectancy, and leadership formally signs off.
- **Common Trap:** Thinking cyber insurance eliminates the need for technical controls (insurers actually mandate baseline controls like MFA and backups).
</details>

<details>
<summary>3. [Basic] Define Inherent Risk vs. Residual Risk.</summary>

- **Concise Answer (2–5 sentences):** Inherent risk is the level of risk before any security controls are applied. Residual risk is the risk that remains after controls are implemented and verified. Security teams aim to bring residual risk below the organisation's risk appetite.
- **Go Deeper:** Controls themselves can sometimes introduce *secondary risk* (for instance, a central password vault becomes a high-value target if not properly hardened).
- **Likely Follow-Up:** Can residual risk ever be zero? *Answer:* Practically no; there is always some non-zero probability of an unknown flaw, misconfiguration, or insider action.
- **Common Trap:** Confusing residual risk with *accepted* risk (residual risk is measured after controls; you then decide whether to accept it or add more controls).
</details>

<details>
<summary>4. [Intermediate] How do you calculate ALE, and why is it useful in security budgeting?</summary>

- **Concise Answer (2–5 sentences):** Annualised Loss Expectancy ($ALE$) equals Single Loss Expectancy ($SLE = \text{Asset Value} \times \text{Exposure Factor}$) multiplied by the Annualised Rate of Occurrence ($ARO$). Comparing $ALE_{\text{before}} - ALE_{\text{after}}$ against the annual cost of a proposed control shows whether the control has a positive return on investment.
- **Go Deeper:** If a control costs $50k/year to prevent a $20k/year expected loss, leadership can justify accepting or transferring the risk instead of over-spending.
- **Likely Follow-Up:** What is the main weakness of ALE? *Answer:* Estimating $ARO$ accurately for novel cyber attacks is hard because historical data may be sparse or non-stationary.
- **Common Trap:** Forgetting to subtract the ongoing operational cost of the control when calculating net savings.
</details>

<details>
<summary>5. [Intermediate] A scanner reports a CVSS 9.8 vulnerability in a library inside an internal-only batch job. Should you drop everything to patch it today?</summary>

- **Concise Answer (2–5 sentences):** Not necessarily—CVSS measures technical severity, not contextual risk. You must evaluate **exposure** (is it reachable by untrusted input?), **compensating controls** (network isolation, least privilege), and **threat intelligence** (is it actively exploited, e.g., on CISA KEV?). If it is isolated and processes only trusted internal data, it can be scheduled in the normal patch cycle rather than an emergency outage.
- **Go Deeper:** Risk-based vulnerability management (RBVM) combines CVSS + EPSS + asset criticality + network exposure to avoid alert fatigue and focus engineers on real attack paths.
- **Likely Follow-Up:** What is EPSS? *Answer:* Exploit Prediction Scoring System, which estimates the probability a CVE will be exploited in the wild in the next 30 days.
- **Common Trap:** Treating CVSS base score as synonymous with business risk.
</details>

<details>
<summary>6. [Intermediate] What is the difference between a Threat, a Threat Actor, and a Threat Vector?</summary>

- **Concise Answer (2–5 sentences):** A **threat** is the potential harmful event (e.g., data exfiltration). A **threat actor** is the entity behind it (e.g., a cybercrime group or disgruntled insider). A **threat vector** (or attack vector) is the path or mechanism used to deliver the attack (e.g., a phishing email or an exposed API endpoint).
- **Go Deeper:** Defenders map threat vectors to **attack surface**—minimising the attack surface (closing unused ports, removing unused endpoints) directly shrinks the available threat vectors.
- **Likely Follow-Up:** Give two examples of non-human threats. *Answer:* Power grid failure, natural disasters (flood/fire), or hardware wear-out.
- **Common Trap:** Assuming all threats are malicious hackers; accidental misconfigurations and natural disasters are also threats.
</details>

<details>
<summary>7. [Advanced] Why might qualitative risk matrices (e.g., 5x5 heatmaps) mislead engineering leadership?</summary>

- **Concise Answer (2–5 sentences):** Qualitative 5x5 matrices compress wide ranges of probability and dollar impact into subjective buckets ("Medium", "High"), which can cause **range compression** (two "High" risks differing by 100x in dollar loss) and inconsistent scoring across teams. They also fail to support cost-benefit math when comparing two expensive security investments.
- **Go Deeper:** Frameworks like FAIR (Factor Analysis of Information Risk) improve on heatmaps by using Monte Carlo simulations over probability distributions (e.g., 10th–90th percentile ranges) rather than single vague labels.
- **Likely Follow-Up:** When is a qualitative matrix still the right tool? *Answer:* During early threat modelling or rapid triage when you lack financial data and need fast relative ranking.
- **Common Trap:** Adding or multiplying ordinal numbers (e.g., "Likelihood 3 $\times$ Impact 4 = 12") as if they were true interval quantities.
</details>

<details>
<summary>8. [Advanced] Explain "Risk Appetite" vs. "Risk Tolerance" and how they guide DevSecOps gates.</summary>

- **Concise Answer (2–5 sentences):** **Risk appetite** is the broad amount and type of risk an organisation is willing to pursue or retain to achieve its goals (strategic). **Risk tolerance** is the specific, measurable variance around that appetite that is acceptable before action is required (operational). In DevSecOps, risk tolerance translates into concrete CI/CD gates—for example, blocking builds on any Critical CVE in production containers while allowing Low CVEs with a 90-day SLA.
- **Go Deeper:** NIST CSF 2.0 elevated **Govern (GV)** specifically to ensure risk appetite and tolerance are defined at the board/executive level and flowed down into technical policies.
- **Likely Follow-Up:** Who owns the decision to override a CI/CD security gate? *Answer:* An accountable business/risk owner via a documented, time-bound exception—not an individual developer bypassing checks silently.
- **Common Trap:** Using appetite and tolerance interchangeably without distinguishing strategic policy from measurable thresholds.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A database server is worth **$250,000**. A hardware failure without redundancy has an Exposure Factor of **0.60** and occurs once every **4 years** ($ARO = 0.25$). What is the $SLE$ and $ALE$?

<details>
<summary>Solution</summary>

- $SLE = AV \times EF = \$250,000 \times 0.60 = \$150,000$.
- $ALE = SLE \times ARO = \$150,000 \times 0.25 = \$37,500\text{/year}$.
</details>

**Problem 2:** A company can buy a standby replica solution for **$20,000/year** that reduces $ARO$ for the outage above from $0.25$ to $0.02$. Should they buy it based purely on ALE?

<details>
<summary>Solution</summary>

- $ALE_{\text{after}} = \$150,000 \times 0.02 = \$3,000\text{/year}$.
- Risk reduction = $\$37,500 - \$3,000 = \$34,500\text{/year}$.
- Net benefit = $\$34,500 - \$20,000 = +\$14,500\text{/year}$.
- **Yes**, the standby replica is cost-effective.
</details>

## 14. Further Reading
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST CSF 2.0 (Govern & Risk Management)](https://www.nist.gov/cyberframework)
- [FIRST EPSS (Exploit Prediction Scoring System)](https://www.first.org/epss/)

---
**Navigation:** [Previous: CIA Triad](./00-cia-triad.md) | [Module Index](./README.md) | [Next: Attack Taxonomy](./02-attack-taxonomy.md)
