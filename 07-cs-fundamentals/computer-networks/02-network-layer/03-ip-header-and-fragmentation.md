# IP Header and Fragmentation

> **Summary:** The IPv4 header (20 bytes minimum) carries addressing, hop-limit (TTL), protocol, and fragmentation metadata so routers can forward datagrams and split oversized packets when a link's MTU is smaller than the packet.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md) |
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
An **IPv4 header** (RFC 791) is the 20-to-60-byte control block prepended to every IPv4 packet's payload. It carries source/destination IP addresses, **TTL** (loop prevention), **Protocol** (upper-layer demultiplexing: `6` for TCP, `17` for UDP, `1` for ICMP), and **fragmentation fields** (Identification, Flags, Fragment Offset). **IP fragmentation** splits an IP datagram into smaller packets when it must cross a link whose **Maximum Transmission Unit (MTU)** is smaller than the packet's total length.

## 2. Why It Exists
Different Layer 2 technologies enforce different maximum frame payload sizes (e.g., standard Ethernet MTU is **1,500 bytes**, while PPPoE is **1,492 bytes** and VPN/GRE tunnels reduce effective MTU further). Because IPv4 runs over heterogeneous links, routers needed a mechanism to split oversized packets on the fly—or signal the sender to shrink packets via Path MTU Discovery (PMTUD).

## 3. Intuition & Analogy
Imagine shipping a **4,000-page encyclopedia** through a postal service whose boxes only hold **1,480 pages** each:
- You split the book into three numbered boxes: pages `0–1479` ("more boxes coming"), `1480–2959` ("more boxes coming"), and `2960–3979` ("last box").
- Each box gets the **same tracking ID** (Identification) and a **page offset** so the recipient can reassemble the encyclopedia in order—even if the boxes arrive out of order.

## 4. How It Works

