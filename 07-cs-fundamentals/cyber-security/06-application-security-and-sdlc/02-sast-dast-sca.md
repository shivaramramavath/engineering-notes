# SAST, DAST, and SCA

> **Summary:** SAST, DAST, and SCA are complementary automated security testing techniques that inspect source code (white-box), running applications (black-box), and third-party dependencies (supply chain), respectively.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Secure SDLC](./00-secure-sdlc.md) |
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
Modern Application Security (AppSec) relies on three core automated testing pillars (often supplemented by IAST):
1. **SAST (Static Application Security Testing):** White-box analysis of source code, bytecode, or binaries *without executing the program* to find coding flaws (e.g., SQL injection, hardcoded secrets, unsafe deserialisation).
2. **DAST (Dynamic Application Security Testing):** Black-box testing of a *running* application over HTTP/API endpoints to observe runtime behaviour, missing headers, auth misconfigurations, and exploitable injection surfaces.
3. **SCA (Software Composition Analysis):** Inspection of manifest/lockfiles (`package-lock.json`, `pom.xml`, `requirements.txt`) and binaries to identify third-party open-source dependencies with known vulnerabilities (CVEs) or restrictive licences.

## 2. Why It Exists
No single scanner sees the whole picture:
- **SAST** sees your custom source code, but is blind to runtime server misconfigurations (missing TLS, CORS headers) and vulnerabilities buried inside compiled third-party libraries.
- **DAST** sees the live deployed app and its HTTP/infrastructure configuration, but cannot pinpoint the exact line of source code or find vulnerabilities in unreachable/unauthenticated code paths.
- **SCA** catches vulnerable third-party packages (`A03:2025` Software Supply Chain Failures), which often make up 70–90% of a modern application's codebase, yet cannot see bugs in your own custom business logic.

## 3. Intuition & Analogy
Think of inspecting a newly built commercial aircraft:
- **SAST** is X-raying the blueprints and welding seams of the airframe in the factory before the engines are ever turned on.
- **SCA** is checking the serial numbers of every bought-in part (tires, bolts, avionics chips) against manufacturer recall notices.
- **DAST** is putting the assembled plane in a wind tunnel and running stress tests while the engines are running.

## 4. How It Works
Each tool operates at a different point in the CI/CD pipeline and analyses a different artefact.

```mermaid
flowchart LR
    Code["Source Code + Lockfiles"] --> SAST["SAST<br/>(AST & Taint Analysis)"]
    Code --> SCA["SCA<br/>(Dependency Graph vs CVE DB)"]
    Build["Build & Deploy to Staging"] --> DAST["DAST<br/>(HTTP Requests to Live App)"]
    SAST --> Triage["Unified Triage / SARIF"]
    SCA --> Triage
    DAST --> Triage
```

- **SAST Mechanics:** Parses code into an Abstract Syntax Tree (AST) and Control/Data Flow Graph, then runs **taint analysis**—tracking whether untrusted *sources* (e.g., `req.query.id`) reach dangerous *sinks* (e.g., `db.execute(...)`) without passing through a recognised *sanitiser* or parameterised API.
- **SCA Mechanics:** Parses dependency lockfiles, builds a direct + transitive dependency tree, and matches package names/versions against vulnerability databases (NVD, GitHub Advisory Database, OSV) and licence registries.
- **DAST Mechanics:** Crawls endpoints (or ingests an OpenAPI/Swagger spec), sends crafted benign/probing payloads, and inspects HTTP status codes, headers, timing, and response bodies for anomalies.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Taint Analysis** | Data-flow tracking from untrusted input (**source**) to sensitive operation (**sink**) checking for **sanitisation**. |
| **False Positive** | A scanner alert flagging safe code as vulnerable, wasting developer time. |
| **False Negative** | A real vulnerability that a scanner fails to detect. |
| **Transitive Dependency** | An indirect library pulled in by one of your direct dependencies (e.g., A depends on B, B depends on C). |
| **IAST (Interactive AST)** | Runtime instrumentation agent inside the app that combines SAST code visibility with DAST HTTP traffic awareness. |
| **SARIF** | Static Analysis Results Interchange Format; a standard JSON schema for unifying scanner outputs. |

## 6. Worked Example / Numerical
**Scenario:** A Node.js service has **40 direct dependencies** and **360 transitive dependencies** (400 total packages). An SCA scan flags **25 CVEs**:
- 15 Low, 6 Medium, 3 High, 1 Critical.
- Manual/reachability triage shows:
  - 2 of the High CVEs are in `devDependencies` (test runner only, never deployed to production).
  - The 1 Critical CVE is in a transitive XML parser that is **reachable** from an unauthenticated `/upload` endpoint.

