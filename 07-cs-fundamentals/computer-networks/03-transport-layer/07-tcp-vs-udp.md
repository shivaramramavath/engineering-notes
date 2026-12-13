# TCP vs. UDP

> **Summary:** TCP trades setup latency and strict ordering for reliable, congestion-controlled byte streams, while UDP trades reliability and ordering for 0-RTT setup, 8-byte headers, multicast support, and freedom from Head-of-Line blocking.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [UDP](./01-udp.md), [TCP Segment and Header](./02-tcp-segment-and-header.md) |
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
**TCP (RFC 9293)** and **UDP (RFC 768)** are the two foundational transport-layer protocols of the Internet. TCP provides a **connection-oriented, reliable, ordered byte stream** with flow and congestion control (guaranteeing ordered delivery, **not** timely delivery). UDP provides a **connectionless, best-effort, message-oriented datagram** service with minimal overhead and no ordering or retransmission guarantees.

## 2. Why It Exists
Different applications sit at opposite ends of the **reliability vs. latency** spectrum:
- A bank transfer or web page download cannot tolerate missing or scrambled bytes -> **TCP**.
- A live voice call, multiplayer game state, or single-packet DNS query cannot tolerate 1–3 RTTs of handshake/retransmission stalls -> **UDP**.
Having both protocols lets developers choose the exact transport semantics their workload needs—or build custom transports (like QUIC) on top of UDP.

## 3. Intuition & Analogy
- **TCP is a registered courier with a phone call beforehand:** You call to confirm the recipient is ready (`SYN/SYN-ACK/ACK`), send numbered pages in order, get signed receipts (`ACK`), slow down if the highway is jammed (`cwnd`), and say goodbye at the end (`FIN`). Every page arrives in exact order, even if a lost page delays later ones.
- **UDP is tossing postcards into a mailbox:** Zero setup, minimal postage (8-byte header), each card is self-contained, and if one card is lost in transit, the next card is delivered immediately without waiting.

## 4. How It Works
```mermaid
flowchart TD
    Q1{"Need 100% lossless, ordered delivery?"}
    Q1 -->|"Yes, and kernel TCP is fine"| TCP["Use TCP (HTTP/1.1, HTTP/2, SSH, DBs)"]
    Q1 -->|"Yes, but need 0-RTT & no HoL blocking"| QUIC["Use QUIC over UDP (HTTP/3)"]
    Q1 -->|"No (stale data is useless) / Multicast"| UDP["Use UDP (VoIP, Gaming, DNS, DHCP)"]
```

- **TCP** allocates per-connection kernel state (TCB, send/receive buffers, `cwnd`, `rwnd`, timers), performs a 1-RTT handshake, segments the byte stream to `MSS`, and enforces strict in-order delivery to `recv()`.
- **UDP** allocates no per-peer connection state, prepends an 8-byte header to each `sendto()` datagram, and hands it straight to IP.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Connection-Oriented** | Requires a handshake (`SYN/SYN-ACK/ACK`) and maintains per-session state at both endpoints (TCP). |
| **Connectionless** | Sends datagrams immediately with no prior handshake or session state (UDP). |
| **Byte Stream** | Unstructured sequence of bytes with no preserved write boundaries (TCP). |
| **Message-Oriented** | Preserves application datagram boundaries 1-to-1 (UDP). |
| **Head-of-Line (HoL) Blocking** | Stalling of subsequent, already-arrived packets because an earlier packet was lost and must be retransmitted first (TCP). |
| **Unicast vs. Multicast** | Point-to-point (TCP & UDP) vs. one-to-many / broadcast delivery (UDP only). |

## 6. Worked Example / Numerical
**Problem:** A client needs to send a single **100-byte request** and receive a **200-byte response** over a path with `RTT = 40 ms` (ignoring transmission/processing delays). Compare total completion time and total transport-layer header bytes exchanged for:
1. **UDP** (1 request datagram + 1 response datagram)
2. **Short-lived TCP** (3-way handshake + request + response + 4-way teardown)

**Step-by-step Solution:**
1. **UDP:**
   - Latency from send to receiving response: `1 RTT = 40 ms` (0-RTT setup).
   - Header overhead: `2 datagrams * 8 bytes = 16 bytes` (UDP) + `2 * 20 = 40 bytes` (IPv4) = `56 bytes` total headers.
