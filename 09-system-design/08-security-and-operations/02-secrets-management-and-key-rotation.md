# Secrets Management & Key Rotation

> Storing, distributing, and rotating database credentials, API keys, and signing secrets dynamically—so a leaked secret has a short blast radius and a 100x autoscaling burst doesn't DDoS your secrets vault.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`01-zero-trust-and-mtls.md`](./01-zero-trust-and-mtls.md) |
| **Time to Read** | 20–25 minutes |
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
- **Secrets Management:** Centralizing sensitive material (DB passwords, third-party API keys, TLS private keys, HMAC/JWT signing keys) in an encrypted, audited store (e.g., HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) rather than Git repos or static `.env` files.
- **Dynamic Secrets & Leases:** Instead of sharing one static DB password across 500 pods, the vault generates a **unique, short-lived credential per pod** with a TTL (lease) and revokes it automatically when the pod terminates.
- **Key Rotation:** Periodically replacing cryptographic keys or credentials **without downtime** using overlapping validity windows (dual-key / multi-version rotation).

---

## 2. Intuition & Mental Model
- **Static `.env` Password = Master House Key Under the Doormat:** If one contractor leaves or leaks it, you must change the locks for everyone simultaneously—causing an outage.
- **Dynamic Vault Lease = One-Time Visitor Pass:** Each worker gets a badge valid for 1 hour, tied to their identity. If a badge is stolen, it expires shortly and can be revoked individually without locking out anyone else.
- **Core Invariant:** **Never** rotate a key in-place in a single step; always follow **Publish New -> Switch Writers -> Wait for Old TTL/Drain -> Retire Old**.

---

## 3. How It Works Inside
1. **Workload Authentication:** A booting pod authenticates to the Secrets Manager using its cloud IAM role (IRSA/Workload Identity) or Kubernetes ServiceAccount JWT—no "secret zero" needed in env vars.
2. **Sidecar / Agent Caching:** A local secrets agent fetches secrets, writes them to an in-memory `tmpfs` volume (never disk), and renews leases in the background with jitter.
3. **Zero-Downtime Dual-Key Rotation (Overlap Window):**
   - *Step 1:* Create `v2` secret/key alongside `v1`; readers/verifiers accept **both** `v1` and `v2`.
   - *Step 2:* Gradually roll writers/signers to `v2`.
   - *Step 3:* Once all `v1` tokens/connections expire, revoke `v1`.

```mermaid
flowchart LR
    POD[App Pod] -->|Reads tmpfs| AG[Vault Agent / CSI]
    AG -->|1. IAM / K8s Auth| SM[Secrets Manager / Vault]
    SM -->|2. Dynamic Lease| DB[(Target DB / KMS)]
    SM -->|3. Secret + TTL| AG
    AG -.->|Background Renew at 60% TTL| SM
```
*Legend: Solid lines = pod startup / lease issuance; dashed line = jittered background renewal.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### Cold-Start Autoscaling Herd vs. Vault / KMS Limits
Suppose a sudden traffic spike triggers Kubernetes HPA/KEDA to boot **5,000 new pods within 30 seconds**, and each pod fetches **5 secrets** directly on startup:
$$\text{Burst Vault RPS} = \frac{5{,}000\text{ pods} \times 5\text{ secrets}}{30\text{ s}} = \mathbf{833\text{ RPS}}$$
- If dynamic DB secrets each execute `CREATE USER ...` on a primary PostgreSQL instance, **833 DDL writes/sec** on startup can lock catalog tables and stall production queries!
- **Mitigation Math:** With a **node-level or regional secrets cache** (or IAM DB auth / connection pooler like PgBouncer), 5,000 pods across 250 nodes only issue `250 * 5 / 30 = 42 RPS` to the secrets backend, and DB connection poolers reuse persistent connections.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Fleet Size | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 100 pods | Negligible; direct Vault/KMS fetch on boot. | Sidecar/CSI driver pulls secrets into `tmpfs`. |
| **10x (Spike)** | 1,000 pods | Vault leader/DB backend slows down under concurrent lease creation (`CREATE USER`). | **Read-replica Vault performance standbys**; jittered lease renewal; PgBouncer/RDS Proxy so DB doesn't churn connections. |
| **100x (Extreme)** | 10,000 pods | Central secrets API rate limits (e.g., 1k–5k RPS) & KMS quotas throttle pod startup, delaying autoscaling! | **Node-level / regional read-through secret caches**; **cloud IAM short-lived tokens** (no DB DDL needed); pre-warmed pod pools. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Boot-Storm Secret Thundering Herd** | Pods stuck in `Init` / `CrashLoopBackOff` during a 10x scale-out. | Every pod hammers Secrets Manager on startup without backoff or caching. | Cache secrets in a node-local daemon or regional proxy; use **exponential backoff + jitter** on init. |
| **Big-Bang Rotation Outage** | 100% auth failures (`401` / DB `FATAL: password authentication failed`). | Old secret deleted immediately before all pods/caches picked up the new secret. | Always use **dual-key (N / N+1) overlap**; wait > max cache TTL + deploy window before revoking N. |
| **Vault / KMS Outage** | Running pods crash mid-traffic when leases expire. | Aggressive 5-minute TTLs + fail-closed renewal without grace period. | Use **longer lease TTLs** (e.g., 12–24h) with early renewal at 50% TTL, giving ops hours to recover Vault. |
| **Secret Leak in Logs / Core Dumps** | Credentials exposed in observability pipeline. | App logs full `ENV` or HTTP `Authorization` headers on 500 error. | Mount secrets via `tmpfs` files (not `ENV`), and scrub headers/keys at the logging collector. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Dynamic Secrets (Vault DB Engine)** | Per-workload identity; automatic revocation; zero shared passwords. | Heavy DDL load on target DB during 100x pod scale-outs. | Compliance-heavy environments with moderate churn. |
| **IAM / OIDC Short-Lived Auth** | Zero stored passwords; cryptographic token exchange; scales with cloud IAM. | Tied to cloud/IdP availability; requires DB/service support (e.g., AWS IAM RDS, Postgres 18 OAuth). | Cloud-native services at 10x–100x scale. |
| **Versioned Static Secrets + Auto-Rotation** | Simple; zero DB DDL overhead on pod boot; easy to cache. | Larger blast radius if leaked between rotation intervals. | Third-party API keys where dynamic per-pod keys aren't supported. |

