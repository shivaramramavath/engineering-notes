# Cloud Networking and VPC Concepts

> **Summary:** A Virtual Private Cloud (VPC) is an isolated, software-defined virtual network inside a public cloud where tenants define private CIDR blocks, subnets, route tables, gateways, and stateful/stateless security rules over a shared physical fabric.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Network Layer](../02-network-layer/README.md), [SDN and NFV Overview](./01-sdn-and-nfv-overview.md) |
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
A **Virtual Private Cloud (VPC)** (terminology used by AWS/GCP; **VNet** in Azure) is a logically isolated virtual network provisioned on a multi-tenant cloud provider's physical infrastructure. Within a VPC, you control IP addressing (RFC 1918 CIDR blocks), **subnets** (public vs. private), **route tables**, **Internet/NAT Gateways**, **Security Groups** (stateful instance-level firewalls), **Network ACLs** (stateless subnet-level firewalls), and cross-network connectivity (**VPC Peering**, **Transit Gateway**, **PrivateLink**).

---

## 2. Why It Exists
In a public cloud, thousands of unrelated customers share the same physical servers, switches, and fiber cables. Without virtualized network isolation:
1. **IP address collisions:** Two tenants could not both use `10.0.0.0/16` on the same physical fabric.
2. **Lateral movement & sniffing:** One tenant's VM could see or spoof another tenant's Layer-2/Layer-3 traffic.
3. **Lack of self-service topology:** Customers need to build multi-tier architectures (public web tier, private app/DB tier) and hybrid links to on-premises data centers in minutes via API/IaC without filing tickets for physical VLANs.

---

## 3. Intuition & Analogy
Think of a public cloud region as a giant physical office skyscraper (physical servers and switches). A **VPC** is an entire leased floor with your own internal room numbers (`10.0.0.0/16`), locked reception lobby (**public subnet + Internet Gateway**), badge-only back offices (**private subnets**), security guards at each office door (**Security Groups**), and a floor-level checkpoint (**Network ACL**). Another company on the next floor can use the exact same room numbers (`10.0.0.0/16`) without ever colliding with or seeing yours.

---

## 4. How It Works

### Under-the-Hood Overlay Encapsulation
Cloud providers run an **underlay** physical network using routable provider IPs and encapsulate tenant packets inside **overlay tunnels** (such as VXLAN, GENEVE, or custom Nitro/Andromeda hardware-offloaded encapsulation). When VM A (`10.0.1.5`) sends a packet to VM B (`10.0.2.8`) in the same VPC:
1. The hypervisor/DPU checks the VPC SDN mapping service and Security Groups.
2. It wraps VM A's packet in an outer header addressed to the physical host running VM B, tagged with the tenant's **VNI / VPC ID**.
3. The physical fabric routes the outer packet; the destination hypervisor/DPU strips the outer header and delivers the original packet to VM B.

### Public vs. Private Subnet Routing Architecture
```mermaid
flowchart TB
    Internet["Public Internet"] <--> IGW["Internet Gateway (IGW - 1:1 NAT)"]
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph PubSub["Public Subnet (10.0.1.0/24)"]
            ALB["Load Balancer / Bastion"]
            NAT["NAT Gateway"]
        end
        subgraph PrivSub["Private Subnet (10.0.2.0/24)"]
            App["App Servers / DB"]
        end
    end
    IGW <-->|"0.0.0.0/0 -> IGW"| ALB
    IGW <-->|"0.0.0.0/0 -> IGW"| NAT
    App -->|"Outbound 0.0.0.0/0 -> NAT GW"| NAT
    ALB <-->|"Internal VPC Route"| App
```
- **Public Subnet:** Has a route `0.0.0.0/0 -> Internet Gateway (IGW)`. Instances here with public/Elastic IPs can receive inbound Internet traffic and initiate outbound traffic.
- **Private Subnet:** Has NO direct route to the IGW. Outbound-only Internet access (e.g., for OS patches) routes `0.0.0.0/0 -> NAT Gateway` (which sits in a public subnet and translates private IPs to its own public IP).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **VPC / VNet** | Isolated virtual network scoped to a cloud region, defined by one or more IPv4/IPv6 CIDR blocks. |
| **Public vs. Private Subnet** | A subnet whose route table sends `0.0.0.0/0` to an Internet Gateway (public) vs. a NAT Gateway or nothing (private). |
| **Internet Gateway (IGW)** | Horizontally scaled, redundant VPC component performing 1:1 NAT between an instance's private IP and its assigned public IP. |
| **NAT Gateway** | Managed service allowing instances in private subnets to initiate outbound IPv4 Internet traffic while blocking unsolicited inbound connections. |
| **Security Group (SG)** | **Stateful** virtual firewall attached to a network interface/instance; only allows rules (no explicit deny); return traffic is automatically permitted. |
| **Network ACL (NACL)** | **Stateless** firewall at the subnet boundary; evaluates numbered allow/deny rules in order; requires explicit rules for both inbound and outbound return traffic. |
| **VPC Peering** | Direct 1:1 private network connection between two VPCs with non-overlapping CIDRs; **non-transitive** (A-B and B-C does not allow A-C). |
| **Transit Gateway / Cloud Router** | Hub-and-spoke managed router connecting dozens/thousands of VPCs and on-premises VPN/Direct Connect links transitively. |
| **PrivateLink / VPC Endpoints** | Private connectivity from a VPC to cloud services (e.g., S3, KMS) or another VPC's service without traversing the public Internet. |

