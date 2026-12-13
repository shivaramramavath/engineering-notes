# Zero Trust

> **Summary:** Zero Trust Architecture (NIST SP 800-207) eliminates implicit network trust ("inside the VPN = trusted") and instead requires continuous, explicit verification of identity, device posture, and least-privilege context for every request.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Security Principles](../00-foundations/03-security-principles.md), [Authorisation Models](./03-authorisation-models.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20 min |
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
**Zero Trust (ZT)** is a security architecture paradigm—formalised in **NIST SP 800-207**—built on the core maxim: **"Never trust, always verify."** Network location (being in the corporate office or on the VPN) grants **zero implicit trust**.

Zero Trust rests on three operational pillars:
1. **Verify Explicitly:** Authenticate and authorise every request using all available signals—user identity (phishing-resistant MFA), device health/posture, workload identity (mTLS/SPIFFE), location, and behavioural risk.
2. **Use Least-Privilege Access:** Grant narrow, Just-In-Time (JIT) and Just-Enough-Access (JEA) permissions per session/resource rather than broad network-wide access.
3. **Assume Breach:** Design assuming an attacker is already inside the network—enforce **micro-segmentation**, end-to-end encryption (mTLS), and continuous telemetry/logging to shrink blast radius.

## 2. Why It Exists
The traditional **"castle-and-moat"** model ("hard perimeter firewall, soft internal network") broke down for three reasons:
1. **Cloud & Remote Work:** Users, SaaS apps, and APIs live outside any single corporate office perimeter.
2. **Lateral Movement:** Once an attacker phishes one employee or compromises one VPN endpoint in a flat network, they can scan and move laterally across internal databases unchallenged.
3. **East-West Traffic Blindness:** Traditional perimeter firewalls only inspect North-South traffic, leaving service-to-service (East-West) traffic unauthenticated and unencrypted.

## 3. Intuition & Analogy
- **Castle-and-Moat:** A medieval castle with a huge drawbridge. Once you cross the drawbridge (VPN), you can wander freely into the armoury, kitchen, and treasury without anyone checking your badge again.
- **Zero Trust:** A modern high-security airport or research facility. Clearing the front door doesn't let you onto the tarmac or into the control tower—every door requires a badge + clearance check, cameras monitor corridors, and even staff badges only open their specific assigned rooms during their shift.

## 4. How It Works
**NIST SP 800-207 Logical Components:**

```mermaid
flowchart LR
    S["Subject + Device"] -->|"Request"| PEP["PEP: Policy Enforcement Point (Proxy / Gateway / Mesh)"]
    PEP <-->|"Evaluate Signals"| PDP["Control Plane: Policy Engine (PE) & Policy Admin (PA)"]
    TI["Signals: IdP (MFA), EDR/MDM (Device Posture), Threat Intel, Logs"] --> PDP
    PEP -->|"Encrypted mTLS (If Permitted)"| R["Enterprise Resource / Microservice"]
```

- **Control Plane (PE + PA):** Continuously evaluates identity, device compliance (disk encrypted? EDR healthy? OS patched?), and risk signals to issue dynamic allow/deny decisions.
- **Data Plane (PEP):** Enforces the decision right in front of the resource (e.g., Identity-Aware Proxy for humans, Envoy/Istio mTLS service mesh for microservices) and drops unauthorised East-West traffic.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Zero Trust Architecture (ZTA)** | Security design eliminating implicit trust based on network location (NIST SP 800-207). |
| **Castle-and-Moat** | Legacy perimeter model trusting all traffic once inside the corporate LAN or VPN. |
| **Micro-Segmentation** | Isolating workloads into granular security zones (e.g., per-service/per-tier) so East-West traffic is explicitly allowlisted. |
| **Device Posture** | Real-time health check of a client device (OS patch level, EDR running, disk encryption, corporate MDM certificate). |
| **mTLS (Mutual TLS)** | TLS where *both* client and server present cryptographic certificates to authenticate workloads. |
| **ZTNA (Zero Trust Network Access)** | Identity- and posture-aware application access replacing broad network-level VPNs. |
| **JIT / JEA** | Just-In-Time (time-bound) and Just-Enough-Access (minimum scope) privilege elevation. |

## 6. Worked Example / Numerical
**Blast-Radius Comparison (Flat VPN vs. Zero Trust Micro-Segmentation):**
Suppose a company runs **40 internal microservices** on a flat internal VPC (`10.0.0.0/16`):
- **Flat Castle-and-Moat:** Every compromised host or VPN client can reach all $40 \times 39 = \mathbf{1,560}$ directed service-to-service paths.
- **Zero Trust Micro-Segmentation:** Each service only talks to its exact upstream/downstream dependencies (say, average **2** allowed peers per service) over **mTLS** with SPIFFE workload identities:
  $$\text{Allowed East-West paths} = 40 \times 2 = \mathbf{80\text{ paths}}$$
  - **Attack-surface reduction:** $\frac{1,560 - 80}{1,560} \approx \mathbf{94.9\%}$ of lateral-movement paths are blocked by default, and any attempt to probe the other 1,480 paths immediately triggers a high-confidence SOC alert.

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:** Stops lateral movement, secures hybrid/remote/cloud workloads seamlessly, unifies identity + device + network policy.
- **Cons:**
  - **Cannot be bought as one box:** Zero Trust is an *architecture*, not a single vendor product—requires mature IdP, MDM/EDR, and service-discovery inventory.
  - **Legacy App Friction:** Older on-prem protocols that don't support modern auth/mTLS require wrapping behind an Identity-Aware Proxy (IAP).
  - **Control-Plane Dependency:** If the Policy Engine / IdP goes down without resilient local caching or HA, legitimate access can stall.

## 8. Comparison Table
| Dimension | Castle-and-Moat (Perimeter / VPN) | Zero Trust Architecture (ZTA) |
| :--- | :--- | :--- |
| **Trust Assumption** | Inside network/VPN = trusted | **No implicit trust**; verify every request |
| **Access Scope** | Broad L3/L4 subnet access | Per-application / per-API least privilege (L7) |
| **Auth Signals** | Username/password (+ maybe login MFA) | Continuous Identity + MFA + Device Posture + Risk |
| **East-West Traffic** | Often unencrypted, unrestricted | **mTLS encrypted**, micro-segmented, allowlisted |
| **Breach Blast Radius** | High (easy lateral movement) | **Low** (contained per workload/session) |

## 9. Real-World Usage
- **BeyondCorp (Google):** Famous real-world ZTA replacing corporate VPNs with an Identity-Aware Proxy + device inventory + hardware MFA so employees work safely from any coffee shop or office.
- **Service Meshes (Istio / Linkerd / Cilium):** Enforce automated mTLS workload identity (SPIFFE/SPIRE) and L7 `AuthorizationPolicy` across Kubernetes pods.
- **Cloud ZTNA:** Replacing broad split/full-tunnel VPNs with per-app ZTNA brokers (Cloudflare Access, Tailscale ACLs, AWS Verified Access).

## 10. Common Misconceptions
- **"Zero Trust is a product you buy."** False. No single firewall or SaaS tool "gives you Zero Trust"; it is an architectural journey combining IdP/MFA, device posture, micro-segmentation, and continuous monitoring.
- **"Zero Trust means zero trust in anything—even your IdP."** False. You still have explicit roots of trust (your IdP, hardware TPM/Secure Enclave, PKI); "zero" refers to *zero implicit trust from network location*.
- **"Zero Trust slows down users with constant password prompts."** False. Well-designed ZTA uses SSO, passkeys, and silent device-posture/mTLS signals so legitimate users actually experience *fewer* prompts than juggling VPNs and legacy logins.

## 11. Quick Revision
- **Core Maxim:** *"Never trust, always verify"*—network location grants zero implicit trust.
- **Three Pillars:** Verify Explicitly (identity + device + context), Least Privilege (JIT/JEA), Assume Breach (micro-segmentation + mTLS + telemetry).
- **NIST SP 800-207 Components:** Policy Engine + Policy Administrator (Control Plane) and Policy Enforcement Point (Data Plane).
- **East-West vs. North-South:** Zero Trust secures *both* using mTLS and L7 micro-segmentation.
- **BeyondCorp / ZTNA:** Replaces broad L3 VPNs with per-application, posture-aware access.
- **1-Minute Spoken Interview Answer:** "Zero Trust, defined in NIST SP 800-207, eliminates implicit trust based on network location—being on the corporate Wi-Fi or VPN no longer makes a request trusted. It stands on three pillars: verify explicitly using identity, phishing-resistant MFA, and real-time device posture; enforce least-privilege, just-in-time access per application rather than broad subnet access; and assume breach by encrypting East-West traffic with mTLS and micro-segmenting workloads. Architecturally, a control plane evaluates identity and risk signals and instructs Policy Enforcement Points—like an Identity-Aware Proxy or service mesh—to allow or deny every request."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does "Never trust, always verify" mean in Zero Trust Architecture?</summary>

- **Concise Answer (2–5 sentences):** It means no user, device, or service is trusted automatically just because it sits inside a corporate office network, VPC, or VPN. Every access request must be explicitly authenticated, authorised under least privilege, and checked against current context (device health, location, risk) before reaching a resource.
- **Go Deeper:** Even internal microservice-to-microservice calls must authenticate via mTLS or signed workload tokens rather than trusting `10.0.x.x` IP addresses.
- **Likely Follow-Up:** Does Zero Trust eliminate firewalls? *Answer:* No—perimeter controls still reduce noisy internet scanning, but they are no longer relied upon as the sole trust boundary.
- **Common Trap:** Thinking "Never trust" means users must type their password and MFA on every single HTTP click.
</details>

<details>
<summary>2. [Basic] Why did the traditional "Castle-and-Moat" VPN model fail?</summary>

- **Concise Answer (2–5 sentences):** Castle-and-Moat grants broad network-level access once a user connects to the VPN, assuming everything inside is safe. With cloud SaaS, remote work, and sophisticated phishing, attackers who compromise one laptop or VPN credential can move laterally across flat internal subnets with little resistance.
- **Go Deeper:** VPNs also create hair-pinning bottlenecks when remote employees route cloud SaaS traffic back through a corporate data centre just to go back out to the internet.
- **Likely Follow-Up:** How does ZTNA differ from a traditional VPN? *Answer:* ZTNA grants per-application L7 access only after verifying identity and device posture, hiding internal subnets completely.
- **Common Trap:** Believing a VPN encrypts you from *all* threats (a VPN only encrypts the tunnel to the gateway; it doesn't stop malware or lateral movement).
</details>

<details>
<summary>3. [Basic] Explain the "Assume Breach" pillar and name two controls it drives.</summary>

- **Concise Answer (2–5 sentences):** "Assume Breach" means designing systems as if an adversary has already bypassed the perimeter and sits on an endpoint or container inside your network. It drives **micro-segmentation** (blocking unneeded East-West connections), **mTLS** between internal services, **least-privilege JIT access**, and continuous **EDR/SIEM telemetry** to detect and contain lateral movement early.
- **Go Deeper:** Instead of a single catastrophic breach, Assume Breach turns an intrusion into a small, noisy, contained event.
- **Likely Follow-Up:** How does Assume Breach map to MITRE ATT&CK? *Answer:* It directly targets post-compromise tactics like Discovery, Credential Access, Lateral Movement, and Exfiltration.
- **Common Trap:** Treating "Assume Breach" as defeatism rather than an engineering mindset for blast-radius containment.
</details>

<details>
<summary>4. [Intermediate] What is Device Posture, and why is it critical to Zero Trust?</summary>

- **Concise Answer (2–5 sentences):** Device Posture is the real-time security state of the client device—such as whether disk encryption is enabled, OS patches are current, EDR is active, and a corporate MDM certificate is present. Even with valid user credentials and MFA, a compromised or unmanaged personal device poses a high risk and can be blocked or restricted to read-only web access.
- **Go Deeper:** Combining *User Identity* + *Device Identity/Posture* stops an attacker who steals a session cookie or password from replaying it on their own unmanaged laptop.
- **Likely Follow-Up:** How does mTLS or token binding help enforce device trust? *Answer:* Binding the session/access to a hardware-backed device certificate stored in the device's TPM/Secure Enclave prevents credential export.
- **Common Trap:** Relying only on User-Agent strings (which are trivially spoofed) instead of cryptographic device certificates and MDM/EDR attestation.
</details>

<details>
<summary>5. [Intermediate] Describe the Control Plane vs. Data Plane in NIST SP 800-207.</summary>

- **Concise Answer (2–5 sentences):** In NIST SP 800-207, the **Control Plane** consists of the Policy Engine (PE) and Policy Administrator (PA), which ingest identity, device posture, and threat signals to decide whether a session is allowed. The **Data Plane** is the Policy Enforcement Point (PEP)—such as an Identity-Aware Proxy or service mesh sidecar—that sits in the traffic path and enforces the Control Plane's decision.
- **Go Deeper:** Separating Control Plane from Data Plane ensures application servers never hold broad trust logic and can focus purely on business logic.
- **Likely Follow-Up:** What happens if the Policy Engine experiences high latency? *Answer:* PEPs typically cache short-lived policy decisions/tokens locally while failing closed on unknown/high-risk changes.
- **Common Trap:** Confusing the PEP (enforces traffic) with the PE/PDP (computes the policy decision).
</details>

<details>
<summary>6. [Intermediate] How do you implement Zero Trust for machine-to-machine (East-West) microservice traffic?</summary>

- **Concise Answer (2–5 sentences):** Assign every workload a cryptographic identity (e.g., **SPIFFE/SPIRE** X.509 certificates or cloud IAM workload identity) instead of static API keys or IP allowlists. Enforce **mTLS** between services (e.g., via Istio/Envoy or Cilium) and apply L7 `AuthorizationPolicy` rules specifying exactly which service may call which HTTP path/gRPC method.
- **Go Deeper:** Short-lived automatically rotated mTLS certificates (e.g., 1-hour TTL) eliminate manual secret rotation and stop IP-spoofing lateral movement inside Kubernetes clusters.
- **Likely Follow-Up:** Why aren't Kubernetes Pod IPs sufficient for East-West trust? *Answer:* Pod IPs are ephemeral and recycled across different workloads; cryptographic workload identity travels with the verified container/service account.
- **Common Trap:** Leaving internal Kubernetes/VPC service-to-service traffic in plaintext HTTP with "we're inside the VPC."
</details>

<details>
<summary>7. [Advanced] How would you migrate a legacy enterprise with an on-prem monolith and a flat VPN toward Zero Trust in phases?</summary>

- **Concise Answer (2–5 sentences):** Avoid a "big bang" rewrite: (1) Centralise identities on a modern IdP with phishing-resistant MFA; (2) Enrol devices in MDM/EDR for posture visibility; (3) Place legacy internal web apps behind an **Identity-Aware Proxy (IAP)** so users access them via HTTPS + ZTNA instead of broad VPN; and (4) Gradually micro-segment critical databases and Tier-0 infrastructure.
- **Go Deeper:** Starting with identity + IAP delivers immediate blast-radius reduction without modifying legacy application code.
- **Likely Follow-Up:** What is the biggest cultural/operational hurdle in a Zero Trust migration? *Answer:* Mapping undocumented internal service dependencies before tightening micro-segmentation (teams run policies in "audit/log-only" mode first to avoid breaking production).
- **Common Trap:** Trying to turn on strict `default-deny` East-West firewall rules on day one without observing traffic flows first.
</details>

<details>
<summary>8. [Advanced] What is "Continuous Evaluation" (CAEP / Shared Signals), and how does it improve upon static session lifetimes?</summary>

- **Concise Answer (2–5 sentences):** Static sessions trust a user for hours until a token expires, even if their device becomes infected or their account is disabled mid-session. **Continuous Evaluation** (using standards like OpenID Shared Signals / CAEP) lets the EDR, MDM, or IdP push real-time risk events to applications/PEPs so compromised sessions are revoked or stepped up within seconds.
- **Go Deeper:** For example, if EDR detects malware on Alice's laptop at 14:03, CAEP notifies the cloud proxy to immediately kill Alice's active SaaS sessions without waiting for an 8-hour token expiry.
- **Likely Follow-Up:** Which security principle does Continuous Evaluation strengthen? *Answer:* **Complete Mediation** (re-evaluating trust continuously rather than only at login).
- **Common Trap:** Assuming a 1-hour MFA check at 9:00 AM guarantees the session is still safe at 9:45 AM.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** An employee logs into the corporate VPN at 9:00 AM with username + password, then accesses an internal database directly over port `5432` from their unmanaged personal laptop. Identify three Zero Trust violations.

<details>
<summary>Solution</summary>

1. **Weak Auth / No Phishing-Resistant MFA:** Password-only VPN login violates Verify Explicitly.
2. **No Device Posture Check:** Unmanaged personal laptop was allowed to connect.
3. **Broad Network Access (No Micro-Segmentation / Least Privilege):** VPN granted direct L3/L4 access to the production database port instead of per-app ZTNA + JIT elevated access.
</details>

**Problem 2:** A Kubernetes cluster has 20 microservices talking over plaintext HTTP inside the same namespace, relying on a perimeter ingress firewall. What two concrete changes move East-West traffic toward Zero Trust?

<details>
<summary>Solution</summary>

1. Enable **mTLS** with automatic short-lived workload identities (e.g., Istio/Linkerd/Cilium with SPIFFE) so every service authenticates and encrypts East-West calls.
2. Enforce **L7 `AuthorizationPolicy` / `NetworkPolicy` micro-segmentation** with default-deny, allowlisting only required caller $\rightarrow$ callee service paths.
</details>

## 14. Further Reading
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Google BeyondCorp Research Papers](https://cloud.google.com/beyondcorp)
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)

---
**Navigation:** [Previous: Kerberos Overview](./04-kerberos-overview.md) | [Module Index](./README.md) | Next: —