**Prioritisation Calculation (Risk-Based Triage):**
Instead of blindly fixing 25 CVEs in alphabetical order, the team computes effective priority:
- **Immediate Block (P0):** 1 Critical reachable in prod (`cvss >= 9.0` + reachable).
- **Next Sprint (P1):** 1 High reachable in prod.
- **Scheduled Maintenance (P2):** 6 Medium in prod.
- **De-prioritised / Dev-only (P3):** 2 High + 15 Low in test-only `devDependencies`.

By filtering reachability and runtime scope (`prod` vs `dev`), immediate emergency work drops from **25 tickets to 1**.

## 7. Advantages, Disadvantages & Trade-Offs
| Tool | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **SAST** | Runs early (IDE/PR); pinpoints exact file and line number; no running app needed. | High false-positive rate if untuned; misses runtime/config bugs and business logic. |
| **DAST** | Language-agnostic; tests real deployed configs (TLS, headers, auth); low false positives for confirmed findings. | Slow; runs late (needs staging environment); struggles with complex auth flows and SPAs without configuration. |
| **SCA** | Fast; catches known CVEs (`A03:2025`) and licence risks across transitive trees. | Cannot find bugs in first-party code; generates alert fatigue if reachability isn't considered. |

## 8. Comparison Table
| Dimension | SAST | DAST | SCA | IAST |
| :--- | :--- | :--- | :--- | :--- |
| **Testing Type** | White-box (static) | Black-box (dynamic) | Dependency/manifest | Grey-box (instrumented) |
| **Requires Running App?** | No | Yes | No | Yes |
| **Primary Target** | First-party source code | Live HTTP/API endpoints | Open-source packages | Live app + code paths |
| **Language Dependent?** | Yes | No | Mostly (ecosystem lockfiles) | Yes (agent per runtime) |
| **Typical CI Stage** | IDE / Pull Request | Staging / Pre-prod | Pull Request / Build | QA / Integration tests |
| **Pinpoints Line of Code?** | Yes | No (endpoint only) | Yes (package/lockfile) | Yes |

## 9. Real-World Usage
- **Pull Request Fast Loop:** Lightweight SAST (e.g., Semgrep) and SCA (e.g., Dependabot, Trivy, Snyk) run on every PR in under 2 minutes, commenting directly on changed lines.
- **Nightly / Staging Loop:** Full DAST scans (e.g., OWASP ZAP) run against a staging environment seeded with an OpenAPI specification and test credentials.
- **Reachability-Aware SCA:** Modern SCA platforms analyse call graphs to confirm whether a vulnerable function in a transitive dependency is actually invoked by your application.

## 10. Common Misconceptions
- **"SAST replaces DAST (or vice versa)."** They find mostly non-overlapping bug classes; SAST finds code-level taint flows, while DAST finds runtime/deployment misconfigurations.
- **"Zero SCA alerts means zero third-party risk."** SCA only knows about *disclosed* CVEs; zero-days or newly published malicious packages (typosquatting) may not have CVEs yet.
- **"Every CVE in `package-lock.json` is exploitable."** Many CVEs live in unused functions or `devDependencies` that never ship to production.

## 11. Quick Revision
- **SAST** = white-box source code analysis (source -> sink taint tracking) before execution.
- **DAST** = black-box testing of a running app over HTTP/APIs (language-agnostic).
- **SCA** = auditing direct and transitive open-source dependencies for CVEs and licences.
- **IAST** = grey-box runtime instrumentation combining code-line precision with live traffic.
- Always pair **reachability** and **environment scope** (`prod` vs `dev`) with SCA alerts to avoid alert fatigue.
- **1-Minute Spoken Interview Answer:** "SAST, DAST, and SCA cover three different layers of application security. SAST is white-box testing on source code before execution—it uses taint analysis to trace untrusted inputs to dangerous sinks and pinpoints exact line numbers in pull requests. DAST is black-box testing against a running staging app; it is language-agnostic and catches runtime issues like missing security headers or auth misconfigurations. SCA inspects dependency lockfiles to flag third-party packages with known CVEs or licence risks. Together, they cover custom code, runtime configuration, and supply-chain dependencies."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between SAST and DAST?</summary>

