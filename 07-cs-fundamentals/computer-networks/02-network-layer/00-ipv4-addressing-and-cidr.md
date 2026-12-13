# IPv4 Addressing and CIDR

> **Summary:** IPv4 addressing assigns 32-bit logical identifiers to network interfaces, while Classless Inter-Domain Routing (CIDR) replaces rigid address classes with variable-length `/prefix` masks for hierarchical allocation and route aggregation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [01-physical-and-data-link](../01-physical-and-data-link/README.md) |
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
An **IPv4 address** is a 32-bit binary number (totaling $2^{32} = 4,294,967,296$ addresses) written in dotted-decimal notation as four 8-bit octets (`0–255`), such as `192.168.10.1`. Every IPv4 address is logically split into two parts: a **network prefix** (identifying the subnet) and a **host identifier** (identifying an interface on that subnet). **Classless Inter-Domain Routing (CIDR)** (RFC 4632) represents this split explicitly using slash notation (`a.b.c.d/n`), where `n` is the number of leading network bits.

## 2. Why It Exists
Original **classful addressing** (RFC 791) divided IPv4 into fixed boundaries: Class A (`/8`, 16.7M hosts), Class B (`/16`, 65,534 hosts), and Class C (`/24`, 254 hosts). This caused two critical failures:
1. **Address exhaustion:** An organization needing 500 hosts could not fit in a Class C (`/24`), so it received a Class B (`/16`), wasting over 65,000 addresses.
2. **Routing table explosion:** Without aggregation, every Class C network needed its own entry in the global Internet routing table.

CIDR solved both problems in 1993 by allowing arbitrary prefix lengths (`/0` to `/32`) and **supernetting** (route aggregation) of contiguous blocks into a single routing entry.

## 3. Intuition & Analogy
Think of an IPv4 address like a **building's phone system**:
- **Classful addressing** only lets you order phone blocks in sizes of 254, 65,534, or 16.7 million numbers—if you run a 300-person company, you must buy a 65,534-number block.
- **CIDR** lets you buy the exact power-of-two block you need (e.g., 512 numbers, `/23`) and lets the phone carrier summarize adjacent blocks (`2000–2999`) under one directory rule instead of listing every floor separately.

## 4. How It Works
A router or host separates the network portion from the host portion using a bitwise **AND** between the 32-bit IPv4 address and the 32-bit subnet mask.

```mermaid
flowchart LR
    IP["32-bit IPv4 Address<br/>192.168.10.25"] --> AND["Bitwise AND"]
    Mask["32-bit Mask (/26)<br/>255.255.255.192"] --> AND
    AND --> Net["Network ID<br/>192.168.10.0"]
    IP --> Split["Host Bits (32 - 26 = 6 bits)"]
    Split --> Range["Usable Hosts: .1 to .62<br/>Broadcast: .63"]
```

- **Network Address:** All host bits set to `0` (identifies the network itself; not assignable to a host).
- **Broadcast Address:** All host bits set to `1` (targets every host on that subnet).
- **Usable Host Addresses:** $2^{(32 - n)} - 2$ for prefixes $n \le 30$. (Special cases: `/31` per RFC 3021 provides 2 usable addresses for point-to-point links; `/32` identifies a single host route.)
- **Supernetting (Route Aggregation):** Contiguous power-of-two prefixes sharing the same parent bits are combined into a shorter prefix (e.g., four `/24` blocks merge into one `/22`).

