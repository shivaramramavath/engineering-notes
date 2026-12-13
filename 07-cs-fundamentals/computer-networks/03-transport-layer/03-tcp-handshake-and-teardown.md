# TCP Handshake and Teardown

> **Summary:** TCP establishes a full-duplex connection via a 3-way handshake (`SYN`, `SYN-ACK`, `ACK`) to synchronize sequence numbers and options, and gracefully closes each direction independently via a 4-way teardown (`FIN`, `ACK`, `FIN`, `ACK`).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [TCP Segment and Header](./02-tcp-segment-and-header.md) |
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
The **TCP 3-way handshake** is the connection-establishment procedure (`SYN` -> `SYN-ACK` -> `ACK`) defined in **RFC 9293** where both peers exchange randomized Initial Sequence Numbers (ISNs), verify bidirectional reachability, and negotiate options (`MSS`, `Window Scale`, `SACK`). The **TCP 4-way teardown** (`FIN` -> `ACK`, `FIN` -> `ACK`) gracefully closes each half of the full-duplex stream independently.

## 2. Why It Exists
- **Why 3 messages (not 2) for setup?** Both sides must know the other's ISN *and* confirm that the peer actually received their own ISN. A 2-way handshake (`SYN` -> `SYN-ACK`) would leave the server uncertain whether the client received the server's `SYN-ACK` (or whether the `SYN` was a stale duplicate), risking half-open resource leaks.
- **Why 4 messages (not 2) for teardown?** TCP is **full-duplex**: when the client finishes sending data and sends `FIN`, the server may still have data to send back. Thus, the server acknowledges the client's `FIN` immediately (`ACK`, entering half-closed `CLOSE_WAIT`) and sends its own `FIN` only when it is ready to close its half.

## 3. Intuition & Analogy
- **3-Way Handshake (Phone Call):**
  1. Alice: *"Hello Bob, can you hear me? My starting page number is 100."* (`SYN`)
  2. Bob: *"Yes Alice, I hear you (expecting 101). Can you hear me? My starting page number is 500."* (`SYN-ACK`)
  3. Alice: *"Yes Bob, I hear you (expecting 501). Let's talk."* (`ACK`)
- **4-Way Teardown (Polite Goodbye):**
  1. Alice: *"I'm done talking."* (`FIN`)
  2. Bob: *"Got it, hang on while I finish my last sentence."* (`ACK`)
  3. Bob: *"Okay, I'm done talking too."* (`FIN`)
  4. Alice: *"Got it, goodbye!"* (`ACK`)

## 4. How It Works
```mermaid
sequenceDiagram
    participant C as Client (Active)
    participant S as Server (Passive)
    Note over C,S: 3-Way Handshake (1 RTT)
    C->>S: SYN (Seq=x)
    Note right of S: SYN_RCVD
    S-->>C: SYN-ACK (Seq=y, ACK=x+1)
    Note left of C: ESTABLISHED
    C->>S: ACK (Seq=x+1, ACK=y+1)
    Note right of S: ESTABLISHED
    Note over C,S: Data Transfer (Full-Duplex)
    Note over C,S: 4-Way Teardown
    C->>S: FIN (Seq=x+100)
    Note left of C: FIN_WAIT_1
    S-->>C: ACK (ACK=x+101)
    Note left of C: FIN_WAIT_2
    Note right of S: CLOSE_WAIT (Server can still send data!)
    S-->>C: FIN (Seq=y+200)
    Note right of S: LAST_ACK
    C->>S: ACK (ACK=y+201)
    Note left of C: TIME_WAIT (2*MSL)
    Note right of S: CLOSED
```

1. **3-Way Handshake:**
   - Client sends `SYN` with `Seq = x`.
   - Server allocates TCB/SYN-queue entry, responds with `SYN-ACK` (`Seq = y`, `ACK = x + 1`).
   - Client transitions to `ESTABLISHED` and sends `ACK` (`Seq = x + 1`, `ACK = y + 1`). Data can optionally piggyback on this third `ACK`!
