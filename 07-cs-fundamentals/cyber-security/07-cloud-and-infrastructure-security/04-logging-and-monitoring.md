# Logging and Monitoring (Cloud & Infrastructure)

> **Summary:** Cloud logging and monitoring collect immutable control-plane, network, and workload telemetry into centralised SIEM/SOAR pipelines to detect intrusions early, satisfy OWASP `A09:2025` (Security Logging and Alerting Failures), and enable rapid forensic investigation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Firewalls, IDS/IPS, and SIEM](../04-network-security/04-firewalls-ids-ips-and-siem.md), [Cloud IAM](./01-cloud-iam.md) |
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
**Cloud logging and monitoring** is the continuous capture, centralisation, correlation, and alerting of security telemetry across three planes:
1. **Control-Plane / Audit Logs:** Who called which cloud/Kubernetes API (e.g., AWS CloudTrail, Azure Activity Logs, GCP Cloud Audit Logs, K8s Audit Logs).
2. **Network & Perimeter Logs:** Who talked to whom on the wire (VPC Flow Logs, DNS Query Logs, WAF/Load Balancer access logs).
3. **Workload & Application Logs:** OS/container runtime events (syscalls, auth failures) and structured application security events (login failures, privilege changes, `A09:2025`).

## 2. Why It Exists
You cannot defend or investigate what you cannot see. Without centralised, tamper-evident logging (**OWASP `A09:2025` Security Logging and Alerting Failures**):
- **Silent Breaches (High Dwell Time):** Attackers can enumerate IAM roles, exfiltrate S3 objects, or mine crypto for weeks undetected.
- **Forensic Blindness:** In ephemeral cloud/container environments, compromised pods or auto-scaled VMs vanish when terminated—taking all local `/var/log` evidence with them.
- **Compliance & Non-Repudiation:** Regulations (PCI-DSS, SOC 2, HIPAA, DPDP/GDPR) mandate auditable trails of who accessed sensitive data and when.

## 3. Intuition & Analogy
Running a cloud environment without centralised logging is like operating a bank with **no security cameras and a paper visitor sign-in book kept inside the vault**. If someone breaks in, you don't know when they entered, what they opened, or whether they are still inside—and if they burn the paper book on their way out, you have zero evidence. Centralised, immutable logging is a **tamper-proof cloud DVR** streaming live footage from every door (API), hallway (VPC Flow Logs), and safe (data-plane access) to an off-site security room.

## 4. How It Works
Telemetry flows from distributed cloud sources into an **isolated Security/Log Archive account** (with WORM immutability) and a **SIEM** for correlation and alerting:

```mermaid
flowchart LR
    CP["Control Plane<br/>(CloudTrail / K8s Audit)"] --> Bus["Log Router / Stream"]
    Net["Network Plane<br/>(VPC Flow, DNS, WAF)"] --> Bus
    App["Workload Plane<br/>(App Auth, EDR / Falco)"] --> Bus
    Bus --> Archive[("Isolated Log Account<br/>(WORM / Object Lock)")]
    Bus --> SIEM["SIEM & Detection Rules<br/>(Correlation + Anomaly)"]
    SIEM --> Alert["SOC / On-Call Alerting<br/>(SOAR Playbooks)"]
```

