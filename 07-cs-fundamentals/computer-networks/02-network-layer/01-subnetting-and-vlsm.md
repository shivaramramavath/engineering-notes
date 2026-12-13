# Subnetting and VLSM

> **Summary:** Subnetting divides a single IP network into smaller subnetworks, while Variable Length Subnet Masking (VLSM) allocates differently sized prefixes from the same parent block to minimize wasted addresses.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–40 min |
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
**Subnetting** is the process of borrowing bits from the host portion of an IPv4 network prefix to create multiple smaller, isolated broadcast domains (subnets). In **Fixed-Length Subnet Masking (FLSM)**, every subnet shares the exact same prefix length. In **Variable Length Subnet Masking (VLSM)**, each subnet is assigned its own prefix length tailored to its host requirement (e.g., `/25` for a 100-host LAN and `/30` for a 2-host router link).

## 2. Why It Exists
- **Broadcast containment:** Without subnetting, all hosts share one Layer 2 broadcast domain, flooding ARP/DHCP traffic across thousands of devices.
- **Security & policy isolation:** Separating servers, guest Wi-Fi, and finance into distinct subnets allows firewalls/ACLs to enforce inter-subnet rules.
- **Address efficiency (VLSM):** FLSM forces every subnet to accommodate the *largest* department's size—using `/25` (126 hosts) for a 2-host point-to-point link wastes 124 IPs. VLSM eliminates that waste.

## 3. Intuition & Analogy
Imagine slicing a **64-slice sheet cake** for guests with different appetites:
- **FLSM** cuts the cake into 4 equal 16-slice squares. If one guest only wants 2 slices, 14 slices go to waste.
- **VLSM** cuts the largest portion first (a 32-slice half), then cuts the remaining half into a 16-slice quarter, an 8-slice eighth, and two 4-slice pieces—leaving zero wasted slices and keeping every cut aligned to power-of-two halves.

## 4. How It Works
VLSM follows a strict **largest-first allocation** rule so blocks stay aligned on power-of-two boundaries and never overlap:

```mermaid
flowchart TD
    Root["Parent Block: 192.168.100.0/24 (256 IPs)"] --> Split1["Split in half (/25)"]
    Split1 --> Eng["192.168.100.0/25<br/>Engineering (100 hosts)"]
    Split1 --> Rem1["192.168.100.128/25 (Free)"]
    Rem1 --> Split2["Split in half (/26)"]
    Split2 --> Sales["192.168.100.128/26<br/>Sales (50 hosts)"]
    Split2 --> Rem2["192.168.100.192/26 (Free)"]
    Rem2 --> Split3["Split in half (/27)"]
    Split3 --> Supp["192.168.100.192/27<br/>Support (25 hosts)"]
    Split3 --> Rem3["192.168.100.224/27 (Free)"]
    Rem3 --> Split4["Split in half (/28)"]
    Split4 --> Admin["192.168.100.224/28<br/>Admin (10 hosts)"]
    Split4 --> Rem4["192.168.100.240/28 (Free)"]
```

### Step-by-Step Method
1. **Sort** all subnet requirements from **largest host count to smallest**.
2. For each requirement $H$, find the smallest $h$ such that $2^h - 2 \ge H$. The required prefix is $/(32 - h)$.
3. **Allocate** the next available aligned block of size $2^h$ (subdividing a larger free block in halves if needed).
4. **Verify** no two allocated ranges overlap.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **FLSM (Fixed-Length Subnet Masking)** | Dividing a network into equal-sized subnets with identical masks. |
| **VLSM (Variable Length Subnet Masking)** | Dividing a network into unequal-sized subnets tailored to each segment's host count. |
| **Borrowed Bits ($s$)** | Host bits converted to subnet bits; creates $2^s$ equal subnets. |
| **Magic Number (Block Size)** | $256 - \text{interesting octet of mask}$, equal to the step size between consecutive subnets. |
| **Slash-30 (`/30`)** | 4-IP subnet (2 usable hosts), standard for point-to-point router links (or `/31` per RFC 3021). |
| **Subnet Overlap** | Configuration error where two subnets share IP addresses, breaking routing. |

