# Cloud IAM (Identity and Access Management)

> **Summary:** Cloud IAM is the control plane for authenticating human and machine identities and authorising every API call across cloud resources using least-privilege policies, temporary credentials, and organisational guardrails.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Shared Responsibility](./00-shared-responsibility.md), [RBAC & ABAC](../02-identity-and-access/03-authorisation-models.md) |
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
**Cloud Identity and Access Management (IAM)** is the centralised authorisation fabric of a cloud provider (AWS IAM, Azure RBAC / Entra ID, GCP IAM). Unlike traditional on-premises networks where firewalls were the main perimeter, **in the cloud, identity is the primary security perimeter**: every action—creating a VM, reading an S3 object, invoking a serverless function—is a signed API call evaluated by IAM.

## 2. Why It Exists
In dynamic cloud environments, IP addresses change constantly and infrastructure is created via APIs. Cloud IAM exists to:
1. **Enforce Least Privilege:** Grant each user or service *only* the exact actions on *only* the exact resources needed.
2. **Eliminate Long-Lived Keys:** Use federated SSO for humans and temporary role assumptions (STS/OIDC) for workloads.
3. **Prevent Privilege Escalation & Lateral Movement:** Bound maximum permissions across accounts using organisational guardrails (SCPs, Permission Boundaries).

## 3. Intuition & Analogy
Think of Cloud IAM as an **airport security and badge system**:
- **Root Account** is the airport owner's master key—locked in a bank vault with hardware MFA, never used for daily work.
- **IAM Roles (Temporary Credentials)** are visitor/crew day-passes issued at the desk for a specific terminal and shift, expiring automatically after a few hours.
- **Service Control Policies (SCPs)** are building-wide fire-code laws (e.g., *"Nobody in any terminal may disable security cameras"*): even if a local terminal manager tries to grant that permission, the building-wide rule overrides and denies it.

## 4. How It Works
Cloud IAM evaluates every API request using an **explicit-deny-first** policy evaluation pipeline:

```mermaid
flowchart TD
    Req["API Request<br/>(Principal, Action, Resource, Context)"] --> ExplicitDeny{"Explicit Deny in<br/>SCP / Boundary / Policy?"}
    ExplicitDeny -- Yes --> Deny["DENY (Stops Immediately)"]
    ExplicitDeny -- No --> OrgAllow{"Allowed by Org SCP /<br/>Permission Boundary?"}
    OrgAllow -- No --> ImplicitDeny["IMPLICIT DENY"]
    OrgAllow -- Yes --> IdentityAllow{"Explicit Allow in<br/>Identity or Resource Policy?"}
    IdentityAllow -- Yes --> Allow["ALLOW"]
    IdentityAllow -- No --> ImplicitDeny
```

Key evaluation principles:
1. **Default Deny:** By default, all requests are implicitly denied.
2. **Explicit Deny Wins Always:** A single `Deny` statement anywhere (SCP, Resource Policy, Identity Policy, Session Policy) overrides any number of `Allow` statements.
3. **Intersection of Guardrails:** A principal can only perform an action if **all** applicable layers allow it (Org SCP **AND** Permission Boundary **AND** Identity/Resource Policy).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Principal** | The human user, federated SSO identity, or workload/service role making a request. |
| **IAM Role / Service Principal** | An identity with attachable permissions that is *assumed* temporarily rather than having a permanent password or static key. |
| **STS (Security Token Service)** | The service that issues short-lived, temporary credentials (`AccessKey`, `SecretKey`, `SessionToken`). |
| **Service Control Policy (SCP)** | Organisation-level guardrail setting the *maximum* possible permissions for member accounts (does not grant permissions by itself). |
| **Permission Boundary** | An IAM guardrail attached to a role/user limiting the max permissions that identity can ever receive, preventing privilege escalation. |
| **Resource-Based Policy** | A policy attached directly to a resource (e.g., S3 bucket policy, KMS key policy) specifying who can access it. |
| **Confused Deputy Problem** | When a privileged intermediary service is tricked by a less-privileged caller into misusing its permissions (mitigated with `SourceArn`/`ExternalId`). |

## 6. Worked Example / Numerical
**Scenario:** Evaluating a cross-service request using AWS-style policy logic.
A developer role `DevRole` has:
- **Account SCP:** Allows all `s3:*` except `s3:DeleteBucket` (Explicit `Deny` on `s3:DeleteBucket`).
- **Permission Boundary on `DevRole`:** Allows `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`.
- **Identity Policy on `DevRole`:** Allows `s3:*` on `arn:aws:s3:::app-logs/*`.

