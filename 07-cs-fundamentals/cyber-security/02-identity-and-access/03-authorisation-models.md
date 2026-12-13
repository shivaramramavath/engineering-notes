# Authorisation Models (DAC, MAC, RBAC, ABAC)

> **Summary:** Authorisation models—DAC, MAC, RBAC, and ABAC—define how a system decides whether an authenticated subject may perform an action on a protected resource.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Security Principles](../00-foundations/03-security-principles.md), [Sessions and JWT](./02-sessions-and-jwt.md) |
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
**Authorisation (AuthZ)** determines *what* an authenticated identity (**Subject**) is permitted to do to a resource (**Object**). The four classic access control models are:
1. **DAC (Discretionary Access Control):** Resource owners decide who can access their resources (e.g., POSIX `chmod` / ACLs, Google Drive "Share" links).
2. **MAC (Mandatory Access Control):** A central security policy enforces access based on **security labels/clearances** (`Top Secret`, `Confidential`), and even resource owners cannot override it (e.g., SELinux, military Bell-LaPadula).
3. **RBAC (Role-Based Access Control):** Permissions are assigned to **Roles** (`Editor`, `BillingAdmin`), and users are assigned to Roles—decoupling people from individual resource permissions.
4. **ABAC (Attribute-Based Access Control):** Dynamic policies evaluate attributes of the **Subject** (department, clearance), **Resource** (owner, classification), **Action** (`read`, `delete`), and **Environment** (time of day, IP, device posture).

## 2. Why It Exists
Assigning direct user-to-resource permissions ($U \times R$) collapses as organisations grow: onboarding a new engineer would require editing thousands of ACLs, and offboarding leaves stray permissions behind. Structured models enforce **Least Privilege** cleanly and prevent **Broken Access Control (`A01:2025`)**—the #1 OWASP web security risk.

## 3. Intuition & Analogy
Think of accessing rooms in a research hospital:
- **DAC:** You own your personal office and can lend a spare key to a colleague at your discretion.
- **MAC:** The bio-containment lab has a badge scanner controlled by the safety board—even the lab director cannot let a visitor in unless the visitor's badge carries the required clearance label.
- **RBAC:** Anyone holding the `Cardiologist` role badge gets access to the cardiology ward and ECG records; when a doctor changes departments, you swap their role instead of re-keying 50 doors.
- **ABAC:** A policy rule states: *"Allow `read` on `PatientRecord` IF `user.role == 'Doctor'` AND `user.department == record.department` AND `time between 08:00–20:00` AND `device.managed == true`."*

## 4. How It Works
Modern cloud and application architectures often evaluate **RBAC** for coarse-grained permissions and **ABAC** (or Relationship-Based Access Control, **ReBAC**) for fine-grained resource/context checks:

```mermaid
flowchart LR
    REQ["Access Request: (Subject, Action, Resource, Context)"] --> PEP["PEP: Policy Enforcement Point (API Gateway / Middleware)"]
    PEP --> PDP["PDP: Policy Decision Point (OPA / Cedar / IAM Engine)"]
    PDP --> PIP["PIP: Policy Information Point (User Roles, Resource Tags, Device Posture)"]
    PIP --> PDP
    PDP -->|"Permit / Deny (Fail-Closed)"| PEP
```

### Key Formal Models (Brief)
- **Bell-LaPadula (MAC — Confidentiality):** *"No read up, no write down"* (prevents Secret data leaking to Unclassified).
- **Biba (MAC — Integrity):** *"No read down, no write up"* (prevents untrusted data corrupting high-integrity data).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DAC** | Discretionary Access Control—owner-controlled ACLs/permissions. |
| **MAC** | Mandatory Access Control—system-enforced labels/clearances that users cannot override. |
| **RBAC** | Role-Based Access Control—permissions grouped into roles; users assigned to roles. |
| **ABAC** | Attribute-Based Access Control—policy rules over subject, resource, action, and environment attributes. |
| **ReBAC** | Relationship-Based Access Control—graph-based permissions (e.g., Google Zanzibar: `user` is `editor` of `folder` containing `doc`). |
| **PEP / PDP** | Policy Enforcement Point (intercepts request) and Policy Decision Point (evaluates policy to Permit/Deny). |
| **Role Explosion** | Anti-pattern in RBAC where fine-grained exceptions create hundreds of hyper-specific roles (`Sales_EU_Q3_ReadOnly`). |

## 6. Worked Example / Numerical
**Permissions Scaling: Direct ACLs (DAC) vs. RBAC vs. ABAC:**
Suppose a company has **500 employees** and **2,000 internal resources** (services, repos, buckets):
1. **Direct User-to-Resource Mapping (naïve DAC):**
   - Worst-case permission entries $= 500 \times 2,000 = \mathbf{1,000,000}$ individual ACL entries to audit and update when someone joins or leaves!
