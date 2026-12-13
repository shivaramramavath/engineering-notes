# Network Segmentation

> **Summary:** Network segmentation divides a cloud or corporate network into isolated zones and micro-segments with explicit allowlist policies so a breach in one tier cannot laterally move to sensitive data stores or control planes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS/IPS, and SIEM](../04-network-security/04-firewalls-ids-ips-and-siem.md), [Zero Trust Architecture](../02-identity-and-access/05-zero-trust.md) |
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
**Network segmentation** is the architectural practice of partitioning a network into distinct security zones—and enforcing strict **default-deny** traffic rules between them—based on trust level, data sensitivity, and workload function.

In modern cloud and Kubernetes environments, segmentation operates at two levels:
1. **Macro-segmentation:** Separating environments (Prod vs. Dev), VPCs, and subnets (Public DMZ, Private App, Isolated Data).
2. **Micro-segmentation:** Enforcing workload-to-workload policies (e.g., Security Groups, Kubernetes `NetworkPolicy`, or service-mesh mTLS `AuthorizationPolicy`) so *only* the `orders-api` pod can reach the `orders-db` on port `5432`.

## 2. Why It Exists
Flat networks (where every server in a data centre or VPC can reach every other server) are catastrophic during a breach:
- **Stops Lateral Movement:** If an attacker compromises a public-facing web server, segmentation prevents them from scanning internal databases, SSHing into payment nodes, or reaching domain controllers.
- **Shrinks Compliance Scope:** Isolating Cardholder Data Environments (CDE) reduces PCI-DSS audit scope to only the segmented zone.
- **Controls Egress Exfiltration:** Restricting outbound internet traffic (egress filtering) blocks compromised workloads from downloading payloads or phoning home to command-and-control servers.

## 3. Intuition & Analogy
Think of **watertight bulkheads in a submarine**. If the hull is punctured in Compartment 1, sealing the watertight doors contains the flooding to that single compartment, and the submarine stays afloat. Without bulkheads (a flat network), water floods the entire vessel from a single leak. Network segmentation builds watertight bulkheads between your internet-facing tier, your application tier, your databases, and your management plane.

## 4. How It Works
A classic 3-tier cloud VPC combines **public/private subnets**, **stateless NACLs**, **stateful Security Groups**, and **egress controls**:

```mermaid
flowchart LR
    Inet(["Internet"]) -->|"HTTPS 443"| ALB["Public Subnet<br/>(Load Balancer / WAF)"]
    ALB -->|"App Port 8080<br/>(SG-App allows SG-ALB)"| App["Private App Subnet<br/>(App Servers / K8s Pods)"]
    App -->|"TCP 5432<br/>(SG-DB allows SG-App)"| DB[("Isolated Data Subnet<br/>(RDS PostgreSQL - No Internet)")]
    App -. "VPC Endpoint (PrivateLink)" .-> S3["Cloud Object Storage"]
```

Key enforcement mechanisms:
1. **Routing & Subnet Isolation:** Only Load Balancers/NAT Gateways sit in Public Subnets (with an Internet Gateway route). App servers live in Private Subnets; Databases live in **Isolated Subnets** with zero route to the Internet.
2. **Stateful Security Groups (Allowlist Chaining):** Instead of IP ranges, reference the upstream Security Group ID (`SG-DB` allows `5432` *only* from `SG-App`).
3. **Kubernetes `NetworkPolicy` (Default-Deny):** By default, all pods in a Kubernetes cluster can talk to all other pods. Applying a default-deny `NetworkPolicy` forces every service to declare explicit `ingress` and `egress` allow rules.
4. **Private Endpoints (PrivateLink):** Traffic to S3, KMS, or Secrets Manager stays on the cloud backbone rather than traversing the public internet.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Macro-Segmentation** | Coarse-grained isolation using separate VPCs, accounts, VLANs, or subnets (e.g., Prod vs. Dev, Public vs. Private). |
| **Micro-Segmentation** | Fine-grained, workload-level policies (Security Groups, K8s `NetworkPolicy`, mTLS) restricting east-west traffic between individual services. |
| **North-South Traffic** | Traffic entering or leaving the network perimeter (Client <-> Load Balancer/Internet). |
| **East-West Traffic** | Lateral traffic between internal workloads/services inside the VPC or cluster. |
| **Stateful vs. Stateless Firewall** | Stateful (Security Groups) automatically allows return traffic for established connections; Stateless (NACLs) requires explicit inbound and outbound rules. |
| **Egress Filtering** | Restricting outbound connections from internal servers to only approved destinations/ports. |

