# Software Supply Chain Security

> **Summary:** Software supply chain security protects every component, dependency, build pipeline, and distribution channel used to produce and deliver software—addressing OWASP Top 10:2025 `A03:2025` (Software Supply Chain Failures) through SBOMs, SLSA provenance, and dependency hygiene.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [SAST, DAST, and SCA](./02-sast-dast-sca.md), [Digital Signatures](../01-cryptography/05-digital-signatures.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Software supply chain security** is the practice of verifying the integrity, authenticity, and trustworthiness of everything that goes into building and shipping software: third-party open-source packages, base container images, CI/CD runners, build plugins, and artefact registries.

In **OWASP Top 10:2025**, **`A03:2025` (Software Supply Chain Failures)** was elevated as a dedicated top-tier category (expanding beyond the 2021 "Vulnerable and Outdated Components" focus) to capture compromised dependencies, build-pipeline tampering, and unverified software updates.

## 2. Why It Exists
Attackers increasingly target upstream suppliers and build systems because a single compromise scales to thousands of downstream victims:
- **Dependency Confusion & Typosquatting:** Attackers publish malicious packages with names similar to popular libraries (`reqeusts`) or matching internal private package names on public registries.
- **Compromised Maintainer Accounts / Protestware:** Legitimate open-source packages can be hijacked if maintainers lack MFA.
- **CI/CD Build Compromise:** Even if source code in Git is clean, a compromised build server can inject malicious code into the compiled binary before signing (e.g., the SolarWinds-style build-system attack pattern).

## 3. Intuition & Analogy
Imagine a restaurant serving organic salads. Even if your own kitchen is spotless (clean first-party code), you can still poison customers if:
1. A farm ships contaminated lettuce (**compromised dependency**),
2. Someone swaps the delivery crate in the back alley (**tampered CI/CD artefact**), or
3. You have no ingredient list (**no SBOM**) when a regional recall is announced—leaving you unable to tell which dishes are affected.

Supply chain security requires inspecting ingredients, sealing delivery crates with tamper-evident provenance (**SLSA**), and keeping a complete ingredient manifest (**SBOM**).

## 4. How It Works
Supply chain defences secure three stages: **Source & Dependencies**, **Build Pipeline (SLSA)**, and **Artefact Verification (SBOM + Signatures)**.

```mermaid
flowchart LR
    Src["Source Repo<br/>(Signed Commits, Branch Rules)"] --> Build["Isolated CI Builder<br/>(Pinned Actions & Lockfiles)"]
    Deps["Pinned Dependencies<br/>(Hash Verified + Private Registry)"] --> Build
    Build --> Art["Signed Artefact +<br/>SLSA Provenance + SBOM"]
    Art --> Verify["Admission Controller / Deploy<br/>(Verify Signature & Policy)"]
    Verify --> Prod["Production"]
```

Core pillars:
1. **Dependency Pinning & Integrity:** Lockfiles (`package-lock.json`, `go.sum`) with cryptographic hashes prevent silent substitution; private proxy registries (scoped namespaces) block dependency confusion.
2. **SLSA (Supply-chain Levels for Software Artifacts):** A framework (Levels 1–3) ensuring builds run on **ephemeral, isolated, scripted** CI platforms that emit **unforgeable signed provenance**—proving *which* source commit and build script produced the binary.
3. **SBOM (Software Bill of Materials):** A machine-readable inventory (**CycloneDX** or **SPDX**) of every component, version, and hash inside a build.
4. **Artefact Signing & Verification:** Tools like **Sigstore (`cosign`)** sign container images and binaries using keyless OIDC or KMS keys; Kubernetes admission controllers (e.g., Kyverno, OPA) block unsigned images from running.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`A03:2025` Software Supply Chain Failures** | OWASP Top 10:2025 category covering vulnerable components, compromised packages, and tampered CI/CD build/distribution pipelines. |
| **SBOM** | Software Bill of Materials; a structured inventory of all software components and dependencies (formats: CycloneDX, SPDX). |
| **SLSA** | Supply-chain Levels for Software Artifacts; a security framework for build integrity and verifiable provenance. |
| **Dependency Confusion** | An attack where a build tool pulls a malicious public package instead of an identically named private internal package. |
| **Typosquatting** | Publishing a malicious package with a misspelled name of a popular library to catch developer typos. |
| **Sigstore / `cosign`** | An open-source standard and toolset for signing, verifying, and logging software artefacts in a transparency log (Rekor). |

## 6. Worked Example / Numerical
**Scenario:** Assessing blast-radius response time with vs. without an SBOM when a Critical zero-day (like Log4Shell) is disclosed in `lib-xml-parser:2.3.0`.

Suppose an enterprise runs **250 microservices** across 4 languages:
- **Without SBOMs:** Security must ask 40 teams to clone 250 repos, resolve dependency trees (which may have drifted since the last build), and report back. At ~20 minutes per repo across teams, initial inventory takes **~83 engineering hours** (often 2–3 days elapsed) and misses archived or vendor containers.
- **With Build-Time SBOMs (CycloneDX stored in a central registry):** Security runs a single query across 250 indexed SBOMs for `pkg:maven/org.example/lib-xml-parser@2.3.0`. Inventory completes in **< 5 seconds**, immediately identifying the exact **14 affected services** so patching begins immediately.

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Strict Dependency Pinning (SHA/Hash)** | Prevents silent upstream tampering and non-reproducible builds. | Requires automated bots (Renovate/Dependabot) to keep packages patched; otherwise teams fall behind on security fixes. |
| **SLSA Level 3 Isolated Builds** | Protects against build-server tampering and forged provenance. | Higher CI complexity; requires hosted/ephemeral runners and keyless/HSM signing. |
| **SBOM Generation** | Instant vulnerability impact analysis (`A03:2025`); regulatory compliance. | Needs a central store/query index; raw SBOMs don't show *exploitability* (pair with VEX). |

## 8. Comparison Table
| Standard / Format | Purpose | Key Formats / Levels | Primary Question Answered |
| :--- | :--- | :--- | :--- |
| **SBOM (CycloneDX / SPDX)** | Component inventory | JSON / XML / Tag-Value | *"What ingredients are inside this software?"* |
| **VEX (Vulnerability Exploitability eXchange)** | Exploitability status | OpenVEX / CycloneDX VEX | *"Is this CVE actually exploitable in our product?"* |
| **SLSA** | Build & provenance integrity | Build Levels 1, 2, 3 | *"Was this binary built from the exact source commit on a trusted runner?"* |
| **Sigstore (`cosign`)** | Cryptographic signing & transparency | OIDC + Rekor log | *"Who signed this artefact and has it been tampered with?"* |

## 9. Real-World Usage
- **GitHub Actions Hardening:** Pinning third-party actions by full **40-character commit SHA** (`uses: actions/checkout@<sha>`) rather than mutable tags (`@v4`), because tags can be force-pushed if an action maintainer's account is compromised.
- **Kubernetes Admission Control:** Production clusters reject any container image lacking a valid `cosign` signature and SLSA provenance attestation from the company's CI system.
- **Private Registry Proxies:** Package managers (npm, PyPI, Maven) point exclusively to an internal Artifactory/Nexus proxy that caches vetted public packages and blocks external fallback for `@internal/*` scopes.

## 10. Common Misconceptions
- **"Generating an SBOM makes our software secure."** An SBOM is an *ingredient list*, not a shield; it only helps if you continuously scan it against CVE feeds and patch vulnerable components.
- **"Pinning a GitHub Action to `@v4` is immutable."** Git tags are mutable—an attacker who compromises an upstream repo can move `v4` to a malicious commit. Only full commit SHAs are immutable.
- **"Private packages are safe from public registries."** Without scoped namespaces or strict registry priority, `pip` or `npm` may resolve a higher-versioned public package of the same name (Dependency Confusion).

## 11. Quick Revision
- **OWASP `A03:2025` (Software Supply Chain Failures)** covers vulnerable components, malicious packages, and compromised CI/CD pipelines.
- **SBOMs** (CycloneDX / SPDX) list every direct and transitive component inside an artefact.
- **SLSA** ensures builds run on isolated, ephemeral runners and produce signed, non-falsifiable provenance.
- **Sigstore (`cosign`)** verifies artefact integrity before deployment via admission controllers.
- Prevent **dependency confusion** with scoped package names and internal registry proxies; prevent **CI tampering** by pinning actions to commit SHAs.
- **1-Minute Spoken Interview Answer:** "Software supply chain security—highlighted as OWASP A03:2025—protects every dependency, build step, and artefact used to deliver software. Because modern apps are mostly third-party code, attackers target open-source packages via typosquatting or dependency confusion, and target CI/CD pipelines to tamper with builds. We defend against this by pinning dependencies with cryptographic hashes, using private registry proxies, pinning CI plugins to immutable commit SHAs, generating SBOMs in CycloneDX or SPDX format for rapid CVE triage, and adopting SLSA provenance with Sigstore signing so production only runs verified artefacts."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is an SBOM, and why is it critical during a zero-day disclosure?</summary>

- **Concise Answer (2–5 sentences):** An SBOM (Software Bill of Materials) is a machine-readable inventory—typically in CycloneDX or SPDX format—listing every direct and transitive library, version, and hash inside a built artefact. When a new critical CVE is disclosed, teams can query their indexed SBOMs in seconds to pinpoint every affected service without needing to rebuild or inspect hundreds of repositories manually.
- **Go Deeper:** Pairing an SBOM with **VEX** (Vulnerability Exploitability eXchange) lets vendors communicate whether a listed CVE is actually reachable/affected in that product, reducing unnecessary customer escalations.
- **Likely Follow-Up:** When should an SBOM be generated? At **build time** inside CI/CD, right alongside the compiled binary or container image, so it reflects the exact resolved versions.
- **Common Trap:** Confusing an SBOM with a vulnerability scan report; an SBOM is an inventory, which you then feed into vulnerability scanners.
</details>

<details>
<summary>2. [Basic] Explain Dependency Confusion and how to prevent it.</summary>

- **Concise Answer (2–5 sentences):** Dependency Confusion occurs when an organisation uses an internal package name (e.g., `acme-auth-utils`) on a private registry, and an attacker registers the exact same name with a higher version number (`99.0.0`) on a public registry like npm or PyPI. If the build tool checks both registries and prefers the higher version, it downloads the attacker's malicious code. You prevent it using scoped namespaces (`@acme/auth-utils`), configuring private registry proxies that block public fallback for internal names, and pinning lockfiles with hashes.
- **Go Deeper:** Even if you don't publish internal packages publicly, reserving your organisation's namespace/scope on public registries prevents anyone else from claiming it.
- **Likely Follow-Up:** How does typosquatting differ? Typosquatting mimics a *public* library's name with a slight spelling error (`colorma` vs `colorama`), whereas dependency confusion hijacks an *internal* package name.
- **Common Trap:** Thinking a firewall alone stops dependency confusion—the CI runner itself often has outbound internet access to public registries.
</details>

<details>
<summary>3. [Basic] Why did OWASP Top 10:2025 expand "Vulnerable and Outdated Components" into `A03:2025` Software Supply Chain Failures?</summary>

- **Concise Answer (2–5 sentences):** Previously, teams focused mainly on patching known CVEs in libraries. Major real-world incidents showed that attackers also compromise CI/CD build pipelines, hijack maintainer accounts, inject malicious install scripts, and tamper with software updates. `A03:2025` broadens the scope to cover the entire lifecycle of code, dependencies, build systems, and distribution integrity.
- **Go Deeper:** This means passing an SCA scan is no longer enough; teams must also secure CI/CD runners, pin build plugins, and verify artefact provenance.
- **Likely Follow-Up:** Which other OWASP 2025 category relates closely to artefact integrity? `A08:2025` (Software or Data Integrity Failures), which covers insecure deserialisation and unverified updates/pipelines.
- **Common Trap:** Treating `A03:2025` as just "run `npm audit` occasionally."
</details>

<details>
<summary>4. [Intermediate] What is SLSA, and what does SLSA Build Level 3 protect against?</summary>

- **Concise Answer (2–5 sentences):** SLSA (Supply-chain Levels for Software Artifacts) is a framework for ensuring build integrity and verifiable provenance. At Level 1, builds are scripted and emit provenance; Level 2 requires a hosted build service and signed provenance; and Level 3 requires **ephemeral, isolated build environments** where even project maintainers or concurrent jobs cannot tamper with the build or forge the signing key.
- **Go Deeper:** SLSA provenance records the exact source repo, commit hash, builder identity, and build parameters, signed by the trusted CI platform (not by a developer's laptop).
- **Likely Follow-Up:** What is the difference between signing a binary on a developer's laptop vs. SLSA Level 3? A laptop can be compromised or build from uncommitted local edits; SLSA Level 3 guarantees the artefact came reproducibly from the reviewed Git commit.
- **Common Trap:** Thinking SLSA checks whether your source code is bug-free (SLSA guarantees *build integrity*, not code security; pair it with SAST/review).
</details>

<details>
<summary>5. [Intermediate] Why should CI/CD plugins (like GitHub Actions) be pinned to a full commit SHA rather than a version tag like `@v3`?</summary>

- **Concise Answer (2–5 sentences):** Version tags like `@v3` are mutable Git pointers. If an upstream action's repository is compromised, an attacker can move the `v3` tag to point to malicious code, which your CI pipeline will automatically execute with access to your repository and secrets. Pinning to a full 40-character commit SHA guarantees you execute the exact audited commit.
- **Go Deeper:** Tools like Renovate or Dependabot can automatically open PRs to bump pinned commit SHAs (with `# v3.2.1` comments for readability), balancing security and maintainability.
- **Likely Follow-Up:** What else limits blast radius if a CI action is compromised? Using `permissions: contents: read` (least-privilege `GITHUB_TOKEN`) and ephemeral OIDC tokens instead of broad static secrets.
- **Common Trap:** Assuming GitHub/GitLab verifies the code inside third-party marketplace actions automatically.
</details>

<details>
<summary>6. [Intermediate] How does Sigstore (`cosign`) verify container images without teams manually managing long-lived GPG keys?</summary>

- **Concise Answer (2–5 sentences):** Sigstore supports **keyless signing** using short-lived OIDC identities (e.g., from GitHub Actions). During the build, `cosign` obtains a 10-minute X.509 certificate from Fulcio bound to the CI job's OIDC identity, signs the container digest, and records the signature and timestamp in an immutable transparency log (Rekor). In production, an admission controller verifies the signature against the expected CI identity and Rekor log.
- **Go Deeper:** Because the certificate expires in minutes, there is no long-lived private signing key to steal or rotate; the Rekor transparency log proves the signature was valid at the exact time of signing.
- **Likely Follow-Up:** What if a company runs air-gapped environments? `cosign` also supports KMS-backed keys (AWS KMS, Vault) or self-hosted Sigstore instances.
- **Common Trap:** Signing mutable image tags like `:latest` instead of immutable SHA-256 image digests.
</details>

<details>
<summary>7. [Advanced] Why are package install scripts (e.g., `npm postinstall` or Python `setup.py`) a major supply-chain risk, and how do you mitigate them?</summary>

- **Concise Answer (2–5 sentences):** Package managers often execute arbitrary shell/code scripts automatically during `npm install` or `pip install`—before your application even runs. A malicious or compromised package can use `postinstall` to read environment variables, SSH keys, or cloud credentials from the developer's laptop or CI runner. Mitigations include disabling lifecycle scripts (`--ignore-scripts`) where possible, using binary wheels in Python, running builds in network-isolated/sandboxed containers, and vetting new dependencies.
- **Go Deeper:** Combining `--ignore-scripts` with an allowlist for legitimate native-addon packages prevents silent execution from arbitrary transitive dependencies.
- **Likely Follow-Up:** How does network egress filtering on CI runners help? If a compromised build script tries to exfiltrate environment secrets to an unknown external IP, strict egress allowlisting blocks the connection.
- **Common Trap:** Assuming a dependency is harmless just because your code never imports its functions—install scripts run at install time.
</details>

<details>
<summary>8. [Advanced] How do you verify end-to-end software integrity from developer commit to Kubernetes production pod?</summary>

- **Concise Answer (2–5 sentences):** Enforce signed Git commits and branch protection (2-person review) at the source. Run builds on isolated SLSA Level 3 CI runners using pinned dependencies and pinned CI actions, generating an SBOM and signing the image digest with `cosign` + SLSA provenance. Finally, deploy a Kubernetes admission controller (Kyverno/OPA) that rejects any pod whose image digest lacks a valid signature and approved provenance attestation.
- **Go Deeper:** Always reference images in Kubernetes manifests by `@sha256:...` digest rather than mutable tags so the verified artefact cannot be swapped in the registry between admission and node pull.
- **Likely Follow-Up:** What if a critical production hotfix needs to bypass a slow check? Provide an audited break-glass policy that still requires provenance/signing, never disabling signature verification outright.
- **Common Trap:** Securing only the Git repo or only the container registry, leaving the CI runner in between unprotected.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Your team's GitHub workflow contains:
```yaml
- uses: actions/checkout@v4
- run: pip install internal-metrics-lib
```
Identify two supply-chain risks in this snippet and fix both.
- **Solution:**
  1. `actions/checkout@v4` uses a mutable tag. **Fix:** Pin to the exact 40-char commit SHA (`actions/checkout@<sha> # v4`).
  2. `pip install internal-metrics-lib` without `--index-url` or lockfile hash checking is vulnerable to **Dependency Confusion**. **Fix:** Point `pip` exclusively to the private registry proxy (`--index-url`), use a pinned `requirements.txt` with `--require-hashes`, and reserve the internal package prefix.

**Problem 2:** Match each artefact to its role: (a) `CycloneDX JSON`, (b) `SLSA Provenance`, (c) `OpenVEX`.
- **Solution:** (a) Component inventory (SBOM), (b) Build integrity & source-to-binary proof, (c) Exploitability status of specific CVEs.

## 14. Further Reading
- [OWASP Top 10:2025 — A03:2025 Software Supply Chain Failures](https://owasp.org/Top10/)
- [SLSA Framework (Supply-chain Levels for Software Artifacts)](https://slsa.dev/)
- [Sigstore Documentation](https://docs.sigstore.dev/)
- [CycloneDX SBOM Standard](https://cyclonedx.org/)

---
**Navigation:** [Previous: Secrets Management](./03-secrets-management.md) | [Module Index](./README.md) | [Next: Secure Coding Practices](./05-secure-coding-practices.md)
