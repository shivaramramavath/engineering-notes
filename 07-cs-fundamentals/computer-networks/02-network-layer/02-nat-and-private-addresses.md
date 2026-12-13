# NAT and Private Addresses

> **Summary:** Private IPv4 addresses (RFC 1918) are non-routable on the public Internet, and Network Address Translation (NAT) rewrites IP/port headers at a gateway so multiple private hosts can share public IPv4 addresses—though NAT is strictly a translation mechanism, **not** a security feature.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Subnetting and VLSM](./01-subnetting-and-vlsm.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**Private IPv4 addresses** (RFC 1918) are reserved address ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) that can be reused simultaneously by millions of internal networks and are dropped by public Internet routers. **Network Address Translation (NAT)** (RFC 2663 / RFC 3022) is a gateway function that rewrites the source or destination IP address (and usually TCP/UDP port) in packet headers as traffic crosses between private and public networks.

> **Important Security Note:** **NAT is NOT a security feature.** NAT is an address-conservation and translation mechanism; it does not inspect payloads, authenticate users, encrypt traffic, or enforce least-privilege access control. Any perceived "protection" from unsolicited inbound packets is an accidental side effect of missing translation state—which firewalls, not NAT, are designed to enforce intentionally.

## 2. Why It Exists
By the mid-1990s, IPv4's 4.3 billion addresses could not give every home, office, and mobile device a unique public IP. Pairing **RFC 1918 private addressing** inside local networks with **NAT/PAT** at the edge allowed entire organizations or households (dozens to thousands of devices) to share a single public IPv4 address.

## 3. Intuition & Analogy
Think of a **company receptionist with one main phone number**:
- Employees have internal extensions (`101`, `102`, `103` = private IPs) that mean nothing outside the building.
- When Employee `101` calls a client, the receptionist places the call from the company's public number (`203.0.113.5`) and notes in a logbook: *"Call on line 40001 belongs to Ext 101."*
- When the client calls back on line `40001`, the receptionist forwards it to `101`. However, the receptionist is **not a security guard**—if someone tricks the receptionist or calls a forwarded extension, the receptionist still connects them.

## 4. How It Works
The most common form, **PAT (Port Address Translation / NAPT / NAT Overload)**, maps `(Private IP, Private Port)` to `(Public IP, Unique Public Port)` in a stateful translation table.

```mermaid
sequenceDiagram
    participant H as Host (192.168.1.10:54321)
    participant N as NAT Gateway (Public: 203.0.113.5)
    participant S as Web Server (93.184.216.34:443)

    H->>N: Src 192.168.1.10:54321 -> Dst 93.184.216.34:443
    Note over N: Record in NAT table:<br/>192.168.1.10:54321 <-> 203.0.113.5:40001<br/>Recompute IP & TCP checksums
    N->>S: Src 203.0.113.5:40001 -> Dst 93.184.216.34:443
    S->>N: Src 93.184.216.34:443 -> Dst 203.0.113.5:40001
    Note over N: Lookup 40001 -> 192.168.1.10:54321
    N->>H: Src 93.184.216.34:443 -> Dst 192.168.1.10:54321
```

### RFC 1918 Private IPv4 Ranges & CGNAT
| Range | CIDR | Mask | Total Addresses | Typical Use |
| :--- | :--- | :--- | :--- | :--- |
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | `255.0.0.0` | 16,777,216 | Enterprises, cloud VPCs |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | `255.240.0.0` | 1,048,576 | Docker bridges, mid-size nets |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | `255.255.0.0` | 65,536 | Home routers, small offices |
| `100.64.0.0 – 100.127.255.255` | `100.64.0.0/10` | `255.192.0.0` | 4,194,304 | **CGNAT** (RFC 6598, ISP shared space) |

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **RFC 1918** | Standard defining private IPv4 ranges (`10/8`, `172.16/12`, `192.168/16`). |
| **Static NAT** | 1-to-1 permanent mapping between one private IP and one public IP. |
| **Dynamic NAT** | Many-to-many mapping from private IPs to a pool of public IPs (without port multiplexing). |
| **PAT / NAPT (NAT Overload)** | Many-to-one mapping using unique source ports so thousands of hosts share one public IP. |
| **CGNAT (Carrier-Grade NAT)** | ISP-level NAT using `100.64.0.0/10` (RFC 6598) so multiple subscribers share one public IPv4. |
| **Port Forwarding (DNAT)** | Static rule forwarding an inbound public IP:port to a specific internal host:port. |
| **STUN / TURN / ICE** | NAT traversal protocols allowing peer-to-peer apps (WebRTC, VoIP) to discover or relay past NAT. |