## 6. Worked Example / Numerical
**Scenario:** Comparing blast radius in a **flat cluster** vs. a **micro-segmented cluster** with **100 microservices** (all-to-all mesh vs. least-privilege graph).
- **Flat Kubernetes Cluster (no `NetworkPolicy`):**
  Every pod can connect to every other pod (`N × (N - 1)` directed paths). For `N = 100`, there are `100 × 99 = 9,900` possible lateral paths. A single compromised marketing pod can probe all 99 other services (including billing, auth, and `etcd`/metadata endpoints).
- **Micro-Segmented Cluster (Default-Deny + explicit allowlists):**
  Suppose each service averages **3 legitimate downstream dependencies** (plus DNS). Total allowed paths = `100 × 3 = 300` paths.
  - Lateral attack surface is reduced from `9,900` to `300` paths—a **96.97% reduction** in reachable targets, and if the marketing pod has `0` routes to `billing-db`, direct lateral pivot is **0%**.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Details |
| :--- | :--- |
| **Advantages** | Contains breaches (stops lateral movement); blocks unauthorised egress; narrows compliance scope (PCI-DSS/HIPAA). |
| **Disadvantages** | Operational complexity—misconfigured rules can break legitimate service-to-service calls or DNS (`UDP/TCP 53`). |
| **Trade-Offs** | **L3/L4 segmentation** (Security Groups / basic `NetworkPolicy`) is fast and simple but cannot inspect HTTP paths; **L7 service-mesh segmentation** (Istio/Cilium) enforces identity + HTTP method/path but adds proxy/eBPF complexity. |

## 8. Comparison Table
| Control | Scope | Stateful? | Typical Layer | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **Subnet / Route Table** | Subnet-wide | N/A (routing) | L3 | Separating Public DMZ, Private App, Isolated DB |
| **Cloud NACL** | Subnet boundary | No (Stateless) | L3/L4 | Coarse subnet guardrails, blocking known bad CIDRs |
| **Security Group** | Instance / ENI | Yes (Stateful) | L3/L4 | Workload-to-workload allowlisting inside VPC |
| **K8s `NetworkPolicy` (e.g., Cilium)** | Pod labels / Namespaces | Yes | L3/L4 (L7 with Cilium) | East-west isolation inside Kubernetes |
| **Service Mesh (`AuthorizationPolicy`)** | Cryptographic SPIFFE ID | Yes | L7 (mTLS + HTTP) | Zero Trust identity-based service-to-service authz |

## 9. Real-World Usage
- **Kubernetes Default-Deny Baseline:** Platform teams deploy a baseline `NetworkPolicy` in every namespace blocking all ingress/egress by default, plus an explicit rule allowing DNS (`kube-dns` port `53`) and required service peers.
- **Bastion-Free Administration:** Replacing public SSH (`0.0.0.0/0:22`) jump hosts with private-subnet access via AWS Systems Manager Session Manager or Identity-Aware Proxies (IAP).
- **Production vs. Non-Production Isolation:** Putting Dev/Staging in separate cloud accounts and VPCs with zero VPC peering to Production so a compromised dev box cannot reach prod databases.

