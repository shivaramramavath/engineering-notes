# Firewalls, IDS, IPS, and SIEM

> **Summary:** Firewalls enforce network access policies, IDS/IPS inspect traffic for malicious patterns or anomalies (alerting vs. blocking inline), and SIEM aggregates and correlates logs across all controls for unified detection and incident response.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Module 00: Foundations](../00-foundations/README.md), [Scanning and Reconnaissance Concepts](./03-scanning-and-reconnaissance-concepts.md) |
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
- **Firewall:** A network security control (hardware, software, or cloud-native) that filters traffic between trust zones based on defined rules—ranging from stateless L3/L4 ACLs to stateful inspection and Layer 7 Next-Generation Firewalls (NGFWs).
- **IDS (Intrusion Detection System):** A **passive** monitoring system (often fed via a SPAN/TAP port) that inspects packets or host logs and generates alerts upon detecting malicious signatures or anomalies, without blocking traffic.
- **IPS (Intrusion Prevention System):** An **inline** inspection system placed directly in the traffic path that can actively drop malicious packets, reset connections, or block offending sources in real time.
- **SIEM (Security Information and Event Management):** A centralized platform that collects, normalizes, indexes, and correlates security logs from firewalls, IDS/IPS, endpoints (EDR), identity providers, and cloud APIs to surface actionable alerts and support investigations.

---

## 2. Why It Exists
No single control provides complete visibility or enforcement:
- A **firewall** enforces *policy* ("Port 443 is allowed to the web server"), but cannot tell whether a packet *inside* port 443 carries a SQL injection or exploit payload.
- An **IDS/IPS** inspects *content and behavior* inside allowed flows, catching known exploit signatures and protocol anomalies.
- A **SIEM** solves the "silo problem": an attacker's failed VPN login (IdP log), followed by an internal port scan (firewall log), followed by a suspicious PowerShell execution (EDR log) only looks like a coordinated intrusion when correlated on one timeline.

---

## 3. Intuition & Analogy
Think of securing an airport:
- **Firewall:** The boarding pass checkpoint—checks *who* you are, *where* you are going, and *whether* you are allowed into that terminal (`Allow` / `Deny`).
- **IDS:** Security cameras watched by guards—records everything and sounds an alarm if someone acts suspiciously, without physically stopping them at the camera.
- **IPS:** The X-ray scanner and TSA agent standing *inline* in the security lane—inspects inside your bag and immediately confiscates prohibited items before you board.
- **SIEM:** The airport Operations Control Center—correlates badge swipes, camera alerts, baggage scans, and flight manifests on one dashboard to spot coordinated threats.

---

## 4. How It Works
```mermaid
flowchart LR
    I["Internet Traffic"] --> FW["Firewall / NGFW (Inline Allow/Deny)"]
    FW -->|"Inline Path"| IPS["IPS (Inline Drop/Reset)"]
    FW -->|"Mirrored Copy (SPAN/TAP)"| IDS["IDS (Passive Alerting)"]
    IPS --> APP["Protected Subnets / Apps"]
    FW -->|"Logs"| SIEM["SIEM (Normalize + Correlate + Alert)"]
    IPS -->|"Logs"| SIEM
    IDS -->|"Logs"| SIEM
    EDR["Endpoint EDR / IdP Logs"] -->|"Logs"| SIEM
```

1. **Firewall Evolution:**
   - **Stateless Packet Filter:** Evaluates each packet independently (src/dst IP, port, protocol). Fast, but cannot track TCP session state.
   - **Stateful Firewall:** Maintains a connection state table (`NEW`, `ESTABLISHED`, `RELATED`), automatically permitting return traffic for allowed outbound sessions.
   - **NGFW (Next-Generation Firewall):** Adds application awareness (distinguishing Slack vs. SSH over port 443), user identity integration, and often integrated IPS/TLS inspection.
