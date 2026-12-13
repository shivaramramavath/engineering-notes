# Virtual Private Networks (VPNs)

> **Summary:** A Virtual Private Network (VPN) establishes an authenticated, encrypted tunnel over an untrusted network (such as the public internet) to extend private network access or protect traffic confidentiality and integrity in transit.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Sniffing, Spoofing, and MitM](./00-sniffing-spoofing-and-mitm.md), [Module 01: Cryptography](../01-cryptography/README.md) |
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
A **VPN (Virtual Private Network)** encapsulates and encrypts IP packets inside a secure tunnel between two endpoints across an untrusted intermediate network (like the public internet or public Wi-Fi):
- **Remote-Access VPN:** Connects an individual user's laptop/phone to a corporate network (e.g., WireGuard, IKEv2/IPsec, or TLS-based VPNs).
- **Site-to-Site VPN:** Connects two entire networks (e.g., branch office router to HQ or cloud VPC gateway) transparently over IPsec.
- **Consumer Privacy VPN:** Routes a user's internet traffic through a commercial VPN provider's exit node to shield traffic from local Wi-Fi operators/ISPs (shifting trust to the VPN provider).

---

## 2. Why It Exists
Organizations need remote employees and branch offices to access internal resources without leasing expensive private MPLS circuits everywhere, and users on untrusted public networks need protection against local sniffing, DNS tampering, and MitM attacks. VPNs provide **confidentiality, integrity, and endpoint authentication** at Layer 3 (or Layer 4/7), creating a virtual private link over public infrastructure.

---

## 3. Intuition & Analogy
Imagine shipping confidential documents between two offices via a public postal truck:
- **Without a VPN:** You put each letter in a regular envelope; the postal truck driver sees who is writing to whom and could tamper with unsealed letters.
- **With a VPN (Tunnel Mode):** You place the entire original sealed envelope inside an **armored, locked steel briefcase** addressed only from the sending office's mailroom to the receiving office's mailroom. Anyone watching the highway only sees armored briefcases moving between two gateways—never the inner addresses or contents.

---

## 4. How It Works
```mermaid
flowchart LR
    U["Remote Client (10.8.0.2)"] -->|"Encrypt Inner IP Packet"| T["Encrypted VPN Tunnel (IPsec ESP / WireGuard / TLS)"]
    T -->|"Public Internet (Untrusted)"| GW["VPN Gateway (203.0.113.10)"]
    GW -->|"Decrypt & Enforce ACL"| INT["Internal Corporate Subnet (10.20.0.0/16)"]
```

**Core Tunneling Protocols:**
1. **IPsec (IKEv2 + ESP, RFC 4301 / 7296):**
   - **IKEv2** authenticates peers (certificates/PSK/EAP) and negotiates Security Associations (SAs) using Diffie-Hellman.
   - **ESP (Encapsulating Security Payload)** encrypts and authenticates the payload.
   - **Tunnel Mode** (standard for VPNs) encrypts the *entire original IP packet* and adds a new outer IP header; **Transport Mode** encrypts only the payload, keeping the original IP header (used host-to-host).
2. **WireGuard:** Modern kernel-space Layer 3 VPN using opinionated, minimal cryptography (Noise protocol framework, ChaCha20-Poly1305, Curve25519, BLAKE2s) over UDP—offering fast handshakes, small codebase (~4,000 lines), and seamless roaming.
3. **TLS/SSL VPNs (e.g., OpenVPN):** Run over TCP or UDP port `443` using TLS certificates, making them resilient against restrictive hotel/airport firewalls that block IPsec UDP `500/4500` or ESP (`IP proto 50`).

