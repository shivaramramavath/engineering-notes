# Cloud Shared Responsibility Model

> **Summary:** The Shared Responsibility Model defines the security boundary between a cloud service provider (CSP)—responsible for security *of* the cloud—and the customer—responsible for security *in* the cloud—shifting based on IaaS, PaaS, and SaaS service models.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Security Principles](../00-foundations/03-security-principles.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
The **Shared Responsibility Model** is the contractual and operational division of security duties between a **Cloud Service Provider (CSP)** (AWS, Azure, GCP) and the **Customer**:
- **CSP (Security *of* the Cloud):** Physical data centres, hardware, network fabric, hypervisors, and managed control planes.
- **Customer (Security *in* the Cloud):** Customer data, identity and access management (IAM), encryption configuration, OS/app patching (depending on tier), network firewall rules, and endpoint/client security.

Crucially, **customer data, IAM, and endpoint security remain the customer's responsibility across *all* cloud models** (IaaS, PaaS, and SaaS).

## 2. Why It Exists
Moving to the cloud does not outsource security accountability. Many high-profile cloud breaches occur because customers assume "AWS/Azure/GCP handles security" and leave storage buckets public, IAM roles overly permissive, or OS kernels unpatched (`A02:2025` Security Misconfiguration). The Shared Responsibility Model eliminates ambiguity so teams know exactly which controls they must configure, patch, and monitor.

## 3. Intuition & Analogy
Think of **housing options**:
- **On-Premises (Owning a House):** You fix the roof, lock the doors, mow the lawn, and insure your furniture.
- **IaaS (Renting an Unfurnished Apartment):** The landlord (CSP) maintains the building structure, plumbing, and lobby security. You (Customer) lock your front door, install curtains, and patch/maintain everything inside your apartment.
- **PaaS (Staying in a Serviced Hotel Suite):** Housekeeping (CSP) maintains the appliances and utilities; you still decide who gets a room key (IAM) and lock your valuables in the safe (data classification/encryption).
- **SaaS (Taking a Taxi/Uber):** The driver handles the car and maintenance; you still wear your seatbelt, verify the destination, and guard your wallet (data & user access).

## 4. How It Works
As you move from **On-Premises -> IaaS -> PaaS -> SaaS**, the CSP absorbs more infrastructure layers, while the customer retains ownership of **Data, IAM, and Client/Endpoint** controls.

```mermaid
flowchart TD
    subgraph Stack["Responsibility Shift Across Cloud Models"]
        direction LR
        OnPrem["On-Premises<br/>Customer: All Layers"] --> IaaS["IaaS (EC2/VMs)<br/>CSP: Physical, Hypervisor<br/>Customer: OS, Runtime, App, IAM, Data"]
        IaaS --> PaaS["PaaS (RDS/App Engine)<br/>CSP: + OS, DB Engine<br/>Customer: App Config, Network Rules, IAM, Data"]
        PaaS --> SaaS["SaaS (M365/Salesforce)<br/>CSP: + App Code, Infra<br/>Customer: Tenant Config, IAM/MFA, Data"]
    end
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Security *of* the Cloud** | CSP's duty to protect physical facilities, hardware, virtualisation layer, and managed service infrastructure. |
| **Security *in* the Cloud** | Customer's duty to configure, patch, and protect workloads, identities, networks, and data hosted on the cloud. |
| **IaaS (Infrastructure as a Service)** | Raw virtual compute, storage, and networking (e.g., AWS EC2, Azure VMs, GCE). |
| **PaaS (Platform as a Service)** | Managed runtimes and databases where the CSP patches the OS and engine (e.g., AWS RDS, Cloud Run, Heroku). |
| **SaaS (Software as a Service)** | Complete hosted applications (e.g., Google Workspace, Salesforce, GitHub); customer manages users, roles, and data. |
| **CSPM (Cloud Security Posture Management)** | Tooling that continuously audits customer cloud configurations against best practices (e.g., CIS Benchmarks). |

## 6. Worked Example / Numerical
**Scenario:** An engineering team deploys a PostgreSQL database in two ways:
1. **Self-hosted on IaaS (EC2/VM):** Customer must patch Linux OS (`apt upgrade`), patch PostgreSQL minor versions, configure OS firewall (`ufw`/Security Group), enable disk encryption, manage backups, and control IAM/DB users (**6 operational security tasks**).
2. **Managed PaaS (AWS RDS / Cloud SQL):** CSP handles Linux OS patching, PostgreSQL engine patching, and underlying host isolation. Customer still configures Security Group ingress (no `0.0.0.0/0:5432`), KMS encryption key choice, SSL/TLS enforcement (`rds.force_ssl`), backup retention, and IAM/DB user permissions (**4 configuration/IAM tasks**, **0 OS/engine patching tasks**).

Notice how PaaS eliminates OS patching toil, **not** network exposure or IAM responsibility—a publicly accessible RDS instance with weak passwords is still a customer breach.

## 7. Advantages, Disadvantages & Trade-Offs
| Model | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **IaaS** | Full OS/kernel control; custom security agents/hardening. | Highest customer patching and configuration burden. |
| **PaaS** | Eliminates OS/runtime patching; faster compliance. | Less OS-level visibility; still requires strict IAM, network, and app security. |
| **SaaS** | Minimal infrastructure management; built-in availability. | Limited control over underlying architecture; high risk of tenant misconfiguration and OAuth app sprawl (needs SSPM). |

## 8. Comparison Table
| Layer | On-Premises | IaaS | PaaS | SaaS |
| :--- | :---: | :---: | :---: | :---: |
| **Data & Classification** | Customer | Customer | Customer | Customer |
| **IAM & Endpoints** | Customer | Customer | Customer | Customer |
| **Application & Config** | Customer | Customer | Customer / Shared | CSP (App) / Customer (Config) |
| **OS & Runtime Patching** | Customer | Customer | CSP | CSP |
| **Network Controls** | Customer | Customer | Shared | CSP |
| **Physical & Hypervisor** | Customer | CSP | CSP | CSP |

## 9. Real-World Usage
- **Compliance Audits (SOC 2 / ISO 27001):** Auditors distinguish between **inherited controls** (you download the CSP's SOC 2 Type II report to cover physical data-centre security) and **customer-implemented controls** (you must prove your own IAM MFA, encryption, and logging).
- **CSPM & SSPM:** Organisations deploy CSPM (for AWS/Azure/GCP) and SaaS Security Posture Management (SSPM, for M365/Slack/Salesforce) to continuously detect customer-side misconfigurations.
- **Serverless / Containers (FaaS / Managed K8s):** Even in AWS Lambda or EKS/GKE, customers own function code, third-party dependencies (`A03:2025`), IAM execution roles, and Kubernetes RBAC/network policies.

## 10. Common Misconceptions
- **"Our cloud provider is SOC 2 / PCI compliant, so our app is compliant."** Compliance is *shared*: you inherit physical/hypervisor compliance, but you fail the audit immediately if your S3 buckets are public or your app lacks access control.
- **"In SaaS, we have zero security responsibilities."** You still own user provisioning/offboarding, MFA enforcement, role permissions, third-party OAuth app approvals, and data-loss prevention.
- **"The CSP backs up our data automatically against ransomware or accidental deletion."** Cloud availability SLAs protect against *hardware* failure, not customer-initiated `DELETE` commands or ransomware encryption—immutable, cross-account backups are the customer's job.

## 11. Quick Revision
- **CSP** = Security **of** the cloud (physical, hardware, hypervisor, managed control plane).
- **Customer** = Security **in** the cloud (data, IAM, endpoints, configurations, and OS/app depending on tier).
- **Data, IAM, and Client/Endpoint** are *always* the customer's responsibility across IaaS, PaaS, and SaaS.
- **IaaS** = customer patches OS; **PaaS** = CSP patches OS/runtime, customer secures app/config/network; **SaaS** = CSP runs app, customer secures tenant config/users/data.
- **1-Minute Spoken Interview Answer:** "The Shared Responsibility Model splits security into security *of* the cloud—handled by the cloud provider—and security *in* the cloud—handled by the customer. The provider always secures physical data centres, hardware, and the virtualisation layer, while the customer always owns data classification, IAM, and endpoint access. As you move from IaaS to PaaS to SaaS, the provider absorbs OS and runtime patching, but the customer still remains accountable for misconfigurations like public storage buckets, overly permissive IAM roles, and unencrypted data."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain "Security of the Cloud" vs. "Security in the Cloud."</summary>

- **Concise Answer (2–5 sentences):** "Security *of* the cloud" is the cloud provider's responsibility to protect the underlying infrastructure—physical data centres, servers, storage hardware, network fabric, and hypervisors. "Security *in* the cloud" is the customer's responsibility to protect what they put on that infrastructure—data encryption, IAM permissions, firewall/security group rules, and OS or application patching depending on the service model.
- **Go Deeper:** Even when using a managed service, the customer is still responsible for *configuring* that service securely (e.g., disabling public access on an S3 bucket or enforcing TLS on an RDS instance).
- **Likely Follow-Up:** Which layers are *never* transferred to the CSP, even in SaaS? Customer data, user identities/IAM, and client endpoints.
- **Common Trap:** Assuming "the cloud is secure" means you don't need to configure firewalls, encryption, or IAM.
</details>

<details>
<summary>2. [Basic] How does OS patching responsibility change between IaaS (e.g., EC2) and PaaS (e.g., RDS)?</summary>

- **Concise Answer (2–5 sentences):** In IaaS, the customer provisions the virtual machine and is responsible for patching the guest operating system, middleware, and application. In PaaS, the cloud provider manages and patches the underlying OS and database/runtime engine, while the customer focuses on configuring the service securely (network access, IAM, TLS, and application data).
- **Go Deeper:** Note that in PaaS, the customer must still schedule maintenance windows and test major version upgrades so automated patches don't cause unexpected downtime.
- **Likely Follow-Up:** What about managed Kubernetes (EKS/GKE)? The CSP manages the Kubernetes control plane, while the customer typically manages worker node OS patches (unless using serverless nodes like Fargate/Autopilot), cluster RBAC, and container images.
- **Common Trap:** Thinking PaaS means the CSP also fixes SQL injection in your application queries.
</details>

<details>
<summary>3. [Basic] If a customer leaves an S3 bucket or Azure Blob container publicly readable and data leaks, who is responsible?</summary>

- **Concise Answer (2–5 sentences):** The **customer** is responsible. The cloud provider ensures the storage service itself functions reliably and securely, while the customer controls bucket policies, ACLs, and public-access blocks. Leaving a bucket public is a classic customer-side misconfiguration (`A02:2025`).
- **Go Deeper:** Cloud providers now enable "Block Public Access" by default on new buckets to provide safer defaults, and organisations enforce this organisation-wide using SCPs or Azure Policy.
- **Likely Follow-Up:** How can an organisation prevent this across 100 developer accounts? Enable account-level Block Public Access and enforce a preventative Service Control Policy (SCP) denying `s3:PutBucketPublicAccessBlock` removals.
- **Common Trap:** Blaming the CSP for offering a public-bucket feature (public buckets are legitimately used for static websites/CDNs).
</details>

<details>
<summary>4. [Intermediate] What are "inherited controls" in cloud compliance audits?</summary>

- **Concise Answer (2–5 sentences):** Inherited controls are security controls managed entirely by the cloud provider—such as physical badge access, HVAC, CCTV, and hardware disposal—which the customer inherits by reviewing the CSP's third-party attestation reports (e.g., SOC 2 Type II or ISO 27001). The customer does not audit the CSP's data centre physically, but must still implement and prove all customer-side controls.
- **Go Deeper:** Hybrid controls (like logging or patching) are shared: the CSP provides the capability (CloudTrail / KMS), and the customer must enable, configure, and monitor it.
- **Likely Follow-Up:** Can you inherit PCI-DSS compliance for your entire web app just by hosting on a PCI-certified cloud? No—you only inherit the physical/infrastructure layer; your app code, cardholder data encryption, and access controls still require assessment.
- **Common Trap:** Telling an auditor "AWS is ISO 27001 certified, so we don't need an access control policy."
</details>

<details>
<summary>5. [Intermediate] What is the customer's responsibility in a SaaS application like Microsoft 365 or Salesforce?</summary>

- **Concise Answer (2–5 sentences):** Even in SaaS, the customer owns tenant security configuration, identity and access management (enforcing MFA, SSO, and least-privilege admin roles), user onboarding/offboarding, third-party OAuth app/integration approvals, and data governance (DLP, sharing policies, backups). The CSP secures the SaaS application code, database, and underlying cloud infrastructure.
- **Go Deeper:** Over-privileged third-party OAuth apps ("shadow SaaS") and disabled MFA are the leading causes of SaaS compromises.
- **Likely Follow-Up:** What tool category monitors SaaS misconfigurations? SSPM (SaaS Security Posture Management).
- **Common Trap:** Believing SaaS requires zero security engineering or monitoring.
</details>

<details>
<summary>6. [Intermediate] How does responsibility shift in Serverless (FaaS like AWS Lambda) compared to Containers on VMs?</summary>

- **Concise Answer (2–5 sentences):** With containers on VMs, the customer patches the host OS, container runtime (containerd), Kubernetes worker nodes, container base images, and app code. With Serverless/FaaS, the CSP manages the host OS, runtime patching, and scaling isolation, leaving the customer responsible for function code, third-party libraries (`A03:2025`), least-privilege execution IAM roles, event-input validation, and secrets handling.
- **Go Deeper:** Notice that even in serverless, an overly permissive IAM role (`lambda:*` or `s3:*`) or a vulnerable dependency inside the deployment zip can compromise the account.
- **Likely Follow-Up:** Does serverless eliminate DDoS or cost-exhaustion risks? No—unauthenticated public endpoints can trigger massive function invocations ("denial of wallet"), requiring API Gateway throttling and concurrency limits.
- **Common Trap:** Assuming serverless functions don't need IAM least privilege or SCA dependency scanning.
</details>

<details>
<summary>7. [Advanced] Why are cloud backups and disaster recovery still a customer responsibility despite CSP high-availability guarantees?</summary>

- **Concise Answer (2–5 sentences):** CSPs design storage and managed databases for hardware durability and availability (e.g., multi-AZ replication), meaning a failed disk won't lose your data. However, if an attacker or buggy script deletes records or encrypts an S3 bucket, that deletion replicates across all availability zones instantly. Customers must configure immutable backups (Object Lock/WORM), versioning, and cross-account/cross-region replication to survive logical corruption or account compromise.
- **Go Deeper:** Storing backups in a separate isolated AWS/Azure/GCP account with strict SCPs prevents an attacker who compromises the primary workload account from deleting the backups too.
- **Likely Follow-Up:** What is "ransomware-resistant backup" in the cloud? Backups stored in a separate security-owned account with WORM (Write-Once-Read-Many) retention locks that even root cannot delete before expiry.
- **Common Trap:** Confusing Multi-AZ high availability with point-in-time, air-gapped backups.
</details>

<details>
<summary>8. [Advanced] During a suspected security incident on an IaaS VM, what forensic boundaries does the Shared Responsibility Model impose?</summary>

- **Concise Answer (2–5 sentences):** The customer has full access to guest OS logs, memory snapshots, disk volumes, and VPC flow/CloudTrail logs, and is responsible for collecting them. The customer does *not* have access to the underlying physical host, hypervisor logs, or neighbouring tenants' data; if a hypervisor-level issue is suspected, the customer must engage the CSP's security team via support/incident channels.
- **Go Deeper:** Furthermore, cloud providers have Acceptable Use / penetration testing policies: customers can scan their own IaaS endpoints (within policy), but cannot probe shared CSP infrastructure or other tenants.
- **Likely Follow-Up:** What is the fastest way to preserve forensic evidence on a compromised cloud VM? Snapshot its EBS/disk volume, isolate its Security Group (block egress/ingress except forensic collector), and capture memory before terminating.
- **Common Trap:** Immediately terminating a compromised instance in an auto-scaling group before snapshotting disk/memory or capturing volatile logs.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Assign responsibility (**CSP**, **Customer**, or **Shared**) for an application running on **AWS RDS (PaaS)** and **EC2 (IaaS)**:
1. Physical security of the data centre.
2. Patching the EC2 Ubuntu Linux kernel.
3. Patching the RDS PostgreSQL database engine.
4. Enforcing MFA on developer console logins.
- **Solution:** (1) CSP, (2) Customer, (3) CSP, (4) Customer.

**Problem 2:** A startup migrates its self-hosted MySQL on EC2 to a managed PaaS database. Which two security risks remain completely unchanged and still require engineering effort?
- **Solution:** (1) **Network exposure & encryption in transit** (ensuring the DB isn't open to `0.0.0.0/0` and requires TLS), and (2) **IAM / DB access control & application SQL injection** (least-privilege DB users and parameterised queries).

## 14. Further Reading
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Microsoft Azure — Shared Responsibility in the Cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
- [Google Cloud — Shared Responsibilities and Shared Fate](https://cloud.google.com/architecture/framework/security/shared-responsibility)
- [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/publications/detail/sp/800-145/final)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Cloud IAM](./01-cloud-iam.md)
