# Module 07: Cloud & Infrastructure Security (`07-cloud-and-infrastructure-security/`)

> **Scope:** Securing modern cloud and containerised infrastructure—covering the Shared Responsibility Model, Cloud IAM, container and Kubernetes security, macro/micro network segmentation, and centralised cloud logging and monitoring (`A09:2025`). Defensive and educational framing only.

## Contents

| # | Topic | File | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | Cloud Shared Responsibility Model | [`00-shared-responsibility.md`](./00-shared-responsibility.md) | Editorial judgement: Core | Complete |
| 01 | Cloud IAM | [`01-cloud-iam.md`](./01-cloud-iam.md) | Editorial judgement: Core | Complete |
| 02 | Container Security | [`02-container-security.md`](./02-container-security.md) | Editorial judgement: Core | Complete |
| 03 | Network Segmentation | [`03-network-segmentation.md`](./03-network-segmentation.md) | Editorial judgement: Core | Complete |
| 04 | Logging and Monitoring | [`04-logging-and-monitoring.md`](./04-logging-and-monitoring.md) | Editorial judgement: Core | Complete |

## Learning Outcomes

By completing this module, you will be able to:
- Delineate CSP vs. customer security duties across IaaS, PaaS, SaaS, and serverless workloads.
- Design least-privilege Cloud IAM architectures using federated SSO, temporary roles, SCPs, Permission Boundaries, and Confused Deputy mitigations.
- Harden container builds and Kubernetes runtimes using distroless images, namespaces/cgroups, dropped capabilities, `seccomp`, and `Restricted` Pod Security Standards.
- Prevent lateral movement and data exfiltration with macro/micro network segmentation (isolated subnets, Security Groups, NACLs, K8s `NetworkPolicy`, and egress filtering).
- Architect immutable, multi-plane cloud logging pipelines (Control Plane, Network, Workload) to satisfy OWASP `A09:2025` and reduce Mean Time to Detect.

## Prerequisites

- Completion of [`04-network-security`](../04-network-security/README.md) and [`06-application-security-and-sdlc`](../06-application-security-and-sdlc/README.md) (or equivalent familiarity with firewalls/SIEM and supply-chain security).

## Next Module

- [`08-defensive-operations`](../08-defensive-operations/README.md) — Incident response (NIST SP 800-61 Rev. 3), digital forensics basics, SOC & SIEM, vulnerability management, pentest methodology, bug bounty, and BC/DR.
