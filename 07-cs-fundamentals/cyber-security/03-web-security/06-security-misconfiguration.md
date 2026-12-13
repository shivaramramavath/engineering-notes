# Security Misconfiguration

> **Summary:** Security Misconfiguration (`A02:2025`, #2 in OWASP Top 10:2025) occurs when applications, servers, containers, or cloud resources run with insecure defaults, unnecessary services, overly permissive access, or verbose error details—prevented by hardened baselines, Infrastructure as Code (IaC) scanning, and automated configuration drift detection.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Security Misconfiguration** (**`A02:2025`**, rising to #2 in OWASP Top 10:2025) covers any insecure setting across the full application stack—from web frameworks and HTTP headers to databases, containers, Kubernetes, and cloud storage. Common examples include leaving debug mode enabled in production, using default credentials, exposing admin consoles (`/.env`, `/actuator`, `/phpinfo.php`), overly permissive cloud storage buckets, and returning verbose stack traces to end users.

---

## 2. Why It Exists
Software frameworks and cloud services ship with developer-friendly defaults (verbose errors, open ports, sample accounts, permissive CORS) to make local setup fast. When teams deploy to production manually without repeatable hardening checklists, or when configuration drifts over time across environments, those convenient defaults become exposed attack surfaces.

---

## 3. Intuition & Analogy
Buying a high-tech smart home with reinforced doors doesn't help if you leave the garage door open, keep the factory-default Wi-Fi password (`admin/admin`), and tape the house blueprint to the front window. **Security misconfiguration** isn't a flaw in the lock design—it's forgetting to configure the locks properly before moving in.

---

## 4. How It Works
```mermaid
flowchart LR
    A["Stack Layers:<br/>Cloud / Network / Container / Framework / App"] --> B{"Hardened Baseline &<br/>Automated IaC Checks?"}
    B -- "No (Defaults / Manual Changes)" --> C["Exposed Admin UIs, Debug Mode,<br/>Open Buckets, Stack Traces"]
    B -- "Yes (Minimal Surface + CI Policy)" --> D["Least Privilege, Generic Errors,<br/>Disabled Unused Features"]
```

### Common Misconfiguration Surfaces
1. **Application & Framework:** `DEBUG=True`, exposed Spring Boot `/actuator` or GraphQL introspection/playground in production, verbose stack traces (`A10:2025` overlap).
2. **Web Server & Headers:** Directory listing enabled, missing TLS/HSTS/CSP/security headers, server version banners (`Server: Apache/2.4.x`).
3. **Cloud & Storage:** Publicly readable object storage (S3/GCS/Blob), unauthenticated databases/caches (Redis/Elasticsearch), overly broad IAM wildcards (`*`).
4. **Containers & Orchestration:** Running containers as `root`, mounting Docker sockets, or leaving default Kubernetes RBAC bindings.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Attack Surface** | The sum of all exposed endpoints, ports, services, and configurations an external party can interact with. |
| **Hardening** | Disabling unnecessary services, ports, accounts, and debug features to minimise the attack surface. |
| **IaC (Infrastructure as Code)** | Defining cloud/server configuration in version-controlled code (Terraform, Helm) so security checks run in CI before deployment. |
| **Configuration Drift** | Divergence between documented/expected configuration and actual live production state due to manual changes. |
| **Fail-Closed Error Handling** | Returning generic error messages to users while logging full stack traces only to secure internal logs. |

---

## 6. Worked Example / Numerical
Consider a production checklist comparing an unhardened vs. hardened deployment for a Python/Node web service:

| Setting | Insecure (Default / Dev) | Hardened (Production) |
| :--- | :--- | :--- |
| **Framework Debug Mode** | `DEBUG = True` (exposes interactive debugger & env vars) | `DEBUG = False` |
| **Error Responses** | Full SQL/stack trace in HTTP 500 JSON | Generic `{"error": "Internal error", "request_id": "..."}` |
| **Container User** | `USER root` | `USER appuser` (non-root UID) + read-only root FS |
| **Cloud Storage Bucket** | Public read ACL (`AllUsers`) | Block Public Access enabled + private IAM/signed URLs |
| **Exposed Dotfiles/Admin** | `.git/`, `.env`, `/metrics` reachable publicly | Blocked at reverse proxy + internal-only VPC binding |

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages of Hardened Baselines & IaC:**
  - Eliminates manual "click-ops" mistakes and ensures dev/staging/prod parity.
  - Catches public buckets, open security groups (`0.0.0.0/0`), and `root` containers automatically in pull requests.
- **Disadvantages / Trade-Offs:**
  - **Debugging friction:** Turning off verbose errors and interactive debuggers in production requires engineers to rely on structured logs and `request_id` correlation (`A09:2025`).
  - **Strict defaults can break legacy integrations:** Disabling directory listings, old TLS 1.0/1.1, or permissive CORS requires testing before rollout.

---

## 8. Comparison Table
| Aspect | Security Misconfiguration (`A02:2025`) | Insecure Design (`A06:2025`) |
| :--- | :--- | :--- |
| **When It Happens** | Deployment, configuration, or operations | Architecture and feature design |
| **Example** | Leaving S3 bucket public or `DEBUG=True` | Designing a password reset with no rate limit |
| **Typical Fix** | Change config, harden baseline, IaC policy | Redesign workflow via threat modelling |

---

## 9. Real-World Usage
- **CIS Benchmarks:** Organisations harden Linux hosts, Docker, Kubernetes, and AWS/GCP/Azure accounts against Center for Internet Security (CIS) Benchmarks.
- **Policy-as-Code in CI:** Tools like Checkov, tfsec, or OPA Conftest fail pull requests if Terraform defines a public storage bucket or unencrypted RDS database.
- **Immutable Infrastructure:** Servers/containers are never SSH'd into for manual edits; updates deploy a fresh, hardened image via CI/CD.

---

## 10. Common Misconceptions
1. **"Our code has no SQLi or XSS, so we're secure."** — False. A single exposed `.env` file, unauthenticated Redis instance, or public cloud bucket can compromise the entire system without touching application code.
2. **"Security through obscurity (hiding `/admin` on a weird URL) is enough."** — False. Automated scanners, certificate transparency logs, and leaked links discover hidden endpoints quickly; enforce authentication and network restrictions.
3. **"Dev and prod environments can share the same config flags."** — False. Dev conveniences (`DEBUG=True`, permissive CORS, seeded test accounts) must be strictly forbidden in production via CI environment validation.

---

## 11. Quick Revision
- **Security Misconfiguration (`A02:2025`)** rose to #2 in OWASP Top 10:2025.
- Covers **insecure defaults**, **verbose stack traces**, **exposed admin/debug endpoints**, **open cloud storage**, and **missing security headers**.
- **Primary defences:** **Minimal attack surface** (disable unused features/ports), **non-root containers**, **generic error pages**, and **automated IaC/config scanning**.
- **Environment parity without dev flags:** Never ship `DEBUG=True` or default credentials to production.
- **1-Minute Spoken Interview Answer:** "Security Misconfiguration is A02 in OWASP Top 10:2025 and covers insecure defaults, exposed debug or admin endpoints, verbose stack traces, overly permissive cloud storage, and missing security headers. Even bug-free application code can be compromised through a misconfigured server or bucket. We prevent it by hardening minimal baselines against CIS Benchmarks, disabling debug modes and unnecessary services in production, running containers as non-root, returning generic errors while logging details internally, and enforcing Infrastructure-as-Code scanning in CI to prevent configuration drift."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Give four common examples of Security Misconfiguration in web applications.</summary>

- **Concise Answer (2–5 sentences):** Common examples include leaving framework debug mode enabled in production (`DEBUG=True`), returning full stack traces or SQL errors to clients, leaving default credentials on admin consoles or databases, and exposing sensitive files or endpoints like `.env`, `.git`, or `/actuator` publicly. Publicly accessible cloud storage buckets are another pervasive example.
- **Go Deeper:** Missing HTTP security headers (`CSP`, `HSTS`, `X-Content-Type-Options`) also fall under `A02:2025`.
- **Likely Follow-Up:** *Why are stack traces dangerous?* — They reveal framework versions, file paths, internal SQL schemas, and library details that help attackers tailor further attacks.
- **Common Trap:** Thinking misconfiguration only means firewall rules and forgetting application/framework settings.
</details>

<details>
<summary>2. [Basic] Why should applications never run with `DEBUG=True` in production?</summary>

- **Concise Answer (2–5 sentences):** Debug mode typically exposes detailed stack traces, local variable values, environment variables (including API keys and database credentials), and sometimes interactive web-based consoles. In production, errors should return a generic message with a correlation/request ID while writing full details strictly to internal logs.
- **Go Deeper:** Enforce a startup check or CI lint rule that refuses to boot in production if `DEBUG` is enabled.
- **Likely Follow-Up:** *How do developers debug production issues without verbose HTTP errors?* — By using structured logging, distributed tracing, and returning an opaque `request_id` to the user to look up the internal log entry.
- **Common Trap:** Leaving debug mode on "temporarily" to troubleshoot a live bug.
</details>

<details>
<summary>3. [Basic] Why is running a web application container as `root` a security misconfiguration?</summary>

- **Concise Answer (2–5 sentences):** If an attacker achieves code execution or arbitrary file write inside a container running as `root`, they have full privileges inside that container and a much easier path to container escape or tampering with system binaries. Running as a dedicated non-root user (`USER appuser`) with a read-only root filesystem significantly limits the blast radius.
- **Go Deeper:** Also drop unnecessary Linux capabilities (`cap_drop: [ALL]`) and forbid privilege escalation (`allowPrivilegeEscalation: false`).
- **Likely Follow-Up:** *What port should a non-root container listen on?* — An unprivileged port like `8080` or `3000` (ports `< 1024` require elevated privileges by default), with a reverse proxy or load balancer handling `443`.
- **Common Trap:** Leaving `USER root` in Dockerfiles because it's the base image default.
</details>

<details>
<summary>4. [Intermediate] How does Infrastructure as Code (IaC) help prevent Security Misconfiguration?</summary>

- **Concise Answer (2–5 sentences):** IaC stores cloud, network, and container settings in version-controlled files (like Terraform or Kubernetes YAML) rather than manual console clicks. This enables automated policy checks in CI/CD to block misconfigurations—such as public S3 buckets or `0.0.0.0/0` SSH rules—before they ever reach production, and prevents configuration drift.
- **Go Deeper:** Combine IaC scanning in CI with Cloud Security Posture Management (CSPM) in runtime to detect any out-of-band console changes.
- **Likely Follow-Up:** *What is configuration drift?* — When live production settings diverge from the source-of-truth repository due to manual hotfixes.
- **Common Trap:** Using Terraform only for initial setup and then making manual changes in the cloud console.
</details>

<details>
<summary>5. [Intermediate] What risks arise from exposing `.git/` or `.env` files on a web server?</summary>

- **Concise Answer (2–5 sentences):** An exposed `.env` file can leak database passwords, JWT signing keys, and third-party API tokens in plaintext. An exposed `.git/` directory can allow someone to reconstruct the entire application source code, commit history, and hardcoded secrets.
- **Go Deeper:** Never place `.env` or `.git` inside the public webroot, and configure the web server (Nginx/Apache) to deny access to hidden dotfiles (`/\.(?!well-known)/`).
- **Likely Follow-Up:** *If a `.env` file was accidentally exposed briefly, is deleting it enough?* — No; assume all secrets inside were compromised and rotate every credential immediately.
- **Common Trap:** Relying on `robots.txt` to "hide" sensitive paths—`robots.txt` is public and actually advertises paths to scanners.
</details>

<details>
<summary>6. [Intermediate] How do `A02:2025` Security Misconfiguration and `A10:2025` Mishandling of Exceptional Conditions overlap on error handling?</summary>

- **Concise Answer (2–5 sentences):** Leaving verbose error pages or stack traces enabled globally is a **Security Misconfiguration (`A02:2025`)**. Failing to handle specific runtime exceptions safely—such as `catch` blocks that fail open, leak partial state, or crash a service—falls under **Mishandling of Exceptional Conditions (`A10:2025`)**.
- **Go Deeper:** Both are mitigated by a global fail-closed exception handler paired with hardened production configuration.
- **Likely Follow-Up:** *What should a global error handler return for an unexpected `500`?* — A generic JSON/HTML error message, status `500`, and a correlation ID, with zero stack trace or internal hostnames.
- **Common Trap:** Customising `404` pages while forgetting `500` or unhandled-rejection handlers.
</details>

<details>
<summary>7. [Advanced] Why should GraphQL introspection and Swagger/OpenAPI UIs be restricted in production?</summary>

- **Concise Answer (2–5 sentences):** While helpful during development, GraphQL introspection and public Swagger UIs expose the complete map of internal types, mutations, admin endpoints, and parameter schemas to unauthenticated outsiders. Unless your API is intentionally public for third-party developers, disable introspection and internal docs in production (or gate them behind VPN/auth).
- **Go Deeper:** Note that disabling introspection is defence-in-depth—it reduces reconnaissance, not a substitute for proper authorisation (`A01:2025`) on every resolver.
- **Likely Follow-Up:** *What is another common GraphQL configuration risk?* — Allowing unbounded query depth or batching, which enables Denial of Service (`A10:2025` / API resource consumption).
- **Common Trap:** Assuming disabling introspection secures unauthenticated mutations.
</details>

<details>
<summary>8. [Advanced] How do you verify that security configurations don't regress across multiple microservices?</summary>

- **Concise Answer (2–5 sentences):** Standardise on hardened golden base images and shared platform templates (Helm charts/Terraform modules), run automated compliance/IaC scanners on every PR, and schedule continuous DAST/CSPM checks against staging and production to catch header, TLS, or IAM regressions.
- **Go Deeper:** Automated smoke tests in CI can assert that `DEBUG` is off, `Strict-Transport-Security` and `X-Content-Type-Options` headers are present, and admin endpoints return `401`/`403`.
- **Likely Follow-Up:** *What is a CIS Benchmark?* — A consensus-driven configuration hardening guide published by the Center for Internet Security for OSes, clouds, databases, and containers.
- **Common Trap:** Relying on an annual manual pentest to catch configuration mistakes.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A Kubernetes pod runs a Node.js API using `node:20` with no `USER` directive, mounts `/var/run/docker.sock`, and sets `NODE_ENV=development`. Identify three misconfigurations.
- **Solution:**
  1. Runs as `root` by default (`USER` not set to non-root).
  2. Mounts `docker.sock`, effectively granting host-level container control.
  3. `NODE_ENV=development` enables verbose errors/dev behaviour instead of `production`.

**Problem 2:** An Nginx server serves `/var/www/app/` where `.git/` and `config.bak` exist in the same folder. Why is that risky, and how do you fix it?
- **Solution:** Visitors can download `.git/HEAD` or `config.bak` directly over HTTP, leaking source code or credentials. **Fix:** Serve only a dedicated `public/` directory containing static assets, remove backup files, and explicitly deny dotfile paths in Nginx.

---

## 14. Further Reading
- [OWASP Top 10:2025 — A02 Security Misconfiguration](https://owasp.org/Top10/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---
**Navigation:** [Previous: Broken Access Control & IDOR](./05-broken-access-control-and-idor.md) | [Module Index](./README.md) | [Next: Insecure Deserialisation](./07-insecure-deserialisation.md)