### Classful Reference (Historical Context)
| Class | Leading Bits | First Octet Range | Default Mask | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **A** | `0...` | `1–126` (`127` loopback) | `/8` (`255.0.0.0`) | Very large networks |
| **B** | `10...` | `128–191` | `/16` (`255.255.0.0`) | Medium-to-large networks |
| **C** | `110...` | `192–223` | `/24` (`255.255.255.0`) | Small networks |
| **D** | `1110...` | `224–239` | N/A | IPv4 Multicast |
| **E** | `1111...` | `240–255` | N/A | Reserved / Experimental |

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Octet** | An 8-bit group (value `0–255`) forming one quarter of a 32-bit IPv4 address. |
| **Prefix Length (`/n`)** | Number of contiguous leading `1` bits in the subnet mask (`0 <= n <= 32`). |
| **Subnet Mask** | 32-bit bitmask with `n` leading `1`s and `32 - n` trailing `0`s separating network and host bits. |
| **Wildcard Mask** | Bitwise inverse of the subnet mask (used in ACLs and OSPF network statements). |
| **Network Address** | First address of a CIDR block (all host bits `0`). |
| **Broadcast Address** | Last address of a CIDR block (all host bits `1`). |
| **Supernetting (Route Aggregation)** | Combining multiple contiguous CIDR prefixes into a single shorter-prefix summary route. |
| **Longest Prefix Match (LPM)** | Forwarding rule where a router selects the matching route with the largest `/n` (most specific match). |

## 6. Worked Example / Numerical

### Example A: Analyzing `192.168.10.25/26`
1. **Prefix & Mask:** `/26` means 26 network bits and $32 - 26 = 6$ host bits.
   - Binary mask: `11111111.11111111.11111111.11000000` = `255.255.255.192`.
   - Wildcard mask: `0.0.0.63`.
2. **Block Size:** $2^6 = 64$ total addresses; usable hosts = $64 - 2 = 62$.
3. **Network Address:** `25` in binary is `00011001`. ANDing with `11000000` (`192`) gives `00000000` (`0`).
   - Network ID: `192.168.10.0/26`.
4. **Broadcast Address:** Set all 6 host bits to `1` (`00111111` = `63`).
   - Broadcast: `192.168.10.63`.
5. **Usable Host Range:** `192.168.10.1` through `192.168.10.62`.

### Example B: Route Aggregation (Supernetting)
Aggregate `192.168.16.0/24`, `192.168.17.0/24`, `192.168.18.0/24`, and `192.168.19.0/24`:
1. Write the 3rd octet in binary:
   - `16` = `00010000`
   - `17` = `00010001`
   - `18` = `00010010`
   - `19` = `00010011`
2. Count matching leading bits in the 3rd octet: `000100` (6 bits match).
3. Total matching prefix bits: $8 + 8 + 6 = 22$ bits.
4. **Aggregated Route:** `192.168.16.0/22` (covers `.16.0` through `.19.255`, 1,024 addresses).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of CIDR:**
  - Eliminates rigid Class A/B/C waste by matching block sizes to actual host counts.
  - Shrinks global BGP routing tables via hierarchical route aggregation.
  - Enables Longest Prefix Match (LPM) for granular traffic engineering.
- **Disadvantages & Trade-Offs:**
  - Slightly more complex mental math and configuration than fixed `/8`, `/16`, `/24` boundaries.
  - Still constrained by the 32-bit IPv4 space (~4.3 billion addresses), which required NAT and IPv6.
  - Power-of-two block boundaries still leave minor internal waste (e.g., needing 130 hosts forces a `/24` of 254 usable hosts).

## 8. Comparison Table
| Feature | Classful Addressing | CIDR (Classless) |
| :--- | :--- | :--- |
| **Prefix Boundaries** | Fixed (`/8`, `/16`, `/24`) | Variable (`/0` to `/32`) |
| **Mask Sent in Routing Updates** | No (inferred from first octet) | Yes (prefix length `/n` advertised) |
| **Route Aggregation** | Not supported across classes | Supported (supernetting) |
| **Address Utilization** | Poor (high waste) | High (right-sized blocks) |
| **Modern Usage** | Obsolete | Universal IPv4 standard |

