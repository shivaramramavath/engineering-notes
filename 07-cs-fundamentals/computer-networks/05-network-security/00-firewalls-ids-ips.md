# Firewalls, IDS & IPS

> **Summary:** Firewalls enforce network access control by allowing or blocking traffic based on rules (stateless packet filters, stateful inspection, or L7 NGFW/WAF), while IDS detects and alerts on suspicious patterns and IPS actively blocks threats inline.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [Network Layer Module](../02-network-layer/README.md), [Transport Layer Module](../03-transport-layer/README.md) |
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
Network perimeter and host defenses inspect and filter traffic at different depths:
1. **Firewall:** A policy enforcement point that permits or denies network traffic based on IP addresses, ports, connection state, or application-layer protocols (Stateless ACL, Stateful Firewall, Next-Gen Firewall / NGFW, and Web Application Firewall / WAF).
2. **IDS (Intrusion Detection System):** A **passive, out-of-band** sensor receiving mirrored traffic (SPAN/TAP) that analyzes packets for malicious signatures or anomalies and raises alerts—without blocking traffic.
3. **IPS (Intrusion Prevention System):** An **active, inline** system sitting directly in the traffic path that inspects packets in real time and **drops/resets** malicious flows immediately.

---

## 2. Why It Exists
Operating systems listen on network ports for legitimate services (HTTPS, SSH, databases). Without filtering and inspection:
- Internal services (databases, admin panels) would be exposed to the entire internet.
- Attackers could exploit application vulnerabilities (e.g., SQL injection) even over allowed ports like TCP 443, where simple IP/port firewalls permit the connection.

---

## 3. Intuition & Analogy
- **Stateless Firewall:** A **bouncer with a static checklist** checking every person's ID every time they walk past the door, with no memory of whether they were already let in.
- **Stateful Firewall:** A **bouncer with a guestbook**—if an employee walked *out* to pick up a delivery, the bouncer remembers that outbound session and automatically lets the returning delivery back in.
- **IDS (Intrusion Detection):** A **security guard watching CCTV cameras**—if someone picks a lock inside, the guard sounds an alarm and logs it, but doesn't physically tackle them.
- **IPS (Intrusion Prevention) / WAF:** A **security guard standing in the hallway**—sees a threat in real time and immediately blocks the person from advancing.

---

## 4. How It Works

### Inline Firewall/IPS vs Out-of-Band IDS Placement
```mermaid
flowchart LR
    Internet["Untrusted Internet"] --> FW["Stateful Firewall / NGFW"]
    FW --> IPS["Inline IPS (Drops Malicious Packets)"]
    IPS --> Switch["Core Switch (Port Mirror / SPAN)"]
    Switch -- "Normal Traffic" --> App["Web / App Servers"]
    Switch -. "Mirrored Copy (Passive)" .-> IDS["IDS Sensor (Alerts Only)"]
```

### Firewall Evolution
1. **Stateless Packet Filter (e.g., AWS Network ACLs, router ACLs):** Evaluates each packet independently using 5-tuple rules `(src IP, dst IP, src port, dst port, protocol)`. Requires explicit rules for both inbound *and* outbound ephemeral return ports.
2. **Stateful Inspection Firewall (e.g., `iptables`/`nftables`, AWS Security Groups):** Tracks active TCP/UDP sessions in a **state table** (`SYN`, `ESTABLISHED`). Allowing outbound TCP 443 automatically permits the matching return traffic without opening all ephemeral ports (`1024–65535`) inbound.
3. **NGFW (Next-Generation Firewall):** Adds Deep Packet Inspection (DPI), application awareness (distinguishing Slack from generic HTTPS), TLS inspection, and integrated IPS.
4. **WAF (Web Application Firewall):** Operates at **Layer 7 (HTTP/HTTPS)** to detect and block web-specific threats like SQL injection, XSS, and bot floods (OWASP Top 10).

### IDS/IPS Detection Engines
- **Signature-Based:** Matches traffic against known attack byte patterns (fast, very low false positives, *misses* zero-day threats).
- **Anomaly / Behavioral-Based:** Learns a baseline of normal traffic and flags statistical deviations (can catch novel attacks, *higher* false-positive rate).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Default Deny (Implicit Deny)** | Security principle where all traffic is blocked unless explicitly permitted by a rule. |
| **Stateful Inspection** | Tracking connection state (`NEW`, `ESTABLISHED`, `RELATED`) so return traffic is automatically allowed. |
| **DMZ (Demilitarized Zone)** | Isolated perimeter network subnet hosting public-facing servers (web/mail) separated from the internal LAN. |
| **SPAN / Network TAP** | Switch port mirroring or hardware splitter sending a copy of traffic to a passive IDS. |
| **Fail-Open vs Fail-Closed** | Whether an inline IPS/firewall passes traffic (`fail-open`) or drops all traffic (`fail-closed`) if the device crashes. |
| **False Positive / False Negative** | Alerting on benign traffic (FP) vs missing an actual attack (FN). |

