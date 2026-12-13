# Ethernet and Switching

> **Summary:** Ethernet (IEEE 802.3) defines the standard Layer 2 frame format and 48-bit MAC addressing, while Ethernet switches self-learn MAC-to-port mappings in hardware CAM tables to forward frames at wire speed.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Network Devices](../00-foundations/06-network-devices.md), [MAC and Multiple Access](./04-mac-and-multiple-access.md) |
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
**Ethernet (IEEE 802.3)** is the dominant wired Layer 2 LAN technology. It uses:
- **48-bit MAC Addresses** (6 bytes, e.g., `00:1A:2B:3C:4D:5E`): First 24 bits = **OUI** (Organizationally Unique Identifier assigned to the NIC vendor); last 24 bits = vendor-assigned NIC identifier.
- **Ethernet II Frame Format:** Preamble (7 B) + SFD (1 B) | Destination MAC (6 B) | Source MAC (6 B) | EtherType (2 B) | Payload (46–1500 B) | FCS / CRC-32 (4 B), followed by a 12-byte Interframe Gap (IFG).
- **Ethernet Switch:** A plug-and-play Layer 2 device that builds a **MAC Address Table (CAM table)** dynamically and forwards frames per port in full-duplex.

## 2. Why It Exists
Manually configuring static forwarding tables on every switch port for thousands of laptops and servers is impossible. Self-learning Ethernet switching exists to provide:
1. **Zero-configuration plug-and-play:** Plug in a laptop and the switch automatically learns its port from its first frame.
2. **Full-duplex dedicated bandwidth:** Every port gets 100% of its link speed simultaneously in both directions with zero collisions.
3. **Wire-speed hardware forwarding:** Content-Addressable Memory (CAM) resolves 48-bit MAC lookups in a single clock cycle.

## 3. Intuition & Analogy
An Ethernet switch is like an **intelligent hotel concierge** with a whiteboard:
- Initially, the whiteboard is blank. When Guest Alice (`MAC A`) walks out of Room 3 (`Port 3`) to send a letter to Bob (`MAC B`), the concierge writes: *"Alice is in Room 3."*
- Not knowing where Bob is yet, the concierge copies the letter to every other room (**flooding**).
- When Bob replies from Room 7 (`Port 7`), the concierge writes: *"Bob is in Room 7"* and delivers it straight to Room 3 (**unicast forwarding**). Future letters between Alice and Bob go directly between Room 3 and Room 7 without bothering anyone else.

## 4. How It Works
```text
+------------+-----+---------+---------+-----------+-----------------+-----+
| Preamble   | SFD | Dst MAC | Src MAC | EtherType | Payload (L3)    | FCS |
| 7 Bytes    | 1 B | 6 Bytes | 6 Bytes | 2 Bytes   | 46 – 1500 Bytes | 4 B |
+------------+-----+---------+---------+-----------+-----------------+-----+
|<-- L1 Wire Sync -->|<- 14-Byte Header ---------->|                 |<-4B-|
```

```mermaid
flowchart TD
    In["Frame Arrives on Port P<br/>(Src MAC = S, Dst MAC = D)"] --> Learn["Learn: CAM[S] = Port P<br/>(Reset 300s aging timer)"]
    Learn --> Check{"Is D Broadcast<br/>(FF:FF:FF:FF:FF:FF)<br/>or Unknown in CAM?"}
    Check -->|"Yes"| Flood["Flood out ALL ports in same VLAN<br/>EXCEPT Port P"]
    Check -->|"No (Known Port Q)"| Same{"Is Q == P?"}
    Same -->|"Yes"| Filter["Filter / Drop<br/>(Same segment)"]
    Same -->|"No"| Fwd["Unicast Forward<br/>out Port Q only"]
```

### Switch Forwarding Modes
- **Store-and-Forward (Standard):** Buffers the entire frame, checks the 4-byte **FCS (CRC-32)**, drops corrupted frames, then forwards.
- **Cut-Through:** Starts forwarding immediately after reading the 6-byte Destination MAC (sub-microsecond latency, used in HFT/AI fabrics, but cannot drop CRC-corrupted frames).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MAC Address** | 48-bit burned-in hardware address (L2) used for local link delivery (`FF:FF:FF:FF:FF:FF` = broadcast). |
| **OUI** | First 24 bits of a MAC address identifying the manufacturer (e.g., Intel, Apple, Cisco). |
| **CAM Table** | Content-Addressable Memory inside a switch mapping `(MAC Address, VLAN) -> Port`. |
| **Flooding** | Forwarding a frame out all ports in a VLAN except the ingress port (for broadcast, multicast, or unknown unicast). |
| **Store-and-Forward vs Cut-Through** | Buffering full frame + verifying CRC vs forwarding immediately after reading Dst MAC. |
| **Jumbo Frame** | Non-standard Ethernet frame with MTU > 1500 bytes (commonly 9000 bytes) used in storage/data centers. |

