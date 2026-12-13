# Secrets Management

> **Summary:** Secrets management is the lifecycle discipline of securely storing, distributing, rotating, auditing, and revoking sensitive credentials—such as API keys, database passwords, TLS private keys, and signing tokens—without hardcoding them in source code or configuration files.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Symmetric Encryption & AES-GCM](../01-cryptography/00-symmetric-encryption-and-modes.md), [Secure SDLC](./00-secure-sdlc.md) |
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
**Secrets management** encompasses the policies, cryptographic storage, and automated workflows used to handle non-human credentials: database passwords, third-party API tokens, cloud access keys, SSH/TLS private keys, and encryption keys.

A mature secrets management architecture ensures that:
1. **Zero secrets** exist in Git repositories, container images, or plaintext config files.
2. Applications authenticate to a **secrets manager** using short-lived workload identity (e.g., cloud IAM role, OIDC token, Kubernetes ServiceAccount) rather than another hardcoded master password ("Secret Zero").
3. Secrets are **leased dynamically** or **rotated automatically** with full audit trails.

## 2. Why It Exists
Hardcoded secrets remain one of the fastest paths to full environment compromise (`A02:2025` Security Misconfiguration / `A04:2025` Cryptographic Failures):
- **Git History Persistence:** Deleting a secret in a later commit does *not* remove it from Git history, forks, or CI caches.
- **Public & Bot Scanning:** Automated bots scan public repositories and leaked build logs within seconds of a push.
- **Blast Radius of Static Keys:** Long-lived shared credentials cannot be easily revoked without causing outages across unknown consumers.

## 3. Intuition & Analogy
Hardcoding a database password in source code is like taping the master key to the front door of a hotel and mailing a photo of it to every contractor. Even if you take the tape off later, everyone who ever saw the photo still has a copy. A secrets manager is a **smart keycard desk**: each staff member shows their badge (workload identity) at the start of their shift and receives a temporary keycard that works only for the rooms they need and expires automatically at 5:00 PM.

## 4. How It Works
Modern secrets managers solve the **"Secret Zero"** (bootstrapping) problem using platform-verified identity and **dynamic secrets**.

```mermaid
sequenceDiagram
    participant App as App Workload (Pod / VM)
    participant IdP as Cloud / K8s Identity Provider
    participant Vault as Secrets Manager
    participant DB as PostgreSQL

    App->>IdP: Request signed workload identity token (OIDC/IAM)
    IdP-->>App: Short-lived identity JWT
    App->>Vault: Authenticate with identity JWT
    Vault->>IdP: Verify signature & workload claims
    Vault->>DB: Create temporary DB user (TTL = 1h)
    Vault-->>App: Return dynamic credentials + lease ID
    App->>DB: Connect using temporary credentials
```

Key mechanisms:
1. **Workload Identity (No Secret Zero):** The workload proves who it is via AWS IAM/IMDSv2, GCP Workload Identity, or Kubernetes OIDC tokens.
2. **Envelope Encryption at Rest:** Secrets are encrypted with a Data Encryption Key (DEK), which is itself encrypted by a root Key Encryption Key (KEK) stored in an HSM/KMS.
3. **Dynamic Secrets & Leases:** Instead of sharing one static password, the vault mints a unique, time-limited database credential per instance and revokes it when the lease expires.
4. **Secret Scanning (Prevention):** Pre-commit hooks and CI scanners block accidental commits before they reach remote branches.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Secret Zero** | The bootstrapping problem of how an application authenticates to a secrets vault without hardcoding an initial secret. |
| **Dynamic Secret** | A credential generated on demand for a single workload with an automatic TTL, rather than a shared static password. |
| **Envelope Encryption** | Encrypting data with a DEK and encrypting the DEK with a KEK managed in a KMS/HSM. |
| **Rotation** | Periodically replacing a secret with a new value and invalidating the old one (ideally automated with zero downtime). |
| **KMS (Key Management Service)** | A managed service for generating, storing, and using cryptographic keys (KEKs) inside HSMs. |
| **Break-Glass Credential** | A tightly audited emergency credential used only when primary identity/vault systems are unavailable. |

## 6. Worked Example / Numerical
**Scenario:** An organisation has **50 microservices** sharing **1 static database password** rotated manually once per year. They migrate to **dynamic secrets** with a **1-hour TTL** and **automatic renewal at 40 minutes**.