2. **4-Way Teardown:**
   - Active closer sends `FIN` (`Seq = m`), stopping its own outbound writes (`shutdown(SHUT_WR)` or `close()`).
   - Passive closer replies with `ACK` (`ACK = m + 1`), entering `CLOSE_WAIT`. It can still transmit remaining data to the active closer (**half-close**).
   - When the passive closer's app calls `close()`, it sends `FIN` (`Seq = n`).
   - Active closer replies with `ACK` (`ACK = n + 1`) and enters `TIME_WAIT` for `2 * MSL`.
   - *(Note: If the passive closer has no more data to send, it can combine `ACK` + `FIN` into one `FIN-ACK` segment, making it a 3-packet teardown in practice.)*

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **3-Way Handshake** | `SYN` -> `SYN-ACK` -> `ACK` sequence that establishes a TCP connection in 1 RTT. |
| **SYN Queue** | Kernel queue holding half-open (`SYN_RCVD`) connections awaiting the client's final `ACK`. |
| **Accept Queue** | Kernel queue holding fully `ESTABLISHED` connections waiting for the server app to call `accept()`. |
| **Half-Close** | State where one side has sent `FIN` (stopped sending) but still receives data from the peer (`FIN_WAIT_2` / `CLOSE_WAIT`). |
| **Simultaneous Open / Close** | Rare valid case where both peers send `SYN` (or `FIN`) at the exact same time; RFC 9293 supports both cleanly. |
| **SYN Flood** | DoS attack sending many `SYN`s with spoofed IPs to exhaust the server's SYN queue; mitigated via **SYN cookies**. |
| **SYN Cookies** | Defense that encodes connection parameters into the server's ISN instead of allocating SYN-queue state before the final `ACK`. |
| **TCP Fast Open (TFO)** | RFC 7413 extension allowing application data in the initial `SYN` using a cryptographic cookie from a prior connection. |

## 6. Worked Example / Numerical
**Problem:** A client in New York connects to an HTTP/1.1 server in London with a one-way propagation delay of `35 ms` (and negligible transmission/processing delay). How long does it take from sending the initial `SYN` until the client receives the **first byte** of the HTTP response? How does that change if TLS 1.3 (1-RTT) is used?

**Step-by-step Solution:**
1. Compute the Round-Trip Time (RTT):
   ```text
   RTT = 2 * 35 ms = 70 ms
   ```
2. **Plain HTTP/1.1 over TCP:**
   - Client sends `SYN` (t = 0 ms), receives `SYN-ACK` (t = 70 ms).
   - Client sends `ACK` **piggybacked with HTTP `GET /`** (t = 70 ms).
   - Server processes `GET` and sends HTTP response; first byte arrives at client 1 RTT later:
   ```text
   Total time = 1 RTT (handshake) + 1 RTT (HTTP request/response) = 2 * 70 ms = 140 ms
   ```
