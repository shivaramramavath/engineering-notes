# Zero Trust Networking Overview

> **Summary:** Zero Trust is a security architecture built on **"Never Trust, Always Verify"**—eliminating implicit network-location trust in favor of continuous, identity- and device-aware per-request authorization, least privilege, and micro-segmentation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS & IPS](./00-firewalls-ids-ips.md), [VPNs & IPsec](./01-vpn-and-ipsec-overview.md), [PKI & Certificates](./02-pki-and-certificates.md) |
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
**Zero Trust Architecture (ZTA)**, standardized in **NIST SP 800-207**, is a cybersecurity paradigm that shifts defenses from static, network-based perimeters ("trusted internal LAN vs untrusted internet") to **users, devices, workloads, and data**. Its three core tenets are:
1. **Verify Explicitly:** Authenticate and authorize every request using user identity, MFA, device health/posture, and context—regardless of whether the request comes from the office LAN or a coffee shop.
2. **Least-Privilege Access:** Grant narrow, just-in-time (JIT) access to specific applications/APIs, never broad subnet access.
3. **Assume Breach:** Encrypt all internal (east-west) traffic (**mTLS**), enforce **micro-segmentation**, and log every flow to limit blast radius.

---

## 2. Why It Exists
The traditional **"Castle-and-Moat"** perimeter model assumed everything *inside* the corporate firewall or VPN was trustworthy. That model broke down for three reasons:
- **Cloud & SaaS:** Applications and data now live in AWS, GCP, GitHub, and Microsoft 365—outside the office firewall.
- **Remote Work:** Users work from anywhere, making VPN hairpins slow and fragile.
- **Lateral Movement:** Once an attacker phishes *one* employee or compromises *one* server inside a flat castle-and-moat LAN, they can freely scan and pivot to databases and domain controllers.

---

## 3. Intuition & Analogy
- **Castle-and-Moat (Legacy Perimeter):** An airport with **one** security checkpoint at the front entrance. Once you're inside the terminal, you can walk behind any ticket counter, into the cockpit, or into the baggage vault without ever showing ID again.
- **Zero Trust:** A high-security research facility where **every single door** has a badge reader + biometric check. Your badge only opens the specific lab you're assigned to today—and even if you're already inside the building, you still have to authenticate at every door.

---

## 4. How It Works

### NIST SP 800-207 Control Plane & Data Plane
```mermaid
flowchart LR
    Sub["User + Managed Device"] -- "1. Request + Identity + Device Posture" --> PEP["Policy Enforcement Point (PEP / Identity-Aware Proxy)"]
    PEP <-- "2. Evaluate Policy" --> PDP["Policy Decision Point (PDP / Policy Engine)"]
    IdP["Identity Provider (SSO/MFA) + EDR Device Health"] --> PDP
    PEP -- "3. Authorized mTLS Session (App-Level Only)" --> App["Target App / Microservice"]
```

### Key Architectural Pillars
1. **Identity-Aware Proxy (IAP / ZTNA):** Replaces traditional L3 VPNs. Users authenticate via SSO + MFA (e.g., OIDC/SAML) and device posture (disk encryption, OS patched, EDR running) before the PEP proxies them to *one specific app*—never exposing the underlying VPC subnet.
2. **Workload Identity & mTLS (East-West):** Inside Kubernetes/cloud clusters, services don't trust each other based on IP addresses (`10.0.1.5`). Instead, each workload receives a cryptographic identity (**SPIFFE / X.509 cert**) and communicates over **mTLS** with L7 authorization policies (e.g., `OrderService` can `POST /charge` on `PaymentService`, but cannot `GET /users`).
3. **Micro-Segmentation:** Host firewalls, service meshes, or eBPF policies isolate workloads down to individual services/pods so a breach in Service A cannot reach Service B.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **PEP (Policy Enforcement Point)** | Reverse proxy / gateway that intercepts requests, queries the PDP, and allows/blocks traffic. |
| **PDP (Policy Decision Point)** | Policy engine evaluating user identity, MFA, device posture, and risk signals. |
| **ZTNA (Zero Trust Network Access)** | Per-application identity-aware access replacing broad L3 network VPNs. |
| **Micro-Segmentation** | Granular east-west isolation restricting traffic between individual workloads/pods. |
| **Device Posture** | Real-time health check of a client device (OS version, disk encryption, EDR status). |
| **SPIFFE / SPIRE** | Open standard for cryptographic workload identities (X.509 SVIDs) in dynamic cloud environments. |