---

## 6. Worked Example / Numerical

**Scenario:** A corporate web server (`10.0.1.10`) needs to serve HTTPS (`443`) to the internet and initiate outbound connections to update packages (`443`). Compare the firewall rules needed on a **Stateless** vs **Stateful** firewall:
1. **Stateless Firewall (must write 4 rules):**
   - Inbound: Allow `TCP dst_port=443` from `0.0.0.0/0`
   - Outbound: Allow `TCP src_port=443, dst_port=1024-65535` to `0.0.0.0/0` (return traffic for clients!)
   - Outbound: Allow `TCP dst_port=443` to `0.0.0.0/0`
   - Inbound: Allow `TCP src_port=443, dst_port=1024-65535` from `0.0.0.0/0` (risky—any external server on port 443 can send packets to local ports `1024-65535`!)
2. **Stateful Firewall (only 2 rules needed):**
   - Inbound: Allow `TCP dst_port=443` from `0.0.0.0/0`
   - Outbound: Allow `TCP dst_port=443` to `0.0.0.0/0`
   - Return packets are permitted **only** if they match an active entry in the firewall's state table.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Stateful vs Stateless:** Stateful firewalls are far more secure (no need to open ephemeral ports `1024–65535` inbound), *but* consume memory for the connection state table and are susceptible to state-exhaustion floods (SYN floods) unless protected by SYN cookies/rate limits.
- **IPS Inline vs IDS Passive:** IPS stops attacks immediately, *but* a false positive can cause a production outage (blocking legitimate customers) and inline inspection adds latency. IDS adds zero latency and cannot break traffic, *but* only alerts *after* malicious packets have already reached the server.

---

## 8. Comparison Table

| Feature | Stateless Firewall | Stateful Firewall | IDS | IPS | WAF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Layer** | L3 / L4 | L3 / L4 | L3 – L7 | L3 – L7 | **L7 (HTTP/HTTPS)** |
| **Placement** | Inline | Inline | **Out-of-band (Mirror)** | **Inline** | Inline (Reverse Proxy) |
| **Tracks Session State?** | No | **Yes** | Yes | Yes | Yes |
| **Blocks Malicious Traffic?** | By IP/Port only | By IP/Port/State | **No (Alerts only)** | **Yes (Drops/Resets)** | **Yes (HTTP payloads)** |
| **Stops SQLi / XSS on Port 443?** | No | No | Alerts (if decrypted) | Only if TLS inspected | **Yes (built for it)** |

---

## 9. Real-World Usage
- **Cloud VPC Defense-in-Depth (AWS/GCP/Azure):** Cloud environments pair **Security Groups** (stateful per-instance firewalls) with **Network ACLs** (stateless subnet-level guardrails) and a **WAF** (Cloudflare / AWS WAF) at the CDN/ALB edge.
- **Host-Based Firewalls:** Linux `nftables`/`ufw` and Windows Defender Firewall enforce least-privilege port access even inside trusted LANs (micro-segmentation).
- **Encrypted Traffic Visibility:** Because >90% of traffic is TLS-encrypted, enterprise IPS/NGFWs can no longer inspect payloads without TLS termination at a reverse proxy/WAF or authorized corporate TLS inspection.

---

## 10. Common Misconceptions
- **"A firewall on port 443 protects my web app from SQL Injection and XSS."** False. A network firewall (L3/L4) only checks that traffic is on TCP port 443; it cannot see inside HTTP payloads. You need a **WAF** (and secure parameterized coding) to stop SQLi/XSS.
- **"IDS and IPS are the same thing."** False. An **IDS** is passive (detects and alerts via mirrored traffic), whereas an **IPS** sits inline and actively drops malicious packets.
- **"Stateful firewalls don't need a DMZ."** False. If a public-facing web server is compromised, a DMZ isolates it from directly reaching internal databases and corporate workstations.

---

## 11. Quick Revision
- **Stateless firewall:** Inspects each packet in isolation (5-tuple); requires explicit return-port rules.
- **Stateful firewall:** Tracks connection state; automatically permits return traffic for established sessions.
- **IDS:** Out-of-band passive sensor; alerts only, zero latency impact, cannot block.
- **IPS:** Inline active sensor; drops malicious packets in real time, risk of false-positive outages.
- **WAF:** L7 HTTP/HTTPS firewall protecting against web attacks (SQLi, XSS, L7 floods).
- **1-Minute Spoken Interview Answer:** "Firewalls, IDS, and IPS provide layered network defense. Stateless firewalls filter packets individually by IP and port, whereas stateful firewalls track active sessions in a state table so return traffic is automatically allowed without exposing ephemeral ports inbound. Because L3/L4 firewalls don't inspect HTTP payloads, organizations add a Layer 7 Web Application Firewall (WAF) to block web attacks like SQL injection and XSS. Finally, an Intrusion Detection System (IDS) sits out-of-band on mirrored traffic to passively alert on threats without adding latency, while an Intrusion Prevention System (IPS) sits inline to actively drop malicious packets in real time."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a stateless and a stateful firewall?</summary>

