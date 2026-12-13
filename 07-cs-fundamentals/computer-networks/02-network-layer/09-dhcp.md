# DHCP (Dynamic Host Configuration Protocol)

> **Summary:** DHCP (RFC 2131) automates IP address, subnet mask, default gateway, and DNS configuration for hosts using the 4-step **DORA** handshake (**D**iscover, **O**ffer, **R**equest, **A**cknowledge) over UDP ports 67 and 68.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md), [Subnetting and VLSM](./01-subnetting-and-vlsm.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
**DHCP (Dynamic Host Configuration Protocol)** (RFC 2131 for IPv4; RFC 8415 for DHCPv6) is a client-server protocol that dynamically leases IP addresses and delivers network parameters (subnet mask, default gateway, DNS servers, NTP, domain name) to hosts joining a network. It uses **UDP port 67** (server) and **UDP port 68** (client) and executes the **DORA** four-way exchange.

## 2. Why It Exists
Manually configuring static IPs on thousands of laptops, phones, and VMs does not scale, causes duplicate-IP conflicts, and breaks whenever a user moves between Wi-Fi networks. DHCP centralizes IP pool management and automatically reclaims unused addresses via **time-limited leases**.

## 3. Intuition & Analogy
Think of checking into a **hotel**:
- **Discover:** You walk up to the lobby and ask aloud, *"Are there any rooms available?"*
- **Offer:** Front desk replies, *"We have Room 304 available for 24 hours."*
- **Request:** You announce, *"Great, I'll take Room 304!"* (so any other desk clerks know you picked that room).
- **Acknowledge:** Front desk hands you the keycard and Wi-Fi info: *"Confirmed—Room 304 is yours until noon tomorrow."*

## 4. How It Works

### The DORA Handshake
```mermaid
sequenceDiagram
    participant C as DHCP Client (0.0.0.0:68)
    participant S as DHCP Server (192.168.1.1:67)

    Note over C,S: 1. DISCOVER (Broadcast)
    C->>S: DHCPDISCOVER (Src 0.0.0.0 -> Dst 255.255.255.255)
    Note over C,S: 2. OFFER (Unicast or Broadcast)
    S-->>C: DHCPOFFER (Offers 192.168.1.50, Mask, GW, DNS, Lease 24h)
    Note over C,S: 3. REQUEST (Broadcast!)
    C->>S: DHCPREQUEST (Accepts 192.168.1.50 from Server 192.168.1.1)
    Note over C,S: 4. ACKNOWLEDGE (Unicast or Broadcast)
    S-->>C: DHCPACK (Confirms lease; Client runs Gratuitous ARP / DAD)
```

### Key Mechanics
1. **Why is `DHCPREQUEST` broadcast?** If multiple DHCP servers replied with `DHCPOFFER`, broadcasting `DHCPREQUEST` (with `Server Identifier` option) lets the chosen server commit the lease **and** tells all other servers to withdraw their unaccepted offers.
2. **Cross-Subnet DHCP Relay (`ip helper-address`):** Because `DHCPDISCOVER` is a Layer 2/3 broadcast (`255.255.255.255`), routers do not forward it by default. A **DHCP Relay Agent** (RFC 1542) on the router intercepts the broadcast and forwards it as a **unicast** packet to a centralized DHCP server, stamping its own interface IP in `giaddr` (Gateway IP Address) so the server knows which subnet pool to allocate from.
3. **Lease Renewal Timers (`T1` & `T2`):**
   - **`T1` (50% of lease):** Client sends **unicast** `DHCPREQUEST` directly to the original DHCP server to renew.
   - **`T2` (87.5% of lease):** If no reply at `T1`, client **broadcasts** `DHCPREQUEST` to any available DHCP server.
   - **100% (Expiration):** Client drops the IP and restarts DORA (or falls back to APIPA `169.254.0.0/16` if no server responds).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DORA** | Four-step DHCP lease acquisition: **D**iscover, **O**ffer, **R**equest, **A**cknowledge. |
| **UDP Ports 67 / 68** | Server listens on UDP `67`; client listens on UDP `68` (DHCPv6 uses `547` / `546`). |
| **Lease Time** | Duration for which an IP assignment is valid before renewal is required. |
| **T1 / T2 Timers** | Renewal timer (50% of lease, unicast) and Rebinding timer (87.5% of lease, broadcast). |
| **DHCP Relay (`giaddr`)** | Router agent forwarding client broadcasts as unicast to a remote DHCP server across subnets. |
| **DHCP Reservation** | Static binding in the DHCP server mapping a specific **MAC address** to a fixed IP. |
| **DHCP Snooping** | Switch security feature trusting only authorized ports for `DHCPOFFER`/`DHCPACK` to block rogue DHCP servers. |

## 6. Worked Example / Numerical
A corporate guest Wi-Fi subnet `10.50.0.0/23` has **510 usable IPs** (`10.50.0.1 – 10.50.1.254`), with `.1–.10` excluded for infrastructure (`500` pool IPs) and a **lease time of 4 hours (14,400 seconds)**.
1. **Renewal (`T1`):** $0.50 \times 4\text{ hours} = \mathbf{2\text{ hours}}$ (7,200 s) — client unicasts `DHCPREQUEST` to renew.
2. **Rebinding (`T2`):** $0.875 \times 4\text{ hours} = \mathbf{3.5\text{ hours}}$ (12,600 s) — client broadcasts `DHCPREQUEST` if `T1` failed.
3. **Pool Exhaustion Check:** If 450 users connect in the morning and leave after 1 hour without sending `DHCPRELEASE`, those 450 IPs remain locked for 4 hours—leaving only `50` IPs for afternoon visitors! Shortening the guest lease to **30–60 minutes** prevents pool exhaustion.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Zero-touch client onboarding; prevents manual IP collisions.
  - Centralizes DNS, gateway, and domain changes across thousands of endpoints.
- **Disadvantages & Trade-Offs:**
  - **Single point of failure** if DHCP server is not redundant (mitigated via DHCP failover / split scopes).
  - **Rogue DHCP risk:** Any attacker on the LAN can reply faster with fake gateway/DNS unless **DHCP Snooping** is enabled on access switches.
  - **Short vs. long lease trade-off:** Short leases reclaim IPs fast on high-churn Wi-Fi but increase broadcast/renewal chatter; long leases reduce chatter but risk pool exhaustion.

## 8. Comparison Table
| Mechanism | Stateful Server? | Assigns IP + Gateway + DNS? | Typical Use Case |
| :--- | :---: | :---: | :--- |
| **Static IP** | No | Manual | Servers, routers, printers |
| **DHCPv4** | Yes (tracks leases) | Yes (full options) | Enterprise LANs, Wi-Fi, home networks |
| **APIPA (`169.254/16`)** | No | IP + mask only (no gateway) | Automatic fallback when DHCP fails |
| **IPv6 SLAAC** | No | IP + GW (DNS via RDNSS/DHCPv6) | IPv6 LANs |

## 9. Real-World Usage
- **Enterprise Campus:** Centralized redundant DHCP servers in a data center serving dozens of VLANs via `ip helper-address` relays on distribution switches.
- **Cloud VPCs & Containers:** Cloud metadata/hypervisor DHCP services assign private IPs and `/32` or subnet routes to VMs at boot.
- **Home Routers:** Built-in `dnsmasq` or `udhcpd` acting as both DHCP server and DNS forwarder.

## 10. Common Misconceptions
- **"DHCP only uses broadcasts for all 4 DORA messages."** Depending on the client's `Broadcast` flag and server implementation, `DHCPOFFER` and `DHCPACK` can be unicast to the client's MAC address (or broadcast); `T1` renewal is always **unicast**.
- **"DHCP is only for Layer 3."** Technically DHCP is an **Application Layer** protocol running over UDP (`67/68`), even though its job is configuring the **Network Layer** (IP, mask, gateway).
- **"A DHCP server must exist on every subnet."** False—one central DHCP server can serve hundreds of subnets using **DHCP Relay Agents**.

## 11. Quick Revision
- DHCP automates IP, subnet mask, default gateway, and DNS via **UDP 67 (server)** and **UDP 68 (client)**.
- **DORA:** **D**iscover (broadcast) -> **O**ffer -> **R**equest (broadcast to decline other offers) -> **A**cknowledge.
- Lease renewal: **T1 at 50%** (unicast), **T2 at 87.5%** (broadcast), **100%** (expires -> restart DORA / APIPA).
- **DHCP Relay** forwards broadcasts as unicast across routers using `giaddr` to identify the client's subnet.
- **DHCP Snooping** on switches blocks rogue DHCP servers.
- **1-Minute Spoken Interview Answer:** "DHCP automates IP configuration—address, mask, gateway, and DNS—over UDP ports 67 and 68 using the 4-step DORA process. A client broadcasts `DHCPDISCOVER`, servers reply with `DHCPOFFER`, the client broadcasts `DHCPREQUEST` to accept one offer and notify any other servers, and the chosen server confirms with `DHCPACK`. Clients renew unicast at 50% of the lease (`T1`) and broadcast at 87.5% (`T2`). Across routed subnets, a DHCP Relay Agent forwards the client's broadcast as unicast with `giaddr` set so a central server picks the right pool."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through the 4 steps of DHCP (DORA) and explain why step 3 (`DHCPREQUEST`) is broadcast.</summary>

- **Concise Answer (2–5 sentences):** First, the client broadcasts `DHCPDISCOVER` (`0.0.0.0` -> `255.255.255.255`). Second, one or more servers reply with `DHCPOFFER` proposing an IP and options. Third, the client **broadcasts** `DHCPREQUEST` naming the chosen server so both the selected server commits the lease and any competing servers release their unchosen offers. Fourth, the chosen server sends `DHCPACK`.
- **Go Deeper:** Before configuring the IP on its interface, the client sends a **Gratuitous ARP** (or ARP probe) to verify no other host on the LAN is accidentally using that IP.
- **Likely Follow-Up:** *What happens if the client detects the offered IP is already in use?* It sends a `DHCPDECLINE` back to the server and restarts DORA.
- **Common Trap:** Thinking `DHCPREQUEST` is unicast during initial lease acquisition.
</details>

<details>
<summary>2. [Basic] What happens when a DHCP client cannot reach any DHCP server?</summary>

- **Concise Answer (2–5 sentences):** After retrying `DHCPDISCOVER` with exponential backoff and timing out, an IPv4 OS falls back to **APIPA** (Automatic Private IP Addressing), self-assigning a random link-local address in `169.254.0.0/16` (RFC 3927) after checking for collisions via ARP. It gets no default gateway or DNS, so it can only talk to other `169.254/16` hosts on the same LAN.
- **Go Deeper:** The client continues periodically sending `DHCPDISCOVER` in the background and switches immediately once a DHCP server comes back online.
- **Likely Follow-Up:** *What if the client already had a valid lease and rebooted while the DHCP server was down?* If the lease hasn't expired yet, the client tries `DHCPREQUEST` for its old IP; if unanswered, it may keep using it until expiration (depending on OS) or fall back to APIPA.
- **Common Trap:** Saying the host assigns itself `127.0.0.1` or `0.0.0.0` permanently.
</details>

<details>
<summary>3. [Basic] Which UDP ports does DHCP use, and why UDP instead of TCP?</summary>

- **Concise Answer (2–5 sentences):** DHCPv4 uses **UDP port 67** (server) and **UDP port 68** (client); DHCPv6 uses UDP `547` and `546`. It must use UDP because a booting client has no IP address (`0.0.0.0`) and needs to send **broadcasts** (`255.255.255.255`), whereas TCP only works for unicast connections between two established IP addresses.
- **Go Deeper:** Reliability is handled by DHCP's own state machine (retransmitting `DHCPDISCOVER`/`DHCPREQUEST` if no reply arrives).
- **Likely Follow-Up:** *What happens if a firewall blocks UDP 67/68 on a client?* The host fails to obtain an IP and falls back to `169.254.0.0/16`.
- **Common Trap:** Reversing ports `67` and `68` (remember: `67` = Server, `68` = Client).
</details>

<details>
<summary>4. [Intermediate] How does a single central DHCP server assign IPs to clients on different VLANs/subnets?</summary>

- **Concise Answer (2–5 sentences):** Routers drop local broadcasts, so each VLAN's gateway router runs a **DHCP Relay Agent** (e.g., `ip helper-address`). The relay intercepts `DHCPDISCOVER`, inserts its own VLAN interface IP into the **`giaddr`** field, and forwards the packet as **unicast** to the central DHCP server. The server uses `giaddr` to match the right subnet pool and returns the offer via the relay.
- **Go Deeper:** Without `giaddr`, the central DHCP server wouldn't know whether the client came from the `10.1.0.0/24` Engineering VLAN or the `10.2.0.0/24` Guest VLAN.
- **Likely Follow-Up:** *What if the relay is behind another router?* As long as unicast routing exists between `giaddr` and the DHCP server, it works seamlessly.
- **Common Trap:** Thinking you must deploy a separate DHCP server inside every VLAN.
</details>

<details>
<summary>5. [Intermediate] Explain the DHCP lease renewal timeline (`T1` and `T2`).</summary>

- **Concise Answer (2–5 sentences):** At **`T1` (50% of lease time)**, the client sends a **unicast** `DHCPREQUEST` directly to its original DHCP server to extend the lease. If that server is unreachable, at **`T2` (87.5% of lease time)** the client **broadcasts** `DHCPREQUEST` so any backup DHCP server can renew it. If the lease hits **100%** without renewal, the client must drop the IP and restart DORA.
- **Go Deeper:** Because `T1` is unicast, normal renewals generate zero broadcast traffic and don't even require the DHCP Relay if the client can route directly to the server.
- **Likely Follow-Up:** *When does a client send `DHCPRELEASE`?* Gracefully on shutdown/disconnect (though many mobile OSes skip it when sleeping or losing Wi-Fi).
- **Common Trap:** Thinking clients wait until 100% of the lease expires before attempting renewal.
</details>

<details>
<summary>6. [Intermediate] What is a rogue DHCP server attack, and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** On an unprotected LAN, an unauthorized device can respond to `DHCPDISCOVER` faster than the real server, handing clients a malicious default gateway or DNS server to intercept traffic (MitM). Switches prevent this with **DHCP Snooping**, which marks uplink ports to the real DHCP server as **trusted** and drops `DHCPOFFER`/`DHCPACK` packets arriving on untrusted access ports.
- **Go Deeper:** DHCP Snooping also builds a binding table (`MAC <-> IP <-> VLAN <-> Port`) that enables **Dynamic ARP Inspection (DAI)** and **IP Source Guard** to stop ARP and IP spoofing.
- **Likely Follow-Up:** *What if an attacker floods the real DHCP server with `DHCPDISCOVER` using spoofed MAC addresses (DHCP starvation)?* Port security (MAC limits) and DHCP Snooping rate-limiting on access ports block starvation.
- **Common Trap:** Thinking VLANs alone stop rogue DHCP servers—a rogue server on *any* access port in that VLAN can still hijack that VLAN.
</details>

<details>
<summary>7. [Advanced] What is the difference between a Static IP and a DHCP Reservation?</summary>

- **Concise Answer (2–5 sentences):** A **static IP** is configured locally on the host's OS without talking to DHCP, so DNS/gateway updates require touching the host manually. A **DHCP reservation** keeps the host configured as a DHCP client, while the DHCP server always assigns it the exact same IP based on its **MAC address**—giving central management with predictable addressing.
- **Go Deeper:** Remember to exclude static IPs from the DHCP dynamic pool, whereas reserved IPs live inside the server's managed scope.
- **Likely Follow-Up:** *When do you still need a true static IP instead of a DHCP reservation?* On the DHCP server itself, core routers/switches, and domain controllers/DNS servers that must boot before DHCP is available.
- **Common Trap:** Putting a manually configured static IP inside an active DHCP dynamic range without excluding it, causing IP conflicts.
</details>

<details>
<summary>8. [Advanced] How does DHCP handle a client that moves to a different subnet while holding an active lease?</summary>

- **Concise Answer (2–5 sentences):** On reconnect, the client sends a broadcast `DHCPREQUEST` asking to reuse its previous IP (`Requested IP Address` option). The new subnet's DHCP server (or relay) sees that the requested IP does not belong to the new subnet and immediately replies with **`DHCPNAK`** (Negative Acknowledge), forcing the client to discard the old IP and run full DORA for a valid local IP.
- **Go Deeper:** This `INIT-REBOOT` -> `DHCPNAK` -> `DISCOVER` flow is much faster than waiting for a lease to expire when roaming across campus buildings.
- **Likely Follow-Up:** *What if the client stayed on the same subnet after a quick Wi-Fi reconnect?* The server replies with **`DHCPACK`** directly (a 2-packet exchange instead of 4-packet DORA).
- **Common Trap:** Thinking a client always runs all 4 DORA steps on every reboot.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A DHCP lease is configured for `12 hours`. At what elapsed times do `T1` and `T2` fire?
   - **Solution:** `T1` = $0.5 \times 12\text{ h} = \mathbf{6\text{ hours}}$ (unicast); `T2` = $0.875 \times 12\text{ h} = \mathbf{10.5\text{ hours}}$ (broadcast).

2. **Problem:** A campus has 10 VLANs and 1 central DHCP server in VLAN 99. Clients in VLAN 10 cannot get IPs. What is the most likely missing configuration?
   - **Solution:** A **DHCP Relay Agent** (`ip helper-address <DHCP_Server_IP>`) on VLAN 10's Layer 3 gateway interface.

## 14. Further Reading
- [RFC 2131: Dynamic Host Configuration Protocol](https://datatracker.ietf.org/doc/html/rfc2131)
- [RFC 1542: Clarifications and Extensions for the Bootstrap Protocol (DHCP Relay)](https://datatracker.ietf.org/doc/html/rfc1542)
- [RFC 8415: Dynamic Host Configuration Protocol for IPv6 (DHCPv6)](https://datatracker.ietf.org/doc/html/rfc8415)

---
**Navigation:** [Previous: IPv6](./08-ipv6.md) | [Module Index](./README.md) | [Next: Multicast Overview](./10-multicast-overview.md)
