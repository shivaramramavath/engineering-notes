# Cyber Kill Chain and MITRE ATT&CK

> **Summary:** The Cyber Kill Chain models an intrusion as a linear 7-stage sequence, while MITRE ATT&CK provides a non-linear matrix of adversary Tactics and Techniques used to build detections and defences.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Attack Taxonomy](./02-attack-taxonomy.md), [Threat Actors](./04-threat-actors.md) |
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
Two complementary frameworks help defenders understand and disrupt adversary operations:
1. **Cyber Kill Chain (Lockheed Martin, 2011):** Models a targeted intrusion as **7 sequential phases**—Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command & Control (C2), and Actions on Objectives. Breaking *any* link in the chain stops the attack before objectives are achieved.
2. **MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge):** A globally maintained knowledge base of real-world adversary behaviour organised into **Tactics** (the *why* / attacker goal, e.g., Initial Access, Credential Access, Lateral Movement) and **Techniques** (the *how*, e.g., Phishing, Valid Accounts), mapped directly to **Mitigations** and **Detections**.

## 2. Why It Exists
If defenders only think about "perimeter entry," they miss everything that happens *after* a user clicks a phishing link or a credential leaks. Both models give SOC analysts, detection engineers, and architects a shared language to:
- Identify coverage gaps across the entire attack lifecycle (not just prevention at the perimeter).
- Map telemetry (logs, EDR, network) to concrete adversary behaviours.

## 3. Intuition & Analogy
- **Cyber Kill Chain** is like a **domino line** for a bank heist: casing the bank, forging a key, entering the lobby, picking the safe, planting a radio, and carrying out the cash. Knocking over *any* early domino stops the heist.
- **MITRE ATT&CK** is like a **sports playbook** of every known move an opponent can use in any order—once inside the building, they might pivot left, escalate via a stairwell, or disguise themselves as staff. Defenders study the playbook to place cameras and guards at every high-probability move.

## 4. How It Works

### The 7-Stage Cyber Kill Chain (with Defensive Controls)
```mermaid
flowchart LR
    S1["1. Reconnaissance"] --> S2["2. Weaponisation"]
    S2 --> S3["3. Delivery"]
    S3 --> S4["4. Exploitation"]
    S4 --> S5["5. Installation"]
    S5 --> S6["6. Command & Control"]
    S6 --> S7["7. Actions on Objectives"]
```

### How MITRE ATT&CK Complements It
While the Kill Chain is linear and strongest on *external perimeter delivery*, MITRE ATT&CK's **14 Enterprise Tactics** cover post-compromise movement in detail:
- **Pre-Access & Entry:** Reconnaissance, Resource Development, Initial Access.
- **Execution & Foothold:** Execution, Persistence, Privilege Escalation, Defence Evasion.
- **Expansion & Theft:** Credential Access, Discovery, Lateral Movement, Collection.
- **Goal Realisation:** Command and Control, Exfiltration, Impact.

Defenders use **ATT&CK Navigator** to colour-code their current detection coverage (e.g., green = alerted in SIEM, yellow = logged only, red = blind spot).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cyber Kill Chain** | Lockheed Martin's 7-phase linear model of a cyber intrusion from reconnaissance to actions on objectives. |
| **MITRE ATT&CK** | A structured matrix of adversary Tactics, Techniques, and Procedures observed in real-world incidents. |
| **Tactic (ATT&CK)** | The adversary's tactical goal or *why* (e.g., Persistence, Lateral Movement, Exfiltration). |
| **Technique (ATT&CK)** | *How* an adversary achieves a tactic (e.g., Valid Accounts, Phishing). |
| **Mitigation (ATT&CK)** | Defensive configuration or architecture that prevents a technique from succeeding (e.g., MFA, Least Privilege). |
| **Course of Action Matrix** | Mapping each Kill Chain phase to Detect, Deny, Disrupt, Degrade, Deceive, and Destroy controls. |

## 6. Worked Example / Numerical
**Mapping a Defensive Architecture to Both Frameworks:**
Suppose a company defends against a **credential-phishing-to-ransomware** scenario:
1. **Delivery / Initial Access:** Email gateway + DMARC/DKIM/SPF blocks spoofed mail; phishing-resistant MFA (FIDO2) prevents stolen-password replay.
2. **Execution / Installation:** Application allowlisting and EDR block unauthorised scripts/binaries.
3. **Lateral Movement / Privilege Escalation:** Micro-segmentation and least-privilege IAM prevent a compromised workstation from reaching production servers.
4. **Command & Control / Exfiltration:** Egress DNS/proxy filtering and DLP block anomalous outbound transfers.
5. **Impact (Actions on Objectives):** Offline, immutable backups ensure availability can be restored without paying extortion.

