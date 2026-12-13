# Address Resolution Protocol (ARP)

> **Summary:** ARP (RFC 826) dynamically maps a known 32-bit IPv4 address on the local subnet to its 48-bit Layer 2 MAC address using a local broadcast request and unicast reply, cached in an ARP table.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Ethernet and Switching](./05-ethernet-and-switching.md), [VLANs and STP](./06-vlan-and-stp.md) |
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
**ARP (Address Resolution Protocol, RFC 826)** is the glue between Layer 3 (IPv4) and Layer 2 (Ethernet/Wi-Fi). Given a target IPv4 address on the **same local subnet** (either the destination host itself, or the **default gateway** if the destination is remote), ARP discovers the corresponding 48-bit MAC address so the OS can build a valid Layer 2 frame.

*(Note: IPv6 does not use ARP; it uses **NDP — Neighbor Discovery Protocol** over ICMPv6 multicast.)*

## 2. Why It Exists
Applications and routing tables work with logical **IP addresses** (`192.168.1.50`), but Ethernet NICs and switches only understand physical **MAC addresses** (`00:1A:2B:3C:4D:5E`). Because IP addresses are assigned dynamically (via DHCP) and NIC hardware swaps over time, there is no mathematical formula converting an IPv4 address into a MAC address—so hosts must resolve the mapping dynamically.

## 3. Intuition & Analogy
Imagine you know a person's name (**IP address**) in a crowded room (**local LAN**), and you need to hand them an envelope, but you don't know what they look like (**MAC address**):
1. You shout to the whole room (**L2 Broadcast**): *"Who has IP `192.168.1.50`? Tell Alice at seat `MAC_A`!"*
2. Everyone else ignores it, and Bob quietly walks up and replies directly to you (**L2 Unicast**): *"I'm `192.168.1.50`, and my MAC is `MAC_B`."*
3. You write `(192.168.1.50 -> MAC_B)` on a sticky note (**ARP Cache**) so you don't have to shout again for the next few minutes.

## 4. How It Works
```mermaid
sequenceDiagram
    participant A as Host A (192.168.1.10 / MAC_A)
    participant SW as L2 Switch
    participant B as Host B (192.168.1.50 / MAC_B)
    participant C as Host C (192.168.1.99 / MAC_C)

    Note over A: Needs MAC for 192.168.1.50 (ARP Cache miss)
    A->>SW: ARP Request (Dst MAC = FF:FF:FF:FF:FF:FF, "Who has .50?")
    SW->>B: Flood Broadcast
    SW->>C: Flood Broadcast
    Note over C: Not .50 -> Drop
    B-->>SW: ARP Reply (Unicast to MAC_A, ".50 is at MAC_B")
    SW-->>A: Unicast Forward to MAC_A
    Note over A: Caches 192.168.1.50 -> MAC_B
```

### Same-Subnet vs Remote-Subnet ARP
1. Host A checks if `Destination IP` is in its own subnet using its IP and subnet mask.
2. **Same subnet:** Host A ARPs for `Destination IP`.
3. **Different subnet (e.g., `8.8.8.8`):** Host A looks up its routing table, finds its **default gateway** (`192.168.1.1`), and **ARPs for `192.168.1.1`** (never for `8.8.8.8`!). The Ethernet frame carries `Dst MAC = Gateway MAC`, while the IP packet inside carries `Dst IP = 8.8.8.8`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **ARP Request** | Layer 2 **broadcast** (`FF:FF:FF:FF:FF:FF`, `EtherType 0x0806`) asking "Who has IP X?" |
| **ARP Reply** | Layer 2 **unicast** directly back to the requester: "IP X is at MAC Y." |
| **ARP Cache (Table)** | Short-lived OS table mapping `IP -> MAC` (entries typically expire in 60s–20m). |
| **Gratuitous ARP (GARP)** | Unsolicited ARP announcement for a host's *own* IP—used for duplicate IP detection (DAD) and updating switch/host caches during HA failover (e.g., VRRP/keepalived). |
| **Proxy ARP** | Router answering ARP requests on behalf of another network (rarely needed today; mostly legacy). |
| **ARP Spoofing (Poisoning)** | Sending forged ARP replies to associate an attacker's MAC with the gateway's IP (defended by **Dynamic ARP Inspection — DAI**). |

## 6. Worked Example / Numerical
**Problem:** Host A (`10.0.1.10/24`, MAC `AA:AA:AA:AA:AA:AA`) wants to send an HTTP request to:
1. Local server `10.0.1.25` (MAC `BB:BB:BB:BB:BB:BB`)
2. External server `93.184.216.34` via Default Gateway `10.0.1.1` (MAC `GG:GG:GG:GG:GG:GG`)