## 9. Real-World Usage
- **Cloud VPCs (AWS/GCP/Azure):** You provision a VPC with a CIDR block such as `10.0.0.0/16` and carve it into `/24` or `/26` availability-zone subnets.
- **ISP & BGP Peering:** Regional Internet Registries (ARIN, RIPE, APNIC) allocate CIDR blocks (e.g., `/20` or `/22`) to ISPs, which announce aggregated prefixes in BGP.
- **Special Reserved Blocks:**
  - `127.0.0.0/8`: Loopback (`127.0.0.1` localhost).
  - `169.254.0.0/16`: Link-local / APIPA (auto-assigned when DHCP fails).
  - `0.0.0.0/0`: Default route (matches all destinations).

## 10. Common Misconceptions
- **"Class A/B/C still govern routing today."** False—modern routers ignore classful boundaries and use CIDR prefixes exclusively. Class letters only survive as casual shorthand (e.g., calling a `/24` a "Class C").
- **"`192.168.1.0` can never be a host IP."** False—in a `/23` (`192.168.0.0/23`), `192.168.1.0` has host bits `...00000001.00000000`, which is neither all-zeros nor all-ones, so it is a valid usable host address!
- **"`/31` has 0 usable hosts."** By the $2^h - 2$ formula it would, but **RFC 3021** explicitly allows `/31` on point-to-point router links to save addresses (both IPs are usable, no broadcast needed).

## 11. Quick Revision
- IPv4 uses 32-bit addresses ($4.29 \times 10^9$ total) written as four 8-bit octets.
- CIDR (`IP/n`) specifies `n` network bits and `32 - n` host bits.
- Total addresses in `/n` = $2^{32-n}$; usable host addresses = $2^{32-n} - 2$ (for $n \le 30$).
- Network ID = IP AND Mask (host bits all `0`); Broadcast = host bits all `1`.
- Supernetting aggregates contiguous power-of-two blocks into a shorter prefix to shrink routing tables.
- Routers forward packets using **Longest Prefix Match (LPM)**—the most specific matching route wins.
- **1-Minute Spoken Interview Answer:** "IPv4 assigns 32-bit logical addresses split into a network prefix and a host ID. Originally, classful addressing forced networks into rigid `/8`, `/16`, or `/24` sizes, wasting addresses and bloating routing tables. CIDR replaced classes with variable-length `/prefix` masks, allowing right-sized allocations like `/26` (62 usable hosts) and route aggregation—combining contiguous prefixes into a single summary route. Routers determine the network ID by bitwise ANDing the IP with the subnet mask and forward packets using Longest Prefix Match."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How many usable host IP addresses are in a /26 subnet, and why do we subtract 2?</summary>

- **Concise Answer (2–5 sentences):** A `/26` subnet leaves $32 - 26 = 6$ host bits, giving $2^6 = 64$ total addresses. Subtracting 2 leaves **62 usable host addresses**. The two reserved addresses are the network address (all host bits `0`) and the broadcast address (all host bits `1`).
- **Go Deeper:** For `192.168.10.0/26`, `.0` identifies the subnet itself and `.63` broadcasts to all hosts on that subnet; `.1` through `.62` are assignable to interfaces.
- **Likely Follow-Up:** *What happens for `/31` and `/32`?* `/31` is used on point-to-point links (RFC 3021) with 2 usable hosts and no broadcast; `/32` represents a single host route (e.g., loopback or firewall rule).
- **Common Trap:** Answering `64` instead of `62` by forgetting to subtract the network and broadcast addresses.
</details>

<details>
<summary>2. [Basic] What is the difference between a subnet mask and a wildcard mask?</summary>

- **Concise Answer (2–5 sentences):** A subnet mask uses contiguous leading `1`s to identify network bits and trailing `0`s for host bits (e.g., `255.255.255.0` for `/24`). A wildcard mask is its bitwise inverse (`0.0.0.255`), where `0` means "must match" and `1` means "ignore". Wildcard masks are commonly used in router ACLs and OSPF `network` statements.
- **Go Deeper:** To compute a wildcard mask quickly, subtract each octet of the subnet mask from `255` (e.g., `255.255.255.192` -> `0.0.0.63`).
- **Likely Follow-Up:** *Can a wildcard mask have non-contiguous `1`s?* Yes—unlike subnet masks, ACL wildcard masks can match non-contiguous bit patterns (e.g., all even/odd IPs), though contiguous masks are standard.
- **Common Trap:** Confusing `0.0.0.255` as a subnet mask instead of a wildcard mask.
</details>

