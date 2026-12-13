# How a Packet Travels Across Networks

> **Summary:** As a packet travels from a source host to a remote destination across switches, routers, and NAT gateways, its Layer-3 source/destination IP addresses remain end-to-end (except at NAT boundaries) while its Layer-2 MAC headers are stripped and rewritten at every router hop.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Data Link & ARP](../01-physical-and-data-link/README.md), [Network Layer](../02-network-layer/README.md) |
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
Tracing **how a packet travels** means following a single IP datagram from the sender's application buffer down through encapsulation, across a local Layer-2 switch, through one or more Layer-3 routers (including NAT and TTL decrement), and finally up the receiver's protocol stack—tracking exactly which header fields **stay constant** and which **change at every hop**.

---

## 2. Why It Exists
Many learners confuse Layer-2 switching with Layer-3 routing or think MAC addresses travel end-to-end across the Internet. Understanding the exact hop-by-hop mutation of headers is essential for:
- Debugging routing loops (TTL expiry), asymmetric routing, and MTU fragmentation.
- Knowing where to look when reading `tcpdump` / Wireshark captures taken at different points on a path.

---

## 3. Intuition & Analogy
Imagine mailing a letter in an outer courier pouch:
- Inside the letter is the **IP packet**: `From: Alice (10.0.0.5)` -> `To: Server (198.51.100.20)`. Those addresses stay written on the inner letter for the whole journey (unless a mailroom **NAT** rewrites the return address).
- Outside is the **Ethernet frame (L2 pouch)**: at each city's sorting hub (Router), the worker opens the outer pouch, checks the destination zip code on the inner letter, decrements a "max hops" stamp (**TTL**), puts the inner letter into a *brand-new* outer pouch addressed from *that hub's MAC* to the *next hub's MAC*, and puts it on the next truck.

---

## 4. How It Works

### Step-by-Step Hop Trace
Suppose **Host A** (`192.168.1.10`, MAC `AA:AA`) sends a packet to **Server B** (`198.51.100.20`, MAC `DD:DD`) across **Switch S1** and **Router R1** (LAN `192.168.1.1`, MAC `R1:L1`; WAN `203.0.113.1`, MAC `R1:W1`) and **Router R2** (WAN `203.0.113.2`, MAC `R2:W2`; Server-LAN `198.51.100.1`, MAC `R2:L2`).

```mermaid
flowchart LR
    A["Host A (192.168.1.10 / AA:AA)"] -->|"L2: AA:AA -> R1:L1 | L3: 192.168.1.10 -> 198.51.100.20"| S1["Switch S1 (L2 only, no MAC/IP change)"]
    S1 --> R1["Router R1 (NAT + Decrement TTL)"]
    R1 -->|"L2: R1:W1 -> R2:W2 | L3: 203.0.113.1 -> 198.51.100.20"| R2["Router R2 (Decrement TTL)"]
    R2 -->|"L2: R2:L2 -> DD:DD | L3: 203.0.113.1 -> 198.51.100.20"| B["Server B (198.51.100.20 / DD:DD)"]
```

1. **Same-Subnet Check at Host A:** Host A computes `(192.168.1.10 & 255.255.255.0) != (198.51.100.20 & 255.255.255.0)`. Since Server B is on a different subnet, Host A looks up its default gateway (`192.168.1.1`).
2. **ARP & Framing:** Host A checks its ARP table for `192.168.1.1` (broadcasting ARP Request if missing), gets `R1:L1`, and builds:
   - L2: `Src MAC = AA:AA`, `Dst MAC = R1:L1`
   - L3: `Src IP = 192.168.1.10`, `Dst IP = 198.51.100.20`, `TTL = 64`
3. **Switch S1 (Layer 2):** Reads `Dst MAC = R1:L1`, learns `AA:AA` on incoming port, forwards frame out the port toward R1. **Does not modify IP, TTL, or MACs.**
4. **Router R1 (Layer 3 + NAT):**
   - Verifies FCS, strips L2 frame.
   - Decrements `TTL` (`64 -> 63`); if `TTL == 0`, drops packet and sends ICMP `Time Exceeded`.
   - Performs **SNAT**: rewrites `Src IP` from `192.168.1.10` to `203.0.113.1` (and source port if PAT), recomputes IP/TCP checksums.
   - Performs **Longest Prefix Match (LPM)** in routing table -> next hop is `203.0.113.2` (`R2:W2`).
   - Wraps in new L2 frame: `Src MAC = R1:W1`, `Dst MAC = R2:W2`.
