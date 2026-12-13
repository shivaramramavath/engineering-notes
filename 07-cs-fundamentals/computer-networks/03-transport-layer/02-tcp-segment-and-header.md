# TCP Segment and Header (RFC 9293)

> **Summary:** TCP (RFC 9293, obsoleting RFC 793) encapsulates a reliable, ordered byte stream into segments prefixed by a 20–60 byte header containing sequence numbers, acknowledgment numbers, control flags, receive window, and options.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Ports and Sockets](./00-ports-and-sockets.md), [UDP](./01-udp.md) |
| **Interview Importance** | Editorial judgement: Core |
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
The **Transmission Control Protocol (TCP)**, standardized in **RFC 9293** (which consolidates and obsoletes RFC 793 and updates), provides a connection-oriented, full-duplex, reliable, **ordered byte-stream** service over IP. TCP slices application data into **segments**, each carrying a **20-byte fixed header** (expandable up to **60 bytes** with options) that coordinates byte sequencing, cumulative acknowledgments, flow control, and connection state. Note that TCP guarantees **ordered, lossless delivery**—it does **not** guarantee **timely** delivery.

## 2. Why It Exists
IP only provides best-effort packet delivery: packets can be dropped, duplicated, corrupted, or arrive out of order. Applications like HTTP, SSH, and database replication need to read an exact, in-order stream of bytes without writing custom recovery logic. Every field in the TCP header exists to solve one piece of that puzzle:
- **Sequence & ACK numbers** detect lost/reordered bytes.
- **Flags (`SYN`, `ACK`, `FIN`, `RST`)** manage connection lifecycle.
- **Window size** prevents a fast sender from overwhelming a slow receiver.
- **Checksum** detects bit corruption across the pseudo-header, TCP header, and payload.

## 3. Intuition & Analogy
Imagine mailing a **1,000-page book** one chapter at a time via postal mail:
- You number every single **byte** (character) rather than just the envelope—so even if envelopes are split or merged differently on return, the recipient knows the exact byte offset of every piece.
- The recipient sends back a postcard saying, *"I have received everything up to byte 2,400; send 2,401 next, and I currently have desk space for 4,000 more bytes."*
- That postcard carries the **ACK number** (`2401`) and **Receive Window** (`4000`).

## 4. How It Works
The **RFC 9293 TCP Header** format (20 bytes minimum, up to 60 bytes with 40 bytes of options):

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |       |C|E|U|A|P|R|S|F|                               |
| Offset| Rsrvd |W|C|R|C|S|S|Y|I|            Window             |
| (4 b) | (4 b) |R|E|G|K|H|T|N|N|           (16 bits)           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (0–40 bytes) + Padding             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- **Data Offset (4 bits):** Header length in **32-bit (4-byte) words**. Minimum value is `5` (`5 * 4 = 20` bytes); maximum value is `15` (`15 * 4 = 60` bytes, leaving `40` bytes for options).
- **Control Bits (8 flags in RFC 9293):**
  - `CWR` (Congestion Window Reduced) & `ECE` (ECN-Echo): Explicit Congestion Notification (RFC 3168). Note: RFC 9293 retired the experimental `NS` bit and kept 4 reserved bits.
  - `URG`: Urgent Pointer field is significant (rarely used in modern apps).
  - `ACK`: Acknowledgment number is valid (set on every segment after the initial `SYN`).
  - `PSH`: Push buffered data to the receiving application immediately.
  - `RST`: Abruptly reset/abort the connection.
  - `SYN`: Synchronize sequence numbers during connection setup (consumes 1 sequence number).
  - `FIN`: No more data from sender (consumes 1 sequence number).

