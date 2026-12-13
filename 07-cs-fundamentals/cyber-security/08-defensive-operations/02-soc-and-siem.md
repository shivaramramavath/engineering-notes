# SOC and SIEM

> **Summary:** A Security Operations Center (SOC) is the people-and-process team that monitors and defends an organization 24/7, while a Security Information and Event Management (SIEM) platform aggregates, normalizes, correlates, and alerts on telemetry across the enterprise.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS/IPS, and SIEM](../04-network-security/04-firewalls-ids-ips-and-siem.md), [Incident Response Lifecycle](./00-incident-response-lifecycle.md) |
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

- **SOC (Security Operations Center):** A centralized operational unit (in-house, hybrid, or outsourced **MSSP/MDR**) responsible for continuous security monitoring, alert triage, threat hunting, detection engineering, and incident response coordination.
- **SIEM (Security Information and Event Management):** The central data platform that ingests logs and security events from endpoints, networks, identity providers, and cloud services; normalizes them into a common schema; enriches them with context; and runs correlation rules and analytics to surface actionable alerts.

Modern SOCs typically pair a **SIEM** with **EDR/XDR** (endpoint/extended detection and response) and **SOAR** (Security Orchestration, Automation, and Response).

---

## 2. Why It Exists

Individual security tools operate in silos:
- A **firewall** sees blocked/allowed network flows, not which process or user initiated them.
- An **identity provider (IdP)** sees logins, not what files a user accessed afterward.
- An **endpoint agent (EDR)** sees process trees on a laptop, not cloud API calls made with stolen tokens.

Without a SIEM and SOC, multi-stage attacks hide in the seams between tools—and even when logs exist, human analysts cannot manually read millions of raw log lines per hour.

---

## 3. Intuition & Analogy

Think of an **air traffic control tower (SOC)** and its **integrated radar & flight-data system (SIEM)**:
- Every airport sensor, weather station, and aircraft transponder sends raw signals (logs/events).
- The radar system normalizes those signals onto one unified map, correlates anomalies (two planes converging on the same altitude), and raises prioritized alarms.
- **Tier 1** controllers monitor incoming alerts and filter routine blips; **Tier 2** specialists investigate confirmed anomalies; **Tier 3** engineers hunt for hidden radar blind spots and tune the detection algorithms.

---

## 4. How It Works

### SIEM Data Pipeline & SOC Escalation Flow

```mermaid
flowchart LR
    S["Sources (Endpoints, Firewalls, IdP, Cloud)"] --> C["1. Collect & Forward (Syslog, Agents, APIs)"]
    C --> N["2. Parse & Normalize (Common Schema)"]
    N --> E["3. Enrich (Threat Intel, Asset Criticality, GeoIP)"]
    E --> R["4. Correlate & Detect (Rules, Behavioral Analytics)"]
    R --> T1["SOC Tier 1: Triage & Filter False Positives"]
    T1 -->|"True Positive / Escalate"| T2["SOC Tier 2: Deep Investigation & Containment"]
    T2 -->|"Complex / Proactive"| T3["SOC Tier 3: Threat Hunting & Detection Engineering"]
    E --> ST["Hot / Warm / Cold Log Retention"]
```

### Traditional SOC Tiered Model

1. **Tier 1 (Alert Triage Analyst):** Monitors the alert queue, validates true vs. false positives using runbooks, gathers initial context, and closes benign alerts or escalates real threats.
2. **Tier 2 (Incident Responder):** Performs deep-dive investigation across SIEM/EDR/forensics, scopes affected hosts and accounts, executes containment, and coordinates eradication.
3. **Tier 3 (Threat Hunter & Detection Engineer):** Conducts hypothesis-driven threat hunting for undetected adversaries, reverse-engineers malware/TTPs, and writes/tunes SIEM correlation rules (reducing false positives).