5. **Router R2 (Layer 3):** Strips L2 frame, decrements `TTL` (`63 -> 62`), matches `198.51.100.0/24` (directly connected), ARPs for `198.51.100.20` (`DD:DD`), wraps in new L2 frame (`Src MAC = R2:L2`, `Dst MAC = DD:DD`), and delivers to Server B.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Longest Prefix Match (LPM)** | Router forwarding rule that selects the routing table entry with the most specific (longest) subnet mask matching the destination IP. |
| **TTL (Time to Live)** | 8-bit IPv4 field (Hop Limit in IPv6) decremented by 1 at every Layer-3 router to prevent infinite routing loops. |
| **CAM / MAC Address Table** | Switch lookup table mapping MAC addresses to physical switch ports with aging timers. |
| **Default Gateway** | The Layer-3 router IP on the local subnet where hosts send packets destined for remote networks. |
| **Path MTU (PMTU)** | The smallest Maximum Transmission Unit of any link along the end-to-end path between source and destination. |
| **Checksum Offload** | NIC hardware feature that computes IP/TCP/UDP checksums in silicon rather than on the host CPU. |

---

## 6. Worked Example / Numerical

**Problem:** A packet leaves Host A (`10.1.1.5:51000`) toward Server B (`172.16.5.20:443`) with `TTL = 64` and `MSS = 1460` (total IP packet = 1500 bytes). It passes through:
1. Switch S1
2. NAT Router R1 (public IP `198.51.100.10`, maps port `51000 -> 40001`)
3. Core Router R2 (whose outgoing link has **MTU = 1400 bytes**, `DF = 0` set on packet)

What are the **Src IP, Dst IP, Src MAC, Dst MAC, TTL, and Packet Size(s)** arriving at Server B?

**Solution:**
1. **At Switch S1:** No change (`TTL = 64`).
2. **At Router R1:**
   - `TTL`: `64 -> 63`.
   - NAT rewrites `Src IP:Port` -> `198.51.100.10:40001`.
   - `Dst IP:Port` stays `172.16.5.20:443`.
3. **At Router R2:**
   - `TTL`: `63 -> 62`.
   - Outgoing MTU = 1400 bytes, packet = 1500 bytes, `DF = 0` -> **IPv4 Fragmentation** occurs!
   - Max payload per fragment (must be multiple of 8 bytes): $1400 - 20 = 1380$; largest multiple of 8 $\le 1380$ is **1376 bytes**.
   - **Fragment 1:** 20-byte IP header + 1376-byte payload = **1396 bytes** (`MF = 1`, `Offset = 0`).
   - **Fragment 2:** 20-byte IP header + $(1480 - 1376) = 104$-byte payload = **124 bytes** (`MF = 0`, `Offset = 1376 / 8 = 172`).
4. **Arriving at Server B:**
   - `Src IP`: `198.51.100.10`, `Dst IP`: `172.16.5.20`
   - `Src MAC`: R2's egress MAC, `Dst MAC`: Server B's MAC
   - `TTL`: `62`
   - Delivered as **two IP fragments** (1396 B and 124 B) which Server B's IP stack reassembles before passing to TCP.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Mechanism | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Hop-by-Hop L2 Rewriting** | Decouples Layer 3 (IP) from heterogeneous physical links (Ethernet, Wi-Fi, fiber, PPP). | Every router must perform ARP/NDP and L2 framing overhead. |
| **Path MTU Discovery (PMTUD, `DF=1`)** | Avoids expensive router fragmentation by having endpoints shrink packet sizes. | Fails silently ("PMTUD black hole") if intermediate firewalls block ICMP `Fragmentation Needed` messages. |

---

## 8. Comparison Table

| Header / Field | At L2 Switch | At L3 Router (No NAT) | At L3 NAT Router |
| :--- | :--- | :--- | :--- |
| **Src / Dst MAC** | Unchanged | **Rewritten** (this hop -> next hop) | **Rewritten** (this hop -> next hop) |
| **Src / Dst IP** | Unchanged | Unchanged | **Src (or Dst) IP Rewritten** |
| **TTL / Hop Limit** | Unchanged | **Decremented by 1** | **Decremented by 1** |
| **IP Header Checksum** | Unchanged | **Recomputed** (because TTL changed) | **Recomputed** |
| **Src / Dst Port** | Unchanged | Unchanged | **May be rewritten** (PAT/NAPT) |

