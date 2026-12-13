# Troubleshooting Connectivity Concepts

> **Summary:** Systematic network troubleshooting isolates failures layer by layer—using `ip`/`arp`, `ping`, `traceroute`, `dig`/`nslookup`, `ss`/`netstat`, `curl`, and `tcpdump`—to distinguish physical/L2, routing/L3, transport/L4, firewall, and DNS/L7 faults.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [How a Packet Travels](./01-how-a-packet-travels.md), [Transport Layer](../03-transport-layer/README.md) |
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
**Network troubleshooting** is the structured diagnostic process of narrowing down *"I can't reach service X"* or *"service X is slow"* to the exact failing layer (Layer 1 Physical through Layer 7 Application) using binary-search isolation and standard OS/CLI tools (`ip`, `ping`, `traceroute`/`mtr`, `dig`, `ss`, `nc`/`curl`, `tcpdump`).

---

## 2. Why It Exists
Guessing randomly ("maybe restart the server" or "maybe it's DNS") wastes critical incident response time. Because network protocols are strictly layered, a failure at Layer 2 breaks Layer 3+, whereas a failure at Layer 7 leaves Layer 3 (`ping`) completely healthy. A disciplined top-down or bottom-up methodology turns vague outages into deterministic root causes in minutes.

---

## 3. Intuition & Analogy
Think of diagnosing why a car won't start: you don't immediately rebuild the engine. You check sequentially: Is the battery dead (Layer 1/2)? Does the starter turn (Layer 3)? Is fuel reaching the engine (Layer 4)? Is the spark firing (Layer 7)? Each check eliminates half the system at once.

---

## 4. How It Works

### The Bottom-Up / Divide-and-Conquer Decision Flow
```mermaid
flowchart TD
    Start["Symptom: Cannot reach https://api.example.com"] --> L1["1. Link & IP up? (ip addr / ip link)"]
    L1 -->|"No IP / Link DOWN"| FixL1["Check cable, Wi-Fi, DHCP"]
    L1 -->|"IP OK"| GW["2. Ping Default Gateway? (ping 192.168.1.1)"]
    GW -->|"Fails"| FixL2["Check ARP (ip neigh), VLAN, local firewall"]
    GW -->|"OK"| ExtIP["3. Ping External IP? (ping 1.1.1.1)"]
    ExtIP -->|"Fails"| Trace["Run traceroute / mtr 1.1.1.1 (ISP / Route / NAT fault)"]
    ExtIP -->|"OK"| DNS["4. DNS Resolves? (dig api.example.com)"]
    DNS -->|"NXDOMAIN / Timeout"| FixDNS["Check /etc/resolv.conf, DNS server, records"]
    DNS -->|"IP Returned"| L4["5. TCP Port Open? (nc -zv / ss / curl -v)"]
    L4 -->|"Connection Refused / Timeout"| FixL4["Service down, Security Group/iptables, Listen backlog"]
    L4 -->|"TCP OK, TLS/HTTP fails"| FixL7["Inspect TLS cert, SNI, HTTP status (curl -vk / tcpdump)"]
```

