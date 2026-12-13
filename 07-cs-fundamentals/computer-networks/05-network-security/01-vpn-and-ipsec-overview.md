# VPNs & IPsec Overview

> **Summary:** A Virtual Private Network (VPN) creates an encrypted tunnel over an untrusted public network using protocols like **IPsec** (Layer 3 ESP/AH + IKEv2), **WireGuard** (modern UDP crypto), or **TLS-based VPNs** (OpenVPN), operating in either Transport or Tunnel mode.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS & IPS](./00-firewalls-ids-ips.md), [Network Layer Module](../02-network-layer/README.md) |
| **Interview Importance** | Editorial judgement: Common |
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
A **Virtual Private Network (VPN)** extends a private network across a public or untrusted network (the internet) by encapsulating and encrypting packets inside an authenticated tunnel. The three dominant VPN architectures are:
1. **IPsec (RFC 4301):** Network-layer (L3) security suite using **IKEv2** for key exchange and **ESP** (encryption + authentication) or **AH** (authentication only).
2. **WireGuard:** Modern, minimal kernel-space L3 VPN over **UDP (port 51820)** using fixed modern cryptography (ChaCha20-Poly1305, Curve25519, BLAKE2s).
3. **TLS/SSL VPN (e.g., OpenVPN):** Runs over TCP or UDP (commonly UDP 1194 or TCP 443) using TLS certificates for authentication and tunnel encryption.

---

## 2. Why It Exists
Organizations need to connect remote employees to internal resources (**Remote-Access VPN**) and connect branch offices or cloud VPCs together (**Site-to-Site VPN**) without leasing expensive dedicated private fiber lines (MPLS). VPNs provide confidentiality, integrity, and mutual authentication over commodity internet links.

---

## 3. Intuition & Analogy
Imagine shipping confidential documents between two company offices using the public postal service:
- **Without a VPN:** Putting postcards in the mail—anyone handling the mail can read the contents and see who at the company sent it to whom.
- **IPsec Tunnel Mode:** Sealing the entire original envelope (`10.1.0.5 -> 10.2.0.8`) inside a locked armored steel box with a new outer shipping label (`Branch A Public IP -> Branch B Public IP`). The postal service only sees the two office buildings, never the internal envelopes or contents.

---

## 4. How It Works

### IPsec Tunnel Mode Encapsulation
```mermaid
flowchart LR
    Orig["Original IP Packet\n[Inner IP: 10.1.0.5 -> 10.2.0.8 | TCP | Data]"] --> Enc["IPsec ESP Encrypt + Authenticate"]
    Enc --> Tun["Tunnel Mode Packet\n[Outer IP: 203.0.113.1 -> 198.51.100.2 | ESP Header | Encrypted(Inner IP + TCP + Data) | ESP Auth Tag]"]
```

### Key Mechanics
1. **IPsec Protocols:**
   - **IKEv2 (Internet Key Exchange v2, UDP 500 / 4500):** Mutual authentication (certificates or PSK) + Diffie-Hellman key agreement to establish **Security Associations (SAs)**.
   - **ESP (Encapsulating Security Payload, IP protocol 50):** Encrypts and authenticates the payload (almost always used).
   - **AH (Authentication Header, IP protocol 51):** Authenticates headers/payload *without* encryption (rarely used; breaks NAT).
2. **IPsec Modes:**
   - **Tunnel Mode (Site-to-Site / Remote Access):** Encrypts the *entire* original IP packet and prepends a *new* outer IP header. Hides internal RFC 1918 IPs.
   - **Transport Mode (Host-to-Host):** Encrypts only the transport payload (TCP/UDP), keeping the original IP header intact.