*(Note: Many modern engineering-led SOCs replace rigid Tier 1/2/3 silos with **detection-as-code** and automated SOAR enrichment so analysts focus directly on high-context investigations.)*

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **EPS (Events Per Second)** | The rate of raw log events ingested by a SIEM; a primary metric for sizing and licensing. |
| **Normalization** | Mapping diverse vendor log formats into a unified schema (e.g., `src_ip`, `user`, `action`) so rules work across sources. |
| **Correlation Rule** | Detection logic combining multiple events over time (e.g., 10 failed logins from IP $X$ followed by 1 successful login from $X$ within 5 minutes). |
| **SOAR** | Security Orchestration, Automation, and Response; automates repetitive enrichment (e.g., VirusTotal lookup) and containment playbooks. |
| **Alert Fatigue** | Analyst burnout and missed real threats caused by excessive high-noise, low-fidelity alerts. |
| **False Positive (FP)** | An alert triggered by benign activity (wastes analyst time). |
| **False Negative (FN)** | A real malicious activity that fails to trigger an alert (causes blind spots/breaches). |
| **Threat Hunting** | Proactive, hypothesis-driven searching through telemetry for adversary TTPs that bypassed automated alerts. |

---

## 6. Worked Example / Numerical

**Scenario (SIEM Capacity & Alert Triage Sizing):**
An organization sends logs to its SIEM at an average rate of `2,500 EPS` (Events Per Second), with an average raw event size of `600 bytes`. They want `90 days` of hot/warm searchable retention.

Let's calculate daily and 90-day raw ingestion volume:

```text
Events per day       = 2,500 events/sec * 86,400 sec/day = 216,000,000 events/day
Raw bytes per day    = 216,000,000 * 600 bytes           = 129,600,000,000 bytes/day
                     = 129.6 GB/day (decimal)  [~120.7 GiB/day]

90-day raw storage   = 129.6 GB/day * 90 days            = 11,664 GB (~11.66 TB)
```

*(Note: SIEMs also add index overhead—often 1.2×–1.5×—or apply compression, so capacity planning must account for indexing and replication.)*

**Triage Reality Check:** Suppose correlation rules generate `400 alerts/day`, of which `92%` are false positives (`368` FPs, `32` true/actionable alerts). If each alert takes `6 minutes` to triage:
- Total triage effort = `400 * 6 min = 2,400 min = 40 analyst-hours/day` (requiring 5 full-time analysts per day just for Tier 1 triage).
- **Detection engineering payoff:** Tuning rules to cut FPs from `92%` to `50%` (leaving `32` TPs + `32` FPs = `64 alerts/day`) drops triage load to `64 * 6 min = 6.4 analyst-hours/day`—freeing capacity for threat hunting and faster response.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Capability / Choice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Centralized SIEM** | Single pane of glass; cross-domain correlation; compliance audit retention. | Expensive (EPS/GB ingestion licensing); requires continuous rule tuning and parser maintenance. |
| **SOAR Automation** | Sub-minute enrichment and containment; consistent playbook execution. | Misconfigured auto-blocking can lock out legitimate admins or break production services. |
| **In-House SOC vs. MSSP/MDR** | In-house teams know internal business context deeply; MSSP/MDR provides instant 24/7 coverage at lower fixed cost. | In-house 24/7 staffing is costly and hard to retain; MSSPs may lack deep application context. |
| **High-sensitivity rules** | Minimizes False Negatives (fewer missed attacks). | Increases False Positives and alert fatigue. |

---

## 8. Comparison Table

| Dimension | SIEM | EDR / XDR | SOAR |
| :--- | :--- | :--- | :--- |
| **Primary Focus** | Cross-enterprise log aggregation, correlation, compliance retention | Deep endpoint/workload telemetry, behavioral process blocking, remote isolation | Workflow orchestration, automated enrichment, playbook execution |
| **Data Type** | Logs from firewalls, IdP, cloud, apps, databases, endpoints | Kernel/process telemetry, memory, file/registry events (plus network/email in XDR) | Alerts/tickets ingested from SIEM, EDR, and threat feeds |
| **Response Action** | Generates alerts/dashboards (triggers SOAR or tickets) | Directly isolates hosts, kills processes, quarantines files | Executes multi-tool API actions (disable user, block IP, create Jira ticket) |
| **Compliance Retention** | Core strength (months to years) | Typically shorter (days to months) | Case/audit trail of incident actions |