**Split Tunnel vs. Full Tunnel:**
- **Full Tunnel:** Sends *all* traffic (internet + corporate) through the VPN gateway. Maximizes inspection/DLP, increases gateway bandwidth load and latency.
- **Split Tunnel:** Sends *only* corporate-subnet traffic through the VPN and routes general internet traffic directly. Reduces gateway load, but requires endpoint controls (EDR/DNS filtering) on direct internet traffic.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Encapsulation** | Wrapping an inner IP packet inside an outer encrypted packet for transit across a tunnel. |
| **IPsec ESP** | Encapsulating Security Payload; provides confidentiality, integrity, and origin authentication in IPsec. |
| **IKEv2** | Internet Key Exchange v2; negotiates IPsec keys and Security Associations (UDP 500/4500). |
| **Tunnel vs. Transport Mode** | Tunnel encrypts the entire IP packet (with new outer header); Transport encrypts only the L4+ payload. |
| **Split Tunneling** | Routing only specific private subnets via the VPN while sending public internet traffic directly. |
| **NAT Traversal (NAT-T)** | Encapsulating IPsec ESP inside UDP `4500` so tunnels can pass through NAT routers. |
| **ZTNA** | Zero Trust Network Access; modern per-application, identity-aware access replacing broad L3 network VPNs. |

---

## 6. Worked Example / Numerical
**Scenario:** Calculating MTU overhead and avoiding fragmentation in an IPsec or WireGuard tunnel.
- Standard Ethernet MTU = `1,500 bytes`.
- Suppose a WireGuard tunnel over IPv4 adds:
  - Outer IPv4 header (`20 B`) + UDP header (`8 B`) + WireGuard header & Poly1305 tag (`32 B`) = `60 bytes` overhead (or `80 bytes` over IPv6).
- Maximum inner packet size without fragmentation = `1,500 - 60 = 1,440 bytes` (WireGuard defaults to `1,420 bytes` to leave margin for PPPoE/IPv6).
- **Why this matters:** If an endpoint sends `1,500-byte` inner packets without **Path MTU Discovery (PMTUD)** or **TCP MSS Clamping** (clamping MSS to `1,380`–`1,400`), routers drop oversized packets (if `DF` bit is set and ICMP is blocked, causing a "PMTUD black hole") or fragment them, degrading throughput.

---

## 7. Advantages, Disadvantages & Trade-Offs
- **IPsec (IKEv2):**
  - *Pros:* Industry standard for site-to-site hardware routers and cloud gateways (AWS/Azure/GCP); hardware AES-NI acceleration.
  - *Cons:* Complex configuration, vulnerable to NAT/firewall blocks on restrictive networks unless NAT-T (UDP 4500) works.
- **WireGuard:**
  - *Pros:* Very fast, minimal attack surface, instant reconnect on mobile roaming (Wi-Fi <-> 5G), simple key model.
  - *Cons:* Assigns static internal tunnel IPs by default (requires an external control plane for dynamic enterprise user/IPAM management and auditing).
- **Traditional VPN vs. Zero Trust Network Access (ZTNA):**
  - *VPN Pros:* Works for any legacy TCP/UDP protocol cleanly at Layer 3.
  - *VPN Cons:* Often grants overly broad subnet access once connected (enabling lateral movement if an endpoint is compromised). ZTNA grants per-app, identity- and posture-checked access without exposing the whole subnet.

---

## 8. Comparison Table

| VPN Technology | OSI Layer | Typical Ports / Proto | Crypto Highlights | Best Fit |
| :--- | :---: | :--- | :--- | :--- |
| **IPsec (IKEv2 + ESP)** | L3 | UDP 500, 4500, IP proto 50 | AES-GCM / ChaCha20, DH/ECDH | Site-to-site, cloud gateways, enterprise |
| **WireGuard** | L3 | UDP (e.g., 51820) | ChaCha20-Poly1305, Curve25519 | High-speed modern tunnels, mobile roaming |
| **TLS/SSL VPN (e.g., OpenVPN)** | L3 / L4 | UDP or TCP 443 | TLS 1.2/1.3 (AES-GCM / ChaCha20) | Bypassing restrictive firewalls |
| **ZTNA (Identity-Aware Proxy)** | L7 / L4 | TCP 443 (HTTPS/QUIC) | TLS 1.3 + OIDC/MFA + Device Posture | Modern least-privilege remote app access |

---

## 9. Real-World Usage
- **Hybrid Cloud Connectivity:** Enterprises connect on-premises data centers to AWS/Azure/GCP VPCs over **Site-to-Site IPsec VPNs** (often with BGP for dynamic failover) before or alongside dedicated circuits.
- **Remote Engineering Access:** Teams use **WireGuard-based mesh VPNs** (e.g., Tailscale/Netbird) or **ZTNA** with SSO + MFA + device posture checks to reach internal staging/admin tools without exposing SSH/databases to the public internet.
- **Travel Security:** Employees on hotel or airport Wi-Fi use corporate full-tunnel VPNs to prevent local MitM and rogue DNS interference.

