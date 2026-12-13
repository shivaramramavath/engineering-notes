# Module 08: Defensive Operations (`08-defensive-operations/`)

> **Scope:** Operational cybersecurity and resilience from a strictly defensive and educational perspective: Incident Response under NIST SP 800-61 Rev. 3 (April 2025) mapped to NIST CSF 2.0, Digital Forensics basics, SOC & SIEM operations, Risk-Based Vulnerability Management (CVSS, EPSS, CISA KEV), conceptual/legal Penetration Testing methodology, Bug Bounty & Coordinated Vulnerability Disclosure, and Business Continuity & Disaster Recovery (RPO, RTO, 3-2-1-1-0 backups).

## Contents

| # | Topic | File | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | Incident Response Lifecycle | [`00-incident-response-lifecycle.md`](./00-incident-response-lifecycle.md) | Editorial judgement: Core | Complete |
| 01 | Digital Forensics Basics | [`01-digital-forensics-basics.md`](./01-digital-forensics-basics.md) | Editorial judgement: Common | Complete |
| 02 | SOC and SIEM | [`02-soc-and-siem.md`](./02-soc-and-siem.md) | Editorial judgement: Core | Complete |
| 03 | Vulnerability Management | [`03-vulnerability-management.md`](./03-vulnerability-management.md) | Editorial judgement: Core | Complete |
| 04 | Penetration Testing Methodology | [`04-penetration-testing-methodology.md`](./04-penetration-testing-methodology.md) | Editorial judgement: Common | Complete |
| 05 | Bug Bounty Overview | [`05-bug-bounty-overview.md`](./05-bug-bounty-overview.md) | Editorial judgement: Common | Complete |
| 06 | Business Continuity and Disaster Recovery | [`06-business-continuity-and-disaster-recovery.md`](./06-business-continuity-and-disaster-recovery.md) | Editorial judgement: Core | Complete |

## Learning Outcomes

By completing this module, you will be able to:
- Execute and govern incident response using **NIST SP 800-61 Rev. 3** mapped onto **NIST CSF 2.0** (Govern, Identify, Protect, Detect, Respond, Recover) and compute MTTD/MTTR metrics.
- Apply forensic preservation principles—Order of Volatility (RFC 3227), write-blocking, SHA-256 verification, and Chain of Custody.
- Design and size SIEM log pipelines (EPS, normalization, correlation, alert-fatigue reduction) and explain SOC Tier 1/2/3, EDR/XDR, and SOAR roles.
- Prioritize vulnerabilities using **CVSS**, **EPSS**, **CISA KEV**, and asset criticality rather than static severity scores alone.
- Distinguish vulnerability scanning, authorized penetration testing (RoE, Black/Gray/White-Box), Red/Blue/Purple teaming, and Bug Bounty / VDP programs.
- Calculate **RPO**, **RTO**, **MTD**, and backup restore windows, and apply the **3-2-1-1-0** immutable backup strategy against ransomware.

## Prerequisites

- [Module 00: Cyber Security Foundations](../00-foundations/README.md)
- [Module 04: Network Security](../04-network-security/README.md)
- [Module 05: Malware and Endpoint](../05-malware-and-endpoint/README.md)

## Next Module

- [`09-governance-and-law`](../09-governance-and-law/README.md) — ISO/IEC 27001, NIST CSF 2.0, risk management, compliance audits, privacy laws (GDPR & India DPDP Act overview), and security ethics.
