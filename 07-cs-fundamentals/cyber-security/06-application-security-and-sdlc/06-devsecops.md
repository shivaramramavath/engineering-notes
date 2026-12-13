# DevSecOps

> **Summary:** DevSecOps is the cultural and technical practice of automating security guardrails, continuous testing, and policy-as-code directly into CI/CD pipelines so development, security, and operations teams share ownership of secure software delivery.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Secure SDLC](./00-secure-sdlc.md), [SAST, DAST, and SCA](./02-sast-dast-sca.md), [Secrets Management](./03-secrets-management.md) |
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
**DevSecOps** (Development, Security, and Operations) integrates security as a continuous, automated, and shared responsibility throughout the DevOps lifecycle—from local IDE coding and CI/CD pipelines to Infrastructure-as-Code (IaC) and production runtime observability.

Rather than a separate security team acting as a manual "Department of No" at the end of a sprint, DevSecOps builds **paved roads** (secure templates, Policy-as-Code, automated guardrails) that make the secure path the easiest path for engineers.

## 2. Why It Exists
Traditional DevOps accelerated deployments from monthly releases to dozens of deploys per day. Manual security reviews could not scale to that velocity:
- **Velocity Mismatch:** A 2-week manual security review cannot gate 50 daily production deployments.
- **Configuration Drift & Cloud Complexity:** Infrastructure is now defined in code (Terraform, Kubernetes YAML); a single misconfigured S3 bucket or IAM role (`A02:2025` Security Misconfiguration) can be deployed in seconds.
- **Shared Accountability:** When security is siloed, developers optimise only for features and operations optimises only for uptime, leaving security unowned until an incident occurs.

## 3. Intuition & Analogy
Think of a modern highway system with **automated safety guardrails** vs. a single tollbooth inspector at the end of the road. In a traditional model, cars race down the highway and wait in a 3-hour line at the end while an inspector checks every tire and brake pad. In DevSecOps, rumble strips warn you immediately if you drift out of your lane (**IDE/PR feedback**), automated weigh stations check trucks at speed (**CI/CD SAST/SCA/IaC gates**), and steel guardrails prevent cars from driving off cliffs (**Policy-as-Code & Kubernetes admission control**).

## 4. How It Works
A DevSecOps pipeline automates feedback loops across the entire **infinity loop**:

```mermaid
flowchart LR
    Code["1. Code / IDE<br/>(Pre-commit Secrets & Linters)"] --> CI["2. CI Pipeline<br/>(SAST, SCA, IaC Scan)"]
    CI --> Build["3. Build & Attest<br/>(Container Scan, SBOM, Sign)"]
    Build --> Policy["4. Policy-as-Code Gate<br/>(OPA / Kyverno Admission)"]
    Policy --> Ops["5. Runtime & Monitor<br/>(SIEM, Runtime EDR, DAST)"]
    Ops -. "Alerts & Feedback" .-> Code
```

Core technical pillars:
1. **Pre-Commit & IDE Hooks:** Catch leaked secrets and obvious coding flaws on the developer's laptop in seconds.
2. **Automated CI Security Stage:** Run fast SAST, SCA, and **IaC scanning** (checking Terraform/Dockerfile/K8s manifests before provisioning).
3. **Immutable & Signed Delivery:** Generate SBOMs, sign images, and deploy via GitOps with zero manual SSH access to production.
4. **Policy-as-Code (PaC):** Express security rules in version-controlled code (e.g., OPA Rego: *"Deny any Kubernetes Pod running as root or without a valid signature"*).
5. **Security Champions:** Embed one trained engineer per product squad to handle first-line triage and lightweight threat modelling.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Policy-as-Code (PaC)** | Defining and enforcing security/compliance rules in machine-readable, version-controlled code (e.g., OPA, Kyverno). |
| **IaC Scanning** | Static analysis of Infrastructure-as-Code (Terraform, CloudFormation, K8s YAML) to catch misconfigurations before deploy. |
| **Paved Road (Golden Path)** | Pre-hardened, supported templates (CI pipelines, Dockerfiles, Terraform modules) that give developers security by default. |
| **Security Champions** | Product engineers embedded within dev teams who receive extra security training and act as force-multipliers for AppSec. |
| **Admission Controller** | A Kubernetes webhook that intercepts API requests and blocks non-compliant workloads from being scheduled. |
| **GitOps** | Operating infrastructure declaratively via Git pull requests as the single source of truth. |