## 6. Worked Example / Numerical
**Problem:** A 1 Gbps Ethernet link transmits a maximum-sized standard IPv4 packet (**1,500-byte payload**). Include all Layer 1 and Layer 2 wire overhead:
- Preamble + SFD = 8 bytes
- Ethernet Header + FCS = 14 + 4 = 18 bytes
- Interframe Gap (IFG) = 12 bytes
Calculate the **maximum frame rate** (frames per second) and **Layer 3 throughput** (excluding L1/L2 overhead).

**Solution:**
1. **Total wire bytes per frame (including Preamble/SFD and IFG):**
   $$B_{\text{wire}} = 8 + 14 + 1500 + 4 + 12 = 1538\,\text{bytes} = 12{,}304\,\text{bits}$$
2. **Maximum Frame Rate (pps):**
   $$\text{Rate} = \frac{10^9\,\text{bps}}{12{,}304\,\text{bits/frame}} \approx 81{,}274\,\text{frames/sec}$$
3. **Maximum Layer 3 Throughput:**
   $$\text{L3 Throughput} = 81{,}274 \times (1500 \times 8) = 975.29\,\text{Mbps}\; (97.53\%\text{ efficiency})$$
   *(Note: For minimum 64-byte frames, wire size = $8 + 64 + 12 = 84\,\text{bytes} = 672\,\text{bits}$, giving $10^9 / 672 \approx 1.488\,\text{million pps}$—the famous 1.488 Mpps wire-rate benchmark for 1GbE!)*

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantage | Disadvantage / Trade-Off |
| :--- | :--- | :--- |
| **Self-Learning Switching** | Zero manual MAC config; plug-and-play; wire-speed ASICs. | Vulnerable to L2 loops (broadcast storms without STP) and CAM table overflow if unsecured. |
| **Store-and-Forward** | Drops corrupted CRC frames before wasting downstream links; supports speed-mismatched ports (1G -> 10G). | Higher latency on large frames ($T_t = L/R$). |
| **Cut-Through** | Ultra-low fixed latency (~hundreds of ns). | Propagates corrupted frames ("runt"/bad-CRC); cannot bridge mismatched port speeds directly. |

## 8. Comparison Table
| Feature | Store-and-Forward Switch | Cut-Through Switch | Hub (Legacy) |
| :--- | :--- | :--- | :--- |
| **Buffers Full Frame?** | Yes | No (reads first 6–14 B) | No |
| **Checks CRC/FCS?** | Yes (drops bad frames) | No | No |
| **Latency** | Higher (depends on frame size) | Lowest (constant) | Lowest (electrical) |
| **Mixed Port Speeds (1G/10G)?** | Yes | Usually no | No |
| **Collision Domains** | 1 per port | 1 per port | 1 shared |

## 9. Real-World Usage
- **Data Center & Enterprise Access:** Almost every wired server and workstation connects via 1GbE/10GbE/25GbE/100GbE switched Ethernet.
- **PoE (Power over Ethernet, IEEE 802.3af/at/bt):** Delivers up to 90 W of DC power alongside Gigabit data over standard Cat6 cables to Wi-Fi APs, IP cameras, and VoIP phones.
- **MAC Randomization:** Modern smartphones (iOS/Android) randomize their locally administered MAC addresses per Wi-Fi SSID to prevent passive location tracking.

## 10. Common Misconceptions
1. **"MAC addresses are always globally unique and never change."**
   - *Correction:* While burned-in OUIs are globally unique, OSes can spoof/override MACs in software, and modern mobile OSes intentionally randomize MACs (setting the "locally administered" bit) for privacy.
2. **"An Ethernet switch looks up the destination MAC first, then learns the source MAC."**
   - *Correction:* A switch **always** learns from the **Source MAC** first, then looks up the **Destination MAC** to forward.
3. **"A switch drops a frame if the destination MAC is not in its CAM table."**
   - *Correction:* Unknown unicast frames are **flooded** out all other ports in the same VLAN—never dropped!