Notice **Defence in Depth**: even if an adversary bypasses Phase 1 (Delivery), four independent downstream controls still disrupt the chain.

## 7. Advantages, Disadvantages & Trade-Offs
- **Cyber Kill Chain:** Easy for executives and newcomers to grasp; great for perimeter/email defence planning. *Weakness:* Linear—struggles with insider threats, cloud/SaaS identity abuse, and non-malware post-exploitation.
- **MITRE ATT&CK:** Granular, non-linear, ideal for SOC detection engineering, purple teaming, and EDR tuning. *Weakness:* Large matrix—trying to build 100% coverage for every technique causes alert fatigue and wasted effort.

## 8. Comparison Table
| Dimension | Cyber Kill Chain | MITRE ATT&CK |
| :--- | :--- | :--- |
| **Structure** | 7 sequential phases | Non-linear matrix (14 Enterprise Tactics + Techniques) |
| **Best At** | Perimeter & malware delivery lifecycle | Post-compromise behaviour, detection engineering, threat hunting |
| **Primary Audience** | Leadership, network/email defenders | SOC analysts, detection engineers, threat hunters, purple teams |
| **Insider Threat Fit** | Poor (assumes external delivery/weaponisation) | Strong (models Credential Access, Discovery, Collection directly) |
| **Actionability** | High-level defensive posture | Specific telemetry sources, SIEM rules, and mitigations |

## 9. Real-World Usage
- **Detection Engineering:** Engineers tag SIEM/EDR rules with ATT&CK Tactics/Techniques so SOC dashboards show which adversary behaviours are covered.
- **Purple Teaming:** Red and Blue teams run controlled simulations of specific ATT&CK tactics (e.g., Discovery or Credential Access) to verify that alerts actually fire.
- **NIST SP 800-61 Rev. 3 / Incident Response:** Analysts reconstruct incident timelines along ATT&CK tactics to ensure they didn't miss persistence mechanisms before declaring containment.

## 10. Common Misconceptions
- **"An attacker must always go through all 7 Kill Chain phases in strict order."** False. An insider skips Reconnaissance–Delivery completely; a supply-chain compromise or stolen cloud key skips traditional endpoint exploitation.
- **"100% MITRE ATT&CK coverage is the goal."** False. No organisation needs—or can afford—alerts on every technique; you prioritise techniques relevant to your **tech stack** and **threat model**.
- **"MITRE ATT&CK is only for Windows endpoints."** False. ATT&CK includes matrices for **Cloud**, **Containers**, **Linux**, **macOS**, **Mobile**, and **ICS**.

## 11. Quick Revision
- **Cyber Kill Chain (7 Phases):** Recon $\rightarrow$ Weaponisation $\rightarrow$ Delivery $\rightarrow$ Exploitation $\rightarrow$ Installation $\rightarrow$ C2 $\rightarrow$ Actions on Objectives.
- **Key Kill Chain Insight:** Breaking *any* link stops the intrusion before the objective.
- **MITRE ATT&CK:** Non-linear matrix of **Tactics** (why) and **Techniques** (how), plus **Mitigations** and **Detections**.
- **Complementary Use:** Kill Chain gives the big-picture narrative; ATT&CK drives granular SOC detections and purple-team validation.
- **Prioritisation Rule:** Map ATT&CK coverage to your actual environment (Cloud/Linux/Windows) and likely threat actors, not 100% of the matrix.
- **1-Minute Spoken Interview Answer:** "The Cyber Kill Chain models an intrusion as seven sequential stages—from Reconnaissance and Delivery through Exploitation, Installation, C2, and Actions on Objectives—showing defenders that breaking any stage stops the attack. However, the Kill Chain is linear and weak on insider threats or post-compromise movement. MITRE ATT&CK solves that by providing a non-linear matrix of real-world Tactics—the attacker's goal, like Initial Access, Credential Access, or Lateral Movement—and Techniques—how they achieve it. In practice, teams use the Kill Chain for high-level defence-in-depth planning and MITRE ATT&CK to map SIEM/EDR telemetry, find detection blind spots, and run purple-team exercises."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] List the 7 stages of the Cyber Kill Chain and explain why breaking one stage stops the attack.</summary>