---

## 10. Common Misconceptions
- **"A VPN makes you completely anonymous online."** A VPN hides your IP and traffic from your local Wi-Fi/ISP, but the **VPN provider** (and websites using cookies, browser fingerprinting, and logins) can still identify you.
- **"VPNs protect you from malware and phishing."** A VPN encrypts the *pipe*; if you click a phishing link or download malware over a VPN, the encrypted tunnel happily delivers the malware straight to your device.
- **"TLS VPNs over TCP 443 are always best."** Tunneling TCP-over-TCP (e.g., TCP apps inside a TCP-based VPN) can cause **TCP meltdown** under packet loss because both inner and outer TCP stacks back off simultaneously; UDP-based tunnels (WireGuard, IPsec ESP/UDP, UDP OpenVPN) perform far better.

---

## 11. Quick Revision
- A **VPN** builds an authenticated, encrypted tunnel over an untrusted network (Remote-Access vs. Site-to-Site).
- **IPsec** uses **IKEv2** (key negotiation) + **ESP** (encryption/integrity); **Tunnel Mode** encrypts the whole IP packet, while **Transport Mode** encrypts only the payload.
- **WireGuard** uses modern minimal crypto (ChaCha20-Poly1305, Curve25519) in kernel space over UDP for high speed and seamless roaming.
- **Full Tunnel** routes all traffic through the gateway (max visibility, higher load); **Split Tunnel** routes only corporate subnets (better performance, needs endpoint EDR/DNS controls).
- **ZTNA** is replacing broad L3 VPNs for many apps by enforcing per-app least privilege, MFA, and device posture.
- **1-Minute Spoken Interview Answer:** "A VPN creates an authenticated, encrypted tunnel over an untrusted network like public Wi-Fi or the internet. In enterprise environments, there are two main patterns: site-to-site VPNs linking offices or cloud VPCs, and remote-access VPNs for employees. Protocol-wise, IPsec (IKEv2 plus ESP in Tunnel Mode) is the standard for hardware and cloud gateways; WireGuard offers a modern, minimal, high-speed UDP alternative; and TLS-based VPNs on port 443 help traverse restrictive firewalls, though UDP tunnels avoid TCP-over-TCP meltdown. Key architectural trade-offs include full vs. split tunneling—balancing centralized inspection against gateway bandwidth—and the modern shift toward Zero Trust Network Access (ZTNA) so a compromised endpoint can't laterally scan an entire corporate subnet."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Remote-Access VPN and a Site-to-Site VPN?</summary>

- **Concise Answer (2–5 sentences):** A Remote-Access VPN connects an individual endpoint (laptop/phone running a VPN client) to a corporate gateway so a mobile user can reach internal resources. A Site-to-Site VPN connects two entire network gateways (such as a branch router and a cloud VPC) so hosts on both LANs communicate transparently without needing VPN client software on individual devices.
- **Go Deeper:** Site-to-site VPNs typically use IPsec Tunnel Mode with BGP or static routes, while remote-access VPNs often integrate user SSO/MFA.
- **Likely Follow-Up:** *Which mode of IPsec is used for Site-to-Site VPNs?* Tunnel Mode, because private internal IP addresses (`10.x.x.x`) must be hidden inside routable outer public IP headers.
- **Common Trap:** Saying Site-to-Site requires installing VPN software on every employee's computer.
</details>

<details>
<summary>2. [Basic] Explain IPsec Tunnel Mode vs. Transport Mode.</summary>

- **Concise Answer (2–5 sentences):** In **Tunnel Mode**, the entire original IP packet (including its original IP header) is encrypted and encapsulated inside a brand-new outer IP header, hiding internal source/destination IPs. In **Transport Mode**, only the Layer 4+ payload is encrypted while the original IP header remains visible, used mainly for direct host-to-host protection.
- **Go Deeper:** Tunnel Mode is required whenever traffic crosses gateways or uses private RFC 1918 addresses over the public internet.
- **Likely Follow-Up:** *Which IPsec protocol provides encryption?* ESP (Encapsulating Security Payload); AH (Authentication Header) only provides integrity/authentication without encryption and breaks NAT.
- **Common Trap:** Confusing AH (no encryption) with ESP (encryption + authentication).
</details>