## 10. Common Misconceptions
- **"Private subnets mean we don't need Security Groups or mTLS."** If an attacker compromises one web server via an app bug (like SSRF or RCE), they are *already inside* the private subnet; Security Groups and Zero Trust mTLS are what stop them from reaching the DB.
- **"Kubernetes `NetworkPolicy` YAML works on every cluster automatically."** `NetworkPolicy` is only enforced if the cluster's CNI plugin supports it (e.g., Calico, Cilium); basic default CNIs like `flannel` ignore `NetworkPolicy` objects silently!
- **"Only inbound (ingress) firewall rules matter."** Unfiltered outbound (egress) access lets attackers download tools, establish reverse shells, and exfiltrate stolen data freely.

## 11. Quick Revision
- **Segmentation** replaces flat networks with isolated zones (**macro-segmentation**) and workload-level allowlists (**micro-segmentation**).
- Always separate **Public (ALB/NAT)**, **Private (App)**, and **Isolated (DB)** subnets; databases should never have public IPs or internet routes.
- **Security Groups** are **stateful** (allow-only); **NACLs** are **stateless** (require explicit return rules and support explicit deny).
- In Kubernetes, enforce **default-deny `NetworkPolicy`** with a CNI that supports it (Calico/Cilium)—and remember to allow DNS (`53`).
- Combine network segmentation with **Identity/mTLS (Zero Trust)** for true defence in depth.
- **1-Minute Spoken Interview Answer:** "Network segmentation divides infrastructure into isolated zones so a single compromised workload cannot move laterally across the environment. At the macro level, we separate prod from non-prod accounts and split VPCs into public, private application, and isolated database subnets with no internet route. At the micro level, we chain stateful Security Groups, apply default-deny Kubernetes NetworkPolicies with egress filtering, and pair them with L7 Zero Trust mTLS so every east-west connection is both network-restricted and identity-verified."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between North-South and East-West traffic, and why do both need controls?</summary>

- **Concise Answer (2–5 sentences):** **North-South traffic** flows between external clients/internet and your perimeter (e.g., user -> Load Balancer), whereas **East-West traffic** flows laterally between internal servers, microservices, and databases inside your VPC or cluster. Securing only North-South traffic leaves a "hard shell, soft centre" where an attacker who breaches one web server can move freely across internal systems.
- **Go Deeper:** In modern microservice architectures, 70–80%+ of all network packets are East-West, making micro-segmentation and mTLS essential.
- **Likely Follow-Up:** What tools inspect North-South vs. East-West? North-South uses WAF, DDoS protection, and Edge Firewalls; East-West uses Security Groups, Kubernetes `NetworkPolicy`, VPC Flow Logs, and Service Mesh mTLS.
- **Common Trap:** Relying solely on a perimeter WAF and leaving all internal VPC ports wide open (`10.0.0.0/8`).
</details>

<details>
<summary>2. [Basic] Compare AWS Security Groups and Network ACLs (NACLs).</summary>

- **Concise Answer (2–5 sentences):** **Security Groups** operate at the instance/ENI level, are **stateful** (return traffic for an allowed request is automatically permitted), and support **Allow rules only**. **NACLs** operate at the subnet boundary, are **stateless** (you must explicitly allow both inbound requests and outbound ephemeral return ports `1024–65535`), and support both **Allow and Deny** rules evaluated in rule-number order.
- **Go Deeper:** Because Security Groups can reference other Security Group IDs rather than static IPs, they are ideal for auto-scaling microservices, whereas NACLs are used as coarse subnet guardrails or emergency IP blocks.
- **Likely Follow-Up:** If you add a NACL rule allowing inbound TCP `443` and forget the outbound ephemeral port rule, what happens? The client's SYN reaches the server, but the server's SYN-ACK response is dropped at the subnet boundary, causing a timeout.
- **Common Trap:** Forgetting that NACLs are stateless when troubleshooting intermittent connection timeouts.
</details>

