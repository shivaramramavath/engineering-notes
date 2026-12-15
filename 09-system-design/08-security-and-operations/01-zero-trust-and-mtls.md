# Zero Trust & mTLS

> Eliminating implicit network trust ("castle-and-moat") by authenticating and encrypting **every** service-to-service connection with **mutual TLS (mTLS)** and cryptographic workload identities.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Advanced |
| **Prerequisites** | [`00-authentication-and-authorization-at-scale.md`](./00-authentication-and-authorization-at-scale.md), [`../01-networking-and-edge/README.md`](../01-networking-and-edge/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Zero Trust Architecture:** A security model (*"never trust, always verify"*) where network location (being inside a VPC or subnet) grants **zero** implicit privilege. Every request is authenticated, authorized, and encrypted regardless of origin.
- **mTLS (Mutual TLS):** Standard TLS authenticates only the server to the client. **mTLS** requires **both** client and server to present X.509 certificates, proving cryptographic workload identity (e.g., `spiffe://prod.internal/ns/payments/sa/ledger`).
- **Why it exists:** In a compromised container or lateral-movement attack, IP-based firewalls fail because IPs are ephemeral in Kubernetes and shared across tenants. Cryptographic identity prevents lateral movement.

---

## 2. Intuition & Mental Model
- **Castle-and-Moat (Legacy):** Anyone who crosses the drawbridge (VPN / VPC perimeter) can walk into any room inside the castle. If one guard is bribed, the whole castle falls.
- **Zero Trust Airport Security:** Every door between terminals requires scanning your **short-lived cryptographic badge** (SPIFFE SVID), even if you are already inside the building.
- **Core Invariant:** Identity is bound to a **short-lived workload certificate** (hours, not years), never to a mutable IP address.

---

## 3. How It Works Inside
1. **Workload Attestation (SPIFFE / SPIRE):** When a pod boots, a node-local agent verifies its Kubernetes ServiceAccount/metadata and issues an **SVID** (SPIFFE Verifiable Identity Document — an X.509 cert with URI SAN `spiffe://...`) via SDS (Secret Discovery Service) over a Unix domain socket.
2. **Data Plane Proxy (Sidecar or Ambient/eBPF):** Envoy sidecars (or node-level ztunnel/Cilium eBPF) intercept outbound/inbound TCP traffic, perform the **TLS 1.3 mTLS handshake**, and enforce L7 authorization policies (`payments` may call `ledger`, `analytics` may not).
3. **Short-Lived Certs & Rotation:** Certificates expire in 1–24 hours and auto-rotate in memory without restarting connections or pods.

```mermaid
flowchart LR
    CA[Root / Intermediate CA] -->|Signs SVID| AG[Node Agent / SPIRE]
    AG -.->|SDS Unix Socket| P1[Service A Proxy]
    AG -.->|SDS Unix Socket| P2[Service B Proxy]
    A[Service A App] -->|Localhost HTTP| P1
    P1 <-->|TLS 1.3 mTLS + SPIFFE ID| P2
    P2 -->|Localhost HTTP| B[Service B App]
```
*Legend: Solid lines = encrypted mTLS data plane; dashed lines = local out-of-band certificate rotation.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_addendum.py`:

### Mesh Reconnect & Handshake CPU Storm
Suppose a rolling deploy or AZ failover forces **1,000 pods** to simultaneously re-establish **50 upstream mTLS connections** each (**50,000 concurrent TLS 1.3 handshakes**):
- **Full TLS 1.3 ECDSA P-256 handshake:** ~**0.5 ms** CPU per side (~2,000 handshakes/sec/core).
  $$50{,}000 \times 0.5\text{ ms} = \mathbf{25.0\text{ CPU-seconds}}\text{ (per side)}$$
- **TLS 1.3 PSK Session Resumption:** ~**0.05 ms** CPU per side (~20,000 handshakes/sec/core).
  $$50{,}000 \times 0.05\text{ ms} = \mathbf{2.5\text{ CPU-seconds}}\text{ (10x cheaper)}$$
- **Takeaway:** Always keep **long-lived HTTP/2 or gRPC connection pools** + **TLS session resumption (PSK)** enabled. Without connection pooling, 500k RPS of per-request TCP+mTLS handshakes would burn **250 CPU cores** just on crypto!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Mesh Scale | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 100 pods, 50k RPS | Minimal; sidecars add ~1–2 ms p99 latency. | Standard Istio/Linkerd sidecar mTLS with 24h cert TTL. |
| **10x (Spike)** | 1,000 pods, 500k RPS | Control plane (`istiod` / SPIRE) xDS/SDS config push saturates when 1,000 pods autoscale at once; sidecar memory overhead (~50–100 MB × 1,000 = 50–100 GB). | Delta/incremental xDS updates; **HTTP/2 connection pooling**; jittered cert rotation. |
| **100x (Extreme)** | 10,000 pods, 5M RPS | Sidecar proxy CPU/memory tax (10–20% of fleet) and extra kernel-to-userspace socket hops. | **Sidecarless / Ambient Mesh** (per-node L4 ztunnel) or **eBPF/WireGuard/kTLS** kernel offload; regional Intermediate CAs so control-plane failures never halt local cert issuance. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **CA / Control-Plane Outage** | New autoscaled pods fail to boot or connect; existing pods fail after cert expiry. | Single-region CA or SPIRE server unreachable during a 10x scale-out. | Run **regional HA Intermediate CAs**; use 12–24h cert TTLs (rotates at 50% TTL) so existing pods survive hours of CA downtime. |
| **Synchronized Cert Expiry** | Sudden global 503/TLS handshake errors across the entire cluster at the same minute. | All pods booted together (e.g., cluster upgrade) and certs expired simultaneously. | Add **random jitter (±15%)** to cert TTLs and renewal timers. |
| **mTLS Handshake Storm** | Proxy CPU hits 100% during a traffic spike or node drain. | Short-lived connections (HTTP/1.0, no keep-alive) forcing full asymmetric handshakes per request. | Enforce **HTTP/2 / gRPC keep-alive pooling** and **TLS 1.3 PSK session resumption**. |
| **Strict mTLS Cutover Breakage** | Health checks (`kubelet` HTTP probes) or legacy clients fail immediately. | Enabling `STRICT` mTLS before migrating non-mesh callers or using TCP/gRPC probes. | Roll out in **`PERMISSIVE` mode** first, monitor plaintext metrics, then flip to `STRICT`. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Sidecar Service Mesh (Envoy)** | Rich L7 policy, retries, telemetry, and mTLS with zero app code changes. | Per-pod memory/CPU overhead; extra network hop (~1–2 ms). | Microservices needing L7 Zero Trust + observability. |
| **Ambient / Node-Level + eBPF (Cilium/ztunnel)** | Amortizes proxy cost per node; near-native latency; kernel-level enforcement. | Newer ecosystem; L7 policies still require waypoint proxies. | High-density or 100x-scale clusters sensitive to sidecar RAM/CPU. |
| **App-Level mTLS** | Zero proxy hop; exact control over certs in code. | Must re-implement rotation, cipher suites, and policies in every language. | Small number of homogeneous services (e.g., all Go/gRPC). |

---

## 8. When to Use (and When NOT to Use)
- **Use mTLS + Zero Trust** for multi-tenant clusters, regulated workloads (PCI/HIPAA), and any microservice architecture where lateral movement is a threat.
- **Do NOT enable `STRICT` mTLS overnight** without `PERMISSIVE` shadow testing—kubelet probes and cron jobs will break.
- **Do NOT use 5-minute cert TTLs without HA local CAs**—a brief CA hiccup will blackhole your entire fleet.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does mTLS differ from standard TLS?</summary>

- **Concise Answer:** Standard TLS only verifies the server's certificate; mTLS requires **both** client and server to present and verify X.509 certificates during the handshake.
- **Go Deeper:** In a service mesh, the SAN (Subject Alternative Name) carries a SPIFFE URI (`spiffe://domain/ns/foo/sa/bar`) rather than a DNS hostname.
- **Common Trap:** Confusing mTLS (transport/workload identity) with end-user AuthN (JWTs)—you still need JWTs to know *which human user* triggered the request.
</details>

<details>
<summary>2. [Intermediate] Why is a Zero Trust model necessary if our services are already inside a private VPC?</summary>

- **Concise Answer:** A single SSRF vulnerability, compromised dependency, or leaked SSH key gives an attacker access inside the VPC; Zero Trust limits the blast radius to only the explicitly authorized service-to-service paths.
- **Go Deeper:** Google's BeyondCorp demonstrated that perimeter VPNs don't scale to modern cloud/remote architectures and create brittle all-or-nothing trust boundaries.
- **Common Trap:** Assuming VPC security groups alone are enough—IPs are reused rapidly in Kubernetes, and security groups don't authenticate L7 identity.
</details>

<details>
<summary>3. [Intermediate] How do you rotate mTLS certificates without dropping active connections?</summary>

- **Concise Answer:** Sidecars receive new certs via SDS in memory and use them for **new** TLS handshakes; existing TCP/HTTP2 connections remain valid until recycled.
- **Go Deeper:** Renew at ~50% of TTL with random jitter so a transient CA outage doesn't cause synchronized expiry.
- **Common Trap:** Restarting pods or proxies on cert rotation, which triggers a massive connection and handshake storm.
</details>

<details>
<summary>4. [Advanced] What happens to mTLS latency and CPU during a 100x traffic spike, and how do you optimize it?</summary>

- **Concise Answer:** Symmetric encryption (AES-GCM / ChaCha20) is hardware-accelerated (AES-NI) and cheap, whereas asymmetric handshakes are expensive; keeping persistent HTTP/2 pools + TLS 1.3 PSK resumption keeps CPU overhead low.
- **Go Deeper:** At extreme scale, moving from per-pod sidecars to node-level eBPF/kTLS or Ambient Mesh eliminates redundant userspace socket copies.
- **Common Trap:** Blaming AES encryption for high CPU when the real culprit is disabled HTTP keep-alive causing full TLS handshakes per request.
</details>

<details>
<summary>5. [Advanced] How does Kubernetes `kubelet` health-check a pod if `STRICT` mTLS is enabled?</summary>

- **Concise Answer:** `kubelet` does not have a mesh sidecar/SVID, so the mesh either rewrites HTTP probes to route through the sidecar on localhost or exempts the probe port.
- **Go Deeper:** Alternatively, gRPC/exec probes or dedicated non-mTLS probe listeners bound only to `127.0.0.1` avoid exposing unauthenticated ports externally.
- **Common Trap:** Turning on `STRICT` mTLS and wondering why Kubernetes immediately starts `CrashLoopBackOff`-ing healthy pods.
</details>

---

## 10. Further Reading
- [Google BeyondCorp Research Papers](https://cloud.google.com/beyondcorp)
- [SPIFFE / SPIRE Specification](https://spiffe.io/docs/latest/spiffe-about/overview/)
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)

---

**Navigation:** [Prev: 00 Authentication & Authorization at Scale](./00-authentication-and-authorization-at-scale.md) | [Module Index](./README.md) | [Next: 02 Secrets Management & Key Rotation](./02-secrets-management-and-key-rotation.md)