## 6. Worked Example / Numerical

*(All values below verified using Python's `ipaddress` module.)*

### Example A: Fixed-Length Subnetting (FLSM)
Split `172.16.0.0/22` into **4 equal subnets**:
1. Needed subnets = $4 = 2^2 \implies$ borrow $s = 2$ bits.
2. New prefix = $22 + 2 = /24$ (`255.255.255.0`), giving $2^8 - 2 = 254$ usable hosts per subnet.
3. Result:
   - **Subnet 0:** `172.16.0.0/24` | Usable: `172.16.0.1 – 172.16.0.254` | Broadcast: `172.16.0.255`
   - **Subnet 1:** `172.16.1.0/24` | Usable: `172.16.1.1 – 172.16.1.254` | Broadcast: `172.16.1.255`
   - **Subnet 2:** `172.16.2.0/24` | Usable: `172.16.2.1 – 172.16.2.254` | Broadcast: `172.16.2.255`
   - **Subnet 3:** `172.16.3.0/24` | Usable: `172.16.3.1 – 172.16.3.254` | Broadcast: `172.16.3.255`

### Example B: VLSM Allocation from `192.168.100.0/24`
Allocate subnets for: Engineering (100 hosts), Sales (50 hosts), Support (25 hosts), Admin (10 hosts), and two Router WAN links (2 hosts each).

1. **Sort largest to smallest & pick prefixes:**
   - Engineering (100): $2^7 - 2 = 126 \ge 100 \implies /25$ (block size 128)
   - Sales (50): $2^6 - 2 = 62 \ge 50 \implies /26$ (block size 64)
   - Support (25): $2^5 - 2 = 30 \ge 25 \implies /27$ (block size 32)
   - Admin (10): $2^4 - 2 = 14 \ge 10 \implies /28$ (block size 16)
   - Router Link 1 (2): $2^2 - 2 = 2 \ge 2 \implies /30$ (block size 4)
   - Router Link 2 (2): $2^2 - 2 = 2 \ge 2 \implies /30$ (block size 4)

2. **Allocate sequentially:**

| Segment | Needed | Prefix & Mask | Network ID | Usable Host Range | Broadcast |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Engineering** | 100 | `/25` (`255.255.255.128`) | `192.168.100.0` | `.1 – .126` (126) | `.127` |
| **Sales** | 50 | `/26` (`255.255.255.192`) | `192.168.100.128` | `.129 – .190` (62) | `.191` |
| **Support** | 25 | `/27` (`255.255.255.224`) | `192.168.100.192` | `.193 – .222` (30) | `.223` |
| **Admin** | 10 | `/28` (`255.255.255.240`) | `192.168.100.224` | `.225 – .238` (14) | `.239` |
| **Router Link 1** | 2 | `/30` (`255.255.255.252`) | `192.168.100.240` | `.241 – .242` (2) | `.243` |
| **Router Link 2** | 2 | `/30` (`255.255.255.252`) | `192.168.100.244` | `.245 – .246` (2) | `.247` |

3. **Remaining Free Space:** `192.168.100.248/29` (8 addresses: `.248–.255`) remains unallocated for future growth!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of VLSM:**
  - Maximizes IPv4 utilization (in Example B, 248 of 256 IPs are cleanly allocated with zero overlap).
  - Enables hierarchical summarization when subnets are grouped per site/floor.
- **Disadvantages & Trade-Offs:**
  - Requires classless routing protocols (OSPF, EIGRP, BGP, RIPv2) that carry subnet masks in updates; legacy RIPv1 cannot support VLSM.
  - Harder to troubleshoot manually if allocations are fragmented out of order.
  - Tightly sized subnets leave little room for unexpected host growth without renumbering.

## 8. Comparison Table
| Criterion | FLSM | VLSM |
| :--- | :--- | :--- |
| **Subnet Sizes** | All identical | Varied per requirement |
| **IP Efficiency** | Low (sized to largest need) | High (minimal waste) |
| **Planning Complexity** | Simple | Moderate (must sort largest-first) |
| **Routing Protocol Support** | Works with classful & classless | Requires classless protocols |
| **Best Use Case** | Uniform branch offices | Mixed LANs + WAN point-to-point links |

## 9. Real-World Usage
- **Enterprise Campus Design:** Large `/23` or `/24` subnets for user VLANs, `/27` or `/28` for management/DMZ segments, and `/30` or `/31` for router-to-router uplinks.
- **Cloud VPC Subnets:** Carving a `/16` VPC into `/20` public/private application subnets and `/28` transit/NAT-gateway subnets.

## 10. Common Misconceptions
- **"You can allocate smallest-first in VLSM."** If you allocate a `/30` at `.0–.3` and then try to place a `/25` (128 IPs) starting at `.4`, it is misaligned (`128` must start at `.0` or `.128`), fragmenting the address space. Always sort **largest-first**.
- **"`/24` + `/24` = `/48`."** Halving a prefix *adds* 1 to the prefix length (`/24` -> two `/25`s); doubling a block *subtracts* 1 (`/25` + `/25` -> `/24`).

## 11. Quick Revision
- Borrowing $s$ host bits creates $2^s$ equal subnets; remaining $h$ host bits yield $2^h - 2$ usable hosts.
- VLSM allocates differently sized subnets from one parent block without overlap.
- Always sort VLSM requirements from **largest host count to smallest** before assigning ranges.
- Every CIDR block of size $2^h$ must start at a multiple of $2^h$.
- Use `/30` (2 hosts) or `/31` (RFC 3021, 2 hosts) for point-to-point router links.
- VLSM requires classless routing protocols (OSPF, BGP, RIPv2) that advertise prefix lengths.
- **1-Minute Spoken Interview Answer:** "Subnetting borrows host bits to split a network into smaller broadcast domains. Fixed-Length Subnet Masking gives every subnet the same mask, which wastes IPs when a 2-host WAN link gets the same `/25` as a 100-host LAN. VLSM solves this by assigning variable prefix lengths from the same parent block—for instance, a `/25`, `/26`, and `/30`—allocated strictly from largest to smallest so every block stays aligned on power-of-two boundaries without overlapping."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why must you allocate subnets from largest to smallest in VLSM?</summary>

- **Concise Answer (2–5 sentences):** Every CIDR block of size $2^h$ must start on an address that is a multiple of $2^h$ (e.g., a `/25` of size 128 must start at `.0` or `.128`). Allocating largest-first guarantees each smaller block fits cleanly into the remaining aligned halves without fragmenting the space.
- **Go Deeper:** If you allocate `.0/30` first, `.0–.3` is taken, making `.0/25` unusable and forcing the `/25` to `.128`, leaving `.4–.127` awkwardly fragmented.
- **Likely Follow-Up:** *What if you have two equal-sized subnets?* Their relative order doesn't matter; either can go first.
- **Common Trap:** Thinking you can start a `/25` at `.4` (`192.168.1.4/25` is invalid—its network ID is still `.0`).
</details>

<details>
<summary>2. [Basic] How many `/28` subnets can be created from a single `/24` network?</summary>

- **Concise Answer (2–5 sentences):** Moving from `/24` to `/28` borrows $28 - 24 = 4$ bits. That yields $2^4 = 16$ equal `/28` subnets, each with $2^4 - 2 = 14$ usable host addresses.
- **Go Deeper:** Check by total IPs: $256 / 16 = 16$ subnets.
- **Likely Follow-Up:** *What are the network IDs of the first three `/28` subnets in `192.168.1.0/24`?* `.0`, `.16`, and `.32`.
- **Common Trap:** Confusing the number of subnets (`16`) with the number of usable hosts per subnet (`14`).
</details>

<details>
<summary>3. [Intermediate] Two hosts are `192.168.1.60/26` and `192.168.1.70/26`. Are they on the same subnet?</summary>

- **Concise Answer (2–5 sentences):** No. A `/26` has a block size of 64 (`0–63`, `64–127`, `128–191`, `192–255`). `192.168.1.60` belongs to `192.168.1.0/26`, while `192.168.1.70` belongs to `192.168.1.64/26`, so they must communicate through a router.
- **Go Deeper:** Host `.60` sends an ARP request only if the destination is in `.0–.63`; for `.70`, it ARPs for its default gateway's MAC address.
- **Likely Follow-Up:** *What if both hosts were misconfigured with `/25` instead?* Then both would fall inside `192.168.1.0/25` (`0–127`) and be on the same subnet.
- **Common Trap:** Guessing they are on the same subnet just because `.60` and `.70` are only 10 numbers apart.
</details>

<details>
<summary>4. [Intermediate] What happens if one host is configured as `10.0.0.10/24` and another on the same VLAN is `10.0.0.200/25`?</summary>

- **Concise Answer (2–5 sentences):** Asymmetric subnet masks cause one-way communication failures. `.10/24` thinks `.200` is local and sends an ARP request, while `.200/25` thinks `.10` is on a remote subnet (`10.0.0.128/25` vs `10.0.0.0/25`) and sends its reply to the default gateway.
- **Go Deeper:** Unless proxy ARP masks the bug, ping and TCP handshakes fail intermittently or completely.
- **Likely Follow-Up:** *How do you diagnose this quickly?* Compare `ip addr` / `ipconfig` masks on both endpoints and check the ARP table.
- **Common Trap:** Assuming two hosts in the same VLAN will always talk if their first three octets match.
</details>

<details>
<summary>5. [Intermediate] Why are `/30` subnets standard for WAN links, and when would you use `/31` instead?</summary>

- **Concise Answer (2–5 sentences):** A `/30` gives 4 IPs (network, 2 usable router IPs, broadcast), which is the smallest classic subnet with 2 hosts. On point-to-point links where broadcast is unnecessary, **RFC 3021** allows `/31` (2 usable IPs, 0 wasted), doubling WAN address efficiency.
- **Go Deeper:** Some older appliances or cloud platforms reject `/31`, so `/30` remains the safest universal default unless both routers support RFC 3021.
- **Likely Follow-Up:** *Can you use `/31` on a multi-access Ethernet switch with 2 hosts and a gateway?* No—you need 3 usable IPs plus broadcast, which requires at least `/29` (6 usable).
- **Common Trap:** Saying `/30` has 4 usable hosts.
</details>

<details>
<summary>6. [Intermediate] How do you quickly find the subnet ID of `172.20.135.42/19`?</summary>

- **Concise Answer (2–5 sentences):** `/19` leaves $24 - 19 = 5$ host bits in the 3rd octet, so the 3rd-octet block size is $2^5 = 32$. Multiples of 32 are `0, 32, 64, 96, 128, 160...`. Since `135` falls between `128` and `159`, the network ID is `172.20.128.0/19`.
- **Go Deeper:** Its broadcast address is `172.20.159.255`, and usable hosts span `172.20.128.1` to `172.20.159.254` ($2^{13} - 2 = 8,190$ hosts).
- **Likely Follow-Up:** *What is the subnet mask for `/19`?* `255.255.224.0` ($256 - 32 = 224$).
- **Common Trap:** Forgetting to zero out the 4th octet (`42` becomes `0` in the network ID).
</details>

<details>
<summary>7. [Advanced] How does VLSM interact with route summarization at an area border router (ABR)?</summary>

- **Concise Answer (2–5 sentences):** If VLSM blocks are assigned contiguously from a single parent block per site (e.g., all Building A subnets inside `10.1.0.0/20`), the ABR can advertise a single `/20` summary route to the core instead of dozens of `/26` and `/30` routes. If VLSM allocations are scattered across sites, summarization becomes impossible and routing tables bloat.
- **Go Deeper:** This is why IPAM (IP Address Management) tools reserve contiguous supernet blocks per region/site before doing local VLSM.
- **Likely Follow-Up:** *What is a "blackhole route" in summarization?* A `Null0` summary route on the ABR that drops packets for unused sub-blocks inside the summary, preventing routing loops.
- **Common Trap:** Believing VLSM automatically summarizes routes—only contiguous, well-planned allocations can be summarized.
</details>

<details>
<summary>8. [Advanced] You need 500 usable hosts in one subnet. How many IPs are wasted if you use `/23` vs `/22`?</summary>

- **Concise Answer (2–5 sentences):** A `/23` provides $2^9 - 2 = 510$ usable hosts, which fits 500 hosts and leaves only 10 unused IPs (512 total - 2 reserved - 500 used = 10). A `/22` provides 1,022 usable hosts, wasting 522 IPs.
- **Go Deeper:** If you expect the subnet to grow past 510 hosts within a year, choosing `/22` now avoids a painful renumbering migration later—an intentional capacity-vs-efficiency trade-off.
- **Likely Follow-Up:** *Why not give them two `/24`s?* Two `/24`s (254 + 254 = 508 usable) create two separate Layer 2 broadcast domains requiring routing between them, rather than one flat subnet.
- **Common Trap:** Thinking `/24` has 256 usable hosts so two `/24`s aren't enough—even `/24` only has 254 usable hosts.
</details>

## 13. Practice Problems with Solutions

1. **Problem (VLSM Design):** Allocate subnets from `10.20.0.0/23` (512 IPs: `10.20.0.0 – 10.20.1.255`) for:
   - Branch A: 200 hosts
   - Branch B: 120 hosts
   - Branch C: 60 hosts
   - WAN Link 1: 2 hosts
   - **Solution (verified via Python `ipaddress`):**
     - **Branch A (200 hosts -> `/24`, 254 usable):** `10.20.0.0/24` | Usable: `10.20.0.1 – 10.20.0.254` | Broadcast: `10.20.0.255`
     - **Branch B (120 hosts -> `/25`, 126 usable):** `10.20.1.0/25` | Usable: `10.20.1.1 – 10.20.1.126` | Broadcast: `10.20.1.127`
     - **Branch C (60 hosts -> `/26`, 62 usable):** `10.20.1.128/26` | Usable: `10.20.1.129 – 10.20.1.190` | Broadcast: `10.20.1.191`
     - **WAN Link 1 (2 hosts -> `/30`, 2 usable):** `10.20.1.192/30` | Usable: `10.20.1.193 – 10.20.1.194` | Broadcast: `10.20.1.195`

2. **Problem (FLSM):** Divide `192.168.50.0/24` into 8 equal subnets. What is the prefix, usable hosts per subnet, and the range of Subnet #3 (0-indexed)?
   - **Solution:**
     - $8 = 2^3 \implies$ borrow 3 bits -> `/27` (`255.255.255.224`), block size = 32, usable = $32 - 2 = 30$.
     - Subnet #3 starts at $3 \times 32 = 96$: `192.168.50.96/27`, usable `.97 – .126`, broadcast `.127`.

## 14. Further Reading
- [RFC 1878: Variable Length Subnet Table For IPv4](https://datatracker.ietf.org/doc/html/rfc1878)
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)

---
**Navigation:** [Previous: IPv4 Addressing and CIDR](./00-ipv4-addressing-and-cidr.md) | [Module Index](./README.md) | [Next: NAT and Private Addresses](./02-nat-and-private-addresses.md)
