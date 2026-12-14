# Route Guards and Permission-Based UI

> **Intent:** Enforce clean navigation and UX boundaries with route guards (`returnTo` validated as a safe relative path) and `can(permission)` UI helpers, while keeping all real authorization enforcement on the backend.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Area** | Frontend |
| **Prerequisites** | [Auth State Machine](./00-auth-state-machine.md), [Trusting Client State](../../anti-patterns-and-decisions/05-trusting-client-state.md) |
| **Datastores** | Client State (`user.permissions`), Backend Authorization Middleware |
| **Estimated Time** | 20–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

A multi-tenant SaaS app has public routes (`/login`, `/pricing`), authenticated routes (`/invoices`), and admin-only routes (`/settings/billing`). Two common failures happen when implementing client-side access control:

1. **Open Redirect vulnerability:** When an unauthenticated user visits `/invoices/123`, the route guard redirects to `/login?returnTo=/invoices/123`. If `/login` blindly redirects to `searchParams.get("returnTo")` after sign-in, an attacker can craft `https://app.example.com/login?returnTo=https://evil.com/phish` (or `//evil.com`) and phish users right after they enter real credentials.
2. **Client-only authorization:** Developers hide the "Delete Invoice" button for `viewer` roles and assume the `DELETE /api/invoices/:id` endpoint is safe—forgetting that anyone can open `curl` or DevTools and call `DELETE /api/invoices/123` directly.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: Unvalidated returnTo allows open redirects; role checks treated as security
function onLoginSuccess(queryParams) {
  const returnTo = queryParams.get("returnTo") || "/dashboard";
  // BUG: returnTo = "https://evil.com" or "//evil.com" redirects off-site!
  window.location.assign(returnTo);
}
```

**Why it fails:**
1. **Open redirect phishing:** `window.location.assign("//evil.com")` is treated by browsers as a protocol-relative external URL (`https://evil.com`), bypassing naive `startsWith("/")` checks!
2. **Confusing UX with security:** Client-side `can("invoices:delete")` only hides a button in JavaScript that the user owns and can edit in DevTools.
3. **Hardcoding role names in UI:** Checking `user.role === "admin"` across 40 components breaks when a new `"billing_admin"` role is added, whereas checking capability strings (`can("invoices:delete")`) decouples UI from role hierarchies.

## 3. Forces and Constraints