---

## 6. Worked Example / Numerical

**Problem:** You design a VPC with CIDR `10.20.0.0/16` across 2 Availability Zones (AZ-a, AZ-b), needing 1 public subnet and 1 private subnet per AZ (4 subnets total). Each private subnet needs room for at least 500 hosts, and each public subnet needs room for at least 100 hosts. Remember that cloud providers (e.g., AWS) reserve **5 IP addresses** per subnet (network address, VPC router, DNS, future use, broadcast).

**Solution:**
1. **Private subnets (>= 500 hosts):**
   - `/24` provides $256 - 5 = 251$ usable IPs (too small).
   - `/23` provides $512 - 5 = 507$ usable IPs (fits >= 500).
   - Allocate:
     - Private AZ-a: `10.20.0.0/23` (`10.20.0.0` – `10.20.1.255`)
     - Private AZ-b: `10.20.2.0/23` (`10.20.2.0` – `10.20.3.255`)
2. **Public subnets (>= 100 hosts):**
   - `/25` provides $128 - 5 = 123$ usable IPs (fits >= 100).
   - Allocate:
     - Public AZ-a: `10.20.4.0/25` (`10.20.4.0` – `10.20.4.127`)
     - Public AZ-b: `10.20.4.128/25` (`10.20.4.128` – `10.20.4.255`)
3. **Remaining space:** `10.20.5.0` through `10.20.255.255` remains free for future database subnets or Kubernetes pod CIDRs.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Feature / Choice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **VPC Peering** | Low latency, no single bandwidth bottleneck, low cost (data transfer only). | Non-transitive; managing full-mesh peering among $N$ VPCs requires $N(N-1)/2$ links; overlapping CIDRs forbidden. |
| **Transit Gateway** | Transitive hub-and-spoke routing; simplifies $N$-VPC and hybrid connectivity. | Extra per-hour attachment fee + per-GB processing fee; adds one logical hop. |
| **NAT Gateway vs. Gateway/Interface Endpoints** | NAT Gateway works for any external IPv4 endpoint. | NAT Gateway charges per GB processed; using VPC Endpoints (PrivateLink) for cloud APIs avoids NAT GW data charges and keeps traffic off the Internet. |

---

## 8. Comparison Table

### Security Group vs. Network ACL

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Scope** | Instance / ENI (Network Interface) | Subnet boundary (all traffic entering/leaving subnet) |
| **Statefulness** | **Stateful** (return traffic auto-allowed) | **Stateless** (must explicitly allow return ephemeral ports) |
| **Rule Types** | Allow rules only (implicit deny all else) | Explicit Allow and Deny rules |
| **Evaluation** | All rules evaluated before deciding | Rules evaluated in ascending number order; stops at first match |
| **Primary Use** | Default micro-segmentation (e.g., Web -> App -> DB) | Broad subnet guardrails, explicitly blocking known bad IP ranges |

---