Core architectural rules:
1. **Centralised & Isolated Storage:** Ship logs immediately to a dedicated **Log Archive account** where workload account admins have **no delete/modify permissions** (plus Object Lock / WORM and log-file integrity validation).
2. **Synchronised Timestamps (UTC / NTP):** Every event uses ISO-8601 UTC timestamps so control-plane, network, and app logs can be correlated accurately.
3. **High-Signal Detection Rules (Not Just Storage):** Alert on high-value indicators—Root login, CloudTrail disabled, unusual `AssumeRole` from foreign ASN, IAM policy escalation, or sudden spike in `401/403` and outbound bytes.
4. **Sanitise Sensitive Data:** Never log plaintext passwords, session cookies, JWTs, API keys, or raw PII/PANs inside log payloads.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`A09:2025` Security Logging and Alerting Failures** | OWASP Top 10:2025 category covering missing audit events, unmonitored logs, and lack of real-time alerting. |
| **Control-Plane Logs** | Records of management/API actions (e.g., `CreateUser`, `PutBucketPolicy`, `kubectl exec`)—like AWS CloudTrail. |
| **Data-Plane Logs** | Records of actual data access (e.g., S3 `GetObject`, DB `SELECT` queries)—higher volume, enabled selectively on sensitive stores. |
| **VPC Flow Logs** | Metadata (source/dest IP, port, protocol, bytes, ACCEPT/REJECT) for network traffic in a VPC (does not capture packet payloads). |
| **MTTD / MTTR** | Mean Time to Detect (how fast an intrusion is spotted) and Mean Time to Respond/Remediate. |
| **WORM (Write-Once-Read-Many)** | Immutable storage lock preventing log deletion or tampering even by privileged admins before retention expires. |

## 6. Worked Example / Numerical
**Scenario:** Estimating daily log ingestion volume and cost-control filtering for a medium cloud environment:
- **CloudTrail Management Events (Control Plane):** ~2 million events/day × 1.5 KB/event = **3 GB/day** (low volume, 100% essential—keep all).
- **VPC Flow Logs:** 500 instances × 100,000 flow records/day × 200 bytes = **10 GB/day** (medium volume—keep `REJECT` + external/cross-tier flows, or sample/aggregate internal health checks).
- **S3 Data Events (every `GetObject` on a high-traffic CDN origin bucket):** 200 million requests/day × 1.5 KB = **300 GB/day**.
  - **Smart Trade-off:** Enabling S3 Data Events on *every* public static-asset bucket adds **300 GB/day** of noise, whereas enabling it **only on sensitive PII/financial buckets** (say 1 million requests/day = **1.5 GB/day**) cuts data-plane log volume by **99.5%** while preserving full forensic visibility on crown-jewel data.

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Details |
| :--- | :--- |
| **Advantages** | Shrinks MTTD from months to minutes; enables post-incident forensics; satisfies compliance; detects policy drift. |
| **Disadvantages** | High ingestion/storage cost if verbose data-plane logs are ingested indiscriminately; alert fatigue if detection rules are untuned. |
| **Trade-Offs** | Logging *everything* to a SIEM is expensive and noisy; logging *too little* leaves forensic blind spots. Tiered retention (hot SIEM for 30–90 days, cold S3 Glacier for 1–7 years) balances cost and visibility. |

## 8. Comparison Table
| Telemetry Source | Plane | Captures What? | Blind Spots |
| :--- | :--- | :--- | :--- |
| **CloudTrail / Activity Log** | Control Plane | Who called which cloud API, from what IP, and result | Does not show OS commands inside an EC2 VM |
| **VPC Flow Logs** | Network | L3/L4 5-tuple, bytes, ACCEPT/REJECT | No DNS names or HTTP URLs/payloads |
| **DNS Query Logs** | Network | Domain names resolved by workloads (C2/DGA detection) | Doesn't show data volume transferred |
| **WAF / ALB Logs** | Application Edge | HTTP method, path, status code, User-Agent, client IP | Only sees traffic passing through the edge |
| **eBPF / EDR (Falco)** | Workload / Host | Process spawns, file reads, syscalls, container escapes | Requires node agent / DaemonSet |

## 9. Real-World Usage
- **Detections-as-Code:** Security teams write SIEM detection rules (e.g., Sigma rules) in Git with unit tests—such as alerting when `StopLogging` is called on CloudTrail or a Kubernetes `ClusterRoleBinding` grants `cluster-admin`.
- **Cloud-Native Threat Detection:** Managed services (AWS GuardDuty, Azure Defender, GCP Security Command Center) continuously analyse CloudTrail, VPC Flow Logs, and DNS logs using threat-intel feeds and ML baselines without requiring manual SIEM parsing first.
- **Structured JSON Application Logging:** Apps emit JSON logs with `trace_id`, `user_id`, `event_type` (`auth.login.failed`), `source_ip`, and `outcome`, making SIEM queries deterministic and fast.

