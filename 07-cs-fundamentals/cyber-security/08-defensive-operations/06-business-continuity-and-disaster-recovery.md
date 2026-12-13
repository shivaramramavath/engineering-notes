# Business Continuity and Disaster Recovery

> **Summary:** Governance, planning, and technical recovery strategies—driven by RPO, RTO, and resilient immutable backups—that keep critical business functions operating during disruptions and restore IT systems after major incidents.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [CIA Triad](../00-foundations/00-cia-triad.md), [Incident Response Lifecycle](./00-incident-response-lifecycle.md) |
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

**Business Continuity (BC)** and **Disaster Recovery (DR)** are complementary resilience disciplines (often paired as **BCDR**):
- **Business Continuity Plan (BCP):** Focuses on keeping **critical business operations** running (people, facilities, vendors, manual workarounds) during and after a disruption (e.g., power outage, pandemic, ransomware, cloud region failure).
- **Disaster Recovery Plan (DRP):** The IT-focused subset of BCP that restores **technology systems, applications, and data** to meet defined **RPO** and **RTO** targets.

Both sit squarely under the **Availability** pillar of the CIA triad and the **Recover (RC)** function of NIST CSF 2.0.

---

## 2. Why It Exists

Preventive security controls reduce the *likelihood* of an incident, but no defense is 100% immune to ransomware, hardware failure, human error (`DROP DATABASE`), or natural disasters. Without BCDR:
- **Untested backups fail during crises:** Corrupted, encrypted, or missing backups turn a recoverable outage into permanent data loss.
- **Unbounded downtime:** Without pre-defined **RTO** and **RPO** targets, teams discover too late that restoring a `20 TB` database over a slow link takes 4 days while the business can survive only 4 hours.

---

## 3. Intuition & Analogy

Think of a **hospital's emergency power and backup supplies**:
- **BCP** is the hospital's plan to keep treating patients—triage protocols, diverting non-critical ambulances, and paper charting if computers go down.
- **DRP** is the engineering plan that automatically switches to diesel generators within 10 seconds (**RTO**) and restores electronic health records from the last hourly snapshot (**RPO**) so patient care resumes safely.

---

## 4. How It Works

### Recovery Timeline: RPO, RTO, WRT, and MTD

```mermaid
flowchart LR
    T0["Last Clean Backup / Replication Point"] -->|"Data Loss Window <= RPO"| DIS["Disruption / Disaster Occurs"]
    DIS -->|"IT System Restore <= RTO"| SYS["Systems Online"]
    SYS -->|"Verify Integrity & Resume <= WRT"| RES["Full Business Resumption"]
    DIS -.->|"Total Outage Must Be <= MTD (RTO + WRT)"| RES
```

### The 3-2-1-1-0 Backup Rule

Modern ransomware targets online backups first. The **3-2-1-1-0** rule defends against both hardware failure and destructive attacks:
- **3** total copies of data (1 primary + 2 backups).
- **2** different storage media/tiers (e.g., local NAS/SAN + cloud object storage).
- **1** copy stored **offsite** (different physical region/account).
- **1** copy **offline, air-gapped, or immutable** (WORM / Object Lock—cannot be deleted or encrypted even with compromised admin credentials).
- **0** errors verified via **automated and periodic restore testing**.

### Backup Types

