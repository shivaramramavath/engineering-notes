# User Datagram Protocol (UDP)

> **Summary:** UDP (RFC 768) is a minimal, connectionless, unreliable transport protocol that adds only an 8-byte header (ports, length, checksum) on top of IP for low-latency datagram delivery.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Ports and Sockets](./00-ports-and-sockets.md) |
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
The **User Datagram Protocol (UDP)**, defined in **RFC 768**, is a lightweight, connectionless transport-layer protocol. It provides process-to-process multiplexing/demultiplexing via 16-bit port numbers and basic bit-error detection via a 16-bit checksum, while offering **no** connection setup, **no** retransmissions, **no** ordering guarantees, and **no** congestion or flow control.

## 2. Why It Exists
Not every application wants TCP's reliability and latency overhead:
- **Real-time media (VoIP, live video, gaming):** A lost audio frame from 200 ms ago is useless; waiting for a TCP retransmission stalls newer frames (Head-of-Line blocking).
- **Single request/response protocols (DNS, NTP):** A 3-way TCP handshake adds a full round-trip time (RTT) just to send a 40-byte query.
- **Custom transports (QUIC):** Modern protocols build their own tailored reliability, encryption, and multiplexing on top of UDP because OS kernels ship UDP everywhere without middlebox interference.

## 3. Intuition & Analogy
UDP is like sending **postcards** through the mail:
- You write the destination address and apartment number (IP + port), drop the postcard in the mailbox, and move on immediately.
- There is no phone call beforehand to verify the recipient is home (no handshake), no delivery receipt (no ACK), and two postcards mailed back-to-back might arrive out of order or one might get lost.
- Yet each postcard is self-contained (message-oriented), fast, and has minimal overhead.

## 4. How It Works
A UDP datagram consists of a fixed **8-byte (64-bit) header** followed by the application payload:

```text
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
|   Source Port   | Destination Port|
|    (16 bits)    |    (16 bits)    |
+--------+--------+--------+--------+
|  UDP Length     |  UDP Checksum   |
|    (16 bits)    |    (16 bits)    |
+--------+--------+--------+--------+
|        Application Payload        |
|           (variable)              |
+-----------------------------------+
```

1. **No Handshake:** The sender calls `sendto()`, the OS prepends the 8-byte UDP header, passes it to IP, and transmits immediately.
2. **Message Boundaries Preserved:** One `sendto()` of 200 bytes produces one datagram; the receiver's `recvfrom()` reads that exact 200-byte message (never half a message or two merged messages, unlike TCP).
3. **Checksum Verification:** The 16-bit checksum is computed over a **pseudo-header** (Source IP, Destination IP, Zero, Protocol `17`, UDP Length), the UDP header, and the payload. If the checksum fails at the receiver, the datagram is silently dropped. (Optional in IPv4 if set to `0x0000`; **mandatory** in IPv6 per RFC 8200).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: No Handshake (0-RTT setup)
    C->>S: UDP Datagram 1 (e.g., DNS Query)
    S-->>C: UDP Datagram 2 (DNS Response)
    C->>S: UDP Datagram 3 (Lost in network!)
    Note over C,S: UDP does not detect or retransmit Datagram 3
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Datagram** | A self-contained, independent packet of data carrying enough information to be routed without prior connection state. |
| **Connectionless** | No handshake before sending data and no per-connection state maintained in the transport layer. |
| **UDP Length** | 16-bit field specifying the total length in bytes of the UDP header (8 bytes) plus payload (minimum value = `8`). |
| **Pseudo-Header** | Temporary 12-byte (IPv4) or 40-byte (IPv6) structure containing IP addresses and protocol number included in the UDP checksum calculation to catch misrouted packets. |
| **Message-Oriented** | Preserves application write boundaries; each `sendto()` maps 1-to-1 to a datagram. |
| **Best-Effort Delivery** | Packets may be lost, duplicated, or reordered by the network without transport-layer recovery. |
| **DNS Amplification** | DDoS reflection risk where a small spoofed UDP request triggers a much larger UDP response to the victim (mitigated via RRL and BCP 38). |