---

## 9. Real-World Usage
- **`traceroute` / `tracert`:** Exploits TTL decrementing by sending probes with `TTL = 1, 2, 3...` so each router along the path replies with ICMP `Time Exceeded`, revealing the hop-by-hop route.
- **Wireshark / `tcpdump` Packet Analysis:** Engineers compare MACs and TTLs in captures from client vs. server to verify whether packets passed through a proxy, load balancer (L4 DSR vs. L7 reverse proxy), or NAT gateway.

---

## 10. Common Misconceptions
1. **"Switches rewrite MAC addresses."** False. A Layer-2 switch forwards frames with the *exact same* Source and Destination MAC addresses untouched (unless it's inserting/stripping an 802.1Q VLAN tag on a trunk port). Only Layer-3 routers rewrite MAC addresses.
2. **"If a packet's TTL hits 0, the destination drops it."** False. The *router* that decrements TTL to 0 drops the packet and sends an ICMP `Time Exceeded` back to the source (unless the packet has `TTL = 1` arriving at its final destination host, which accepts it without decrementing).
3. **"A router looks at TCP ports to route packets."** Standard Layer-3 routing uses only the **Destination IP** (Longest Prefix Match), though firewalls, NAT, and ECMP hashing also inspect L4 ports.

---

## 11. Quick Revision
- **L2 MAC addresses** are **hop-by-hop**: rewritten by every router, untouched by switches.
- **L3 IP addresses** are **end-to-end** (except when a **NAT** gateway rewrites them).
- **TTL** is decremented by 1 at every Layer-3 router; hitting 0 triggers ICMP `Time Exceeded`.
- **Same-subnet check** (`IP & Mask`) decides whether a host ARPs for the destination directly or for the **default gateway**.
- **Longest Prefix Match (LPM)** chooses the most specific route in a router's forwarding table.
- **1-Minute Spoken Interview Answer:** "As a packet travels from a host to a remote server, the host first checks its subnet mask to see if the destination is local. Since it's remote, the host ARPs for its default gateway's MAC address and sends the packet wrapped in a Layer-2 frame addressed to that gateway. Any Layer-2 switches along the LAN forward the frame untouched based on MAC tables. At each Layer-3 router, the router strips the Layer-2 header, decrements the IP TTL by 1, performs Longest Prefix Match on the destination IP—rewriting the source IP/port if it's a NAT gateway—and wraps the packet in a brand-new Layer-2 frame addressed to the next hop's MAC. Thus, IP addresses stay end-to-end across the Internet while MAC addresses change at every router hop."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What happens to Source/Destination IP and Source/Destination MAC at a switch vs. a router?</summary>

- **Concise Answer (2–5 sentences):** A Layer-2 switch leaves both IP addresses and MAC addresses completely unchanged, forwarding the frame based on its MAC address table. A Layer-3 router strips the incoming L2 frame, decrements the IP TTL, and wraps the packet in a *new* L2 frame with its own egress MAC as Source MAC and the next hop's MAC as Destination MAC—while leaving the IP addresses untouched (unless the router also performs NAT).
- **Go Deeper:** Because IPv4 TTL changes at every router, the router must also update the IPv4 header checksum (IPv6 removed the header checksum to avoid this per-hop work).
- **Likely Follow-Up:** What if the router is a Layer-4/7 Load Balancer? (An L7 reverse proxy terminates the client's TCP connection and opens a new TCP connection to the backend, changing both IP and TCP state.)
- **Common Trap:** Saying switches change the Source MAC to their own MAC; switches are transparent at Layer 2.
</details>

<details>
<summary>2. [Basic] How does a host decide whether to ARP for the destination IP or the default gateway?</summary>

- **Concise Answer (2–5 sentences):** The host performs a bitwise AND of its own IP with its subnet mask, and the destination IP with its subnet mask. If the network prefixes match, the destination is on the local LAN, so the host ARPs for the destination IP directly. If they differ, the destination is remote, so the host ARPs for the **default gateway's** IP instead.
- **Go Deeper:** More generally, the host consults its local routing table (`ip route`), where the local subnet has an on-link route and remote destinations match a specific static route or the default `0.0.0.0/0` route.
- **Likely Follow-Up:** What if the host has a `/24` mask (`192.168.1.0/24`) and pings `192.168.1.50`? (Same subnet -> ARPs directly for `192.168.1.50`.)
- **Common Trap:** Thinking the host tries to ARP for the remote IP first and falls back to the gateway on timeout; it decides immediately via the subnet mask/routing table.
</details>

<details>
<summary>3. [Intermediate] How does `traceroute` discover every router along a path?</summary>

- **Concise Answer (2–5 sentences):** `traceroute` sends probes (UDP, ICMP, or TCP) toward the destination starting with `TTL = 1`. The first router decrements TTL to 0, drops the packet, and replies with an ICMP `Time Exceeded` message revealing its IP. `traceroute` then sends `TTL = 2`, `TTL = 3`, and so on until the probes reach the destination (which replies with ICMP `Port Unreachable` for UDP or `Echo Reply` for ICMP).
- **Go Deeper:** If a router is configured not to send ICMP `Time Exceeded` (or a firewall drops it), `traceroute` prints `* * *` for that hop even though traffic still passes through it.
- **Likely Follow-Up:** Why might consecutive probes at the same hop show different IPs? (Load balancing via ECMP across multiple equal-cost paths.)
- **Common Trap:** Assuming `* * *` in `traceroute` always means packet loss at that router; often it only means the router deprioritizes or blocks ICMP control-plane replies.
</details>

<details>
<summary>4. [Intermediate] What is Longest Prefix Match (LPM), and why is it used?</summary>

- **Concise Answer (2–5 sentences):** When a router's forwarding table has multiple routes matching a destination IP (e.g., `0.0.0.0/0`, `10.0.0.0/8`, and `10.1.2.0/24` for destination `10.1.2.5`), LPM selects the route with the **longest subnet mask** (`/24`). This allows hierarchical route aggregation (one `/8` summary route) while still supporting specific exceptions (`/24`).
- **Go Deeper:** Hardware routers implement LPM in **TCAM** (Ternary Content-Addressable Memory) or compressed multibit tries so lookups finish in a single clock cycle at line rate.
- **Likely Follow-Up:** Does administrative distance or metric override LPM? (No—LPM always wins first for forwarding; administrative distance only decides which routing protocol installs a *identical* prefix into the table.)
- **Common Trap:** Thinking routers pick the route with the lowest metric even if it has a shorter prefix like `/8` vs. `/24`.
</details>

<details>
<summary>5. [Intermediate] What is a "PMTUD black hole," and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** With Path MTU Discovery, endpoints set the `DF` (Don't Fragment) bit and rely on routers to return ICMP `Fragmentation Needed` (Type 3, Code 4) when a packet exceeds a link's MTU (e.g., 1400 B on a VPN tunnel). If an overly strict firewall blocks all ICMP, the sender never learns to shrink its packets, and large payloads silently vanish while small `ping`s or TCP handshakes succeed. Fixes include allowing ICMP Type 3 Code 4 or using **TCP MSS clamping** at the tunnel router.
- **Go Deeper:** TCP MSS clamping rewrites the `MSS` option inside TCP `SYN`/`SYN-ACK` packets at the VPN/PPPoE router so endpoints never build packets larger than the tunnel MTU.
- **Likely Follow-Up:** How does IPv6 handle fragmentation differently? (IPv6 routers *never* fragment packets in flight; only the source host fragments after receiving ICMPv6 `Packet Too Big`.)
- **Common Trap:** Blocking *all* ICMP in a firewall and wondering why HTTPS uploads stall while SSH/ICMP-less checks seem partially alive.
</details>

<details>
<summary>6. [Advanced] How does Direct Server Return (DSR) work in L4 load balancing, and why does it skip the load balancer on the return path?</summary>

- **Concise Answer (2–5 sentences):** In DSR, the L4 load balancer receives client packets destined for a Virtual IP (VIP), rewrites only the **Destination MAC** to the chosen backend server's MAC (without changing the Destination IP), and forwards the frame on the L2 LAN. The backend server has the VIP configured on its loopback interface, processes the request, and replies *directly* to the client's IP via its default gateway, bypassing the load balancer on the high-bandwidth egress path.
- **Go Deeper:** DSR is ideal for asymmetric workloads like video streaming or file downloads where response traffic is 10–100× larger than request traffic.
- **Likely Follow-Up:** What is the main constraint of classic L2 DSR? (The load balancer and backend servers must share the same Layer-2 broadcast domain, unless IP-in-IP/GRE encapsulation is used.)
- **Common Trap:** Thinking the backend server replies with its own physical IP as Source IP; it must reply with the **VIP** as Source IP, or the client will drop the packet.
</details>

<details>
<summary>7. [Advanced] What happens inside a Linux host when a packet arrives at the NIC (from wire to `recv()`)?</summary>

- **Concise Answer (2–5 sentences):** The NIC verifies the Ethernet FCS and writes the frame into a kernel ring buffer via **DMA**, raising a hardware interrupt (or NAPI poll) to trigger a softirq (`NET_RX`). The kernel wraps the packet in an `sk_buff`, strips L2 headers, runs Netfilter/iptables hooks, routes/delivers through the IP and TCP/UDP stacks (appending payload to the socket receive buffer), and wakes the waiting user-space process blocked on `recv()`/`epoll_wait()`.
- **Go Deeper:** Under high packet rates, Linux NAPI switches from per-packet interrupts to polling to avoid interrupt storms ("receive livelock").
- **Likely Follow-Up:** How does `eBPF/XDP` make DDoS dropping faster than `iptables`? (XDP runs inside the NIC driver hook *before* the kernel allocates an `sk_buff`, dropping malicious packets at tens of millions of pps.)
- **Common Trap:** Assuming the user-space app reads directly from the NIC hardware; standard sockets always copy from kernel `sk_buff` buffers into user space.
</details>

<details>
<summary>8. [Advanced] Why does asymmetric routing break stateful firewalls?</summary>

- **Concise Answer (2–5 sentences):** In asymmetric routing, outbound packets (`SYN`) traverse Path A (Firewall 1), while return packets (`SYN-ACK`) come back via Path B (Firewall 2). Because Firewall 2 never saw the initial `SYN`, its state table has no record of the TCP connection and drops the `SYN-ACK` as unsolicited traffic.
- **Go Deeper:** Similarly, stateful NAT gateways cannot handle asymmetric return paths because the external return packet won't hit the NAT translation table.
- **Likely Follow-Up:** How do data centers avoid this with active-active firewalls? (Either route traffic symmetrically via BGP/ECMP pinning, or synchronize connection state tables between firewall peers.)
- **Common Trap:** Confusing asymmetric routing (which is completely normal and valid for stateless L3 routers on the Internet) with a routing loop.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Host A (`10.0.1.5/24`, Gateway `10.0.1.1`) sends a packet to `10.0.2.5`. Before sending, Host A's ARP cache is empty. List the exact ARP request(s) Host A sends.
- **Solution:** Host A computes `(10.0.1.5 & 255.255.255.0) = 10.0.1.0` and `(10.0.2.5 & 255.255.255.0) = 10.0.2.0`. Different subnets! Host A sends a single broadcast ARP Request: `"Who has 10.0.1.1? Tell 10.0.1.5"` (it does *not* ARP for `10.0.2.5`).

**Problem 2:** A router receives a 1,500-byte IPv4 packet (`DF = 0`, `TTL = 1`) on interface `eth0` destined for a remote network reachable via `eth1`. What does the router do?
- **Solution:** The router decrements `TTL` from `1` to `0`. Because `TTL == 0`, the router **drops the packet** immediately (without forwarding or fragmenting it) and sends an **ICMP Time Exceeded (Type 11, Code 0)** message back to the source IP.

---

## 14. Further Reading
- [RFC 791 / RFC 1812 — IPv4 Forwarding & Router Requirements](https://datatracker.ietf.org/doc/html/rfc1812)
- [RFC 826 — Ethernet Address Resolution Protocol (ARP)](https://datatracker.ietf.org/doc/html/rfc826)
- [Cloudflare — How Internet Routing & Anycast Work](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/)

---
**Navigation:** [Previous: What Happens When You Type a URL](./00-what-happens-when-you-type-a-url.md) | [Module Index](./README.md) | [Next: Troubleshooting Connectivity Concepts](./02-troubleshooting-connectivity-concepts.md)