```mermaid
flowchart LR
    App["App writes 3000 B stream"] --> Seg1["Segment 1: Seq=1001, Len=1460"]
    App --> Seg2["Segment 2: Seq=2461, Len=1460"]
    App --> Seg3["Segment 3: Seq=3921, Len=80"]
    Seg1 --> Recv["Receiver reassembles exact 3000 B stream, sends ACK=4001"]
    Seg2 --> Recv
    Seg3 --> Recv
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Segment** | The transport-layer protocol data unit (PDU) of TCP: TCP header + payload bytes. |
| **Sequence Number (32-bit)** | Byte offset of the first payload byte in this segment (or the Initial Sequence Number if `SYN=1`). |
| **Acknowledgment Number (32-bit)** | Next sequence number the receiver expects (cumulative ACK: all prior bytes have been received). |
| **Data Offset (4-bit)** | Length of the TCP header in 4-byte words (`5` to `15`, i.e., `20` to `60` bytes). |
| **Window (16-bit)** | Advertised receive buffer space (`rwnd`) in bytes, scaled by `2^S` if Window Scale option was negotiated. |
| **MSS (Maximum Segment Size)** | Largest TCP payload (excluding TCP/IP headers) a host will accept in a single segment (typically `1460` B over 1500-B Ethernet IPv4). |
| **ISN (Initial Sequence Number)** | Randomized 32-bit starting sequence number chosen during `SYN` to prevent old-segment collisions and spoofing. |
| **SACK (Selective Acknowledgment)** | TCP option (RFC 2018) allowing the receiver to report non-contiguous blocks of received bytes so only missing segments are retransmitted. |

## 6. Worked Example / Numerical
### Part A: Sequence & ACK Number Progression
Suppose Client (`ISN_C = 1000`) and Server (`ISN_S = 5000`) complete a 3-way handshake:
1. Client `SYN`: `Seq = 1000`, `Len = 0` (SYN consumes 1 seq number).
2. Server `SYN-ACK`: `Seq = 5000`, `ACK = 1001`, `Len = 0` (SYN consumes 1 seq number).
3. Client `ACK`: `Seq = 1001`, `ACK = 5001`, `Len = 0`.
4. Client sends **600 bytes** of HTTP request: `Seq = 1001`, `ACK = 5001`, `Len = 600`.
5. Client sends **400 more bytes**: `Seq = 1601`, `ACK = 5001`, `Len = 400`.
6. Server acknowledges both segments and replies with **1,200 bytes**:
   ```text
   Server Segment: Seq = 5001, ACK = 1001 + 600 + 400 = 2001, Len = 1200
   ```
7. Client acknowledges the 1,200-byte reply:
   ```text
   Client ACK: Seq = 2001, ACK = 5001 + 1200 = 6201, Len = 0
   ```

### Part B: Data Offset & Max Scaled Window
- **Data Offset:** If a TCP header has `Data Offset = 8` (`0b1000`), header length = `8 * 4 = 32` bytes (`20` bytes fixed + `12` bytes of options, e.g., 10-byte Timestamps + 2 bytes NOP padding).
- **Window Scale (RFC 7323):** The 16-bit Window field maxes out at `65,535` bytes. With the maximum Window Scale shift count `S = 14`:
  ```text
  Max Advertised Window = 65,535 * 2^14 = 65,535 * 16,384 = 1,073,725,440 bytes (~1.00 GiB)
  ```

## 7. Advantages, Disadvantages & Trade-Offs
- **Byte-Indexed Sequence Numbers:**
  - *Advantage:* Enables **repacketization**—if a segment is lost or coalesced, TCP can retransmit a different-sized chunk covering the same byte range.
  - *Disadvantage:* 32-bit sequence numbers wrap around every `4 GiB`; on 10+ Gbps links, wrap-around occurs in seconds (~3.44 s at 10 Gbps), requiring **PAWS** (Protection Against Wrapped Sequences via TCP Timestamps).
- **Extensible Options (up to 40 bytes):**
  - *Advantage:* Allowed TCP to evolve with `MSS`, `Window Scale`, `SACK`, and `Timestamps`.
  - *Disadvantage:* 40-byte limit is tight, and legacy middleboxes (firewalls/NATs) often strip or drop unfamiliar TCP options, making new kernel-level extensions hard to deploy.

## 8. Comparison Table
| Header Field | Size | TCP (RFC 9293) | UDP (RFC 768) |
| :--- | :---: | :--- | :--- |
| **Minimum Header** | — | 20 bytes (up to 60 B with options) | 8 bytes (fixed) |
| **Ports (Src / Dst)** | 16 + 16 bits | Yes | Yes |
| **Sequence / ACK Numbers** | 32 + 32 bits | Yes (byte-level ordering & ACKs) | No |
| **Header Length Field** | 4 bits (`Data Offset`) | Header length in 4-byte words | 16-bit total datagram length |
| **Flags** | 8 bits | `CWR, ECE, URG, ACK, PSH, RST, SYN, FIN` | None |
| **Window Size** | 16 bits | Advertised `rwnd` (flow control) | None |
| **Checksum** | 16 bits | Mandatory (pseudo-header + TCP + data) | Optional in IPv4, mandatory in IPv6 |
| **Options** | 0–40 bytes | `MSS`, `WScale`, `SACK`, `Timestamps` | None |

## 9. Real-World Usage
- **Common TCP Options Negotiated in `SYN`:**
  - **Kind 2 (`MSS`):** Prevents IP fragmentation by advertising `MTU - 40` (IPv4) or `MTU - 60` (IPv6).
  - **Kind 3 (`Window Scale`):** Essential for high-speed or high-latency WAN links (BDP > 64 KiB).
  - **Kind 4/5 (`SACK Permitted` / `SACK`):** Enabled by default on Linux, macOS, and Windows to avoid retransmitting already-received out-of-order segments.
  - **Kind 8 (`Timestamps`):** Enables accurate RTT measurement and PAWS on >=1 Gbps links.
- **Packet Inspection:** `tcpdump -nn -vv tcp` or Wireshark displays relative sequence numbers (`Seq=1`, `Ack=1`) by default, hiding the raw randomized 32-bit ISNs unless "Relative sequence numbers" is disabled.

## 10. Common Misconceptions
- **Misconception 1: "TCP guarantees timely delivery."**
  - *Correction:* False. TCP guarantees **reliable, ordered** delivery, **not** timely delivery. Retransmissions and congestion backoff can delay packets by hundreds of milliseconds or seconds.
- **Misconception 2: "Sequence numbers count packets/segments."**
  - *Correction:* Sequence numbers count **bytes**, not packets. A 1,000-byte segment advances the sequence number by `1000` (except `SYN` and `FIN`, which each consume `1` sequence number despite carrying no payload).
- **Misconception 3: "RFC 793 is still the current TCP specification."**
  - *Correction:* **RFC 9293** (August 2022) obsoleted RFC 793 and consolidated decades of TCP updates into the current baseline standard.

## 11. Quick Revision
- TCP (RFC 9293) provides a reliable, ordered **byte stream**—guaranteeing order and completeness, **not** timeliness.
- Header is `20` bytes minimum (`Data Offset = 5`) up to `60` bytes maximum (`Data Offset = 15`, 40 bytes options).
- 8 control flags in RFC 9293: `CWR`, `ECE`, `URG`, `ACK`, `PSH`, `RST`, `SYN`, `FIN`.
- Sequence numbers count **bytes**; `SYN` and `FIN` each consume `1` sequence number; pure `ACK`s consume `0`.
- 16-bit Window field maxes at `65,535` B without Window Scale, or `~1 GiB` with `S = 14`.
- **1-Minute Spoken Interview Answer:** "TCP, defined in RFC 9293, provides a connection-oriented, reliable, ordered byte stream—though it does not guarantee timely delivery. Its header is 20 to 60 bytes long, indicated by the 4-bit Data Offset field in 4-byte words. Every byte is numbered using 32-bit Sequence and Acknowledgment numbers, which provide cumulative acknowledgments, while `SYN` and `FIN` flags each consume one sequence number. The 16-bit Window field advertises receiver buffer space for flow control, and up to 40 bytes of TCP options negotiate critical features like MSS, Window Scaling, SACK, and Timestamps during the handshake."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the minimum and maximum size of a TCP header, and which field indicates its length?</summary>

- **Concise Answer (2–5 sentences):** A TCP header is **20 bytes** minimum and **60 bytes** maximum. The 4-bit **Data Offset** field specifies the header length in 32-bit (4-byte) words, ranging from `5` (`20` bytes) to `15` (`60` bytes, allowing up to `40` bytes of TCP options).
- **Go Deeper:** Because options can be variable-length (e.g., 2-byte `NOP` + `MSS` 4 bytes + `WScale` 3 bytes), TCP pads options with `NOP` (`0x01`) or `EOL` (`0x00`) to a multiple of 4 bytes.
- **Likely Follow-Up:** Why is there no "Total Length" field in the TCP header like in UDP? *Answer:* TCP calculates payload length from `IP Total Length - IP Header Length - TCP Data Offset * 4`.
- **Common Trap:** Saying the maximum TCP header is 40 bytes (40 bytes is the max *options* size, not total header size).
</details>

<details>
<summary>2. [Basic] Do TCP sequence numbers count segments or bytes? What about `SYN`, `FIN`, and pure `ACK`?</summary>

- **Concise Answer (2–5 sentences):** TCP sequence numbers count **bytes** in the stream, not segments. Both `SYN` and `FIN` consume **1 sequence number** each so their delivery can be explicitly acknowledged, whereas a pure `ACK` carrying zero payload consumes **0 sequence numbers**.
- **Go Deeper:** If a client sends `SYN` with `Seq = 100`, the server replies with `ACK = 101`. If the client then sends 500 bytes, `Seq = 101` and the server's next `ACK = 601`.
- **Likely Follow-Up:** Why do `SYN` and `FIN` consume a sequence number? *Answer:* Because `SYN` and `FIN` must be delivered reliably; giving them a sequence number lets the peer acknowledge them unambiguously.
- **Common Trap:** Incrementing the sequence number for a pure `ACK` packet (which causes infinite ACK loops if both sides did it!).
</details>

<details>
<summary>3. [Basic] Explain the purpose of `PSH`, `RST`, and `URG` flags.</summary>

- **Concise Answer (2–5 sentences):** `PSH` (Push) tells the sender/receiver TCP stack to flush buffered bytes immediately to the application rather than waiting to fill a full segment. `RST` (Reset) abruptly aborts a connection (e.g., when connecting to a closed port or recovering from a crash). `URG` marks data up to the Urgent Pointer as out-of-band urgent data.
- **Go Deeper:** In practice, `PSH` is set by modern stacks on the last segment of an application `write()`. `URG` is largely obsolete and behaves inconsistently across OSes (RFC 6093 recommends against new uses).
- **Likely Follow-Up:** When does a host send an `RST` instead of a `FIN`? *Answer:* When a packet arrives for a non-existent/closed port, when a connection times out or crashes, or when an application sets `SO_LINGER` with timeout `0`.
- **Common Trap:** Thinking `PSH` bypasses congestion control or guarantees lower network latency—it only affects OS socket buffering.
</details>

<details>
<summary>4. [Intermediate] Why is the Initial Sequence Number (ISN) randomized instead of starting at `0` or `1`?</summary>

- **Concise Answer (2–5 sentences):** Randomizing the ISN prevents two problems: (1) **stale segment collision**, where delayed packets from a recently closed connection on the same 4-tuple could be mistaken for valid data in a new connection, and (2) **blind spoofing / TCP hijacking**, where an off-path attacker guesses the next sequence number to inject forged data or `RST` packets.
- **Go Deeper:** RFC 9293 (and RFC 6528) recommends generating ISNs using a cryptographic hash of the 4-tuple plus a secret key and a monotonically increasing timer (`ISN = M + F(localip, localport, remoteip, remoteport, secretkey)`).
- **Likely Follow-Up:** Why do Wireshark and `tcpdump` often show `Seq=0` and `Seq=1`? *Answer:* They display *relative* sequence numbers normalized against the observed ISN for human readability.
- **Common Trap:** Saying ISN randomization encrypts the TCP stream (it only prevents blind sequence prediction, not eavesdropping).
</details>

<details>
<summary>5. [Intermediate] What is MSS, how is it calculated, and when is it negotiated?</summary>

- **Concise Answer (2–5 sentences):** **Maximum Segment Size (MSS)** is the largest TCP payload (in bytes) a host is willing to receive in a single segment. It is typically set to `Path MTU - IP Header - TCP Header`—for standard 1,500-byte Ethernet over IPv4 without options, `MSS = 1500 - 20 - 20 = 1460` bytes (or `1440` bytes over IPv6).
- **Go Deeper:** Each side advertises its MSS independently in the `SYN` (and `SYN-ACK`) options; it is *not* symmetric negotiation (one direction can have a different MSS if needed, though usually both use the minimum of local MTU-derived MSS and peer MSS).
- **Likely Follow-Up:** What happens if a router along the path has a smaller MTU (say 1,400 B) and packets have `DF=1` (Don't Fragment)? *Answer:* The router drops the packet and sends an ICMP "Fragmentation Needed" (IPv4) or "Packet Too Big" (IPv6) message so the sender lowers its segment size via PMTUD.
- **Common Trap:** Including the 20-byte TCP header inside MSS—MSS is *payload only*, unlike MTU which includes IP and TCP headers.
</details>

<details>
<summary>6. [Intermediate] How does the TCP Window Scale option overcome the 64 KiB window limit?</summary>

- **Concise Answer (2–5 sentences):** The TCP header's Window field is 16 bits (`0–65,535` bytes), which severely bottlenecks high-bandwidth or high-latency links. During the `SYN`/`SYN-ACK` handshake, both sides can exchange a **Window Scale** option containing a shift count `S` (`0–14`), multiplying the 16-bit advertised window by `2^S` for the rest of the connection.
- **Go Deeper:** With `S = 14`, the maximum window becomes `65,535 * 16,384 ≈ 1 GiB`. Note that `SYN` and `SYN-ACK` segments themselves always report an *unscaled* window; scaling takes effect on subsequent segments, and **both** sides must send the option for it to be enabled.
- **Likely Follow-Up:** Can Window Scale be turned on mid-connection? *Answer:* No; it is only valid in `SYN` and `SYN-ACK` segments.
- **Common Trap:** Assuming a `SYN` packet's Window field is already multiplied by `2^S`.
</details>

<details>
<summary>7. [Advanced] Why does TCP need PAWS (Protection Against Wrapped Sequences) on high-speed links?</summary>

- **Concise Answer (2–5 sentences):** TCP's 32-bit sequence space holds `2^32` bytes (~4 GiB). On a 10 Gbps link, a sender can transmit 4 GiB in just **3.44 seconds**—far shorter than the Maximum Segment Lifetime (MSL, 30–120 s)—meaning a delayed duplicate segment from an earlier wrap could match a current sequence number and corrupt the stream.
- **Go Deeper:** **PAWS** (RFC 7323) pairs the 32-bit sequence number with the **TCP Timestamps** option (`TSval` / `TSecr`). Any incoming segment with a timestamp older than the most recently accepted timestamp is silently dropped as stale, effectively extending sequence-number uniqueness across wraps.
- **Likely Follow-Up:** At 100 Gbps, how fast does the 32-bit sequence space wrap? *Answer:* About `0.34 seconds` (`343.6 ms`).
- **Common Trap:** Thinking TCP timestamps are wall-clock UTC time—they are opaque, monotonically increasing local clock ticks (e.g., 1 ms or 10 ms resolution).
</details>

<details>
<summary>8. [Advanced] How does TCP SACK (Selective Acknowledgment) improve recovery over cumulative ACKs?</summary>

- **Concise Answer (2–5 sentences):** Standard TCP ACKs are *cumulative*: if segment 2 is lost but segments 3, 4, and 5 arrive, the receiver can only keep sending `ACK = seg2_start`. Without SACK, the sender doesn't know which later segments arrived and may retransmit 3, 4, and 5 unnecessarily. With **SACK** (RFC 2018), the receiver lists up to 3–4 contiguous blocks of out-of-order bytes it already holds, so the sender retransmits *only* the missing holes.
- **Go Deeper:** Each SACK block requires 8 bytes (4-byte left edge + 4-byte right edge) plus 2 bytes of option header. Because the 40-byte TCP options space is often shared with 12 bytes of Timestamps (10B + 2B NOP), at most 3 SACK blocks fit in a single segment.
- **Likely Follow-Up:** Can a receiver later discard data it already SACKed? *Answer:* Technically allowed ("reneging") if under extreme memory pressure, though discouraged; senders still keep data until the *cumulative* ACK advances past it.
- **Common Trap:** Thinking SACK replaces cumulative ACKs—the standard `ACK` field in the TCP header remains cumulative; SACK is an *additive* option.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A TCP header has `Data Offset = 11` (decimal). How many bytes of TCP options are present?
   - **Solution:** Total TCP header = `11 * 4 = 44` bytes. Options + padding = `44 - 20 = 24` bytes.

2. **Problem:** Host A sends three 1,000-byte TCP segments starting at `Seq = 4000`. Segment 2 (`Seq = 5000..5999`) is lost, while Segments 1 and 3 arrive at Host B. Assuming SACK is enabled, what cumulative `ACK` and what SACK block does Host B return upon receiving Segment 3?
   - **Solution:**
     - Cumulative `ACK = 5000` (next expected byte).
     - SACK block = `[6000, 7000)` (indicating bytes `6000` through `6999` were received out of order).

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP)](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 7323: TCP Extensions for High Performance (Window Scale, Timestamps, PAWS)](https://datatracker.ietf.org/doc/html/rfc7323)
- [RFC 2018: TCP Selective Acknowledgment Options](https://datatracker.ietf.org/doc/html/rfc2018)

---
**Navigation:** [Previous: UDP](./01-udp.md) | [Module Index](./README.md) | [Next: TCP Handshake and Teardown](./03-tcp-handshake-and-teardown.md)