## 6. Worked Example / Numerical
### Part A: Overhead & Efficiency (VoIP)
**Problem:** A VoIP application sends G.711 audio frames every 20 ms at 64 kbps over UDP/IPv4. Calculate the payload size and transport+network efficiency.
1. Payload size per 20 ms frame:
   ```text
   Payload = 64,000 bits/s * 0.020 s = 1,280 bits = 160 bytes
   ```
2. Header overhead (UDP + IPv4 without options):
   ```text
   Overhead = 8 bytes (UDP) + 20 bytes (IPv4) = 28 bytes
   Total IP packet = 160 + 28 = 188 bytes
   ```
3. Efficiency:
   ```text
   Efficiency = 160 / 188 = 0.8511 = 85.11%
   ```

### Part B: UDP Checksum Calculation (16-bit 1's Complement)
**Problem:** Compute the UDP checksum for a 4-byte payload `"TEST"` (`0x5445`, `0x5354`) sent from `192.168.1.1:5000` (`0xC0A80101`, port `0x1388`) to `192.168.1.2:53` (`0xC0A80102`, port `0x0035`).
1. **UDP Length:** `8 + 4 = 12` bytes (`0x000C`).
2. **16-bit words to sum (pseudo-header + UDP header with checksum=`0x0000` + payload):**
   - Src IP: `0xC0A8`, `0x0101`
   - Dst IP: `0xC0A8`, `0x0102`
   - Zero + Protocol (`17` = `0x11`): `0x0011`
   - UDP Length (pseudo): `0x000C`
   - Src Port (`5000`): `0x1388`, Dst Port (`53`): `0x0035`
   - UDP Length (header): `0x000C`, Checksum field: `0x0000`
   - Payload `"TEST"`: `0x5445`, `0x5354`
3. **Sum all words:**
   ```text
   0xC0A8 + 0x0101 + 0xC0A8 + 0x0102 + 0x0011 + 0x000C
   + 0x1388 + 0x0035 + 0x000C + 0x0000 + 0x5445 + 0x5354 = 0x23ED2
   ```
4. **Fold carry bits into 16 bits:**
   ```text
   0x3ED2 + 0x0002 = 0x3ED4
   ```
5. **Take 1's complement (bitwise NOT):**
   ```text
   ~0x3ED4 & 0xFFFF = 0xC12B
   ```
   The UDP checksum stored in the header is `0xC12B`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Zero connection-setup latency (0-RTT).
  - Fixed 8-byte header (minimal bandwidth and CPU overhead).
  - No Head-of-Line (HoL) blocking; packet loss doesn't stall subsequent packets.
  - Supports **broadcast** and **multicast** (TCP is strictly unicast).
- **Disadvantages:**
  - No reliability, ordering, or congestion control—an unthrottled UDP sender can saturate a link and starve TCP flows.
  - Susceptible to IP spoofing and reflection/amplification attacks if stateless services don't validate clients.
  - If a UDP datagram exceeds the path MTU, IP fragmentation occurs; losing *any* single fragment drops the entire datagram.

## 8. Comparison Table
| Feature | UDP (RFC 768) | IPv4 (Network Layer) | TCP (RFC 9293) |
| :--- | :--- | :--- | :--- |
| **Header Size** | 8 bytes (fixed) | 20–60 bytes | 20–60 bytes |
| **Connection Setup** | None (connectionless) | None | 3-way handshake (1 RTT) |
| **Delivery Guarantee** | Unreliable (best-effort) | Unreliable (best-effort) | Reliable, ordered byte stream |
| **Message Boundaries** | Preserved (datagrams) | Preserved (packets) | Not preserved (byte stream) |
| **Flow / Congestion Control** | None | None | Yes (rwnd / cwnd) |
| **Multicast / Broadcast** | Supported | Supported | Unicast only |

