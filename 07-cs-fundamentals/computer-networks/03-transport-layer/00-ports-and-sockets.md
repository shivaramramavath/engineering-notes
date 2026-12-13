# Ports and Sockets

> **Summary:** Ports are 16-bit logical endpoints (`0–65535`) that demultiplex traffic to specific processes on a host, while a socket is the OS-level communication endpoint bound to an IP address, protocol, and port.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Network Layer Module](../02-network-layer/README.md) |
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
A **port** is a 16-bit unsigned integer (`0` to `65,535`) in the transport-layer header (TCP or UDP) that identifies a specific application or service on a host. A **socket** is the operating system's programming abstraction and kernel endpoint for network communication, identified by an IP address, a transport protocol, and a port number—and for connected streams like TCP, uniquely demultiplexed by a **5-tuple**: `(protocol, source IP, source port, destination IP, destination port)`.

## 2. Why It Exists
The Network Layer (IP) only delivers packets from **host to host** using IP addresses. However, a single machine simultaneously runs dozens of networked applications (a web browser, an SSH session, a database client, DNS queries). Without transport-layer ports and sockets:
- The OS kernel would not know which process should receive an incoming IP packet.
- Multiple browser tabs could not talk to the same web server concurrently without colliding.
- Multiplexing (combining data from multiple processes onto one NIC) and demultiplexing (delivering incoming segments to the right process) would be impossible.

## 3. Intuition & Analogy
Think of an **IP address** as the **street address of an apartment building**, and a **port number** as the **apartment number**:
- Mail (IP packets) arrives at the building's mailroom (the OS kernel's network stack).
- The mailroom clerk (transport layer) reads the apartment number (destination port) and places the letter into the right tenant's mailbox (the socket receive buffer).
- **Ephemeral ports** are like temporary P.O. boxes assigned to you when you send a letter and expect a reply, whereas **well-known ports** (like `443` for HTTPS) are permanent, published office numbers.

## 4. How It Works
1. **Server Binding (`socket` -> `bind` -> `listen`):** A server creates a listening socket and binds it to a local IP (e.g., `0.0.0.0` for all interfaces) and a well-known or registered port (e.g., `443`).
2. **Client Ephemeral Port Allocation:** When a client calls `connect()`, the OS automatically assigns an unused **ephemeral port** (e.g., `51432`) from the local ephemeral range.
3. **Multiplexing (Outbound):** Multiple processes pass data to their sockets; the transport layer wraps each payload with its source/destination port and hands it to IP.
4. **Demultiplexing (Inbound):**
   - **UDP (2-tuple demultiplexing):** The kernel looks up the destination `(destination IP, destination port)` to find the matching UDP socket. Packets from different senders to the same port land in the same socket.
   - **TCP (4-tuple/5-tuple demultiplexing):** The kernel matches `(src IP, src port, dst IP, dst port)` (with protocol = TCP). Two clients connecting to port `443` on the same server get **distinct connected sockets** because their `(src IP, src port)` pairs differ.

