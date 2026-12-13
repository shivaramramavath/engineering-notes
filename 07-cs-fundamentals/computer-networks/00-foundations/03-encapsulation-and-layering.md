# Encapsulation and Layering

> **Summary:** Encapsulation wraps application data with successive protocol headers (and trailers) down the sender's stack, while decapsulation strips and validates them up the receiver's stack.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [OSI vs TCP/IP Models](./02-osi-vs-tcp-ip.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-is)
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
**Encapsulation** is the process by which each layer in a protocol stack takes the Protocol Data Unit (PDU) from the layer above—treating it as an opaque **payload** (SDU, Service Data Unit)—and prepends its own **header** (and sometimes appends a **trailer**, such as Ethernet's FCS) before passing the result downward.

**Decapsulation** is the reverse process at the receiver (or intermediate devices): each layer validates its own header/trailer, strips it off, and demultiplexes the remaining payload up to the appropriate upper-layer protocol.

## 2. Why It Exists
Encapsulation enables **information hiding** between layers:
1. **Opaque payloads:** An IP router does not need to know whether an IP packet carries HTTP, SSH, or a multiplayer game—it only reads the IP header.
2. **Demultiplexing:** Headers carry protocol identifiers (`EtherType`, `IP Protocol`, `TCP/UDP Port`) so the receiver knows which upper-layer handler should receive the payload.
3. **Hop-by-hop rewriting:** Intermediate routers can strip and replace the Layer 2 frame at every hop without touching the encapsulated Layer 3–7 data.

## 3. Intuition & Analogy
Encapsulation is like **nested Russian dolls or mailing a letter inside a courier pouch**:
1. You write a letter (**Application Data**).
2. You put it in an inner envelope labeled "Attn: Billing Dept" (**TCP Header / Port**).
3. You place that into a shipping box addressed "From: NYC -> To: Tokyo" (**IP Header**).
4. A local courier puts a barcode sticker on the box for "Truck 4 -> Airport Hub" (**Ethernet Header + CRC Trailer**).
At each transit hub, the old courier sticker is peeled off and a new sticker is applied, while the inner box and letter remain untouched until Tokyo.

## 4. How It Works
```mermaid
flowchart TB
    App["Application Data (Payload)"]
    L4["TCP Header | Application Data  (Segment)"]
    L3["IP Header | TCP Header | Application Data  (Packet)"]
    L2["Eth Header | IP Header | TCP Header | App Data | FCS  (Frame)"]
    L1["101100101011... (Physical Bits on Wire)"]

    App -->|"L4 Encapsulation"| L4
    L4 -->|"L3 Encapsulation"| L3
    L3 -->|"L2 Encapsulation"| L2
    L2 -->|"L1 Transmission"| L1
```

1. **Sender (Top-Down):**
   - **Application** produces `Data`.
   - **Transport (L4)** adds source/destination ports, sequence numbers, and checksum -> **Segment**.
   - **Network (L3)** adds source/destination IP addresses, TTL, and `Protocol=6` (TCP) -> **Packet**.
   - **Data Link (L2)** adds source/destination MAC addresses, `EtherType=0x0800` (IPv4), and **FCS** (CRC-32 trailer) -> **Frame**.
   - **Physical (L1)** encodes the frame into bits on the medium.
2. **Intermediate Switch (L2):** Reads only the Ethernet header (destination MAC) and forwards the frame untouched.
3. **Intermediate Router (L3):** Checks FCS, strips the L2 frame, decrements IP TTL, looks up the next hop, and **re-encapsulates** the IP packet in a brand-new L2 frame.
4. **Receiver (Bottom-Up):** Strips L2 (checks `EtherType`), strips L3 (checks `Protocol`), strips L4 (checks `Destination Port`), and delivers `Data` to the listening process.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **PDU (Protocol Data Unit)** | Complete unit at layer $N$ (Header + Payload + optional Trailer). |
| **SDU (Service Data Unit)** | The upper-layer payload passed *into* layer $N$ to be encapsulated. |
| **Header** | Control metadata prepended to a payload (addresses, length, flags, checksum). |
| **Trailer** | Control metadata appended after a payload (e.g., Ethernet 4-byte FCS for error detection). |
| **MTU (Maximum Transmission Unit)** | Largest L3 packet size (typically 1500 bytes for Ethernet) that a L2 frame can carry without fragmentation. |
| **MSS (Maximum Segment Size)** | Largest TCP payload size per segment, typically $\text{MTU} - 20\,\text{(IPv4)} - 20\,\text{(TCP)} = 1460\,\text{bytes}$. |
| **Demultiplexing** | Using header fields (`EtherType`, `IP Protocol`, `Port`) to route a decapsulated payload to the right upper-layer handler. |

## 6. Worked Example / Numerical
**Problem:** An application wants to send a **3,000-byte** message over IPv4 + TCP on standard Ethernet ($\text{MTU} = 1500\,\text{bytes}$). Assume standard 20-byte IPv4 and 20-byte TCP headers, and 18-byte Ethernet framing (14-byte header + 4-byte FCS).
1. What is the **MSS**?
2. How many TCP segments are required?
3. What is the exact size of each transmitted Ethernet frame?

**Solution:**
1. **MSS Calculation:**
   $$\text{MSS} = \text{MTU} - \text{IPv4 Header} - \text{TCP Header} = 1500 - 20 - 20 = 1460\,\text{bytes}$$
2. **Number of Segments:**
   - Segment 1: $1460\,\text{bytes}$ of app data
   - Segment 2: $1460\,\text{bytes}$ of app data
   - Segment 3: $3000 - 2 \times 1460 = 80\,\text{bytes}$ of app data
   Total = **3 TCP segments**.
3. **Ethernet Frame Sizes:**
   - Frame 1: $1460 + 20 + 20 + 18 = 1518\,\text{bytes}$
   - Frame 2: $1460 + 20 + 20 + 18 = 1518\,\text{bytes}$
   - Frame 3: $80 + 20 + 20 + 18 = 138\,\text{bytes}$
   Total bytes on wire (excluding preamble/IFG) = $1518 + 1518 + 138 = 3174\,\text{bytes}$.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantage | Disadvantage / Trade-Off |
| :--- | :--- | :--- |
| **Modularity** | Protocols can be swapped independently (e.g., IPv4 to IPv6, Ethernet to Wi-Fi). | Each layer adds header bytes, reducing payload efficiency—especially for tiny messages (e.g., 1-byte SSH keystroke has >50 bytes of headers). |
| **Opaque Payloads** | Switches/routers forward traffic quickly without parsing applications. | Tunneling/VPNs (encapsulating IP inside IP/UDP) shrink effective MTU and can cause fragmentation if Path MTU Discovery fails. |

## 8. Comparison Table
| Layer | PDU Name | Key Addressing / Demux Field | Typical Header Size | Added Trailer? |
| :--- | :--- | :--- | :--- | :--- |
| **Application (L7)** | Data / Message | URL, Host header, Method | Variable | No |
| **Transport (L4)** | Segment (TCP) / Datagram (UDP) | Source & Destination Port (16-bit) | 20 B (TCP), 8 B (UDP) | No |
| **Network (L3)** | Packet | Src/Dst IP, `Protocol` (v4) / `Next Header` (v6) | 20 B (IPv4), 40 B (IPv6) | No |
| **Data Link (L2)** | Frame | Src/Dst MAC, `EtherType` (`0x0800`, `0x86DD`) | 14 B (Ethernet II) | Yes (4 B FCS) |
| **Physical (L1)** | Bit / Symbol | None (raw bit stream) | 8 B Preamble/SFD (wire framing) | No |

## 9. Real-World Usage
- **VPNs & Overlays (Tunneling):** WireGuard, IPsec, and VXLAN perform **nested encapsulation**—taking an entire inner IP packet (or L2 frame) and wrapping it inside an outer UDP + IP header to traverse another network.
- **Wireshark Packet Inspection:** Packet sniffers display encapsulation visually as a tree: `Frame -> Ethernet II -> IPv4 -> TCP -> HTTP`, letting you inspect each layer's header.
- **Zero-Copy Networking:** Modern OS kernels and NICs use scatter-gather DMA so headers can be prepended without copying the application payload buffer repeatedly in RAM.

## 10. Common Misconceptions
1. **"Every layer adds both a header and a trailer."**
   - *Correction:* Only the **Data Link layer** (e.g., Ethernet's 4-byte FCS) commonly adds a trailer—because computing a CRC as bytes stream out lets the NIC append the checksum at the very end without buffering the whole frame first.
2. **"An Ethernet switch modifies the MAC addresses in a frame."**
   - *Correction:* A Layer 2 switch forwards the frame with its original source and destination MACs intact; only **Layer 3 routers** strip and rewrite the Layer 2 header.
3. **"MTU includes the Ethernet header and FCS."**
   - *Correction:* Standard Ethernet MTU (1500 bytes) is the maximum **Layer 3 IP packet** size, so the full Ethernet frame is up to $1500 + 14 + 4 = 1518$ bytes (or 1522 bytes with an 802.1Q VLAN tag).

## 11. Quick Revision
- **Encapsulation** = prepending headers (and L2 trailer) down the stack; **Decapsulation** = stripping them up the stack.
- Layer $N$'s PDU becomes Layer $N-1$'s payload (SDU).
- **Demultiplexing fields:** `EtherType` (L2 -> L3), `IP Protocol` (L3 -> L4), `Port` (L4 -> L7).
- Standard Ethernet **MTU** = 1500 B; standard IPv4/TCP **MSS** = 1460 B.
- Switches inspect L2 without rewriting; routers strip L2, inspect L3, and re-encapsulate in a new L2 frame.
- **1-Minute Spoken Interview Answer:** "Encapsulation is how a network stack wraps application data as it moves down toward the wire. Each layer treats the data from the layer above as an opaque payload and prepends its own header—TCP adds ports and sequence numbers to form a segment, IP adds source and destination IPs to form a packet, and Ethernet adds MAC addresses plus a trailing CRC checksum to form a frame. At the receiver, decapsulation reverses the process, using demultiplexing fields like EtherType, IP Protocol, and port numbers to hand the payload up to the right handler. Intermediate switches only read the Layer 2 frame, while routers strip the Layer 2 frame, route the IP packet, and re-encapsulate it in a new Layer 2 frame for the next hop."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a PDU and an SDU?</summary>

- **Concise Answer (2–5 sentences):** At any layer $N$, the Service Data Unit (SDU) is the payload received from layer $N+1$ above, while the Protocol Data Unit (PDU) is the complete unit produced by layer $N$ after adding its own header and any trailer. In short, $\text{PDU}_{N} = \text{Header}_N + \text{SDU}_N (+ \text{Trailer}_N)$.
- **Go Deeper:** Thus, Layer 3's PDU (an IP packet) becomes Layer 2's SDU (payload).
- **Likely Follow-Up:** *What are the specific PDU names for Layers 1 through 4?* Bit (L1), Frame (L2), Packet (L3), Segment/Datagram (L4).
- **Common Trap:** Mixing up which one includes the current layer's header.
</details>

<details>
<summary>2. [Basic] Why does Ethernet put its FCS (checksum) in a trailer rather than in the header?</summary>

- **Concise Answer (2–5 sentences):** Putting the Frame Check Sequence (FCS) at the end lets the network interface card compute the CRC on the fly as bits are transmitted onto the wire, and then append the 4-byte result immediately at the end without having to buffer the entire frame first.
- **Go Deeper:** The same streaming benefit applies at the receiver: the NIC computes the CRC as bytes arrive and verifies the final 4 bytes as the frame finishes.
- **Likely Follow-Up:** *Why don't IP and TCP put their checksums in a trailer?* Because IP and TCP are constructed in OS memory before handoff to the NIC, and fixed-offset headers simplify software parsing.
- **Common Trap:** Saying the trailer is just an arbitrary historical choice.
</details>

<details>
<summary>3. [Basic] How does a receiving host know whether an incoming Ethernet frame contains an IPv4 packet, an IPv6 packet, or an ARP message?</summary>

- **Concise Answer (2–5 sentences):** It reads the 16-bit `EtherType` field in the Ethernet header. Common values are `0x0800` for IPv4, `0x86DD` for IPv6, and `0x0806` for ARP.
- **Go Deeper:** Similarly, the IPv4 `Protocol` field (or IPv6 `Next Header`) tells Layer 3 whether the payload is TCP (`6`), UDP (`17`), or ICMP (`1`/`58`).
- **Likely Follow-Up:** *What happens if the EtherType is `0x8100`?* It indicates an IEEE 802.1Q VLAN tag is inserted before the inner EtherType.
- **Common Trap:** Claiming the receiver guesses based on packet size or port numbers.
</details>

<details>
<summary>4. [Intermediate] What happens to the MAC addresses and IP addresses as a packet traverses 3 routers?</summary>

- **Concise Answer (2–5 sentences):** Without NAT, the source and destination IP addresses remain unchanged end-to-end across all 3 routers. However, at each router hop, the incoming Layer 2 frame is stripped and a brand-new Layer 2 frame is created with the router's outgoing interface MAC as the source and the next-hop router's (or destination's) MAC as the destination.
- **Go Deeper:** Each router also decrements the IP TTL by 1 and updates the IPv4 header checksum.
- **Likely Follow-Up:** *What if there is a NAT gateway in the path?* Then the NAT device rewrites the source (or destination) IP and TCP/UDP port as well.
- **Common Trap:** Saying MAC addresses stay the same end-to-end, or saying IP addresses change at every normal router.
</details>

<details>
<summary>5. [Intermediate] Explain the relationship between MTU and MSS.</summary>

- **Concise Answer (2–5 sentences):** MTU (Maximum Transmission Unit) is the largest Layer 3 packet a Layer 2 link can carry (1500 bytes on standard Ethernet). MSS (Maximum Segment Size) is the largest TCP payload that fits inside that MTU after subtracting the IP and TCP headers—typically $1500 - 20 - 20 = 1460$ bytes for IPv4.
- **Go Deeper:** For IPv6 (40-byte fixed header), the standard MSS is $1500 - 40 - 20 = 1440$ bytes. TCP exchanges MSS values during the 3-way handshake so neither side sends oversized segments that would force IP fragmentation.
- **Likely Follow-Up:** *What happens if a packet exceeds a downstream link's MTU?* In IPv4 with DF=0, the router fragments it; with DF=1 (or in IPv6), the router drops it and sends an ICMP "Fragmentation Needed" / "Packet Too Big" error.
- **Common Trap:** Saying MSS includes the TCP header; MSS counts *payload only*.
</details>

<details>
<summary>6. [Intermediate] Why do VPN tunnels often cause "black-hole" MTU issues?</summary>

- **Concise Answer (2–5 sentences):** A VPN encapsulates an entire IP packet inside outer tunnel headers (e.g., 50–80 bytes for IPsec or WireGuard). If the inner packet is already 1500 bytes, the outer packet exceeds the physical 1500-byte Ethernet MTU; if routers drop it and ICMP "Packet Too Big" messages are blocked by firewalls, connections stall silently.
- **Go Deeper:** Solutions include lowering the tunnel interface MTU (e.g., to 1420 bytes) and enabling TCP MSS clamping on the VPN gateway.
- **Likely Follow-Up:** *Why do connections hang specifically on large downloads while `ping` and small requests work?* Small packets fit inside the reduced tunnel MTU, while full-sized 1500-byte data segments get dropped.
- **Common Trap:** Blaming DNS or bandwidth when only large payloads fail over a VPN.
</details>

<details>
<summary>7. [Advanced] What is "header overhead" for small real-time packets (e.g., VoIP), and how is it mitigated?</summary>

- **Concise Answer (2–5 sentences):** A VoIP audio frame might carry only 20–40 bytes of speech every 20 ms, yet IPv4 (20 B) + UDP (8 B) + RTP (12 B) + Ethernet (18 B) adds 58 bytes—meaning over 60% of bandwidth is headers. On constrained links, Robust Header Compression (ROHC) compresses repetitive per-flow headers down to a few bytes.
- **Go Deeper:** On high-speed wired LANs, 58 bytes is negligible, but on cellular/radio links (LTE/5G), PDCP runs ROHC to save scarce spectrum.
- **Likely Follow-Up:** *Why use UDP instead of TCP for VoIP despite header overhead?* TCP's retransmissions and head-of-line blocking cause unacceptable latency spikes for live audio.
- **Common Trap:** Optimizing packet size by buffering 500 ms of audio into one packet, which destroys interactive call latency.
</details>

<details>
<summary>8. [Advanced] How does NIC Segmentation Offload (TSO / GSO) interact with encapsulation?</summary>

- **Concise Answer (2–5 sentences):** With TCP Segmentation Offload (TSO), the OS kernel builds one large TCP/IP buffer (up to 64 KB) and hands it to the NIC hardware. The NIC splits it into MSS-sized chunks and replicates/updates the Ethernet, IP, and TCP headers and checksums in hardware, slashing CPU overhead.
- **Go Deeper:** When capturing packets on the *sender* with `tcpdump`, TSO causes you to see giant >1500-byte "frames" because the capture hook sits above the NIC hardware splitter.
- **Likely Follow-Up:** *What is the receive-side equivalent?* LRO (Large Receive Offload) / GRO (Generic Receive Offload), which coalesces incoming segments before passing them up to the kernel.
- **Common Trap:** Panicking when Wireshark on a Linux server shows 4000-byte outbound packets on a 1500-MTU interface.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A host sends a 60-byte UDP payload over IPv6 (40-byte header) and Ethernet (14-byte header + 4-byte FCS). Calculate the total Ethernet frame size and the overhead percentage.
   - **Solution:** UDP header = 8 bytes. Total = $60 + 8 + 40 + 14 + 4 = 126\,\text{bytes}$. Overhead = $(126 - 60) / 126 = 66 / 126 \approx 52.38\%$.

2. **Problem:** A GRE + IPv4 tunnel adds 24 bytes of outer headers (20 B IPv4 + 4 B GRE) over a 1500-byte Ethernet link. What is the maximum inner IPv4 MTU and TCP MSS without fragmentation?
   - **Solution:** Inner MTU = $1500 - 24 = 1476\,\text{bytes}$. Inner TCP MSS = $1476 - 20 - 20 = 1436\,\text{bytes}$.

## 14. Further Reading
- [RFC 1122 — Host Requirements: Layering & Encapsulation](https://datatracker.ietf.org/doc/html/rfc1122)
- [IANA — IEEE 802 Numbers (EtherTypes)](https://www.iana.org/assignments/ieee-802-numbers/ieee-802-numbers.xhtml)

---
**Navigation:** [Previous: OSI vs TCP/IP Models](./02-osi-vs-tcp-ip.md) | [Module Index](./README.md) | [Next: Circuit vs Packet Switching](./04-circuit-vs-packet-switching.md)