Now evaluate two requests from `DevRole`:
1. **`s3:GetObject` on `app-logs/2026.log`:**
   - Explicit Deny? **No.**
   - Allowed by SCP? **Yes** (`s3:*` minus `DeleteBucket`).
   - Allowed by Permission Boundary? **Yes** (`s3:GetObject` is listed).
   - Allowed by Identity Policy? **Yes.**
   - **Result: ALLOW.**
2. **`s3:PutBucketPolicy` on `app-logs`:**
   - Explicit Deny? **No.**
   - Allowed by SCP? **Yes.**
   - Allowed by Permission Boundary? **No** (only `Get/Put/DeleteObject` are in the boundary).
   - **Result: IMPLICIT DENY** (even though the Identity Policy had `s3:*`!).

## 7. Advantages, Disadvantages & Trade-Offs
| Practice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Temporary Roles + SSO (No Static Users)** | Zero long-lived keys to leak; central offboarding via IdP. | Requires IdP/OIDC setup and short session refresh handling. |
| **Fine-Grained Least Privilege** | Minimises blast radius of a compromised workload. | Harder to author and maintain; requires IAM Access Analyzer / CloudTrail testing. |
| **Org Guardrails (SCPs + Boundaries)** | Prevents accidental admin escalation across dozens of accounts. | Overly broad SCPs can accidentally break legitimate cloud-service operations if not tested in audit mode first. |

## 8. Comparison Table
| Cloud Provider | Identity for Humans | Workload Identity | Org Guardrail |
| :--- | :--- | :--- | :--- |
| **AWS** | IAM Identity Center (SSO) | IAM Roles (IRSA / Pod Identity / EC2 Instance Profile) | AWS Organizations SCPs |
| **Microsoft Azure** | Microsoft Entra ID (Azure AD) | Managed Identities (System / User-Assigned) | Azure Management Groups & Azure Policy |
| **Google Cloud (GCP)** | Cloud Identity / Google Workspace | Service Accounts + Workload Identity Federation | Organization Policy Constraints |

## 9. Real-World Usage
- **Multi-Account Isolation:** Enterprises separate `prod`, `staging`, `dev`, and `security-logs` into distinct cloud accounts/projects, using SCPs to forbid member accounts from disabling CloudTrail or leaving the organisation.
- **Kubernetes Pod Identity (IRSA / Workload Identity):** Instead of giving every pod on a node the node's broad IAM permissions, each Kubernetes `ServiceAccount` maps to a dedicated, least-privilege Cloud IAM Role via OIDC.
- **Just-in-Time (JIT) Break-Glass Access:** Engineers have read-only access by default and request time-boxed (e.g., 2-hour) elevated access with a ticket justification and MFA re-prompt for production changes.

## 10. Common Misconceptions
- **"An SCP grants permissions to users in an account."** False—SCPs are *filters* (maximum permission boundaries); an identity still needs an explicit `Allow` in its own identity/resource policy.
- **"Putting `NotAction` or `*` in a role is fine for internal apps."** Wildcard permissions (`iam:*`, `s3:*`) allow trivial privilege escalation (e.g., `iam:PassRole` + `lambda:CreateFunction` can escalate to admin).
- **"Root account is only needed for billing, so we can leave MFA off."** The root account has unrestricted power over the entire account; it must have hardware MFA, a strong unique password, and zero active access keys.

## 11. Quick Revision
- In the cloud, **identity is the primary perimeter**—every action is an authenticated, authorised API call.
- Policy evaluation is **Default Deny**, and **Explicit Deny always wins**.
- Never use static IAM access keys or the root account for workloads or daily engineering—use **SSO/federation** for humans and **IAM Roles / Managed Identities** for workloads.
- Use **SCPs** and **Permission Boundaries** to cap maximum permissions and prevent privilege escalation (e.g., restricting `iam:PassRole`).
- Mitigate the **Confused Deputy** problem using condition keys like `aws:SourceArn` and `sts:ExternalId`.
- **1-Minute Spoken Interview Answer:** "Cloud IAM is the authorisation layer that governs every API call in a cloud environment, making identity the primary perimeter. Requests are evaluated as default-deny, where any explicit deny overrides all allows, and permissions are bounded by organisational guardrails like SCPs and permission boundaries. Best practice is to lock away the root account with hardware MFA, federate human users through SSO with MFA, and give workloads temporary credentials via IAM roles or OIDC workload identity rather than static keys. We also enforce least privilege and guard against privilege escalation and confused-deputy attacks using condition keys."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between an IAM User (with static access keys) and an IAM Role?</summary>