<details>
<summary>3. [Basic] Why should databases always live in Isolated Subnets rather than Public Subnets?</summary>

- **Concise Answer (2–5 sentences):** Isolated subnets have no route to an Internet Gateway and no public IP addresses assigned, making the database completely unreachable from the public internet at the routing layer—even if someone accidentally misconfigures a Security Group to `0.0.0.0/0`. Only application servers in the private subnet can route to it.
- **Go Deeper:** Pair isolated subnets with `PubliclyAccessible = false`, TLS-in-transit enforcement, and IAM/secret-managed credentials for defence in depth.
- **Likely Follow-Up:** How do developers run emergency DB migrations if the DB has no public IP? Via a CI/CD runner inside the VPC, or an authenticated bastion/SSM Session Manager tunnel.
- **Common Trap:** Putting RDS in a public subnet and thinking "a strong password + `my-home-IP` allowlist is enough."
</details>

<details>
<summary>4. [Intermediate] What happens in a default Kubernetes cluster if you deploy pods without any `NetworkPolicy`, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** By default, Kubernetes allows **all pods to communicate with all other pods** across all namespaces without restriction. To fix this, apply a **default-deny ingress and egress `NetworkPolicy`** (`podSelector: {}`) in every namespace using a policy-enforcing CNI (like Calico or Cilium), and then add explicit allowlist policies for required service-to-service paths and DNS (`port 53`).
- **Go Deeper:** Always verify that your CNI actually enforces `NetworkPolicy`—clusters using basic CNIs without policy controllers silently accept the YAML without blocking any traffic.
- **Likely Follow-Up:** Why do teams often break their cluster when first applying a default-deny egress `NetworkPolicy`? Because they forget to allow egress to `kube-dns` / CoreDNS (`UDP/TCP 53`), causing all service discovery to fail.
- **Common Trap:** Assuming Kubernetes namespaces provide network isolation by default (they provide logical/RBAC grouping, not network isolation).
</details>

<details>
<summary>5. [Intermediate] Why is Egress Filtering important for preventing post-exploitation and data exfiltration?</summary>

- **Concise Answer (2–5 sentences):** Many compromises rely on outbound connections—downloading malware stages, opening a reverse shell to a C2 server, or exfiltrating database dumps to an external bucket. Egress filtering restricts outbound traffic from private workloads to only approved external domains/IPs (via an egress proxy or firewall) and cloud PrivateLink endpoints, breaking C2 channels and unauthorised data transfers.
- **Go Deeper:** In CI/CD build runners, strict egress filtering also mitigates supply-chain attacks (`A03:2025`) where a malicious `postinstall` script tries to phone home with build secrets.
- **Likely Follow-Up:** How do you filter outbound HTTPS traffic by domain name instead of brittle IP addresses? Route outbound traffic through an egress proxy or cloud network firewall that inspects TLS SNI / DNS allowlists.
- **Common Trap:** Blocking `0.0.0.0/0` inbound while leaving `0.0.0.0/0` outbound completely open everywhere.
</details>

<details>
<summary>6. [Intermediate] How does network segmentation relate to Zero Trust Architecture?</summary>

- **Concise Answer (2–5 sentences):** Traditional network segmentation relied on trusting everything *inside* a perimeter zone. Zero Trust ("never trust, always verify") shrinks the zone down to individual workloads (**micro-segmentation**) and pairs network-level allowlists with **cryptographic workload identity (mTLS)** and per-request authorisation—so even if an attacker is on the same subnet, they cannot talk to another service without a valid, authorised identity.
- **Go Deeper:** Network segmentation limits *reachability* (L3/L4), while Zero Trust service meshes add *identity and intent* (L7); using both provides true defence in depth.
- **Likely Follow-Up:** If you have mTLS everywhere, do you still need Security Groups or `NetworkPolicy`? Yes—network policies block port scans, unauthenticated TCP floods, and kernel-level exploits before traffic even reaches the application's TLS stack.
- **Common Trap:** Treating Zero Trust as "we don't need firewalls or subnets anymore."
</details>