## 9. Real-World Usage
- **Three-Tier Web Architecture:** Public subnets host Application Load Balancers and NAT Gateways; private subnets host application containers and RDS databases with Security Groups chained (`ALB-SG` -> `App-SG` -> `DB-SG`).
- **Hybrid Cloud:** Enterprises connect on-premises data centers to a Transit Gateway via **Site-to-Site IPsec VPN** (over the Internet) or **Direct Connect / ExpressRoute / Cloud Interconnect** (dedicated private fiber).
- **SaaS Multi-Tenancy:** SaaS providers expose services via **PrivateLink**, allowing customers to consume the service inside their own VPC even if both sides use overlapping `10.0.0.0/16` CIDRs.

---

## 10. Common Misconceptions
1. **"Security Groups work on public IPs inside the VM."** False. Inside a VPC, an instance's NIC only sees its *private* IP; the Internet Gateway performs 1:1 NAT between the public IP and private IP outside the instance.
2. **"If I peer VPC A to B and B to C, A can talk to C."** False. VPC Peering is strictly **non-transitive**. You need a direct A-C peering link or a Transit Gateway.
3. **"Private subnets never need a route table."** Every subnet is associated with a route table; private subnets still need the local VPC route (e.g., `10.0.0.0/16 -> local`) and optionally `0.0.0.0/0 -> NAT Gateway`.
4. **"A NACL only needs an inbound rule for port 443."** False. Because NACLs are **stateless**, you must also allow outbound traffic to the client's ephemeral ports (e.g., `1024–65535`).

---

## 11. Quick Revision
- A **VPC** provides isolated, software-defined networking over shared cloud hardware using overlay encapsulation (VXLAN/GENEVE).
- **Public subnet** routes `0.0.0.0/0` to an **Internet Gateway**; **private subnet** has no IGW route (uses **NAT Gateway** for outbound-only Internet).
- **Security Groups** = stateful, ENI-level, allow-only. **NACLs** = stateless, subnet-level, numbered allow/deny.
- **VPC Peering** is non-transitive and requires non-overlapping CIDRs; **Transit Gateway** provides transitive hub-and-spoke routing.
- **VPC Endpoints / PrivateLink** keep traffic to cloud services (like S3) or SaaS providers on the cloud backbone without a NAT Gateway or public Internet.
- **1-Minute Spoken Interview Answer:** "A VPC is an isolated virtual network inside a public cloud where you define your own private CIDR block, subnets, route tables, and firewalls over the provider's shared physical fabric via overlay encapsulation. Subnets are made public by routing `0.0.0.0/0` to an Internet Gateway, while private subnets omit that route and optionally use a NAT Gateway for outbound-only access. Security is layered with stateful Security Groups at the instance interface and stateless Network ACLs at the subnet boundary. For multi-VPC connectivity, VPC Peering gives direct non-transitive links, whereas a Transit Gateway acts as a transitive hub, and PrivateLink exposes services privately even across overlapping CIDRs."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What makes a VPC subnet "public" vs. "private"?</summary>

- **Concise Answer (2–5 sentences):** A subnet's classification depends entirely on its associated route table, not its IP range. A public subnet has a route for `0.0.0.0/0` pointing to an Internet Gateway (IGW), enabling bidirectional Internet reachability for instances with public IPs. A private subnet has no route to an IGW, though it may route `0.0.0.0/0` to a NAT Gateway for outbound-only access.
- **Go Deeper:** In some clouds (like GCP), subnets are regional and firewall rules/external IP assignment determine exposure rather than per-subnet IGW routes, though the architectural concept of public vs. private tiers remains identical.
- **Likely Follow-Up:** What happens if you put an instance with a public IP inside a private subnet? (It still cannot be reached from the Internet because there is no IGW route for return traffic.)
- **Common Trap:** Thinking private subnets use RFC 1918 IPs while public subnets use public IPs; in a VPC, *all* subnets use private CIDR blocks internally.
</details>

<details>
<summary>2. [Basic] Compare Security Groups and Network ACLs.</summary>

- **Concise Answer (2–5 sentences):** Security Groups operate at the instance/ENI level, are **stateful** (return traffic is automatically allowed), and support only allow rules. Network ACLs operate at the subnet boundary, are **stateless** (requiring explicit rules for both request and response traffic), and evaluate numbered allow/deny rules in order.
- **Go Deeper:** You can reference another Security Group ID as a source in a Security Group rule (e.g., DB-SG allows TCP 5432 from App-SG), which automatically tracks dynamic auto-scaling instance IPs.
- **Likely Follow-Up:** Which is evaluated first for inbound traffic from outside the subnet? (The subnet's NACL first, then the destination instance's Security Group.)
- **Common Trap:** Forgetting to open outbound ephemeral ports (`1024–65535`) on a NACL, which breaks TCP responses.
</details>