3. **NAT Traversal (NAT-T, UDP 4500):** Because ESP has no TCP/UDP port numbers, standard NAT routers drop it; NAT-T wraps ESP inside **UDP port 4500** so it passes through home/corporate NATs cleanly.
4. **Split Tunneling vs Full Tunneling:**
   - **Full Tunnel:** *All* client traffic (including YouTube/Google) routes through the corporate VPN.
   - **Split Tunnel:** Only corporate subnet traffic (`10.0.0.0/8`) enters the VPN; normal internet traffic goes directly out the local ISP.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Security Association (SA)** | A one-way logical contract defining keys, ciphers, and SPI between two IPsec peers. |
| **IKEv2** | Key-exchange protocol that authenticates peers and negotiates IPsec SAs. |
| **ESP (IP Proto 50)** | IPsec protocol providing encryption + integrity/authentication. |
| **Tunnel vs Transport Mode** | Tunnel encapsulates the whole IP packet in a new IP header; Transport encrypts only the L4+ payload. |
| **Split Tunneling** | Routing only private subnet traffic over the VPN while sending public internet traffic directly. |
| **MTU / MSS Clamping** | Reducing inner packet size to avoid IP fragmentation caused by extra VPN/ESP headers. |

---

## 6. Worked Example / Numerical

**Scenario:** A corporate network has standard Ethernet `MTU = 1500 bytes`. An IPsec Tunnel Mode (AES-GCM-128 + NAT-T UDP encapsulation) adds:
- Outer IPv4 header: `20 B`
- NAT-T UDP header: `8 B`
- ESP header + IV: `16 B`
- ESP trailer + padding + 16 B ICV (auth tag): `~20 B`
- **Total VPN overhead:** `20 + 8 + 16 + 20 = 64 bytes`.
- **Effective Inner Tunnel MTU:** $1500 - 64 = \mathbf{1436\text{ bytes}}$ (often set conservatively to `1400` or `1380` bytes).
- **TCP MSS Clamping:** Subtract `20 B` (inner IPv4) + `20 B` (TCP) = $1436 - 40 = \mathbf{1396\text{ bytes}}$ so inner TCP segments never fragment!

---

## 7. Advantages, Disadvantages & Trade-Offs

- **IPsec vs WireGuard:** IPsec is an industry standard supported by every enterprise router and cloud VPC gateway, *but* has a complex codebase and slow IKEv2 negotiation. WireGuard has ~4,000 lines of auditable code, instant roaming, and high throughput, *but* lacks built-in dynamic enterprise IP assignment without wrapper tools (like Tailscale).
- **Full Tunnel vs Split Tunnel:** Full tunnel lets the corporate firewall/proxy inspect all employee internet traffic, *but* bottlenecks corporate VPN bandwidth and adds latency for cloud SaaS apps. Split tunnel saves bandwidth, *but* exposes the endpoint to direct internet threats if endpoint security is weak.

---

## 8. Comparison Table

| Feature | IPsec (IKEv2 + ESP) | WireGuard | OpenVPN (TLS) |
| :--- | :--- | :--- | :--- |
| **OSI Layer** | Layer 3 | Layer 3 | Layer 3 (TUN) or Layer 2 (TAP) |
| **Transport / Ports** | UDP 500, 4500, IP Proto 50 | **UDP 51820** | UDP 1194 or **TCP 443** |
| **Firewall Traversal** | Moderate (needs NAT-T) | Good (UDP) | **Best** (can disguise on TCP 443) |
| **Performance** | High (kernel/hardware AES-NI) | **Very High** (kernel-space) | Moderate (user-space context switches) |
| **Roaming (Wi-Fi -> 5G)** | Slower (MOBIKE) | **Instant** (Cryptokey Routing) | Reconnects |
| **Best Fit** | Site-to-site, cloud VPCs | Modern mesh/remote VPNs | Restrictive firewalls blocking UDP |

---

## 9. Real-World Usage
- **Cloud Hybrid Connectivity:** AWS Site-to-Site VPN and Azure VPN Gateway use **IPsec Tunnel Mode (IKEv2 + ESP)** with BGP over the tunnel to connect on-premises data centers to cloud VPCs.
- **Mesh & Developer VPNs:** Tailscale and Cloudflare WARP build on **WireGuard** to connect laptops and servers peer-to-peer without central VPN concentrator bottlenecks.
- **Consumer Privacy VPNs:** Hide user IP addresses from websites and encrypt traffic on untrusted café Wi-Fi (shifting trust from the local ISP to the VPN provider).