2. **RBAC (10 job roles):**
   - Employees $\rightarrow$ Roles: $500$ assignments.
   - Roles $\rightarrow$ Resources: $10 \times 2,000 = 20,000$ max entries (often far fewer via wildcards/groups).
   - Total mappings drop by **>95%**, and offboarding requires removing 1 user-role link.
3. **ABAC (Tag-based):**
   - A single rule (`user.team == resource.team`) covers **all 500 users and 2,000 resources** dynamically with **1 policy**—automatically granting access when a new team repo is tagged `team: payments` and revoking it if the user transfers teams.

## 7. Advantages, Disadvantages & Trade-Offs
- **DAC:** Simple and flexible for file sharing, but poor central auditability and vulnerable to accidental oversharing ("anyone with the link").
- **MAC:** Highest assurance against misconfiguration/Trojan horses, but rigid and high administrative overhead (used in SELinux, classified networks).
- **RBAC:** Easy to audit ("who has Admin?"), industry standard, but suffers from **role explosion** when context (tenant, region, ownership) matters.
- **ABAC:** Expressive, prevents role explosion, supports time/IP/device context, but harder to audit ("what can Alice access right now?") without simulation tooling.

## 8. Comparison Table
| Dimension | DAC | MAC | RBAC | ABAC |
| :--- | :--- | :--- | :--- | :--- |
| **Who Sets Access?** | Resource owner | Central security admin / OS policy | Security/IAM admin via Roles | Central policy engine via Attributes |
| **Granularity** | Per-user / per-object ACL | Security labels & clearances | Coarse/medium (Roles) | Very fine-grained + contextual |
| **Auditability** | Low (scattered ACLs) | High (strict labels) | **High** (list role members) | Medium (requires policy evaluation) |
| **Risk of Role Explosion** | N/A | Low | **High** | **None** |
| **Examples** | Linux `chmod`, Google Docs sharing | SELinux, AppArmor, Bell-LaPadula | AWS IAM Roles, K8s RBAC | AWS IAM Conditions, OPA/Rego, Cedar |

## 9. Real-World Usage
- **Cloud IAM (AWS/GCP/Azure):** Combines **RBAC** (Roles/Groups) with **ABAC** (Condition keys like `aws:PrincipalTag/Department == aws:ResourceTag/Department`, `aws:SourceIp`, `aws:MultiFactorAuthPresent`).
- **Kubernetes & Microservices:** Kubernetes RBAC controls cluster APIs; **Open Policy Agent (OPA)** or **Cedar** handles ABAC/policy-as-code at API gateways.
- **Cross-Link:** For RBAC/policy enforcement patterns in backend code, see [Auth Patterns — Authorization](../../../06-project-patterns/auth/README.md).

## 10. Common Misconceptions
- **"Authentication and Authorisation are the same."** False. AuthN proves *who* you are (`401 Unauthorized`—ironically named in HTTP); AuthZ checks *what* you can do (`403 Forbidden`).
- **"RBAC alone prevents IDOR (Insecure Direct Object Reference)."** False. Knowing a user has `role: customer` does not stop Customer A from requesting `/orders/999` belonging to Customer B—you must also enforce **object-level ownership** (ABAC/ReBAC check: `order.owner_id == user.id`).
- **"DAC means no permissions exist."** False. DAC has permissions, but *owners* can discretionarily share them with others.

## 11. Quick Revision
- **DAC:** Owner controls ACLs (flexible, weak central control).
- **MAC:** Central mandatory labels/clearances (SELinux, Bell-LaPadula/Biba; rigid, high assurance).
- **RBAC:** Users $\rightarrow$ Roles $\rightarrow$ Permissions (easy to audit, risks **role explosion**).
- **ABAC:** Dynamic policies over Subject + Resource + Action + Environment attributes (scales cleanly, handles context & object ownership).
- **Modern Best Practice:** Combine **RBAC** (coarse capability) + **ABAC/Ownership** (object & context checks) enforced at a **PEP/PDP** with **Fail-Closed** defaults (`A01:2025` prevention).
- **1-Minute Spoken Interview Answer:** "Authorisation models define how systems enforce access control. DAC lets resource owners grant access at their discretion, like file permissions or document sharing, which is flexible but hard to audit centrally. MAC enforces strict system-wide security labels—like SELinux or Bell-LaPadula—that even owners can't override. RBAC groups permissions into roles, making enterprise auditing easy, though fine-grained exceptions can cause role explosion. ABAC solves that by evaluating dynamic attributes of the user, resource, action, and environment—such as checking `user.tenant_id == doc.tenant_id` and device posture. In production APIs, we typically pair RBAC for coarse roles with ABAC for object-level ownership checks."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Distinguish between Authentication (AuthN) and Authorisation (AuthZ) with HTTP status codes.</summary>