## 6. Worked Example / Numerical
**Scenario:** Measuring pipeline latency budget for a DevSecOps PR check.
A team targets a **maximum 8-minute CI feedback loop** on pull requests so developer flow isn't disrupted:
- Unit tests + build: `3.5 min`
- Pre-commit / Secret scan (diff-only): `0.3 min`
- SAST (incremental PR-diff scan): `1.5 min`
- SCA + IaC scan (lockfile + Terraform plan): `1.2 min`
- **Total PR Check Time:** `3.5 + 0.3 + 1.5 + 1.2 = 6.5 minutes` (within the 8-minute budget).

Heavy tasks—such as **full-repo SAST**, **deep container OS fuzzing**, and **full authenticated DAST** (`45 min`)—are moved to **nightly/post-merge staging pipelines** so PR velocity stays fast while deep coverage is preserved.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Details |
| :--- | :--- |
| **Advantages** | High deployment velocity with consistent guardrails; auditable compliance via Git history and PaC; reduced MTTR; shared security culture. |
| **Disadvantages** | Initial engineering effort to build paved roads and tune scanners; toolchain sprawl if dashboards aren't consolidated. |
| **Trade-Offs** | Running every deep scan on every PR kills developer velocity; running only async scans risks deploying known critical flaws. Tiered gating solves this. |

## 8. Comparison Table
| Model | Security Ownership | Timing of Checks | Release Gate Style |
| :--- | :--- | :--- | :--- |
| **Traditional AppSec** | Siloed security team | End of release cycle | Manual sign-off / PDF checklist |
| **DevOps (without Sec)** | Ops & Devs (security ad-hoc) | Reactive (post-incident) | Speed-focused, minimal security gates |
| **DevSecOps** | Shared (Devs + Sec + Ops) | Continuous (IDE -> CI -> Runtime) | Automated Policy-as-Code + paved roads |

## 9. Real-World Usage
- **IaC Guardrails:** Running Checkov or `tfsec` on Terraform PRs to block public S3 buckets, unencrypted RDS volumes, or `0.0.0.0/0` SSH security groups before `terraform apply`.
- **Kubernetes Admission Control:** Using OPA Gatekeeper or Kyverno to enforce non-root containers, read-only root filesystems, and signed images across all clusters.
- **Security Champions Programs:** Large engineering orgs scale a 5-person AppSec team to 200 developers by training 20 Security Champions who run sprint threat models and triage PR alerts.

## 10. Common Misconceptions
- **"DevSecOps = buying 10 security scanners and putting them in Jenkins."** Without culture change, tuned rulesets, and paved roads, scanners just create alert fatigue that developers ignore.
- **"DevSecOps eliminates the security team."** Security shifts from manual gatekeeping to platform engineering (building guardrails, tuning PaC, coaching champions, and handling complex threat models/IR).
- **"Automated pipelines mean zero human review."** Architecture threat modelling, business-logic review, and penetration testing still require human judgement.

## 11. Quick Revision
- **DevSecOps** embeds automated security across the entire DevOps lifecycle as a shared responsibility.
- **Paved roads** (golden CI templates, hardened base images, secure Terraform modules) make the secure choice effortless.
- **IaC scanning** and **Policy-as-Code** (OPA/Kyverno) catch cloud/cluster misconfigurations (`A02:2025`) before deployment.
- Keep PR checks fast (<5–8 min) using diff-based scanning; run slow deep scans (full DAST) asynchronously.
- **Security Champions** scale AppSec across product squads without creating bottlenecks.
- **1-Minute Spoken Interview Answer:** "DevSecOps integrates security into every stage of the DevOps lifecycle through automation, Policy-as-Code, and shared ownership. Instead of a manual security gate at the end of a release, we provide developers with 'paved roads'—pre-hardened templates, fast PR-level secret, SAST, SCA, and IaC scans—and enforce runtime guardrails with Policy-as-Code admission controllers like OPA or Kyverno. Slow scans like full DAST run asynchronously in staging, while Security Champions inside each squad help scale threat modelling and triage without slowing deployment velocity."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does DevSecOps differ from traditional DevOps?</summary>