---

## 10. Common Misconceptions
- **"A VPN makes you completely anonymous online."** False. A VPN hides your IP from websites and encrypts traffic from your local ISP, *but* the VPN provider itself sees your traffic, and browser cookies/fingerprinting still identify you.
- **"A VPN replaces HTTPS."** False. A VPN only encrypts traffic *between your device and the VPN exit server*; from the VPN exit server to the website, unencrypted HTTP is still plaintext! Always use HTTPS.
- **"TCP-over-TCP VPNs are a great default."** False. Running a TCP VPN (like OpenVPN over TCP 443) carrying inner TCP traffic causes **TCP Meltdown** under packet loss because both outer and inner TCP stacks retransmit and back off exponentially. Prefer UDP-based VPNs unless TCP 443 is required to bypass a strict firewall.

---

## 11. Quick Revision
- **VPN** creates an encrypted tunnel over an untrusted network; used for **Remote Access** and **Site-to-Site** connectivity.
- **IPsec:** **IKEv2** (UDP 500/4500) negotiates keys; **ESP** (Proto 50) encrypts + authenticates; **AH** authenticates only.
- **Tunnel Mode** wraps the entire IP packet in a new outer IP header (site-to-site); **Transport Mode** encrypts only L4+ payload (host-to-host).
- **WireGuard** (UDP 51820) uses minimal modern crypto and kernel-space speed; **OpenVPN** uses TLS and can run on TCP 443.
- **Avoid TCP-over-TCP** where possible to prevent TCP meltdown; clamp **MTU/MSS** (~1380–1400 B) to prevent fragmentation.
- **1-Minute Spoken Interview Answer:** "A VPN creates an encrypted, authenticated tunnel across untrusted networks like the internet, primarily for remote user access or site-to-site links between offices and cloud VPCs. IPsec is the classic enterprise standard: IKEv2 negotiates keys, and ESP encrypts and authenticates packets. In Tunnel Mode, IPsec wraps the entire original IP packet inside a new outer IP header to hide internal addresses, whereas Transport Mode only encrypts the L4 payload. Modern alternatives like WireGuard run over UDP in kernel space with minimal, fast cryptography and seamless roaming, while TLS-based VPNs like OpenVPN can fall back to TCP 443 to traverse strict firewalls—though UDP is preferred to avoid TCP-over-TCP meltdown."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between IPsec Tunnel Mode and Transport Mode?</summary>

- **Concise Answer (2–5 sentences):** In **Tunnel Mode**, IPsec encrypts the *entire* original IP packet (including its inner IP header) and prepends a brand-new outer IP header; this hides internal private IPs and is used for Site-to-Site and Remote-Access VPNs. In **Transport Mode**, IPsec keeps the original IP header intact and only encrypts the L4+ payload, used for direct host-to-host communication.
- **Go Deeper:** Because Tunnel Mode adds a new 20-byte outer IP header plus ESP headers, it reduces the effective inner MTU more than Transport Mode.
- **Likely Follow-Up:** Which mode do AWS/Azure Site-to-Site VPNs use? (Tunnel Mode.)
- **Common Trap:** Mixing up which mode hides the original source/destination IP addresses.
</details>

<details>
<summary>2. [Basic] Compare IPsec ESP and AH. Why is ESP almost always preferred?</summary>

- **Concise Answer (2–5 sentences):** **ESP (Encapsulating Security Payload)** provides both *encryption* (confidentiality) and *authentication/integrity*, while **AH (Authentication Header)** provides *only* integrity/authentication with zero encryption. Furthermore, AH signs the outer IP header, which breaks whenever a NAT router modifies the source IP—so ESP with NAT-T is the universal standard.
- **Go Deeper:** ESP leaves the outer IP header unauthenticated in Tunnel Mode (so routers/NATs can route it), while authenticating everything from the ESP header through the inner packet.
- **Likely Follow-Up:** What IP protocol numbers do ESP and AH use? (ESP = 50, AH = 51.)
- **Common Trap:** Thinking AH encrypts traffic.
</details>