## 9. Real-World Usage
- **DNS (Port 53):** Standard lookups use UDP for speed; falls back to TCP when responses exceed 512 bytes (without EDNS0) or for zone transfers.
- **QUIC / HTTP/3 (UDP/443):** Builds encrypted, multiplexed, reliable streams over UDP to eliminate TCP's Head-of-Line blocking.
- **DHCP (Ports 67/68) & NTP (Port 123):** Bootstrap IP assignment (uses broadcast before host has an IP) and clock synchronization.
- **WebRTC / VoIP / Online Gaming:** Low-latency audio, video, and player-state updates where stale packets are discarded rather than retransmitted.

## 10. Common Misconceptions
- **Misconception 1: "UDP is always faster than TCP."**
  - *Correction:* UDP has lower *setup* latency (no handshake) and no retransmission stalls, but for bulk file transfers, a well-tuned TCP connection with window scaling and CUBIC/BBR often achieves higher sustained throughput than naive UDP without congestion control.
- **Misconception 2: "UDP has no error checking."**
  - *Correction:* UDP includes a 16-bit checksum covering the pseudo-header, UDP header, and payload. It detects corruption (and drops corrupted datagrams), though it does not *recover* or *retransmit* them.
- **Misconception 3: "If a UDP datagram arrives, its payload might be truncated or merged with the next one."**
  - *Correction:* UDP preserves message boundaries. A `recvfrom()` call either receives the entire datagram or nothing (unless the application's own buffer is smaller than the datagram).

## 11. Quick Revision
- UDP (RFC 768) adds an 8-byte header: Source Port, Destination Port, Length, Checksum (2 bytes each).
- Connectionless, unreliable, unordered, message-oriented, no flow or congestion control.
- Checksum covers a 12-byte IPv4 (or 40-byte IPv6) pseudo-header + UDP header + payload; optional in IPv4 (`0x0000`), mandatory in IPv6.
- Supports unicast, broadcast, and multicast.
- Ideal for DNS, DHCP, NTP, VoIP, gaming, and as the substrate for QUIC (HTTP/3).
- **1-Minute Spoken Interview Answer:** "UDP, defined in RFC 768, is a minimal, connectionless transport protocol with a fixed 8-byte header containing source port, destination port, length, and a 16-bit checksum. Unlike TCP, UDP performs no handshake, maintains no connection state, and provides no reliability, ordering, or congestion control. Because it preserves message boundaries and never stalls newer packets waiting for retransmissions, it eliminates transport-level head-of-line blocking and supports broadcast and multicast. That makes it ideal for latency-sensitive traffic like DNS, VoIP, gaming, and as the underlying transport for QUIC."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the four fields in a UDP header, and how large is the header?</summary>

- **Concise Answer (2–5 sentences):** The UDP header is a fixed **8 bytes** (64 bits) divided into four 16-bit fields: Source Port, Destination Port, UDP Length, and UDP Checksum.
- **Go Deeper:** Source Port is optional (can be `0` if no reply is expected). UDP Length is the total length of the header plus payload (minimum `8` bytes). Checksum covers the pseudo-header, UDP header, and payload.
- **Likely Follow-Up:** What is the maximum theoretical payload of a UDP datagram over IPv4? *Answer:* `65,535 - 20 (IPv4 header) - 8 (UDP header) = 65,507` bytes, though anything over the path MTU (typically 1500 B) will fragment at IP.
- **Common Trap:** Confusing the 8-byte UDP header with the 20-byte minimum TCP header.
</details>

<details>
<summary>2. [Basic] Why does the UDP checksum include an IP pseudo-header?</summary>

- **Concise Answer (2–5 sentences):** The pseudo-header includes the source IP, destination IP, protocol number (`17`), and UDP length. Including it ensures that if an IP header's address fields are corrupted or a router misdelivers the packet to the wrong host, the receiving UDP stack detects the mismatch and drops the datagram.
- **Go Deeper:** This is a deliberate cross-layer integrity check; the pseudo-header is never transmitted inside the UDP header—both sender and receiver reconstruct it from the IP header during checksum computation.
- **Likely Follow-Up:** Is the UDP checksum mandatory? *Answer:* Optional in IPv4 (`0x0000` means disabled), **mandatory** in IPv6 (RFC 8200) because IPv6 removed its own header checksum.
- **Common Trap:** Thinking the pseudo-header is actually transmitted as extra bytes on the wire.
</details>

<details>
<summary>3. [Basic] Why do VoIP and live video streaming prefer UDP over TCP?</summary>

- **Concise Answer (2–5 sentences):** Real-time audio and video care more about **timeliness** than 100% reliability. If a 20 ms audio packet is lost, TCP would pause playback to wait for a retransmission (Head-of-Line blocking), causing audible jitter; UDP simply drops the lost packet and plays the newer frames on time.
- **Go Deeper:** Modern media apps (like WebRTC) use RTP/RTCP over UDP, adding sequence numbers and timestamps at the application layer so they can handle jitter buffers and selective loss concealment without TCP's rigid retransmission delays.
- **Likely Follow-Up:** How do on-demand video platforms like YouTube or Netflix work over TCP/HTTP then? *Answer:* On-demand streaming buffers several seconds ahead, so a 100 ms TCP retransmission is hidden by the playback buffer.
- **Common Trap:** Saying "UDP is used because it's faster" without explaining Head-of-Line blocking and stale-data irrelevance.
</details>

<details>
<summary>4. [Intermediate] What does "UDP preserves message boundaries" mean?</summary>

- **Concise Answer (2–5 sentences):** Each `sendto()` call produces one distinct UDP datagram, and a corresponding `recvfrom()` call reads that exact datagram as a single unit. Unlike TCP's unstructured byte stream, two 100-byte UDP writes will never be coalesced into one 200-byte read or split into partial reads.
- **Go Deeper:** If the application passes a receive buffer smaller than the incoming datagram, the excess bytes are truncated/discarded (unless `MSG_PEEK` is used), rather than left for the next read.
- **Likely Follow-Up:** Why does this matter to application developers? *Answer:* UDP applications don't need length-prefix framing or delimiters to separate messages, though they must keep datagrams under the path MTU to avoid IP fragmentation.
- **Common Trap:** Assuming a single `recv()` in TCP also guarantees receiving one full application message.
</details>

<details>
<summary>5. [Intermediate] Why is IP fragmentation dangerous for UDP, and how do applications avoid it?</summary>

- **Concise Answer (2–5 sentences):** If a UDP datagram exceeds the path MTU (usually 1500 bytes), IP fragments it into multiple packets. Because UDP has no selective retransmission, losing *any single fragment* causes the entire datagram to be discarded, amplifying effective packet loss.
- **Go Deeper:** Worse, some firewalls drop non-initial IP fragments because they lack the UDP port header. Applications avoid this by keeping datagrams under the safe MTU (e.g., `1200–1472` bytes for IPv4, or `1232` bytes for QUIC over IPv6) and using Path MTU Discovery (PMTUD).
- **Likely Follow-Up:** Why doesn't TCP suffer from IP fragmentation as often? *Answer:* TCP segments data to fit the MSS (Maximum Segment Size, typically `1460` bytes) negotiated during the handshake.
- **Common Trap:** Thinking UDP automatically splits large `sendto()` payloads into multiple UDP datagrams—it hands the whole thing to IP, which fragments it.
</details>

<details>
<summary>6. [Intermediate] How can you make a UDP-based application reliable without switching to TCP?</summary>

- **Concise Answer (2–5 sentences):** You implement reliability in the application (or user-space transport) layer by adding sequence numbers, acknowledgments (ACKs), retransmission timers, and congestion control on top of UDP. QUIC (RFC 9000) is the canonical modern example of this approach.
- **Go Deeper:** Doing this in user space lets you customize behavior—for example, reliable delivery for control messages and unreliable delivery for telemetry—without waiting for OS kernel updates.
- **Likely Follow-Up:** If you add all that on top of UDP, why not just use TCP? *Answer:* Because TCP couples all streams into one ordered byte stream (causing HoL blocking) and cannot be upgraded in the OS kernel without middleboxes dropping unknown TCP options.
- **Common Trap:** Forgetting congestion control when building custom reliability over UDP—retransmitting aggressively without backoff causes congestion collapse.
</details>

<details>
<summary>7. [Advanced] Why are UDP services commonly abused in DDoS amplification attacks, and how is this mitigated defensively?</summary>

- **Concise Answer (2–5 sentences):** Because UDP is connectionless, an attacker can spoof the victim's source IP in a small request (e.g., a 60-byte DNS `ANY` query) to an open resolver, which sends a much larger response (e.g., 3,000+ bytes) to the victim—an amplification factor of 50x+.
- **Go Deeper:** Defensive mitigations include: (1) **BCP 38 / uRPF** (egress filtering by ISPs to block spoofed source IPs), (2) **Response Rate Limiting (RRL)** on authoritative DNS/NTP servers, (3) disabling open resolvers/monlist, and (4) requiring **address-validation tokens / padding** (as QUIC does: servers cannot send >3x the bytes received before validating the client's address).
- **Likely Follow-Up:** Why can't TCP be used for this kind of stateless reflection amplification? *Answer:* TCP requires a 3-way handshake; the server sends only a small `SYN-ACK` to the spoofed IP and will not send application data until the spoofed IP returns an `ACK` with the server's random ISN.
- **Common Trap:** Confusing reflection (spoofing source IP) with amplification (response size > request size).
</details>

<details>
<summary>8. [Advanced] What happens in the UDP checksum if the computed 1's complement result is `0x0000`?</summary>

- **Concise Answer (2–5 sentences):** Because `0x0000` in the UDP checksum field means "no checksum computed" in IPv4, RFC 768 specifies that if the calculated checksum is `0x0000`, it must be transmitted as **`0xFFFF`** (all ones, which is equivalent to zero in 1's complement arithmetic).
- **Go Deeper:** In 1's complement, there are two representations of zero: `+0` (`0x0000`) and `-0` (`0xFFFF`). Replacing `0x0000` with `0xFFFF` preserves mathematical validity while distinguishing "computed checksum happened to be zero" from "checksum disabled."
- **Likely Follow-Up:** Does this apply to TCP as well? *Answer:* TCP's checksum is always mandatory, so `0x0000` is not reserved for "disabled," though TCP also uses 1's complement addition.
- **Common Trap:** Assuming `0x0000` is transmitted as-is and thus accidentally disabling checksum verification at the receiver.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** An application sends a 1,000-byte message over UDP/IPv4 (no IP options). What is the total IP packet size, and what percentage of the IP packet is header overhead?
   - **Solution:**
     - Total size = `1,000 (payload) + 8 (UDP) + 20 (IPv4) = 1,028` bytes.
     - Overhead = `28 / 1,028 = 2.72%`.

2. **Problem:** A UDP header in hex is `1F 90 00 35 00 1C AB CD`. Identify the Source Port, Destination Port, UDP Length, and Payload Length.
   - **Solution:**
     - Source Port: `0x1F90 = 8080`
     - Destination Port: `0x0035 = 53` (DNS)
     - UDP Length: `0x001C = 28` bytes
     - Payload Length: `28 - 8 = 20` bytes

## 14. Further Reading
- [RFC 768: User Datagram Protocol](https://datatracker.ietf.org/doc/html/rfc768)
- [RFC 8085: UDP Usage Guidelines](https://datatracker.ietf.org/doc/html/rfc8085)
- [RFC 8200: Internet Protocol, Version 6 (IPv6) — Section 8.1 Upper-Layer Checksums](https://datatracker.ietf.org/doc/html/rfc8200)

---
**Navigation:** [Previous: Ports and Sockets](./00-ports-and-sockets.md) | [Module Index](./README.md) | [Next: TCP Segment and Header](./02-tcp-segment-and-header.md)