<details>
<summary>3. [Basic] What are `127.0.0.1` and `169.254.0.0/16` used for?</summary>

- **Concise Answer (2–5 sentences):** `127.0.0.0/8` (typically `127.0.0.1`) is the loopback range; traffic sent to it stays inside the host's TCP/IP stack without hitting the physical NIC. `169.254.0.0/16` is the link-local (APIPA) range, which an OS automatically assigns when configured for DHCP but no DHCP server responds.
- **Go Deeper:** Link-local `169.254.0.0/16` packets are non-routable beyond the local broadcast domain. Cloud providers also use `169.254.169.254` for instance metadata services.
- **Likely Follow-Up:** *What does `0.0.0.0` mean in a socket bind vs. a routing table?* In a socket `bind()`, `0.0.0.0` means "listen on all local IPv4 interfaces"; in a routing table, `0.0.0.0/0` is the default route.
- **Common Trap:** Saying `169.254.x.x` means "no network card"—it actually means the NIC is up, DHCP failed, and the host self-assigned a link-local IP.
</details>

<details>
<summary>4. [Intermediate] Explain Longest Prefix Match (LPM) with an example.</summary>

- **Concise Answer (2–5 sentences):** When a packet's destination IP matches multiple entries in a router's forwarding table, Longest Prefix Match selects the route with the longest prefix length (largest `/n`). This ensures the most specific route takes precedence over broader summary or default routes.
- **Go Deeper:** If a table has `10.0.0.0/8`, `10.1.0.0/16`, and `10.1.2.0/24`, a packet destined for `10.1.2.50` matches all three, but the router picks `10.1.2.0/24` because `/24 > /16 > /8`.
- **Likely Follow-Up:** *How do hardware routers perform LPM at line rate?* Using **TCAM** (Ternary Content-Addressable Memory) or compressed multibit tries in ASICs.
- **Common Trap:** Thinking routers pick the first matching rule top-to-bottom like a firewall ACL—routing tables always use LPM regardless of entry order.
</details>

<details>
<summary>5. [Intermediate] Can you aggregate `192.168.1.0/24` and `192.168.2.0/24` into a single `/23`?</summary>

- **Concise Answer (2–5 sentences):** No. A valid `/23` block must start on an even third-octet boundary (`0, 2, 4, ...`). `192.168.1.0/24` (`00000001`) and `192.168.2.0/24` (`00000010`) differ at the 23rd bit, so aggregating them into `/22` (`192.168.0.0/22`) would also swallow `.0.0/24` and `.3.0/24`.
- **Go Deeper:** Aggregation requires two conditions: the blocks must be **contiguous**, of **equal power-of-two size**, and the starting address must be **aligned** to the new block size.
- **Likely Follow-Up:** *Which two `/24`s CAN merge with `192.168.2.0/24`?* `192.168.2.0/24` and `192.168.3.0/24` merge cleanly into `192.168.2.0/23`.
- **Common Trap:** Assuming any two adjacent `/24` networks can always be merged into a `/23`.
</details>

<details>
<summary>6. [Intermediate] Why is `10.20.1.0` a valid host address in `10.20.0.0/22`?</summary>