2. **IDS/IPS Detection Engines:**
   - **Signature-Based:** Matches traffic against known byte patterns/rules (e.g., Snort/Suricata rules). Very low false positives for known threats, blind to zero-days.
   - **Anomaly / Behavioral-Based:** Baselines normal traffic (rates, protocols, destinations) and alerts on deviations. Can catch novel attacks, but requires tuning to avoid false positives.
3. **SIEM Pipeline:** `Ingestion (Syslog/API/Agents) -> Parsing & Normalization -> Enrichment (Threat Intel / GeoIP / Asset Criticality) -> Correlation Rules -> SOC Triage / SOAR`.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Stateful Inspection** | Firewall tracking active connection state so return packets for established flows are permitted automatically. |
| **NGFW** | Next-Generation Firewall; combines stateful filtering with L7 app-ID, user-ID, and threat inspection. |
| **Default-Deny (Implicit Deny)** | Security posture blocking all traffic not explicitly permitted by an allow rule. |
| **False Positive (FP)** | Benign activity incorrectly flagged as malicious. |
| **False Negative (FN)** | Malicious activity that goes undetected (the most dangerous failure mode). |
| **Fail-Open vs. Fail-Closed** | Inline IPS behavior on hardware/software failure: passing traffic unfiltered (availability) vs. blocking all traffic (security). |
| **SIEM Correlation Rule** | Logic linking multiple events across sources and time windows into a single high-confidence alert. |

---

## 6. Worked Example / Numerical
**Scenario:** Evaluating IPS detection quality and alert fatigue in a SOC.
Suppose an IPS inspects `1,000,000` flows/day where `100` flows are truly malicious (`0.01%` base rate):
- Detection rate (True Positive Rate) = `95%` -> `95` True Positives (`TP`), `5` False Negatives (`FN`).
- False Positive Rate = `0.1%` -> `999,900 * 0.001 ≈ 1,000` False Positives (`FP`).
- **Precision** = `TP / (TP + FP) = 95 / (95 + 1,000) = 8.7%`.
- **Lesson (Base-Rate Fallacy):** Even a `99.9%` accurate sensor (`0.1%` FP rate) generates `10x` more false alarms than real attacks when attacks are rare! This is why **SIEM correlation** (combining IPS alerts with EDR/IdP context) is essential to raise precision before paging analysts.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Inline IPS vs. Passive IDS:**
  - *IPS Pros:* Stops exploits in real time before reaching vulnerable hosts.
  - *IPS Cons:* Adds latency, introduces a single point of failure (must decide **fail-open** vs. **fail-closed**), and a false positive can break production traffic.
  - *IDS Pros:* Zero impact on network latency or availability; safe to run aggressive experimental rules.
  - *IDS Cons:* Only alerts after the malicious packet has already reached the target.
- **SIEM:**
  - *Pros:* Cross-domain correlation, compliance audit trails, forensic timeline reconstruction.
  - *Cons:* High licensing/storage cost (often priced by GB/day ingested) and alert fatigue if noisy logs are ingested without tuning.

---

## 8. Comparison Table

| Control | Placement | Primary Function | Action on Threat | Blind Spot |
| :--- | :--- | :--- | :--- | :--- |
| **Stateless Firewall** | Inline (L3/L4) | Per-packet ACL filtering | Drop / Allow | No session state, no L7 payload inspection |
| **Stateful Firewall** | Inline (L3/L4) | Session-aware traffic policy | Drop / Allow | Valid ports carrying malicious L7 payloads |
| **NGFW** | Inline (L3–L7) | App-aware policy + user context | Drop / Allow / Inspect | Encrypted traffic without TLS inspection |
| **IDS** | Out-of-band (SPAN/TAP) | Deep packet/behavior monitoring | Alert & log only | Cannot block packets in real time |
| **IPS** | Inline (L3–L7) | Deep inspection + active blocking | Drop packet / Reset flow | Encrypted payloads; FP risks outage |
| **SIEM** | Centralized Log Plane | Cross-source log correlation | Alert / Trigger SOAR | Unlogged systems; unparsed/noisy logs |

---