<details>
<summary>3. [Intermediate] What are the security and performance trade-offs of Split Tunneling vs. Full Tunneling?</summary>

- **Concise Answer (2–5 sentences):** **Full tunneling** routes all endpoint traffic through the corporate VPN gateway, enabling centralized firewalling, DLP, and threat inspection at the cost of higher gateway bandwidth, latency, and hairpinning for SaaS apps. **Split tunneling** sends only corporate-subnet traffic through the VPN and routes general internet/SaaS traffic directly, improving performance while requiring strong endpoint controls (EDR and Protective DNS) on the direct path.
- **Go Deeper:** During remote-work surges, full-tunneling video calls (Zoom/Teams) often overwhelmed corporate VPN concentrators, accelerating hybrid split-tunnel + cloud-SWG/ZTNA adoption.
- **Likely Follow-Up:** *What is the classic risk of split tunneling?* If an endpoint is compromised via its direct internet connection, it could bridge malware into the corporate network over the open VPN tunnel.
- **Common Trap:** Declaring split tunneling "always insecure" or full tunneling "always better" without weighing SaaS latency and endpoint security posture.
</details>

<details>
<summary>4. [Intermediate] Why are UDP-based VPNs (like WireGuard or UDP OpenVPN) preferred over TCP-based VPNs?</summary>

- **Concise Answer (2–5 sentences):** Most user traffic inside a VPN is already TCP. If the outer VPN tunnel *also* uses TCP, packet loss triggers retransmissions and congestion-control backoffs at **both** the inner and outer TCP layers simultaneously—a compounding stall known as **TCP-over-TCP meltdown**. UDP tunnels avoid outer-layer retransmission, letting the inner TCP stack handle loss cleanly.
- **Go Deeper:** TCP port `443` is kept as a fallback only for restrictive networks that block all UDP traffic.
- **Likely Follow-Up:** *Why does WireGuard also adjust MTU?* To account for the 60–80 byte tunnel header overhead and prevent IP fragmentation.
- **Common Trap:** Assuming TCP VPNs are "more reliable" because TCP has guaranteed delivery.
</details>

<details>
<summary>5. [Intermediate] How does WireGuard differ architecturally from IPsec?</summary>

- **Concise Answer (2–5 sentences):** WireGuard uses a tiny, opinionated codebase (~4,000 lines) with fixed modern cryptography (Noise framework, ChaCha20-Poly1305, Curve25519) and stateless-feeling "cryptokey routing" over UDP, making it fast and easy to audit. IPsec is a large, extensible standard supporting many cipher suites and negotiation phases (IKEv1/IKEv2), offering broad hardware/router interoperability at the cost of higher complexity.
- **Go Deeper:** WireGuard's silent-drop behavior (ignoring unauthenticated packets without replying) also reduces its scan surface compared to IKEv2 responders.
- **Likely Follow-Up:** *What is one enterprise feature WireGuard lacks out of the box?* Built-in user/SSO authentication and dynamic IP assignment—tools like Tailscale or enterprise wrappers add that control plane on top.
- **Common Trap:** Claiming IPsec is obsolete; IPsec remains dominant in hardware firewalls and cloud-provider site-to-site gateways.
</details>

<details>
<summary>6. [Intermediate] Why is a VPN gateway itself a high-value target, and how should it be hardened?</summary>

- **Concise Answer (2–5 sentences):** Because a VPN gateway sits directly on the internet edge and terminates tunnels into internal networks, an unpatched vulnerability or stolen credential gives attackers direct internal access. Hardening requires enforcing phishing-resistant MFA, patching VPN appliances immediately upon CVE release, restricting management interfaces off the public internet, and segmenting VPN user pools with least-privilege firewall rules.
- **Go Deeper:** Historically, unpatched edge VPN appliances have been among the top initial-access vectors for ransomware groups.
- **Likely Follow-Up:** *Why should VPN clients get restricted internal access?* So a compromised laptop can only reach the specific apps that user's role requires, not the entire data center.
- **Common Trap:** Treating the VPN gateway as a "set-and-forget" appliance and neglecting timely firmware patching.
</details>