---

## 9. Real-World Usage

- **Impossible travel & token theft detection:** SIEM correlates IdP login logs (Country A) with cloud API calls (Country B) minutes later, triggering a SOAR playbook that revokes the refresh token and notifies Tier 2.
- **MITRE ATT&CK coverage mapping:** Detection engineering teams map SIEM rules against ATT&CK tactics/techniques to spot visibility gaps (e.g., strong Initial Access detection, weak Credential Dumping detection).
- **Compliance & Forensics:** Financial and healthcare SOCs retain immutable SIEM logs for 1–7 years to satisfy PCI-DSS, HIPAA, or SOC 2 audit requirements and support post-breach investigations.

---

## 10. Common Misconceptions

- **"Buying a SIEM makes us secure."** — False. A SIEM with default out-of-the-box rules and no tuning or analysts becomes an expensive log archive that floods teams with noise.
- **"Log everything at maximum verbosity."** — False. Ingesting noisy debug/health-check logs blows up licensing budgets and slows queries without improving detection; log *high-signal* security telemetry (auth, process creation, DNS, firewall denies, cloud audit trails).
- **"SOAR replaces SOC analysts."** — False. SOAR automates known, repeatable enrichment and containment; human analysts are still essential for ambiguous investigations, threat hunting, and detection engineering.
- **"Zero alerts means zero compromises."** — False. Zero alerts often indicates broken log pipelines, expired API tokens, or blind spots—not safety.

---

## 11. Quick Revision

- **SOC** = people + processes (Tier 1 Triage, Tier 2 IR, Tier 3 Threat Hunting/Detection Engineering).
- **SIEM** = central log pipeline: Collect $\rightarrow$ Parse/Normalize $\rightarrow$ Enrich $\rightarrow$ Correlate/Alert $\rightarrow$ Retain.
- **SIEM vs. EDR vs. SOAR:** SIEM correlates broad logs; EDR/XDR gives deep telemetry and host containment; SOAR automates multi-tool playbooks.
- **Alert Fatigue:** High false positives drown real alerts; detection engineering (tuning + enrichment) is the primary cure.
- **Sizing metric:** **EPS** (Events Per Second) $\times$ average event size $\times$ retention days drives storage and cost.
- **1-Minute Spoken Interview Answer:** *"A SOC is the operational team—typically organized across alert triage, incident response, and threat hunting/detection engineering—that monitors and defends an environment continuously. A SIEM is its core data platform: it collects logs from endpoints, networks, identity providers, and cloud services, normalizes them into a common schema, enriches them with asset and threat context, and runs correlation rules to surface alerts. While EDR provides deep host visibility and containment and SOAR automates repetitive playbook steps, the SIEM ties everything together across domains—though it only delivers value when paired with disciplined log selection and continuous rule tuning to prevent alert fatigue."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between a SIEM and an EDR?</summary>

- **Concise Answer (2–5 sentences):** A SIEM aggregates and correlates logs from across the entire environment—firewalls, identity providers, cloud APIs, databases, and endpoints—for cross-domain detection and long-term retention. An EDR (Endpoint Detection and Response) agent runs directly on endpoints (laptops, servers) to capture deep process/memory telemetry and perform local containment like host isolation or process termination.
- **Go Deeper:** In practice, EDR sends high-level alerts and summary telemetry into the SIEM so analysts can correlate an endpoint event with VPN or identity-provider logs.
- **Likely Follow-Up:** *What does XDR add?* Extended Detection and Response (XDR) natively stitches endpoint, network, email, and cloud telemetry together in one vendor ecosystem, often overlapping with traditional SIEM+SOAR workflows.
- **Common Trap:** Saying a SIEM can directly kill a malicious process on a laptop without EDR/SOAR integration.
</details>

<details>
<summary>2. [Basic] Why is log normalization necessary in a SIEM?</summary>