- **Concise Answer (2–5 sentences):** A **stateless firewall** inspects every packet in isolation against static IP/port rules, requiring separate rules for both outbound requests and inbound return traffic on ephemeral ports. A **stateful firewall** maintains a connection state table, so once an outbound connection (or permitted inbound connection) is established, matching return packets are automatically allowed.
- **Go Deeper:** In AWS, Network ACLs (NACLs) are stateless subnet filters, while Security Groups are stateful instance-level filters.
- **Likely Follow-Up:** Which one is vulnerable to state-table exhaustion? (Stateful firewalls, if an attacker floods millions of half-open TCP `SYN` packets.)
- **Common Trap:** Forgetting to add outbound return-port rules when configuring a stateless ACL.
</details>

<details>
<summary>2. [Basic] Compare IDS and IPS. When would you deploy an IDS instead of an IPS?</summary>

- **Concise Answer (2–5 sentences):** An **IDS** sits out-of-band on a mirrored switch port, passively analyzing traffic and generating alerts without affecting packet flow. An **IPS** sits directly inline and actively drops malicious packets. Teams deploy an IDS first (or in ultra-low-latency environments) when false positives blocking legitimate traffic would be unacceptable.
- **Go Deeper:** Many organizations run an IPS in "detection/audit mode" for weeks to tune out false positives before switching it to "prevention/blocking mode."
- **Likely Follow-Up:** What happens if an inline IPS crashes? (Depending on configuration, it either fails-closed [blocks all traffic -> outage] or fails-open [bypasses inspection -> security gap].)
- **Common Trap:** Thinking an IDS can stop an attack packet before it reaches the server.
</details>

<details>
<summary>3. [Basic] Why isn't an L3/L4 firewall enough to protect a public web application?</summary>

- **Concise Answer (2–5 sentences):** An L3/L4 firewall must leave TCP ports 80 and 443 open so customers can reach the website, and it does not inspect HTTP paths, headers, or JSON/SQL payloads. Attackers can send SQL injection, XSS, or path-traversal payloads right through an allowed port 443—requiring an L7 **WAF** and secure application code.
- **Go Deeper:** Similarly, an L3/L4 firewall cannot distinguish a legitimate user `GET /` from a credential-stuffing bot hitting `POST /login` 10,000 times.
- **Likely Follow-Up:** Does a WAF replace fixing SQL injection in application code? (No—a WAF is defense-in-depth and can sometimes be bypassed via encoding tricks; parameterized queries are the root fix.)
- **Common Trap:** Assuming "we blocked all ports except 443, so our web app is secure."
</details>

<details>
<summary>4. [Intermediate] Compare Signature-Based vs Anomaly-Based intrusion detection.</summary>

- **Concise Answer (2–5 sentences):** **Signature-based** detection matches traffic against known attack byte patterns (like antivirus definitions); it is fast and has low false positives, but cannot detect brand-new zero-day attacks. **Anomaly-based** detection builds a baseline of normal network behavior and flags deviations; it can catch novel attacks, but suffers from higher false-positive rates.
- **Go Deeper:** Modern NGFWs and EDR/NDR tools combine both: signatures for known CVEs and ML/behavioral baselines for lateral movement or data exfiltration.
- **Likely Follow-Up:** Why do attackers use polymorphic payloads or encryption against signature-based IDS? (To alter the byte pattern so static signatures no longer match.)
- **Common Trap:** Claiming anomaly-based detection has zero false positives.
</details>

<details>
<summary>5. [Intermediate] What is a DMZ (Demilitarized Zone), and how does it use firewalls?</summary>

- **Concise Answer (2–5 sentences):** A DMZ is a semi-trusted perimeter network segment placed between the untrusted internet and the trusted internal network, usually enforced by dual firewalls (or a 3-legged firewall). Public-facing servers (web proxies, mail relays) live in the DMZ with strict rules allowing only specific API/DB ports into the internal LAN—never direct unrestricted access.
- **Go Deeper:** If a public web server in the DMZ is compromised, the internal firewall prevents the attacker from scanning HR systems or internal domain controllers.
- **Likely Follow-Up:** Should a database server ever be placed inside the DMZ? (No—databases belong in the private internal tier, reachable only from the DMZ/app tier on the DB port.)
- **Common Trap:** Putting both the public web server and the database in the same flat subnet.
</details>