## 9. Real-World Usage
- **Cloud Security Groups vs. Network ACLs:** AWS Security Groups act as **stateful** host firewalls, while VPC Network ACLs act as **stateless** subnet firewalls (requiring explicit inbound *and* outbound ephemeral port rules).
- **Open-Source IDS/IPS:** **Suricata** and **Snort** run in enterprises and cloud VPCs using community/commercial rule sets (e.g., Emerging Threats) to detect C2 beacons and exploit traffic.
- **Modern SIEM & SecOps:** Platforms like Splunk, Microsoft Sentinel, and Elastic Security ingest firewall, cloud audit (CloudTrail), IdP (Okta/Entra), and EDR telemetry, mapping detections to **MITRE ATT&CK** tactics.

---

## 10. Common Misconceptions
- **"A firewall inspects everything inside allowed HTTPS traffic by default."** Basic stateful firewalls only check IPs, ports, and TCP flags. Inspecting inside TLS requires an NGFW/proxy performing explicit TLS decryption.
- **"Once you deploy a SIEM, you automatically catch attackers."** A SIEM with default rules and missing log sources (e.g., no DNS or endpoint process logs) creates either blind spots or overwhelming alert noise; continuous detection engineering is required.
- **"IPS and WAF are the exact same thing."** A network IPS inspects general network protocols (TCP, SMB, DNS, RPC, HTTP) using packet/stream signatures, whereas a **WAF** specializes in HTTP/API semantics (JSON/XML parsing, OWASP Top 10 web rules, session/bot logic).

---

## 11. Quick Revision
- **Firewalls** enforce allow/deny policy (stateless -> stateful -> L7 NGFW), ideally with **default-deny** at the bottom.
- **IDS** is out-of-band (passive, alerts only); **IPS** is inline (active, drops/resets), requiring a **fail-open vs. fail-closed** design choice.
- **Signature detection** catches known threats with low noise; **anomaly detection** catches novel behavior with higher tuning effort.
- **SIEM** centralizes, normalizes, and correlates logs across network, endpoint, and identity to overcome single-sensor blind spots.
- **1-Minute Spoken Interview Answer:** "Firewalls, IDS/IPS, and SIEM form a layered network defence. A firewall enforces access policy at the perimeter or between segments—evolving from stateless L3/L4 ACLs, to stateful firewalls tracking TCP sessions, to Layer 7 NGFWs that understand applications and users. Because firewalls still allow traffic on open ports like 443, an IDS or IPS inspects deeper into packets using signatures or behavioral anomalies: an IDS sits out-of-band on a TAP or SPAN port and only alerts, while an IPS sits inline and can actively drop malicious flows—trading off latency and false-positive risk. Finally, a SIEM aggregates and correlates logs from firewalls, IDS/IPS, endpoints, and identity providers so SOC teams can detect multi-stage attacks that no single sensor would catch alone."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a stateless and a stateful firewall?</summary>

- **Concise Answer (2–5 sentences):** A stateless firewall evaluates every packet in isolation against IP/port/protocol rules, requiring explicit rules for both inbound requests and outbound return traffic. A stateful firewall tracks active connection state (`NEW`, `ESTABLISHED`) in a state table, automatically permitting return packets belonging to an allowed session.
- **Go Deeper:** Stateful firewalls also reject unsolicited packets with invalid TCP flags (e.g., a stray `ACK` or `FIN` with no matching session).
- **Likely Follow-Up:** *In AWS, which is stateful: Security Groups or Network ACLs?* Security Groups are stateful; Network ACLs are stateless.
- **Common Trap:** Forgetting to allow ephemeral return ports (`1024–65535`) when configuring a stateless ACL.
</details>

<details>
<summary>2. [Basic] How does an IDS differ from an IPS?</summary>