<details>
<summary>3. [Intermediate] Why is running a TCP-based VPN (like OpenVPN over TCP) bad for performance under packet loss?</summary>

- **Concise Answer (2–5 sentences):** Most user traffic inside the VPN is already TCP (HTTPS). If the VPN tunnel *also* uses TCP, a single lost packet on the internet triggers **two** competing congestion-control and retransmission loops (outer VPN TCP and inner app TCP)—a phenomenon called **TCP Meltdown** where throughput collapses.
- **Go Deeper:** UDP-based VPNs (WireGuard, IPsec ESP, OpenVPN over UDP) let the *inner* TCP stack handle reliability and congestion control cleanly without outer-tunnel head-of-line blocking.
- **Likely Follow-Up:** When is TCP VPN still used? (Only as a fallback on restrictive hotel/airport/corporate firewalls that block all UDP except DNS.)
- **Common Trap:** Thinking TCP-over-TCP makes the VPN "more reliable."
</details>

<details>
<summary>4. [Intermediate] What is NAT-T (NAT Traversal) in IPsec, and why is UDP port 4500 needed?</summary>

- **Concise Answer (2–5 sentences):** Standard IPsec ESP packets (IP protocol 50) have no TCP or UDP port numbers, so home/corporate PAT (Port Address Translation) routers cannot map multiple internal VPN clients behind one public IP. **NAT-T** detects NAT during IKEv2 (port 500) and wraps ESP packets inside **UDP port 4500**, giving NAT routers standard UDP ports to translate.
- **Go Deeper:** NAT-T also sends periodic UDP keepalives (every ~20s) so the NAT router doesn't expire the port mapping when the tunnel is idle.
- **Likely Follow-Up:** Why do you need to open both UDP 500 and UDP 4500 on firewalls for IPsec? (500 for initial IKEv2 negotiation, 4500 for NAT-T ESP data.)
- **Common Trap:** Opening only TCP/UDP 500 and wondering why the tunnel negotiates Phase 1 but passes zero data.
</details>

<details>
<summary>5. [Intermediate] Explain Split Tunneling vs Full Tunneling and their security trade-off.</summary>