### IPv4 Header Layout (20 Bytes Fixed + Optional Options)
```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |    DSCP/ECN   |          Total Length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |Flags|      Fragment Offset    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |    Protocol   |         Header Checksum       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Source IP Address                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Destination IP Address                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (0 to 40 bytes)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Fragmentation Rules
1. **IHL (Internet Header Length):** 4-bit field measuring header length in **32-bit (4-byte) words**. Minimum `IHL = 5` ($5 \times 4 = 20$ bytes); maximum `IHL = 15` ($15 \times 4 = 60$ bytes).
2. **Flags (3 bits):**
   - Bit 0: Reserved (always `0`).
   - Bit 1 (**DF — Don't Fragment**): If `1` and packet > MTU, router drops the packet and sends ICMP Type 3 Code 4 (*Fragmentation Needed*).
   - Bit 2 (**MF — More Fragments**): `1` for all fragments except the last; `0` for the last fragment (or unfragmented packet).
3. **Fragment Offset (13 bits):** Measures where this fragment's payload belongs in the original datagram, in **8-byte units**!
   - Therefore, every non-final fragment's **payload length MUST be a multiple of 8 bytes**.
   - $\text{Max payload per fragment} = \lfloor (\text{MTU} - \text{Header Length}) / 8 \rfloor \times 8$.
4. **Reassembly:** Performed **only at the destination host** (not at intermediate routers), using `(Source IP, Destination IP, Protocol, Identification)`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MTU (Maximum Transmission Unit)** | Largest IP packet (header + payload) a Layer 2 link can carry without fragmentation (Ethernet = 1,500 B). |
| **MSS (Maximum Segment Size)** | Largest TCP payload per segment ($\text{MTU} - 20\text{B IP} - 20\text{B TCP} = 1,460\text{ B}$ on Ethernet). |
| **IHL (Internet Header Length)** | Header size in 4-byte words (5 = 20 bytes, max 15 = 60 bytes). |
| **TTL (Time to Live)** | 8-bit hop counter decremented by 1 at each router; packet is dropped at `0` (ICMP Time Exceeded). |
| **Fragment Offset** | 13-bit field in **8-byte blocks** indicating the byte position of the fragment's payload. |
| **DF (Don't Fragment)** | Flag preventing router fragmentation; enables Path MTU Discovery (PMTUD). |
| **MF (More Fragments)** | Flag set to `1` on all fragments except the final one. |
| **PMTUD (Path MTU Discovery)** | Technique sending `DF=1` packets to discover the smallest MTU along a path via ICMP errors. |

## 6. Worked Example / Numerical

*(All values below verified via Python script.)*

**Problem:** A host sends a **4,000-byte IPv4 packet** (20-byte IP header + 3,980-byte payload) with `DF = 0` and `Identification = 1234` over a link with **MTU = 1,500 bytes**. Compute Total Length, Payload, `MF`, and `Fragment Offset` for every fragment.

1. **Max payload per fragment:**
   $$\text{Max Payload} = \left\lfloor \frac{1500 - 20}{8} \right\rfloor \times 8 = \left\lfloor \frac{1480}{8} \right\rfloor \times 8 = 185 \times 8 = 1,480 \text{ bytes}$$
2. **Split the 3,980-byte payload:**
   - **Fragment 1:**
     - Payload: `1,480` bytes (bytes `0–1479`)
     - Total Length: $1480 + 20 = 1,500$ bytes
     - `MF = 1` (more data remains)
     - `Fragment Offset` = $0 / 8 = \mathbf{0}$
   - **Fragment 2:**
     - Payload: `1,480` bytes (bytes `1480–2959`)
     - Total Length: $1480 + 20 = 1,500$ bytes
     - `MF = 1`
     - `Fragment Offset` = $1480 / 8 = \mathbf{185}$
   - **Fragment 3 (final):**
     - Remaining payload: $3980 - 1480 - 1480 = \mathbf{1,020}$ bytes (bytes `2960–3979`)
     - Total Length: $1020 + 20 = 1,040$ bytes
     - `MF = 0` (last fragment)
     - `Fragment Offset` = $2960 / 8 = \mathbf{370}$

| Fragment | Total Length | IP Header | Payload | Byte Range | MF | Fragment Offset |
| :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **1** | 1,500 B | 20 B | 1,480 B | `0–1479` | `1` | `0` |
| **2** | 1,500 B | 20 B | 1,480 B | `1480–2959` | `1` | `185` |
| **3** | 1,040 B | 20 B | 1,020 B | `2960–3979` | `0` | `370` |

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Allows large datagrams to traverse heterogeneous links with smaller MTUs transparently.
- **Disadvantages & Trade-Offs:**
  - **Amplified packet loss:** If *one* fragment is lost, the **entire** original packet (including all other fragments) must be retransmitted.
  - **Router CPU overhead:** Routers must copy headers, slice payloads, and recompute checksums.
  - **Security & NAT issues:** Only Fragment 1 contains the TCP/UDP port numbers; stateless filters and NATs struggle with non-first fragments.
  - **Modern preference:** Avoid fragmentation via **PMTUD** (`DF=1`) and TCP **MSS clamping**.

## 8. Comparison Table
| Feature | IPv4 Fragmentation | IPv6 Fragmentation |
| :--- | :--- | :--- |
| **Where Fragmentation Happens** | Sender **or** intermediate routers | **Sender only** (routers never fragment) |
| **Header Fields** | Always in fixed 20B IPv4 header | Only in optional Fragment Extension Header |
| **Minimum Link MTU** | 68 bytes (practical min 576 B) | **1,280 bytes** |
| **Oversized Packet Handling** | Fragment (if `DF=0`) or drop (if `DF=1`) | Always drop + ICMPv6 *Packet Too Big* |

## 9. Real-World Usage
- **VPN / Tunneling (GRE, IPsec, VXLAN):** Adding tunnel headers (e.g., 50 bytes) shrinks effective payload capacity below 1,500 B, so engineers configure **TCP MSS clamping** (e.g., `MSS = 1360`) on tunnel interfaces to prevent fragmentation.
- **PPPoE Broadband:** PPPoE adds an 8-byte header inside Ethernet's 1,500 B frame, reducing MTU to **1,492 bytes**.
- **PMTUD Blackholes:** Misconfigured firewalls that drop all ICMP traffic break PMTUD (`DF=1` packets silently vanish when hitting a smaller-MTU tunnel).

## 10. Common Misconceptions
- **"Fragment Offset is measured in bytes."** False—it is measured in **8-byte units** because 13 bits ($2^{13} = 8,192$) could not address a 65,535-byte packet in 1-byte units ($8,192 \times 8 = 65,536$).
- **"Routers reassemble fragmented packets at the next hop."** False—intermediate routers **never** reassemble fragments (because fragments can take different paths); only the final destination host reassembles them.
- **"Every fragment carries a copy of the TCP/UDP header."** False—only Fragment 1 carries the transport header; subsequent fragments carry raw upper-layer payload bytes.

## 11. Quick Revision
- Minimum IPv4 header is **20 bytes** (`IHL = 5`); maximum is **60 bytes** (`IHL = 15`).
- Key fields: `Total Length` (16-bit), `Identification` (16-bit), `Flags` (`DF`, `MF`), `Fragment Offset` (13-bit, **8-byte units**), `TTL`, `Protocol`, `Header Checksum`.
- Max payload per fragment = $\lfloor (\text{MTU} - \text{Header}) / 8 \rfloor \times 8$.
- Only the **destination host** reassembles fragments; routers never reassemble.
- `DF = 1` + ICMP *Fragmentation Needed* enables **Path MTU Discovery (PMTUD)**.
- IPv6 forbids intermediate router fragmentation; only the sender fragments.
- **1-Minute Spoken Interview Answer:** "The IPv4 header is at least 20 bytes (`IHL=5`) and includes `TTL` to prevent routing loops, `Protocol` to identify TCP/UDP/ICMP, and three fragmentation fields: `Identification`, `Flags` (`DF`/`MF`), and `Fragment Offset`. When a packet exceeds a link's MTU and `DF=0`, a router splits the payload into chunks that are multiples of 8 bytes—because `Fragment Offset` counts in 8-byte blocks—sets `MF=1` on all but the last fragment, and forwards them. Only the destination host reassembles them. In practice, we avoid fragmentation using Path MTU Discovery (`DF=1`) and TCP MSS clamping because losing one fragment drops the entire datagram."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is the Fragment Offset measured in 8-byte units instead of 1-byte units?</summary>

- **Concise Answer (2–5 sentences):** The `Total Length` field is 16 bits (max 65,535 bytes), whereas `Fragment Offset` is only 13 bits ($2^{13} = 8,192$ values). Multiplying by 8 bytes lets a 13-bit field address up to $8,192 \times 8 = 65,536$ bytes, covering the entire possible IPv4 datagram.
- **Go Deeper:** This design constraint is also why every non-final fragment's payload *must* be a multiple of 8 bytes.
- **Likely Follow-Up:** *Does the last fragment's payload have to be a multiple of 8 bytes?* No—only non-final fragments must be multiples of 8; the final fragment can be any remaining length.
- **Common Trap:** Answering "for 64-bit CPU alignment" (IPv4 predates 64-bit CPUs; it was purely to fit 65 KB into 13 bits).
</details>

<details>
<summary>2. [Basic] What is the difference between MTU and MSS?</summary>

- **Concise Answer (2–5 sentences):** **MTU** (Maximum Transmission Unit) is a Layer 2/3 limit specifying the largest IP packet (IP header + payload) a link can carry—1,500 bytes on standard Ethernet. **MSS** (Maximum Segment Size) is a Layer 4 TCP limit specifying the largest TCP payload per segment, typically $\text{MTU} - 20\text{B IP} - 20\text{B TCP} = 1,460$ bytes.
- **Go Deeper:** TCP negotiates MSS during the 3-way handshake (`SYN` / `SYN-ACK`), whereas MTU is a property of each physical or virtual link.
- **Likely Follow-Up:** *Does UDP have an MSS?* No—UDP has no segmentation; an oversized UDP datagram relies on IP fragmentation or application-level chunking (e.g., QUIC).
- **Common Trap:** Subtracting the 14-byte Ethernet header from 1,500—Ethernet's 1,500-byte MTU is already the *payload* size (total Ethernet frame is 1,514/1,518 bytes).
</details>

<details>
<summary>3. [Basic] What is the purpose of the IPv4 TTL field?</summary>

- **Concise Answer (2–5 sentences):** Time to Live (TTL) is an 8-bit hop counter (not seconds) that each router decrements by 1 before forwarding. If TTL reaches `0`, the router drops the packet and sends an ICMP *Time Exceeded* (Type 11) message back to the source, preventing infinite routing loops.
- **Go Deeper:** `traceroute` intentionally exploits TTL by sending probes with `TTL = 1, 2, 3...` to elicit ICMP *Time Exceeded* replies from each hop along the path.
- **Likely Follow-Up:** *What is the equivalent field in IPv6?* **Hop Limit** (renamed for clarity, same 8-bit behavior).
- **Common Trap:** Thinking TTL is measured in seconds.
</details>

<details>
<summary>4. [Intermediate] Why doesn't an intermediate router reassemble IP fragments?</summary>

- **Concise Answer (2–5 sentences):** Reassembling at intermediate routers is avoided for two reasons: (1) fragments of the same packet can take **different paths** through the network, so one router may never see all fragments; and (2) routers would waste massive memory buffering partial packets, and a later smaller-MTU link might force re-fragmentation anyway.
- **Go Deeper:** Only the destination host—or a stateful firewall/load balancer configured for virtual reassembly—reassembles fragments.
- **Likely Follow-Up:** *What happens if one fragment is lost?* The destination host's reassembly timer expires (typically 30–60 seconds) and it discards all received fragments.
- **Common Trap:** Assuming every router reassembles fragments before forwarding.
</details>

<details>
<summary>5. [Intermediate] Explain Path MTU Discovery (PMTUD) and what causes a "PMTUD blackhole."</summary>

- **Concise Answer (2–5 sentences):** In PMTUD, a sender sets `DF = 1` (Don't Fragment) on packets. If a router along the path has a smaller MTU, it drops the packet and returns an **ICMP Type 3 Code 4** (*Fragmentation Needed*) message containing its MTU, prompting the sender to shrink future packets. A **PMTUD blackhole** happens when a firewall blindly blocks all ICMP messages, so the sender never learns to shrink its packets and connections hang.
- **Go Deeper:** In a PMTUD blackhole, small packets (like SSH keystrokes or TCP handshakes) succeed, while large data transfers (like HTTPS responses or `scp`) stall completely.
- **Likely Follow-Up:** *How do network engineers work around PMTUD blackholes?* By configuring **TCP MSS clamping** on the router/VPN gateway.
- **Common Trap:** Thinking `DF = 1` prevents packet drops—it actually *causes* drops at smaller MTUs so the sender can discover the bottleneck.
</details>

<details>
<summary>6. [Intermediate] Why does the IPv4 Header Checksum have to be recomputed at every router hop?</summary>

- **Concise Answer (2–5 sentences):** Because every router decrements the `TTL` field by 1, the IPv4 header bytes change at every hop, invalidating the previous checksum. Therefore, each router must recompute the IPv4 Header Checksum (while IPv6 removed the header checksum entirely, relying on L2 CRC and L4 checksums).
- **Go Deeper:** Notice that the IPv4 Header Checksum covers **only the IPv4 header**, not the payload.
- **Likely Follow-Up:** *Does a router also recompute the TCP checksum on every hop?* No—TCP's pseudo-header doesn't include TTL, so the TCP checksum remains untouched unless NAT rewrites the IP/port.
- **Common Trap:** Saying the IPv4 checksum protects the packet payload.
</details>

<details>
<summary>7. [Advanced] Why did IPv6 eliminate router-based fragmentation?</summary>

- **Concise Answer (2–5 sentences):** Router fragmentation hurts forwarding performance, complicates ASIC hardware pipelines, and amplifies packet loss. IPv6 mandates a minimum link MTU of **1,280 bytes** and forbids intermediate routers from fragmenting—if a packet is too big, the router drops it and sends ICMPv6 *Packet Too Big*, forcing the sender to use PMTUD or fragment at the source.
- **Go Deeper:** Moving fragmentation out of the fixed IPv6 header into an optional Fragment Extension Header also keeps the base IPv6 header fixed at 40 bytes.
- **Likely Follow-Up:** *What happens if an IPv6 link's native frame size is under 1,280 bytes (e.g., 802.15.4 IoT)?* The Layer 2 adaptation layer (like 6LoWPAN) handles fragmentation transparently below IPv6.
- **Common Trap:** Saying IPv6 cannot fragment packets at all (the **source** host can still fragment using the Fragment Extension Header).
</details>

<details>
<summary>8. [Advanced] What security risks are associated with IP fragmentation?</summary>

- **Concise Answer (2–5 sentences):** Because only Fragment 1 contains the TCP/UDP header (ports and TCP flags), stateless packet filters may struggle to inspect or block subsequent fragments. Additionally, overlapping fragment offsets or thousands of incomplete fragments can exhaust a host's reassembly memory buffer (fragmentation DoS).
- **Go Deeper:** Modern firewalls and OS kernels mitigate this by enforcing minimum first-fragment sizes, dropping overlapping fragments, and capping reassembly buffer timeouts.
- **Likely Follow-Up:** *Why do some firewalls drop all IPv4 fragments or reassemble before inspecting?* To ensure port-based rules and deep packet inspection cannot be bypassed by splitting a header across fragments.
- **Common Trap:** Thinking every IP fragment carries a copy of the TCP ports.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A **2,400-byte IPv4 packet** (20-byte IP header + 2,380-byte payload) with `DF = 0` must cross a link with **MTU = 600 bytes**. Find the Total Length, Payload, `MF`, and `Fragment Offset` of each fragment.
   - **Solution (verified via Python):**
     - Max payload per fragment: $\lfloor (600 - 20) / 8 \rfloor \times 8 = \lfloor 580 / 8 \rfloor \times 8 = 72 \times 8 = \mathbf{576}$ bytes.
     - **Frag 1:** Payload = `576`, Total Length = `596`, `MF = 1`, `Offset = 0 / 8 = 0`
     - **Frag 2:** Payload = `576`, Total Length = `596`, `MF = 1`, `Offset = 576 / 8 = 72`
     - **Frag 3:** Payload = `576`, Total Length = `596`, `MF = 1`, `Offset = 1152 / 8 = 144`
     - **Frag 4:** Payload = `576`, Total Length = `596`, `MF = 1`, `Offset = 1728 / 8 = 216`
     - **Frag 5:** Remaining payload = $2380 - (4 \times 576) = 76$ bytes, Total Length = `96`, `MF = 0`, `Offset = 2304 / 8 = 288`.

2. **Problem:** An IPv4 packet has `IHL = 8` and `Total Length = 100`. How many bytes of IP options and how many bytes of payload does it carry?
   - **Solution:**
     - Header length = $8 \times 4 = 32$ bytes.
     - IP options = $32 - 20 = \mathbf{12}$ bytes.
     - Payload = $100 - 32 = \mathbf{68}$ bytes.

## 14. Further Reading
- [RFC 791: Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
- [RFC 1191: Path MTU Discovery](https://datatracker.ietf.org/doc/html/rfc1191)
- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://datatracker.ietf.org/doc/html/rfc8200)

---
**Navigation:** [Previous: NAT and Private Addresses](./02-nat-and-private-addresses.md) | [Module Index](./README.md) | [Next: ICMP, Ping, and Traceroute](./04-icmp-ping-and-traceroute.md)