## 11. Quick Revision
- **MAC Address:** 48 bits (24-bit OUI + 24-bit NIC ID); `FF:FF:FF:FF:FF:FF` is broadcast.
- **Ethernet Frame:** 14 B header + 46–1500 B payload + 4 B FCS = 64–1518 bytes (plus 8 B Preamble/SFD + 12 B IFG on wire).
- **Switch logic:** Learn **Source MAC** -> Lookup **Destination MAC** -> Forward (known), Filter (same port), or Flood (unknown/broadcast).
- **Store-and-Forward** validates CRC; **Cut-Through** minimizes latency.
- **1-Minute Spoken Interview Answer:** "Ethernet is the standard Layer 2 LAN protocol using 48-bit MAC addresses and frames carrying a 14-byte header, 46 to 1500 bytes of payload, and a 4-byte CRC-32 FCS trailer. An Ethernet switch forwards these frames at wire speed using a hardware CAM table. Whenever a frame arrives, the switch first learns the source MAC and ingress port, then looks up the destination MAC: if known, it forwards only to that port; if unknown or broadcast, it floods out all other ports in the VLAN. Unlike legacy hubs, switches give every port its own full-duplex collision domain."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does an Ethernet switch learn MAC addresses and forward frames?</summary>

- **Concise Answer (2–5 sentences):** When a frame enters port $P$, the switch records `(Source MAC, Port P)` in its CAM table with an aging timer. It then looks up the Destination MAC: if found on port $Q \ne P$, it forwards only to $Q$; if found on $P$, it drops/filters it; if unknown or broadcast, it floods the frame out all other ports in the VLAN.
- **Go Deeper:** The aging timer (default ~300 seconds) purges stale entries if a host moves or unplugs.
- **Likely Follow-Up:** *What happens if a laptop moves from Port 1 to Port 5?* As soon as the laptop sends any frame on Port 5, the switch overwrites `CAM[Laptop MAC] = Port 5`.
- **Common Trap:** Saying the switch learns from the Destination MAC or drops unknown unicast frames.
</details>

<details>
<summary>2. [Basic] What is the structure and size of an Ethernet II frame?</summary>

- **Concise Answer (2–5 sentences):** Excluding the 8-byte physical Preamble/SFD, an Ethernet II frame consists of a 6-byte Destination MAC, 6-byte Source MAC, 2-byte EtherType, 46–1500 bytes of payload, and a 4-byte FCS (CRC-32)—totaling 64 to 1518 bytes (or 1522 bytes with a 4-byte 802.1Q VLAN tag).
- **Go Deeper:** Payloads smaller than 46 bytes (like a 28-byte ARP packet) are padded with zeros to meet the 64-byte minimum.
- **Likely Follow-Up:** *What is the Preamble + SFD (`10101010...10101011`) used for?* Synchronizing the receiver's clock before the Destination MAC begins.
- **Common Trap:** Confusing MTU (1500 bytes, payload only) with max frame size (1518 bytes).
</details>

<details>
<summary>3. [Basic] Why can't we eliminate IP addresses and just route the entire Internet using MAC addresses?</summary>

- **Concise Answer (2–5 sentences):** MAC addresses are flat (non-hierarchical) hardware identifiers tied to vendors, not geographic or topological locations. Without hierarchical IP prefixes that can be aggregated (CIDR), every switch/router on Earth would need a flat table of billions of individual host MACs and would have to flood ARP/unknown frames globally.
- **Go Deeper:** IP addresses encode *where* a device is in the network topology (like a ZIP code + street), enabling longest-prefix aggregation.
- **Likely Follow-Up:** *How many MAC addresses can exist?* $2^{48} \approx 281$ trillion, though flat routing makes them unscalable beyond local L2 domains.
- **Common Trap:** Saying MAC addresses aren't globally unique; uniqueness isn't the problem—**lack of hierarchy/aggregation** is.
</details>

<details>
<summary>4. [Intermediate] Compare Store-and-Forward vs Cut-Through switching.</summary>

- **Concise Answer (2–5 sentences):** Store-and-Forward buffers the entire frame, checks the CRC-32 FCS, and drops corrupted frames before forwarding—also allowing rate adaptation between 1G and 10G ports. Cut-Through begins transmitting as soon as the 6-byte Destination MAC arrives, cutting latency to sub-microseconds at the cost of forwarding corrupted frames.
- **Go Deeper:** A compromise called **Fragment-Free** reads the first 64 bytes (catching most collision runts) before forwarding.
- **Likely Follow-Up:** *Where is Cut-Through actually used today?* Specialized ultra-low-latency trading and HPC data center switches.
- **Common Trap:** Thinking Store-and-Forward is only used by routers, not switches.
</details>

<details>
<summary>5. [Intermediate] What happens when a switch's CAM table fills up completely?</summary>