- **Full Backup:** Copies all selected data. Fast restore (1 file/set), slowest backup, largest storage.
- **Incremental Backup:** Copies only data changed since the *last backup of any type*. Fastest backup, smallest storage, slowest/most fragile restore (needs last Full + *every* subsequent Incremental).
- **Differential Backup:** Copies all data changed since the *last Full backup*. Moderate backup size, faster restore than incremental (needs only last Full + latest Differential).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **BIA (Business Impact Analysis)** | Assessment identifying critical business processes, outage costs per hour, and required RPO/RTO/MTD targets. |
| **RPO (Recovery Point Objective)** | Maximum acceptable **data loss** measured in time (e.g., `RPO = 15 min` means at most 15 minutes of data may be lost). |
| **RTO (Recovery Time Objective)** | Maximum acceptable **downtime** to restore IT systems and applications after a disruption. |
| **WRT (Work Recovery Time)** | Time required after IT systems are restored to verify data integrity, catch up on backlogs, and resume normal business work. |
| **MTD / MTPD** | Maximum Tolerable Downtime (or Period of Disruption); total outage time before irreparable business harm occurs ($\text{RTO} + \text{WRT} \le \text{MTD}$). |
| **Immutable Backup** | Write-Once-Read-Many (WORM) backup that cannot be modified or deleted before its retention lock expires. |
| **Hot / Warm / Cold Site** | Recovery facilities ranging from fully synchronized live replicas (**Hot**, minutes RTO) to pre-provisioned hardware (**Warm**, hours) to empty space/IaC templates (**Cold**, days). |

---

## 6. Worked Example / Numerical

**Scenario (RPO, RTO, and Backup Restore Math):**
An e-commerce database (`4 TB` total size) generates `200 GB` of changed data per day. The business BIA mandates:
- **RPO:** `<= 24 hours`
- **RTO:** `<= 4 hours`
- **MTD:** `<= 5 hours` (`WRT = 1 hour`)

They take a **Full Backup** on Sunday (`4,000 GB`) and **Daily Incremental Backups** Monday–Saturday (`200 GB/day`). Suppose a failure occurs on **Thursday at 14:00**, and the last backup ran at **02:00 Thursday**.

1. **RPO check:** Data between `02:00` and `14:00` (`12 hours`) is lost. Since `12 hours <= 24 hours`, **RPO is met**.
2. **Restore volume (Incremental chain):** Must restore Sunday Full (`4,000 GB`) + Mon (`200`) + Tue (`200`) + Wed (`200`) + Thu (`200`) = `4,800 GB` total.
3. **RTO check:** Suppose the storage network sustains `300 MB/s` (`0.3 GB/s`, or `1,080 GB/hour`) restore throughput:

```text
Restore time = 4,800 GB / 1,080 GB/hour = 4.44 hours (~4 hours 27 min)
```

- **Result:** `4.44 hours > 4 hours RTO` (and `4.44 + 1.0 WRT = 5.44 hours > 5 hours MTD`) — **RTO and MTD are violated!**
- **Fix:** Either increase restore bandwidth, switch to **continuous replication / hourly snapshots** (cutting RPO to minutes and avoiding full-chain restores), or use **Differential** backups / mid-week Fulls to shrink restore volume.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Strategy | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Hot Site / Active-Active Multi-Region** | Near-zero RTO and RPO (seconds to minutes). | Very high cost (2×+ compute, cross-region replication, split-brain complexity). |
| **Warm Site / Pilot Light** | Moderate cost; core data replicated, compute scaled up on disaster. | RTO of minutes to hours; requires automated IaC failover testing. |
| **Cold Site / Backup-only** | Lowest ongoing cost. | Long RTO (hours to days) to provision hardware and restore terabytes of data. |
| **Immutable / Air-Gapped Backups** | Survives admin credential compromise and ransomware. | Cannot easily delete accidental/sensitive data early until retention lock expires (cost & GDPR considerations). |

---

## 8. Comparison Table

| Dimension | Cold Site | Warm Site / Pilot Light | Hot Site / Active-Active |
| :--- | :--- | :--- | :--- |
| **Infrastructure Readiness** | Empty facility / IaC templates only | Core DB/network running; app servers scaled down or off | Full production capacity running live |
| **Typical RTO** | Days | Hours | Seconds to minutes |
| **Typical RPO** | Hours to days (backup frequency) | Minutes to hours (async replication) | Near-zero (sync/near-sync replication) |
| **Cost** | Low | Medium | High |

---

## 9. Real-World Usage