- **Concise Answer (2–5 sentences):** Different vendors format logs differently—one firewall logs `src_ip`, another logs `sourceAddress`, and an identity provider logs `clientIp`. Normalization parses raw logs into a unified schema so a single correlation rule, dashboard, or threat-intel lookup works consistently across all data sources.
- **Go Deeper:** Common schemas include Elastic Common Schema (ECS), OCSF (Open Cybersecurity Schema Framework), and CEF (Common Event Format).
- **Likely Follow-Up:** *What happens if a log source updates its format and breaks the parser?* Events may fail to normalize, silently breaking correlation rules that depend on those parsed fields—making parser health monitoring essential.
- **Common Trap:** Confusing normalization (field mapping) with log compression or encryption.
</details>

<details>
<summary>3. [Basic] What is alert fatigue, and how do SOCs combat it?</summary>

- **Concise Answer (2–5 sentences):** Alert fatigue occurs when analysts are overwhelmed by high volumes of low-fidelity or false-positive alerts, causing slow triage and missed real attacks. SOCs combat it by tuning noisy rules, adding asset/identity context, automating Tier 1 enrichment via SOAR, and adopting risk-based alerting (scoring multiple weak signals into one high-confidence alert).
- **Go Deeper:** Measuring alert precision (True Positives / Total Alerts) per rule helps detection engineers retire or refactor rules with <10% actionable value.
- **Likely Follow-Up:** *Why not just turn off noisy rules?* Turning off a rule blindly creates a blind spot; instead, narrow the rule's conditions, add allowlists for known-good automation, or lower its severity into a risk-scoring signal.
- **Common Trap:** Suggesting "hire more Tier 1 analysts" as the primary fix instead of fixing detection quality.
</details>

<details>
<summary>4. [Intermediate] Explain the roles of Tier 1, Tier 2, and Tier 3 analysts in a SOC.</summary>

- **Concise Answer (2–5 sentences):** Tier 1 handles initial alert monitoring, triage, and false-positive filtering using documented runbooks. Tier 2 conducts deep-dive incident investigation, forensic scoping, and containment/eradication for escalated true positives. Tier 3 focuses on proactive threat hunting, advanced malware/TTP analysis, and detection engineering to close visibility gaps.
- **Go Deeper:** Some modern cloud-native teams flatten Tier 1/2 using SOAR automation so every analyst acts as a detection engineer and responder.
- **Likely Follow-Up:** *How does Tier 3 feedback help Tier 1?* When Tier 3 discovers a new attacker technique during threat hunting, they codify it into a high-fidelity SIEM rule with a clear runbook for Tier 1.
- **Common Trap:** Confusing Tier 3 (proactive hunting/engineering) with IT helpdesk escalation.
</details>

<details>
<summary>5. [Intermediate] What is the difference between False Positives and False Negatives in detection engineering, and which is more dangerous?</summary>

- **Concise Answer (2–5 sentences):** A False Positive (FP) is an alert fired on benign activity, costing analyst time and causing alert fatigue. A False Negative (FN) is a real attack that generates no alert at all, leaving an adversary undetected in the environment. False Negatives are more dangerous immediately because they represent blind spots, though excessive False Positives indirectly cause False Negatives when exhausted analysts miss real alerts.
- **Go Deeper:** Detection engineers balance precision (minimizing FPs) and recall (minimizing FNs) based on asset criticality and attack severity.
- **Likely Follow-Up:** *How do you test for False Negatives?* Through purple-team exercises, breach-and-attack simulation (BAS), and verifying log pipelines with atomic test behaviors.
- **Common Trap:** Treating FP reduction as harmless without checking whether the tightened rule now misses real variants (creating FNs).
</details>

<details>
<summary>6. [Intermediate] What makes a good SIEM correlation rule compared to a simple atomic alert?</summary>