- **Concise Answer (2–5 sentences):** An IDS (Intrusion Detection System) monitors a mirrored copy of traffic out-of-band and raises alerts without affecting packet delivery. An IPS (Intrusion Prevention System) sits inline in the network path and actively drops malicious packets or resets connections in real time.
- **Go Deeper:** Because an IPS can disrupt legitimate traffic on a false positive, teams often run new IPS signatures in "detect-only" (IDS) mode before switching them to "block" mode.
- **Likely Follow-Up:** *What happens if an inline IPS device loses power or crashes?* It either **fails open** (hardware bypass passes traffic unfiltered) or **fails closed** (drops all traffic), depending on business risk tolerance.
- **Common Trap:** Saying an IDS blocks traffic; by definition, detection only alerts.
</details>

<details>
<summary>3. [Intermediate] Compare signature-based and anomaly-based intrusion detection.</summary>

- **Concise Answer (2–5 sentences):** Signature-based detection matches traffic against known patterns of attacks (like specific exploit byte sequences or Snort rules), yielding low false positives but missing zero-day or novel techniques. Anomaly-based detection builds a baseline of normal network behavior and flags deviations, enabling detection of unknown threats at the cost of higher false positives and tuning overhead.
- **Go Deeper:** Modern NGFWs and EDRs combine both: signatures for high-confidence known threats and ML/behavioral baselines for unknown anomalies.
- **Likely Follow-Up:** *Why do encrypted payloads challenge signature-based NIDS?* Without TLS inspection, the NIDS cannot see HTTP URIs or payload bytes, forcing it to rely on metadata (JA3/JA4 TLS fingerprints, SNI, flow timing).
- **Common Trap:** Claiming anomaly detection requires no maintenance—network changes (new SaaS apps, backups) constantly shift the baseline.
</details>

<details>
<summary>4. [Intermediate] Why is rule ordering critical in a firewall ACL?</summary>

- **Concise Answer (2–5 sentences):** Firewalls evaluate rules sequentially from top to bottom and stop at the **first match**. Placing a broad `ALLOW` rule above a specific `DENY` rule (or vice versa) causes the specific rule to be shadowed and never evaluated.
- **Go Deeper:** Standard practice orders rules from **most specific to most general**, ending with an explicit **default-deny (`deny any any`)** rule that logs dropped traffic.
- **Likely Follow-Up:** *What is rule shadowing?* When an earlier, broader rule matches all packets intended for a later, more specific rule.
- **Common Trap:** Assuming the firewall picks the "most specific" rule automatically (unlike longest-prefix routing in IP routing tables).
</details>

<details>
<summary>5. [Intermediate] What problem does a SIEM solve that firewalls and IPS alone cannot?</summary>

- **Concise Answer (2–5 sentences):** Firewalls and IPS only see network packets, lacking context about endpoint processes, user authentication, or cloud control-plane APIs. A SIEM ingests, normalizes, and correlates logs from all these disparate sources to detect multi-stage attacks and provide a unified investigation timeline.
- **Go Deeper:** For example, a single failed login is noise, and a single PowerShell script might be admin work—but a suspicious login from a new country followed 2 minutes later by encoded PowerShell on that user's laptop is a high-confidence incident.
- **Likely Follow-Up:** *What is the difference between SIEM and SOAR?* SIEM detects and correlates alerts; SOAR (Security Orchestration, Automation, and Response) automates repetitive triage and containment playbooks.
- **Common Trap:** Treating a SIEM as a passive compliance log archive without writing or tuning correlation rules.
</details>

<details>
<summary>6. [Intermediate] When would you choose Fail-Open vs. Fail-Closed for an inline IPS?</summary>

- **Concise Answer (2–5 sentences):** **Fail-open** is chosen when business availability outweighs immediate inspection risk (e.g., an enterprise internet edge or hospital network where an outage is catastrophic), while **fail-closed** is chosen in high-security/classified enclaves where uninspected traffic is unacceptable even temporarily.
- **Go Deeper:** High-availability (HA) active-passive pairs minimize the chance of hitting either failure mode in the first place.
- **Likely Follow-Up:** *What if a stateful firewall fails?* Firewalls typically fail closed (or fail over to an HA standby) because bypassing firewall policy exposes internal IPs directly.
- **Common Trap:** Giving a one-size-fits-all answer without referencing the CIA triad trade-off (Availability vs. Confidentiality/Integrity).
</details>