Compare exposure window if a single pod's memory or logs are compromised:
- **Static Password:** Exposure window = up to **365 days** (`8,760 hours`). Revoking it breaks all 50 microservices simultaneously until all 50 are redeployed.
- **Dynamic Secret (1-hour TTL):** Exposure window = at most **1 hour** (or seconds upon manual lease revocation). Revoking the compromised pod's lease (`lease_id`) invalidates *only* that pod's temporary DB user, leaving the other 49 microservices completely unaffected.
- **Reduction in max exposure window:** `1 / 8,760 ≈ 0.011%` of the original window (an **8,760× improvement**).

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **`.env` Files / Env Vars** | Simple for local dev; zero external dependencies. | Risk of accidental Git commit; visible in process listings (`/proc/<pid>/environ`) or crash dumps; hard to rotate. |
| **Encrypted Secrets in Git (SOPS/SealedSecrets)** | GitOps-friendly; auditable changes in PRs. | Still static secrets; requires careful KEK/decryption key management; no dynamic leasing. |
| **Central Secrets Manager (Vault / AWS Secrets Manager)** | Centralised audit logs, RBAC, auto-rotation, dynamic secrets. | Operational dependency (if vault is down, cold starts fail); requires solving Secret Zero cleanly. |

## 8. Comparison Table
| Solution | Storage Model | Dynamic Secrets? | Best Fit |
| :--- | :--- | :--- | :--- |
| **HashiCorp Vault** | Self-hosted or HCP; envelope-encrypted | Yes (DB, Cloud IAM, PKI) | Multi-cloud, dynamic DB/PKI leasing |
| **AWS Secrets Manager** | Managed AWS service backed by KMS | Via Lambda rotation | AWS-native workloads needing auto-rotation |
| **Mozilla SOPS / SealedSecrets** | Encrypted files committed to Git | No | GitOps Kubernetes configs |
| **GitHub / CI OIDC Federation** | Eliminates long-lived cloud keys entirely | Yes (ephemeral OIDC tokens) | CI/CD deploying to AWS/GCP/Azure |

## 9. Real-World Usage
- **Passwordless CI/CD (OIDC):** Instead of storing `AWS_ACCESS_KEY_ID` in GitHub Actions secrets, workflows request a short-lived OIDC token from GitHub and exchange it with AWS STS for temporary credentials scoped to that exact repo and branch.
- **Zero-Downtime DB Rotation:** Secrets managers use a **two-user (alternating) pattern** (`user_A` and `user_B`): rotate `user_B` while apps use `user_A`, then switch new fetches to `user_B` before retiring `user_A`.
- **Defence-in-Depth Secret Scanning:** Pre-commit (`gitleaks`/`trufflehog`) + server-side push protection blocks secrets before they ever enter Git history.

## 10. Common Misconceptions
- **"Deleting the secret in a new Git commit fixes the leak."** The secret remains in Git commit history, reflogs, and any clones; you must **revoke/rotate** the secret immediately and scrub history if needed.
- **"Base64-encoding a Kubernetes `Secret` encrypts it."** Base64 is encoding, not encryption; anyone with `kubectl get secret` or etcd read access can decode it unless etcd encryption-at-rest and RBAC are enabled.
- **"Environment variables are completely invisible."** Child processes inherit env vars, and debug endpoints, crash dumps, or `/proc` inspection can leak them.

## 11. Quick Revision
- Never store plaintext secrets in Git, container images, or logs.
- Solve **Secret Zero** using platform workload identity (IAM roles, Kubernetes OIDC, SPIFFE/SPIRE) rather than another static token.
- Prefer **dynamic, short-lived secrets** (or OIDC federation) over long-lived static API keys.
- If a secret hits Git history, **rotate/revoke first**—rewriting history alone is insufficient.
- Kubernetes `Secret` objects are Base64-encoded by default, not encrypted, unless KMS/etcd encryption is configured.
- **1-Minute Spoken Interview Answer:** "Secrets management is the lifecycle practice of storing, injecting, rotating, and auditing sensitive credentials like API keys and database passwords without hardcoding them in source code or images. A key challenge is 'Secret Zero'—how an app authenticates to the secrets vault—which we solve using platform workload identity like AWS IAM roles or Kubernetes OIDC tokens. Wherever possible, we replace static passwords with dynamic secrets that have short TTLs and automatic rotation, and we run pre-commit and CI secret scanners to catch accidental leaks before they reach Git history."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] A developer accidentally committed an AWS secret key to a public GitHub repo and immediately pushed a second commit deleting it. Are they safe?</summary>

