# Broken Access Control & IDOR

> **Summary:** Broken Access Control (`A01:2025`, #1 in OWASP Top 10:2025) occurs when an application fails to enforce what authenticated or unauthenticated users are allowed to do—most famously via Insecure Direct Object References (IDOR)—and is prevented by deny-by-default, centralised server-side authorisation checks on every request.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md), [Identity & Access](../02-identity-and-access/README.md) |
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
**Broken Access Control** (**`A01:2025`**, the #1 risk in OWASP Top 10:2025) occurs when users can act outside their intended permissions—reading, modifying, or deleting records they do not own, or invoking privileged functions they are not authorised to call.
An **Insecure Direct Object Reference (IDOR)** (CWE-639) is a specific, widespread form of Broken Access Control where an application exposes an internal object identifier (such as `/api/invoices/1042` or `?user_id=7`) and trusts it without verifying that the currently authenticated user is authorised to access that specific record.

---

## 2. Why It Exists
Applications often implement **authentication** ("who are you?") in a central middleware, but leave **authorisation** ("can you access *this* specific resource or action?") scattered across individual route handlers. Under deadline pressure, developers forget to check object ownership on a new endpoint, hide admin buttons only in the frontend UI, or assume random UUIDs make records "unguessable."

---

## 3. Intuition & Analogy
Think of a hotel keycard system. Authentication happens at the front desk when you show your passport and receive a keycard. **Access control** is the electronic lock on Room 304 checking that *your* keycard is authorised for Room 304—not Room 305. If the hotel only checked your keycard at the front lobby door and left every room door unlocked, any guest could walk into any room simply by reading the room number on the door (**IDOR**).

---

## 4. How It Works
```mermaid
flowchart TD
    R["Request: GET /api/orders/1042"] --> A{"1. Authenticated?"}
    A -- "No" --> U["401 Unauthorized"]
    A -- "Yes (User ID = 7)" --> B{"2. Authorised for Order 1042?<br/>(order.owner_id == 7 OR admin)"}
    B -- "No" --> F["403 Forbidden (or 404 to prevent enumeration)"]
    B -- "Yes" --> OK["200 OK + Order Data"]
```

### Main Categories of Broken Access Control
1. **Horizontal Privilege Escalation (IDOR):** User A accesses or modifies a resource belonging to User B at the same privilege level (e.g., changing `order_id=1042` to `1043`).
2. **Vertical Privilege Escalation:** A standard user invokes an admin-only endpoint (e.g., `POST /api/admin/promote`) because the route only checks `isAuthenticated` and not `role == 'admin'`.
3. **Missing Function-Level / Method-Level Access Control:** A `GET` endpoint is protected, but `DELETE` or `PATCH` on the same resource lacks the authorisation check.
4. **Mass Assignment / Parameter Tampering:** Trusting client-supplied fields like `role: "admin"` or `tenant_id: 2` in a JSON request body.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **IDOR** | Insecure Direct Object Reference; accessing an object via a user-supplied ID without an ownership/permission check. |
| **Horizontal Escalation** | Accessing another peer user's data or actions at the same role level. |
| **Vertical Escalation** | Gaining higher privileges (e.g., standard user performing admin operations). |
| **Deny by Default** | Security principle where access is rejected unless an explicit rule grants it. |
| **BOLA / BFLA** | Broken Object Level Authorization / Broken Function Level Authorization (the OWASP API Security terms for IDOR and missing function-level checks). |
| **Multi-Tenant Isolation** | Ensuring queries and policies always scope data to the authenticated user's `tenant_id`. |

---

## 6. Worked Example / Numerical
Consider an invoice-download endpoint `GET /api/invoices/:id`:

**Vulnerable handler:**
```sql
-- Fetches invoice solely by user-supplied :id without checking owner!
SELECT id, amount, pdf_url FROM invoices WHERE id = $1;
```
Any logged-in user can iterate `:id` (`1001`, `1002`, `1003`) and download other customers' invoices.

**Safe handler (derived identity + ownership scoping):**
```sql
-- Scope the query directly using the server-side authenticated user_id from the session/JWT
SELECT id, amount, pdf_url
FROM invoices
WHERE id = $1 AND owner_id = $2;
```
Or via centralised policy middleware:
```pseudo
invoice = db.findInvoiceById(request.params.id)
if invoice is null:
    return 404
if invoice.owner_id != currentUser.id and not currentUser.hasRole("billing_admin"):
    return 403
return 200, invoice
```

**Why derive `user_id` from the server session, never the request?**
Never accept `?user_id=7` or `{"user_id": 7}` as proof of identity; always read `currentUser.id` from the verified server-side session or cryptographically verified JWT `sub` claim.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Pros | Cons / Trade-Offs |
| :--- | :--- | :--- |
| **Centralised Policy Engine (RBAC/ABAC)** | Consistent, auditable, hard to forget per route | Requires upfront policy design |
| **Query-Level Scoping (`WHERE tenant_id = ?`)** | Prevents cross-tenant leaks even in list/search endpoints | Must be enforced via ORM scopes/middleware so developers can't omit it |
| **UUIDs Instead of Sequential IDs** | Stops trivial `1, 2, 3` enumeration | **Not a fix for IDOR!** UUIDs can leak in logs, `Referer` headers, or shared links |
| **Returning `404` vs `403` on Unowned IDs** | `404` avoids confirming whether an ID exists | `403` can be clearer for internal/debugging APIs; pick consistently |

---

## 8. Comparison Table
| Aspect | Authentication (`A07:2025`) | Broken Access Control (`A01:2025`) |
| :--- | :--- | :--- |
| **Core Question** | *Who* are you? | *What* are you allowed to do? |
| **Example Failure** | Weak passwords, missing MFA, session fixation | IDOR, missing admin role check, SSRF |
| **HTTP Status When Rejected** | `401 Unauthorized` | `403 Forbidden` (or `404 Not Found`) |
| **Primary Fix** | MFA, strong password hashing, secure session tokens | Centralised deny-by-default server-side policy + ownership checks |

---

## 9. Real-World Usage
- **Policy-as-Code:** Large microservices architectures use engines like Open Policy Agent (OPA) or Cedar, or framework-level policies (Django permissions, Pundit/CanCanCan in Rails, Spring `@PreAuthorize`), to keep authorisation rules declarative and testable.
- **Automated Negative Testing:** Mature teams write integration tests for every endpoint asserting that User B receives `403`/`404` when requesting User A's resource and that standard users receive `403` on admin routes.
- **Multi-Tenant Databases:** PostgreSQL Row-Level Security (RLS) enforces `tenant_id = current_setting('app.tenant_id')` directly in the database as a defence-in-depth backstop.

---

## 10. Common Misconceptions
1. **"Switching from integer IDs (`1, 2, 3`) to UUIDs fixes IDOR."** — False. UUIDs only make brute-force guessing harder; if an endpoint still lacks an ownership check, any leaked UUID (in URLs, logs, or API responses) grants full unauthorised access.
2. **"Hiding the 'Admin' button in the React/Angular UI secures the admin feature."** — False. Attackers call the backend API directly; every route must enforce authorisation on the server.
3. **"Authentication middleware is enough."** — False. Checking `isLoggedIn()` only proves the caller has *an* account, not that they own *this* record or hold *this* role.

---

## 11. Quick Revision
- **Broken Access Control (`A01:2025`)** is #1 in OWASP Top 10:2025 (and now includes SSRF).
- **IDOR** (also called **BOLA** in APIs) occurs when a user-supplied ID is trusted without verifying ownership/permission.
- **Horizontal escalation** = accessing peer user's data; **Vertical escalation** = gaining higher-privilege actions.
- **Primary defences:** **Deny-by-default**, **centralised server-side authorisation**, **scoping DB queries by `currentUser.id` / `tenant_id`**, and **never trusting client-supplied identity/role fields**.
- **UUIDs are NOT a substitute** for authorisation checks.
- **1-Minute Spoken Interview Answer:** "Broken Access Control is A01 in OWASP Top 10:2025, and IDOR is its most common form—where an endpoint trusts a user-supplied record ID without checking if the caller actually owns or has permission to access that record. Switching to UUIDs or hiding UI buttons does not fix it. The real fix is enforcing deny-by-default authorisation on the server for every route and HTTP method: derive the caller's identity strictly from the verified session or token, scope database queries by owner or tenant ID, centralise role and attribute policies, and back it up with automated negative integration tests."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is IDOR, and how does it differ from vertical privilege escalation?</summary>

- **Concise Answer (2–5 sentences):** IDOR (Insecure Direct Object Reference) happens when an application uses a user-supplied identifier (like `invoice_id=42`) to fetch or modify a record without verifying that the authenticated user is authorised for that specific record. When a normal user accesses another normal user's data, that is *horizontal* privilege escalation. *Vertical* privilege escalation occurs when a lower-privileged user executes functions reserved for a higher role, such as an admin.
- **Go Deeper:** In the OWASP API Security Top 10, IDOR is termed Broken Object Level Authorization (BOLA), while missing role checks on endpoints are termed Broken Function Level Authorization (BFLA).
- **Likely Follow-Up:** *How do you fix IDOR?* — Enforce server-side ownership/permission checks on every object lookup, deriving the current user's ID from the verified session or token.
- **Common Trap:** Answering "replace sequential IDs with UUIDs" as the primary fix.
</details>

<details>
<summary>2. [Basic] Does using random UUIDv4 identifiers instead of sequential integers prevent IDOR?</summary>

- **Concise Answer (2–5 sentences):** No. UUIDv4 makes IDs harder to enumerate by guessing `1, 2, 3`, which reduces discoverability, but the underlying access-control flaw remains. If a UUID leaks via browser history, `Referer` headers, server logs, or another API response, any user who obtains it can still access the record without authorisation.
- **Go Deeper:** UUIDs can be a useful defence-in-depth measure against scraping, *after* proper server-side ownership checks are in place.
- **Likely Follow-Up:** *What should an endpoint return if a user requests an unowned UUID?* — Either `403 Forbidden` or `404 Not Found` (returning `404` also avoids confirming the resource exists).
- **Common Trap:** Treating obscurity (UUIDs) as a replacement for authorisation.
</details>

<details>
<summary>3. [Basic] Why is hiding admin links in the frontend UI not an access-control measure?</summary>

- **Concise Answer (2–5 sentences):** Frontend code runs on the user's own device and can be inspected or bypassed effortlessly using browser DevTools, `curl`, or an HTTP proxy. An attacker does not need to click a UI button to call `DELETE /api/users/5`. Every authorisation rule must be enforced on the server before any data is returned or mutated.
- **Go Deeper:** Hiding UI elements is purely a UX convenience, never a security boundary.
- **Likely Follow-Up:** *What happens if you check roles on `GET /api/users` but forget to check on `POST /api/users`?* — That is missing function/method-level access control, allowing unauthorised creation.
- **Common Trap:** Assuming GraphQL or minified React bundles hide API endpoints from attackers.
</details>

<details>
<summary>4. [Intermediate] How do you prevent Broken Access Control across a growing codebase with dozens of endpoints?</summary>

- **Concise Answer (2–5 sentences):** Relying on developers to remember `if (user.id !== record.ownerId)` in every controller does not scale. Instead, use a **deny-by-default** architecture: require an explicit authorisation policy on every route (failing closed if missing), centralise RBAC/ABAC rules in middleware or policy classes, and enforce tenant/owner scoping at the data-access layer.
- **Go Deeper:** Add CI integration tests that automatically verify every endpoint rejects unauthenticated (`401`) and cross-user (`403`/`404`) requests.
- **Likely Follow-Up:** *How does PostgreSQL Row-Level Security (RLS) help?* — RLS enforces `tenant_id` isolation inside the database engine itself as a backstop if an application query misses a `WHERE` clause.
- **Common Trap:** Scattering ad-hoc `if` checks inconsistently across controllers without a default-deny guard.
</details>

<details>
<summary>5. [Intermediate] What is Mass Assignment, and how does it cause Broken Access Control?</summary>

- **Concise Answer (2–5 sentences):** Mass assignment occurs when an API automatically binds all fields from a user's JSON or form payload directly onto an internal database model. If a user submits `{"username": "alice", "role": "admin"}` or `{"is_verified": true}`, the application inadvertently updates privileged fields they should not control.
- **Go Deeper:** Prevent it by using explicit Data Transfer Objects (DTOs) or allowlisted field schemas (e.g., Pydantic/Zod) so only user-editable fields are accepted.
- **Likely Follow-Up:** *What is the OWASP API Security name for this?* — Broken Object Property Level Authorization (BOPLA).
- **Common Trap:** Passing `req.body` directly into `User.update(req.body)`.
</details>

<details>
<summary>6. [Intermediate] Why is it dangerous to accept `user_id` or `tenant_id` from a query parameter or JSON body for authorisation?</summary>

- **Concise Answer (2–5 sentences):** Any parameter sent by the client can be tampered with. If the server trusts `POST /orders` with `{"user_id": 99}` instead of reading `currentUser.id` from the verified session or JWT, a user can create or view records under someone else's account.
- **Go Deeper:** If an admin genuinely needs to act on another user's behalf, verify the caller has the admin role first, and log the impersonation/admin action in an audit log (`A09:2025`).
- **Likely Follow-Up:** *What if the client sends `user_id` and it doesn't match the session?* — Either ignore the client-supplied `user_id` completely or reject the request with `403 Forbidden`.
- **Common Trap:** Thinking "it's a hidden form field / internal SPA payload, so users won't change it."
</details>

<details>
<summary>7. [Advanced] Compare RBAC and ABAC when designing access control for complex SaaS apps.</summary>

- **Concise Answer (2–5 sentences):** Role-Based Access Control (RBAC) assigns permissions to roles (e.g., `Viewer`, `Editor`, `Admin`), which is simple and ideal for coarse-grained permissions. Attribute-Based Access Control (ABAC) evaluates dynamic attributes of the user, resource, and environment (e.g., `resource.owner_id == user.id AND resource.department == user.department`), which is necessary for fine-grained record-level ownership. Most real-world apps combine both: RBAC for feature access and ABAC for object ownership.
- **Go Deeper:** Pure RBAC struggles when permissions depend on relationships (e.g., "managers can approve expenses only for their own team").
- **Likely Follow-Up:** *What is ReBAC?* — Relationship-Based Access Control (like Google Zanzibar), which models permissions as a graph of relationships (`user -> member_of -> group -> editor_of -> doc`).
- **Common Trap:** Trying to solve per-record ownership by creating thousands of dynamic roles.
</details>

<details>
<summary>8. [Advanced] How can indirect object references (reference maps) eliminate IDOR in legacy systems?</summary>

- **Concise Answer (2–5 sentences):** Instead of exposing real database IDs (`1042`) in URLs, the server builds a per-session mapping table (e.g., `1 -> 1042`, `2 -> 1089`) containing only the records that the current user is permitted to see, and renders `1` or `2` to the UI. When the user submits `2`, the server looks up `2` in *their* session map—making it impossible to reference another user's record.
- **Go Deeper:** While effective, indirect reference maps add session state and break shareable URLs, so modern stateless APIs usually prefer direct IDs paired with strict server-side ownership checks.
- **Likely Follow-Up:** *What happens if a user shares a mapped URL with a colleague?* — It won't resolve in the colleague's session map, which is a usability trade-off.
- **Common Trap:** Creating a *global* reference map instead of a *per-user/per-session* map.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A `PATCH /api/users/me` endpoint updates the logged-in user's profile using `db.users.update(where={id: session.userId}, data=request.json)`. Identify the vulnerability and fix it.
- **Solution:** **Mass Assignment / BOPLA (`A01:2025`).** A user can send `{"role": "admin"}` or `{"subscription_tier": "enterprise"}` in `request.json`. **Fix:** Explicitly pick only allowlisted fields (`display_name`, `avatar_url`) via a validated DTO/schema before updating the database.

**Problem 2:** An endpoint `GET /api/reports/export?org_id=12` checks `if (!session.user) return 401`, then exports all reports for `org_id=12`. What is missing?
- **Solution:** **Tenant/organisation authorisation check (IDOR / BOLA).** The endpoint verifies authentication (`401`) but not that `session.user` belongs to `org_id=12` with export permissions. **Fix:** Derive `org_id` from the authenticated user's session/membership or verify `user_belongs_to_org(session.user.id, org_id)` before querying.

---

## 14. Further Reading
- [OWASP Top 10:2025 — A01 Broken Access Control](https://owasp.org/Top10/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

---
**Navigation:** [Previous: Server-Side Request Forgery (SSRF)](./04-ssrf.md) | [Module Index](./README.md) | [Next: Security Misconfiguration](./06-security-misconfiguration.md)