<details>
<summary>7. [Advanced] You have 30 microservices in Kubernetes that need to access an external payment API (`api.stripe.com`) and internal S3 buckets. Design the egress segmentation.</summary>

- **Concise Answer (2–5 sentences):** First, enforce default-deny egress `NetworkPolicy` across all namespaces. For **internal S3**, configure a **VPC Gateway/Interface Endpoint (PrivateLink)** so traffic never leaves the cloud backbone, and restrict access via IAM/bucket policies. For **`api.stripe.com`**, allow egress *only* for the specific `payments-service` pod label through a dedicated **egress proxy / Cloud Network Firewall** allowlisting `api.stripe.com:443`—blocking the other 29 services from any external internet egress.
- **Go Deeper:** Log all allowed and denied egress flows from the firewall/proxy to your SIEM so any anomalous DNS or connection attempt from non-payment pods triggers an alert.
- **Likely Follow-Up:** What about `kube-dns`? Allow egress to `kube-dns` (`53/UDP,TCP`) for all pods, and monitor DNS query logs for DNS-tunnelling exfiltration attempts.
- **Common Trap:** Giving the entire cluster NAT Gateway internet access just because one payment service needs Stripe.
</details>

<details>
<summary>8. [Advanced] How does an eBPF-based CNI (like Cilium) improve micro-segmentation over traditional `iptables`-based Kubernetes networking?</summary>

- **Concise Answer (2–5 sentences):** Traditional `kube-proxy` and `iptables` evaluate linear lists of rules per packet, which degrades performance at thousands of services and operates only at L3/L4 (IPs and ports). An **eBPF-based CNI (like Cilium)** enforces policies directly in the Linux kernel using `O(1)` hash maps keyed by **pod security identity** rather than shifting IP addresses, and can enforce L7 policies (like *"allow `GET /items` but deny `DELETE /items`"*) without sidecar overhead.
- **Go Deeper:** eBPF also provides rich observability (Hubble) showing exact L3/L4/L7 dropped and allowed flows in real time for debugging and threat hunting.
- **Likely Follow-Up:** What is the operational risk of rolling out strict L7 policies? Overly specific HTTP path rules can break legitimate API updates if app teams and platform teams don't version policies alongside OpenAPI specs.
- **Common Trap:** Assuming `NetworkPolicy` natively supports HTTP method/path filtering without an L7-capable CNI or service mesh.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A web app in Subnet A (`10.0.1.0/24`) needs to query a PostgreSQL DB in Subnet B (`10.0.2.0/24`) on port `5432`. You use a **stateless NACL** on Subnet B. Write the two required NACL rules (inbound and outbound).
- **Solution:**
  1. **Inbound Rule:** Allow TCP, Port `5432`, Source `10.0.1.0/24`.
  2. **Outbound Rule:** Allow TCP, Ephemeral Ports `1024–65535`, Destination `10.0.1.0/24` (required because the NACL is stateless and must permit the DB's return packets).

**Problem 2:** Why is referencing `Source: sg-app-tier` in `sg-db-tier` superior to referencing `Source: 10.0.1.0/24`?
- **Solution:** `sg-app-tier` binds permission to the exact application workload identity (ENI) regardless of auto-scaling IP changes, and prevents other unrelated hosts that might share Subnet `10.0.1.0/24` from reaching the database.

## 14. Further Reading
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- [Kubernetes Network Policies Documentation](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [AWS VPC Security Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-best-practices.html)
- [Cilium — eBPF-Based Networking, Observability, and Security](https://cilium.io/use-cases/network-policy/)

---
**Navigation:** [Previous: Container Security](./02-container-security.md) | [Module Index](./README.md) | [Next: Logging and Monitoring](./04-logging-and-monitoring.md)
