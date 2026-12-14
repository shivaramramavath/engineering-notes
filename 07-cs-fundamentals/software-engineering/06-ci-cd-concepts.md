# CI/CD Concepts (Continuous Integration, Delivery, and Deployment)

> **Summary:** CI/CD automates building, testing, and releasing software—Continuous Integration merges and verifies code frequently, Continuous Delivery keeps artifacts release-ready, and Continuous Deployment ships passing changes to production automatically.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Intermediate |
| **Prerequisites** | [04 — Software Testing Levels & Techniques](./04-software-testing-levels-and-techniques.md), [05 — Version Control Concepts](./05-version-control-concepts.md) |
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
**CI/CD** is a set of engineering practices and automated pipelines that eliminate manual, error-prone release steps:
- **Continuous Integration (CI):** Developers integrate code into the shared mainline (`main`) frequently (at least daily); every push triggers an automated build, lint, static analysis, and test suite.
- **Continuous Delivery (CD):** Extends CI by automatically packaging versioned artifacts and deploying them to staging/pre-prod so **production is always in a deployable state**—requiring only a manual business approval click to release.
- **Continuous Deployment (CD):** Removes the manual gate; every change that passes all automated pipeline stages is deployed directly to production.

## 2. Why It Exists
Before CI/CD, teams suffered from **"Integration Hell"**:
1. Developers worked on isolated branches for weeks, then spent days resolving massive merge conflicts before release.
2. Manual deployments ("SSH into server, copy JAR, restart") caused configuration drift ("works on my machine") and midnight outages.
3. Big-bang monthly releases bundled hundreds of changes, making it nearly impossible to tell which commit broke production.

CI/CD shrinks batch sizes so every release is small, boring, and easily reversible.

## 3. Intuition & Analogy
Think of a **modern automotive assembly line**:
- **CI** is the automated robotic inspection at every station: if a weld is misaligned, the line stops immediately (fail fast) while the problem is fresh.
- **Continuous Delivery** means finished, inspected cars sit on the ready lot—a manager just signs the dispatch sheet to ship them.
- **Continuous Deployment** means inspected cars drive straight onto the delivery truck automatically without waiting for a weekly sign-off meeting.

## 4. How It Works
```mermaid
flowchart LR
    C["Commit / PR"] --> B["Build & Lint"]
    B --> UT["Unit & Integration Tests"]
    UT --> SEC["SAST / Dependency Scan"]
    SEC --> ART["Build Immutable Artifact (Docker/Pkg)"]
    ART --> STG["Deploy to Staging + Smoke/E2E"]
    STG -->|Manual Gate: Delivery| PROD["Production Rollout (Blue-Green / Canary)"]
    STG -->|Auto: Deployment| PROD
```

### Progressive Deployment Strategies
1. **Rolling Update:** Replaces instances in batches; low extra cost, but old and new versions run concurrently (requires backward-compatible schemas).
2. **Blue-Green Deployment:** Two identical environments (Blue = live, Green = new). Smoke-test Green, then flip the load balancer; instant rollback by flipping back.
3. **Canary Release:** Route 1% -> 10% -> 50% -> 100% of live traffic to the new version while watching error rates and latency; auto-rollback if SLOs degrade.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Pipeline** | Directed graph of automated stages (build, test, scan, package, deploy) triggered by repo events. |
| **Immutable Artifact** | Build-once binary/container image promoted across environments (`dev -> staging -> prod`) without rebuilding. |
| **Feature Flag (Toggle)** | Runtime configuration switch decoupling *code deployment* from *feature release*. |
| **Blue-Green Deployment** | Zero-downtime strategy running two full production environments and switching traffic atomically. |
| **Canary Deployment** | Gradual traffic shift to a new version for a small user subset to limit blast radius. |
| **DORA Metrics** | Four empirical delivery KPIs: Deployment Frequency, Lead Time for Changes, Change Failure Rate, MTTR. |
| **Roll-Forward vs. Rollback** | Reverting to the previous known-good artifact (rollback) vs. shipping a quick fix commit (roll-forward). |