- **Concise Answer (2–5 sentences):** An atomic alert triggers on a single isolated event (like one failed login), which is usually too noisy to act on. A correlation rule links multiple related events across time or data sources—such as multiple failed logins, followed by a successful login from a new ASN, followed by MFA device registration—dramatically increasing signal-to-noise ratio.
- **Go Deeper:** Combining identity, endpoint, and network signals in one correlation rule makes it much harder for an attacker to evade all three simultaneously.
- **Likely Follow-Up:** *What is Risk-Based Alerting (RBA)?* Instead of firing an alert per rule, each suspicious behavior adds risk points to a user or host entity, alerting only when the cumulative risk score crosses a threshold.
- **Common Trap:** Writing correlation rules with overly long time windows without entity grouping, which exhausts SIEM memory and fires unrelated coincidences.
</details>

<details>
<summary>7. [Intermediate] Why is clock synchronization (NTP) critical for a SIEM?</summary>

- **Concise Answer (2–5 sentences):** Correlation rules and forensic timelines depend on accurate event ordering across firewalls, endpoints, and cloud providers. If servers have drifted clocks or mismatched timezones, events appear out of order, causing time-windowed correlation rules to miss attacks and investigators to misread causality.
- **Go Deeper:** Best practice is enforcing NTP across all infrastructure and configuring the SIEM to store all timestamps in UTC while preserving the original raw timestamp field.
- **Likely Follow-Up:** *What if a legacy appliance cannot use UTC?* Normalize its timezone offset at the SIEM ingestion parser so indexed timestamps are uniform UTC.
- **Common Trap:** Assuming the SIEM's ingestion timestamp equals the event's occurrence timestamp (network delays or batched log forwarding can create minutes or hours of lag).
</details>

<details>
<summary>8. [Advanced] How do you decide which logs to ingest into a SIEM when facing strict budget/EPS limits?</summary>

- **Concise Answer (2–5 sentences):** Prioritize logs by detection value and compliance requirements rather than ingesting everything blindly. High-value sources include identity/authentication logs (IdP, AD, SSO), cloud control-plane audit logs, EDR process/alert telemetry, DNS queries, and perimeter firewall denies. Low-value high-volume logs (like verbose load-balancer health checks or routine firewall permits) can be filtered at the forwarder or routed to cheap object storage for cold compliance lookup.
- **Go Deeper:** Mapping log sources to MITRE ATT&CK techniques ensures every ingested gigabyte directly enables specific detections.
- **Likely Follow-Up:** *What is a security data lake / tiered ingestion?* Routing raw high-volume logs to low-cost cloud object storage (e.g., S3) for on-demand search while sending only high-signal security events into the expensive hot SIEM index.
- **Common Trap:** Dropping authentication or DNS logs to save money—those are among the highest-signal forensic and detection sources.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A SIEM ingests `1,200 EPS` with an average event size of `500 bytes`. Calculate:
1. Total events ingested per day.
2. Daily raw storage in GB (decimal, $1\text{ GB} = 10^9\text{ bytes}$).
3. Raw storage required for `30 days`.

<details>
<summary>Solution</summary>

1. **Events/day:** `1,200 * 86,400 = 103,680,000` events/day.
2. **Daily raw storage:** `103,680,000 * 500 bytes = 51,840,000,000 bytes = 51.84 GB/day`.
3. **30-day raw storage:** `51.84 GB/day * 30 = 1,555.2 GB` (`~1.56 TB`).

</details>

**Problem 2:** A SOC receives `250` alerts per day from a single rule, and `240` of them are false positives. What is the rule's **precision** (True Positives / Total Alerts), and what concrete steps could a detection engineer take to improve it?

<details>
<summary>Solution</summary>

- **Precision:** True Positives = `250 - 240 = 10`. Precision = `10 / 250 = 4%`.
- **Improvement steps:** Inspect the `240` FPs for common benign patterns (e.g., vulnerability scanners, CI/CD service accounts, scheduled backups), add scoped exclusions or entity context, or require a second corroborating signal (correlation) before alerting.

</details>

---

## 14. Further Reading
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Open Cybersecurity Schema Framework (OCSF)](https://schema.ocsf.io/)
- [SANS SOC Survey & Best Practices](https://www.sans.org/)

---
**Navigation:** [Previous: Digital Forensics Basics](./01-digital-forensics-basics.md) | [Module Index](./README.md) | [Next: Vulnerability Management](./03-vulnerability-management.md)