- **Concise Answer (2–5 sentences):** SAST (Static Application Security Testing) analyses source code or binaries without running the application, making it white-box and able to pinpoint exact file and line numbers early in CI. DAST (Dynamic Application Security Testing) tests a running application from the outside over HTTP/APIs, making it black-box and language-agnostic, ideal for catching runtime and configuration flaws.
- **Go Deeper:** Because SAST runs on code, it can check dead or hard-to-reach branches, whereas DAST can only test endpoints it can reach and authenticate to.
- **Likely Follow-Up:** Which one catches missing HSTS or CORS misconfigurations? DAST, because HTTP response headers are produced by the running web server/proxy, not usually visible in application source code.
- **Common Trap:** Saying SAST is "better" than DAST; they are complementary and catch different classes of issues.
</details>

<details>
<summary>2. [Basic] Why is SCA essential even if you already run SAST on your repository?</summary>

- **Concise Answer (2–5 sentences):** SAST typically scans only your first-party source code and ignores `node_modules` or external package caches for performance. Because modern applications rely heavily on direct and transitive open-source libraries, most known CVEs live in third-party code. SCA specifically inspects lockfiles and manifests to identify vulnerable or unmaintained dependencies (`A03:2025`).
- **Go Deeper:** SCA also checks open-source licence compliance (e.g., flagging GPL dependencies in proprietary commercial software), which SAST does not evaluate.
- **Likely Follow-Up:** Why scan lockfiles (`package-lock.json`) instead of just `package.json`? `package.json` only lists direct dependencies with version ranges, whereas the lockfile pins exact resolved versions of all transitive dependencies.
- **Common Trap:** Assuming SAST tools automatically audit every third-party library you import.
</details>

<details>
<summary>3. [Intermediate] Explain how SAST taint analysis works using "sources," "sinks," and "sanitisers."</summary>

- **Concise Answer (2–5 sentences):** Taint analysis tracks untrusted user data (**sources**, like `req.body` or URL parameters) through variable assignments and function calls to see if it reaches a sensitive operation (**sink**, like `sql.query()` or `exec()`). If the data passes through a recognised **sanitiser** or safe API (such as a parameterised query) along the way, the path is marked safe; otherwise, SAST raises an alert.
- **Go Deeper:** False positives often occur when a team uses a custom validation helper that the SAST engine doesn't recognise as a sanitiser. False negatives occur when taint flows across asynchronous queues, reflection, or microservice boundaries that intra-procedural analysis cannot follow.
- **Likely Follow-Up:** How do you fix a false positive from a custom sanitiser? Configure a custom rule/annotation telling the SAST tool that your helper neutralises that specific taint class.
- **Common Trap:** Confusing pattern-matching regex linters with full data-flow taint analysis.
</details>

<details>
<summary>4. [Intermediate] What is IAST, and how does it bridge SAST and DAST?</summary>

- **Concise Answer (2–5 sentences):** IAST (Interactive Application Security Testing) places an instrumentation agent inside the running application (similar to APM agents) while functional or automated API tests exercise the app. It observes real HTTP inputs entering the app and watches the exact code execution and data flow inside memory. This gives the line-of-code precision of SAST with the low false-positive rate of DAST.
- **Go Deeper:** IAST only reports vulnerabilities along code paths that your test suite actually executes—so strong integration test coverage is a prerequisite.
- **Likely Follow-Up:** When is IAST hard to adopt? In serverless/short-lived functions or polyglot environments where maintaining language-specific runtime agents adds operational overhead.
- **Common Trap:** Confusing IAST (testing/QA instrumentation) with RASP (Runtime Application Self-Protection, which blocks attacks in production).
</details>

<details>
<summary>5. [Intermediate] Your SCA tool reports 120 CVEs in a new microservice. How do you triage them?</summary>

- **Concise Answer (2–5 sentences):** First, filter out `devDependencies` or build-only tools that never ship to production. Second, prioritise by **EPSS/exploitability** and **reachability**—whether the vulnerable function is actually called by your code and exposed to untrusted input. Third, upgrade the top-level direct dependencies (which often resolves dozens of transitive CVEs at once) and schedule the remainder by severity SLA.
- **Go Deeper:** Check if the CVE is in a feature you don't use (e.g., an image codec you disabled) or mitigated by network controls. Document non-reachable CVEs with VEX (Vulnerability Exploitability eXchange) statements if required for audits.
- **Likely Follow-Up:** What is EPSS? The Exploit Prediction Scoring System, which estimates the probability that a CVE will be exploited in the wild in the next 30 days, complementing static CVSS severity.
- **Common Trap:** Trying to upgrade 120 transitive packages individually by hand instead of updating the direct parent dependencies.
</details>