- **Concise Answer (2–5 sentences):** An IAM User is a permanent identity with long-lived credentials (password or static access key/secret key) that do not expire automatically. An IAM Role is an identity with no permanent credentials; instead, trusted humans or workloads assume the role via STS to receive short-lived temporary security tokens that rotate automatically. Roles are strongly preferred because leaked temporary tokens expire quickly.
- **Go Deeper:** For human engineers, modern clouds use federated SSO (AWS IAM Identity Center, Entra ID) which maps corporate IdP groups directly to IAM Roles—avoiding IAM Users altogether.
- **Likely Follow-Up:** When is an IAM User still seen? Mostly in legacy third-party integrations that do not yet support OIDC or cross-account `AssumeRole`.
- **Common Trap:** Creating an IAM User for every developer and every EC2/Kubernetes pod.
</details>

<details>
<summary>2. [Basic] Explain the cloud IAM policy evaluation order when both an Allow and a Deny exist.</summary>

- **Concise Answer (2–5 sentences):** Cloud IAM starts with an **implicit deny** by default. It then checks all applicable policies (SCPs, permission boundaries, identity policies, resource policies, session policies): if **any** policy contains an **explicit Deny** matching the request, the request is immediately denied. Otherwise, the request is allowed only if every required boundary layer (SCP, permission boundary, and identity/resource policy) grants an explicit **Allow**.
- **Go Deeper:** One nuance in AWS: within the *same* account, either an identity policy *or* a resource policy can grant the Allow (unless an explicit Deny exists). Across *different* accounts, **both** the caller's identity policy and the target's resource policy must allow it.
- **Likely Follow-Up:** Does an SCP grant permissions? No—an SCP only sets the ceiling (maximum allowed permissions).
- **Common Trap:** Thinking a specific `Allow` on an IAM user overrides a broader `Deny` in an SCP.
</details>

<details>
<summary>3. [Basic] Why must the cloud Root Account be locked down, and how do you secure it?</summary>

- **Concise Answer (2–5 sentences):** The root account has unrestricted access to all resources, billing, and account closure, and it cannot be restricted by IAM identity policies. To secure it, delete all root access keys, enable hardware/phishing-resistant MFA (FIDO2/WebAuthn), use a unique high-entropy password stored in a break-glass vault, and never use it for daily operations.
- **Go Deeper:** In multi-account setups, AWS Organizations can also centrally restrict root user capabilities on member accounts (Root Access Management).
- **Likely Follow-Up:** What should trigger an immediate alert on the root account? *Any* root login or API usage should fire a high-severity alert to the security team via CloudTrail/SIEM.
- **Common Trap:** Sharing root credentials across the DevOps team "for convenience."
</details>

<details>
<summary>4. [Intermediate] What is the "Confused Deputy" problem in Cloud IAM, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** The Confused Deputy problem occurs when a high-privilege service (like a third-party SaaS monitor or an AWS service) is tricked by a lower-privileged attacker into accessing another customer's or tenant's resources using the intermediary's broad trust relationship. You prevent it in cross-account roles by requiring a unique secret `sts:ExternalId` provided by the third party, and in cloud-service roles by constraining `aws:SourceArn` and `aws:SourceAccount` in the trust policy.
- **Go Deeper:** Without `SourceAccount` on an S3-to-Lambda or SNS trust policy, another AWS customer who guesses your resource ARN could potentially trigger your service or write to your bucket.
- **Likely Follow-Up:** Should the customer or the SaaS vendor generate the `ExternalId`? The **SaaS vendor** should generate a unique, unguessable `ExternalId` per customer tenant so one customer cannot guess another's ID.
- **Common Trap:** Thinking `ExternalId` is a secret password meant to hide from the vendor—it is a tenant-binding identifier to prevent cross-tenant confusion.
</details>

<details>
<summary>5. [Intermediate] How can `iam:PassRole` lead to privilege escalation if granted with a wildcard (`*`)?</summary>

- **Concise Answer (2–5 sentences):** `iam:PassRole` lets a user attach an IAM role to a cloud service (like EC2, Lambda, or Glue). If a developer has `iam:PassRole` on `*` plus `lambda:CreateFunction` and `lambda:InvokeFunction`, they can create a new Lambda function, pass an `AdministratorAccess` role to it, and have the Lambda code create an admin key for them—escalating to full account admin.
- **Go Deeper:** Always scope `iam:PassRole` to specific role ARNs and pair it with `iam:PassedToService` conditions, plus attach a **Permission Boundary** to any roles developers are allowed to create.
- **Likely Follow-Up:** What is a Permission Boundary's role in preventing this? Even if a developer can create a new role, a boundary enforced via IAM policy ensures any role they create can never exceed a safe developer permission set.
- **Common Trap:** Assuming a user without `iam:CreateUser` or `iam:AttachUserPolicy` cannot escalate privileges.
</details>

<details>
<summary>6. [Intermediate] Why is Kubernetes IRSA / GCP Workload Identity better than attaching an IAM role directly to the worker node VM?</summary>