---

## 6. Worked Example / Numerical

**Scenario (Blast Radius Reduction):** Compare a flat `/16` corporate network (`65,534` hosts) vs a Zero Trust micro-segmented architecture when 1 developer laptop is compromised:
- **Flat Castle-and-Moat / L3 VPN:** The laptop has L3 reachability to all `65,534` internal IPs—blast radius = **100%** of internal services.
- **Zero Trust (ZTNA + Micro-Segmentation):** The developer's identity only authorizes `https://git.internal` and `ssh` to 2 staging servers via an IAP, and those staging servers only allow mTLS to a staging DB—blast radius = **3 services (<0.01%)**, and anomalous queries trigger immediate session revocation.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Advantages:** Eliminates implicit LAN trust, stops lateral movement, improves remote-user latency (no central VPN hairpin), and provides rich per-request audit logs.
- **Disadvantages / Trade-Offs:** Zero Trust is a *journey*, not a single product—it requires mature Identity (SSO/MFA), Device Management (MDM/EDR), and service-mesh/PKI automation; overly strict policies can disrupt developer velocity if exceptions aren't automated.

---

## 8. Comparison Table

| Feature | Castle-and-Moat (Traditional VPN) | Zero Trust Architecture (ZTNA + mTLS) |
| :--- | :--- | :--- |
| **Trust Model** | Implicit trust inside LAN/VPN | **Never trust, always verify** |
| **Access Scope** | **Network-level (L3 subnet)** | **Application/API-level (L7)** |
| **Authentication** | Once at VPN login | **Continuous** (identity + device posture + context) |
| **Internal (East-West) Traffic** | Often plaintext, flat network | **Encrypted (mTLS) & micro-segmented** |
| **Lateral Movement Risk** | High | **Minimal** |

---

## 9. Real-World Usage
- **Google BeyondCorp:** Pioneered Zero Trust by moving all internal engineering tools behind an Identity-Aware Proxy so employees work securely from any coffee shop without a traditional corporate VPN.
- **Cloudflare Access / Tailscale / Zscaler ZPA:** Widely used ZTNA solutions replacing legacy hardware VPN concentrators.
- **Kubernetes Service Meshes (Istio / Linkerd / Cilium):** Enforce east-west mTLS and L7 authorization policies between microservices automatically.

---

## 10. Common Misconceptions
- **"Zero Trust means you can buy a 'Zero Trust box' from a vendor."** False. Zero Trust is an *architectural strategy* spanning Identity, Endpoints, Network, and Workloads—no single appliance delivers it alone.
- **"Zero Trust means zero firewalls or no VPNs."** False. Firewalls, micro-segmentation, and encrypted tunnels (TLS/WireGuard) are still used as *enforcement mechanisms*; what changes is removing *implicit trust* based on IP/network location.
- **"Zero Trust only applies to human employees."** False. Service-to-service (workload) authentication via mTLS and short-lived tokens is equally critical.

---

## 11. Quick Revision
- **Zero Trust (NIST SP 800-207):** "Never Trust, Always Verify"; assumes breach.
- **Three Pillars:** Verify explicitly (identity + MFA + device posture), Least-privilege JIT access, Assume breach (mTLS + micro-segmentation).
- **PEP + PDP:** Policy Enforcement Point (proxy) asks Policy Decision Point (engine) on every session/request.
- **ZTNA** replaces broad L3 VPNs with per-application L7 access.
- **1-Minute Spoken Interview Answer:** "Zero Trust, defined in NIST SP 800-207, replaces the traditional castle-and-moat perimeter model with 'never trust, always verify.' Instead of trusting any device inside an office LAN or connected to an L3 VPN, Zero Trust authenticates and authorizes every request based on user identity, MFA, and real-time device posture through a Policy Enforcement Point and Policy Decision Point. It enforces least-privilege per-application access (ZTNA) rather than broad subnet access, encrypts all internal east-west traffic with mTLS, and uses micro-segmentation so that even if one endpoint or service is breached, lateral movement is blocked."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between Castle-and-Moat security and Zero Trust?</summary>