<details>
<summary>7. [Advanced] How does an encrypted internet (TLS 1.3 everywhere) change the role of network IDS/IPS?</summary>

- **Concise Answer (2–5 sentences):** With ubiquitous TLS 1.3, passive network IDS can no longer inspect HTTP payloads without TLS decryption proxies, shifting network detection toward **encrypted traffic analysis** (TLS metadata, certificate anomalies, JA4 fingerprints, flow sizes/beaconing intervals) and increasing reliance on **endpoint telemetry (EDR)** and **WAFs** where traffic is already decrypted.
- **Go Deeper:** TLS 1.3's Encrypted ClientHello (ECH) further hides SNI, reinforcing the shift toward endpoint and application-layer visibility.
- **Likely Follow-Up:** *Why can't passive SPAN-port IDS decrypt TLS 1.3 even if it has the server's private key?* Because TLS 1.3 mandates ephemeral Diffie-Hellman (ECDHE) for Perfect Forward Secrecy—the server's static private key alone cannot derive session keys.
- **Common Trap:** Suggesting you can just load the server's RSA private key into Snort/Suricata to decrypt TLS 1.3 traffic.
</details>

<details>
<summary>8. [Advanced] How do you reduce false positives and alert fatigue in a SIEM?</summary>

- **Concise Answer (2–5 sentences):** Reduce alert fatigue by filtering noisy low-value logs before alerting, tuning rules with asset criticality and user context, correlating multiple weak signals into one high-confidence incident, and periodically reviewing alert disposition metrics (true-positive vs. false-positive ratios).
- **Go Deeper:** Adopting detection-as-code (testing SIEM rules in CI/CD against known benign and attack datasets) prevents noisy rules from reaching SOC analysts.
- **Likely Follow-Up:** *Why shouldn't you blindly drop logs to save SIEM cost?* You may need raw logs (e.g., firewall accepts/DNS) for forensic investigation during an incident; tiered hot/cold storage balances cost and forensics.
- **Common Trap:** Turning off alerts completely to clear the queue instead of tuning the detection logic.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A junior admin writes the following firewall rules for a web server (`10.0.1.10`):
1. `ALLOW TCP any -> 10.0.1.10 port 80,443`
2. `ALLOW TCP any -> 10.0.1.10 port any`
3. `DENY TCP any -> 10.0.1.10 port 22`
What is the security bug, and how do you fix it?
- **Solution:** Rule 2 (`ALLOW port any`) appears *before* Rule 3 (`DENY port 22`). Because firewalls are first-match, SSH on port 22 (and every other port) is allowed, shadowing Rule 3. **Fix:** Remove the overly broad Rule 2, explicitly allow only `80,443` from `any`, restrict `22` to the admin VPN/bastion IP only (or deny), and end with `DENY any any`.

**Problem 2:** An organization deploys a passive IDS on a switch SPAN port and complains that it alerted on an exploit attempt, yet the server was still compromised. Explain why and what architectural change prevents this.
- **Solution:** A passive IDS only receives a *copy* of the traffic and cannot drop packets in flight—the exploit reached the server before/as the alert fired. **Fix:** Place an **inline IPS** (or NGFW/WAF) in the traffic path, pair it with **EDR** on the server, and patch the underlying vulnerability.

---

## 14. Further Reading
- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [NIST SP 800-94 — Guide to Intrusion Detection and Prevention Systems (IDPS)](https://csrc.nist.gov/pubs/sp/800/94/final)
- [Suricata Documentation — Open Source IDS/IPS](https://docs.suricata.io/)

---
**Navigation:** [Previous: Scanning and Reconnaissance Concepts](./03-scanning-and-reconnaissance-concepts.md) | [Module Index](./README.md) | [Next: Wireless Attacks Concepts and Defences](./05-wireless-attacks-concepts.md)