For each case, state: (a) Which IP is queried in the ARP Request? (b) What are the `Src/Dst MAC` and `Src/Dst IP` in the resulting HTTP packet?

**Solution:**
1. **Target `10.0.1.25` (Same `/24` subnet):**
   - (a) ARP Request asks: *"Who has `10.0.1.25`?"*
   - (b) Frame: `Src MAC = AA:...`, `Dst MAC = BB:...` | Packet: `Src IP = 10.0.1.10`, `Dst IP = 10.0.1.25`.
2. **Target `93.184.216.34` (Remote subnet):**
   - (a) ARP Request asks: *"Who has `10.0.1.1`?"* (the Default Gateway).
   - (b) Frame: `Src MAC = AA:...`, `Dst MAC = GG:...` | Packet: `Src IP = 10.0.1.10`, `Dst IP = 93.184.216.34`.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantage | Disadvantage / Trade-Off |
| :--- | :--- | :--- |
| **Broadcast ARP** | Zero configuration; works automatically on any Ethernet LAN. | Broadcast traffic scales poorly on huge flat L2 domains (thousands of hosts); stateless ARP has no built-in authentication (vulnerable to spoofing without DAI). |
| **ARP Cache** | Avoids repeating broadcasts on every packet. | Stale cache entries can briefly black-hole traffic after a NIC swap or VIP failover unless Gratuitous ARP is sent. |

## 8. Comparison Table
| Feature | ARP (IPv4) | NDP (IPv6, RFC 4861) | RARP / DHCP |
| :--- | :--- | :--- | :--- |
| **Purpose** | IP -> MAC resolution | IPv6 -> MAC + Router Discovery + SLAAC | MAC -> IP assignment |
| **Encapsulation** | Directly in Ethernet (`0x0806`) | ICMPv6 inside IPv6 (Types 135/136) | UDP/IP (`67`/`68`) |
| **Request Addressing** | L2 Broadcast (`FF:FF:FF:FF:FF:FF`) | Solicited-Node Multicast (`33:33:FF:...`) | L2 Broadcast (DHCP Discover) |
| **Security Extensions** | DAI on switches | SEND (RFC 3971) / RA Guard | DHCP Snooping |

## 9. Real-World Usage
- **Inspecting ARP:** Run `arp -a` (Windows/macOS) or `ip neigh show` (Linux) to view cached IP-to-MAC mappings.
- **High Availability (VRRP / Keepalived):** When a backup load balancer takes over a floating Virtual IP (VIP), it immediately blasts a **Gratuitous ARP** so upstream switches and hosts update `VIP -> Backup MAC` in milliseconds.
- **Enterprise Switch Security:** Switches combine **DHCP Snooping** (building a trusted `IP-MAC-Port` binding table) with **Dynamic ARP Inspection (DAI)** to drop forged ARP replies.

## 10. Common Misconceptions
1. **"ARP runs on top of IP or UDP."**
   - *Correction:* ARP sits directly inside an Ethernet frame (`EtherType 0x0806`) with **no IP header**—which is why it is often called Layer 2.5.
2. **"ARP requests cross routers to find remote MAC addresses."**
   - *Correction:* ARP uses L2 broadcasts, which **never** cross Layer 3 routers. For remote IPs, a host ARPs only for its local **default gateway**.
3. **"IPv6 uses ARP."**
   - *Correction:* IPv6 completely replaced ARP with **NDP (Neighbor Discovery Protocol)** using ICMPv6 Solicited-Node Multicast, eliminating L2 broadcast storms from address resolution.

## 11. Quick Revision
- **ARP** maps **IPv4 -> MAC** on the **local subnet** (`EtherType 0x0806`, no IP header).
- **ARP Request** = Broadcast (`FF:FF:FF:FF:FF:FF`); **ARP Reply** = Unicast.
- For remote IPs, hosts ARP for the **Default Gateway's** MAC, keeping `Dst IP = remote server`.
- **Gratuitous ARP:** Announces own IP for duplicate detection and HA failover.
- **IPv6** uses **NDP** (ICMPv6 multicast), not ARP.
- **1-Minute Spoken Interview Answer:** "ARP, or Address Resolution Protocol, bridges Layer 3 and Layer 2 by resolving a known IPv4 address on the local subnet into its 48-bit MAC address. When a host misses in its ARP cache, it sends a Layer 2 broadcast ARP Request asking who owns that IP, and the owner responds with a unicast ARP Reply. Crucially, ARP never crosses routers—if the destination IP is on a remote network, the host ARPs for its default gateway's MAC address instead, while keeping the remote server's IP in the Layer 3 header. In IPv6, ARP is replaced by Neighbor Discovery Protocol over ICMPv6 multicast."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through what happens when Host A pings an IP on the same subnet vs on the Internet, assuming an empty ARP cache.</summary>