- **Concise Answer (2–5 sentences):** DevOps unites development and operations to deliver software rapidly and reliably via CI/CD and Infrastructure-as-Code. DevSecOps extends this model by embedding security into those exact same pipelines and culture—automating SAST, SCA, secret scanning, IaC checks, and Policy-as-Code so security scales at DevOps speed rather than acting as a manual bottleneck.
- **Go Deeper:** Just as DevOps broke down the wall between "devs who write code" and "ops who run it," DevSecOps breaks down the wall between "engineers who ship" and "security who audits."
- **Likely Follow-Up:** What is the role of the security team in DevSecOps? Building paved roads, authoring Policy-as-Code, running threat-modelling workshops, and handling incident response/red teaming.
- **Common Trap:** Saying "DevSecOps is just adding a SAST step to CI."
</details>

<details>
<summary>2. [Basic] What is Policy-as-Code (PaC), and give a concrete example?</summary>

- **Concise Answer (2–5 sentences):** Policy-as-Code expresses security and compliance rules as declarative, version-controlled code (such as OPA Rego or Kyverno YAML) that can be tested and enforced automatically in CI/CD and runtime admission controllers. For example, a policy can automatically reject any Kubernetes deployment that requests `privileged: true` or uses an unsigned container image.
- **Go Deeper:** Because policies live in Git, changes to security rules go through peer review, unit tests, and audit trails—just like application code.
- **Likely Follow-Up:** Where should Policy-as-Code be enforced—CI or cluster admission? Both: CI gives developers fast feedback in the PR, while the cluster admission controller acts as the unbypassable final guardrail.
- **Common Trap:** Confusing Policy-as-Code with prose compliance PDFs stored in a wiki.
</details>

<details>
<summary>3. [Basic] What is Infrastructure-as-Code (IaC) scanning, and what OWASP category does it help prevent?</summary>

- **Concise Answer (2–5 sentences):** IaC scanning statically analyses Terraform, CloudFormation, Dockerfiles, and Kubernetes manifests before deployment to detect misconfigurations—such as public storage buckets, unencrypted databases, or overly permissive IAM policies. It directly prevents OWASP `A02:2025` (Security Misconfiguration) before insecure infrastructure is ever provisioned.
- **Go Deeper:** Tools like Checkov, Trivy, and `tfsec` can even scan `terraform plan` JSON output so resolved variables and modules are evaluated accurately.
- **Likely Follow-Up:** Why isn't IaC scanning enough by itself in the cloud? Manual console changes ("click-ops") or runtime state changes cause configuration drift; pair IaC scanning with Cloud Security Posture Management (CSPM).
- **Common Trap:** Treating Dockerfile linting as unnecessary because "we scan the running container later."
</details>

<details>
<summary>4. [Intermediate] What is a "Paved Road" (Golden Path) in DevSecOps, and why does it work better than pure enforcement?</summary>

- **Concise Answer (2–5 sentences):** A paved road is an opinionated, pre-hardened template—such as a base container image, a reusable CI/CD workflow, or a Terraform module—maintained by platform/security teams with security controls baked in by default. It works better than pure enforcement because developers naturally adopt the path of least resistance when it saves them boilerplate work, resulting in high compliance with minimal friction.
- **Go Deeper:** For example, providing a curated `golden-node-base` image with non-root user, CA certs, and zero Critical CVEs means 30 teams don't have to figure out `Dockerfile` hardening from scratch.
- **Likely Follow-Up:** Should teams be forced onto paved roads? Make them strongly recommended and well-supported; teams that deviate must justify and maintain their own security controls.
- **Common Trap:** Building a rigid, undocumented template that blocks legitimate use cases and forces teams to work around it.
</details>

<details>
<summary>5. [Intermediate] How do you balance CI/CD speed with thorough security scanning?</summary>

- **Concise Answer (2–5 sentences):** Use a **tiered scanning strategy**. On pull requests, run fast (<5 minute), incremental, high-confidence checks: diff-based secret scanning, incremental SAST, lockfile SCA, and IaC linting. Move slower, exhaustive scans—such as full-repository SAST, deep container fuzzing, and authenticated DAST—to nightly or post-merge staging pipelines.
- **Go Deeper:** Caching dependency databases and running SAST/SCA/IaC jobs in parallel keeps PR wall-clock time low.
- **Likely Follow-Up:** What if a nightly scan finds a Critical bug that was already merged? Trigger an automated high-priority alert/ticket (and auto-rollback or hotfix SLA) rather than silently logging it.
- **Common Trap:** Running a 40-minute DAST crawl on every single Git commit.
</details>