## 10. Common Misconceptions
- **"Keeping logs for 1 year satisfies monitoring."** Storing logs without automated **alerting** fails `A09:2025`—logs are useless if nobody looks at them until 6 months after a breach.
- **"VPC Flow Logs show the URL or payload an attacker sent."** Flow logs only record L3/L4 metadata (IPs, ports, bytes, ACCEPT/REJECT); you need ALB/WAF logs or packet capture for L7 URLs.
- **"Local container logs on the node are enough."** Containers are ephemeral; when Kubernetes restarts or evicts a compromised pod, local filesystem logs are destroyed unless shipped off-node immediately.

## 11. Quick Revision
- **OWASP `A09:2025`** highlights both **logging** (capturing the right events) and **alerting** (detecting and responding in real time).
- Always collect across three planes: **Control Plane** (CloudTrail/K8s Audit), **Network** (VPC Flow + DNS + WAF), and **Workload** (App auth + EDR/Falco).
- Ship logs immediately to an **isolated, WORM-protected Log Archive account** so attackers cannot erase tracks.
- **Never log secrets** (passwords, JWTs, API keys, raw PII) and avoid **log injection** by using structured JSON logging.
- Manage cost and noise by keeping 100% of control-plane logs and enabling data-plane logs selectively on sensitive crown-jewel stores.
- **1-Minute Spoken Interview Answer:** "Cloud logging and monitoring address OWASP A09:2025 by collecting telemetry across the control plane, network plane, and workload plane into a central SIEM for real-time alerting and forensics. Because cloud workloads are ephemeral, logs must be shipped immediately to an isolated, immutable WORM log archive account where compromised workload admins cannot delete them. We combine CloudTrail and Kubernetes audit logs with VPC Flow Logs, DNS logs, and structured application auth events—sanitising secrets and writing high-signal detection rules so we shrink Mean Time to Detect without drowning analysts in noise."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why must cloud logs be shipped to a separate, isolated Log Archive account?</summary>

- **Concise Answer (2–5 sentences):** If logs are stored in the same account where workloads run, an attacker who gains administrative access in that account can disable CloudTrail or delete the log bucket to erase their forensic tracks. Shipping logs in real time to a dedicated Security/Log Archive account—protected by SCPs and S3 Object Lock (WORM)—ensures evidence remains intact even during a full workload account compromise.
- **Go Deeper:** Enable log-file integrity validation (SHA-256 digest chains) so auditors can cryptographically prove no log file was altered or omitted after delivery.
- **Likely Follow-Up:** What if the attacker calls `StopLogging` in the workload account? An SCP should deny `cloudtrail:StopLogging` / `DeleteTrail`, and an EventBridge/SIEM alert should fire immediately if any logging config change is attempted.
- **Common Trap:** Storing CloudTrail logs in an S3 bucket inside the same production account with `AdministratorAccess` able to delete it.
</details>

<details>
<summary>2. [Basic] What is the difference between Control-Plane logs and Data-Plane logs?</summary>

- **Concise Answer (2–5 sentences):** **Control-Plane logs** record administrative and configuration API calls—such as creating an IAM user, modifying a Security Group, or launching an EC2 instance. **Data-Plane logs** record individual read/write operations on the data itself—such as every `s3:GetObject` download or database `SELECT` query. Control-plane logs are low-volume and always enabled; data-plane logs are high-volume and enabled selectively on sensitive resources.
- **Go Deeper:** For example, during a data-exfiltration investigation, Control-Plane logs tell you *who made the bucket public*, while Data-Plane logs tell you *which exact files were downloaded and by which IP*.
- **Likely Follow-Up:** Which one is enabled by default in AWS CloudTrail? Management (Control-Plane) events are enabled by default; S3/Lambda Data events require explicit opt-in.
- **Common Trap:** Turning on Data-Plane logging for every high-traffic public bucket without estimating ingestion costs.
</details>