- **Concise Answer (2–5 sentences):** **Authentication** verifies *who* the caller is (e.g., validating a password, passkey, or JWT signature); failure returns HTTP **`401 Unauthorized`**. **Authorisation** verifies *whether* that authenticated caller is allowed to perform the requested action on that specific resource; failure returns HTTP **`403 Forbidden`**.
- **Go Deeper:** Returning `404 Not Found` instead of `403 Forbidden` is sometimes used intentionally on private resources to avoid leaking whether an ID exists (enumeration prevention).
- **Likely Follow-Up:** Can a request pass AuthN and still fail AuthZ? *Answer:* Yes—every time a valid logged-in user tries to access an admin endpoint or another user's record.
- **Common Trap:** Mixing up `401` and `403` or skipping AuthZ checks once a valid JWT is verified.
</details>

<details>
<summary>2. [Basic] Compare DAC, MAC, RBAC, and ABAC in one sentence each.</summary>

- **Concise Answer (2–5 sentences):** **DAC** lets resource owners decide who accesses their objects. **MAC** enforces non-bypassable central policies using security labels and clearances. **RBAC** assigns permissions to job roles and users to those roles. **ABAC** evaluates dynamic rules over attributes of the subject, resource, action, and environment.
- **Go Deeper:** Most modern SaaS apps use RBAC + ABAC internally while running on Linux servers protected by MAC (SELinux/AppArmor).
- **Likely Follow-Up:** Which model is Linux `chmod 640 file.txt`? *Answer:* DAC (the file owner can run `chmod 644` anytime).
- **Common Trap:** Confusing MAC (Mandatory Access Control) with a network card's MAC address.
</details>

<details>
<summary>3. [Basic] Why isn't RBAC enough to prevent Broken Access Control (`A01:2025` / IDOR)?</summary>

- **Concise Answer (2–5 sentences):** RBAC typically checks coarse-grained capability (e.g., `role == "user"` can call `GET /invoices/{id}`), which does not verify *which* invoice ID belongs to *which* user. Without an object-level ownership or tenant check (`invoice.owner_id == current_user.id`), any authenticated user can enumerate IDs and read other users' invoices (IDOR / BOLA).
- **Go Deeper:** Object-level checks are a form of **ABAC** (comparing subject `id` to resource `owner_id`) or **ReBAC** (checking ownership relationships).
- **Likely Follow-Up:** What is BOLA in the OWASP API Security Top 10? *Answer:* Broken Object Level Authorization—essentially IDOR in APIs.
- **Common Trap:** Believing `@RequireRole("USER")` on an API route protects per-record data.
</details>

<details>
<summary>4. [Intermediate] What is "Role Explosion" in RBAC, and how does ABAC solve it?</summary>

- **Concise Answer (2–5 sentences):** Role Explosion happens when an RBAC system tries to encode every combination of region, department, project, and clearance into separate roles (e.g., `Finance_EU_ProjectA_Editor`), creating thousands of unmanageable roles. ABAC solves it by keeping a few clean roles (`Editor`) and evaluating dynamic attributes (`user.region == doc.region && user.project == doc.project`) in policy rules.
- **Go Deeper:** AWS IAM explicitly recommends tagging principals and resources (ABAC) to avoid creating separate IAM policies for every microservice team.
- **Likely Follow-Up:** What is the trade-off when moving from pure RBAC to ABAC? *Answer:* Policy auditing becomes harder—answering "list everyone who can delete File X" requires evaluating attribute combinations rather than reading one role table.
- **Common Trap:** Creating one role per user or per customer tenant in RBAC.
</details>

<details>
<summary>5. [Intermediate] Explain the PEP / PDP architecture in policy-based access control.</summary>

- **Concise Answer (2–5 sentences):** The **PEP (Policy Enforcement Point)** sits in the request path (e.g., API gateway or middleware), intercepts every call, and asks the **PDP (Policy Decision Point)** (e.g., Open Policy Agent) whether the request is permitted. The PDP evaluates policies using attributes from **PIPs (Policy Information Points)** and returns `Permit` or `Deny` for the PEP to enforce.
- **Go Deeper:** Separating PEP from PDP decouples authorisation logic from business code, enabling consistent enforcement and central policy auditing across polyglot microservices.
- **Likely Follow-Up:** How should the PEP behave if the PDP is unreachable? *Answer:* Fail closed (`Deny` / `503`), per Fail-Safe Defaults.
- **Common Trap:** Putting complex authorisation `if/else` logic inconsistently inside every controller instead of centralising policy evaluation.
</details>

<details>
<summary>6. [Intermediate] Explain Bell-LaPadula vs. Biba in Mandatory Access Control.</summary>