---

## 8. When to Use (and When NOT to Use)
- **Use a Secrets Manager + `tmpfs` injection** for all production credentials, signing keys, and third-party API tokens.
- **Do NOT pass secrets via environment variables** when avoidable—child processes, crash dumps, and debug endpoints (`/env`) frequently leak `os.environ`.
- **Do NOT use dynamic per-pod DB user creation** on a busy OLTP primary during 100x autoscaling—use a connection pooler (PgBouncer/Vitess) or IAM token auth instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do you solve the "Secret Zero" problem—how does a pod authenticate to the Secrets Manager without already having a secret?</summary>

- **Concise Answer:** Use **platform-attested identity** (AWS IRSA, GCP Workload Identity, or Kubernetes ServiceAccount JWT) so the cloud/orchestrator cryptographically vouches for the pod.
- **Go Deeper:** The Vault/Secrets Manager validates the signed OIDC/JWT token against the Kubernetes API or cloud STS before issuing any secrets.
- **Common Trap:** Storing a static `VAULT_TOKEN` in a Kubernetes `Secret` (base64-encoded YAML), which just moves Secret Zero into etcd/Git.
</details>

<details>
<summary>2. [Intermediate] Walk through rotating a production database password with zero downtime.</summary>

- **Concise Answer:** Use **dual-user (N / N+1) rotation**: create `app_user_v2` in the DB, update the Secrets Manager, roll/reload app pods to use `v2`, drain `v1` connections, then drop `app_user_v1`.
- **Go Deeper:** For signing keys (JWT/HMAC), publish `v2` in the verification keyset (JWKS) *before* any signer starts signing with `v2`, and keep `v1` in the verification keyset until `max_token_ttl` has elapsed.
- **Common Trap:** Mutating the password of a single shared DB user in place, which breaks every existing pod until it restarts.
</details>

<details>
<summary>3. [Intermediate] What happens when 5,000 pods autoscale in 30 seconds and each calls HashiCorp Vault for a dynamic DB credential?</summary>

- **Concise Answer:** Vault and the DB's `CREATE USER` catalog lock can saturate, stalling pod startup right when you need capacity most.
- **Go Deeper:** Put a connection pooler (PgBouncer) in front of the DB, use Vault performance standbys, or switch to cached/IAM-based auth with longer TTLs.
- **Common Trap:** Setting a 60-second secret TTL for "maximum security" without realizing it multiplies Vault load by 100x and removes all outage headroom.
</details>

<details>
<summary>4. [Advanced] Why are Kubernetes `Secret` objects not enough on their own?</summary>

- **Concise Answer:** By default, K8s Secrets are base64-encoded (not encrypted) unless etcd encryption-at-rest is enabled, lack dynamic rotation/leases, and lack fine-grained audit trails per read.
- **Go Deeper:** Using External Secrets Operator or Secrets Store CSI Driver syncs from an audited KMS/Vault into `tmpfs` without storing long-lived secrets in Git.
- **Common Trap:** Thinking `base64` provides security or forgetting that `kubectl get secret -o yaml` exposes plaintext to anyone with namespace read RBAC.
</details>

<details>
<summary>5. [Advanced] How does an app reload a rotated secret without dropping in-flight requests?</summary>

- **Concise Answer:** Watch the `tmpfs` secret file (or SIGHUP / local agent webhook), build a new DB pool or HTTP client with the new credential, swap the atomic pointer for new requests, and gracefully drain the old pool.
- **Go Deeper:** Avoid tearing down active transactions; let existing connections finish and close naturally on idle/max-lifetime.
- **Common Trap:** Requiring a full pod restart for every secret rotation, which causes availability dips during rotation.
</details>

---

## 10. Further Reading
- [HashiCorp Vault Architecture & Dynamic Secrets](https://developer.hashicorp.com/vault/docs/internals/architecture)
- [Kubernetes Secrets Store CSI Driver](https://secrets-store-csi-driver.sigs.k8s.io/)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

**Navigation:** [Prev: 01 Zero Trust & mTLS](./01-zero-trust-and-mtls.md) | [Module Index](./README.md) | [Next: 03 Encryption at Rest & in Transit](./03-encryption-at-rest-and-in-transit.md)