<details>
<summary>3. [Basic] What information do VPC Flow Logs capture, and what do they NOT capture?</summary>

- **Concise Answer (2–5 sentences):** VPC Flow Logs capture network metadata for IP traffic—source and destination IP, source and destination port, protocol, packet/byte counts, timestamps, and whether the Security Group/NACL `ACCEPT`ed or `REJECT`ed the flow. They do **not** capture packet payloads, HTTP URLs, TLS SNI hostnames, or DNS query names.
- **Go Deeper:** Flow logs are invaluable for spotting port scans (`REJECT` spikes), unexpected outbound data transfers (high `bytes` to an unknown external IP), and verifying firewall rules.
- **Likely Follow-Up:** How do you see *which domain name* a compromised server contacted? Enable **DNS Query Logs** (e.g., Route 53 Resolver Query Logging).
- **Common Trap:** Thinking VPC Flow Logs let you inspect HTTP headers or SQL queries.
</details>

<details>
<summary>4. [Intermediate] What is OWASP `A09:2025` (Security Logging and Alerting Failures), and give three events every web app must log?</summary>

- **Concise Answer (2–5 sentences):** `A09:2025` occurs when applications fail to log security-relevant events, log them without enough context, or fail to monitor and alert on suspicious patterns. Every web app should log: (1) authentication successes and failures (including MFA challenges), (2) authorisation failures (`403 Forbidden`) and privilege/role changes, and (3) high-risk input validation failures or account-recovery actions—each with user ID, UTC timestamp, source IP, and correlation ID.
- **Go Deeper:** Equally important is *what not to log*: never log passwords, session tokens, API keys, or unmasked PII/payment numbers.
- **Likely Follow-Up:** What is "Log Injection" (CRLF injection), and how do you prevent it? When attackers inject `\r\n` newlines into user input (like `username`) to forge fake log entries; prevent it by emitting **structured JSON** logs where newlines are escaped automatically.
- **Common Trap:** Logging `200 OK` requests in `access.log` while never alerting on 500 failed logins per minute from one IP.
</details>

<details>
<summary>5. [Intermediate] Why are DNS Query Logs considered one of the highest-signal, lowest-cost security telemetry sources?</summary>

- **Concise Answer (2–5 sentences):** Almost every network connection—whether a legitimate API call, malware C2 beacon, or data-exfiltration script—starts with a DNS lookup. DNS logs are lightweight compared to full packet capture and immediately expose connections to newly registered domains, known malicious domains on threat-intel feeds, algorithmically generated domains (DGA), and DNS tunnelling (unusually long/high-entropy subdomains).
- **Go Deeper:** Pairing DNS Query Logs with a protective DNS resolver (blocking known malware/phishing domains) turns detection into automated prevention.
- **Likely Follow-Up:** What does DNS tunnelling look like in DNS logs? Repeated `TXT` or `A` queries to abnormally long, Base64/hex-encoded subdomains under a single external domain.
- **Common Trap:** Ignoring internal DNS logs because "we already have VPC Flow Logs."
</details>

<details>
<summary>6. [Intermediate] How do you prevent alert fatigue in a SOC or on-call engineering rotation?</summary>

- **Concise Answer (2–5 sentences):** Alert fatigue happens when rules fire constantly on benign activity, causing responders to ignore real incidents. Prevent it by tuning rules to alert on **correlated, high-confidence behaviours** rather than single raw events, routing low-severity anomalies to enrichment/dashboards instead of pages, suppressing known benign scanners/automation, and reviewing false-positive rates weekly using **Detections-as-Code**.
- **Go Deeper:** For example, don't page on a single failed login; page on 20 failed logins followed by 1 successful login from a new country without MFA, or on `iam:CreateAccessKey` by an unexpected role.
- **Likely Follow-Up:** What metric tracks alert quality? True-Positive-to-False-Positive ratio (precision) per detection rule.
- **Common Trap:** Turning on every default SIEM rule out-of-the-box and paging engineers 50 times a night.
</details>