<details>
<summary>6. [Intermediate] Explain the difference between Fail-Open and Fail-Closed in firewall/IPS design.</summary>

- **Concise Answer (2–5 sentences):** **Fail-closed** means if the security appliance crashes or loses power, all traffic is blocked—maximizing security at the cost of availability. **Fail-open** means traffic bypasses the failed device uninspected—preserving availability at the cost of security.
- **Go Deeper:** Core network firewalls typically **fail-closed** (never expose internal networks on hardware failure), whereas an inline IPS in front of a high-availability trading or hospital network might use a hardware bypass **fail-open** mode while alerting the SOC.
- **Likely Follow-Up:** How do enterprises avoid choosing between the two? (By deploying Active-Active or Active-Passive redundant firewall pairs with sub-second failover.)
- **Common Trap:** Configuring a critical inline security control as fail-open without monitoring its bypass state.
</details>

<details>
<summary>7. [Advanced] How does widespread TLS 1.3 encryption impact traditional network IDS/IPS appliances?</summary>

- **Concise Answer (2–5 sentences):** Because TLS 1.3 encrypts HTTP payloads and even the server certificate, a passive network IDS/IPS on the wire cannot inspect URLs, headers, or malicious payloads inside the stream. Enterprises either terminate TLS at an L7 reverse proxy/WAF for inbound traffic, use an authorized corporate TLS-inspection proxy for outbound traffic, or rely on endpoint/host-based telemetry (EDR) and metadata analysis (JA3/JA4, DNS, flow sizes).
- **Go Deeper:** TLS 1.3 also removed static RSA key exchange, meaning a passive IDS *cannot* decrypt traffic even if given the server's private key (due to mandatory Forward Secrecy).
- **Likely Follow-Up:** What is metadata-based threat detection? (Detecting C2 beacons or exfiltration by analyzing packet timing, flow volume, SNI, and TLS fingerprints without decrypting payloads.)
- **Common Trap:** Assuming an out-of-band IDS can decrypt TLS 1.3 traffic if you upload the server's `.key` file to it.
</details>

<details>
<summary>8. [Advanced] Compare Host-Based Firewalls (e.g., `nftables`/Security Groups) vs Perimeter Network Firewalls.</summary>

- **Concise Answer (2–5 sentences):** A perimeter firewall protects the boundary between external networks and the internal LAN, but offers zero protection against **lateral movement** once an attacker is inside the LAN. Host-based firewalls (and cloud Security Groups) enforce least-privilege rules directly on every server/VM, ensuring Server A can only talk to Server B on the exact required port.
- **Go Deeper:** This east-west micro-segmentation is a cornerstone of Zero Trust networking.
- **Likely Follow-Up:** Why do cloud architectures rely heavily on Security Groups even when a VPC has a perimeter firewall? (Because cloud workloads are dynamic and multi-tenant; IP-based perimeter rules alone cannot track autoscaling pods/VMs.)
- **Common Trap:** Disabling host firewalls inside a corporate LAN ("we're behind the office firewall").
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** You are configuring a **stateless** Network ACL for a public web subnet (`10.0.1.0/24`) hosting an HTTPS server (`443`). Clients connect from random ephemeral ports (`1024–65535`). Write the minimal inbound and outbound rules needed for HTTPS clients to receive responses.
   - **Solution:**
     - **Inbound Rule 100:** `ALLOW TCP | Src: 0.0.0.0/0 | Dst Port: 443`
     - **Outbound Rule 100:** `ALLOW TCP | Dst: 0.0.0.0/0 | Src Port: 443 | Dst Port: 1024-65535`
     *(Note: With a stateful Security Group, only the Inbound rule is needed; return traffic is tracked automatically.)*

2. **Problem:** A security team deploys an inline IPS in front of a checkout API. During Black Friday, a legitimate promotional URL pattern triggers a false-positive SQLi signature, causing the IPS to drop 30% of checkout requests. What architectural choice caused the outage, and how should they mitigate it?
   - **Solution:** They ran an untested signature rule in **inline blocking (IPS) mode** without tuning. **Mitigation:** Switch the offending signature to **IDS/alert-only mode** immediately, tune the rule against production traffic baselines, and only re-enable blocking after verifying zero false positives.

---

## 14. Further Reading
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/publications/detail/sp/800-41/rev-1/final)
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)](https://csrc.nist.gov/publications/detail/sp/800-94/final)
- [OWASP Web Application Firewall Overview](https://owasp.org/www-community/Web_Application_Firewall)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: VPNs & IPsec Overview](./01-vpn-and-ipsec-overview.md)