```mermaid
flowchart LR
    C1["Client A (10.0.0.5:51001)"] -->|"Dst: 203.0.113.10:443"| K["Server OS Kernel (Demux by 4-tuple)"]
    C2["Client B (10.0.0.8:51001)"] -->|"Dst: 203.0.113.10:443"| K
    K -->|"Socket 1 (10.0.0.5:51001 -> :443)"| W1["Worker Thread / FD 12"]
    K -->|"Socket 2 (10.0.0.8:51001 -> :443)"| W2["Worker Thread / FD 13"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Port Number** | 16-bit unsigned integer (`0–65535`) identifying a transport endpoint on a host. |
| **Well-Known Ports (`0–1023`)** | IANA-assigned system ports for standard services (e.g., `22` SSH, `53` DNS, `80` HTTP, `443` HTTPS); often require root/privileged binding on Unix-like OSes. |
| **Registered Ports (`1024–49151`)** | IANA-registered ports for user-space applications and databases (e.g., `3306` MySQL, `5432` PostgreSQL, `6379` Redis). |
| **Ephemeral Ports (`49152–65535` IANA)** | Short-lived client-side source ports dynamically assigned by the OS; Linux defaults to `32768–60999`. |
| **Socket** | OS kernel abstraction (exposed as a file descriptor on POSIX) representing one endpoint of a network connection. |
| **5-Tuple** | `(protocol, src_ip, src_port, dst_ip, dst_port)` uniquely identifying a TCP flow on the network. |
| **Multiplexing / Demultiplexing** | Gathering data from multiple sockets into IP packets (mux) and routing incoming segments to the correct socket (demux). |
| **Socket Pair** | The 4-tuple `(src_ip, src_port, dst_ip, dst_port)` for a given transport protocol. |

## 6. Worked Example / Numerical
**Problem:** A Linux load balancer with a single public IP (`198.51.100.10`) opens outbound TCP connections to a single backend server (`10.0.1.50:8080`). Using Linux's default ephemeral port range (`32768–60999`), what is the maximum number of concurrent TCP connections it can maintain to that single backend `(IP, port)`? How does that change if there are 4 backend servers?

**Step-by-step Solution:**
1. Count available ephemeral source ports on Linux:
   ```text
   Ephemeral ports = 60999 - 32768 + 1 = 28,232 ports
   ```
2. For a single `(src_ip, dst_ip, dst_port)` = `(198.51.100.10, 10.0.1.50, 8080)`, the only varying field in the 4-tuple is `src_port`.
   ```text
   Max concurrent connections to 1 backend = 28,232
   ```
3. If the load balancer connects to **4 different backend servers** (`10.0.1.50:8080` through `10.0.1.53:8080`), each backend has a different `dst_ip`, so the 4-tuple remains unique even when reusing the same `src_port`:
   ```text
   Max concurrent connections across 4 backends = 4 * 28,232 = 112,928
   ```

## 7. Advantages, Disadvantages & Trade-Offs
- **16-bit Port Space (`65,536` ports):**
  - *Advantage:* Tiny fixed header overhead (only 2 bytes for source port + 2 bytes for destination port).
  - *Disadvantage:* Can cause **ephemeral port exhaustion** on high-volume proxies, NAT gateways, or load testers talking to a single destination `(IP, port)`.
- **OS-Managed Ephemeral Allocation vs Explicit Bind:**
  - *Advantage:* Clients don't need manual port coordination.
  - *Trade-off:* Connections in `TIME_WAIT` temporarily hold the 4-tuple, reducing sustainable connection-creation rate unless `SO_REUSEADDR` / multiple client IPs are used.

## 8. Comparison Table
| Port Range | Range Values | Count | Typical Use | Privilege Needed (Linux) |
| :--- | :--- | :---: | :--- | :--- |
| **Well-Known (System)** | `0–1023` | 1,024 | HTTP (`80`), HTTPS (`443`), SSH (`22`), DNS (`53`) | Yes (`CAP_NET_BIND_SERVICE` / root, unless `ip_unprivileged_port_start` lowered) |
| **Registered (User)** | `1024–49151` | 48,128 | PostgreSQL (`5432`), MySQL (`3306`), Redis (`6379`) | No |
| **Dynamic / Ephemeral (IANA)** | `49152–65535` | 16,384 | Temporary client-side source ports | No (OS-assigned) |
| **Linux Default Ephemeral** | `32768–60999` | 28,232 | `net.ipv4.ip_local_port_range` default | No (OS-assigned) |

## 9. Real-World Usage
- **Linux Inspection:** `ss -tulnp` or `lsof -i` lists active listening and established sockets mapped to process IDs (PIDs) and file descriptors.
- **Reverse Proxies (Nginx / HAProxy / Envoy):** High-throughput proxies often bind multiple outbound source IPs or expand `net.ipv4.ip_local_port_range` (`1024 65535`) to avoid ephemeral port exhaustion against a single upstream VIP.
- **Port 0 in `bind()`:** Passing port `0` to `bind()` asks the OS kernel to pick any available ephemeral port—commonly used in unit tests, RPC callbacks, and FTP passive mode.

## 10. Common Misconceptions
- **Misconception 1: "A server can only handle 65,535 concurrent TCP connections on port 443."**
  - *Correction:* False. A server on port `443` identifies connections by the **4-tuple** `(client_ip, client_port, server_ip, 443)`. Millions of clients with different `(client_ip, client_port)` pairs can connect simultaneously to the same port `443`—limited only by RAM, file descriptor limits (`ulimit -n`), and CPU.
- **Misconception 2: "A socket and a port are the same thing."**
  - *Correction:* A port is just a 16-bit number in a packet header. A socket is an OS kernel object (and file descriptor) that holds state, send/receive buffers, and the bound address/port.
- **Misconception 3: "Port numbers are hardware interfaces on the NIC."**
  - *Correction:* Transport ports are purely software/logical identifiers in the OS network stack, unrelated to physical Ethernet switch ports.

## 11. Quick Revision
- Ports are 16-bit integers (`0–65535`) enabling process-level multiplexing/demultiplexing over IP.
- Ranges: Well-known (`0–1023`), Registered (`1024–49151`), Dynamic/Ephemeral (`49152–65535` IANA; `32768–60999` Linux default).
- UDP demultiplexes by `(dst_ip, dst_port)` (2-tuple); TCP demultiplexes by `(src_ip, src_port, dst_ip, dst_port)` (4-tuple).
- A single server port (e.g., `443`) can accept millions of concurrent TCP connections from distinct client `(IP, port)` pairs.
- Ephemeral port exhaustion occurs on the *client/proxy* side when opening >28k–64k connections to the *same* `(dst_ip, dst_port)`.
- **1-Minute Spoken Interview Answer:** "An IP address delivers packets to a host, while a 16-bit port number (`0–65535`) delivers segments to a specific application on that host. A socket is the OS kernel endpoint—represented as a file descriptor—that ties a process to a protocol, IP, and port. UDP demultiplexes incoming datagrams using the destination IP and port, whereas TCP demultiplexes using the full 4-tuple of source IP, source port, destination IP, and destination port. Because of this 4-tuple, a web server on port 443 isn't limited to 65,535 clients—it can handle millions of concurrent connections from different client IPs and ports, limited only by memory and file descriptors."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a port and a socket?</summary>

- **Concise Answer (2–5 sentences):** A port is a 16-bit integer (`0–65535`) carried in TCP/UDP headers to identify a service or endpoint on a host. A socket is an OS-level communication endpoint (exposed as a file descriptor) that combines an IP address, protocol, port, and kernel buffers/state. Multiple TCP sockets can share the same local port (e.g., port `443`) as long as their remote `(IP, port)` differs.
- **Go Deeper:** On POSIX systems, `socket()` creates an unbound kernel structure, `bind()` attaches a local `(IP, port)`, `listen()` marks it passive, and `accept()` returns a *new* connected socket file descriptor for each incoming client while the listening socket remains on the same port.
- **Likely Follow-Up:** What happens if two processes try to `bind()` to the same `(IP, port, protocol)`? *Answer:* The second `bind()` fails with `EADDRINUSE`, unless socket options like `SO_REUSEPORT` (for load-balanced workers) are explicitly enabled by the same UID.
- **Common Trap:** Saying "a socket is just an IP + port." That describes a *socket address*, omitting the kernel state, buffers, and protocol.
</details>

<details>
<summary>2. [Basic] What are the three IANA port ranges and their purposes?</summary>

- **Concise Answer (2–5 sentences):** Ports `0–1023` are Well-Known (system) ports reserved for core protocols like HTTP (`80`), HTTPS (`443`), and SSH (`22`). Ports `1024–49151` are Registered ports assigned to user-space software like PostgreSQL (`5432`) and Redis (`6379`). Ports `49152–65535` are Dynamic/Private (ephemeral) ports used by OSes for temporary client-side connections.
- **Go Deeper:** On Linux, the default ephemeral range is actually `32768–60999` (configurable via `/proc/sys/net/ipv4/ip_local_port_range`). Binding to ports `< 1024` traditionally requires root or `CAP_NET_BIND_SERVICE`.
- **Likely Follow-Up:** Is port `0` valid? *Answer:* You cannot send packets *to* port `0` as a standard service, but passing `0` to `bind()` tells the OS to auto-assign an available ephemeral port.
- **Common Trap:** Mixing up `49151` vs `49152` or forgetting that Linux's ephemeral range differs from IANA's.
</details>

<details>
<summary>3. [Basic] How does TCP demultiplexing differ from UDP demultiplexing?</summary>

- **Concise Answer (2–5 sentences):** UDP demultiplexes incoming datagrams using only the 2-tuple `(destination IP, destination port)`, so datagrams from different clients to port `53` land in the same server socket. TCP demultiplexes using the full 4-tuple `(source IP, source port, destination IP, destination port)`, routing each client connection to its own dedicated connected socket.
- **Go Deeper:** For UDP, the application calls `recvfrom()` which returns both the payload and the sender's `(IP, port)` so it knows where to send replies. For TCP, the listening socket handles `SYN` packets, and `accept()` creates a per-client socket.
- **Likely Follow-Up:** Can a TCP socket and a UDP socket bind to the same port number (e.g., port `53`) simultaneously? *Answer:* Yes, because the protocol (TCP vs UDP) is part of the demultiplexing key (the 5-tuple). DNS uses both TCP/53 and UDP/53.
- **Common Trap:** Claiming TCP demultiplexes by destination port alone.
</details>

<details>
<summary>4. [Intermediate] Can a web server on port 443 handle more than 65,535 concurrent connections? Explain why.</summary>

- **Concise Answer (2–5 sentences):** Yes, easily. A TCP connection is uniquely identified by the 4-tuple `(src_ip, src_port, dst_ip, dst_port)`, not just `dst_port`. Since different clients have different `src_ip` and `src_port` combinations, a single server listening on `443` can serve millions of concurrent connections simultaneously.
- **Go Deeper:** The practical limits on the server are open file descriptors (`ulimit -n` / `fs.file-max`), kernel memory per socket (`sk_buff`, send/recv buffers), and CPU for epoll/event loops—not the 16-bit port space.
- **Likely Follow-Up:** When *does* the 65,535 port limit actually become a bottleneck? *Answer:* On the *outbound* client or reverse-proxy side when a single source IP opens tens of thousands of connections to the *same* `(dst_ip, dst_port)`.
- **Common Trap:** Saying "No, 16-bit ports cap a server at 65,535 connections."
</details>

<details>
<summary>5. [Intermediate] What is ephemeral port exhaustion, and how do you mitigate it?</summary>

- **Concise Answer (2–5 sentences):** Ephemeral port exhaustion happens when a client, NAT gateway, or reverse proxy runs out of available source ports to open new outbound connections to the same `(destination IP, destination port)`. With Linux's default `32768–60999` range, a single source IP is capped at `28,232` simultaneous connections (including `TIME_WAIT` sockets) to one backend.
- **Go Deeper:** Mitigations include: (1) widening `ip_local_port_range` (e.g., `1024–65535`), (2) using connection pooling / HTTP keep-alive instead of opening new TCP connections per request, (3) binding multiple source IP addresses on the client/proxy, or (4) load-balancing across multiple backend `(IP, port)` targets.
- **Likely Follow-Up:** Why do `TIME_WAIT` sockets contribute to port exhaustion? *Answer:* A closed socket in `TIME_WAIT` reserves its 4-tuple for `2*MSL` (typically 60s on Linux), preventing immediate reuse of that source port for the same destination.
- **Common Trap:** Suggesting `net.ipv4.tcp_tw_recycle`—it was removed in Linux 4.12 because it broke NATed clients.
</details>

<details>
<summary>6. [Intermediate] What is the difference between `SO_REUSEADDR` and `SO_REUSEPORT`?</summary>

- **Concise Answer (2–5 sentences):** `SO_REUSEADDR` allows a server to `bind()` to a port even if old connections from a previous instance are still in `TIME_WAIT` (as long as no active listening socket holds it). `SO_REUSEPORT` allows *multiple* independent processes or threads (owned by the same user) to bind listening sockets to the exact same `(IP, port)` simultaneously, with the kernel load-balancing incoming connections across them.
- **Go Deeper:** Without `SO_REUSEADDR`, restarting a crashed server fails with `EADDRINUSE` until `TIME_WAIT` expires. With `SO_REUSEPORT` (used by Nginx/Envoy), each worker has its own accept queue, avoiding lock contention on a single listening socket.
- **Likely Follow-Up:** Does `SO_REUSEADDR` allow two different applications to steal each other's traffic on the same port? *Answer:* No; it will not override an active `LISTEN` socket on the same specific IP and port.
- **Common Trap:** Confusing the two and claiming `SO_REUSEADDR` enables multi-process load balancing.
</details>

<details>
<summary>7. [Advanced] Why does a listening TCP socket not consume a new port for each accepted client connection?</summary>

- **Concise Answer (2–5 sentences):** Because `accept()` creates a new connected socket that inherits the server's local `(dst_ip, dst_port)` (e.g., `443`) while recording the client's `(src_ip, src_port)`. The kernel's TCP hash table indexes established sockets by the full 4-tuple, so all connected sockets coexist on local port `443` without conflicting with the listening socket.
- **Go Deeper:** In the Linux kernel, listening sockets sit in the `ehash` / `listening_hash` table keyed by `(local_ip, local_port)`, while established sockets sit in the established hash table keyed by the 4-tuple. Incoming packets check the established table first; only if no 4-tuple matches does the kernel fall back to the listening table (e.g., for a new `SYN`).
- **Likely Follow-Up:** What happens to the listening socket's `SYN` queue vs `accept` queue during a handshake? *Answer:* Half-open (`SYN_RCVD`) connections sit in the SYN queue; once the final `ACK` arrives, they move to the `accept` queue until the app calls `accept()`.
- **Common Trap:** Thinking the server "hands off" the client to a random ephemeral port (that only happened in old protocols like TFTP/active FTP, not standard TCP).
</details>

<details>
<summary>8. [Advanced] How does NAT interact with source ports when multiple internal hosts connect to the same external server?</summary>

- **Concise Answer (2–5 sentences):** When two internal hosts (`192.168.1.10:5000` and `192.168.1.20:5000`) connect to `93.184.216.34:443` through a NAT router (PAT/NAPT), the router rewrites both source IPs to its single public IP and translates at least one source port (e.g., `:5000` and `:5001`) so the external 4-tuples remain unique.
- **Go Deeper:** The NAT gateway maintains a translation table mapping `(internal_ip, internal_port, dst_ip, dst_port)` <-> `(public_ip, mapped_port, dst_ip, dst_port)` and must recompute both the IPv4 header checksum and the TCP/UDP pseudo-header checksum.
- **Likely Follow-Up:** What happens if a NAT gateway runs out of mapped ports? *Answer:* New outbound connections are dropped until existing translations expire or time out.
- **Common Trap:** Assuming NAT only translates IP addresses without touching port numbers (that's 1:1 static NAT, not the NAPT/PAT used in home/cloud gateways).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A client machine with IP `10.1.1.5` and ephemeral port range `49152–65535` opens connections to a single Redis server at `10.1.2.10:6379`. What is the maximum number of simultaneous connections it can open? What if Redis runs on 3 ports (`6379`, `6380`, `6381`) on `10.1.2.10`?
   - **Solution:**
     - Ephemeral ports = `65535 - 49152 + 1 = 16,384`.
     - To a single `(10.1.2.10, 6379)`: max `16,384` concurrent connections.
     - Across 3 destination ports (`6379`, `6380`, `6381`): each `dst_port` forms a distinct 4-tuple, so `3 * 16,384 = 49,152` concurrent connections.

2. **Problem:** On a server running HTTP (`TCP/80`), HTTPS (`TCP/443`), and DNS (`UDP/53` and `TCP/53`), how many listening sockets are open?
   - **Solution:** `4` listening/bound sockets: `(TCP, 80)`, `(TCP, 443)`, `(UDP, 53)`, and `(TCP, 53)`.

## 14. Further Reading
- [RFC 9293: Transmission Control Protocol (TCP) — Section 3.1 & Multiplexing](https://datatracker.ietf.org/doc/html/rfc9293)
- [RFC 6335: IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry](https://datatracker.ietf.org/doc/html/rfc6335)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux `ip(7)` & `socket(7)` Manual Pages](https://man7.org/linux/man-pages/man7/socket.7.html)

---
**Navigation:** [Previous: Module 02 (Network Layer)](../02-network-layer/README.md) | [Module Index](./README.md) | [Next: UDP](./01-udp.md)