- **Concise Answer (2–5 sentences):** **Full tunneling** routes 100% of a remote device's traffic through the corporate VPN, enabling centralized firewall/DLP inspection at the cost of higher latency and VPN server bandwidth. **Split tunneling** sends only corporate subnet traffic through the VPN and routes public internet traffic directly out the user's ISP, saving bandwidth but bypassing corporate perimeter inspection.
- **Go Deeper:** During remote-work surges, full-tunneling video calls (Zoom/Teams) through a central office VPN concentrator often saturates office internet links—pushing companies toward split-tunneling or cloud SASE/Zero Trust proxies.
- **Likely Follow-Up:** What is "inverse split tunneling"? (Sending all traffic to the VPN *except* specific trusted high-bandwidth SaaS domains like Zoom or Microsoft 365.)
- **Common Trap:** Assuming split tunneling is always insecure (with proper endpoint EDR and DNS filtering, it's standard in modern hybrid work).
</details>

<details>
<summary>6. [Intermediate] Why do VPNs require MTU / MSS adjustments, and what symptom occurs if you don't?</summary>

- **Concise Answer (2–5 sentences):** VPN encapsulation adds 40–80 bytes of outer IP, UDP, and crypto headers, shrinking the available payload inside a standard 1500-byte Ethernet frame. If Path MTU Discovery fails (often because firewalls block ICMP "Fragmentation Needed" messages), large TLS/HTTP packets get silently dropped—causing small `ping`s to succeed while web pages hang forever (**MTU black hole**).
- **Go Deeper:** Clamping TCP MSS to ~1360–1400 bytes on the VPN gateway forces both endpoints to send smaller segments that never exceed the outer path MTU.
- **Likely Follow-Up:** How do you diagnose an MTU black hole? (`ping` with Don't Fragment `-M do -s 1472` or `curl` hanging right after TLS `ClientHello`.)
- **Common Trap:** Seeing `ping` work over a VPN and assuming the tunnel is completely healthy.
</details>

<details>
<summary>7. [Advanced] What makes WireGuard fundamentally different from IPsec?</summary>

- **Concise Answer (2–5 sentences):** IPsec is a sprawling suite supporting dozens of cipher negotiations via a complex user-space IKEv2 daemon, whereas WireGuard is ~4,000 lines of kernel-space code with **cryptographic agility removed** (fixed ChaCha20-Poly1305, Curve25519, BLAKE2s) and **Cryptokey Routing** that binds each peer's public key directly to allowed tunnel IPs.
- **Go Deeper:** WireGuard is also "stealthy"—it stays completely silent and drops unauthenticated packets without replying, making it invisible to port scanners.
- **Likely Follow-Up:** What is a limitation of raw WireGuard in large enterprises? (It has no built-in user SSO/LDAP or dynamic DHCP-style IP allocation; tools like Tailscale/NetBird add that control plane.)
- **Common Trap:** Thinking WireGuard's lack of cipher negotiation is a weakness (opinionated modern defaults prevent downgrade attacks).
</details>

<details>
<summary>8. [Advanced] Why are traditional corporate VPNs being replaced by Zero Trust Network Access (ZTNA)?</summary>

- **Concise Answer (2–5 sentences):** Traditional VPNs grant broad **network-level (L3)** access to an entire corporate subnet once a user connects—meaning a compromised laptop can laterally scan internal servers. ZTNA grants **per-application (L7)** access through identity-aware proxies based on continuous device posture and user identity, without exposing the underlying network.
- **Go Deeper:** ZTNA also eliminates central VPN concentrator hairpins by routing users through globally distributed cloud PoPs.
- **Likely Follow-Up:** Does ZTNA still use encrypted tunnels? (Yes—usually TLS 1.3 or WireGuard under the hood, but scoped strictly to authorized apps.)
- **Common Trap:** Treating a VPN connection as proof that the user/device is trustworthy for every internal server.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A branch-to-branch IPsec Tunnel Mode link runs over an ISP connection with `MTU = 1492 bytes` (PPPoE). If the IPsec ESP + NAT-T overhead is `64 bytes`, what is the maximum safe **TCP MSS** you should clamp on the VPN routers?
   - **Solution:**
     - Inner Tunnel MTU = $1492 - 64 = 1428\text{ bytes}$.
     - Subtract inner IPv4 (`20 B`) + TCP (`20 B`) headers: $1428 - 40 = \mathbf{1388\text{ bytes}}$.

2. **Problem:** A remote engineer connects to the company VPN from a hotel. `ssh` and `ping` work fine, but `git clone` and large HTTPS downloads hang right after the TLS handshake. What is the most likely cause and fix?
   - **Solution:** **MTU Black Hole** caused by VPN header overhead exceeding the path MTU while ICMP "Fragmentation Needed" is blocked. **Fix:** Lower the VPN interface MTU (e.g., `1380`) or enable **TCP MSS clamping** on the VPN gateway.

---

## 14. Further Reading
- [RFC 4301: Security Architecture for the Internet Protocol (IPsec)](https://www.rfc-editor.org/rfc/rfc4301)
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296)
- [WireGuard Whitepaper & Conceptual Overview](https://www.wireguard.com/)

---
**Navigation:** [Previous: Firewalls, IDS & IPS](./00-firewalls-ids-ips.md) | [Module Index](./README.md) | [Next: PKI & Digital Certificates](./02-pki-and-certificates.md)
