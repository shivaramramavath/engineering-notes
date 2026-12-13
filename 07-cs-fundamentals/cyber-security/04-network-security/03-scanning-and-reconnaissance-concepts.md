# Scanning and Reconnaissance Concepts

> **Summary:** Reconnaissance gathers information about an organization's attack surface (passively via public data or actively via network/service probing), enabling defenders to inventory assets and shrink exposure before adversaries exploit them.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [Module 00: Foundations](../00-foundations/README.md), [DNS Attacks](./02-dns-attacks.md) |
| **Interview Importance** | Editorial judgement: Common |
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
- **Reconnaissance (Recon):** The initial phase of the Cyber Kill Chain and MITRE ATT&CK (`TA0043`) where an actor (or an authorized defender/pentester) discovers what assets, IP ranges, domains, technologies, and personnel an organization has.
  - **Passive Recon (OSINT):** Collecting publicly available information without sending packets directly to the target's infrastructure (e.g., Certificate Transparency logs, public DNS records, job postings, code repositories).
  - **Active Recon & Scanning:** Directly interacting with target systems to map reachable hosts, open TCP/UDP ports, running services, and software versions.

---

## 2. Why It Exists
You cannot defend—or attack—what you do not know exists. Large organizations accumulate shadow IT, forgotten staging servers, and misconfigured cloud buckets over time.
- **For Defenders:** Attack Surface Management (ASM) and authorized vulnerability scanning use the exact same concepts to find exposed admin panels, stale DNS records, and unpatched services *before* automated internet scanners find them.
- **For Adversaries:** Automated bots continuously scan the entire IPv4 space looking for newly disclosed vulnerabilities within minutes of CVE publication.

---

## 3. Intuition & Analogy
Imagine assessing the physical security of an office building:
- **Passive Recon:** Checking Google Street View, public building permits, and the company's website to learn how many floors it has, which vendor services the elevators, and when deliveries arrive—without ever stepping onto the property.
- **Active Scanning:** Walking past the building and checking which doors are unlocked, which windows have alarms, and what brand of lock is on the loading dock. The security guard (IDS/firewall) can see and log someone testing every door handle.

---

## 4. How It Works
```mermaid
flowchart LR
    P["Passive Recon (OSINT)"] -->|"CT Logs, WHOIS/RDAP, Public DNS, BGP"| M["Asset Inventory"]
    A["Active Scanning (Authorized)"] -->|"Host Discovery, Port State, Service Banner"| M
    M --> D{"Defensive Action"}
    D -->|"Close Unused Ports / Segment"| H["Attack Surface Reduction"]
    D -->|"Patch Outdated Services"| V["Vulnerability Remediation"]
    D -->|"Alert on Anomalous Scans"| S["IDS / SIEM Detection"]
```

**Conceptual Mechanics of Port States:**
When an authorized scanner probes a TCP port (e.g., via a full TCP connect or half-open SYN probe), the target's network stack responds according to RFC 9293:
- **Open:** Target replies `SYN-ACK` (a service is listening).
- **Closed:** Target replies `RST` (host is reachable, no service on that port).
- **Filtered:** No reply or ICMP unreachable (a stateful firewall or ACL dropped the packet).

**Defensive Countermeasures:**
1. **Minimize Exposure:** Close unnecessary ports, place admin interfaces (SSH, RDP, database ports) behind VPNs or Zero Trust proxies, and disable verbose server version banners where policy dictates.
2. **Continuous ASM:** Monitor Certificate Transparency (CT) logs and public cloud inventories for newly spun-up assets.
3. **Detection & Rate Limiting:** Configure IDS/IPS and WAFs to detect rapid multi-port sweeps (e.g., one source hitting 50+ closed/filtered ports in seconds) and throttle automated directory enumeration.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **OSINT** | Open-Source Intelligence; gathering intelligence from publicly accessible sources without touching target hosts. |
| **Certificate Transparency (CT)** | Public append-only logs of issued TLS certificates, useful for discovering subdomains (both for defenders and attackers). |
| **Attack Surface** | The sum of all exposed network endpoints, APIs, identities, and software components reachable by potential attackers. |
| **Banner Grabbing** | Reading initial protocol greetings (e.g., HTTP `Server` header, SSH version string) to identify service software. |
| **Filtered Port** | Port state where packets are silently dropped or blocked by a firewall, yielding no `SYN-ACK` or `RST`. |
| **Attack Surface Management (ASM)** | Continuous defensive practice of discovering, inventorying, and remediating externally exposed assets. |