3. **HTTPS (TCP + TLS 1.3):**
   - TCP handshake: `1 RTT` (`70 ms`).
   - TLS 1.3 handshake (`ClientHello` -> `ServerHello` + certs): `1 RTT` (`70 ms`).
   - HTTP `GET /` + response: `1 RTT` (`70 ms`).
   ```text
   Total time = 3 RTTs = 3 * 70 ms = 210 ms
   ```
   *(With TLS 1.3 0-RTT resumption or QUIC, this drops to 1–2 RTTs.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **3-Way Handshake:**
  - *Advantage:* Prevents stale duplicate `SYN`s from opening phantom connections and synchronizes options (`MSS`, `WScale`, `SACK`).
  - *Disadvantage:* Adds a mandatory `1 RTT` latency penalty before a single byte of application data is delivered (for standard TCP without TFO).
- **4-Way Teardown:**
  - *Advantage:* Supports graceful half-close so neither side loses in-flight data.
  - *Disadvantage:* Leaves the active closer in `TIME_WAIT` (`2 * MSL`), consuming a 4-tuple slot temporarily.

## 8. Comparison Table
| Event | Packets Exchanged | RTTs Before Data / Close | Key Feature |
| :--- | :--- | :---: | :--- |
| **TCP 3-Way Handshake** | `SYN`, `SYN-ACK`, `ACK` | 1 RTT | Synchronizes ISNs & options (`MSS`, `WScale`, `SACK`) |
| **TCP + TLS 1.3 Handshake** | TCP (3) + TLS 1.3 (2) | 2 RTTs | Adds encrypted key exchange & server authentication |
| **TCP 4-Way Teardown** | `FIN`, `ACK`, `FIN`, `ACK` | 1–2 RTTs | Allows independent half-close of each direction |
| **TCP Abrupt Reset** | `RST` (1 packet) | 0 RTT | Immediately destroys connection; drops buffered data |

## 9. Real-World Usage
- **Keep-Alive & Connection Pooling:** Because every new TCP connection costs `1 RTT` (plus `1 RTT` for TLS 1.3) and starts with a small congestion window, HTTP/1.1 `Connection: keep-alive`, HTTP/2 multiplexing, and database connection pools (PgBouncer, HikariCP) reuse established connections.
- **SYN Cookies in Linux (`net.ipv4.tcp_syncookies = 1`):** Automatically activates when the SYN queue fills up, protecting servers from SYN flood exhaustion without dropping legitimate clients.
- **Graceful Shutdown in Load Balancers:** Rolling deployments drain connections by sending `FIN` (or `Connection: close`) rather than `RST`, ensuring in-flight HTTP responses complete cleanly.

## 10. Common Misconceptions
- **Misconception 1: "The client cannot send data until after the server receives the 3rd `ACK`."**
  - *Correction:* The client enters `ESTABLISHED` as soon as it receives `SYN-ACK` and *can* piggyback data on the 3rd `ACK` segment itself (so the server receives the data after 1 RTT, not 1.5 RTTs).
- **Misconception 2: "A 4-way teardown always sends 4 separate packets."**
  - *Correction:* If the passive closer has no more data to send when it receives `FIN`, it often piggybacks its own `FIN` onto the `ACK` (`FIN-ACK`), reducing the teardown to **3 packets**.
- **Misconception 3: "Sending `FIN` closes the entire connection immediately."**
  - *Correction:* `FIN` only closes *one direction* (half-close). The sender can still read incoming data from the peer until the peer also sends `FIN`.

## 11. Quick Revision
- 3-way handshake (`SYN` -> `SYN-ACK` -> `ACK`) exchanges ISNs, verifies bidirectional reachability, and negotiates `MSS`, `WScale`, `SACK`, `Timestamps`.
- `SYN` and `FIN` each consume `1` sequence number.
- Client can piggyback application data on the 3rd `ACK` (total setup + 1st request/response = 2 RTTs).
- 4-way teardown (`FIN` -> `ACK`, `FIN` -> `ACK`) closes each direction independently, supporting half-close (`CLOSE_WAIT` / `FIN_WAIT_2`).
- SYN floods target the `SYN_RCVD` queue and are mitigated defensively using **SYN cookies**.
- **1-Minute Spoken Interview Answer:** "TCP establishes a connection using a 3-way handshake—`SYN`, `SYN-ACK`, `ACK`—which takes 1 RTT. This lets both sides exchange randomized Initial Sequence Numbers, prove bidirectional reachability, and negotiate options like MSS, Window Scale, and SACK. A 2-way handshake wouldn't be enough because the server wouldn't know if the client received its ISN. For teardown, TCP uses a 4-way `FIN`/`ACK` exchange because TCP is full-duplex: when one side sends `FIN`, it only closes its write half, entering half-close so the peer can finish sending any remaining data before sending its own `FIN`."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through the sequence and acknowledgment numbers in a TCP 3-way handshake.</summary>

- **Concise Answer (2–5 sentences):** Suppose the client picks `ISN = x` and the server picks `ISN = y`. (1) Client sends `SYN` with `Seq = x`. (2) Server replies with `SYN-ACK` having `Seq = y` and `ACK = x + 1`. (3) Client sends `ACK` with `Seq = x + 1` and `ACK = y + 1`.
- **Go Deeper:** Both `SYN` and `FIN` consume 1 sequence number so their arrival is explicitly acknowledged. The 3rd `ACK` itself consumes 0 sequence numbers unless it carries payload data.
- **Likely Follow-Up:** What if the 3rd `ACK` carries 100 bytes of HTTP data? *Answer:* Its header has `Seq = x + 1`, `ACK = y + 1`, `Len = 100`, and the server's next `ACK` will be `x + 101`.
- **Common Trap:** Forgetting that `SYN` consumes 1 sequence number and writing `ACK = x` instead of `x + 1`.
</details>

<details>
<summary>2. [Basic] Why is a 3-way handshake necessary instead of a 2-way handshake?</summary>

- **Concise Answer (2–5 sentences):** In a 2-way handshake (`SYN` -> `SYN-ACK`), the server has no confirmation that the client actually received the server's `SYN-ACK` (and its ISN `y`), nor whether the `SYN` was a delayed duplicate from an old connection. The 3rd `ACK` confirms both peers' sequence numbers and prevents phantom half-open connections.
- **Go Deeper:** This is a classic distributed-systems limitation (related to the Two Generals' Problem): 3 messages are the minimum required for both sides to agree on each other's initial state over an unreliable channel.
- **Likely Follow-Up:** What happens if a stale duplicate `SYN` arrives at the server? *Answer:* The server sends `SYN-ACK` with `ACK = old_x + 1`; the client sees an unexpected `ACK` and sends `RST`, aborting the phantom connection before any data is accepted.
- **Common Trap:** Saying "3-way handshake is needed to encrypt the connection" (standard TCP is unencrypted; TLS handles encryption).
</details>

<details>
<summary>3. [Basic] Why does TCP teardown take 4 steps instead of 3?</summary>

- **Concise Answer (2–5 sentences):** Because TCP is full-duplex, each direction of data flow must be closed independently. When the client sends `FIN`, it only means the client has finished sending; the server acknowledges that `FIN` (`ACK`) and may continue sending data until it is ready to send its own `FIN`, followed by the client's final `ACK`.
- **Go Deeper:** If the server has no more data to send, it can combine its `ACK` and `FIN` into a single `FIN-ACK` packet, collapsing the teardown into 3 packets.
- **Likely Follow-Up:** Which system call triggers a `FIN` without closing the socket for reading? *Answer:* `shutdown(fd, SHUT_WR)`.
- **Common Trap:** Saying 4-way teardown is strictly mandatory—it's 4 logical messages (`FIN/ACK` + `FIN/ACK`), which can be 3 packets on the wire if piggybacked.
</details>

<details>
<summary>4. [Intermediate] What is the difference between the SYN queue and the Accept queue on a TCP server?</summary>

- **Concise Answer (2–5 sentences):** The **SYN queue** (incomplete connection queue) holds connections in `SYN_RCVD` state that have sent `SYN` and are waiting for the final `ACK`. Once that `ACK` arrives, the kernel moves the connection to the **Accept queue** (`ESTABLISHED` state), where it waits for the application to call `accept()`.
- **Go Deeper:** In Linux, `listen(fd, backlog)` caps the Accept queue size (bounded by `net.core.somaxconn`), while `net.ipv4.tcp_max_syn_backlog` bounds the SYN queue. If the Accept queue is full, Linux by default drops incoming final `ACK`s (or sends `RST` if `tcp_abort_on_overflow = 1`).
- **Likely Follow-Up:** How can you tell if a server's Accept queue is overflowing? *Answer:* Check `ss -lnt` (`Recv-Q` vs `Send-Q` on a `LISTEN` socket) and `netstat -s | grep -i listen` for `ListenOverflows` / `ListenDrops`.
- **Common Trap:** Assuming `listen(fd, backlog)` only controls the SYN queue—in modern Linux (2.2+), `backlog` sets the **Accept queue** size.
</details>

<details>
<summary>5. [Intermediate] Explain how a SYN flood attack works and how SYN cookies defend against it.</summary>

- **Concise Answer (2–5 sentences):** In a SYN flood, an attacker sends massive numbers of `SYN` packets with spoofed source IPs. The server allocates SYN-queue memory for each `SYN_RCVD` entry and waits for `ACK`s that never arrive, exhausting the queue and blocking legitimate clients. **SYN cookies** mitigate this by storing no state on `SYN`; instead, the server encodes the client's MSS and timestamp into a cryptographic hash used as the server's ISN (`y`).
- **Go Deeper:** When a legitimate client returns the final `ACK` (`ACK = y + 1`), the server verifies `y` by recomputing the hash from the 4-tuple and secret key, and reconstructs the socket directly into the Accept queue.
- **Likely Follow-Up:** What is the downside of SYN cookies? *Answer:* The 32-bit ISN has limited bits to encode TCP options, so advanced options like `Window Scale` and `SACK` cannot be preserved unless encoded via TCP Timestamps (supported in modern Linux).
- **Common Trap:** Thinking SYN cookies block spoofed `SYN` packets—they don't block them, they simply avoid allocating server memory until the 3-way handshake completes.
</details>

<details>
<summary>6. [Intermediate] What happens if the server crashes right after sending `SYN-ACK`, or if the client's 3rd `ACK` is lost?</summary>

- **Concise Answer (2–5 sentences):** If the client's 3rd `ACK` is lost, the client thinks the connection is `ESTABLISHED` while the server remains in `SYN_RCVD`. The server retransmits `SYN-ACK` with exponential backoff until it gives up (or receives the client's first data segment, which also carries `ACK = y + 1` and completes the handshake!).
- **Go Deeper:** Because every TCP segment after `SYN` carries the `ACK` flag and `ACK = y + 1`, the first data packet from the client heals a lost 3rd `ACK` automatically.
- **Likely Follow-Up:** What if the client only waits to *receive* data (like an SSH banner) and never sends first? *Answer:* The server's `SYN-ACK` retransmission timer fires and the client replies with `ACK`.
- **Common Trap:** Assuming a lost 3rd `ACK` permanently deadlocks the connection.
</details>

<details>
<summary>7. [Advanced] What is TCP Fast Open (TFO), and why is it limited to idempotent requests?</summary>

- **Concise Answer (2–5 sentences):** **TCP Fast Open (RFC 7413)** lets a client send application data inside the initial `SYN` packet, saving 1 RTT on repeat connections by using a cryptographic TFO cookie issued during a previous handshake. However, because a `SYN` packet can be replayed by the network or an attacker, TFO must only be used with **idempotent** operations (like HTTP `GET`), never non-idempotent writes (like a payment `POST`).
- **Go Deeper:** In practice, TFO adoption on the public internet has been limited because many middleboxes/firewalls drop `SYN` packets that carry payload data or unfamiliar TCP options, leading QUIC (0-RTT) to largely supersede it.
- **Likely Follow-Up:** Why can't the server just reject replayed `SYN`s? *Answer:* A `SYN` opens a brand-new connection with no prior per-connection state; unless the server tracks every TFO payload globally, a replayed `SYN` looks like a fresh connection.
- **Common Trap:** Thinking TFO works on the *very first* connection to a server—it requires a prior connection to obtain the TFO cookie first.
</details>

<details>
<summary>8. [Advanced] What happens in a TCP Simultaneous Open, and is it valid?</summary>

- **Concise Answer (2–5 sentences):** Yes, it is valid per RFC 9293. If Peer A and Peer B send `SYN` to each other's exact `(IP, port)` at the same time, both transition `CLOSED` -> `SYN_SENT` -> `SYN_RCVD` upon receiving the peer's `SYN`, and both send `SYN-ACK`, resulting in a single shared `ESTABLISHED` connection (4 messages total, 1 RTT).
- **Go Deeper:** Simultaneous Open is rare in client-server architectures (since servers passively `listen`), but it is intentionally used in **UDP/TCP hole punching** for peer-to-peer NAT traversal.
- **Likely Follow-Up:** What about Simultaneous Close? *Answer:* Both sides send `FIN`, transition `FIN_WAIT_1` -> `CLOSING` upon receiving the peer's `FIN`, exchange `ACK`s, and both enter `TIME_WAIT`.
- **Common Trap:** Claiming Simultaneous Open creates two separate connections or triggers an `RST`.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Client (`ISN = 200`) connects to Server (`ISN = 900`). Client sends `250` bytes, Server replies with `400` bytes, and then Client initiates teardown. Write the `(Flags, Seq, ACK, Len)` for every segment in the connection.
   - **Solution:**
     1. `C -> S`: `SYN`, `Seq=200`, `Len=0`
     2. `S -> C`: `SYN-ACK`, `Seq=900`, `ACK=201`, `Len=0`
     3. `C -> S`: `ACK`, `Seq=201`, `ACK=901`, `Len=0`
     4. `C -> S`: `PSH,ACK`, `Seq=201`, `ACK=901`, `Len=250`
     5. `S -> C`: `PSH,ACK`, `Seq=901`, `ACK=451`, `Len=400`
     6. `C -> S`: `FIN,ACK`, `Seq=451`, `ACK=1301`, `Len=0`
     7. `S -> C`: `ACK`, `Seq=1301`, `ACK=452`, `Len=0`
     8. `S -> C`: `FIN,ACK`, `Seq=1301`, `ACK=452`, `Len=0`
     9. `C -> S`: `ACK`, `Seq=452`, `ACK=1302`, `Len=0`

2. **Problem:** A server has `RTT = 80 ms` to a client. How many RTTs and milliseconds does a TLS 1.3 HTTPS request take from `SYN` to receiving the first response byte?
   - **Solution:** `1 RTT (TCP) + 1 RTT (TLS 1.3) + 1 RTT (HTTP) = 3 RTTs = 240 ms`.

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP) — Section 3.5 Establishing & Closing a Connection](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://datatracker.ietf.org/doc/html/rfc4987)
- [RFC 7413: TCP Fast Open](https://datatracker.ietf.org/doc/html/rfc7413)

---
**Navigation:** [Previous: TCP Segment and Header](./02-tcp-segment-and-header.md) | [Module Index](./README.md) | [Next: TCP Reliability and Flow Control](./04-tcp-reliability-and-flow-control.md)