<details>
<summary>6. [Intermediate] What is a Security Champions program, and how does it scale AppSec?</summary>

- **Concise Answer (2–5 sentences):** A Security Champions program designates one interested developer within each product squad as the local security point of contact, giving them dedicated training, direct AppSec mentorship, and recognition. Champions help triage scanner alerts, lead lightweight sprint threat models, and spot security issues in peer code reviews—scaling security expertise across dozens of teams without a huge central AppSec headcount.
- **Go Deeper:** Successful programs allocate protected time (e.g., 10% or a few hours per sprint) and hold monthly champion guilds to share lessons learned.
- **Likely Follow-Up:** What is the biggest failure mode of a Security Champions program? Assigning it involuntarily to the most junior engineer with zero time allocation or training.
- **Common Trap:** Treating champions as gatekeepers who are personally blamed if a bug slips through.
</details>

<details>
<summary>7. [Advanced] How does GitOps improve infrastructure security compared to traditional CI push deployments?</summary>

- **Concise Answer (2–5 sentences):** In traditional CI push deployments, the CI server holds powerful cluster-admin credentials to push changes into production, making the CI runner a high-value target. In pull-based GitOps (e.g., ArgoCD/Flux), an agent inside the cluster pulls signed, peer-reviewed manifests from Git; CI never needs direct production cluster credentials, every change has a Git audit trail, and manual drift is automatically detected and reconciled.
- **Go Deeper:** Combining GitOps with signed commits and branch protection ensures no single compromised developer or CI job can silently alter production state without an audited PR.
- **Likely Follow-Up:** What is the new high-value target in GitOps? The Git repository itself (branch protection) and the GitOps controller inside the cluster—both must be tightly locked down.
- **Common Trap:** Calling any `kubectl apply` in Jenkins "GitOps."
</details>

<details>
<summary>8. [Advanced] Developers complain that your new DevSecOps pipeline is blocking releases with false positives. How do you fix this?</summary>

- **Concise Answer (2–5 sentences):** Immediately switch noisy rules from "blocking" to "audit/warn" mode while tuning them, so you stop eroding engineering trust. Review the top 5 noisiest rule IDs, suppress confirmed false positives or add custom sanitisers, and restrict blocking gates strictly to high-confidence Critical/High issues (like verified secrets or reachable Critical CVEs). Track false-positive rate and developer feedback as core AppSec KPIs.
- **Go Deeper:** Provide a fast, self-service or 1-click exception workflow with an expiration date so teams are never deadlocked by a scanner bug during an incident.
- **Likely Follow-Up:** How do you prevent teams from abusing the exception workflow? Require Security/Lead approval on exceptions, auto-expire them after 30–90 days, and review exception trends monthly.
- **Common Trap:** Doubling down and refusing to relax blocking rules, which causes teams to disable the pipeline altogether.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A Terraform PR includes `cidr_blocks = ["0.0.0.0/0"]` on port `22` (SSH) for a production EC2 security group. Where in a DevSecOps workflow should this be caught, and how?
- **Solution:**
  1. **CI Pipeline (IaC Scan):** Checkov/`tfsec` or OPA (`conftest`) scanning the `terraform plan` flags `0.0.0.0/0` on port `22` and blocks the PR merge.
  2. **Runtime Guardrail (CSPM / SCP):** Even if someone bypasses CI, an AWS Config rule or Service Control Policy (SCP) detects/blocks public SSH exposure and recommends SSM Session Manager instead.

**Problem 2:** Classify each check as **PR-Blocking (Fast)** or **Nightly/Async (Deep)**: (a) Secret scan on git diff, (b) Full 1-hour authenticated DAST crawl, (c) Dockerfile running as `USER root` check.
- **Solution:** (a) PR-Blocking (Fast), (b) Nightly/Async (Deep), (c) PR-Blocking (Fast).

## 14. Further Reading
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [Open Policy Agent (OPA) Documentation](https://www.openpolicyagent.org/docs/latest/)
- [NIST SP 800-204D: Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines](https://csrc.nist.gov/publications/detail/sp/800-204d/final)
- [Google Cloud — Shift Left & Paved Roads](https://cloud.google.com/architecture/devops/devops-tech-shifting-left-on-security)

---
**Navigation:** [Previous: Secure Coding Practices](./05-secure-coding-practices.md) | [Module Index](./README.md) | Next: —