### Interpreting TCP Failure Modes
1. **`Connection Refused` (immediate):** Packets reached the target host, *no firewall dropped them*, and the target OS actively replied with a **TCP `RST`** because no process is listening on that port (or it's bound to `127.0.0.1` instead of `0.0.0.0`).
2. **`Connection Timed Out` (hangs then fails):** Either packets were silently dropped by a firewall/Security Group along the path, the host is down, or the return path is broken (asymmetric routing).
3. **TLS / HTTP Errors:** TCP succeeded (`SYN/SYN-ACK/ACK` finished), so L1–L4 are healthy; the fault is certificate mismatch/expiry, wrong SNI, or application 4xx/5xx.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **`ip addr` / `ip route`** | Linux commands to inspect network interfaces, IP addresses, subnet masks, and routing tables (replacing legacy `ifconfig`/`route`). |
| **`ping` (ICMP Echo)** | Tests Layer-3 bidirectional reachability and RTT using ICMP Echo Request/Reply. |
| **`mtr` (My Traceroute)** | Combines `ping` and `traceroute` continuously, showing per-hop packet loss % and latency jitter. |
| **`dig` / `nslookup`** | DNS diagnostic tools querying specific record types (`A`, `AAAA`, `CNAME`, `TXT`, `MX`) and resolvers. |
| **`ss` (Socket Statistics)** | Modern Linux replacement for `netstat`; displays listening sockets (`ss -tulnp`), active TCP states, and send/recv queues. |
| **`tcpdump` / Wireshark** | Packet capture tools inspecting raw L2–L7 frames/packets on an interface in real time. |
| **Loopback Test (`127.0.0.1`)** | Pinging `127.0.0.1` verifies the local OS TCP/IP kernel stack is functional independent of physical NICs. |

---

## 6. Worked Example / Numerical

**Scenario:** A developer runs `curl -v https://orders.internal:8443/health` from an app server and gets:
- `Trying 10.20.5.12:8443...`
- After 127 seconds: `connect to 10.20.5.12 port 8443 failed: Connection timed out`

Meanwhile, `ping 10.20.5.12` succeeds in `0.8 ms` with `0%` packet loss.

**Diagnosis & Proof:**
1. **L1–L3 are healthy:** `dig` resolved `orders.internal` -> `10.20.5.12`, and `ping` got ICMP replies in 0.8 ms (bidirectional L3 routing works).
2. **Why 127 seconds?** Linux default `tcp_syn_retries = 6` retransmits `SYN` at $1 + 2 + 4 + 8 + 16 + 32 + 64 = \mathbf{127\text{ seconds}}$ before returning `ETIMEDOUT`.
3. **Why Timeout instead of Refused?** If the service were simply stopped on `10.20.5.12` with no firewall, the kernel on `10.20.5.12` would immediately return `RST` (`Connection refused` in < 1 ms). A 127 s timeout proves a **stateful firewall / Security Group / `iptables` `DROP` rule** is silently dropping TCP port `8443` `SYN` packets (while permitting ICMP).

---

## 7. Advantages, Disadvantages & Trade-Offs

| Tool | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **`ping`** | Fast, universal L3 reachability & RTT check. | Many cloud/corporate firewalls block ICMP, causing false negatives when TCP 443 actually works. |
| **`traceroute` / `mtr`** | Pinpoints exact hop where latency spikes or packets drop. | Control-plane ICMP rate-limiting on core routers can show fake "loss" at intermediate hops even when 0% transit traffic drops. |
| **`tcpdump`** | Ground truth—shows exactly what packets enter/leave the NIC. | High-volume captures can impact CPU/disk if not filtered (`-i eth0 host X and port Y`). |

---

## 8. Comparison Table

| Symptom | Likely Root Cause | Best Command to Confirm |
| :--- | :--- | :--- |
| **`ping 1.1.1.1` works, `ping example.com` fails** | DNS failure (`resolv.conf`, DNS server, or bad record) | `dig example.com` / `dig @1.1.1.1 example.com` |
| **`Connection refused` immediately** | Target port has no listening process (or bound to `127.0.0.1`) | `ss -tulnp \| grep <port>` on target |
| **`Connection timed out` after ~127s** | Firewall/Security Group silently dropping `SYN`, or dead host | `tcpdump -ni any port <port>` on target |
| **SSH/small pings work, large HTTPS/uploads hang** | Path MTU / PMTUD black hole (ICMP `Frag Needed` blocked) | `ping -M do -s 1472 <host>` |
| **High packet loss only at Hop 3 in `mtr`, 0% at Hop 6** | Hop 3 router rate-limits ICMP replies (not real transit loss) | Check Hop 6 (final destination) loss % |

---

## 9. Real-World Usage
- **Production Incident Triage:** SREs run `ss -s` and `ss -tulnp` to spot socket exhaustion, `TIME_WAIT` storms, or `Recv-Q`/`Send-Q` buildup, followed by `tcpdump` to see whether delays are network RTT vs. slow application response.
- **MTU Verification:** Cloud VPN/VXLAN engineers test effective MTU with `ping -M do -s <size>` (Linux) or `ping -f -l <size>` (Windows) to catch fragmentation black holes.

---

## 10. Common Misconceptions
1. **"`ping` failed, so the web server is down."** False. Many servers and AWS Security Groups drop ICMP Echo by default while allowing TCP 443; test TCP directly with `nc -zv` or `curl`.
2. **"`mtr` shows 40% loss at hop 4, so hop 4 is broken."** False if hop 5 and the destination show 0% loss! Core routers deprioritize generating ICMP `Time Exceeded` replies (CoPP) while forwarding transit packets at 100%.
3. **"If `ss -tulnp` shows `127.0.0.1:8080`, remote clients can connect to it."** False. Binding to `127.0.0.1` restricts the socket to local loopback traffic; remote clients need `0.0.0.0:8080` (or the host's NIC IP).

---

## 11. Quick Revision
- Troubleshoot systematically: **Link/IP -> Gateway (ARP) -> External IP -> DNS -> TCP Port -> TLS/HTTP**.
- **`Connection refused`** = target host replied with TCP **`RST`** (port closed, reachable).
- **`Connection timed out`** = **`SYN` silently dropped** (firewall/Security Group/routing).
- **`ping` works for IP, fails for domain** = **DNS** issue.
- **`mtr` loss at intermediate hop but 0% at destination** = ICMP rate-limiting, not real packet loss.
- **1-Minute Spoken Interview Answer:** "When troubleshooting connectivity, I isolate the failure layer by layer from bottom to top. First I verify the local interface is up and has an IP and route, then test local gateway reachability via `ping` and ARP. Next I ping an external IP to separate routing from DNS, and run `dig` to verify name resolution. At Layer 4, I test the target port with `nc` or `curl -v`: an immediate 'Connection refused' means packets reached the host and it sent a TCP RST because nothing is listening, whereas a timeout points to a firewall silently dropping traffic or asymmetric routing. Finally, if TCP connects, I inspect TLS certificates and HTTP responses with `curl -vk` or capture packets directly with `tcpdump`."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] A user can `ping 8.8.8.8` but cannot open `https://google.com`. What is the most likely issue?</summary>

- **Concise Answer (2–5 sentences):** Layer-3 IP connectivity to the Internet works, so the most likely culprit is **DNS resolution** (misconfigured `/etc/resolv.conf`, unreachable DNS server, or blocked UDP/TCP port 53). Alternatively, an HTTP/HTTPS proxy setting or firewall blocking TCP port 443 could cause the browser to fail even if DNS succeeds.
- **Go Deeper:** Running `dig google.com` immediately separates DNS failure (`connection timed out; no servers could be reached`) from a TCP/443 block.
- **Likely Follow-Up:** What if `dig google.com` succeeds, `ping` succeeds, but `curl https://google.com` times out? (Outbound TCP port 443 is blocked by a firewall/Security Group, or there is an MTU/proxy issue.)
- **Common Trap:** Jumping straight to "bad NIC or cable" when `ping 8.8.8.8` already proved L1–L3 work.
</details>

<details>
<summary>2. [Basic] What is the difference between `Connection refused` and `Connection timed out`?</summary>

- **Concise Answer (2–5 sentences):** `Connection refused` happens immediately when the packet reaches the destination host, passes any firewalls, and the OS replies with a TCP `RST` because no process is listening on that port. `Connection timed out` happens when no reply arrives at all—usually because a firewall silently drops the `SYN`, the host is offline, or return packets are lost.
- **Go Deeper:** In cloud Security Groups, default deny rules silently drop packets (causing timeouts), whereas host-level `iptables -j REJECT` sends `RST` or ICMP unreachable (causing immediate refusal).
- **Likely Follow-Up:** If a service *is* running on port 8080 (`ss -tulnp` shows it), why might a remote client still get `Connection refused`? (The service is bound to `127.0.0.1:8080` instead of `0.0.0.0:8080`.)
- **Common Trap:** Treating both errors identically as "the server is down."
</details>

<details>
<summary>3. [Intermediate] You see 50% packet loss at Hop 4 in `mtr`, but 0% loss at Hops 5, 6, and the final destination. Is Hop 4 dropping user traffic?</summary>

- **Concise Answer (2–5 sentences):** No. If the final destination has 0% packet loss, all transit packets are passing through Hop 4 successfully. The 50% loss at Hop 4 is simply Control Plane Policing (CoPP) on that router rate-limiting its own CPU from generating ICMP `Time Exceeded` replies to `mtr`'s probes.
- **Go Deeper:** True packet loss at a hop propagates downward to *all* subsequent hops including the destination.
- **Likely Follow-Up:** When *is* loss in `mtr` real? (When loss starts at Hop $N$ and persists at $\ge$ that percentage all the way to the destination.)
- **Common Trap:** Escalating a ticket to an ISP for "50% loss at a core router" when destination loss is 0%.
</details>

<details>
<summary>4. [Intermediate] How do you test for a Path MTU / fragmentation black hole using `ping`?</summary>

- **Concise Answer (2–5 sentences):** Send `ping` with the Don't Fragment (`DF`) flag set and gradually increase payload size: `ping -M do -s 1472 <target>` on Linux (1,472 + 20 IP + 8 ICMP = 1,500 bytes). If `1472` times out while `1372` succeeds, an intermediate link (like a VPN/GRE tunnel) has a smaller MTU and ICMP `Fragmentation Needed` is being blocked.
- **Go Deeper:** Once confirmed, either allow ICMP Type 3 Code 4 through firewalls or enable **TCP MSS clamping** (e.g., MSS 1360) on the tunnel router.
- **Likely Follow-Up:** Why did `1472` equal a 1,500-byte packet? (20-byte IPv4 header + 8-byte ICMP header = 28 bytes of overhead.)
- **Common Trap:** Forgetting `-M do` (Linux) or `-f` (Windows); without DF, the host fragments the ping locally and hides the MTU limit.
</details>

<details>
<summary>5. [Intermediate] How do you check whether a port is actually listening on a Linux server and which process owns it?</summary>

- **Concise Answer (2–5 sentences):** Run `sudo ss -tulnp` (TCP, UDP, Listening, Numeric, Process). It shows the local IP/port (`0.0.0.0:443` vs. `127.0.0.1:443`), the `Recv-Q`/`Send-Q` (for listening sockets, `Recv-Q` is current pending connections and `Send-Q` is max backlog), and the owning PID/program name.
- **Go Deeper:** `ss` reads kernel netlink sockets directly, making it much faster than legacy `netstat` on servers with tens of thousands of connections.
- **Likely Follow-Up:** What does a non-zero `Recv-Q` equal to `Send-Q` on a `LISTEN` socket indicate? (The accept queue is full—the application isn't calling `accept()` fast enough.)
- **Common Trap:** Forgetting `sudo` when running `ss -tulnp` and wondering why the process name column is blank.
</details>

<details>
<summary>6. [Intermediate] A web app intermittently returns `502 Bad Gateway` behind a reverse proxy. How do you debug the network leg?</summary>

- **Concise Answer (2–5 sentences):** `502 Bad Gateway` means the reverse proxy (e.g., Nginx/ALB) tried to talk to the upstream backend and got an invalid/closed connection. Check proxy error logs for `connection refused` (upstream crashed), `connection reset by peer` (upstream closed an idle keepalive connection right as the proxy reused it), or `upstream prematurely closed connection`.
- **Go Deeper:** A classic cause is **keepalive timeout mismatch**: if the backend closes idle TCP connections at 60s while the proxy reuses them up to 65s, requests hitting that 5-second race window fail with `502`. Fix by setting the backend keepalive timeout *longer* than the proxy's.
- **Likely Follow-Up:** How does `504 Gateway Timeout` differ from `502`? (`504` means the upstream accepted the connection/request but didn't respond before the proxy's read timeout.)
- **Common Trap:** Blaming the client's network when `502` is specifically between the proxy and the upstream backend.
</details>

<details>
<summary>7. [Advanced] You run `tcpdump` on a server and see incoming TCP `SYN` packets, but no `SYN-ACK` leaving the server. What are the possible causes?</summary>

- **Concise Answer (2–5 sentences):** First, a local host firewall (`iptables`/`nftables`) could be dropping packets after the raw NIC hook (`tcpdump` captures *before* `iptables` on ingress). Second, **Reverse Path Filtering (`rp_filter`)** might be dropping the packet if the server's routing table sends the reply out a different interface than it arrived on. Third, the service isn't listening on that port (though that usually sends `RST` unless blocked) or the accept queue is full with `tcp_abort_on_overflow`.
- **Go Deeper:** Understanding that `tcpdump` sits at the `AF_PACKET` driver boundary (before host firewall on RX, after host firewall on TX) is key to interpreting captures.
- **Likely Follow-Up:** How do you check if `rp_filter` is dropping packets? (Check `sysctl net.ipv4.conf.all.rp_filter` and `nstat -az TcpExt*` / `netstat -s` for `IPReversePathFilter` drops.)
- **Common Trap:** Assuming that because `tcpdump` saw the `SYN`, `iptables` must have allowed it.
</details>

<details>
<summary>8. [Advanced] How do you diagnose whether slow API latency is caused by the network or the application?</summary>

- **Concise Answer (2–5 sentences):** Compare the TCP handshake RTT (`time_connect`) with Time to First Byte (`time_starttransfer`) using `curl -w` or `tcpdump`. If `SYN -> SYN-ACK` takes 5 ms (network RTT is tiny), `TLS` takes 5 ms, and `GET -> HTTP 200` takes 2,000 ms, the 1,995 ms gap is server/application processing time, not network latency. Conversely, if `SYN -> SYN-ACK` retransmits or `tcpdump` shows duplicate ACKs/zero-window, it's network loss or receiver congestion.
- **Go Deeper:** In `tcpdump`, inspecting the delta between the `HTTP GET` packet timestamp and the server's `HTTP 200` packet timestamp gives exact server think time.
- **Likely Follow-Up:** What does a TCP `ZeroWindow` packet in Wireshark indicate? (The receiver's application isn't draining its socket receive buffer fast enough—application/CPU bottleneck, not network bandwidth.)
- **Common Trap:** Blaming "slow network" for a 2-second TTFB without checking TCP RTT first.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You run `curl -v http://10.0.5.20:8080` and immediately get `Connection refused`. On `10.0.5.20`, `ss -tulnp` shows `tcp LISTEN 0 128 127.0.0.1:8080`. What is the root cause and fix?
- **Solution:** The service is bound to the loopback interface (`127.0.0.1`), so the kernel rejects connections arriving on `10.0.5.20` with TCP `RST`. Reconfigure the service to bind to `0.0.0.0:8080` (or `10.0.5.20:8080`).

**Problem 2:** Users on a new corporate VPN can load small JSON responses, but every file upload > 1.5 KB hangs indefinitely. What command confirms the cause?
- **Solution:** Run `ping -M do -s 1472 <server>` (Linux). It will time out while `ping -M do -s 1300 <server>` succeeds, confirming a **VPN Path MTU black hole**. Fix via **TCP MSS clamping** (e.g., 1360) on the VPN gateway and permitting ICMP `Fragmentation Needed`.

---

## 14. Further Reading
- [Linux `ss(8)` Manual Page](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Linux `tcpdump(8)` Manual Page](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [Cloudflare — Diagnosing Network Latency with `mtr` and `curl`](https://developers.cloudflare.com/)

---
**Navigation:** [Previous: How a Packet Travels](./01-how-a-packet-travels.md) | [Module Index](./README.md) | [Next: Designing an Office Network](./03-designing-an-office-network.md)