- **Concise Answer (2–5 sentences):** In `10.20.0.0/22`, the network spans `10.20.0.0` to `10.20.3.255`. Only `10.20.0.0` (all 10 host bits `0`) is the network address and `10.20.3.255` (all 10 host bits `1`) is the broadcast address. `10.20.1.0` has host bits `01.00000000`, making it a completely valid host IP.
- **Go Deeper:** Similarly, `10.20.0.255` is also a valid host IP in a `/22` because the last two bits of the third octet are `00`, not `11`.
- **Likely Follow-Up:** *Do some legacy OSes or devices struggle with `.0` or `.255` host IPs?* Modern IP stacks handle them properly, though some administrators avoid assigning them to reduce human confusion.
- **Common Trap:** Assuming every IP ending in `.0` is a network address and every IP ending in `.255` is a broadcast address.
</details>

<details>
<summary>7. [Intermediate] What problems did CIDR solve that classful addressing could not?</summary>

- **Concise Answer (2–5 sentences):** CIDR solved two existential crises of the early 1990s: rapid Class B exhaustion and exponential growth of the global BGP routing table. By decoupling prefix length from the first octet, organizations got right-sized blocks and ISPs could aggregate customer routes into single announcements.
- **Go Deeper:** Before CIDR, a mid-sized company needing 1,000 IPs either received a `/16` (wasting 64k IPs) or four separate `/24`s (quadrupling global routing entries). CIDR gave them a single `/22`.
- **Likely Follow-Up:** *Did CIDR completely prevent IPv4 exhaustion?* No—it delayed exhaustion by ~15–20 years, buying time for NAT and IPv6 deployment.
- **Common Trap:** Saying CIDR increased the total number of IPv4 addresses—it still has $2^{32}$ addresses; CIDR only improved allocation efficiency.
</details>

<details>
<summary>8. [Advanced] Why do cloud providers (e.g., AWS VPCs) reserve 5 IPs per subnet instead of 2?</summary>

- **Concise Answer (2–5 sentences):** Standard IPv4 reserves 2 addresses per subnet (network ID and broadcast). Cloud providers typically reserve 3 additional addresses—commonly `.1` for the virtual VPC router, `.2` for internal DNS, and `.3` for future use—leaving $2^{32-n} - 5$ usable IPs.
- **Go Deeper:** For example, an AWS `/28` subnet has 16 total IPs: `.0` (network), `.1` (VPC router), `.2` (DNS), `.3` (reserved), `.15` (broadcast), leaving 11 usable IPs for EC2/ENI interfaces.
- **Likely Follow-Up:** *What is the smallest subnet size AWS VPC allows?* `/28` (11 usable IPs), because a `/29` (8 IPs minus 5 = 3) or `/30` (4 IPs minus 5) leaves too few or zero usable hosts.
- **Common Trap:** Applying the textbook $2^h - 2$ formula directly to cloud VPC capacity planning and running out of IPs prematurely.
</details>

## 13. Practice Problems with Solutions

1. **Problem 1:** Given the IP `172.16.45.130/25`, find the network address, broadcast address, first usable host, last usable host, and total usable hosts.
   - **Solution:**
     - `/25` = `255.255.255.128`, host bits = $32 - 25 = 7$, block size = $2^7 = 128$, usable hosts = $128 - 2 = 126$.
     - Subnets in the 4th octet: `0–127` and `128–255`. Since `130` falls in `128–255`:
     - **Network:** `172.16.45.128` | **Broadcast:** `172.16.45.255` | **Usable:** `172.16.45.129` – `172.16.45.254`.

2. **Problem 2:** Aggregate `10.10.8.0/24`, `10.10.9.0/24`, `10.10.10.0/24`, and `10.10.11.0/24` into a single CIDR summary route.
   - **Solution:**
     - Third octets: `8` (`00001000`), `9` (`00001001`), `10` (`00001010`), `11` (`00001011`).
     - First 6 bits match (`000010`), so prefix = $8 + 8 + 6 = 22$.
     - **Summary Route:** `10.10.8.0/22`.

## 14. Further Reading
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://datatracker.ietf.org/doc/html/rfc3021)
- [IANA IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Subnetting and VLSM](./01-subnetting-and-vlsm.md)