- **Concise Answer (2–5 sentences):** On the same subnet, Host A broadcasts an ARP Request for the target's IP, receives a unicast ARP Reply with the target's MAC, caches it, and sends the ICMP Echo Request. For an Internet IP (e.g., `1.1.1.1`), Host A sees it is off-subnet, looks up its default gateway IP, broadcasts an ARP Request for the *gateway's* MAC, and sends the packet with `Dst MAC = Gateway` and `Dst IP = 1.1.1.1`.
- **Go Deeper:** Notice that the router then repeats this ARP process on the next link toward `1.1.1.1` if its own ARP cache doesn't already have the next-hop router's MAC.
- **Likely Follow-Up:** *What if the ARP Request gets no reply?* After a few retries, the host drops the packet and returns "Destination Host Unreachable."
- **Common Trap:** Saying Host A broadcasts an ARP Request for `1.1.1.1` across the Internet.
</details>

<details>
<summary>2. [Basic] Is an ARP Request broadcast or unicast? What about an ARP Reply?</summary>

- **Concise Answer (2–5 sentences):** An ARP Request is a **Layer 2 broadcast** (`FF:FF:FF:FF:FF:FF`) because the sender does not yet know the target's MAC address. An ARP Reply is a **Layer 2 unicast** sent directly back to the requester's MAC address (which was included inside the ARP Request).
- **Go Deeper:** Every host on the VLAN receives the ARP Request, inspects the Target IP, and—bonus—often updates its own ARP cache with the requester's `(Sender IP, Sender MAC)`!
- **Likely Follow-Up:** *Why isn't the ARP Reply also broadcast?* Only the requester needs it (except in Gratuitous ARP, which is broadcast to update everyone).
- **Common Trap:** Saying both Request and Reply are broadcast.
</details>

<details>
<summary>3. [Basic] Which OSI layer does ARP belong to?</summary>

- **Concise Answer (2–5 sentences):** ARP sits at the boundary between Layer 2 and Layer 3 (often called Layer 2.5). It carries Layer 3 IPv4 addresses inside its payload to support IP routing, yet it is encapsulated directly in a Layer 2 Ethernet frame (`EtherType 0x0806`) with no IP header.
- **Go Deeper:** In the 4-layer TCP/IP model (RFC 1122), ARP belongs to the **Link Layer**.
- **Likely Follow-Up:** *Does an ARP packet have a TTL?* No, because it has no IP header.
- **Common Trap:** Claiming ARP runs over UDP or ICMP.
</details>

<details>
<summary>4. [Intermediate] What is Gratuitous ARP (GARP), and when is it used?</summary>

- **Concise Answer (2–5 sentences):** Gratuitous ARP is an ARP Request (or Reply) where the Sender IP and Target IP are both set to the **sender's own IP address**, broadcast to `FF:FF:FF:FF:FF:FF`. It serves two purposes: detecting IP conflicts when an interface comes up, and forcing neighbors and switches to update their ARP/CAM tables immediately after a MAC change or HA failover.
- **Go Deeper:** In VRRP or Keepalived active-passive failover, the new master sends GARP frames so traffic for the Virtual IP shifts within milliseconds without waiting for 5-minute ARP cache timeouts.
- **Likely Follow-Up:** *What happens if another host replies to your GARP during boot?* You have an IP address conflict on the LAN.
- **Common Trap:** Thinking Gratuitous ARP is a response to someone else's ARP Request.
</details>

<details>
<summary>5. [Intermediate] Explain ARP Spoofing (Poisoning) conceptually and how switches defend against it.</summary>

- **Concise Answer (2–5 sentences):** Because ARP is stateless and unauthenticated, a host on the LAN can send forged ARP Replies claiming that the default gateway's IP maps to the host's MAC, intercepting traffic (Man-in-the-Middle). Enterprise switches prevent this using **Dynamic ARP Inspection (DAI)** paired with **DHCP Snooping**, dropping any ARP packet whose `(IP, MAC, Port)` violates the trusted DHCP binding table.
- **Go Deeper:** Static ARP entries (`arp -s`) also prevent poisoning on small critical links, though they don't scale to large dynamic LANs.
- **Likely Follow-Up:** *Why does DAI require DHCP Snooping?* DHCP Snooping builds the authoritative map of which IP was legitimately leased to which MAC and switch port.
- **Common Trap:** Assuming TLS/HTTPS doesn't matter against ARP spoofing (TLS still protects payload confidentiality/integrity even if L2 traffic is redirected, though availability/DoS is still impacted).
</details>

