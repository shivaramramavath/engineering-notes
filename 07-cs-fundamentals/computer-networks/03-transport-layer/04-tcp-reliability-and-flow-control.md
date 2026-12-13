# TCP Reliability and Flow Control

> **Summary:** TCP achieves reliable, ordered delivery via sequence numbers, cumulative/selective ACKs, and adaptive retransmission timers (RTO), while enforcing end-to-end flow control using a sliding receive window (`rwnd`) sized to match the Bandwidth-Delay Product (BDP).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [TCP Handshake and Teardown](./03-tcp-handshake-and-teardown.md) |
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
**TCP reliability** guarantees that every byte written by the sender is delivered **in order, without corruption or duplication**, using checksums, sequence numbers, cumulative ACKs (plus optional SACK), and retransmission timeouts (RTO). **TCP flow control** is an end-to-end mechanism where the receiver advertises its available buffer space (**`rwnd`**, receive window) in every ACK so a fast sender never overflows a slow receiver's OS socket buffer.

## 2. Why It Exists
- **Reliability:** IP drops, reorders, and duplicates packets; TCP masks all of that behind a clean byte stream (note: TCP guarantees *ordered* delivery, **not** *timely* delivery).
- **Flow Control vs. Congestion Control:** Even on an uncongested 10 Gbps LAN, if a server streams data faster than a client application calls `recv()`, the client's OS buffer will overflow and drop packets—wasting bandwidth on retransmissions. Flow control protects the **receiver**, whereas congestion control protects the **network**.

## 3. Intuition & Analogy
Imagine a **warehouse loading dock**:
- **Sliding Window (`rwnd`):** The receiving warehouse has a loading dock that holds 10 pallets (`rwnd = 10`). As the receiver moves 4 pallets inside (application reads data), it calls the sender: *"I've processed up to pallet #104, and I now have space for 8 more pallets."* The sender's window slides forward.
- **Zero Window:** If the dock is completely full (`rwnd = 0`), the sender pauses shipping and periodically sends tiny 1-byte **Zero Window Probes** to ask if space has opened up.
- **Bandwidth-Delay Product (BDP):** The number of pallets currently **in transit on the highway** between factory and warehouse. If the highway holds 50 pallets in flight, a 10-pallet dock forces trucks to sit idle waiting for acknowledgments.

## 4. How It Works
```text
Sender's Byte Stream:
[ 1..1000 | 1001..2000 | 2001..3000 | 3001..4000 | 4001..5000 | 5001..6000 ]
|--- ACKed ---|------ Sent, UnACKed ------|-- Usable Window --|-- Blocked --|
              ^                           ^                   ^
          SND.UNA                     SND.NXT          SND.UNA + min(rwnd, cwnd)
```

1. **Sliding Window & Effective Window:**
   - The sender may have at most `W = min(rwnd, cwnd)` unacknowledged bytes in flight at any time (`SND.NXT - SND.UNA <= min(rwnd, cwnd)`).
   - As cumulative ACKs arrive (`ACK` advances `SND.UNA`), the left edge slides right, freeing new bytes to be sent.
2. **Adaptive Retransmission Timeout (RTO — RFC 6298):**
   - TCP measures `SampleRTT` per segment and maintains a smoothed average (`SRTT`) and variance (`RTTVAR`):
     ```text
     SRTT   = (1 - alpha) * SRTT + alpha * SampleRTT        (alpha = 1/8)
     RTTVAR = (1 - beta)  * RTTVAR + beta * |SRTT - SampleRTT|  (beta = 1/4)
     RTO    = SRTT + max(G, 4 * RTTVAR)                     (min RTO typically 200 ms–1 s)
     ```
   - **Karn's Algorithm:** Do *not* update `SRTT` using retransmitted segments (ambiguity over whether the ACK is for the original or retransmission).
3. **Zero Window & Persist Timer:**
   - If the receiver advertises `rwnd = 0`, the sender stops transmitting and starts a **Persist Timer** to send **Zero Window Probes (ZWPs)** (1 byte) so a lost window-update ACK doesn't deadlock the connection.
4. **Bandwidth-Delay Product (BDP) & Throughput:**
   ```text
   BDP (bits)  = Bandwidth (bps) * RTT (seconds)
   BDP (bytes) = (Bandwidth (bps) * RTT (seconds)) / 8
   Max TCP Throughput (bps) <= (Window_Size_Bytes * 8) / RTT
   ```