- **Concise Answer (2–5 sentences):** Castle-and-Moat trusts everything inside the corporate network or VPN once it passes a single perimeter firewall, making lateral movement easy if one device is breached. Zero Trust assumes the network is already hostile and requires continuous, explicit verification of user identity, device health, and least-privilege authorization for every application and service request.
- **Go Deeper:** In Zero Trust, being on the office Wi-Fi grants no extra privilege over being at a coffee shop.
- **Likely Follow-Up:** What are the three core principles of Zero Trust? (Verify explicitly, use least-privilege access, assume breach.)
- **Common Trap:** Thinking Zero Trust means eliminating all firewalls.
</details>

<details>
<summary>2. [Basic] What are the roles of the PEP and PDP in NIST SP 800-207?</summary>

- **Concise Answer (2–5 sentences):** The **Policy Enforcement Point (PEP)** is the gateway or reverse proxy sitting in front of the resource that intercepts traffic, terminates connections, and enforces allow/deny decisions. The **Policy Decision Point (PDP)** is the brain that evaluates identity, MFA, device posture, and risk policies to tell the PEP whether to grant access.
- **Go Deeper:** In Google BeyondCorp, an Identity-Aware Proxy acts as the PEP, consulting an access policy engine (PDP) backed by SSO and endpoint inventory.
- **Likely Follow-Up:** What signals does the PDP evaluate besides username/password? (MFA status, device OS patch level, disk encryption, EDR health, geolocation/impossible travel.)
- **Common Trap:** Confusing the enforcement proxy (PEP) with the policy engine (PDP).
</details>

<details>
<summary>3. [Intermediate] How does Zero Trust stop lateral movement inside a data center or cloud VPC?</summary>

- **Concise Answer (2–5 sentences):** Zero Trust enforces **micro-segmentation** and **mTLS** for east-west (internal) traffic. Instead of letting any server in `10.0.0.0/16` connect to any port, every microservice gets a cryptographic workload identity (e.g., SPIFFE X.509 cert), and L7 policies allow only explicitly authorized service-to-service calls.
- **Go Deeper:** Even if an attacker compromises a public-facing web pod, they cannot scan internal ports or talk to the billing database because the network policy and mTLS identity check reject them.
- **Likely Follow-Up:** Why use cryptographic workload identities instead of IP allowlists in Kubernetes? (Pod IPs are ephemeral and recycled constantly; cryptographic identities stay bound to the service role.)
- **Common Trap:** Encrypting north-south traffic at the load balancer while leaving east-west traffic plaintext on a flat VPC.
</details>

<details>
<summary>4. [Intermediate] Why is "Device Posture" essential in Zero Trust—isn't SSO + MFA enough?</summary>

- **Concise Answer (2–5 sentences):** SSO + MFA proves *who* the user is, but not whether their laptop is secure. If a user logs in with MFA from a compromised, unpatched personal laptop infected with info-stealer malware, the malware can hijack the authenticated session. Checking **device posture** (managed MDM cert, disk encryption, active EDR, patched OS) ensures both user *and* device are trustworthy.
- **Go Deeper:** Continuous evaluation means if EDR detects malware mid-day, the PDP immediately revokes active tokens and blocks further access.
- **Likely Follow-Up:** How do you handle contractors or BYOD devices that aren't company-managed? (Restrict them to browser-only SaaS apps via isolated sessions, blocking downloads and sensitive admin/prod access.)
- **Common Trap:** Treating MFA at 9:00 AM as sufficient for the rest of the day regardless of device health.
</details>

<details>
<summary>5. [Intermediate] Compare ZTNA (Zero Trust Network Access) vs traditional IPsec/SSL VPNs.</summary>

- **Concise Answer (2–5 sentences):** Traditional VPNs place the remote user onto an internal L3 subnet, granting broad network reachability to many servers they don't need. ZTNA proxies users at Layer 7 to *only* the specific internal applications they are authorized to use, without exposing internal IPs or routing tables to the client device.
- **Go Deeper:** ZTNA also scales more cleanly across cloud PoPs and avoids funneling all global remote workers through a single office VPN concentrator.
- **Likely Follow-Up:** Can ZTNA support non-HTTP protocols like SSH or RDP? (Yes—modern ZTNA brokers tunnel SSH, RDP, and TCP databases via identity-aware proxies or WireGuard-backed per-app tunnels.)
- **Common Trap:** Calling a standard IPsec VPN "Zero Trust" just because it requires MFA at login.
</details>

<details>
<summary>6. [Advanced] What is "Assume Breach," and how does it change network and logging design?</summary>