---

## 6. Worked Example / Numerical
**Scenario:** Understanding the scale of automated internet scanning vs. targeted noise.
- Suppose an organization exposes a `/24` public IPv4 block (`254` usable host IPs) and a scanner probes the top `1,000` TCP ports on every host:
  - Total probes = `254 * 1,000 = 254,000` packets.
  - At `1,000 packets/sec`, the scan finishes in `254 seconds` (`~4.2 minutes`).
- **Defensive Impact of Default-Deny Firewalls:**
  - If only `2` hosts expose ports `80/443` (4 open ports total) and all other ports are **default-deny (filtered)**, `253,996` of those probes hit closed/filtered state, generating clear telemetry for an edge firewall/SIEM while exposing zero unintended services.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Silent Drop (`DROP`) vs. Reject (`RST` / ICMP Unreachable) on Firewalls:**
  - *Silent Drop (`DROP`):* Slows down naive scanners by forcing them to wait for retransmissions/timeouts; reveals minimal topology.
  - *Explicit Reject (`REJECT`):* Fails fast for legitimate internal debugging (no 30-second client hangs), but immediately confirms the host or firewall is alive.
- **Hiding Version Banners:**
  - *Pros:* Reduces trivial automated fingerprinting by opportunistic bots ("security through obscurity" as a *minor* speed bump).
  - *Cons:* Never substitutes for patching; determined attackers test vulnerabilities regardless of whether a banner is stripped.

---

## 8. Comparison Table

| Dimension | Passive Recon (OSINT) | Active Scanning |
| :--- | :--- | :--- |
| **Touches Target Infrastructure?** | No (queries third-party/public data) | Yes (sends packets directly to target) |
| **Detectable by Target IDS/Firewall?** | No | Yes (generates logs, SYN/RST spikes) |
| **Data Freshness** | May be cached/stale | Real-time state of ports and services |
| **Defensive Use Case** | Shadow IT & CT log monitoring | Authorized vulnerability & compliance scans |

---

## 9. Real-World Usage
- **Shodan / Censys:** Legitimate internet-wide search engines that continuously index public IPv4 services and TLS certificates; security teams query them to verify what their own organization accidentally exposed.
- **Authenticated Vulnerability Scanners (Nessus, OpenVAS, Qualys):** Defenders run scheduled *authenticated* scans internally to check exact installed package versions without relying solely on noisy external port guesses.
- **Cloud Security Posture Management (CSPM):** Continuously audits cloud security groups to alert whenever `0.0.0.0/0` is opened on sensitive ports like `22` (SSH), `3389` (RDP), or `5432` (PostgreSQL).

---

## 10. Common Misconceptions
- **"If we hide our Apache/Nginx version header, we're safe."** Stripping banners does not patch vulnerabilities; attackers probe endpoints regardless of headers.
- **"Moving SSH to port 2222 stops attackers."** Automated scanners sweep all 65,535 ports and identify SSH by its protocol handshake, not just port 22. Non-standard ports reduce log noise from basic bots, not targeted threats.
- **"Passive recon can be blocked by our firewall."** Passive recon queries external public records (DNS, CT logs, WHOIS, GitHub)—traffic never reaches your firewall.

---

## 11. Quick Revision
- **Passive recon** uses public/third-party sources (CT logs, DNS, OSINT) and leaves zero logs on target systems.
- **Active scanning** probes target IPs/ports directly (`SYN-ACK` = open, `RST` = closed, no reply = filtered) and is visible to IDS/firewalls.
- **Authorization is mandatory:** Active scanning of systems you do not own or lack written permission to test is unauthorized/illegal.
- **Best defences:** Default-deny firewalls, zero-trust/VPN gating for admin ports, continuous Attack Surface Management (ASM), and prompt patching.
- **1-Minute Spoken Interview Answer:** "Reconnaissance is the discovery phase of mapping an organization's attack surface, split into passive OSINT and active scanning. Passive recon uses public data like Certificate Transparency logs, DNS records, and public code repositories without touching target systems, so firewalls can't block or detect it. Active scanning sends probes directly to target hosts to identify open, closed, or filtered ports and running services, which edge firewalls and IDS can log and rate-limit. From a defensive standpoint, security teams use these same techniques in Attack Surface Management and authorized vulnerability scanning to find shadow IT, enforce default-deny firewall policies, move admin ports like SSH or RDP behind VPNs or Zero Trust proxies, and patch exposed services before automated internet scanners find them."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between passive reconnaissance and active scanning?</summary>