## 6. Worked Example / Numerical
Suppose a branch office has **1 public IP (`203.0.113.5`)** running PAT, and two internal hosts open HTTPS (`443`) connections to `93.184.216.34`:
- **Host A (`192.168.1.10`)** uses ephemeral source port `51000`.
- **Host B (`192.168.1.25`)** also happens to pick ephemeral source port `51000`.

1. **Outbound Translation:**
   - Host A arrives first: NAT assigns public port `40001` -> `(192.168.1.10:51000 <-> 203.0.113.5:40001)`.
   - Host B arrives with the same local port `51000`: NAT resolves the collision by assigning `40002` -> `(192.168.1.25:51000 <-> 203.0.113.5:40002)`.
2. **Capacity Calculation:**
   - With 1 public IP and ~64,512 usable ephemeral ports (`1024–65535`), a single public IP can theoretically track ~64,512 concurrent connections per destination `(IP, Port, Protocol)` tuple.
3. **Header Updates:** On every translated packet, the NAT gateway must rewrite the IPv4 source/destination IP, TCP/UDP port, and **recompute both the IPv4 header checksum and the TCP/UDP checksum** (since TCP/UDP checksums include the IP pseudo-header).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Conserves scarce public IPv4 addresses across billions of devices.
  - Allows internal renumbering or ISP switching without re-IPing every internal host.
- **Disadvantages & Trade-Offs:**
  - **Breaks end-to-end connectivity:** Inbound peer-to-peer connections fail without port forwarding, STUN/TURN, or UPnP.
  - **Breaks protocols embedding IPs in payloads** (e.g., FTP active mode, SIP, IPsec AH) unless an Application Layer Gateway (ALG) rewrites payloads.
  - **Stateful bottleneck & logging overhead:** Gateways must track every flow; CGNAT complicates abuse attribution and geolocation.
  - **False sense of security:** Relying on NAT instead of a stateful firewall leaves networks exposed via outbound-initiated compromises, UPnP, or IPv6 dual-stack gaps.

## 8. Comparison Table
| NAT Type | Mapping Ratio | Port Translation? | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Static NAT** | 1 : 1 | No | Exposing an internal server with a dedicated public IP |
| **Dynamic NAT** | Many : Many (pool) | No | Enterprises with a small public IP pool (limited by pool size) |
| **PAT / NAPT (Overload)** | Many : 1 | Yes | Home routers, offices, cloud NAT Gateways |
| **CGNAT** | Many subscribers : 1 | Yes | ISPs conserving IPv4 across residential/mobile users |

## 9. Real-World Usage
- **Home & Office Routers:** Run PAT so laptops, phones, and IoT devices on `192.168.1.0/24` share one ISP-assigned IPv4 address.
- **Cloud NAT Gateways (AWS/GCP/Azure):** Allow private-subnet instances (with no public IPs) to download OS patches or call external APIs outbound.
- **Kubernetes & Docker:** `kube-proxy` and Docker `bridge` networks use `iptables`/`nftables` SNAT/masquerade for outbound pod/container traffic.

## 10. Common Misconceptions
- **"NAT is a firewall / security feature."** **False.** NAT is *not* a security feature. It provides zero payload inspection, zero authentication, and zero access control. If a user clicks a malicious link (outbound connection), NAT happily translates it; if IPv6 is enabled alongside IPv4 without a firewall, NAT provides zero protection; and UPnP/NAT-PMP or misconfigured port forwarding can expose internal ports silently. Security requires a **stateful firewall** and **Zero Trust / defense-in-depth**.
- **"RFC 1918 addresses are globally unique."** False—millions of homes simultaneously use `192.168.1.0/24`.
- **"Static NAT hides internal servers."** Static NAT maps 1:1 publicly; anyone can reach the server's public IP unless a firewall blocks it.

## 11. Quick Revision
- RFC 1918 private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (non-routable on the public Internet).
- CGNAT uses `100.64.0.0/10` (RFC 6598) to avoid colliding with customer RFC 1918 ranges.
- PAT (NAPT) rewrites both IP and port, letting thousands of hosts share 1 public IP.
- NAT gateways must recompute both IPv4 and TCP/UDP checksums on every translated packet.
- NAT breaks end-to-end reachability, requiring STUN/TURN/ICE for peer-to-peer apps.
- **NAT is NOT a security feature**—it is address translation, not a firewall.
- **1-Minute Spoken Interview Answer:** "Private IPv4 ranges defined in RFC 1918—`10/8`, `172.16/12`, and `192.168/16`—are reused inside local networks and aren't routable on the public Internet. NAT, most commonly PAT or NAT overload, translates those private IP-and-port pairs to a shared public IP and unique port at the gateway, conserving IPv4 addresses. Importantly, NAT is **not** a security feature: it doesn't inspect traffic or enforce access policy, and any drop of unsolicited inbound packets is just a side effect of missing translation state—you still need an actual firewall."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is NAT NOT considered a security feature?</summary>

