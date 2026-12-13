# Security Terminology

> **Summary:** Precision in security vocabulary—such as distinguishing CVE vs. CWE vs. CVSS, Zero-Day vs. N-Day, and Red/Blue/Purple teams—prevents costly misunderstandings during design reviews and incident response.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Threats, Vulnerabilities, and Risk](./01-threats-vulnerabilities-and-risk.md), [Cyber Kill Chain and MITRE ATT&CK](./05-cyber-kill-chain-and-mitre-attack.md) |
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
Cyber security relies on standardised identifiers and operational terms so engineers, SOC teams, and vendors refer to the exact same concepts:
- **Vulnerability & Weakness Standards:** **CWE** (class of flaw), **CVE** (specific published vulnerability instance), **CVSS** (severity score `0.0–10.0`), **KEV** (CISA Known Exploited Vulnerabilities).
- **Timing & Disclosure:** **Zero-Day** (unknown/unpatched flaw), **N-Day** (patch exists, target hasn't applied it), **Coordinated Vulnerability Disclosure (CVD)**.
- **Detection & Telemetry:** **IOC** (Indicator of Compromise — forensic artifact), **IOA** (Indicator of Attack — real-time behaviour), **False Positive** vs. **False Negative**.
- **Team Roles:** **Red Team** (offensive simulation), **Blue Team** (defensive monitoring/response), **Purple Team** (collaborative improvement).
- **Testing:** **Vulnerability Assessment** (broad discovery/triage) vs. **Penetration Testing** (goal-oriented exploitation/validation).

## 2. Why It Exists
Ambiguous language causes real operational failures: calling a routine false positive a "breach," confusing a broad *CWE* class with a specific *CVE* patch target, or conflating a *vulnerability scan* with a *penetration test* gives leadership false confidence.

## 3. Intuition & Analogy
Think of medicine and public health:
- **CWE** is the *disease category* (e.g., "viral respiratory infection" = SQL Injection `CWE-89`).
- **CVE** is the *specific documented outbreak/strain* (e.g., a specific bug in Library X v2.1).
- **CVSS** is the *clinical severity scale* (0–10).
- **IOC** is a *medical test showing past/current infection* (a scar or antibody), while **IOA** is *watching an active fever spike in real time*.

## 4. How It Works
The vulnerability and detection lifecycle connects these terms in sequence:

```mermaid
flowchart LR
    CWE["CWE: Weakness Class (e.g. CWE-89 SQLi)"] --> CVE["CVE: Specific Instance (CVE-YYYY-NNNN)"]
    CVE --> CVSS["CVSS: Technical Severity (0.0 - 10.0)"]
    CVSS --> KEV["EPSS / CISA KEV: Likelihood & Active Threat"]
    KEV --> PATCH["Patch / Mitigate (N-Day Window)"]
    PATCH --> DET["SOC: Monitor IOAs & IOCs"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **CWE (Common Weakness Enumeration)** | A catalogue of software/hardware *weakness classes* (e.g., `CWE-79` XSS, `CWE-89` SQL Injection). |
| **CVE (Common Vulnerabilities and Exposures)** | A unique identifier for a specific, publicly disclosed vulnerability in a particular product/version. |
| **CVSS (Common Vulnerability Scoring System)** | An open standard (`0.0–10.0`) scoring technical severity across Base, Threat, and Environmental metrics. |
| **Zero-Day (0-Day)** | A vulnerability unknown to the vendor (or without an available patch), leaving zero days of preparation time. |
| **N-Day (1-Day)** | A publicly disclosed vulnerability for which a vendor patch already exists, but unpatched systems remain exposed. |
| **IOC (Indicator of Compromise)** | Forensic evidence that an intrusion *occurred* (e.g., malicious file hash, C2 IP, registry key). |
| **IOA (Indicator of Attack)** | Real-time behavioural signal that an attack is *in progress* (e.g., credential dumping attempt, anomalous lateral login). |
| **False Positive (FP) / False Negative (FN)** | FP: benign activity flagged as malicious. FN: real attack missed (no alert). |
| **Red / Blue / Purple Team** | Red = adversarial simulation; Blue = defence & detection; Purple = joint Red+Blue tuning. |
| **Blast Radius** | The maximum scope of systems, data, or identities affected if a single component is compromised. |

## 6. Worked Example / Numerical
**SOC Alert Accuracy (Precision vs. Recall / FP vs. FN):**
Suppose a SIEM rule evaluates **10,000 events** in a day:
- **50** are genuine attacks (**45** detected = True Positives `TP`, **5** missed = False Negatives `FN`).
- **9,950** are benign (**195** flagged = False Positives `FP`, **9,755** ignored = True Negatives `TN`).

1. **False Positive Rate (FPR):**
   $$FPR = \frac{FP}{FP + TN} = \frac{195}{9,950} \approx 1.96\%$$
2. **Precision (how often an alert is a real attack):**
   $$\text{Precision} = \frac{TP}{TP + FP} = \frac{45}{45 + 195} = \frac{45}{240} = 18.75\%$$
3. **Recall / Detection Rate:**
   $$\text{Recall} = \frac{TP}{TP + FN} = \frac{45}{50} = 90\%$$

**Takeaway:** Even a tiny $1.96\%$ FPR creates **195 false alarms** out of 240 total alerts—over 81% of analyst triage time is wasted! Tuning rules to cut FPs without raising FNs is a core Blue Team challenge.

## 7. Advantages, Disadvantages & Trade-Offs
- **Standardised IDs (CVE/CWE):** Enable automated SCA/vulnerability scanners to match dependencies against advisories reliably.
- **FP vs. FN Trade-Off:** Lowering alert thresholds catches more real attacks (fewer FNs) but floods analysts with FPs (alert fatigue); raising thresholds reduces FPs but risks missing subtle intrusions (FNs).

## 8. Comparison Table
| Pair | Left Term | Right Term | Key Difference |
| :--- | :--- | :--- | :--- |
| **CWE vs. CVE** | Weakness *category* (`CWE-89`) | Specific *instance* (`CVE-2024-...`) | CWE = pattern; CVE = specific product bug |
| **Zero-Day vs. N-Day** | No patch exists yet | Patch exists, unapplied | N-Day breaches are preventable by patching |
| **IOC vs. IOA** | Static artifact (IP, hash) | Real-time behaviour (TTP) | IOCs are reactive/fragile; IOAs catch novel variants |
| **Vuln Scan vs. Pentest** | Automated breadth-first list | Human-led goal-oriented exploitation | Scans find known flaws; pentests chain flaws & business logic |
| **Red vs. Blue Team** | Offence / adversary emulation | Defence / detection / response | Red tests controls; Blue builds & operates them |

## 9. Real-World Usage
- **SBOM & SCA Pipelines:** CI/CD tools generate SBOMs and query CVE databases (NVD, OSV) to flag vulnerable packages before deployment.
- **Bug Bounty & CVD:** Security researchers report flaws privately under Coordinated Vulnerability Disclosure (often a 90-day window) so vendors can ship a patch before public CVE details drop.
- **SOC Triage:** Analysts distinguish **Incidents** (confirmed or likely security compromise requiring response) from **Events** (routine telemetry) and **Alerts** (triggered rules).

## 10. Common Misconceptions
- **"A vulnerability scan is the same as a penetration test."** False. A vulnerability scan is an automated check for known CVEs and misconfigurations; a penetration test involves skilled human testers chaining flaws, testing business logic, and demonstrating real impact.
- **"Zero-days are the biggest threat to most organisations."** False. Most breaches exploit **N-day** vulnerabilities (where patches existed for months) or basic misconfigurations and stolen passwords.
- **"A False Negative is less bad than a False Positive."** False. A False Positive wastes analyst time; a False Negative means a real breach goes completely undetected.

## 11. Quick Revision
- **CWE vs. CVE vs. CVSS:** CWE = weakness class; CVE = specific disclosed bug; CVSS = `0–10` severity score.
- **Zero-Day vs. N-Day:** Zero-day has no vendor patch yet; N-day has a patch available.
- **IOC vs. IOA:** IOC = forensic artifact after/during compromise; IOA = active malicious behaviour.
- **FP vs. FN:** False Positive = false alarm (causes alert fatigue); False Negative = missed attack (causes undetected breach).
- **Red / Blue / Purple:** Red simulates attacks, Blue defends/detects, Purple collaborates to improve detection.
- **Vuln Scan vs. Pentest:** Automated breadth vs. human-led chaining and business-logic depth.
- **1-Minute Spoken Interview Answer:** "In security, precise terminology keeps teams aligned. CWE classifies the general type of weakness—like SQL Injection—while a CVE identifies a specific disclosed vulnerability in a software version, and CVSS scores its technical severity from 0 to 10. A Zero-Day is a flaw with no available patch yet, whereas an N-Day already has a patch that hasn't been applied. In operations, IOCs are static artifacts like file hashes or IPs, while IOAs track real-time attacker behaviour. Finally, Blue Teams defend and tune alerts to balance False Positives against False Negatives, Red Teams simulate adversaries, and Purple Teams bring both together to close detection gaps."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the difference between CVE, CWE, and CVSS.</summary>

- **Concise Answer (2–5 sentences):** **CWE** (Common Weakness Enumeration) names the underlying *type* of flaw (e.g., `CWE-79` Cross-Site Scripting). **CVE** (Common Vulnerabilities and Exposures) assigns a unique ID to a specific disclosed bug in a specific product. **CVSS** scores that vulnerability's technical severity on a `0.0–10.0` scale.
- **Go Deeper:** Developers use CWEs to fix root-cause patterns across a codebase, while ops teams track CVEs to patch specific third-party libraries.
- **Likely Follow-Up:** Does a high CVSS score automatically mean you must patch immediately? *Answer:* No—contextual risk also depends on exposure/reachability and active exploitation (EPSS/KEV).
- **Common Trap:** Referring to a general bug class like "buffer overflow" as a CVE instead of a CWE.
</details>

<details>
<summary>2. [Basic] What is the difference between a Zero-Day and an N-Day vulnerability?</summary>

- **Concise Answer (2–5 sentences):** A **Zero-Day** vulnerability is unknown to the vendor or has no patch available yet, meaning defenders have zero days to patch before potential exploitation. An **N-Day** vulnerability is already publicly disclosed with a patch available, but remains exploitable on systems that haven't updated.
- **Go Deeper:** N-Day exploitation often spikes right after a patch is released because attackers reverse-engineer the patch diff to target slow-patching organisations.
- **Likely Follow-Up:** How do you defend against Zero-Days if no patch exists? *Answer:* Defence in depth—least privilege, network segmentation, WAF virtual patching, and behavioural EDR.
- **Common Trap:** Calling any newly discovered breach in your company a "zero-day" when it actually used an unpatched 6-month-old CVE.
</details>

<details>
<summary>3. [Basic] Distinguish between a False Positive and a False Negative in security monitoring.</summary>

- **Concise Answer (2–5 sentences):** A **False Positive** occurs when benign activity triggers a security alert (e.g., a legitimate admin script flagged as malicious). A **False Negative** occurs when a real attack happens without triggering any alert.
- **Go Deeper:** Too many False Positives cause *alert fatigue*, making analysts more likely to accidentally dismiss a real True Positive buried in the queue.
- **Likely Follow-Up:** Which is more dangerous in a SIEM? *Answer:* Directly, a False Negative (missed breach), though chronically high False Positives indirectly cause missed breaches via alert fatigue.
- **Common Trap:** Mixing up which is "missed attack" vs. "false alarm."
</details>

<details>
<summary>4. [Intermediate] Compare IOC (Indicator of Compromise) and IOA (Indicator of Attack).</summary>

- **Concise Answer (2–5 sentences):** An **IOC** is a reactive forensic artifact showing that a compromise happened (like a malicious file hash or C2 IP address). An **IOA** focuses on the real-time *intent and behaviour* of an attack in progress (like a web server spawning a shell or unusual credential-dumping activity), regardless of the specific tool hash or IP used.
- **Go Deeper:** IOAs align closely with MITRE ATT&CK TTPs and remain effective even when attackers recompile malware or rotate cloud IPs.
- **Likely Follow-Up:** Are IOCs still useful? *Answer:* Yes—for rapid historical scoping ("did any other host talk to this known C2 IP?").
- **Common Trap:** Treating an IP blocklist as a complete modern detection strategy.
</details>

<details>
<summary>5. [Intermediate] How does a Vulnerability Assessment differ from a Penetration Test?</summary>

- **Concise Answer (2–5 sentences):** A **Vulnerability Assessment** uses automated scanners and checklists to broadly identify and inventory known flaws and misconfigurations across an environment. A **Penetration Test** is a human-led, goal-oriented exercise that chains vulnerabilities and tests business logic to prove what an attacker could actually achieve.
- **Go Deeper:** For example, a scanner won't catch an IDOR or a multi-step checkout price-manipulation flaw, whereas a skilled pentester will.
- **Likely Follow-Up:** Which should you run first? *Answer:* Vulnerability assessment / hygiene remediation first—paying pentesters to find obvious missing patches wastes their time.
- **Common Trap:** Calling an automated Nessus/Qualys scan report a "penetration test."
</details>

<details>
<summary>6. [Intermediate] Explain Coordinated Vulnerability Disclosure (CVD) and why it exists.</summary>

- **Concise Answer (2–5 sentences):** CVD is a collaborative process where a researcher reports a newly found vulnerability privately to the vendor and gives them a reasonable window (commonly 90 days) to develop and ship a patch before public disclosure. It balances protecting users from premature public exploits with holding vendors accountable to fix flaws.
- **Go Deeper:** Many organisations publish a `security.txt` file (RFC 9116) and run Bug Bounty programmes to provide clear, safe channels for CVD.
- **Likely Follow-Up:** What happens if a vendor ignores a report past the disclosure deadline? *Answer:* Under standard CVD policies (like Google Project Zero's 90-day rule), details may be published after the deadline to inform users.
- **Common Trap:** Assuming all vulnerability disclosure is malicious or illegal; authorised CVD/bug bounties are a standard defensive pillar.
</details>

<details>
<summary>7. [Advanced] What is the difference between a Security Event, a Security Alert, and a Security Incident?</summary>

- **Concise Answer (2–5 sentences):** An **Event** is any observable occurrence in a system (e.g., a user login or firewall packet log). An **Alert** is a notification generated when an event or correlation rule matches suspicious criteria. An **Incident** is a confirmed or reasonably suspected violation of security policy (e.g., unauthorised access or data exfiltration) that requires formal response.
- **Go Deeper:** Confusing events with incidents inflates metrics and triggers unnecessary executive escalations; SOC Tier 1 triage exists to separate benign alerts from genuine incidents.
- **Likely Follow-Up:** What is a *breach* compared to an *incident*? *Answer:* A breach is a confirmed incident where sensitive data or systems were actually compromised/disclosed (often carrying legal notification duties).
- **Common Trap:** Using "event," "alert," "incident," and "breach" interchangeably in post-mortems.
</details>

<details>
<summary>8. [Advanced] Why do high-CVSS vulnerabilities sometimes have low EPSS scores, and vice versa?</summary>

- **Concise Answer (2–5 sentences):** CVSS measures theoretical worst-case technical severity (e.g., "remote code execution if reachable"), whereas EPSS predicts the probability of real-world exploitation in the next 30 days. A CVSS 9.8 bug in an obscure, rarely deployed library may have a low EPSS, while a CVSS 7.5 bug in a widely exposed VPN appliance with public exploit code may have a very high EPSS.
- **Go Deeper:** Combining CVSS (impact) + EPSS (likelihood) + CISA KEV (confirmed active exploitation) + asset exposure implements true risk-based prioritisation.
- **Likely Follow-Up:** How often does EPSS update? *Answer:* Daily, using threat-intelligence and exploit-publication signals.
- **Common Trap:** Treating CVSS alone as a proxy for real-world exploitation likelihood.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each item as **CWE**, **CVE**, **IOC**, or **IOA**:
1. `CWE-79` (Improper Neutralization of Input During Web Page Generation)
2. A web server process unexpectedly spawning `/bin/sh` and querying internal metadata.
3. A SHA-256 hash of a known malicious dropper binary.
4. `CVE-2021-44228` (Log4j remote code execution flaw).

<details>
<summary>Solution</summary>

1. **CWE** (weakness class).
2. **IOA** (real-time suspicious behaviour).
3. **IOC** (static forensic artifact).
4. **CVE** (specific disclosed vulnerability).
</details>

**Problem 2:** A detection rule triggers **100 alerts** in a week: **12** are true attacks and **88** are benign false alarms. During the same week, **3** real attacks were missed completely. Compute Precision, Recall, and identify the FP/FN counts.

<details>
<summary>Solution</summary>

- $TP = 12$, $FP = 88$, $FN = 3$.
- $\text{Precision} = \frac{12}{12 + 88} = 12\%$.
- $\text{Recall} = \frac{12}{12 + 3} = \frac{12}{15} = 80\%$.
</details>

## 14. Further Reading
- [MITRE CVE](https://www.cve.org/) and [MITRE CWE](https://cwe.mitre.org/)
- [FIRST CVSS Specification](https://www.first.org/cvss/)
- [CISA Known Exploited Vulnerabilities (KEV) Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---
**Navigation:** [Previous: Cyber Kill Chain and MITRE ATT&CK](./05-cyber-kill-chain-and-mitre-attack.md) | [Module Index](./README.md) | Next: —