## 6. Worked Example / Numerical
**Evaluating Pipeline Health with DORA Metrics & Batch Size**
Compare two teams over a 30-day month:
- **Team Legacy (Monthly Release):**
  - 1 deployment/month, bundling **120 commits**.
  - When a bug hits production, engineers must bisect 120 commits; **MTTR = 6 hours**.
  - **Change Failure Rate (CFR)** = 1 failed release / 1 deploy = **100%** of releases needed hotfixes.
- **Team CI/CD (Trunk-Based + Canary):**
  - 60 deployments/month (~2/day), averaging **2 commits/deploy**.
  - **Lead Time for Changes** = ~45 minutes (PR review + 12-min CI pipeline + canary).
  - 2 deploys trigger automatic canary rollback; **CFR = $2 / 60 = 3.3\%$**, **MTTR = 4 minutes** (instant traffic shift back to stable version).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Faster time-to-market, smaller blast radius, reproducible builds, lower developer stress during releases.
- **Disadvantages / Costs:** Upfront investment in test automation, flaky tests block everyone, requires disciplined backward-compatible DB migrations (expand-and-contract).
- **Delivery vs. Deployment Trade-Off:** Regulated industries (banking, healthcare) or mobile apps (App Store review) often stop at **Continuous Delivery** for compliance/audit sign-off, while SaaS APIs use **Continuous Deployment**.

## 8. Comparison Table
| Deployment Strategy | Downtime | Extra Infra Cost | Rollback Speed | Blast Radius Control |
| :--- | :--- | :--- | :--- | :--- |
| **Recreate (Stop & Start)** | Yes | 0% | Slow (redeploy) | Poor (100% impact) |
| **Rolling Update** | Zero | ~10–25% | Moderate | Moderate (per batch) |
| **Blue-Green** | Zero | **100% (2x env)** | **Instant (LB flip)** | Binary (0% or 100%) |
| **Canary** | Zero | ~5–20% | **Instant (drain %)** | **Best (1% -> 5% -> 100%)** |

## 9. Real-World Usage
- **GitHub Actions / GitLab CI / Jenkins:** Run containerized build/test stages on every PR. For practical Docker/CI tooling, see `../../04-devops/docker/`.
- **Expand-and-Contract DB Migrations:** To deploy zero-downtime code safely, never rename/drop a column in one step—first *expand* (add new column, dual-write), deploy new code, backfill, then *contract* (drop old column later).

## 10. Common Misconceptions
1. **"Continuous Delivery and Continuous Deployment are the same."** — Continuous *Delivery* means always *ready* to deploy (manual approval gate); Continuous *Deployment* means every green build *automatically* goes to production.
2. **"We have a Jenkins server, so we do CI."** — Running builds once a night on long-lived feature branches is *not* CI; true CI requires frequent integration to `main` and fixing broken builds immediately.
3. **"Canary deployments replace automated tests."** — Canary reduces blast radius in production, but shipping untested code still harms real users in the 1% canary group.

## 11. Quick Revision
- **CI:** Frequent merges to `main` + automated build/test on every commit.
- **Continuous Delivery:** Automated packaging & staging; manual click to prod.
- **Continuous Deployment:** Zero manual gate; passing builds auto-ship to prod.
- **Build Once, Deploy Everywhere:** Promote the exact same immutable artifact/Docker digest across `staging` and `prod`.
- **Rollout strategies:** Rolling, Blue-Green (instant LB switch, 2x cost), Canary (progressive % traffic + SLO monitoring).
- **DORA Metrics:** Deployment Frequency, Lead Time for Changes, Change Failure Rate, Mean Time to Recovery (MTTR).
- **1-Minute Spoken Interview Answer:** "CI/CD automates how code moves from commit to production. Continuous Integration means developers merge to main frequently and every commit triggers automated builds, lints, and tests to catch integration bugs early. Continuous Delivery keeps the tested artifact always ready for production behind a manual approval gate, while Continuous Deployment ships every passing build automatically. In production, teams minimize blast radius using immutable artifacts, feature flags, and progressive rollouts like Blue-Green or Canary deployments, measuring effectiveness with the four DORA metrics."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the exact difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?</summary>