<details>
<summary>7. [Advanced] How does Zero Trust Network Access (ZTNA) differ from a traditional Layer 3 VPN?</summary>

- **Concise Answer (2–5 sentences):** A traditional Layer 3 VPN places the user's device onto a corporate IP subnet, often allowing broad network-level reachability once authenticated. ZTNA authenticates every session per-application at Layer 7/4 using identity (SSO/MFA) and continuous device posture checks, proxying only the specific authorized app without exposing internal subnets or allowing lateral scanning.
- **Go Deeper:** With ZTNA, internal applications make outbound-only connections to a broker/edge, meaning **zero inbound firewall ports** need to be opened on the corporate perimeter.
- **Likely Follow-Up:** *When might you still need a traditional VPN alongside ZTNA?* For legacy non-HTTP protocols, multicast/VoIP, or site-to-site infrastructure links.
- **Common Trap:** Thinking ZTNA is just a "rebranded VPN" rather than a shift from network-level trust to per-application identity/posture trust.
</details>

<details>
<summary>8. [Advanced] Why do consumer "privacy VPNs" not provide full anonymity, and what threat model do they actually solve?</summary>

- **Concise Answer (2–5 sentences):** A consumer VPN only shifts trust from your local ISP/Wi-Fi operator to the VPN provider; the VPN provider sees your real IP and destinations, and websites still track you via cookies, logins, and browser fingerprints. Its valid threat model is protecting against local public-Wi-Fi eavesdropping, ISP traffic profiling, or basic IP-based geolocation.
- **Go Deeper:** Additionally, if DNS queries leak outside the tunnel (DNS leak) or IPv6 isn't tunneled, the local ISP still sees visited domains.
- **Likely Follow-Up:** *What is a VPN kill switch?* A local firewall rule that blocks all non-tunnel traffic if the VPN connection unexpectedly drops, preventing accidental plaintext leaks.
- **Common Trap:** Believing a commercial VPN makes you immune to account tracking, malware, or nation-state correlation.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Remote engineers complain that SSH and file transfers over the company's TCP-443 VPN stall or drop during minor Wi-Fi packet loss. Identify the root cause and recommend a fix.
- **Solution:** This is **TCP-over-TCP meltdown** (both inner SSH TCP and outer VPN TCP backing off on packet loss). **Fix:** Switch the VPN transport to **UDP** (e.g., WireGuard, IPsec IKEv2/ESP over UDP `4500`, or OpenVPN UDP), keeping TCP `443` strictly as a fallback for restrictive networks, and clamp TCP MSS to `~1,360–1,400` bytes to avoid MTU fragmentation.

**Problem 2:** An auditor finds that once any employee connects to the corporate VPN, their laptop can ping and port-scan every server in the production database subnet (`10.50.0.0/16`). What two architectural changes fix this?
- **Solution:**
  1. Replace broad "allow VPN pool -> internal any" firewall rules with **role-based, least-privilege ACLs** (e.g., engineering VPN group -> only bastion/jump host port `22`, never direct database subnets).
  2. Migrate interactive web/API tools to **ZTNA** (identity + MFA + device posture per app) so VPN clients never receive broad L3 subnet reachability.

---

## 14. Further Reading
- [IETF RFC 4301 — Security Architecture for the Internet Protocol (IPsec)](https://datatracker.ietf.org/doc/html/rfc4301)
- [IETF RFC 7296 — Internet Key Exchange Protocol Version 2 (IKEv2)](https://datatracker.ietf.org/doc/html/rfc7296)
- [WireGuard Protocol Whitepaper & Conceptual Overview](https://www.wireguard.com/protocol/)
- [NIST SP 800-77 Rev. 1 — Guide to IPsec VPNs](https://csrc.nist.gov/pubs/sp/800/77/r1/final)

---
**Navigation:** [Previous: Wireless Attacks Concepts and Defences](./05-wireless-attacks-concepts.md) | [Module Index](./README.md) | [Next: —](./README.md)