- **Concise Answer (2–5 sentences):** Passive reconnaissance gathers information from third-party and public sources (such as Certificate Transparency logs, public DNS, and job postings) without sending packets to the target. Active scanning sends network probes directly to target hosts to enumerate open ports, live hosts, and service banners, making it observable in target firewall and IDS logs.
- **Go Deeper:** Defenders use passive ASM tools to see what the public internet already knows about them, and active scanners internally to verify actual port exposure.
- **Likely Follow-Up:** *Can a firewall detect passive recon?* No, because no traffic is sent to the organization's network.
- **Common Trap:** Calling `dig` or `whois` "port scanning"—they query DNS/registrar infrastructure, not the target's application ports.
</details>

<details>
<summary>2. [Basic] What do the three common port states (Open, Closed, Filtered) mean?</summary>

- **Concise Answer (2–5 sentences):** An **open** port has a service actively listening and responds to a TCP `SYN` with `SYN-ACK`. A **closed** port is reachable on the host but has no listening service, replying with a TCP `RST`. A **filtered** port is blocked by a firewall or ACL, resulting in no response or an ICMP unreachable message.
- **Go Deeper:** In cloud environments, security groups default-deny inbound traffic, causing non-whitelisted ports to appear `filtered`.
- **Likely Follow-Up:** *Why is UDP scanning slower and less reliable than TCP scanning?* Because UDP is connectionless; open UDP ports often send no reply at all, looking identical to packet loss or firewall drops.
- **Common Trap:** Assuming "filtered" means the host is offline; it usually means a firewall dropped the probe.
</details>

<details>
<summary>3. [Intermediate] How do Certificate Transparency (CT) logs affect both attackers and defenders?</summary>

- **Concise Answer (2–5 sentences):** Whenever a public CA issues a TLS certificate, it is recorded in append-only public CT logs, including the domain's Subject Alternative Names (SANs). Attackers monitor CT logs to discover newly launched subdomains (like `staging-api.example.com`), while defenders monitor the exact same logs to detect unauthorized certificate issuance or shadow IT.
- **Go Deeper:** Using wildcard certificates (`*.example.com`) avoids leaking specific internal subdomain names in public CT logs, though wildcard keys carry a broader blast radius if compromised.
- **Likely Follow-Up:** *Why were CT logs created in the first place?* To detect misissued or rogue TLS certificates quickly (RFC 6962).
- **Common Trap:** Thinking internal hostnames are secret if they have public Let's Encrypt certificates issued for them.
</details>

<details>
<summary>4. [Intermediate] Why is "security through obscurity" (like changing SSH from port 22 to 2222) insufficient on its own?</summary>

- **Concise Answer (2–5 sentences):** Changing a port number only reduces noise from opportunistic bots scanning port `22`; any full-port scan quickly discovers the service via its protocol banner/handshake. Real security requires strong controls like key-based authentication, MFA, firewall allowlisting, or VPN/Zero Trust access.
- **Go Deeper:** Reducing log noise can still be a minor operational convenience, provided it never replaces actual authentication and network segmentation.
- **Likely Follow-Up:** *What is the best way to expose administrative SSH?* Behind a VPN, bastion host with MFA, or identity-aware Zero Trust proxy—not directly to `0.0.0.0/0`.
- **Common Trap:** Treating port relocation as a substitute for patching or disabling password-based SSH.
</details>

<details>
<summary>5. [Intermediate] Why are firewalls configured to `DROP` vs. `REJECT` unauthorized inbound traffic?</summary>

- **Concise Answer (2–5 sentences):** `DROP` silently discards packets without replying, forcing external scanners to wait for timeouts and revealing less about firewall presence. `REJECT` immediately sends a TCP `RST` or ICMP error, which helps internal applications fail fast instead of hanging until timeout, at the cost of confirming an active device is filtering traffic.
- **Go Deeper:** Best practice often uses `DROP` on external internet-facing perimeters and `REJECT` on internal segments for cleaner troubleshooting.
- **Likely Follow-Up:** *Does `DROP` stop a determined attacker from finding open ports?* No, they will still find the ports that *are* open, just more slowly.
- **Common Trap:** Believing `DROP` makes a server with open port 443 "invisible."
</details>