<details>
<summary>6. [Intermediate] How does IPv6 Neighbor Discovery Protocol (NDP) improve on IPv4 ARP?</summary>

- **Concise Answer (2–5 sentences):** Instead of flooding an L2 broadcast to every host on the subnet, NDP sends an ICMPv6 Neighbor Solicitation to a **Solicited-Node Multicast** address derived from the target IPv6's last 24 bits. Switches with MLD snooping (and NIC hardware filters) deliver that packet only to the tiny subset of hosts matching those 24 bits, slashing broadcast wakeups and noise.
- **Go Deeper:** NDP also unifies Duplicate Address Detection (DAD), Router Discovery, and SLAAC autoconfiguration into one ICMPv6 framework.
- **Likely Follow-Up:** *What multicast MAC prefix does IPv6 NDP use?* `33:33:FF:xx:xx:xx`.
- **Common Trap:** Saying IPv6 still uses broadcast for address resolution; IPv6 has **no** broadcast address at all!
</details>

<details>
<summary>7. [Advanced] Why do large cloud providers (like AWS/GCP) or large campus Wi-Fi controllers use Proxy ARP or ARP suppression?</summary>

- **Concise Answer (2–5 sentences):** On a `/16` Wi-Fi subnet with 10,000 clients, L2 broadcast ARP traffic would saturate scarce wireless airtime and drain mobile batteries. Wireless controllers and VXLAN EVPN leaf switches intercept ARP Requests locally using a distributed IP-to-MAC cache (**ARP Suppression / Proxy ARP**) and reply directly via unicast without flooding the fabric or air.
- **Go Deeper:** In BGP EVPN, Type-2 routes advertise `(MAC, IP)` bindings across the L3 underlay so every ToR leaf switch knows remote VM IPs without ever flooding ARP across the data center!
- **Likely Follow-Up:** *What is the downside of Proxy ARP on traditional routers?* It hides subnet misconfigurations and can bloat host ARP tables with thousands of remote IPs.
- **Common Trap:** Thinking Proxy ARP is only for broken legacy hosts without default gateways.
</details>

<details>
<summary>8. [Basic] Why must ARP operate at the boundary between Layer 2 and Layer 3 rather than using IP packets?</summary>

- **Concise Answer (2–5 sentences):** To send an IP packet over Ethernet, the sender needs the destination's (or next-hop gateway's) 48-bit MAC address first—otherwise it cannot build the Layer 2 Ethernet header. Because the sender does not yet have a Layer 2 destination MAC, ARP encapsulates its request directly inside an Ethernet broadcast frame (`EtherType 0x0806`) rather than an IP packet.
- **Go Deeper:** The ARP packet still carries Layer 3 protocol addresses (`Sender IP`, `Target IP`) inside its payload so the target host recognizes that it is being asked.
- **Likely Follow-Up:** *Is ARP routable across different subnets?* No—ARP relies on Layer 2 broadcast (`ff:ff:ff:ff:ff:ff`), which routers do not forward across subnet boundaries.
- **Common Trap:** Thinking ARP uses UDP or ICMP; ARP sits directly inside Ethernet frames (`0x0806`) without an IP header.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Host X (`172.16.5.20/24`) sends a packet to `172.16.6.20`. Its default gateway is `172.16.5.1`. What IP address does Host X put in its ARP Request?
   - **Solution:** **`172.16.5.1`** (the default gateway, because `172.16.6.20` is on a different `/24` subnet).

2. **Problem:** Look at an ARP packet captured on the wire: `Sender MAC = 00:11:22:33:44:55`, `Sender IP = 10.0.0.1`, `Target MAC = 00:00:00:00:00:00`, `Target IP = 10.0.0.1`. What kind of ARP packet is this?
   - **Solution:** A **Gratuitous ARP (GARP)** announcing/checking `10.0.0.1`.

## 14. Further Reading
- [RFC 826 — An Ethernet Address Resolution Protocol (ARP)](https://datatracker.ietf.org/doc/html/rfc826)
- [RFC 4861 — Neighbor Discovery for IP version 6 (NDP)](https://datatracker.ietf.org/doc/html/rfc4861)

---
**Navigation:** [Previous: VLANs and STP](./06-vlan-and-stp.md) | [Module Index](./README.md) | Next: —