- **Concise Answer (2–5 sentences):** **Continuous Integration** automates merging, building, and testing code frequently on the shared mainline. **Continuous Delivery** extends CI by automatically packaging and deploying to staging so production can be released at any time with a manual approval step. **Continuous Deployment** removes that manual gate, automatically pushing every change that passes the pipeline straight to production.
- **Go Deeper:** You cannot achieve Continuous Deployment safely without mature Continuous Integration, automated E2E/smoke tests, and production observability.
- **Likely Follow-Up:** *When is Continuous Delivery preferred over Continuous Deployment?* When business timing (marketing launches) or regulatory sign-off requires human approval.
- **Common Trap:** Using "CD" without clarifying whether you mean Delivery or Deployment.
</details>

<details>
<summary>2. [Basic] Why should a CI/CD pipeline "build once, deploy everywhere" instead of rebuilding for staging and production?</summary>

- **Concise Answer (2–5 sentences):** Rebuilding from source for each environment risks pulling updated dependencies or subtle compiler/environment differences, meaning the binary you tested in staging is not the exact binary running in production. Building an immutable artifact (like a Docker image tagged by Git SHA/digest) once and injecting environment-specific config at runtime guarantees parity.
- **Go Deeper:** This aligns with the **12-Factor App** methodology (strictly separate build, release, and run stages; store config in the environment).
- **Likely Follow-Up:** *How do you handle different API keys or DB URLs across environments?* Inject them via environment variables or secret managers (Vault, AWS Secrets Manager) at deploy time, never baked into the image.
- **Common Trap:** Baking `prod.env` or running `npm install` separately on the production server.
</details>

<details>
<summary>3. [Basic] Compare Blue-Green and Canary deployments.</summary>

- **Concise Answer (2–5 sentences):** **Blue-Green** maintains two full production environments; you deploy and test on the idle environment (Green), then switch 100% of traffic over atomically—giving instant rollback at the cost of 2x infrastructure. **Canary** routes a small percentage of live traffic (e.g., 1%–5%) to the new version first, monitoring error rates and latency before ramping up, minimizing user blast radius without needing double capacity.
- **Go Deeper:** Blue-Green can still fail catastrophically at 100% load if Green wasn't warmed up or hits a scale-only bug; Canary catches load-sensitive issues gradually.
- **Likely Follow-Up:** *What makes database migrations tricky in both?* Both old and new application versions may talk to the same database simultaneously during transition or rollback.
- **Common Trap:** Claiming Blue-Green has zero infrastructure cost overhead.
</details>

<details>
<summary>4. [Intermediate] What are the four DORA metrics and why are they measured together?</summary>

- **Concise Answer (2–5 sentences):** The four DORA metrics are **Deployment Frequency** and **Lead Time for Changes** (measuring *velocity*), alongside **Change Failure Rate** and **Mean Time to Recovery / MTTR** (measuring *stability*). They are measured together because velocity without stability causes outages, while stability via 6-month release freezes kills business agility—elite teams achieve both.
- **Go Deeper:** DORA research showed that speed and stability are *not* a zero-sum trade-off; smaller batches improve both simultaneously.
- **Likely Follow-Up:** *Which metric matters most if you're optimizing an incident-heavy system?* MTTR and Change Failure Rate—add automated rollbacks, feature flags, and better test gates before pushing deploy frequency higher.
- **Common Trap:** Optimizing Deployment Frequency alone by splitting trivial commits without tracking Change Failure Rate.
</details>

<details>
<summary>5. [Intermediate] How do you handle database schema changes in a zero-downtime CI/CD pipeline?</summary>

- **Concise Answer (2–5 sentences):** Use the **Expand-and-Contract** pattern across multiple small deployments so old and new code versions stay compatible with the schema simultaneously. First, *expand* the schema (add nullable column/new table) and deploy code that writes to both old and new formats. Next, backfill historical rows. Finally, *contract* by deploying code that reads only the new column and dropping the old column in a later release.
- **Go Deeper:** Never run destructive `DROP COLUMN` or `ALTER TABLE ... RENAME` in the same deploy as the code change, because rolling updates or rollbacks will crash against missing columns.
- **Likely Follow-Up:** *What about long-running table locks during `ALTER TABLE`?* Use online schema migration tools (e.g., `gh-ost`, `pt-online-schema-change`, or PostgreSQL `CREATE INDEX CONCURRENTLY`).
- **Common Trap:** Running `ALTER TABLE` and new app code in one atomic script assuming zero-downtime rollback is still possible.
</details>