<details>
<summary>6. [Intermediate] Why is DAST often difficult to run effectively on modern Single Page Applications (SPAs) and authenticated APIs?</summary>

- **Concise Answer (2–5 sentences):** Traditional DAST crawlers follow static HTML links, which fails on SPAs that render routes via JavaScript, and they fail to reach protected endpoints if they cannot handle modern OAuth/OIDC/MFA login flows. To make DAST effective, teams feed it an OpenAPI/GraphQL specification or Postman collection and provide a dedicated, non-MFA test service account or scripted auth token.
- **Go Deeper:** Running DAST against production is risky because active fuzzing payloads can corrupt data or trigger outages; DAST belongs in an isolated staging environment with synthetic data.
- **Likely Follow-Up:** How do you keep DAST fast enough for CI/CD? Run quick smoke/API-spec scans on PRs to ephemeral preview environments, and run deep full-crawl scans nightly.
- **Common Trap:** Pointing a DAST scanner at a login page without credentials and concluding the app is secure because it found zero bugs.
</details>

<details>
<summary>7. [Advanced] Can SAST detect cross-service vulnerabilities in a microservice architecture? Why or why not?</summary>

- **Concise Answer (2–5 sentences):** Standard SAST cannot easily trace taint across separate repositories or network boundaries because each service is scanned in isolation. If Service A accepts untrusted input and forwards it via Kafka or gRPC to Service B, which then passes it to a SQL sink, Service A's SAST sees no sink and Service B's SAST sees an internal message as a trusted source.
- **Go Deeper:** Mitigating this requires treating internal message payloads as untrusted at every service boundary (Zero Trust validation) and using contract-based DAST/integration tests across the composed system.
- **Likely Follow-Up:** How would you configure SAST in Service B to catch this? Mark Kafka/gRPC message deserialisers as taint **sources** in Service B's SAST ruleset.
- **Common Trap:** Assuming internal service boundaries automatically sanitise data.
</details>

<details>
<summary>8. [Advanced] How do you measure whether your SAST/SCA program is actually improving security rather than just creating noise?</summary>

- **Concise Answer (2–5 sentences):** Track outcome metrics rather than raw alert counts: Mean Time to Remediate (MTTR) for Critical/High findings, false-positive rate (percentage of alerts dismissed as invalid), fix rate inside PRs vs. post-merge, and vulnerability density per thousand lines of code over time. High dismissal rates signal rulesets that need tuning.
- **Go Deeper:** Pairing SAST/SCA findings with SARIF in a central AppSec posture dashboard lets you deduplicate alerts across tools and measure true remediation velocity.
- **Likely Follow-Up:** What is a healthy target for blocking PR checks? Under 2–5 minutes execution time and a very low false-positive rate (<5–10%) on blocking rules.
- **Common Trap:** Measuring success by "total number of vulnerabilities found" (which rewards noisy tools).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Which tool (SAST, DAST, or SCA) is the best primary detector for each issue?
1. A developer uses `eval(userInput)` in a Python Flask route.
2. Production Nginx returns `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`.
3. `pom.xml` pulls in `log4j-core:2.14.1`.
- **Solution:**
  1. **SAST** (source-to-sink code flaw in first-party Python).
  2. **DAST** (runtime HTTP header misconfiguration on the live server).
  3. **SCA** (known CVE in a third-party dependency).

**Problem 2:** A DAST scan takes 4 hours to crawl your staging site, so developers disabled it in CI. Propose a two-tier architecture to restore coverage without blocking PRs.
- **Solution:**
  - **Tier 1 (PR / Ephemeral Staging, <5 min):** Run targeted API-only DAST using the OpenAPI spec against changed endpoints with high-confidence rules.
  - **Tier 2 (Nightly Staging, async):** Run the full authenticated crawler + deep fuzzing suite overnight, routing confirmed High/Critical findings to the team's issue tracker.

## 14. Further Reading
- [OWASP Source Code Analysis Tools](https://owasp.org/www-community/Source_Code_Analysis_Tools)
- [OWASP Vulnerability Scanning Tools (DAST)](https://owasp.org/www-community/Vulnerability_Scanning_Tools)
- [OWASP Dependency-Check / SCA](https://owasp.org/www-project-dependency-check/)
- [OASIS SARIF Specification](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)

---
**Navigation:** [Previous: Threat Modelling & STRIDE](./01-threat-modelling-stride.md) | [Module Index](./README.md) | [Next: Secrets Management](./03-secrets-management.md)