- **Concise Answer (2–5 sentences):** If you attach an IAM role directly to a Kubernetes worker node, *every pod* scheduled on that node can query the node's metadata service and inherit the union of all permissions needed by all pods on that node. With IRSA (IAM Roles for Service Accounts) or GCP Workload Identity, each pod's Kubernetes `ServiceAccount` exchanges an OIDC token for a distinct, least-privilege cloud role—isolating blast radius per microservice.
- **Go Deeper:** Additionally, blocking pod access to the node's EC2 IMDS (`169.254.169.254`) or enforcing IMDSv2 with hop-limit `1` prevents pods from falling back to the node's instance profile.
- **Likely Follow-Up:** What happens if a pod running a vulnerable web app has an SSRF flaw and IMDSv1 is enabled on the node? An attacker can use SSRF to query `169.254.169.254` and steal the node's IAM credentials (`A01:2025`).
- **Common Trap:** Setting EC2 IMDSv2 hop limit to `2` on Kubernetes nodes without disabling node-role access for pods.
</details>

<details>
<summary>7. [Advanced] How do you implement Least Privilege at scale across 50+ microservices without constantly breaking deployments?</summary>

- **Concise Answer (2–5 sentences):** Start with curated, role-based templates in IaC during development in non-prod, then use **CloudTrail / IAM Access Analyzer** policy generation to observe the exact API actions the service actually called during integration tests. Tighten the policy to only those observed actions and resources before promoting to production, and run continuous CI/CD checks (like Access Analyzer) to flag unused permissions over 90 days.
- **Go Deeper:** Combining **ABAC** (Attribute-Based Access Control) using tags—for example, allowing access only when `resource.tag.team == principal.tag.team`—drastically reduces policy sprawl while maintaining tenant/team isolation.
- **Likely Follow-Up:** What is the risk of pure tag-based ABAC? If developers have permission to modify resource tags (`ec2:CreateTags`), they could re-tag a production resource to match their team tag unless tag-modification is restricted.
- **Common Trap:** Granting `PowerUser` or `*:*` in production indefinitely because "writing least-privilege JSON takes too long."
</details>

<details>
<summary>8. [Advanced] Compare AWS Service Control Policies (SCPs) with IAM Permission Boundaries.</summary>

- **Concise Answer (2–5 sentences):** Both SCPs and Permission Boundaries act as maximum permission guardrails rather than granting permissions. **SCPs** apply at the **AWS Organization / OU / Account** level and govern *every* principal inside those member accounts (including account admins). **Permission Boundaries** attach to **individual IAM users or roles** within an account, typically used to delegate role creation safely to developers without letting them create roles more powerful than their boundary.
- **Go Deeper:** Neither SCPs nor Permission Boundaries restrict the Organization's *management account* or AWS service-linked roles in the same way, so keep workloads out of the management account entirely.
- **Likely Follow-Up:** Can an account administrator inside a member account bypass an SCP? No—even `AdministratorAccess` in a member account is blocked by an organization SCP.
- **Common Trap:** Putting workloads in the AWS Organizations management account (which is exempt from SCPs).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** An IAM Role `AppRole` has:
- Identity Policy: `Allow s3:GetObject` on `arn:aws:s3:::prod-data/*`
- Resource Policy on `prod-data` bucket: `Deny s3:*` if `aws:SecureTransport == false` (HTTP instead of HTTPS)
- SCP: `Allow *`
What happens when `AppRole` calls `s3:GetObject` over plain `http://`?
- **Solution:** **DENIED.** Even though the Identity Policy and SCP allow `s3:GetObject`, the bucket's Resource Policy evaluates `aws:SecureTransport == false` and triggers an **Explicit Deny**, which always wins.

**Problem 2:** Why should an EC2 instance running a web server require **IMDSv2** instead of IMDSv1?
- **Solution:** IMDSv1 uses simple `GET` requests, making it trivial for an SSRF vulnerability (`A01:2025`) to fetch temporary IAM credentials from `169.254.169.254`. IMDSv2 requires a `PUT` request with a `X-aws-ec2-metadata-token-ttl-seconds` header to obtain a session token, plus blocks `X-Forwarded-For` proxies—defeating most SSRF exploits.

## 14. Further Reading
- [AWS IAM Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Google Cloud — IAM Best Practices](https://cloud.google.com/iam/docs/best-practices)
- [Microsoft Entra ID & Azure RBAC Best Practices](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices)
- [AWS — Confused Deputy Prevention](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)

---
**Navigation:** [Previous: Shared Responsibility](./00-shared-responsibility.md) | [Module Index](./README.md) | [Next: Container Security](./02-container-security.md)