<details>
<summary>3. [Basic] What is the difference between an Internet Gateway (IGW) and a NAT Gateway?</summary>

- **Concise Answer (2–5 sentences):** An Internet Gateway performs stateless 1:1 NAT between an instance's private IP and its assigned public IP, allowing both inbound and outbound Internet traffic. A NAT Gateway is stateful and allows instances in private subnets to initiate outbound connections to the Internet while blocking unsolicited inbound connections from the Internet.
- **Go Deeper:** Because a NAT Gateway itself needs Internet access to forward traffic, it must be placed inside a *public* subnet with a route to the IGW.
- **Likely Follow-Up:** Why do you deploy one NAT Gateway per Availability Zone in production? (If a single NAT Gateway's AZ goes down, private subnets in other AZs lose outbound Internet access, and cross-AZ NAT traffic incurs extra data charges.)
- **Common Trap:** Placing a NAT Gateway inside the private subnet it serves; it won't reach the Internet without being in a public subnet.
</details>

<details>
<summary>4. [Intermediate] Why is VPC Peering non-transitive, and how do you connect 20 VPCs cleanly?</summary>

- **Concise Answer (2–5 sentences):** VPC Peering is non-transitive by design to prevent unintended routing paths and simplify security boundaries: if A peers with B and B peers with C, A cannot reach C through B. Connecting 20 VPCs via full-mesh peering would require $20 \times 19 / 2 = 190$ peering links. Instead, you use a hub-and-spoke **Transit Gateway** (or Cloud WAN), which requires only 20 attachments and supports transitive routing.
- **Go Deeper:** Transit Gateways also support multiple route tables, letting you isolate "Production" VPCs from "Dev" VPCs while both share a central "Inspection/Firewall" VPC.
- **Likely Follow-Up:** When is VPC Peering still preferred over Transit Gateway? (When you only have 2–3 high-throughput VPCs and want zero per-GB gateway processing fees or minimum latency.)
- **Common Trap:** Assuming adding a static route in VPC A pointing to VPC B's peering connection for VPC C's CIDR will work; the cloud control plane rejects or drops transitive peering traffic.
</details>

<details>
<summary>5. [Intermediate] How can an app in a private VPC access S3 (or a SaaS service) without a NAT Gateway?</summary>

- **Concise Answer (2–5 sentences):** By using **VPC Endpoints** (Gateway Endpoints for S3/DynamoDB, or Interface Endpoints powered by **PrivateLink** for other services). Traffic goes directly from the private subnet over the cloud provider's internal backbone to the service, never touching the public Internet and bypassing NAT Gateway hourly and per-GB charges.
- **Go Deeper:** Interface Endpoints create an Elastic Network Interface (ENI) with a private IP inside your subnet and use Private DNS so standard SDK endpoints resolve to that private IP automatically.
- **Likely Follow-Up:** Can PrivateLink connect two VPCs that have overlapping `10.0.0.0/16` CIDRs? (Yes, because the service is exposed via a Load Balancer and a local ENI IP in the consumer VPC, avoiding IP routing conflicts.)
- **Common Trap:** Confusing VPC Peering (L3 routing, requires non-overlapping CIDRs) with PrivateLink (unidirectional L4 service consumption, works with overlapping CIDRs).
</details>

<details>
<summary>6. [Intermediate] Why do cloud providers reserve 5 IP addresses in every VPC subnet instead of 2?</summary>

- **Concise Answer (2–5 sentences):** Standard IPv4 subnetting reserves 2 addresses (network address and broadcast address). Cloud providers (like AWS) reserve 3 additional addresses: one for the virtual VPC router (`.1`), one for the VPC DNS resolver (`.2`), and one for future use (`.3`), leaving $2^{(32-prefix)} - 5$ usable host IPs.
- **Go Deeper:** For example, a `/28` subnet has 16 total IPs but only 11 usable IPs, while a `/24` has 251 usable IPs.
- **Likely Follow-Up:** Does a VPC support Layer-2 broadcast or multicast? (Standard VPCs do not support L2 broadcast/multicast; the broadcast address is reserved by convention.)
- **Common Trap:** Calculating `2^h - 2` in a cloud subnet sizing interview and ending up short by 3 IPs.
</details>

<details>
<summary>7. [Advanced] How does a VPC achieve multi-tenant isolation if two customers both use `10.0.0.0/16` on the same physical server?</summary>

- **Concise Answer (2–5 sentences):** The cloud fabric uses SDN overlay encapsulation (e.g., VXLAN, GENEVE, or custom hardware-offloaded Nitro/Andromeda encapsulation). Every packet leaving a VM is tagged with a unique tenant/VPC identifier and wrapped in an outer packet using physical host underlay IPs. The hypervisor or SmartNIC/DPU strips the outer header only after verifying the destination belongs to the same virtual network.
- **Go Deeper:** Because tenant MACs and IPs live strictly inside the encapsulated inner frame, two VMs on the same physical host can share identical `10.0.0.5` IPs without ever conflicting.
- **Likely Follow-Up:** What happens to ARP inside a VPC? (The hypervisor/DPU intercepts ARP requests and responds directly using SDN controller mappings—proxy ARP—avoiding L2 broadcast storms across the fabric.)
- **Common Trap:** Thinking VPCs use traditional 802.1Q VLANs across the entire cloud region; 802.1Q only has 4,096 VLAN IDs, which cannot scale to millions of cloud tenants.
</details>

<details>
<summary>8. [Advanced] An EC2/VM in a private subnet cannot reach an external API, even though a NAT Gateway exists. List the systematic checks you would perform.</summary>

- **Concise Answer (2–5 sentences):** First, verify the private subnet's route table has `0.0.0.0/0 -> NAT Gateway`. Second, verify the NAT Gateway is in a *public* subnet whose route table has `0.0.0.0/0 -> Internet Gateway` and has an Elastic/Public IP attached. Third, check Security Groups (outbound allowed) and both subnets' Network ACLs (inbound and outbound allow, including ephemeral ports `1024–65535`). Finally, verify DNS resolution (`VPC DNS` enabled).
- **Go Deeper:** Flow Logs (VPC Flow Logs) will immediately show `ACCEPT` or `REJECT` records at the ENI level, pinpointing whether a Security Group or NACL is dropping packets.
- **Likely Follow-Up:** Why would `ping` fail even if HTTPS works? (The Security Group or target server may block ICMP, or NAT/firewall rules only permit TCP 443.)
- **Common Trap:** Blaming the instance's Security Group inbound rules when the issue is actually the NACL blocking *return* traffic on ephemeral ports.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You need to connect an on-premises network (`192.168.0.0/16`) to 3 VPCs (`10.1.0.0/16`, `10.2.0.0/16`, `10.3.0.0/16`) over a single AWS Direct Connect / dedicated fiber link, and the 3 VPCs also need to communicate with each other. What architecture should you choose and why?
- **Solution:** Use a **Transit Gateway** as the central hub. Attach all 3 VPCs and the Direct Connect Gateway (or VPN) to the Transit Gateway. Because all CIDRs are non-overlapping and Transit Gateway supports transitive routing, all 3 VPCs and the on-premises network can route to each other cleanly without a peering mesh.

**Problem 2:** A private subnet has CIDR `172.16.10.0/26`. How many usable IP addresses are available in AWS, and what are the 5 reserved IPs?
- **Solution:** A `/26` has $2^{32-26} = 64$ total IPs. Subtracting 5 reserved IPs leaves **59 usable IPs**. The reserved IPs are: `172.16.10.0` (network), `172.16.10.1` (VPC router), `172.16.10.2` (VPC DNS), `172.16.10.3` (future use), and `172.16.10.63` (broadcast).

---

## 14. Further Reading
- [AWS Documentation — How Amazon VPC Works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Google Cloud — VPC Network Overview](https://cloud.google.com/vpc/docs/vpc)
- [Azure Virtual Network Documentation](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)

---
**Navigation:** [Previous: SDN and NFV Overview](./01-sdn-and-nfv-overview.md) | [Module Index](./README.md) | [Next: IoT Protocols Overview](./03-iot-protocols-overview.md)
