# Module 06: Application Security & Secure SDLC (`06-application-security-and-sdlc/`)

> **Scope:** Defensive software engineering practices across the entire development lifecycle—from Secure SDLC and STRIDE threat modelling to automated SAST/DAST/SCA, secrets management, software supply chain security (OWASP `A03:2025`, SBOM, SLSA), secure coding practices, and DevSecOps automation. Defensive and educational framing only.

## Contents

| # | Topic | File | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | Secure SDLC | [`00-secure-sdlc.md`](./00-secure-sdlc.md) | Editorial judgement: Core | Complete |
| 01 | Threat Modelling & STRIDE | [`01-threat-modelling-stride.md`](./01-threat-modelling-stride.md) | Editorial judgement: Core | Complete |
| 02 | SAST, DAST, and SCA | [`02-sast-dast-sca.md`](./02-sast-dast-sca.md) | Editorial judgement: Core | Complete |
| 03 | Secrets Management | [`03-secrets-management.md`](./03-secrets-management.md) | Editorial judgement: Core | Complete |
| 04 | Software Supply Chain Security | [`04-software-supply-chain-security.md`](./04-software-supply-chain-security.md) | Editorial judgement: Core | Complete |
| 05 | Secure Coding Practices | [`05-secure-coding-practices.md`](./05-secure-coding-practices.md) | Editorial judgement: Core | Complete |
| 06 | DevSecOps | [`06-devsecops.md`](./06-devsecops.md) | Editorial judgement: Core | Complete |

## Learning Outcomes

By completing this module, you will be able to:
- Embed security gates and activities across all six Secure SDLC phases using frameworks like NIST SSDF (SP 800-218) and OWASP SAMM.
- Draw Data Flow Diagrams with trust boundaries and systematically enumerate architectural threats using STRIDE.
- Combine SAST, DAST, SCA, and IAST in CI/CD pipelines and triage findings by reachability and exploitability.
- Eliminate hardcoded credentials ("Secret Zero") using workload identity, OIDC federation, dynamic secrets, and automated rotation.
- Defend against OWASP Top 10:2025 `A03:2025` (Software Supply Chain Failures) using dependency pinning, SBOMs (CycloneDX/SPDX), SLSA provenance, and Sigstore signing.
- Apply core secure coding patterns (allowlist validation, parameterised queries, context-aware encoding, atomic updates, fail-closed error handling for `A10:2025`) and scale them with DevSecOps paved roads and Policy-as-Code.

## Prerequisites

- Completion of [`00-foundations`](../00-foundations/README.md) and [`03-web-security`](../03-web-security/README.md) (or equivalent familiarity with CIA triad and OWASP Top 10:2025).

## Next Module

- [`07-cloud-and-infrastructure-security`](../07-cloud-and-infrastructure-security/README.md) — Shared responsibility model, Cloud IAM, container security, network segmentation, and logging & monitoring.
