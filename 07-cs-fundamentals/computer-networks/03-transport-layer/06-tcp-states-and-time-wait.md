# TCP States and TIME_WAIT

> **Summary:** Every TCP socket progresses through a deterministic 11-state finite state machine (RFC 9293), ending on the active closer in `TIME_WAIT` for `2 * MSL` to absorb delayed packets and ensure the peer received the final `ACK`.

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
The **TCP Finite State Machine (FSM)** defined in **RFC 9293** consists of **11 states** (`CLOSED`, `LISTEN`, `SYN_SENT`, `SYN_RCVD`, `ESTABLISHED`, `FIN_WAIT_1`, `FIN_WAIT_2`, `CLOSING`, `TIME_WAIT`, `CLOSE_WAIT`, `LAST_ACK`) that govern connection setup, data transfer, and teardown. **`TIME_WAIT`** is the final state on the **active closer** (the side that sent the first `FIN`), lasting **`2 * MSL`** (twice the Maximum Segment Lifetime—hardcoded to `60 seconds` on Linux).

## 2. Why It Exists
- **Why `TIME_WAIT` (`2 * MSL`) exists (two critical reasons):**
  1. **Reliable Final `ACK` Delivery:** If the active closer's final `ACK` (responding to the passive closer's `FIN`) is lost, the passive closer stays in `LAST_ACK` and retransmits its `FIN`. Because the active closer stayed in `TIME_WAIT`, it can resend the final `ACK` instead of sending `RST` (which would falsely error out the peer's close).
  2. **Preventing Stale Duplicate Segments:** Waiting `2 * MSL` ensures that any wandering, delayed packets from the old connection have expired from the network before the same 4-tuple `(src_ip, src_port, dst_ip, dst_port)` can be reused for a new connection.
- **Why `CLOSE_WAIT` exists:** Separates receiving the peer's `FIN` from the local application calling `close()`, enabling half-close—and making `CLOSE_WAIT` leaks a prime diagnostic signal for application bugs.

## 3. Intuition & Analogy
Imagine checking out of a hotel room and waiting in the lobby for 2 minutes (`TIME_WAIT`):
1. If the front desk calls out, *"Wait, we didn't hear you confirm the final receipt!"* (`retransmitted FIN`), you're still there to say *"Got it, thanks!"* (`ACK`).
2. You also give any delayed room-service deliveries from your stay time to clear out before the next guest checks into that exact same room number (4-tuple reuse).
By contrast, **`CLOSE_WAIT`** is like a guest who received the checkout notice (`FIN`), acknowledged it (`ACK`), and then **forgot to actually pack and leave** (application bug: forgot to call `close()` on the socket).

## 4. How It Works
```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: passive open (listen)
    CLOSED --> SYN_SENT: active open (send SYN)
    LISTEN --> SYN_RCVD: recv SYN / send SYN-ACK
    SYN_SENT --> ESTABLISHED: recv SYN-ACK / send ACK
    SYN_SENT --> SYN_RCVD: recv SYN / send SYN-ACK (simultaneous)
    SYN_RCVD --> ESTABLISHED: recv ACK
    ESTABLISHED --> FIN_WAIT_1: close() / send FIN
    ESTABLISHED --> CLOSE_WAIT: recv FIN / send ACK
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK
    FIN_WAIT_1 --> CLOSING: recv FIN / send ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    CLOSING --> TIME_WAIT: recv ACK
    TIME_WAIT --> CLOSED: 2 * MSL timeout
    CLOSE_WAIT --> LAST_ACK: close() / send FIN
    LAST_ACK --> CLOSED: recv ACK
```

- **Active Closer Path:** `ESTABLISHED` -> `FIN_WAIT_1` -> `FIN_WAIT_2` -> `TIME_WAIT` (`2 * MSL`) -> `CLOSED`.
- **Passive Closer Path:** `ESTABLISHED` -> `CLOSE_WAIT` -> `LAST_ACK` -> `CLOSED`.
- **Simultaneous Close Path:** Both sides go `ESTABLISHED` -> `FIN_WAIT_1` -> `CLOSING` -> `TIME_WAIT` -> `CLOSED`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MSL (Maximum Segment Lifetime)** | Maximum time a TCP segment can exist in the network before being discarded (RFC 9293 defines 120s; Linux uses 30s -> `2*MSL = 60s`). |
| **`TIME_WAIT`** | `2 * MSL` cooldown state on the active closer after sending the final `ACK`. |
| **`CLOSE_WAIT`** | Passive closer's state after receiving `FIN` and sending `ACK`, waiting for the local app to call `close()`. |
| **`FIN_WAIT_2`** | Active closer's state after its `FIN` is ACKed, waiting for the peer's `FIN`. |
| **`LAST_ACK`** | Passive closer's state after sending its own `FIN`, waiting for the active closer's final `ACK`. |
| **`CLOSING`** | Rare state entered when both peers send `FIN` simultaneously before receiving each other's `FIN`. |
| **Keepalive (`SO_KEEPALIVE`)** | Optional probe mechanism to detect dead/half-open peers after long idle periods. |

## 6. Worked Example / Numerical
**Problem:** A microservice makes short-lived, non-pooled HTTP/1.1 connections from a single client IP (`10.0.1.10`) to a single backend VIP (`10.0.2.20:8080`), closing each connection itself (active closer).
- Linux ephemeral port range: `32768–60999` (`28,232` ports).
- `TIME_WAIT` duration (`2 * MSL`): `60 seconds` (Linux default) vs `120 seconds` (if `MSL = 60s`).

Calculate the **maximum sustainable new connections per second** before ephemeral port exhaustion occurs.

**Step-by-step Solution:**
1. Each closed connection holds one ephemeral port in `TIME_WAIT` for `2 * MSL` seconds for that `(10.0.1.10, src_port, 10.0.2.20, 8080)` 4-tuple.
2. **At `TIME_WAIT = 60 s` (Linux default):**
   ```text
   Max sustainable rate = 28,232 ports / 60 s = 470.53 connections/sec
   ```
3. **At `TIME_WAIT = 120 s` (e.g., Windows/BSD default `MSL = 60 s`):**
   ```text
   Max sustainable rate = 28,232 ports / 120 s = 235.27 connections/sec
   ```
**Takeaway:** At just ~471 req/s without HTTP keep-alive/connection pooling, a client/proxy runs out of ephemeral ports!

## 7. Advantages, Disadvantages & Trade-Offs
- **`TIME_WAIT` (`2 * MSL`):**
  - *Advantage:* Prevents silent data corruption from delayed packets and guarantees clean peer closure.
  - *Disadvantage:* Consumes a 4-tuple slot (ephemeral port on clients/proxies) and ~200 bytes of kernel memory per socket for 60s.
- **Who Should Be the Active Closer?**
  - *Best Practice:* Let the **client** initiate `close()` whenever possible so `TIME_WAIT` sockets distribute across millions of client IPs rather than piling up on the server's ephemeral/connection table.

## 8. Comparison Table
| State | Who Enters It | Waiting For | Normal Duration | Common Diagnostic Meaning if Many |
| :--- | :--- | :--- | :--- | :--- |
| **`SYN_RCVD`** | Server | Final `ACK` from client | < 1 RTT | Possible SYN flood or dropped 3rd `ACK` |
| **`ESTABLISHED`** | Both | Data / `FIN` | Connection lifetime | Normal active traffic |
| **`FIN_WAIT_2`** | Active closer | Peer's `FIN` | Milliseconds | Peer hung or crashed without closing (`tcp_fin_timeout` cleans up) |
| **`CLOSE_WAIT`** | Passive closer | Local app `close()` | Microseconds | **Application bug (socket/FD leak!)** |
| **`TIME_WAIT`** | Active closer | `2 * MSL` timer | 60 s (Linux) | Normal high churn of short-lived outbound connections |

## 9. Real-World Usage
- **Debugging with `ss -tan state <state>`:**
  - `ss -tan state close-wait`: Immediately reveals if your Java/Python/Go service is leaking unclosed HTTP/DB client sockets.
  - `ss -tan state time-wait | wc -l`: Checks if a reverse proxy is churning short-lived upstream connections instead of using `keepalive`.
- **`net.ipv4.tcp_tw_reuse`:** Allows Linux *outbound clients* to safely reuse a `TIME_WAIT` 4-tuple if TCP Timestamps are enabled and >1 second has passed—safe because PAWS rejects stale packets. (Contrast with removed `tcp_tw_recycle`, which broke NAT!)

## 10. Common Misconceptions
- **Misconception 1: "Lots of `TIME_WAIT` sockets on a server means a socket leak."**
  - *Correction:* `TIME_WAIT` is normal TCP protocol behavior (especially if the server initiates `close()`, like HTTP/1.0 or `Connection: close`), and the kernel reclaims it automatically after `2 * MSL`. **`CLOSE_WAIT`** is the state that indicates an application socket leak!
- **Misconception 2: "`TIME_WAIT` prevents a restarted server from binding to port 80/443 unless `TIME_WAIT` expires."**
  - *Correction:* Only if `SO_REUSEADDR` is *not* set. Virtually all production servers (Nginx, Apache, Go `net/http`) set `SO_REUSEADDR` before `bind()`, allowing instant restart.
- **Misconception 3: "You should set `tcp_tw_recycle = 1` to clear `TIME_WAIT` fast."**
  - *Correction:* `tcp_tw_recycle` was **removed in Linux 4.12** because it tracked per-IP timestamps, causing packets from multiple users behind a shared NAT gateway to be dropped!

## 11. Quick Revision
- TCP has **11 states** (`CLOSED`, `LISTEN`, `SYN_SENT`, `SYN_RCVD`, `ESTABLISHED`, `FIN_WAIT_1`, `FIN_WAIT_2`, `CLOSING`, `TIME_WAIT`, `CLOSE_WAIT`, `LAST_ACK`).
- Active closer: `FIN_WAIT_1` -> `FIN_WAIT_2` -> `TIME_WAIT` (`2 * MSL`, 60 s on Linux) -> `CLOSED`.
- Passive closer: `CLOSE_WAIT` -> `LAST_ACK` -> `CLOSED`.
- `TIME_WAIT` exists to (1) retransmit lost final `ACK`s and (2) let stale segments expire (`2 * MSL`).
- High **`CLOSE_WAIT`** = app forgot to call `close()` (FD leak). High **`TIME_WAIT`** = short-lived connection churn on the active closer.
- **1-Minute Spoken Interview Answer:** "TCP connections move through an 11-state machine. During teardown, the active closer goes through `FIN_WAIT_1`, `FIN_WAIT_2`, and lands in `TIME_WAIT` for `2 * MSL`—60 seconds on Linux—before returning to `CLOSED`, while the passive closer goes through `CLOSE_WAIT` and `LAST_ACK`. `TIME_WAIT` exists for two reasons: first, so the active closer can resend the final `ACK` if it was lost and the peer retransmits `FIN`; and second, to let any delayed segments from the old connection expire before the 4-tuple is reused. In production, a buildup of `CLOSE_WAIT` sockets signals an application bug leaking file descriptors, whereas `TIME_WAIT` buildup signals high churn of short-lived connections."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the two reasons `TIME_WAIT` lasts for `2 * MSL`?</summary>

- **Concise Answer (2–5 sentences):** First, it ensures the passive closer cleanly finishes closing: if the active closer's final `ACK` is lost, the passive closer retransmits `FIN`, and the active closer is still around in `TIME_WAIT` to resend `ACK` rather than sending `RST`. Second, waiting `2 * MSL` guarantees that all delayed segments from the old connection have expired from the network before the same 4-tuple is reused.
- **Go Deeper:** Why `2 * MSL` instead of `1 * MSL`? Because the final `ACK` could take up to `1 MSL` to reach the peer (or be lost), and a retransmitted `FIN` from the peer could take another `1 MSL` to arrive back.
- **Likely Follow-Up:** What is `MSL` on Linux? *Answer:* Linux hardcodes `TCP_TIMEWAIT_LEN` to `60 seconds` (effectively `MSL = 30 s`), whereas RFC 9293 suggests `2 minutes` (`120 s`) MSL (`2*MSL = 4 minutes`).
- **Common Trap:** Giving only one of the two reasons (forgetting either the lost final `ACK` or stale packet expiration).
</details>

<details>
<summary>2. [Basic] Which side enters `TIME_WAIT`—the client or the server?</summary>

- **Concise Answer (2–5 sentences):** Whichever side performs the **active close** (sends the first `FIN`) enters `TIME_WAIT`—regardless of whether it is the client or the server. If both close simultaneously, *both* enter `TIME_WAIT`.
- **Go Deeper:** In well-designed HTTP architectures, clients are encouraged to close idle keep-alive connections so `TIME_WAIT` state stays distributed on client machines rather than accumulating on servers.
- **Likely Follow-Up:** What happens if a server is forced to actively close thousands of connections per second? *Answer:* It accumulates `TIME_WAIT` entries, though inbound `TIME_WAIT` sockets don't consume ephemeral ports—only outbound connections do.
- **Common Trap:** Saying "only the client ever enters `TIME_WAIT`."
</details>

<details>
<summary>3. [Basic] You run `ss -tan` and see 10,000 sockets in `CLOSE_WAIT`. What is wrong?</summary>

- **Concise Answer (2–5 sentences):** Your application has a **socket / file descriptor leak**. `CLOSE_WAIT` means the remote peer already sent `FIN` and the kernel already replied with `ACK`, so the kernel is waiting indefinitely for your application process to call `close()` on those sockets.
- **Go Deeper:** Common causes include missing `finally` / `defer resp.Body.Close()` blocks, unhandled exceptions before closing DB/HTTP connections, or thread-pool deadlocks preventing socket cleanup.
- **Likely Follow-Up:** Will restarting the OS TCP timers clear `CLOSE_WAIT`? *Answer:* No—only the process calling `close()` (or killing/restarting the process) clears `CLOSE_WAIT`.
- **Common Trap:** Confusing `CLOSE_WAIT` with `TIME_WAIT` and trying to tune kernel `tcp_fin_timeout` (which only affects `FIN_WAIT_2`, not `CLOSE_WAIT`!).
</details>

<details>
<summary>4. [Intermediate] Trace the exact states of both Client and Server during a normal 4-way teardown.</summary>

- **Concise Answer (2–5 sentences):** Assuming Client initiates close: Client calls `close()`, sends `FIN`, and moves `ESTABLISHED -> FIN_WAIT_1`. Server receives `FIN`, sends `ACK`, and moves `ESTABLISHED -> CLOSE_WAIT`. Client receives `ACK` and moves `FIN_WAIT_1 -> FIN_WAIT_2`. When Server calls `close()`, it sends `FIN` and moves `CLOSE_WAIT -> LAST_ACK`. Client receives `FIN`, sends `ACK`, and moves `FIN_WAIT_2 -> TIME_WAIT` (`2*MSL`), while Server receives `ACK` and moves `LAST_ACK -> CLOSED`.
- **Go Deeper:** If Server has no data to send, it can combine `ACK` + `FIN`, moving Client directly `FIN_WAIT_1 -> TIME_WAIT` (skipping `FIN_WAIT_2` visibly).
- **Likely Follow-Up:** What if the peer crashes while the active closer is in `FIN_WAIT_2`? *Answer:* Linux's `net.ipv4.tcp_fin_timeout` (default 60 s) cleans up orphaned `FIN_WAIT_2` sockets that never receive a `FIN`.
- **Common Trap:** Putting the passive closer into `TIME_WAIT` instead of `LAST_ACK`.
</details>

<details>
<summary>5. [Intermediate] How can you mitigate `TIME_WAIT` exhaustion on a high-throughput reverse proxy?</summary>

- **Concise Answer (2–5 sentences):** The best fix is eliminating short-lived connection churn using **upstream connection pooling / HTTP keep-alive**. If short-lived connections are unavoidable, you can: (1) widen `ip_local_port_range` (`1024–65535`), (2) bind multiple outbound source IPs to multiply the 4-tuple space, or (3) enable `net.ipv4.tcp_tw_reuse = 1` (for outbound connections with TCP Timestamps).
- **Go Deeper:** `tcp_tw_reuse` is safe for *outbound* client connections because PAWS/Timestamps distinguish new connections from stale segments after 1 second. Never try to use the obsolete `tcp_tw_recycle` (removed in Linux 4.12).
- **Likely Follow-Up:** Does `tcp_max_tw_buckets` speed up `TIME_WAIT`? *Answer:* If `TIME_WAIT` sockets exceed `tcp_max_tw_buckets`, the kernel immediately destroys the oldest ones (logging a warning), which trades protocol safety for memory protection.
- **Common Trap:** Recommending `SO_LINGER` with `l_onoff=1, l_linger=0`—that sends `RST` instead of `FIN`, bypassing `TIME_WAIT` at the cost of risking lost in-flight data and stale-packet corruption.
</details>

<details>
<summary>6. [Intermediate] What is the difference between `FIN_WAIT_2` and `CLOSE_WAIT`?</summary>

- **Concise Answer (2–5 sentences):** `FIN_WAIT_2` is on the **active closer** (waiting for the *remote peer* to send its `FIN`), whereas `CLOSE_WAIT` is on the **passive closer** (waiting for the *local application* to call `close()`). Both represent the half-closed phase of the connection.
- **Go Deeper:** In `FIN_WAIT_2`, the active closer can still read data sent by the peer. In `CLOSE_WAIT`, the passive closer can still write data to the peer.
- **Likely Follow-Up:** Which one has a kernel timeout (`tcp_fin_timeout`)? *Answer:* `FIN_WAIT_2` (for orphaned sockets); `CLOSE_WAIT` has no kernel timeout because the local process still owns the file descriptor.
- **Common Trap:** Mixing up which side enters `FIN_WAIT_2` vs `CLOSE_WAIT`.
</details>

<details>
<summary>7. [Advanced] What happens if a new `SYN` arrives at a host that still has a matching 4-tuple in `TIME_WAIT`?</summary>

- **Concise Answer (2–5 sentences):** Per RFC 1122 / RFC 6191 and Linux behavior, if the incoming `SYN` has a sequence number strictly greater than the last sequence number of the `TIME_WAIT` connection (or a newer TCP Timestamp via PAWS), the host may accept the `SYN` and transition directly to `SYN_RCVD` (reincarnating the connection safely). Otherwise, it is ignored or reset.
- **Go Deeper:** This is why `TIME_WAIT` is far less fatal for *servers* receiving connections from clients that increment ISNs monotonically or use Timestamps, whereas *clients* cannot pick an ephemeral port already in `TIME_WAIT` unless `tcp_tw_reuse` is enabled.
- **Likely Follow-Up:** What if a stale packet from the *old* connection hits the reincarnated connection? *Answer:* Because the new ISN is higher (and Timestamps are newer), PAWS drops the stale packet.
- **Common Trap:** Assuming a `TIME_WAIT` socket unconditionally rejects every `SYN` on that 4-tuple under all circumstances.
</details>

<details>
<summary>8. [Advanced] How does TCP Keepalive (`SO_KEEPALIVE`) work, and why is it disabled by default?</summary>

- **Concise Answer (2–5 sentences):** TCP Keepalive sends periodic empty (or 1-byte) probe packets with `Seq = SND.NXT - 1` after a connection has been idle for `tcp_keepalive_time` (default 2 hours on Linux). If the peer is alive, it replies with an `ACK`; after `tcp_keepalive_probes` (default 9) missed probes spaced `tcp_keepalive_intvl` (75 s) apart, the kernel drops the dead connection.
- **Go Deeper:** It is disabled by default because sending probes over idle connections wastes bandwidth/battery (especially on mobile) and can tear down healthy connections during temporary routing blips. Applications like SSH, PostgreSQL, or gRPC often use shorter keepalive intervals or application-level heartbeats.
- **Likely Follow-Up:** Why does a keepalive probe use `Seq = SND.NXT - 1`? *Answer:* So the peer recognizes it as an already-acknowledged byte (forcing an `ACK` reply) without injecting a phantom byte into the application stream.
- **Common Trap:** Confusing **TCP Keepalive** (detecting dead peers on idle sockets) with **HTTP Keep-Alive** (reusing one TCP connection for multiple HTTP requests).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A load-testing client on Linux (`28,232` ephemeral ports) opens and closes connections to `10.0.0.5:80` at `600 connections/sec`. With `TIME_WAIT = 60 s`, how many seconds until ephemeral ports are exhausted?
   - **Solution:** `28,232 ports / 600 conn/s ≈ 47.05 seconds`. After ~47 seconds, all ephemeral ports are stuck in `TIME_WAIT` and `connect()` fails with `EADDRNOTAVAIL`.

2. **Problem:** Identify the TCP state of Host A in each scenario:
   - (a) Host A sent `SYN`, hasn't received `SYN-ACK` yet.
   - (b) Host A received `FIN`, sent `ACK`, hasn't called `close()` yet.
   - (c) Host A sent `FIN`, received `ACK`, waiting for peer's `FIN`.
   - **Solution:** (a) `SYN_SENT`, (b) `CLOSE_WAIT`, (c) `FIN_WAIT_2`.

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP) — Section 3.3.2 & 3.6](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 6191: Reducing the TIME-WAIT State Using TCP Timestamps](https://datatracker.ietf.org/doc/html/rfc6191)
- [Linux `tcp(7)` Manual Page](https://man7.org/linux/man-pages/man7/tcp.7.html)

---
**Navigation:** [Previous: TCP Congestion Control](./05-tcp-congestion-control.md) | [Module Index](./README.md) | [Next: TCP vs UDP](./07-tcp-vs-udp.md)