- **Concise Answer (2–5 sentences):** No, they are not safe. Deleting a file in a subsequent commit leaves the secret intact in the earlier commit's Git history, and automated bots monitor public repositories continuously. The immediate mandatory action is to **revoke and rotate** the exposed key in AWS, audit CloudTrail for unauthorised usage, and then optionally scrub Git history.
- **Go Deeper:** Even scrubbing history with `git filter-repo` cannot un-expose a key that was already cloned, cached by search engines, or scraped by bots. Rotation is always Step 1.
- **Likely Follow-Up:** How do you prevent this from happening again? Enable pre-commit hooks, GitHub Push Protection, and—better yet—replace static AWS keys with OIDC federation.
- **Common Trap:** Answering "just run `git commit --amend` or delete the file" without revoking the credential.
</details>

<details>
<summary>2. [Basic] What is the "Secret Zero" problem, and how do modern cloud platforms solve it?</summary>

- **Concise Answer (2–5 sentences):** "Secret Zero" is the chicken-and-egg problem: if all secrets live in a vault, where do you store the initial credential the application needs to authenticate to the vault? Modern platforms solve this using **workload identity**—the underlying platform (AWS EC2/ECS, GCP, or Kubernetes) cryptographically attests the workload's identity via signed OIDC or IAM metadata tokens, so no initial static secret is needed.
- **Go Deeper:** In on-premises environments without a cloud metadata service, tools like SPIFFE/SPIRE issue short-lived X.509 SVIDs based on kernel/node attestation.
- **Likely Follow-Up:** Why is AWS IMDSv2 preferred over IMDSv1 for workload identity? IMDSv2 requires a session-oriented `PUT` request with a token and hop limit, mitigating SSRF-based credential theft (`A01:2025`).
- **Common Trap:** Saying "put the Vault token in an environment variable"—that just renames Secret Zero.
</details>

<details>
<summary>3. [Basic] Are Kubernetes `Secret` objects encrypted by default?</summary>

- **Concise Answer (2–5 sentences):** No. By default, Kubernetes `Secret` data is only **Base64-encoded**, which is trivial to decode, and stored in plaintext inside `etcd`. To secure them, you must enable **Encryption at Rest** in `etcd` (ideally using a cloud KMS provider), restrict `get`/`list` RBAC permissions, or use an external secrets operator with a dedicated vault.
- **Go Deeper:** In addition, mounting secrets as `tmpfs` files rather than environment variables reduces the risk of leaking them via process dumps or debug logs.
- **Likely Follow-Up:** What is the External Secrets Operator (ESO)? A Kubernetes controller that syncs secrets from AWS Secrets Manager or HashiCorp Vault into cluster secrets (or CSI driver mounts directly into pod memory without storing in `etcd`).
- **Common Trap:** Assuming Base64 encoding provides confidentiality.
</details>

<details>
<summary>4. [Intermediate] How do dynamic secrets improve security compared to rotated static secrets?</summary>

- **Concise Answer (2–5 sentences):** Rotated static secrets are still shared across all instances of a service; if one instance leaks the secret, revoking it impacts every other instance until they all reload. Dynamic secrets are minted uniquely per workload instance with a short TTL (e.g., 1 hour). If one instance is compromised, you revoke only its specific lease, drastically shrinking both blast radius and attribution ambiguity.
- **Go Deeper:** Dynamic secrets also provide exact forensic attribution: each pod has its own database username (`v-k8s-app-8f3a`), so DB audit logs tell you *which* pod ran a query.
- **Likely Follow-Up:** What happens if the secrets manager is temporarily unreachable when a lease expires? Applications cache the secret for its TTL and attempt renewal early (e.g., at 2/3 of TTL) with exponential backoff; high-availability vault clusters are critical.
- **Common Trap:** Ignoring the availability trade-off—dynamic secrets introduce a runtime dependency on the secrets manager during cold starts and renewals.
</details>

<details>
<summary>5. [Intermediate] How do you rotate a shared database password in production with zero downtime?</summary>

- **Concise Answer (2–5 sentences):** Use the **alternating (dual-credential) pattern**. Maintain two database users (`app_a` and `app_b`); while the application uses `app_a`, the secrets manager rotates `app_b`'s password and updates the active pointer to `app_b`. New app instances or periodic reloads pick up `app_b`, and once all old connections drain, `app_a` is rotated on the next cycle.
- **Go Deeper:** If you overwrite a single user's password in place while apps still hold connection pools or cached credentials, new connections will fail with authentication errors until every pod restarts.
- **Likely Follow-Up:** How often should application pods refresh cached secrets? Either on a short TTL schedule or by catching `401`/auth-failure errors and re-fetching once before failing.
- **Common Trap:** Suggesting "change the password in the DB and then restart all servers," which causes a brief outage.
</details>