- **Concise Answer (2–5 sentences):** NAT is an address-translation mechanism, not a security control. It does not inspect payloads, block malicious outbound connections, authenticate users, or prevent lateral movement. Dropping unsolicited inbound packets is merely an accidental side effect of having no matching entry in the NAT table, which can be bypassed by port forwarding, UPnP, or outbound-initiated C2/reverse shells.
- **Go Deeper:** Worse, when networks enable IPv6 (which typically doesn't use NAT), admins who relied on NAT instead of an explicit stateful firewall accidentally expose every internal host globally.
- **Likely Follow-Up:** *What should be used instead for perimeter security?* A stateful firewall with explicit default-deny inbound rules, egress filtering, and defense-in-depth.
- **Common Trap:** Saying "NAT hides my internal IPs, so hackers can't attack me."
</details>

<details>
<summary>2. [Basic] What are the three RFC 1918 private IPv4 address ranges?</summary>

- **Concise Answer (2–5 sentences):** The three RFC 1918 ranges are `10.0.0.0/8` (`10.0.0.0 – 10.255.255.255`), `172.16.0.0/12` (`172.16.0.0 – 172.31.255.255`), and `192.168.0.0/16` (`192.168.0.0 – 192.168.255.255`). Public Internet routers drop packets with these source or destination addresses.
- **Go Deeper:** A common mistake is thinking `172.16.0.0/12` is `172.16.0.0/16`; `/12` covers 16 contiguous `/16` blocks (`172.16` through `172.31`).
- **Likely Follow-Up:** *What is `100.64.0.0/10`?* Shared address space reserved by RFC 6598 for Carrier-Grade NAT (CGNAT).
- **Common Trap:** Writing `172.16.0.0/16` or `172.16–172.32` (32 is outside `/12`).
</details>

<details>
<summary>3. [Basic] What is the difference between Static NAT, Dynamic NAT, and PAT?</summary>

- **Concise Answer (2–5 sentences):** Static NAT maps one private IP to one public IP permanently (1:1). Dynamic NAT maps private IPs to a pool of public IPs on a first-come, first-served basis (1:1 from a pool). PAT (NAT overload) translates both IP and TCP/UDP port, allowing thousands of private hosts to share a single public IP simultaneously.
- **Go Deeper:** PAT is the only mode that solves IPv4 scarcity for large user counts because 1 public IP supports ~64k concurrent port mappings per destination.
- **Likely Follow-Up:** *How does PAT handle ICMP echo (ping) if ICMP has no TCP/UDP ports?* PAT uses the **ICMP Identifier** field in place of a port number.
- **Common Trap:** Saying Dynamic NAT lets 100 users share 1 public IP simultaneously—without port translation, 1 public IP only serves 1 active host at a time.
</details>

<details>
<summary>4. [Intermediate] Why must a NAT gateway recompute TCP/UDP checksums in addition to the IPv4 header checksum?</summary>

- **Concise Answer (2–5 sentences):** The TCP and UDP checksums are computed over a **pseudo-header** that includes the source IP and destination IP addresses, in addition to the transport header and payload. Because NAT changes the IP address (and port), the original TCP/UDP checksum becomes invalid and would be dropped by the receiver unless recalculated.
- **Go Deeper:** High-speed NAT routers use incremental checksum updates (RFC 1624) rather than scanning the entire payload, keeping translation at line rate.
- **Likely Follow-Up:** *Does IPsec AH (Authentication Header) work through NAT?* No—AH authenticates the IP header itself, so NAT's IP rewrite invalidates the AH integrity check (ESP with NAT-T/UDP encapsulation is used instead).
- **Common Trap:** Thinking TCP checksums only cover the TCP header and data.
</details>

<details>
<summary>5. [Intermediate] How do peer-to-peer applications (WebRTC, VoIP) traverse NAT?</summary>

- **Concise Answer (2–5 sentences):** They use **ICE** (Interactive Connectivity Establishment) combining **STUN** and **TURN**. STUN lets a client discover its public IP and NAT-mapped port so peers can attempt **UDP hole punching** directly. If symmetric NAT blocks direct hole punching, **TURN** relays traffic through a public server.
- **Go Deeper:** With cone NATs, outbound packets to STUN open a predictable public `IP:port` mapping that the peer can reach; symmetric NATs assign a different port per destination IP, defeating hole punching.
- **Likely Follow-Up:** *Why does TURN hurt latency/cost?* All media flows through the relay server instead of peer-to-peer, increasing bandwidth cost and latency.
- **Common Trap:** Claiming NAT makes peer-to-peer communication completely impossible.
</details>

<details>
<summary>6. [Intermediate] What is Carrier-Grade NAT (CGNAT) and what problems does it cause?</summary>

- **Concise Answer (2–5 sentences):** CGNAT is a second layer of NAT operated by ISPs using `100.64.0.0/10` (RFC 6598) so thousands of subscribers share a few public IPv4 addresses. It breaks user-configured port forwarding (no access to the ISP's NAT), limits per-user port quotas, and complicates IP-based rate limiting or abuse tracking.
- **Go Deeper:** Because multiple households share one public IP, one user getting banned by a website or game server can affect innocent neighbors.
- **Likely Follow-Up:** *Why didn't ISPs just use `10.0.0.0/8` for CGNAT?* Because customers already use `10.0.0.0/8` on their home/enterprise LANs, which would cause routing collisions.
- **Common Trap:** Confusing `100.64.0.0/10` with a public routable block.
</details>

<details>
<summary>7. [Advanced] What is NAT hairpinning (NAT loopback) and when does it occur?</summary>

- **Concise Answer (2–5 sentences):** NAT hairpinning occurs when an internal host tries to access another internal host via the router's **public** IP address (e.g., testing a port-forwarded home server from inside the same LAN). The router must translate both the destination IP (DNAT to internal server) and the source IP (SNAT to router's internal IP) so the server's reply returns through the router instead of going directly to the client.
- **Go Deeper:** Without SNAT on the hairpinned packet, the server would reply directly to the client's private IP from its own private IP, and the client would drop the packet because it expected a response from the public IP!
- **Likely Follow-Up:** *What is a cleaner alternative to NAT hairpinning?* Split-horizon DNS, where internal DNS resolves the domain directly to the server's private IP.
- **Common Trap:** Forgetting why the client drops a direct reply from the server's private IP (source IP mismatch).
</details>

<details>
<summary>8. [Advanced] Why does IPv6 largely eliminate the need for NAT?</summary>

- **Concise Answer (2–5 sentences):** IPv6 provides a 128-bit address space ($3.4 \times 10^{38}$ addresses), giving every network `/64` subnets with $2^{64}$ addresses—so every device can have a globally unique public IPv6 address without conservation hacks. This restores end-to-end reachability and simplifies routing/P2P protocols, while stateful firewalls handle inbound access control.
- **Go Deeper:** Note that **NPTv6** (RFC 6296) exists for stateless 1:1 prefix translation in rare multi-homing scenarios, and NAT64/DNS64 bridges IPv6-only clients to IPv4-only servers.
- **Likely Follow-Up:** *If IPv6 has no NAT, how are internal hosts protected?* Through an IPv6 stateful firewall that permits outbound-initiated flows and drops unsolicited inbound traffic by policy.
- **Common Trap:** Claiming IPv6 is "less secure" because it doesn't use NAT—security comes from firewalls, not NAT.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** Identify which of these addresses are valid RFC 1918 private IPs: `172.15.1.1`, `172.20.5.10`, `172.32.0.1`, `192.168.0.5`, `100.64.1.1`, `10.255.0.1`.
   - **Solution:**
     - `172.15.1.1`: Public (below `172.16.0.0/12`).
     - `172.20.5.10`: **RFC 1918 Private** (inside `172.16.0.0–172.31.255.255`).
     - `172.32.0.1`: Public (above `172.31.255.255`).
     - `192.168.0.5`: **RFC 1918 Private**.
     - `100.64.1.1`: CGNAT shared space (RFC 6598, not RFC 1918).
     - `10.255.0.1`: **RFC 1918 Private**.

2. **Problem:** A NAT table has `192.168.1.50:55000 <-> 198.51.100.2:12001` talking to `8.8.8.8:53`. Write the exact source and destination `IP:port` of the reply packet **before** and **after** NAT translation.
   - **Solution:**
     - **Before NAT (arriving from Internet):** `Src = 8.8.8.8:53`, `Dst = 198.51.100.2:12001`.
     - **After NAT (forwarded to LAN):** `Src = 8.8.8.8:53`, `Dst = 192.168.1.50:55000`.

## 14. Further Reading
- [RFC 1918: Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 3022: Traditional IP Network Address Translator (Traditional NAT)](https://datatracker.ietf.org/doc/html/rfc3022)
- [RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space (CGNAT)](https://datatracker.ietf.org/doc/html/rfc6598)

---
**Navigation:** [Previous: Subnetting and VLSM](./01-subnetting-and-vlsm.md) | [Module Index](./README.md) | [Next: IP Header and Fragmentation](./03-ip-header-and-fragmentation.md)