```mermaid
flowchart LR
    S["Sender Buffer"] -->|"In-flight <= min(rwnd, cwnd)"| Net["Network Pipe (BDP = BW * RTT)"]
    Net -->|"Segments"| R["Receiver Buffer (rwnd)"]
    R -->|"ACK + updated rwnd"| S
    R -->|"App calls recv()"| App["Receiving Application"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`rwnd` (Receive Window)** | Receiver's advertised free buffer space (in bytes) for end-to-end flow control. |
| **Sliding Window** | Protocol mechanism allowing multiple unacknowledged bytes (`W`) in flight simultaneously to fill the network pipe. |
| **BDP (Bandwidth-Delay Product)** | Amount of data (in bits or bytes) needed in flight to keep a link 100% utilized (`BW * RTT`). |
| **RTO (Retransmission Timeout)** | Dynamic timer computed from `SRTT` and `RTTVAR` after which unacknowledged data is retransmitted. |
| **Zero Window Probe (ZWP)** | 1-byte probe sent periodically when `rwnd == 0` to prevent deadlock if a window-update ACK is lost. |
| **Nagle's Algorithm** | Coalesces small outbound writes into one MSS-sized segment while unACKed data is in flight (RFC 896). |
| **Delayed ACK** | Receiver waits briefly (up to 40–200 ms) to piggyback an ACK onto outgoing data or combine two ACKs. |
| **Silly Window Syndrome (SWS)** | Pathological state where tiny 1-byte window updates cause tiny segments; prevented by Clark's solution & Nagle's algorithm. |

## 6. Worked Example / Numerical
**Problem:** A server and client communicate over a `100 Mbps` WAN link with an `RTT = 50 ms`.
1. Calculate the **Bandwidth-Delay Product (BDP)** in bytes.
2. What is the **maximum TCP throughput** and **link utilization** if TCP Window Scaling is **disabled** (max `rwnd = 65,535` bytes)?
3. What is the **minimum Window Scale shift count `S`** (`0–14`) needed to achieve full `100 Mbps`?

**Step-by-step Solution:**
1. **Compute BDP:**
   ```text
   BDP (bits)  = 100 * 10^6 bps * 0.050 s = 5,000,000 bits
   BDP (bytes) = 5,000,000 / 8 = 625,000 bytes (610.35 KiB)
   ```
   To keep the 100 Mbps pipe 100% full, `625,000` bytes must be in flight per RTT.

2. **Max Throughput without Window Scaling (`rwnd = 65,535` B):**
   ```text
   Max Throughput = (65,535 bytes * 8 bits/byte) / 0.050 s
                  = 524,280 bits / 0.050 s
                  = 10,485,600 bps = 10.4856 Mbps
   Utilization    = 10.4856 / 100 = 10.49%
   ```
   Even with zero packet loss, an unscaled 16-bit window wastes nearly **90%** of the link!

3. **Minimum Window Scale Shift `S`:**
   We need `65,535 * 2^S >= 625,000`:
   ```text
   2^S >= 625,000 / 65,535 = 9.5369
   ```
   - For `S = 3`: `2^3 = 8` -> `65,535 * 8 = 524,280` B (< 625,000 B, insufficient).
   - For `S = 4`: `2^4 = 16` -> `65,535 * 16 = 1,048,560` B (>= 625,000 B, sufficient!).
   Minimum shift count **`S = 4`**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Sliding Window vs. Stop-and-Wait:**
  - *Advantage:* Keeps the network pipe full (`100%` utilization when `W >= BDP`), turning `O(1/RTT)` throughput into `O(W/RTT)`.
  - *Disadvantage:* Requires larger OS socket buffers (`SO_RCVBUF` / `SO_SNDBUF`) on both endpoints, increasing kernel memory per connection on high-BDP servers.
- **Nagle's Algorithm + Delayed ACK Interaction:**
  - *Trade-off:* Nagle's batches small writes; Delayed ACK waits to send ACKs. Combined, they can stall request-response apps by **40–200 ms per write**, which is why latency-sensitive apps (HTTP servers, Redis, SSH) set **`TCP_NODELAY`**.

## 8. Comparison Table
| Mechanism | Purpose | Controlled By | Trigger / Metric | Prevents |
| :--- | :--- | :--- | :--- | :--- |
| **Flow Control (`rwnd`)** | Protect receiver buffer | Receiver | Free space in `SO_RCVBUF` | Receiver buffer overflow |
| **Congestion Control (`cwnd`)** | Protect network links | Sender | Packet loss, ECN, RTT/delivery rate | Network router queue collapse |
| **Nagle's Algorithm** | Reduce tinygram overhead | Sender | UnACKed bytes in flight | Sending 1-byte packets per keystroke |
| **Delayed ACK** | Reduce pure ACK traffic | Receiver | 40–200 ms timer or 2nd segment | Excessive ACK packets |

## 9. Real-World Usage
- **Linux TCP Auto-Tuning:** `net.ipv4.tcp_rmem` and `net.ipv4.tcp_wmem` dynamically grow socket buffers up to `max` (e.g., 4–16 MiB) so high-BDP transfers saturate gigabit links without wasting RAM on idle connections.
- **`TCP_NODELAY`:** Enabled by default in Nginx, gRPC, PostgreSQL drivers, and Node.js/Go HTTP servers to disable Nagle's algorithm and avoid 40 ms Delayed-ACK stalls.
- **32-bit Sequence Wrap-Around Check:** On a 10 Gbps link, `2^32` bytes wrap in `(2^32 * 8) / 10^10 = 3.436` seconds—making TCP Timestamps (PAWS) mandatory for safe high-speed transfers.

## 10. Common Misconceptions
- **Misconception 1: "Flow control and congestion control are the same thing."**
  - *Correction:* Flow control (`rwnd`) is **receiver-driven** to prevent overflowing the receiver's socket buffer. Congestion control (`cwnd`) is **sender-driven** to prevent overloading intermediate routers. The actual send limit is `min(rwnd, cwnd)`.
- **Misconception 2: "A fast 10 Gbps link always gives 10 Gbps TCP throughput."**
  - *Correction:* Throughput is bounded by `Window_Size / RTT`. A 64 KiB buffer over a 100 ms transatlantic link is capped at `5.24 Mbps` regardless of link speed!
- **Misconception 3: "Zero Window (`rwnd = 0`) closes the connection."**
  - *Correction:* It only *pauses* transmission; the sender probes with ZWPs until the receiver's application drains the buffer and advertises a non-zero window.

## 11. Quick Revision
- TCP reliability uses sequence numbers, checksums, cumulative ACKs (+ SACK), and adaptive RTO (`SRTT + 4 * RTTVAR`).
- Flow control uses `rwnd` (receiver-advertised buffer space); effective send window is `min(rwnd, cwnd)`.
- `BDP = Bandwidth * RTT`; to saturate a link, `Window >= BDP` (requiring Window Scale on high-BDP links).
- `Zero Window (rwnd = 0)` triggers the Persist Timer + 1-byte Zero Window Probes.
- Nagle's algorithm + Delayed ACK can add 40–200 ms stalls; disable Nagle with `TCP_NODELAY` for low-latency RPC/HTTP.
- **1-Minute Spoken Interview Answer:** "TCP reliability ensures ordered, lossless delivery—not timely delivery—using byte-level sequence numbers, cumulative and selective ACKs, and an adaptive Retransmission Timeout based on smoothed RTT and RTT variance. End-to-end flow control uses the receiver's advertised `rwnd` so a fast sender doesn't overflow a slow receiver's buffer, while the sender limits in-flight bytes to `min(rwnd, cwnd)`. To saturate a network link, the window must be at least the Bandwidth-Delay Product (`Bandwidth * RTT`); otherwise, throughput is capped at `Window / RTT`, which is why TCP Window Scaling is essential on modern WANs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between flow control (`rwnd`) and congestion control (`cwnd`)?</summary>

- **Concise Answer (2–5 sentences):** Flow control (`rwnd`) is **receiver-driven** and prevents a fast sender from overflowing the receiving application's OS socket buffer. Congestion control (`cwnd`) is **sender-driven** and prevents the sender from overwhelming intermediate network routers and links. The sender caps unacknowledged bytes in flight at `min(rwnd, cwnd)`.
- **Go Deeper:** `rwnd` is explicitly transmitted in every TCP header's 16-bit Window field, whereas `cwnd` is a private local variable inside the sender's kernel—never sent on the wire.
- **Likely Follow-Up:** What happens if `rwnd` is 1 MB but `cwnd` is 14.6 KB? *Answer:* The sender can only have `14.6 KB` in flight (`min(rwnd, cwnd)`).
- **Common Trap:** Confusing `rwnd` and `cwnd`, or saying the receiver computes `cwnd`.
</details>

<details>
<summary>2. [Basic] What is the Bandwidth-Delay Product (BDP), and why does it matter for TCP?</summary>

- **Concise Answer (2–5 sentences):** BDP is `Bandwidth * RTT`, representing the maximum amount of data "in flight" on the network pipe at any instant. For TCP to achieve 100% link utilization, the sender's window (`min(rwnd, cwnd)`) must be at least as large as the BDP; otherwise, the sender finishes transmitting its window and sits idle waiting for ACKs.
- **Go Deeper:** Over a 1 Gbps link with 100 ms RTT, `BDP = 10^9 * 0.1 / 8 = 12.5 MB`. Without Window Scaling and large socket buffers (`tcp_rmem`/`tcp_wmem`), TCP cannot come close to 1 Gbps.
- **Likely Follow-Up:** How do you calculate maximum TCP throughput given a fixed window `W` and `RTT`? *Answer:* `Throughput <= (W * 8) / RTT`.
- **Common Trap:** Forgetting to convert bits to bytes (dividing by 8) when comparing BDP to `rwnd`.
</details>

<details>
<summary>3. [Basic] What happens when a receiver advertises `rwnd = 0` (Zero Window)?</summary>

- **Concise Answer (2–5 sentences):** When `rwnd = 0`, the sender immediately stops sending new data. To avoid a permanent deadlock if the receiver's subsequent window-update ACK is lost, the sender starts a **Persist Timer** and periodically sends 1-byte **Zero Window Probes (ZWPs)** until the receiver advertises a positive window.
- **Go Deeper:** Persistent `ZeroWindow` events in Wireshark usually indicate a slow or blocked receiving application (e.g., a database client paused in garbage collection or disk I/O) rather than a network issue.
- **Likely Follow-Up:** Why doesn't the sender just wait for the receiver to send an unsolicited ACK? *Answer:* Pure ACKs are not reliably transmitted in TCP—if that single window-update ACK were dropped, both sides would wait forever.
- **Common Trap:** Thinking `rwnd = 0` causes the sender to close the connection with `RST` or `FIN`.
</details>

<details>
<summary>4. [Intermediate] Why does the Nagle + Delayed ACK interaction cause latency spikes, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** Nagle's algorithm holds back small writes if unacknowledged data is in flight, waiting for an ACK. Delayed ACK holds back the ACK for 40–200 ms waiting for return data or a second segment. Together, in a write-write-read pattern, the sender waits for the receiver's ACK while the receiver waits for the sender's next write—causing a 40–200 ms stall per cycle.
- **Go Deeper:** The standard fix is setting **`TCP_NODELAY`** on the socket (disabling Nagle's algorithm) or batching writes in user space (`writev` / buffered I/O) before a single syscall.
- **Likely Follow-Up:** When is Nagle's algorithm actually beneficial? *Answer:* Interactive character-by-character protocols like Telnet/SSH over slow links, where sending a 41-byte packet for every 1-byte keystroke wastes 97% bandwidth.
- **Common Trap:** Blaming Delayed ACK alone or disabling Delayed ACK globally instead of setting `TCP_NODELAY` on the application socket.
</details>

<details>
<summary>5. [Intermediate] How does TCP compute RTO, and what is Karn's Algorithm?</summary>

- **Concise Answer (2–5 sentences):** TCP tracks an Exponentially Weighted Moving Average of RTT (`SRTT`) and its deviation (`RTTVAR`), setting `RTO = SRTT + max(G, 4 * RTTVAR)`. **Karn's Algorithm** states that TCP must *not* use retransmitted segments to update `SRTT`, because the sender cannot tell whether an incoming ACK corresponds to the original transmission or the retransmission.
- **Go Deeper:** If a sender accidentally included a retransmitted segment's short RTT (measured from the retransmission time), it would underestimate `SRTT` and trigger premature spurious retransmissions. Karn's algorithm also pairs with exponential RTO backoff on consecutive timeouts.
- **Likely Follow-Up:** Why does RTO use `4 * RTTVAR` instead of just `SRTT`? *Answer:* High jitter on wireless/WAN links would cause constant false timeouts if RTO tracked only the mean RTT.
- **Common Trap:** Computing `RTO` as a fixed constant like 1 second—RFC 6298 requires adaptive RTT estimation.
</details>

<details>
<summary>6. [Intermediate] Compare Stop-and-Wait, Go-Back-N, and Selective Repeat in the context of TCP.</summary>

- **Concise Answer (2–5 sentences):** Stop-and-Wait allows only 1 segment in flight (`cwnd = 1`), yielding terrible utilization on high-BDP links. Go-Back-N allows `N` segments in flight with cumulative ACKs, retransmitting everything from the lost segment onward. Selective Repeat allows out-of-order buffering and retransmits *only* the missing segment. Modern TCP with **SACK** behaves like a hybrid of Go-Back-N (cumulative ACK field) and Selective Repeat (SACK blocks + out-of-order buffering).
- **Go Deeper:** Without SACK, TCP receivers still buffer out-of-order segments, but the sender only sees duplicate cumulative ACKs and uses Fast Retransmit / NewReno to recover one loss per RTT.
- **Likely Follow-Up:** What is the sequence-space constraint for Selective Repeat? *Answer:* Window size `W <= 2^(n-1)` (half the sequence space) to avoid wrap-around ambiguity—which TCP easily satisfies with 32-bit sequence numbers + PAWS.
- **Common Trap:** Claiming TCP is purely Go-Back-N—modern TCP buffers out-of-order segments and uses SACK.
</details>

<details>
<summary>7. [Advanced] What is Silly Window Syndrome (SWS), and how do both sender and receiver prevent it?</summary>

- **Concise Answer (2–5 sentences):** Silly Window Syndrome occurs when a slow receiver frees tiny chunks (e.g., 10 bytes) and immediately advertises `rwnd = 10`, causing the sender to transmit tiny 10-byte segments with 40+ bytes of headers. **Clark's solution** (receiver side) prevents this by advertising `rwnd = 0` until free buffer space reaches `min(MSS, Buffer/2)`. **Nagle's algorithm** (sender side) prevents sending tiny segments until `MSS` bytes are available or all prior data is ACKed.
- **Go Deeper:** Without SWS avoidance on both sides, a connection stuck in SWS degrades throughput by >80% due to header overhead and interrupt load.
- **Likely Follow-Up:** Does `TCP_NODELAY` re-enable Silly Window Syndrome? *Answer:* No—Clark's receiver-side window advertisement rule still prevents tiny `rwnd` updates, and `TCP_NODELAY` only turns off Nagle's batching.
- **Common Trap:** Attributing SWS solely to the sender or solely to the receiver.
</details>

<details>
<summary>8. [Advanced] Why can't a 10 Gbps TCP connection run safely without TCP Timestamps (PAWS)?</summary>

- **Concise Answer (2–5 sentences):** At 10 Gbps (`1.25 GB/s`), TCP's `2^32` byte (~4.29 GB) sequence space wraps around in just **3.44 seconds**, which is much shorter than the Maximum Segment Lifetime (30–120 s). Without PAWS (RFC 7323 Timestamps), a delayed packet from 10 seconds earlier could arrive with a valid sequence number and silently corrupt the stream.
- **Go Deeper:** PAWS compares the 32-bit `TSval` in the TCP Timestamps option against the highest `TSval` seen so far; any older timestamp is dropped immediately.
- **Likely Follow-Up:** Does PAWS also help RTO calculation? *Answer:* Yes—having `TSval`/`TSecr` on every segment gives a fresh RTT sample per packet (not just one per RTT).
- **Common Trap:** Thinking Window Scale solves sequence wrap-around—Window Scale only enlarges `rwnd`, not the 32-bit sequence number space.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A `1 Gbps` link has an `RTT = 20 ms`. Calculate the BDP in bytes, and find the maximum throughput if `rwnd` is capped at `256 KiB` (`262,144` bytes).
   - **Solution:**
     - `BDP = (10^9 bps * 0.020 s) / 8 = 2,500,000 bytes` (`~2.38 MiB`).
     - `Max Throughput = (262,144 * 8) / 0.020 = 104,857,600 bps ≈ 104.86 Mbps` (`10.49%` of 1 Gbps).

2. **Problem:** Given `SRTT = 40 ms` and `RTTVAR = 10 ms`, a new `SampleRTT = 80 ms` arrives. Compute the updated `SRTT`, `RTTVAR`, and `RTO` (ignore clock granularity `G`).
   - **Solution:**
     - `RTTVAR = 0.75 * 10 + 0.25 * |40 - 80| = 7.5 + 10 = 17.5 ms`
     - `SRTT = 0.875 * 40 + 0.125 * 80 = 35 + 10 = 45 ms`
     - `RTO = 45 + 4 * 17.5 = 45 + 70 = 115 ms`

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP)](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 6298: Computing TCP's Retransmission Timer](https://datatracker.ietf.org/doc/html/rfc6298)
- [RFC 7323: TCP Extensions for High Performance](https://datatracker.ietf.org/doc/html/rfc7323)

---
**Navigation:** [Previous: TCP Handshake and Teardown](./03-tcp-handshake-and-teardown.md) | [Module Index](./README.md) | [Next: TCP Congestion Control](./05-tcp-congestion-control.md)