- **Safe `returnTo` validation:** Only allow relative paths starting with a single `/` (and explicitly reject `//`, `/\`, and protocol schemes like `https:` or `javascript:`).
- **Wait for `BOOTSTRAPPING`:** Route guards must not redirect while `authMachine.status === "BOOTSTRAPPING"`.
- **Capability-based UI:** Use `can(permission)` from `/me` for clean UX (hiding/disabling unavailable actions), while relying on the backend to enforce every authorization rule.

## 4. The Pattern

1. **Route Guard:** Inspects `authMachine.status`:
   - `BOOTSTRAPPING` -> render neutral loading shell.
   - `UNAUTHENTICATED` -> redirect to `/login?returnTo=<encodedSafePath>`.
   - `AUTHENTICATED` / `REFRESHING` -> if route requires a permission `reqPerm` and `!can(user, reqPerm)`, render a `403 Access Denied` view (not `/login`).
2. **Safe `returnTo` Sanitizer:** Validates that `returnTo` starts with `/`, does not start with `//` or `/\`, and parses against `window.location.origin` with `url.origin === window.location.origin`.
3. **Permission Helper (`can`):** Hides or disables buttons in the UI for clean UX only—**never** as a security boundary.

```mermaid
flowchart TD
    Nav["Navigate to /settings/billing"] --> Boot{"status == BOOTSTRAPPING?"}
    Boot -- Yes --> Shell["Render neutral spinner"]
    Boot -- No --> Auth{"status == UNAUTHENTICATED?"}
    Auth -- Yes --> Redir["Redirect to /login?returnTo=/settings/billing"]
    Auth -- No --> Perm{"can('billing:manage')?"}
    Perm -- Yes --> Render["Render Billing Page"]
    Perm -- No --> Denied["Render 403 Access Denied View"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION sanitizeReturnTo(rawPath, fallback = "/dashboard")
    IF rawPath IS NULL OR rawPath == "" -> RETURN fallback
    IF NOT startsWith(rawPath, "/") -> RETURN fallback
    IF startsWith(rawPath, "//") OR startsWith(rawPath, "/\\") -> RETURN fallback
    parsed = parseURL(rawPath, "https://app.internal")
    IF parsed.origin != "https://app.internal" -> RETURN fallback
    RETURN parsed.pathname + parsed.search + parsed.hash
END FUNCTION

FUNCTION can(user, permission)
    IF user IS NULL -> RETURN FALSE
    RETURN permission IN user.permissions OR "*" IN user.permissions
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Route Guard, Safe Redirect Sanitizer, and Permission Helper (ES2024+)

export function sanitizeReturnTo(rawReturnTo, fallback = "/dashboard", appOrigin = "https://app.internal") {
  if (typeof rawReturnTo !== "string" || rawReturnTo.length === 0) {
    return fallback;
  }
  // Block protocol-relative URLs (//evil.com), backslash tricks (/\evil.com), and control chars
  if (!rawReturnTo.startsWith("/") || rawReturnTo.startsWith("//") || rawReturnTo.startsWith("/\\")) {
    return fallback;
  }
  try {
    const parsed = new URL(rawReturnTo, appOrigin);
    if (parsed.origin !== appOrigin) {
      return fallback;
    }
    return `${parsed.pathname}${parsed.search}${parsed.hash}`;
  } catch {
    return fallback;
  }
}

export function can(user, permission) {
  if (!user || !Array.isArray(user.permissions)) {
    return false;
  }
  return user.permissions.includes(permission) || user.permissions.includes("*");
}

export function evaluateRouteGuard({ authState, currentPath, requiredPermission = null }) {
  if (authState.status === "BOOTSTRAPPING") {
    return { action: "RENDER_LOADING" };
  }

  if (authState.status === "UNAUTHENTICATED") {
    const safeReturnTo = sanitizeReturnTo(currentPath, "/");
    return {
      action: "REDIRECT",
      to: `/login?returnTo=${encodeURIComponent(safeReturnTo)}`,
    };
  }

  if (requiredPermission && !can(authState.user, requiredPermission)) {
    return { action: "RENDER_FORBIDDEN", missingPermission: requiredPermission };
  }

  return { action: "ALLOW" };
}
```

### Step-by-Step Explanation

1. **`sanitizeReturnTo` defense-in-depth:** First rejects any string not starting with `/` or starting with `//` or `/\`. Then resolves against a fixed `appOrigin` using the standard `URL` parser and verifies `parsed.origin === appOrigin`, neutralizing schemes like `javascript:alert(1)` or `https://evil.com`.
2. **`can(user, permission)`:** Pure predicate checking whether `user.permissions` includes the requested capability (e.g., `"invoices:delete"`). Used strictly for UI clarity (hiding/disabling buttons).
3. **`evaluateRouteGuard`:** Separates authentication (`UNAUTHENTICATED` -> redirect to `/login?returnTo=...`) from authorization (`AUTHENTICATED` without permission -> `RENDER_FORBIDDEN`), and holds navigation during `BOOTSTRAPPING`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Guard as Route Guard
    participant Login as Login Page
    participant API as Backend API

    User->>Guard: Visit /invoices/99 (UNAUTHENTICATED)
    Guard->>Guard: sanitizeReturnTo("/invoices/99") -> "/invoices/99"
    Guard-->>User: Redirect to /login?returnTo=%2Finvoices%2F99

    User->>Login: Submit credentials
    Login->>API: POST /auth/login
    API-->>Login: 200 OK { user, permissions: ["invoices:read"] }
    Login->>Login: sanitizeReturnTo(query.returnTo) -> "/invoices/99"
    Login-->>User: Navigate to /invoices/99

    Note over User,API: User lacks "invoices:delete" -> Delete button hidden in UI
    Note over User,API: If attacker manually calls DELETE /api/invoices/99 -> Backend returns 403
```

## 7. Data Model & Constraints Required

Permissions array returned by `GET /api/me`:

```text
{
  "user": {
    "id": "usr_123",
    "tenantId": "org_45",
    "roles": ["accountant"],
    "permissions": ["invoices:read", "invoices:create"]
  }
}
```

Backend enforcement (must mirror and strictly enforce every permission):
- Never accept `permissions` or `role` from client request headers/bodies.
- Enforce `requirePermission("invoices:delete")` + `tenant_id = user.tenantId` in server middleware/SQL on every endpoint.

## 8. Trace Tables (Naive vs Fixed)

**Naive (`returnTo` Unvalidated):**

| Step | Input `returnTo` | Check | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `//evil.com/phish` | `startsWith("/")` -> `true` | Redirects user to `https://evil.com/phish` |
| 2 | `javascript:alert(1)` | None | Executes script on redirect |

**Fixed (`sanitizeReturnTo`):**

| Step | Input `returnTo` | Check | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | `//evil.com/phish` | `startsWith("//")` -> rejected | Falls back to `"/dashboard"` |
| 2 | `javascript:alert(1)` | `!startsWith("/")` -> rejected | Falls back to `"/dashboard"` |
| 3 | `/invoices/99?tab=lines` | `parsed.origin === appOrigin` -> valid | Redirects to `"/invoices/99?tab=lines"` |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 0 extra round trips; route guards and `can()` evaluate synchronously against the `user` object already fetched by `GET /me`.
- **Consistency:** If an admin revokes a user's permission on the server while their tab is open, the UI still shows the button until `/me` refreshes or an API call returns `403 Forbidden`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redirect loop on `/login`** | Guard wraps `/login` itself and redirects `/login?returnTo=/login` | Exclude public routes (`/login`, `/signup`, `/oauth/callback`) from auth guards; redirect authenticated users *away* from `/login` to `sanitizeReturnTo(returnTo)` |
| **Encoded slashes (`/%2f/evil.com`)** | Decoding `returnTo` *after* validation re-introduces `//evil.com` | Always `decodeURIComponent` **before** passing to `sanitizeReturnTo` (or let `URLSearchParams` decode once) |
| **Stale permissions after role change** | User sees enabled button, clicks it, gets `403` | Handle `403` gracefully (show toast + re-fetch `/me` to sync UI permissions) |
| **Sensitive data in JS bundle** | Admin-only copy/endpoints bundled for all users | Use code-splitting for admin routes if bundle size or IP exposure matters |

## 11. Security & Privacy Notes

- **UI hiding is NOT security:** Anyone can inspect your minified JS bundle, find `DELETE /api/admin/users`, and call it with `curl`. Backend authorization is the sole security boundary.
- **Open redirect prevention:** Always validate `returnTo` both on the client (before SPA navigation) and on the server (if using server-side OAuth `redirect_uri` or login redirects).

## 12. Datastore Variants

| Stack / Pattern | Implementation | Key Caveat |
| :--- | :--- | :--- |
| **React Router / Vue Router** | `<ProtectedRoute permission="..." />` wrapper component | Must check `BOOTSTRAPPING` before `<Navigate to="/login" />` |
| **Next.js / Remix (SSR)** | Server loader / middleware checks session cookie & redirects `302` | Still validate `returnTo` query param on `/login` server-side |
| **RBAC vs ABAC (Resource-level)** | `can("invoices:delete")` for static actions; `canEditInvoice(user, invoice)` for ownership | Resource-level checks (`invoice.ownerId === user.id`) require the fetched entity |
| **PostgreSQL / Backend Middleware** | `role_permissions` join + row-level `tenant_id` filter | Source of truth for all `403` enforcement |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Unauthenticated on protected route | `status = UNAUTHENTICATED`, path `/invoices/42?view=pdf` | `REDIRECT` to `/login?returnTo=%2Finvoices%2F42%3Fview%3Dpdf` |
| Open redirect attack | `sanitizeReturnTo("//evil.com")` and `sanitizeReturnTo("https://evil.com")` | Both return fallback `"/dashboard"` |
| Authenticated without permission | `permissions = ["invoices:read"]`, route requires `"invoices:delete"` | `RENDER_FORBIDDEN` (does not redirect to `/login`) |
| `BOOTSTRAPPING` state | `status = BOOTSTRAPPING` on `/invoices/42` | `RENDER_LOADING` (no redirect) |

## 14. When NOT to Use It

- **Public pages:** Marketing, documentation, and `/login` routes should not be wrapped in auth guards.
- **Replacing backend authz:** Never skip backend permission checks because "the UI already hides that button."

## 15. Related Patterns

- [Auth State Machine](./00-auth-state-machine.md)
- [Handling 401 vs 403](./05-handling-401-vs-403.md)
- [RBAC](../../auth/07-authorization/00-rbac.md)
- [Permissions & Policies](../../auth/07-authorization/01-permissions-and-policies.md)
- [Backend vs Frontend Responsibility](../../anti-patterns-and-decisions/16-backend-vs-frontend-responsibility.md)

## 16. Interview Questions

<details>
<summary>1. Why is `returnTo.startsWith("/")` alone insufficient to prevent open redirects?</summary>

A protocol-relative URL like `//evil.com` or backslash variant `/\evil.com` passes `startsWith("/")`, yet browsers interpret `window.location.assign("//evil.com")` as `https://evil.com`, redirecting the user to an attacker's domain. You must explicitly reject `//` and `/\` and verify `new URL(returnTo, origin).origin === origin`.
</details>

<details>
<summary>2. Why prefer `can("invoices:delete")` over `user.role === "admin"` in frontend components?</summary>

Capability checks decouple UI components from role names. If product adds a `"finance_manager"` role that can delete invoices, you update the role-to-permission mapping on the backend once instead of hunting through 30 frontend components for `role === "admin" || role === "finance_manager"`.
</details>

<details>
<summary>3. If an attacker bypasses a React route guard via DevTools, what stops them from deleting data?</summary>

The backend API authorization middleware. Client-side route guards and `can()` helpers exist purely for UX (preventing dead-end clicks and flashing unauthorized layouts), never as a security boundary.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Implement a `canAll` and `canAny` permission helper</summary>

```pseudo
FUNCTION canAll(user, requiredPermissions)
    RETURN EVERY perm IN requiredPermissions SATISFIES can(user, perm)
END FUNCTION

FUNCTION canAny(user, allowedPermissions)
    RETURN SOME perm IN allowedPermissions SATISFIES can(user, perm)
END FUNCTION
```
</details>

## 18. Summary

- Route guards redirect `UNAUTHENTICATED` users to `/login?returnTo=...` only *after* `BOOTSTRAPPING` finishes.
- Always validate `returnTo` is a safe relative path (blocking `//`, `/\`, and external origins) to prevent open-redirect phishing.
- Use `can("resource:action")` to hide/disable UI controls for clean UX—never as a security boundary.

## 19. Further Reading

- [OWASP Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---

**Navigation:** [Previous: Single-Flight Token Refresh](./02-single-flight-token-refresh.md) | [Section Index](./README.md) | [Next: Multi-Tab Sync & Logout Everywhere](./04-multi-tab-sync-and-logout-everywhere.md)