- **Concise Answer (2–5 sentences):** "Assume Breach" means designing every layer as if an attacker is *already* inside your network. It drives mandatory east-west **mTLS**, short-lived credentials/certificates (hours instead of years), strict **egress filtering** (blocking servers from making arbitrary outbound C2 connections), and centralized telemetry/logging so anomalies are detected in minutes.
- **Go Deeper:** Egress filtering is often overlooked—many breaches rely on a compromised server reaching out to an external attacker C2 IP over port 443.
- **Likely Follow-Up:** How does **NIST CSF 2.0** align with this? (NIST CSF 2.0 emphasizes **Govern, Identify, Protect, Detect, Respond, Recover**—balancing prevention with rapid detection and containment.)
- **Common Trap:** Focusing 100% of budget on preventing initial entry while having zero east-west visibility or egress controls.
</details>

<details>
<summary>7. [Advanced] How does SPIFFE / SPIRE solve workload identity in dynamic cloud and Kubernetes environments?</summary>

- **Concise Answer (2–5 sentences):** In Kubernetes, pod IP addresses are ephemeral and recycled constantly, making IP-based firewall rules brittle. **SPIFFE** defines a cryptographic workload identity URI (`spiffe://prod.cluster/ns/payments/sa/checkout`) embedded inside a short-lived X.509 certificate (**SVID**), while **SPIRE** attests the pod/node and automatically rotates those certificates for **mTLS** without manual secrets.
- **Go Deeper:** Because SVIDs typically expire every few hours, even if a pod's private key is exfiltrated, its usefulness is short-lived and bound to that specific workload identity.
- **Likely Follow-Up:** What is the difference between node attestation and workload attestation in SPIRE? (Node attestation verifies the VM/host identity via cloud IAM/TPM; workload attestation verifies the specific container/pod via Kubernetes API/cgroups.)
- **Common Trap:** Relying on static Kubernetes Secrets or long-lived API tokens for service-to-service authentication.
</details>

<details>
<summary>8. [Advanced] What are the biggest operational pitfalls when migrating a legacy enterprise to Zero Trust?</summary>

- **Concise Answer (2–5 sentences):** The biggest pitfalls are enabling strict blocking before mapping legacy service dependencies (causing outages for undocumented batch jobs/protocols), treating Zero Trust as a single vendor purchase rather than an identity+device+network program, and ignoring legacy systems (mainframes, OT/IoT) that cannot run modern agents or mTLS.
- **Go Deeper:** Successful migrations start in **audit/shadow mode** (logging policy violations without dropping traffic), prioritize high-value crown-jewel apps first, and isolate legacy non-compliant devices behind strict micro-segmented enclaves.
- **Likely Follow-Up:** What is "shadow mode" in policy rollouts? (Evaluating PEP/PDP rules and logging `WOULD_DENY` events in production before switching to `ENFORCE`.)
- **Common Trap:** Flipping on strict micro-segmentation across a production network in one weekend without traffic flow discovery.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A startup currently uses a single office VPN (`10.0.0.0/16`) where any employee on the VPN can reach the production PostgreSQL database (`10.0.5.20:5432`), internal Grafana (`10.0.2.10:3000`), and staging APIs. Propose a 3-step Zero Trust migration plan.
   - **Solution:**
     1. **Remove direct DB access:** Block `5432` from employee subnets; require just-in-time (JIT) audited access via an identity-aware bastion/proxy (e.g., Teleport/SSM) with MFA.
     2. **Replace VPN with ZTNA:** Put Grafana and internal tools behind an Identity-Aware Proxy (SSO + MFA + device posture).
     3. **Micro-segment east-west:** Restrict `10.0.5.20:5432` Security Group/NetworkPolicy to accept connections *only* from the production app's workload identity/SG over TLS.

2. **Problem:** Why does Zero Trust favor **short-lived tokens/certificates** (e.g., 1-hour or 24-hour TTL) over long-lived static API keys?
   - **Solution:** If a static API key is leaked, it grants access indefinitely until someone notices and manually revokes it. Short-lived credentials expire automatically, shrinking the window of exposure and forcing continuous re-verification against the PDP.

---

## 14. Further Reading
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- [Google BeyondCorp Whitepapers](https://cloud.google.com/beyondcorp)

---
**Navigation:** [Previous: Wi-Fi Security (WPA2 vs WPA3)](./04-wifi-security.md) | [Module Index](./README.md) | Next: —