- **Concise Answer (2–5 sentences):** If the CAM table reaches capacity, new MAC addresses cannot be learned, so frames destined for those unlearned MACs are **flooded** out every port in the VLAN—degrading the switch into behaving like a hub for that traffic and potentially leaking unicast traffic to unintended ports.
- **Go Deeper:** Historically, "MAC flooding" attacks sent thousands of spoofed source MACs to overflow the CAM table and sniff traffic; **Port Security** prevents this by capping learned MACs per port (e.g., max 2).
- **Likely Follow-Up:** *How does Port Security react to a violation?* Shutdown (err-disable), Restrict (drop + log), or Protect (silent drop).
- **Common Trap:** Thinking a full CAM table causes the switch to crash or drop all traffic immediately.
</details>

<details>
<summary>6. [Intermediate] How can you tell if a MAC address is Unicast vs Multicast/Broadcast, or Globally Unique vs Locally Administered?</summary>

- **Concise Answer (2–5 sentences):** Look at the two least-significant bits of the *first* byte: Bit 0 (I/G bit) = `0` means Unicast, `1` means Multicast/Broadcast; Bit 1 (U/L bit) = `0` means Universally Administered (burned-in OUI), `1` means Locally Administered (software/randomized).
- **Go Deeper:** For example, `02:42:ac:11:00:02` (Docker bridge MAC) has `0x02` = `00000010` -> Unicast (`0`), Locally Administered (`1`).
- **Likely Follow-Up:** *What is the IPv4 multicast MAC prefix?* `01:00:5E:...` (note `0x01` has the I/G bit set!).
- **Common Trap:** Checking the *last* byte instead of the *first* byte for the I/G and U/L bits.
</details>

<details>
<summary>7. [Advanced] What is a "late collision" vs a "CRC error" in `show interfaces` diagnostics, and what causes each?</summary>

- **Concise Answer (2–5 sentences):** A CRC/FCS error usually indicates physical-layer noise, a bad cable, or failing SFP optics corrupting bits in flight. A late collision (occurring after the first 64 bytes) on modern switched Ethernet almost always indicates a **duplex mismatch** (one side forced to half-duplex while the other is full-duplex) or an over-length cable.
- **Go Deeper:** On a duplex mismatch, the full-duplex side transmits anytime without listening, colliding mid-frame with the half-duplex side.
- **Likely Follow-Up:** *How do you prevent duplex mismatches?* Leave **Auto-Negotiation** enabled on both ends (mandatory for 1000BASE-T).
- **Common Trap:** Blaming network congestion for CRC errors or late collisions.
</details>

<details>
<summary>8. [Advanced] How do Jumbo Frames (MTU 9000) improve data center throughput, and what is the risk?</summary>

- **Concise Answer (2–5 sentences):** Increasing Ethernet MTU from 1,500 to 9,000 bytes cuts per-packet header/IFG overhead and—more importantly—reduces CPU interrupts and kernel packet-processing calls by **6x** for bulk storage/VM traffic. The risk is that *every* switch, router, and NIC in the L2/L3 path must support MTU 9000, or packets silently drop/fragment.
- **Go Deeper:** With hardware TSO/LRO and RDMA (RoCEv2), 1500 B vs 9000 B CPU savings are smaller today, though storage networks (iSCSI/NFS) still use 9000 B.
- **Likely Follow-Up:** *What happens if you enable MTU 9000 on a server without enabling it on the switch?* Frames >1518 bytes are dropped at the switch port as "giants."
- **Common Trap:** Enabling Jumbo Frames on hosts without verifying end-to-end L2/L3 path MTU.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A switch has an empty CAM table. Host A (Port 1) sends a frame to Host B (Port 3). Host B replies to Host A. Host C (Port 2) sends a frame to Host A. Which ports receive each of the 3 frames?
   - **Solution:**
     1. A -> B: Switch learns `A -> Port 1`, floods to Ports 2, 3 (and all other ports).
     2. B -> A: Switch learns `B -> Port 3`, forwards unicast **only** to Port 1.
     3. C -> A: Switch learns `C -> Port 2`, forwards unicast **only** to Port 1.

2. **Problem:** Calculate the maximum number of 64-byte Ethernet frames per second on a **10 Gbps** link (include 8 B Preamble/SFD + 12 B IFG).
   - **Solution:** Wire bytes = $8 + 64 + 12 = 84\,\text{bytes} = 672\,\text{bits}$. $\text{Rate} = 10^{10} / 672 \approx 14{,}880{,}952\,\text{fps}$ (14.88 Mpps).

## 14. Further Reading
- [IEEE 802.3 Ethernet Working Group](https://www.ieee802.org/3/)
- [Cisco — Understanding Ethernet Switching & CAM Tables](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/12027-53.html)

---
**Navigation:** [Previous: MAC and Multiple Access](./04-mac-and-multiple-access.md) | [Module Index](./README.md) | [Next: VLAN and STP](./06-vlan-and-stp.md)