<details>
<summary>6. [Intermediate] How do Feature Flags complement CI/CD?</summary>

- **Concise Answer (2–5 sentences):** Feature flags decouple **deployment** (putting code onto production servers) from **release** (exposing a feature to users). Engineers can merge unfinished work behind a disabled flag into `main` daily—practicing true CI without long-lived branches—and later enable the feature for internal staff, 5% of users, or everyone, with an instant kill-switch if metrics degrade.
- **Go Deeper:** Feature flags accrue technical debt if never cleaned up; treat flags as temporary and schedule flag-removal tickets once 100% rolled out.
- **Likely Follow-Up:** *What is the difference between a release toggle and an ops/kill-switch toggle?* Release toggles hide unfinished features; ops toggles shed non-critical load (e.g., disabling expensive recommendations during traffic spikes).
- **Common Trap:** Leaving hundreds of stale `if (flag_2022_v1)` branches in code forever.
</details>

<details>
<summary>7. [Advanced] Your CI pipeline takes 45 minutes per PR, frustrating developers. How do you optimize it without sacrificing safety?</summary>

- **Concise Answer (2–5 sentences):** Profile the pipeline to find the bottleneck, then: (1) run independent jobs (lint, unit tests, SAST, build) in **parallel**, (2) cache dependencies and Docker layers, (3) **shard** slow test suites across multiple runners, and (4) adopt a **tiered pipeline**—fast <5-minute checks on every push, while heavy E2E/load suites run pre-merge or post-merge with auto-revert.
- **Go Deeper:** Selective test execution (running only tests affected by changed packages in a monorepo, e.g., Bazel/Turborepo) also cuts redundant work dramatically.
- **Likely Follow-Up:** *What is the risk of skipping tests on PRs and only running them nightly?* Broken `main` builds block other developers and make blaming the culprit harder.
- **Common Trap:** Deleting integration tests just to make CI faster.
</details>

<details>
<summary>8. [Advanced] How do you secure a CI/CD pipeline against supply-chain attacks?</summary>

- **Concise Answer (2–5 sentences):** Treat CI/CD as critical production infrastructure: require signed commits and protected `main` branches with mandatory code reviews; pin third-party pipeline actions/plugins to immutable commit SHAs rather than mutable tags; use short-lived OIDC tokens instead of static cloud keys; run SCA/SAST scans and generate SBOMs; and sign container images (e.g., Cosign) verified at deploy time.
- **Go Deeper:** Isolate untrusted PRs (like forks) from production secrets so a malicious PR cannot exfiltrate deployment credentials.
- **Likely Follow-Up:** *Why pin CI actions to a SHA instead of `@v2`?* A compromised upstream maintainer could move the `@v2` tag to malicious code, whereas a SHA hash is immutable.
- **Common Trap:** Storing long-lived AWS admin keys in plain repo variables accessible to any PR workflow.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A team wants to rename `user.full_name` to `user.display_name` in PostgreSQL with zero downtime and safe rollback during a Rolling Update. List the 4 sequential deployment steps.
- **Solution:**
  1. **Expand:** Migration adds nullable `display_name`; app v2 writes to both `full_name` and `display_name`, reads `display_name ?? full_name`.
  2. **Backfill:** Run batch job copying `full_name` -> `display_name` for existing rows.
  3. **Switch Reads:** Deploy app v3 reading/writing only `display_name` (keep `full_name` untouched for one release window).
  4. **Contract:** Drop `full_name` column once v2 is fully retired.

**Problem 2:** A canary deployment shifts 5% of traffic to `v2.1`. Baseline `v2.0` error rate is 0.2% and p99 latency is 180 ms. After 10 minutes, `v2.1` shows 1.8% error rate and 450 ms p99. What should the pipeline do?
- **Solution:** Trigger **automated canary rollback**: drain traffic from `v2.1` back to 0%, halt promotion, alert the author with logs/traces, and keep `v2.0` serving 100%.

## 14. Further Reading
- [Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [DORA — DevOps Research and Assessment](https://dora.dev/)
- [The Twelve-Factor App](https://12factor.net/)

---
**Navigation:** [Previous: Version Control Concepts](./05-version-control-concepts.md) | [Module Index](./README.md) | [Next: Estimation & Project Management](./07-estimation-and-project-management.md)