<details>
<summary>6. [Intermediate] How does Attack Surface Management (ASM) differ from periodic vulnerability scanning?</summary>

- **Concise Answer (2–5 sentences):** Periodic vulnerability scanning checks a *known* list of IPs/hosts on a schedule (e.g., monthly), whereas ASM continuously discovers *unknown* external assets—new cloud IPs, forgotten subdomains, expired certs, and exposed SaaS—from an outside-in perspective.
- **Go Deeper:** Together, ASM answers "What do we have exposed?" while authenticated vulnerability scanning answers "What software flaws exist on our known hosts?"
- **Likely Follow-Up:** *Why do cloud environments need continuous ASM?* Because ephemeral VMs and public IPs are created and destroyed daily by dev teams.
- **Common Trap:** Assuming your CMDB (asset inventory) is always 100% accurate without external verification.
</details>

<details>
<summary>7. [Advanced] Why do SOCs often treat internal port-scanning alerts as higher priority than external internet-facing port-scan alerts?</summary>

- **Concise Answer (2–5 sentences):** External internet-facing IPs are constantly scanned by benign researchers, search engines, and automated internet noise, making external scan alerts mostly background telemetry. An *internal* host scanning other internal subnets, however, strongly suggests either an unauthorized tool or an already-compromised host performing lateral-movement discovery.
- **Go Deeper:** Correlating internal scan alerts with EDR process telemetry quickly identifies which user or process initiated the sweep.
- **Likely Follow-Up:** *What legitimate internal tools might trigger scan alerts?* Authorized vulnerability scanners (Nessus/Qualys) or network monitoring tools—which should be allowlisted by source IP/identity.
- **Common Trap:** Paging the on-call engineer every time an external IP scans port 22 on a public load balancer.
</details>

<details>
<summary>8. [Advanced] How can an organization prevent sensitive information leaks during passive OSINT?</summary>

- **Concise Answer (2–5 sentences):** Organizations can enforce pre-commit secret scanning on public/private Git repos, audit cloud storage permissions, sanitize metadata (EXIF/author fields) on public PDFs/documents, avoid putting internal hostnames in public DNS/CT logs, and train staff not to post internal stack details on public forums.
- **Go Deeper:** Security teams also run automated OSINT checks against their own domains to catch leaked API keys or credentials on public repositories before attackers do.
- **Likely Follow-Up:** *What should happen if an API key is found in a public Git commit?* Revoke and rotate the key immediately—deleting the commit from Git history is not enough because bots scrape commits in real time.
- **Common Trap:** Thinking `git revert` or force-pushing removes a leaked secret's exposure.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** An automated external ASM scan discovers `dev-admin.example.com` resolving to a cloud VM with ports `22` (SSH) and `5432` (PostgreSQL) open to `0.0.0.0/0`, found via Certificate Transparency logs. List three corrective actions in priority order.
- **Solution:**
  1. **Immediate Network Containment:** Restrict cloud security groups so ports `22` and `5432` are no longer reachable from `0.0.0.0/0` (require VPN/Zero Trust bastion or private VPC access).
  2. **Credential & Integrity Check:** Audit auth logs on the VM and PostgreSQL for unauthorized logins; rotate database credentials/SSH keys if exposed without allowlisting.
  3. **Governance:** Determine if `dev-admin.example.com` is still needed; if not, decommission the VM and remove its DNS record cleanly to prevent dangling DNS.

**Problem 2:** A firewall logs `10,000` `SYN` packets in 2 seconds from one internal workstation `10.20.4.55` targeting ports `1–1000` across `10` servers in the production VLAN. Classify the activity and state the immediate SOC action.
- **Solution:** This is **active internal port scanning** (discovery/reconnaissance). Immediate SOC action: verify if `10.20.4.55` is an authorized vulnerability scanner; if not, isolate the host via EDR/NAC and inspect running processes and user sessions for potential compromise.

---

## 14. Further Reading
- [MITRE ATT&CK TA0043 — Reconnaissance](https://attack.mitre.org/tactics/TA0043/)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
- [IETF RFC 6962 — Certificate Transparency](https://datatracker.ietf.org/doc/html/rfc6962)

---
**Navigation:** [Previous: DNS Attacks and Defences](./02-dns-attacks.md) | [Module Index](./README.md) | [Next: Firewalls, IDS, IPS, and SIEM](./04-firewalls-ids-ips-and-siem.md)