<details>
<summary>7. [Advanced] An attacker compromises an EC2 instance and uses its IAM role to list and download S3 objects from a new external IP. Which logs catch each step?</summary>

- **Concise Answer (2–5 sentences):** First, **WAF/ALB or EDR/Falco logs** capture the initial exploit or suspicious shell spawn on the EC2 instance. Second, **CloudTrail Control-Plane logs** record `ListBuckets` and `GetCallerIdentity`, while **GuardDuty** (or SIEM correlation) alerts on *Credential Exfiltration*—an EC2 instance-profile IAM token being used from an IP outside AWS EC2! Third, **S3 Data-Plane access logs** record the exact objects downloaded.
- **Go Deeper:** Notice how valuable that CloudTrail + EC2 metadata correlation is: an EC2 instance role's temporary token should *only* ever be used from that EC2 instance's IP; seeing it used from a residential or external VPS IP is a near-100% high-fidelity indicator of SSRF/credential theft.
- **Likely Follow-Up:** What preventive control blocks this even before detection? Enforcing **IMDSv2** on EC2 and adding an IAM condition key (`aws:SourceIp` or `aws:VpcSourceIp`) where feasible.
- **Common Trap:** Relying only on S3 Data logs and missing the stolen EC2 role usage in CloudTrail.
</details>

<details>
<summary>8. [Advanced] How do you design log retention and SIEM architecture to handle both real-time detection and 7-year compliance audits cost-effectively?</summary>

- **Concise Answer (2–5 sentences):** Use a **tiered log pipeline**. Route high-signal security events (CloudTrail, K8s Audit, Auth logs, DNS, WAF) into a **hot SIEM** for 30–90 days for fast correlation and hunting. Simultaneously, stream *all* raw logs (including verbose flow/data logs) into cheap, compressed **cold object storage (S3/Glacier with WORM Object Lock)** for 1–7 years, querying them on demand with serverless SQL (e.g., AWS Athena) only during rare forensic or audit requests.
- **Go Deeper:** Parsing and deduplicating noisy health-check/load-balancer pings before SIEM ingestion can cut SIEM licensing costs by 40–60% without losing any security signal.
- **Likely Follow-Up:** Why keep raw logs in cold storage if they are already in the SIEM? SIEMs often normalise/drop fields or expire after 90 days; raw immutable archives preserve legal chain-of-custody for multi-year investigations.
- **Common Trap:** Ingesting every debug print statement and health-check ping into an expensive per-GB SIEM for 7 years.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A developer writes:
`logger.info("User login failed for: " + req.body.username + " password: " + req.body.password)`
Identify **two** security flaws in this log statement.
- **Solution:**
  1. **Sensitive Data Exposure:** Logging `req.body.password` writes plaintext credentials into log files and SIEMs.
  2. **Log Injection (CRLF):** Concatenating raw `req.body.username` lets an attacker inject `\n` characters to forge fake log lines.
  - **Fix:** Remove the password completely and emit structured JSON: `logger.info({ event: "auth.login.failed", username: req.body.username, ip: req.ip })`.

**Problem 2:** Which log source answers each question? (a) *Who deleted the RDS snapshot?* (b) *Did Pod A reach Port 5432 on Subnet B?* (c) *Which external domain did the compromised container resolve?*
- **Solution:** (a) Control-Plane Audit Log (CloudTrail), (b) VPC Flow Logs, (c) DNS Query Logs.

## 14. Further Reading
- [OWASP Top 10:2025 — A09:2025 Security Logging and Alerting Failures](https://owasp.org/Top10/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final)
- [AWS Security Reference Architecture — Log Archive Account](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/log-archive.html)

---
**Navigation:** [Previous: Network Segmentation](./03-network-segmentation.md) | [Module Index](./README.md) | Next: —