- **Ransomware Resilience:** Enterprises isolate backup management planes from Active Directory/corporate SSO and enforce cloud **Object Lock (WORM)** so even a Domain Admin compromise cannot wipe recovery points.
- **Cloud Multi-Region DR:** SaaS providers run **Pilot Light** or **Warm Standby** in a secondary cloud region using Terraform/IaC, testing automated DNS failover quarterly.
- **Game Days & Restore Drills:** Mature engineering teams run scheduled restore drills into isolated sandboxes to verify backup integrity (`0` errors) and measure actual RTO rather than trusting vendor estimates.

---

## 10. Common Misconceptions

- **"RAID or cloud sync (like OneDrive/Dropbox/S3 replication) is a backup."** — False. RAID protects only against disk hardware failure; synchronous replication immediately replicates deletions and ransomware encryption to the replica. True backups require **point-in-time versioning and immutability**.
- **"RPO and RTO are the same thing."** — False. **RPO** is *how much data* you can afford to lose (looking backward in time); **RTO** is *how long* it takes to restore service (looking forward in time).
- **"If the backup job says 'Succeeded', we can recover."** — False. Many teams discover corrupted databases, missing decryption keys, or broken restore scripts only during a real outage—untested backups are not backups.
- **"DRP is the same as BCP."** — False. DRP restores IT systems; BCP keeps the whole business (staff, communications, alternate workflows) functioning.

---

## 11. Quick Revision

- **BCP vs. DRP:** BCP = keep business processes running; DRP = restore IT systems/data.
- **RPO** = max acceptable data loss (time backward); **RTO** = max acceptable IT downtime (time forward); **MTD** $\ge \text{RTO} + \text{WRT}$.
- **3-2-1-1-0 Rule:** **3** copies, **2** media types, **1** offsite, **1** offline/immutable, **0** errors on restore test.
- **Full vs. Incremental vs. Differential:** Full = fast restore, slow backup; Incremental = fast backup, long restore chain; Differential = middle ground.
- **RAID / Sync $\neq$ Backup:** Replication copies corruption and ransomware; backups need isolation, versioning, and immutability.
- **1-Minute Spoken Interview Answer:** *"Business Continuity and Disaster Recovery ensure an organization can withstand and recover from major disruptions like ransomware, hardware failures, or regional outages. Business Continuity focuses on keeping critical business functions running, while Disaster Recovery restores the underlying IT systems and data. Recovery architecture is driven by a Business Impact Analysis that defines RPO—the maximum acceptable data loss—and RTO—the maximum acceptable downtime. Because attackers actively target online backups and replication copies corruption, resilient organizations follow the 3-2-1-1-0 rule—keeping immutable or air-gapped offsite backups and regularly testing restores to verify zero errors and confirm actual RTOs."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between RPO and RTO?</summary>

- **Concise Answer (2–5 sentences):** RPO (Recovery Point Objective) defines the maximum amount of data an organization can afford to lose, measured in time backward from the failure (e.g., an RPO of 1 hour means backups/snapshots must run at least hourly). RTO (Recovery Time Objective) defines the maximum acceptable downtime to restore systems after a failure, measured forward in time.
- **Go Deeper:** RPO drives backup and replication frequency; RTO drives recovery architecture (e.g., Hot vs. Cold site, restore bandwidth, automation).
- **Likely Follow-Up:** *Can a system have a near-zero RPO but a 4-hour RTO?* Yes—if data is synchronously replicated to a standby disk/vault (near-zero data loss), but spinning up compute and failing over DNS takes 4 hours.
- **Common Trap:** Swapping RPO and RTO definitions, or forgetting that RPO is about *data loss* while RTO is about *downtime*.
</details>

<details>
<summary>2. [Basic] Why is RAID or real-time file sync not a substitute for backups?</summary>