- **Concise Answer (2–5 sentences):** **Bell-LaPadula** protects **Confidentiality** with *"no read up, no write down"*—a Secret user cannot read Top Secret files, and cannot write Secret info down to an Unclassified file. **Biba** protects **Integrity** with *"no read down, no write up"*—a high-integrity process cannot read untrusted low-integrity input, and a low-integrity user cannot overwrite high-integrity records.
- **Go Deeper:** Notice they are duals of each other—Bell-LaPadula prevents downward *confidentiality* leaks, while Biba prevents upward *integrity* contamination.
- **Likely Follow-Up:** Give a modern Linux example of MAC. *Answer:* SELinux or AppArmor confining a web server process so even if compromised as `www-data`, it cannot read `/etc/shadow` or write outside `/var/www`.
- **Common Trap:** Mixing up "no read up / no write down" (Bell-LaPadula) with "no read down / no write up" (Biba).
</details>

<details>
<summary>7. [Advanced] What is ReBAC (Relationship-Based Access Control), and when do you use it over RBAC/ABAC?</summary>

- **Concise Answer (2–5 sentences):** ReBAC models permissions as a directed graph of relationships between subjects and objects (e.g., `Alice` is `owner` of `Folder1`, which is `parent` of `Doc9`, so `Alice` inherits edit rights on `Doc9`). It is ideal for collaborative SaaS apps (Google Drive, GitHub orgs/repos, Notion) where nested hierarchy and shared-folder inheritance are awkward in flat RBAC or stateless ABAC.
- **Go Deeper:** Google's Zanzibar paper popularised ReBAC at scale using relation tuples and consistency tokens ("zookies") to avoid stale-permission races.
- **Likely Follow-Up:** What is the main operational challenge of ReBAC? *Answer:* Maintaining low-latency graph traversal and cache consistency across distributed replicas when permissions change.
- **Common Trap:** Trying to cram deeply nested folder/team sharing hierarchies into JWT claims.
</details>

<details>
<summary>8. [Advanced] How do you avoid stale-permission bugs when combining JWTs with RBAC/ABAC?</summary>

- **Concise Answer (2–5 sentences):** Do not embed mutable fine-grained permissions inside long-lived JWTs; keep JWTs short-lived (5–15 min) with minimal identity claims (`sub`, `tenant_id`), and evaluate live roles/attributes at the PDP/database layer—or trigger immediate token/session invalidation on permission downgrades.
- **Go Deeper:** If an admin demotes a user from `Admin` to `Viewer` at 10:00, a 1-hour JWT carrying `role: admin` would otherwise keep working until 11:00 (violating Complete Mediation).
- **Likely Follow-Up:** What if a microservices architecture needs fast local checks without calling the central database on every request? *Answer:* Use ultra-short JWTs (1–5 min) for low-risk reads, and enforce live PDP/DB checks for sensitive mutations/admin actions.
- **Common Trap:** Packing 500 permission strings into a JWT payload and trusting them for hours.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Choose the best primary access control model (DAC, MAC, RBAC, ABAC, or ReBAC) for each requirement:
1. A classified government server where even file owners cannot downgrade a `Secret` document to `Public`.
2. A SaaS document editor with nested folders, teams, and per-document share permissions.
3. A multi-tenant B2B API where users only access records matching `user.tenant_id == record.tenant_id` during business hours from managed laptops.

<details>
<summary>Solution</summary>

1. **MAC** (non-overridable central labels).
2. **ReBAC** (hierarchical relationship graph).
3. **ABAC** (subject, resource, and environmental attributes).
</details>

**Problem 2:** An endpoint `DELETE /api/v1/projects/{projectId}` checks `@RequireRole("MANAGER")`. Is this secure? Explain why or why not.

<details>
<summary>Solution</summary>

- **No.** Checking only `role == "MANAGER"` (RBAC) allows a Manager from **Company A** (or Team A) to delete a project belonging to **Company B** (**IDOR / BOLA / Broken Access Control `A01:2025`**).
- **Fix:** Add an **ABAC/ownership check** verifying `project.tenant_id == current_user.tenant_id` and `current_user` manages that specific project.
</details>

## 14. Further Reading
- [NIST RBAC Standard (INCITS 359 / NIST)](https://csrc.nist.gov/projects/role-based-access-control)
- [NIST SP 800-162: Guide to Attribute Based Access Control (ABAC)](https://csrc.nist.gov/pubs/sp/800/162/final)
- [OWASP Top 10:2025 (`A01:2025` Broken Access Control)](https://owasp.org/Top10/)
- [Auth Patterns (`06-project-patterns/auth/`)](../../../06-project-patterns/auth/README.md)

---
**Navigation:** [Previous: Sessions and JWT](./02-sessions-and-jwt.md) | [Module Index](./README.md) | [Next: Kerberos Overview](./04-kerberos-overview.md)