<details>
<summary>6. [Intermediate] Why is OIDC federation preferred over static IAM keys in CI/CD pipelines like GitHub Actions?</summary>

- **Concise Answer (2–5 sentences):** Static IAM keys stored in CI/CD secrets are long-lived; if a third-party CI action or runner is compromised, the attacker can exfiltrate the key and use it indefinitely from anywhere. With OIDC federation, the CI runner requests a short-lived signed JWT scoped to the exact repository, branch, and environment, and exchanges it with the cloud provider for temporary credentials that expire when the job ends.
- **Go Deeper:** You can enforce IAM trust policies requiring `sub: "repo:org/app:ref:refs/heads/main"`, ensuring pull requests from forks cannot assume production deployment roles.
- **Likely Follow-Up:** What happens if a PR from a fork triggers a workflow? Restrict OIDC role trust policies to protected branches/environments and avoid running untrusted PR code with write permissions.
- **Common Trap:** Thinking CI secrets masked in logs (`***`) cannot be exfiltrated by a malicious build script (a script can encode or send them to an external server).
</details>

<details>
<summary>7. [Advanced] Compare injecting secrets via environment variables versus mounted `tmpfs` files.</summary>

- **Concise Answer (2–5 sentences):** Environment variables are convenient, but they are inherited by every child process spawned by the application, visible in `/proc/<pid>/environ`, and frequently dumped verbatim by crash reporters or misconfigured debug pages. Mounting secrets as in-memory `tmpfs` files (e.g., via Secrets Store CSI Driver) keeps them off disk, prevents child-process inheritance, and allows in-place updates without restarting the container.
- **Go Deeper:** However, the application must be written to watch/reload the file when it updates, and file permissions (`0400`) must restrict access to the app's UID.
- **Likely Follow-Up:** Are environment variables ever acceptable? Yes, in tightly controlled serverless functions where filesystem mounts aren't available, provided child processes and debug dumps are locked down.
- **Common Trap:** Writing secrets to persistent container disk layers instead of `tmpfs`/memory.
</details>

<details>
<summary>8. [Advanced] You discover a hardcoded Stripe live API key in a 3-year-old commit of an internal monorepo. Walk through your incident response steps.</summary>

- **Concise Answer (2–5 sentences):** First, verify whether the key is still active and immediately **rotate/revoke** it in Stripe (creating a replacement in the secrets manager first so production doesn't break). Second, review Stripe API logs for unauthorised charges, refunds, or data exports during the exposure window. Third, migrate the code to read from the secrets manager, enable secret-scanning push protection, and optionally rewrite Git history if required by policy.
- **Go Deeper:** Do not skip the replacement-before-revocation step if production is actively using that key—otherwise you trigger a self-inflicted outage.
- **Likely Follow-Up:** How do you ensure no other services are silently using that same key? Check API key usage telemetry/user-agents in Stripe before revoking, or create a scoped replacement key and monitor traffic migration.
- **Common Trap:** Revoking the key blindly before deploying the new key, or scrubbing Git history without rotating the key.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A `Dockerfile` runs `ARG DB_PASS` and `ENV DB_PASSWORD=$DB_PASS` during `docker build`. Why is this insecure even if you don't commit `DB_PASS` to Git?
- **Solution:** `ARG` and `ENV` values are baked into the image's immutable layer metadata and history (`docker history` / `docker inspect`). Anyone with pull access to the container registry can extract the plaintext password. Secrets must be injected at *runtime* (via secrets manager/CSI mount), never at *build time* (except BuildKit `--mount=type=secret` for build-only private registry tokens, which leaves no layer trace).

**Problem 2:** Design an IAM trust policy condition (conceptually) for GitHub Actions OIDC deploying to production AWS.
- **Solution:** Require `aud = "sts.amazonaws.com"` and `sub = "repo:my-org/payments-api:environment:production"` (or `ref:refs/heads/main`), ensuring neither feature branches nor forked PRs can assume the production role.

## 14. Further Reading
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [HashiCorp Vault — Dynamic Secrets & Architecture](https://developer.hashicorp.com/vault/docs/what-is-vault)
- [GitHub Docs — Configuring OpenID Connect in Cloud Providers](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [Kubernetes Secrets — Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

---
**Navigation:** [Previous: SAST, DAST, and SCA](./02-sast-dast-sca.md) | [Module Index](./README.md) | [Next: Software Supply Chain Security](./04-software-supply-chain-security.md)
