# Designing an Office Network

> **Summary:** Designing a resilient enterprise/office network combines hierarchical switching, VLAN segmentation, CIDR/VLSM IP planning, DHCP/DNS services, dual-ISP redundancy with NAT/firewalling, and 802.11 Wi-Fi channel/AP planning.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [VLAN/STP](../01-physical-and-data-link/README.md), [Subnetting/VLSM/DHCP](../02-network-layer/README.md), [Wi-Fi Basics](../06-modern-networking/00-wifi-and-cellular-basics.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Office network design** is an end-to-end architecture exercise that integrates Layer-1/2 cabling and switches, **VLAN segmentation** (Corporate, Guest, VoIP, IoT/Printers), **VLSM IPv4 subnetting**, **DHCP/DNS**, **redundant ISP uplinks + stateful firewall/NAT**, and **multi-AP Wi-Fi** so employees get fast, secure, fault-tolerant connectivity.

---

## 2. Why It Exists
Plugging 200 laptops, IP phones, printers, and guest devices into one flat consumer router/switch causes broadcast storms, IP exhaustion, zero lateral isolation (a compromised guest laptop can scan internal printers/servers), Wi-Fi co-channel interference, and complete business downtime if one switch or ISP fails.

---

## 3. Intuition & Analogy
Think of designing an office building: you don't put every employee, visitor, and server in one giant open warehouse with a single unlocked front door. You create separate badge-controlled zones (**VLANs**), size each room for its team (**VLSM**), install a receptionist/directory (**DHCP/DNS**), build two independent street exits (**dual ISPs**), and place Wi-Fi speakers evenly so everyone hears clearly without shouting over each other (**channel planning**).

---

## 4. How It Works

### Reference 200-User Office Topology
```mermaid
flowchart TB
    ISP1["ISP 1 (Primary Fiber)"] --> FW["HA Firewall Pair (NAT + IPSec VPN + Inter-VLAN ACLs)"]
    ISP2["ISP 2 (Backup Broadband/5G)"] --> FW
    FW -->|"802.1Q Trunk"| Core["Core L3 Switch Stack (SVIs + DHCP Relay)"]
    Core -->|"Trunk (PoE+)"| Acc1["Access Switch 1 (Floor 1)"]
    Core -->|"Trunk (PoE+)"| Acc2["Access Switch 2 (Floor 2)"]
    Acc1 --> AP1["Wi-Fi 6 APs (Corp + Guest SSIDs)"]
    Acc1 --> PC1["Wired Workstations & VoIP Phones"]
    Acc2 --> AP2["Wi-Fi 6 APs"]
    Acc2 --> Prn["Printers / IoT"]
```

### Design Checklist (6 Steps)
1. **Requirements Gathering:** Count wired ports, wireless devices, PoE+ power budget (for APs, IP phones, cameras), bandwidth needs, and uptime SLA (single vs. dual ISP).
2. **VLAN Segmentation:** Separate broadcast domains and security zones:
   - VLAN 10: Corporate Wired/Wi-Fi (802.1X auth)
   - VLAN 20: VoIP Phones (QoS priority)
   - VLAN 30: Guest Wi-Fi (isolated, Internet-only, rate-limited)
   - VLAN 40: Printers / IoT / Cameras (no outbound Internet unless needed)
   - VLAN 99: Network Management (switches/APs only)
3. **IP Addressing (VLSM):** Allocate contiguous private subnets (`10.10.0.0/16`) sized to each VLAN with growth headroom.
4. **Switching & Redundancy:** Use **LACP (802.3ad)** link aggregation between Core and Access switches, **RSTP** for loop prevention, and **PoE+** switches for APs/phones.
5. **Core Services:** Redundant **DHCP** (with `ip helper-address` / DHCP relay on the L3 core switch for each VLAN) and internal **DNS** (plus split-horizon or DoT/DoH).
6. **Edge Security & Wi-Fi:** HA stateful firewall at the perimeter with dual-ISP failover (SD-WAN or BGP/SLA tracking); Wi-Fi 6 APs on 5 GHz (non-overlapping 40/80 MHz channels) and 2.4 GHz (channels 1, 6, 11 only) at low-to-medium TX power for clean roaming.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **VLAN (IEEE 802.1Q)** | Virtual LAN; logically segments a switch into isolated Layer-2 broadcast domains using 4-byte frame tags. |
| **SVI (Switched Virtual Interface)** | Layer-3 virtual gateway interface on a Core L3 switch routing traffic between VLANs. |
| **PoE+ (802.3at)** | Power over Ethernet (up to 30 W per port), powering Wi-Fi APs and VoIP phones over Cat6/Cat6a cables. |
| **LACP (802.3ad)** | Link Aggregation Control Protocol; bundles multiple physical switch uplinks into one logical higher-bandwidth, redundant link. |
| **DHCP Relay (`ip helper-address`)** | Forwards broadcast DHCP `DISCOVER` packets from client VLANs as unicast to a central DHCP server. |
| **802.1X** | Port-based Network Access Control authenticating devices/users via RADIUS before granting LAN/Wi-Fi access. |

---

## 6. Worked Example / Numerical

**Problem:** Design a VLSM IPv4 addressing plan out of `10.10.0.0/21` (`10.10.0.0` – `10.10.7.255`, 2,048 total IPs) for an office with:
- **VLAN 10 (Corporate):** 400 hosts
- **VLAN 20 (Guest Wi-Fi):** 200 hosts
- **VLAN 30 (VoIP):** 120 hosts
- **VLAN 40 (IoT/Printers):** 50 hosts
- **VLAN 99 (Management):** 20 hosts

**Solution (allocate largest subnet first!):**
1. **VLAN 10 (400 hosts):** Needs $2^9 - 2 = 510$ usable -> **`/23`** (`255.255.254.0`).
   - Range: `10.10.0.0/23` (`10.10.0.1` – `10.10.1.254`, GW `.1`).
2. **VLAN 20 (200 hosts):** Needs $2^8 - 2 = 254$ usable -> **`/24`** (`255.255.255.0`).
   - Range: `10.10.2.0/24` (`10.10.2.1` – `10.10.2.254`, GW `.1`).
3. **VLAN 30 (120 hosts):** Needs $2^7 - 2 = 126$ usable -> **`/25`** (`255.255.255.128`).
   - Range: `10.10.3.0/25` (`10.10.3.1` – `10.10.3.126`, GW `.1`).
4. **VLAN 40 (50 hosts):** Needs $2^6 - 2 = 62$ usable -> **`/26`** (`255.255.255.192`).
   - Range: `10.10.3.128/26` (`10.10.3.129` – `10.10.3.190`, GW `.129`).
5. **VLAN 99 (20 hosts):** Needs $2^5 - 2 = 30$ usable -> **`/27`** (`255.255.255.224`).
   - Range: `10.10.3.192/27` (`10.10.3.193` – `10.10.3.222`, GW `.193`).
6. **Remaining Space:** `10.10.3.224/27` plus `10.10.4.0/22` (1,024 IPs) remain unallocated for future floor expansion!

---

## 7. Advantages, Disadvantages & Trade-Offs

| Design Choice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Inter-VLAN Routing at Core L3 Switch vs. Firewall** | Core L3 switch routes internal VLANs at wire speed (10+ Gbps). | Firewall-on-a-stick inspects *all* east-west inter-VLAN traffic with IPS/ACLs, improving security at the cost of firewall throughput. |
| **Single Flat `/22` vs. Multiple VLANs** | Zero routing/ACL configuration. | Broadcast storms, no guest/IoT isolation, impossible to apply per-group QoS (VoIP). |
| **Dual ISP (Active/Passive vs. SD-WAN Active/Active)** | Survives fiber cuts. | Requires extra circuit cost; Active/Active needs SD-WAN or BGP to avoid asymmetric NAT breaks. |

---

## 8. Comparison Table

| Layer / Component | Small Office (< 30 users) | Mid-Size Office (200 users) | Enterprise Campus (2,000+ users) |
| :--- | :--- | :--- | :--- |
| **Topology** | Flat / 2 VLANs (Corp + Guest) | Collapsed Core + Access Switches | 3-Tier (Core, Distribution, Access) or Spine-Leaf |
| **Redundancy** | Single firewall + optional LTE backup | HA Firewall + Stacked Core + Dual ISP | Dual-homed BGP, redundant distribution/core |
| **Wi-Fi** | 1–2 standalone APs | Controller/Cloud-managed Wi-Fi 6 APs | High-density Wi-Fi 6/6E + 802.1X RADIUS |
| **Cabling** | Cat6 | Cat6a (10G uplinks / PoE+) | Fiber (SMF/MMF) uplinks + Cat6a horizontal |

---

## 9. Real-World Usage
- **Modern Cloud-Managed Offices:** Many startups deploy cloud-managed switches, APs, and SD-WAN firewalls (e.g., Meraki, Ubiquiti UniFi, Aruba Central) with Zero-Touch Provisioning, 802.1X tied to Okta/Entra ID, and WireGuard/IPsec VPNs to cloud VPCs.
- **Guest Captive Portal & Client Isolation:** Guest VLANs enable **AP Client Isolation** so two guests in the same lobby cannot even ping each other at Layer 2.

---

## 10. Common Misconceptions
1. **"VLANs alone block traffic between subnets."** False. If a Core L3 switch has SVIs for VLAN 10 and VLAN 30 with no ACLs, it will happily route traffic between them! You *must* enforce ACLs or firewall rules (e.g., denying VLAN 30 Guest -> `10.0.0.0/8`).
2. **"Turning Wi-Fi APs to maximum transmit power gives better coverage."** False. Cranking AP power to 100% causes **sticky clients** (laptops clinging to a distant AP) and severe co-channel interference, while the laptop's weak radio still can't shout back to the AP. Lower TX power + more APs gives better roaming and capacity.
3. **"Each VLAN needs its own physical DHCP server."** False. One central HA DHCP server pair serves all VLANs via **DHCP Relay** (`ip helper-address`) on the Layer-3 gateway.

---

## 11. Quick Revision
- Segment every office into **VLANs** (Corp, VoIP, Guest, IoT, Management) and enforce **firewall/ACL** boundaries between them.
- Always allocate **VLSM** subnets from **largest to smallest** to avoid fragmentation.
- Use **DHCP Relay** on L3 gateways so one central DHCP server serves all VLANs.
- Use **LACP (802.3ad)** + **RSTP** + **HA Firewalls** + **Dual ISPs** to eliminate single points of failure.
- In Wi-Fi, use **2.4 GHz channels 1, 6, 11** only, rely on **5/6 GHz** for capacity, and tune TX power for clean roaming.
- **1-Minute Spoken Interview Answer:** "To design an office network, I start by sizing user counts, PoE needs, and uptime requirements. I segment traffic into separate VLANs—Corporate, VoIP, Guest, IoT, and Management—and allocate non-overlapping VLSM subnets from largest to smallest with room for growth. Access switches with PoE+ connect to a redundant L3 core switch stack via LACP trunks, with RSTP preventing loops and DHCP relay pointing to central DHCP/DNS servers. At the edge, an HA firewall pair connects to dual ISPs for failover, enforcing NAT and strict ACLs so Guest and IoT VLANs can't reach internal corporate subnets. Finally, I deploy Wi-Fi 6 APs with non-overlapping channels and moderate transmit power for clean roaming."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why should Guest Wi-Fi and IoT printers be on separate VLANs from Corporate laptops?</summary>

- **Concise Answer (2–5 sentences):** Guest devices are untrusted and unmanaged, and IoT devices (printers, cameras, smart TVs) rarely receive timely security patches. Placing them on separate VLANs with firewall/ACL rules prevents them from scanning or pivoting to internal corporate servers and laptops, while also containing broadcast traffic.
- **Go Deeper:** On Guest Wi-Fi, enable **L2 client isolation** so guests cannot attack each other either, and apply bandwidth rate-limiting so guests don't saturate the office WAN.
- **Likely Follow-Up:** If Corporate laptops need to print to VLAN 40 printers, how do you allow it safely? (Allow only specific print ports like TCP 9100/631 from VLAN 10 -> specific printer IPs in VLAN 40, while blocking VLAN 40 from initiating connections to VLAN 10.)
- **Common Trap:** Creating a Guest VLAN on the switch without adding a firewall rule blocking `Guest -> RFC 1918` internal networks.
</details>

<details>
<summary>2. [Basic] How does a single DHCP server assign IPs to devices in 5 different VLANs?</summary>

- **Concise Answer (2–5 sentences):** Because DHCP `DISCOVER` is a Layer-2 broadcast that cannot cross routers, the Layer-3 gateway (SVI or firewall) on each VLAN is configured with a **DHCP Relay** (`ip helper-address <DHCP-server-IP>`). The gateway wraps the broadcast into a unicast packet containing its own gateway IP (`giaddr`), and the DHCP server uses `giaddr` to pick the matching subnet pool.
- **Go Deeper:** DHCP Relay uses UDP port 67/68 and preserves the client's MAC address so leases remain consistent.
- **Likely Follow-Up:** What if the DHCP server goes down? (Existing devices keep working until their lease expires—typically 8–24 hours—so production offices run two DHCP servers in failover mode.)
- **Common Trap:** Thinking DHCP broadcasts automatically cross VLAN trunks to reach a server on another subnet.
</details>

<details>
<summary>3. [Intermediate] Why must VLSM subnets be allocated from largest to smallest?</summary>

- **Concise Answer (2–5 sentences):** CIDR subnets must align on power-of-two boundaries (e.g., a `/24` must start at `.0`, a `/25` at `.0` or `.128`). Allocating smaller subnets first can leave fragmented gaps that don't align cleanly on larger power-of-two boundaries, wasting IP space or causing accidental overlap.
- **Go Deeper:** For example, placing a `/26` at `10.0.0.0/26` prevents placing a `/24` at `10.0.0.0/24`—the next valid `/24` must start at `10.0.1.0/24`, stranding 192 addresses (`10.0.0.64`–`.255`) unless filled with smaller blocks.
- **Likely Follow-Up:** Why leave unallocated blocks between major tiers? (For future growth without renumbering!)
- **Common Trap:** Starting a `/24` at an arbitrary offset like `10.10.0.64/24` (invalid CIDR alignment).
</details>

<details>
<summary>4. [Intermediate] What is the difference between a Voice VLAN (VoIP) and a Data VLAN on a desk switch port?</summary>

- **Concise Answer (2–5 sentences):** An IP desk phone typically sits between the wall jack and the employee's PC (acting as a 2-port mini-switch). The switch port is configured with an untagged **Access VLAN** for the PC and a tagged **Voice VLAN** for the phone (discovered via LLDP-MED/CDP), allowing the switch to apply strict **QoS priority** (DSCP EF) to voice packets while isolating phone traffic from PC malware.
- **Go Deeper:** Voice traffic is highly sensitive to jitter (> 30 ms) and packet loss (> 1%), so QoS priority queuing ensures large file downloads on the PC don't cause choppy calls.
- **Likely Follow-Up:** Why does the switch still use PoE+ on that port? (To power the IP phone even during a local desk power strip outage.)
- **Common Trap:** Plugging PCs and phones into the same untagged VLAN and wondering why calls stutter during big downloads.
</details>

<details>
<summary>5. [Intermediate] Compare LACP (link aggregation) vs. RSTP (Spanning Tree) when connecting Access Switches to Core Switches.</summary>

- **Concise Answer (2–5 sentences):** **RSTP** prevents Layer-2 loops by *blocking* redundant links—meaning a second uplink sits idle until a failure occurs. **LACP (802.3ad)** bundles 2+ physical links into one logical link so *all* links forward traffic simultaneously (doubling bandwidth and providing sub-second failover) while RSTP treats the bundle as a single loop-free port.
- **Go Deeper:** Using **MLAG / VPC / StackWise**, you can even bundle two uplinks from one Access Switch to *two different* physical Core Switches for chassis-level redundancy without RSTP blocking either link.
- **Likely Follow-Up:** Does LACP double the speed of a single TCP flow? (No—LACP hashes flows per-flow based on src/dst IP/MAC/port to prevent out-of-order packets, so a single TCP stream stays on one physical link while multiple streams spread across all links.)
- **Common Trap:** Plugging two cables between switches without LACP or STP—causing an instant broadcast storm that brings down the entire LAN.
</details>

<details>
<summary>6. [Intermediate] How do you design Wi-Fi AP placement and channels for a 200-person open office?</summary>

- **Concise Answer (2–5 sentences):** Conduct a site survey (aiming for ~-65 dBm coverage overlap of 15–20% between APs) and place APs for *capacity* (~25–35 active devices per AP), not just range. Use 5 GHz (40 MHz or 80 MHz channels) as the primary band with non-overlapping channels across neighboring APs, disable low legacy data rates (e.g., 1/2/5.5 Mbps), and turn 2.4 GHz TX power down (using only channels 1, 6, 11) to avoid co-channel interference.
- **Go Deeper:** Disabling legacy 802.11b rates shrinks cell sizes and prevents far-away clients from hogging airtime with slow management/beacon frames.
- **Likely Follow-Up:** What is band steering? (Encouraging dual-band clients to connect to 5/6 GHz instead of congested 2.4 GHz.)
- **Common Trap:** Using 80/160 MHz wide channels everywhere in a dense office—there aren't enough non-overlapping 80 MHz channels in 5 GHz, causing severe adjacent/co-channel interference.
</details>

<details>
<summary>7. [Advanced] How do you handle dual-ISP failover without owning your own BGP Autonomous System (AS) and PI IP space?</summary>

- **Concise Answer (2–5 sentences):** Most offices use two separate ISP circuits with different provider-assigned public IPs and no BGP. An **SD-WAN / dual-WAN firewall** monitors both circuits with health probes (SLA tracking) and routes outbound traffic over ISP 1 (or load-balances flows), failing over to ISP 2 in seconds by performing **NAT** to ISP 2's public IP.
- **Go Deeper:** For *inbound* services (like a site-to-site VPN), SD-WAN builds dual tunnels (one per ISP) or uses low-TTL dynamic DNS failover; unlike BGP with your own `/24`, existing TCP sessions over ISP 1's NAT IP will reset on failover.
- **Likely Follow-Up:** When *would* an office run BGP with dual ISPs? (When it owns a `/24` IPv4 block and an ASN, needing seamless inbound IP persistence across ISP failures.)
- **Common Trap:** Assuming two consumer ISPs automatically load-balance a single TCP session or keep the same public IP during failover.
</details>

<details>
<summary>8. [Advanced] Why do modern enterprise offices increasingly adopt Zero Trust / SASE instead of relying purely on perimeter VLANs?</summary>

- **Concise Answer (2–5 sentences):** With hybrid remote work and SaaS apps, most traffic no longer sits inside the office perimeter, and traditional VLANs still allow broad lateral movement inside the Corporate VLAN. Zero Trust / SASE authenticates every user and device posture (802.1X + MDM + MFA) per application/session—treating the office Wi-Fi as untrusted just like a coffee shop—and routes cloud traffic through cloud-delivered SSE/SWG proxies.
- **Go Deeper:** Even with Zero Trust, VLANs and port security remain valuable defense-in-depth to contain Layer-2 attacks (ARP spoofing, rogue DHCP) via DHCP Snooping and Dynamic ARP Inspection (DAI).
- **Likely Follow-Up:** What are DHCP Snooping and DAI? (Switch security features that block rogue DHCP servers and drop spoofed ARP replies using the trusted DHCP binding table.)
- **Common Trap:** Thinking Zero Trust eliminates the need for basic L2 switch hygiene like VLANs and DHCP Snooping.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You are given `192.168.0.0/22` (1,024 IPs). Allocate VLSM subnets for:
- Eng (`180` hosts)
- Sales (`100` hosts)
- Guest (`60` hosts)
- Mgmt (`14` hosts)
- **Solution:**
  - Eng (180 -> `/24`, 254 usable): `192.168.0.0/24`
  - Sales (100 -> `/25`, 126 usable): `192.168.1.0/25`
  - Guest (60 -> `/26`, 62 usable): `192.168.1.128/26`
  - Mgmt (14 -> `/28`, 14 usable — or `/27` for growth): `192.168.1.192/28` (or `/27` `192.168.1.192/27`). `192.168.2.0/23` remains free.

**Problem 2:** An office has 24 PoE+ devices (16 IP phones at 7 W each, 8 Wi-Fi 6 APs at 22 W each). What minimum PoE power budget must the access switch have?
- **Solution:** $(16 \times 7\text{ W}) + (8 \times 22\text{ W}) = 112 + 176 = \mathbf{288\text{ W}}$ minimum (choose at least a **370 W** or **740 W** PoE+ switch to allow headroom).

---

## 14. Further Reading
- [Cisco — Campus LAN and Wireless LAN Design Guide](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/campover.html)
- [IEEE 802.1Q — Virtual LANs](https://standards.ieee.org/)
- [RFC 1918 — Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)

---
**Navigation:** [Previous: Troubleshooting Connectivity Concepts](./02-troubleshooting-connectivity-concepts.md) | [Module Index](./README.md) | Next: —