- **Concise Answer (2–5 sentences):** RAID protects against physical drive failure, and real-time sync protects against single-location availability loss, but neither protects against logical corruption, accidental deletion, or ransomware. If an attacker encrypts files or an admin drops a table, RAID and synchronous replication immediately propagate that damage to every mirror.
- **Go Deeper:** A true backup provides point-in-time historical snapshots isolated from the production write path.
- **Likely Follow-Up:** *What makes a backup ransomware-resistant?* Immutability (WORM / Object Lock), separate credentials/IAM plane, or physical air-gapping.
- **Common Trap:** Assuming multi-AZ database replication alone protects against `DROP TABLE` or ransomware.
</details>

<details>
<summary>3. [Basic] Explain the 3-2-1-1-0 backup rule.</summary>

- **Concise Answer (2–5 sentences):** The 3-2-1-1-0 rule means maintaining at least **3** copies of your data, on **2** different storage media or tiers, with **1** copy stored offsite, **1** copy kept offline, air-gapped, or immutable, and **0** errors verified through regular restore testing. The extra "1" (immutable/offline) and "0" (tested) modernize the classic 3-2-1 rule against ransomware and silent backup corruption.
- **Go Deeper:** Storing all backups in the same cloud account or Active Directory domain violates the spirit of isolation if a single compromised admin credential can delete them.
- **Likely Follow-Up:** *Why is the "0" so often neglected?* Teams monitor backup *creation* alerts, not restore *verification* drills, leading to nasty surprises during real disasters.
- **Common Trap:** Stopping at "3-2-1" without mentioning immutability/air-gapping against ransomware.
</details>

<details>
<summary>4. [Intermediate] Compare Full, Incremental, and Differential backups in terms of backup speed, storage, and restore speed.</summary>

- **Concise Answer (2–5 sentences):** Full backups copy everything—slowest to run and largest in storage, but fastest to restore from a single set. Incremental backups copy only changes since the last backup of any type—fastest to run and smallest in storage, but slowest to restore because you need the last Full plus every Incremental in the chain. Differential backups copy all changes since the last Full—moderately sized, but restoring requires only the last Full plus the single latest Differential.
- **Go Deeper:** If any single tape/file in an Incremental chain is corrupted, every subsequent incremental in that chain becomes unrecoverable.
- **Likely Follow-Up:** *What is a "synthetic full" backup?* A backup server merges a previous Full and subsequent Incrementals offline to create a new Full restore point without re-reading the production server.
- **Common Trap:** Confusing Differential (since last *Full*) with Incremental (since last *any* backup).
</details>

<details>
<summary>5. [Intermediate] How do Hot, Warm, and Cold recovery sites differ, and how do you choose among them?</summary>

- **Concise Answer (2–5 sentences):** A Hot site runs fully synchronized live infrastructure for near-zero RTO (seconds/minutes) at high cost. A Warm site (or cloud Pilot Light) keeps core data replicated with minimal compute running, achieving minutes-to-hours RTO at moderate cost. A Cold site provides only basic facility/power or Infrastructure-as-Code templates, costing the least but requiring hours or days to provision and restore.
- **Go Deeper:** The choice is driven by the Business Impact Analysis (BIA): compare the hourly cost of downtime against the ongoing cost of standby infrastructure.
- **Likely Follow-Up:** *What is the hidden risk of a Cold or Warm site?* Configuration drift—if production changes aren't mirrored in the DR IaC templates, failover fails when needed.
- **Common Trap:** Recommending an expensive Active-Active Hot site for low-criticality internal tools that could tolerate a 24-hour RTO.
</details>

<details>
<summary>6. [Intermediate] What is the relationship between RTO, WRT, and MTD?</summary>

- **Concise Answer (2–5 sentences):** RTO is the time to restore IT infrastructure and applications, while WRT (Work Recovery Time) is the additional time needed to verify data integrity, reconcile transactions, and resume normal business operations. Together, $\text{RTO} + \text{WRT}$ must be less than or equal to MTD (Maximum Tolerable Downtime), the point beyond which the organization suffers irreversible damage.
- **Go Deeper:** Many IT teams design to $\text{RTO} = \text{MTD}$, forgetting that business users still need time (WRT) to validate records and catch up on missed queues.
- **Likely Follow-Up:** *Who determines MTD?* Business leadership and process owners during the Business Impact Analysis (BIA)—not IT alone.
- **Common Trap:** Treating RTO as the sole deadline and ignoring WRT.
</details>