- **Concise Answer (2–5 sentences):** The 7 stages are Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command & Control (C2), and Actions on Objectives. Because each stage depends on the previous one in a targeted external intrusion, disrupting any single stage—such as blocking Delivery at the email gateway or blocking C2 egress—prevents the attacker from reaching Actions on Objectives.
- **Go Deeper:** Defenders typically have minimal visibility into Reconnaissance and Weaponisation (which happen outside their network), so controls concentrate heavily on Delivery through Actions on Objectives.
- **Likely Follow-Up:** Which stage is hardest for an organisation to detect? *Answer:* Weaponisation (happens offline on the attacker's own infrastructure) and passive Reconnaissance.
- **Common Trap:** Confusing "Weaponisation" (building the payload) with "Exploitation" (triggering a vulnerability on the target).
</details>

<details>
<summary>2. [Basic] What is the difference between a Tactic and a Technique in MITRE ATT&CK?</summary>

- **Concise Answer (2–5 sentences):** In MITRE ATT&CK, a **Tactic** describes *why* an adversary is performing an action (the tactical goal, such as Persistence or Exfiltration), while a **Technique** describes *how* they achieve that goal (the specific method, such as Valid Accounts or Scheduled Tasks).
- **Go Deeper:** ATT&CK also includes *Procedures*—the exact implementation or tool usage observed in a specific threat-actor campaign.
- **Likely Follow-Up:** Name three Enterprise ATT&CK tactics. *Answer:* Initial Access, Privilege Escalation, Lateral Movement (or Credential Access, Persistence, Exfiltration, Impact).
- **Common Trap:** Mixing up Tactics and Techniques or thinking ATT&CK is a linear step-by-step checklist.
</details>

<details>
<summary>3. [Basic] Why isn't the Cyber Kill Chain sufficient on its own for modern cloud and insider threats?</summary>

- **Concise Answer (2–5 sentences):** The traditional Cyber Kill Chain assumes an external attacker delivering malware to an endpoint. It does not model malicious insiders (who skip Delivery/Exploitation) or cloud identity abuse (where an attacker uses a leaked API key directly against a control plane without installing endpoint malware).
- **Go Deeper:** MITRE ATT&CK's Cloud and Enterprise matrices handle identity-centric attacks (`Valid Accounts`, `Cloud Accounts`) and post-compromise discovery natively.
- **Likely Follow-Up:** Which ATT&CK tactic covers stealing or abusing leaked credentials? *Answer:* Credential Access (obtaining them) and Initial Access / Persistence / Lateral Movement via Valid Accounts.
- **Common Trap:** Trying to force every cloud misconfiguration or insider incident into "Weaponisation and Installation."
</details>

<details>
<summary>4. [Intermediate] How do SOC teams use MITRE ATT&CK to measure and improve detection coverage?</summary>

- **Concise Answer (2–5 sentences):** Detection engineers tag existing SIEM/EDR rules with ATT&CK techniques, visualise coverage in tools like ATT&CK Navigator, and overlay the techniques most relevant to their tech stack and threat model. Gaps in high-priority tactics (e.g., Credential Access or Lateral Movement) then drive new log onboarding and detection rules.
- **Go Deeper:** Coverage is graded by quality (not just binary yes/no): e.g., "logged only" vs. "low-noise alert" vs. "prevented + alerted."
- **Likely Follow-Up:** Why shouldn't a SOC turn on every community detection rule for every ATT&CK technique? *Answer:* It causes massive false-positive alert fatigue and burns analyst time on irrelevant platforms.
- **Common Trap:** Treating ATT&CK coverage as a vanity percentage metric ("we cover 80% of ATT&CK") without testing rule efficacy.
</details>

<details>
<summary>5. [Intermediate] Explain the "Course of Action" matrix in the Cyber Kill Chain.</summary>

- **Concise Answer (2–5 sentences):** The Course of Action matrix maps defensive actions—**Detect, Deny, Disrupt, Degrade, Deceive, and Destroy**—across each of the 7 Kill Chain phases. For example, at Delivery you might *Deny* with an email filter and *Detect* with DMARC telemetry; at C2 you might *Disrupt* via DNS sinkholing.
- **Go Deeper:** Mapping controls this way reveals if a team is over-invested in *Detect* at late stages while missing cheap *Deny* controls at early stages.
- **Likely Follow-Up:** Which phase is best suited for "Deceive" controls? *Answer:* Discovery / Lateral Movement / Exploitation (e.g., honeypots or canary tokens).
- **Common Trap:** Thinking the Kill Chain is only about blocking/denying rather than layered detection and disruption.
</details>

<details>
<summary>6. [Intermediate] During an incident, you discover an attacker has already reached Actions on Objectives (data exfiltration). How does ATT&CK guide containment?</summary>

- **Concise Answer (2–5 sentences):** Seeing Exfiltration means earlier tactics—Initial Access, Persistence, Credential Access, and Lateral Movement—likely occurred first. Instead of only blocking the exfiltration IP, responders use ATT&CK to hunt backward for persistence mechanisms, compromised accounts, and lateral-movement paths so the attacker cannot immediately re-enter after containment.
- **Go Deeper:** If you wipe one host without revoking compromised credentials or removing scheduled persistence, the attacker returns within minutes.
- **Likely Follow-Up:** What NIST standard aligns incident response phases with modern frameworks? *Answer:* NIST SP 800-61 Rev. 3 (mapped to NIST CSF 2.0).
- **Common Trap:** Closing an incident after removing only the final malware file or blocking one egress IP.
</details>

<details>
<summary>7. [Advanced] Compare Purple Teaming with traditional Red Teaming using MITRE ATT&CK.</summary>

- **Concise Answer (2–5 sentences):** Traditional Red Teaming tests whether an attacker can reach an objective covertly with minimal collaboration until the final report. Purple Teaming is collaborative and iterative: Red executes specific ATT&CK techniques while Blue watches live telemetry, tunes SIEM/EDR rules on the spot, and verifies detection before moving to the next technique.
- **Go Deeper:** Purple teaming produces faster measurable uplift in detection engineering because feedback loops take minutes instead of weeks.
- **Likely Follow-Up:** When is a blind Red Team exercise still valuable? *Answer:* When leadership wants to test overall SOC readiness, escalation workflows, and human response under realistic unannounced pressure.
- **Common Trap:** Treating Purple Teaming as a replacement for vulnerability scanning or code review.
</details>

<details>
<summary>8. [Advanced] How does MITRE ATT&CK relate to NIST CSF 2.0 and Defence in Depth?</summary>

- **Concise Answer (2–5 sentences):** NIST CSF 2.0 defines *what* organisational outcomes you need (Govern, Identify, Protect, Detect, Respond, Recover), while MITRE ATT&CK details *how* adversaries operate so teams can concretely implement the **Protect** (Mitigations) and **Detect** (Data Sources & Analytics) functions. Together they link executive risk governance to technical telemetry.
- **Go Deeper:** This mapping helps security leaders justify log-retention or EDR budgets by showing exactly which ATT&CK tactics remain blind spots without that telemetry.
- **Likely Follow-Up:** Which NIST CSF 2.0 function is new in version 2.0? *Answer:* **Govern (GV)**.
- **Common Trap:** Treating NIST CSF and MITRE ATT&CK as competing frameworks rather than complementary layers (governance vs. adversary behaviour).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Place these defensive controls onto the correct Cyber Kill Chain phase:
1. Egress proxy blocking connections to newly registered domains.
2. DMARC `p=reject` and attachment sandboxing on inbound email.
3. Offline immutable backups tested for restoration.

<details>
<summary>Solution</summary>

1. **Command & Control (C2)** (and Exfiltration).
2. **Delivery**.
3. **Actions on Objectives** (mitigating ransomware impact).
</details>

**Problem 2:** An analyst sees an alert for suspicious `curl` / metadata-service queries from a web container, followed by IAM role enumeration. Which MITRE ATT&CK **Tactics** are represented?

<details>
<summary>Solution</summary>

- Querying cloud metadata for temporary credentials maps to **Credential Access**.
- Enumerating IAM roles and permissions maps to **Discovery**.
</details>

## 14. Further Reading
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/)
- [Lockheed Martin: Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
- [NIST SP 800-61 Rev. 3: Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

---
**Navigation:** [Previous: Threat Actors](./04-threat-actors.md) | [Module Index](./README.md) | [Next: Security Terminology](./06-security-terminology.md)