2. **Short-lived TCP:**
   - Latency from `SYN` to receiving response: `1 RTT (handshake) + 1 RTT (data) = 2 RTTs = 80 ms` (double UDP's latency, plus teardown afterward).
   - Header overhead (no options, 20B TCP + 20B IPv4 = 40B per packet):
     - `3` handshake packets + `2` data packets + `4` teardown packets = `9 packets` (or `8` if `FIN+ACK` combined).
     - `9 * 20 bytes = 180 bytes` (TCP headers) + `9 * 20 = 180 bytes` (IPv4 headers) = `360 bytes` total headers (over **6x** UDP's header overhead!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Choosing TCP:**
  - *Pros:* Built-in reliability, ordering, flow control, congestion control, and universal firewall traversal.
  - *Cons:* 1-RTT setup penalty, transport-level HoL blocking, no broadcast/multicast, and `TIME_WAIT` overhead for short connections.
- **Choosing UDP:**
  - *Pros:* 0-RTT setup, tiny 8-byte header, no HoL blocking, supports broadcast/multicast, customizable in user space.
  - *Cons:* No built-in reliability or congestion control (must be implemented in app if needed), and strict corporate firewalls sometimes rate-limit or block non-DNS UDP.

## 8. Comparison Table
| Dimension | TCP (RFC 9293) | UDP (RFC 768) |
| :--- | :--- | :--- |
| **Connection Model** | Connection-oriented (3-way handshake) | Connectionless (0-RTT) |
| **Header Size** | 20–60 bytes | 8 bytes (fixed) |
| **Reliability** | Reliable (ACKs + retransmissions) | Unreliable (best-effort) |
| **Ordering** | Strictly ordered (byte stream) | Unordered |
| **Message Boundaries** | Not preserved (byte stream) | Preserved (datagrams) |
| **Flow & Congestion Control** | Yes (`rwnd` + `cwnd`) | None |
| **Head-of-Line Blocking** | Yes (single ordered stream) | No |
| **Multicast / Broadcast** | No (unicast only) | Yes |
| **Common Protocols** | HTTP/1.1, HTTP/2, SSH, SMTP, FTP, SQL | DNS, DHCP, NTP, VoIP (RTP), QUIC (HTTP/3) |

## 9. Real-World Usage
- **DNS (`UDP/53` + `TCP/53`):** Uses UDP for fast single-packet queries, and automatically retries over TCP if the response is truncated (`TC=1` bit) or for large zone transfers (`AXFR`).
- **Online Multiplayer Games:** Use UDP for high-frequency player position/physics snapshots (e.g., 30–60 Hz, where old positions are obsolete), while sometimes opening a separate TCP (or reliable-UDP channel) for chat and inventory transactions.
- **HTTP/2 vs. HTTP/3:** HTTP/2 multiplexed streams over a *single TCP* connection, which still suffered from TCP HoL blocking on lossy networks—motivating HTTP/3 over **QUIC (UDP)**.

## 10. Common Misconceptions
- **Misconception 1: "TCP guarantees timely delivery."**
  - *Correction:* TCP guarantees **ordered, lossless** delivery, **not** timely delivery. If latency bounds matter more than 100% delivery, use UDP.
- **Misconception 2: "UDP is always faster than TCP for everything."**
  - *Correction:* UDP has lower *setup* latency and avoids HoL blocking, but for bulk data transfer, TCP's hardware offloads (TSO/GSO/GRO) and kernel congestion control (CUBIC/BBR) often outperform naive user-space UDP.
- **Misconception 3: "One `send()` in TCP equals one `recv()` on the other side."**
  - *Correction:* TCP is a **byte stream**—two `send()` calls can merge into one `recv()`, or one large `send()` can arrive across multiple `recv()` calls. Only UDP preserves message boundaries.

## 11. Quick Revision
- TCP = connection-oriented, reliable, ordered **byte stream**, 20–60 B header, `rwnd` + `cwnd`, HoL blocking, unicast only.
- UDP = connectionless, best-effort, unordered **datagrams**, 8 B header, no flow/congestion control, no HoL blocking, supports multicast/broadcast.
- Use TCP for web, APIs, file transfer, SSH, databases; use UDP for DNS, DHCP, NTP, VoIP, gaming, and QUIC/HTTP/3.
- **1-Minute Spoken Interview Answer:** "TCP and UDP sit at opposite ends of the reliability-versus-latency trade-off. TCP is connection-oriented with a 20-to-60-byte header and a 3-way handshake; it guarantees reliable, strictly ordered byte-stream delivery with flow and congestion control—though not timely delivery—and suffers from head-of-line blocking when packets are lost. UDP is connectionless with a fixed 8-byte header, preserving message boundaries with zero handshake delay, no ordering, and support for multicast. That's why we use TCP for HTTP/1.1–2, SSH, and databases, while DNS, VoIP, gaming, and modern transports like QUIC build on UDP."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Summarize the five biggest differences between TCP and UDP.</summary>

- **Concise Answer (2–5 sentences):** (1) TCP is connection-oriented (3-way handshake), while UDP is connectionless. (2) TCP guarantees reliable, ordered delivery, whereas UDP is best-effort and unordered. (3) TCP is a byte stream (no message boundaries), while UDP preserves datagram boundaries. (4) TCP has flow and congestion control (`rwnd`/`cwnd`), while UDP has neither. (5) TCP has a 20–60 B header and is unicast-only, while UDP has an 8 B header and supports broadcast/multicast.
- **Go Deeper:** Additionally, TCP suffers from transport-level Head-of-Line blocking, while UDP does not.
- **Likely Follow-Up:** Does TCP guarantee timely delivery? *Answer:* No—only ordered, lossless delivery.
- **Common Trap:** Forgetting byte-stream vs. message-boundary semantics.
</details>

<details>
<summary>2. [Basic] Why does DNS use UDP by default, and when does it switch to TCP?</summary>

- **Concise Answer (2–5 sentences):** DNS queries are tiny single-packet request/response exchanges where TCP's 3-way handshake would double or triple latency, so DNS uses `UDP/53` by default. It falls back to `TCP/53` when a response exceeds the UDP payload limit (historically 512 B, or EDNS0 limit) indicated by the Truncated (`TC=1`) flag, or for large zone transfers (`AXFR`) and DNSSEC responses.
- **Go Deeper:** Modern DNS also runs over TLS (`DoT`, TCP/853), HTTPS (`DoH`, TCP/443 or HTTP/3), and QUIC (`DoQ`, UDP/853) for privacy.
- **Likely Follow-Up:** Why didn't DNS just use larger UDP packets? *Answer:* To avoid IP fragmentation across unknown path MTUs.
- **Common Trap:** Saying DNS *only* uses UDP.
</details>

<details>
<summary>3. [Basic] Why can't you do broadcast or multicast over TCP?</summary>

- **Concise Answer (2–5 sentences):** TCP requires a stateful 3-way handshake, per-peer sequence/ACK tracking, and individual `rwnd`/`cwnd` feedback loops—which only make sense between **two** specific endpoints (unicast). In multicast/broadcast, a sender transmits one packet to thousands of receivers without knowing who is listening or tracking individual ACKs (which would cause an ACK implosion).
- **Go Deeper:** Protocols like DHCP (broadcast discovery) and mDNS (multicast) therefore must use UDP.
- **Likely Follow-Up:** How do reliable multicast protocols work then? *Answer:* They use UDP multicast with application-level NACKs (Negative ACKs) or FEC (Forward Error Correction) instead of per-packet TCP ACKs.
- **Common Trap:** Answering "because TCP ports don't support multicast" (the issue is TCP's stateful 1-to-1 handshake and ACK/window model, not port numbers).
</details>

<details>
<summary>4. [Intermediate] What is "TCP Framing" and why do UDP apps not need it?</summary>

- **Concise Answer (2–5 sentences):** Because TCP is an unstructured byte stream, a single `send()` of 500 bytes might arrive as two `recv()` calls of 200 and 300 bytes (or merge with the next `send()`). TCP applications must implement **framing**—such as length prefixes (HTTP/2, gRPC) or delimiters (`\r\n\r\n` in HTTP/1.1)—to know where one message ends and the next begins. UDP preserves datagram boundaries automatically.
- **Go Deeper:** Failing to handle partial reads in TCP is one of the most common network programming bugs (works on localhost, breaks under WAN fragmentation).
- **Likely Follow-Up:** Can a single UDP `recvfrom()` ever return half a datagram? *Answer:* Only if the caller's receive buffer is smaller than the datagram (in which case the rest is discarded).
- **Common Trap:** Assuming `TCP_NODELAY` preserves message boundaries—it only disables Nagle's coalescing, not network segmentation/repacketization.
</details>

<details>
<summary>5. [Intermediate] How would you design a multiplayer FPS game's networking: TCP, UDP, or both?</summary>

- **Concise Answer (2–5 sentences):** Use **UDP** for real-time player movement, aiming, and world-state snapshots (sent 30–60 times/sec), because stale positions are immediately superseded by newer ones and TCP HoL blocking would cause visible rubber-banding/freezing. Use **TCP** (or a reliable channel over UDP) for non-real-time actions like login, matchmaking, chat, and item purchases.
- **Go Deeper:** Many game engines (Unreal, Unity Netcode) use a custom reliable-unordered or sequenced-unreliable layer over UDP so everything shares one socket and avoids TCP-over-UDP interference.
- **Likely Follow-Up:** Why not use two separate TCP and UDP sockets simultaneously? *Answer:* You can, though sending heavy TCP traffic alongside UDP can sometimes interact poorly in shared router queues; custom UDP channels give finer priority control.
- **Common Trap:** Choosing TCP for real-time movement "so no player inputs are lost."
</details>

<details>
<summary>6. [Intermediate] Explain Head-of-Line (HoL) blocking in TCP and why UDP avoids it.</summary>

- **Concise Answer (2–5 sentences):** In TCP, if Segment 1 is lost while Segments 2 and 3 arrive safely, the receiver's TCP stack buffers Segments 2 and 3 and **blocks the application** from reading them until Segment 1 is retransmitted and arrives—preserving strict byte order. UDP has no ordering requirement, so Packet 2 and Packet 3 are delivered to the application immediately even if Packet 1 is lost.
- **Go Deeper:** This is especially painful in HTTP/2, where 100 independent browser assets multiplexed over one TCP connection all freeze if a single TCP packet drops.
- **Likely Follow-Up:** How does HTTP/3 solve TCP's HoL blocking? *Answer:* By running over QUIC (UDP), which gives each stream independent delivery/recovery.
- **Common Trap:** Confusing HTTP/1.1 application-level HoL blocking with TCP transport-level HoL blocking.
</details>

<details>
<summary>7. [Advanced] Why do modern protocols like QUIC build on top of UDP instead of defining a brand-new IP protocol number?</summary>

- **Concise Answer (2–5 sentences):** Middleboxes (home routers, NATs, enterprise firewalls, ISP gear) are hardcoded to forward **TCP (IP proto 6)** and **UDP (IP proto 17)** and routinely drop unfamiliar IP protocol numbers (like SCTP proto 132). Building on UDP guarantees universal traversal across existing internet infrastructure while allowing user-space evolution without waiting years for OS kernel upgrades.
- **Go Deeper:** This phenomenon is called **protocol ossification**—the Internet's middleboxes froze the transport layer around TCP and UDP, making UDP the only viable substrate for transport innovation.
- **Likely Follow-Up:** Why not extend TCP directly? *Answer:* Middleboxes also inspect and strip unknown TCP options, and TCP's single-stream ordering is baked into OS kernels.
- **Common Trap:** Saying QUIC uses UDP "because UDP has no congestion control and QUIC wants to skip congestion control"—QUIC implements full congestion control in user space!
</details>

<details>
<summary>8. [Advanced] Can TCP traffic starve UDP, or does UDP traffic starve TCP in a shared bottleneck?</summary>

- **Concise Answer (2–5 sentences):** Unthrottled **UDP starves TCP**. When a router queue fills up, TCP detects packet drops and halves its `cwnd` (AIMD), backing off—whereas raw UDP has no congestion control and keeps blasting at full rate, claiming almost all the bottleneck bandwidth.
- **Go Deeper:** That is why RFC 8085 mandates that any UDP application sending significant traffic (like WebRTC or QUIC) must implement congestion control (e.g., TFRC, GCC, CUBIC, or BBR).
- **Likely Follow-Up:** How do modern routers mitigate an aggressive UDP flow? *Answer:* Using Fair Queuing (FQ-CoDel) so each flow gets its own sub-queue rather than sharing one FIFO queue.
- **Common Trap:** Thinking TCP's reliability makes it "stronger" than UDP in a congested queue—TCP's politeness (`cwnd` halving) is exactly why raw UDP bullies it out.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Choose **TCP** or **UDP** for each workload and justify in one sentence: (a) SSH terminal session, (b) NTP clock sync, (c) PostgreSQL query, (d) Live 60 fps cloud gaming video stream.
   - **Solution:**
     - (a) **TCP** — Every keystroke and command output must arrive reliably and in exact order.
     - (b) **UDP** — Single tiny request/response; a delayed retransmitted timestamp is stale and useless.
     - (c) **TCP** — SQL queries and result sets require 100% lossless, ordered delivery.
     - (d) **UDP** — Real-time video cannot tolerate TCP HoL blocking stalls; stale frames are dropped.

2. **Problem:** An app sends `500` bytes and then `300` bytes via two `send()` calls on a TCP socket vs. a UDP socket. How many `recv()` calls might the receiver need in each case?
   - **Solution:**
     - **UDP:** Exactly `2` `recvfrom()` calls (one returns `500` B, one returns `300` B).
     - **TCP:** Anywhere from `1` call (returning `800` B coalesced) to `800` calls (e.g., 1 byte at a time), because TCP is an unstructured byte stream.

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP)](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 768: User Datagram Protocol (UDP)](https://datatracker.ietf.org/doc/html/rfc768)
- [RFC 8085: UDP Usage Guidelines](https://datatracker.ietf.org/doc/html/rfc8085)

---
**Navigation:** [Previous: TCP States and TIME_WAIT](./06-tcp-states-and-time-wait.md) | [Module Index](./README.md) | [Next: QUIC Overview](./08-quic-overview.md)