<details>
<summary>7. [Intermediate] How do you protect cloud backups from an attacker who compromises a cloud administrator account?</summary>

- **Concise Answer (2–5 sentences):** Isolate backups in a dedicated, locked-down backup/security AWS/GCP/Azure account with strict cross-account IAM (allowing write-only/append from production, denying delete), and enable **Object Lock / WORM immutability** in Compliance mode. Additionally, enforce hardware-backed MFA and multi-party approval (SCPs/organization policies) for any backup-vault policy changes.
- **Go Deeper:** Even a root/admin compromise in the production account cannot delete immutable snapshots stored in a separate vault account under Compliance-mode retention.
- **Likely Follow-Up:** *What is the trade-off of Compliance-mode immutability?* Not even the account root user can delete objects early—so misconfigured retention (e.g., accidentally locking 100 TB for 10 years) creates permanent billing cost.
- **Common Trap:** Keeping snapshots in the same production account where the compromised IAM role has `ec2:DeleteSnapshot` permissions.
</details>

<details>
<summary>8. [Advanced] During a ransomware recovery, why is restoring from the most recent backup sometimes unsafe?</summary>

- **Concise Answer (2–5 sentences):** Adversaries frequently dwell in a network for days or weeks before triggering ransomware encryption, meaning recent backups may already contain the attacker's backdoors, persistence mechanisms, or dormant malware. Restoring blindly reintroduces the attacker; teams must coordinate with Incident Response/Forensics to identify the earliest clean point-in-time (or rebuild OS/apps from clean golden images and restore only verified data).
- **Go Deeper:** Best practice is restoring into an isolated **clean-room / quarantine network**, scanning and validating integrity, and rotating all credentials before reconnecting to production.
- **Likely Follow-Up:** *What if the dwell time was longer than your backup retention?* Then you must rebuild OS and application binaries from clean source/golden images and carefully sanitize/migrate only raw data (e.g., database records) after forensic inspection.
- **Common Trap:** Immediately restoring yesterday's full VM image back onto the production network without eradicating persistence.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A financial system has a Business Impact Analysis specifying `MTD = 6 hours` and `WRT = 1.5 hours`. What is the maximum allowable **RTO** for the IT team?

<details>
<summary>Solution</summary>

Since $\text{RTO} + \text{WRT} \le \text{MTD}$:
- $\text{RTO} \le 6.0 - 1.5 = 4.5\text{ hours}$ (`4 hours 30 minutes`).

</details>

**Problem 2:** A `2 TB` (`2,000 GB`) server runs a Full backup on Sunday (`2,000 GB`) and Daily Differential backups (`150 GB` added each day: Mon `150 GB`, Tue `300 GB`, Wed `450 GB`).
1. If the server crashes on Wednesday afternoon, which backup files are needed to restore it?
2. What is the total data volume restored, and how long does restoration take at `250 MB/s` (`0.25 GB/s`, or `900 GB/hour`)?

<details>
<summary>Solution</summary>

1. **Files needed:** Sunday **Full** (`2,000 GB`) + Wednesday **Differential** (`450 GB`) = **2 backup sets** (Mon and Tue differentials are not needed).
2. **Total volume & time:** `2,000 + 450 = 2,450 GB`. At `900 GB/hour`, restore time = `2,450 / 900 = 2.72 hours` (~`2 hours 43 minutes`).

</details>

---

## 14. Further Reading
- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST Cybersecurity Framework (CSF) 2.0 — Recover Function](https://www.nist.gov/cyberframework)
- [CISA Ransomware Guide (Backup & Recovery Best Practices)](https://www.cisa.gov/stopransomware/ransomware-guide)

---
**Navigation:** [Previous: Bug Bounty Overview](./05-bug-bounty-overview.md) | [Module Index](./README.md) | Next: —
