# Where Validation Lives

> **Intent:** Split validation into fast Client Validation (UX) and authoritative Server Validation (security & integrity), mapping backend `400`/`422` RFC 9457 field errors back onto matching form inputs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Frontend (with Backend Contract) |
| **Prerequisites** | [UI State Machines](./01-ui-state-machines.md) |
| **Datastores** | Client State (Form State) + Backend DB Constraints |
| **Estimated Time** | 20–25 min |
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

A signup or checkout form needs both instant inline feedback ("Invalid email address", "Password must be at least 12 characters") and server-enforced guarantees ("Email already registered", "Coupon expired", "Insufficient inventory").

Teams routinely make one of two mistakes:
1. **Client-only validation:** Relying on HTML5 `required` or a frontend schema while skipping server checks—allowing anyone with `curl` to insert malformed or duplicate data.
2. **Server-only validation with generic alerts:** Waiting for a round trip on every typo, or displaying a vague `"Something went wrong (422)"` toast at the top of the page instead of highlighting the exact failing input field.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: client-only checks + generic alert on server failure
async function submitSignup(form) {
  if (!form.email.includes("@")) {
    alert("Bad email");
    return;
  }
  const res = await fetch("/api/signup", {
    method: "POST",
    body: JSON.stringify(form),
  });
  if (!res.ok) {
    // Discards structured field errors from 400/422!
    showBanner("Submission failed. Please check your inputs.");
  }
}
```

**Why this fails:**
- **No field-level mapping for server errors:** When the backend returns `422 Unprocessable Content` because `email` is already taken or `couponCode` is expired, the user gets a generic banner and has no idea which input to fix.
- **Inconsistent rules:** If the client checks `password.length >= 6` while the server enforces `>= 12`, valid-looking client submissions fail unexpectedly on the server.
- **Bypassable if server skips checks:** If the backend trusts the client's check, attackers can send empty strings, negative quantities, or oversized payloads directly to `POST /api/signup`.

## 3. Forces and Constraints

- **Latency vs Authority:** Client validation runs synchronously in `< 1 ms` for great UX; Server validation runs asynchronously with database access for security and data integrity.
- **Uniqueness & Cross-Entity Rules:** Only the server (and its database `UNIQUE` constraints / transactions) can validate `"email already exists"` or `"quantity <= stock"`.
- **Standardized Error Contract:** The backend must return structured field errors (e.g., RFC 9457 Problem Details with an `errors` array/map) so the frontend can map `errors[i].field` directly to form inputs.
- **No Premature Nagging:** Inline client validation should trigger on blur or submit—not on the very first keystroke of an empty field.

## 4. The Pattern

Separate validation into two complementary layers:
- **Client Validation (UX):** Instant inline feedback (email format, required fields, min length) before hitting the network.
- **Server Validation (Security & Integrity):** Authoritative schema + business-rule + DB constraint checks; maps failures to RFC 9457 Problem Details field errors (`400`/`422`) rendered back onto the matching form inputs.

```mermaid
flowchart LR
    Input["User Input"] --> ClientVal["Client Validation (UX)<br/>Format, Required, Min Length"]
    ClientVal -->|"Invalid"| InlineUI["Render Inline Field Error<br/>(0 network calls)"]
    ClientVal -->|"Valid"| API["POST /api/resource"]
    API --> ServerVal["Server Validation (Authoritative)<br/>Schema + Business Rules + DB Constraints"]
    ServerVal -->|"400 / 422 Problem Details"| MapErr["Map problem.errors[]<br/>to Matching Form Inputs"]
    ServerVal -->|"200 / 201"| Success["Success State"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION validateClient(values) -> Map<Field, Message>
    errors = EMPTY_MAP()
    IF IS_EMPTY(values.email) -> errors.set("email", "Email is required")
    ELSE IF NOT MATCHES_EMAIL(values.email) -> errors.set("email", "Enter a valid email")
    IF LENGTH(values.password) < 12 -> errors.set("password", "Minimum 12 characters")
    RETURN errors
END FUNCTION

FUNCTION submitForm(httpClient, values, setFieldErrors, setFormError)
    clientErrors = validateClient(values)
    IF clientErrors.IS_NOT_EMPTY()
        setFieldErrors(clientErrors)
        RETURN
    END IF

    res = AWAIT httpClient.post("/api/signup", values)
    IF res.status == 400 OR res.status == 422
        problem = res.json()   // RFC 9457 Problem Details
        mapped = EMPTY_MAP()
        FOR EACH err IN problem.errors
            mapped.set(err.field, err.message)
        END FOR
        setFieldErrors(mapped)
        IF problem.detail IS NOT NULL AND mapped.IS_EMPTY()
            setFormError(problem.detail)
        END IF
    END IF
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Client UX validation + RFC 9457 Problem Details field-error mapper

export function validateSignupClient(values) {
  const errors = {};
  const email = (values.email ?? "").trim();
  const password = values.password ?? "";

  if (!email) {
    errors.email = "Email is required.";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = "Enter a valid email address.";
  }

  if (password.length < 12) {
    errors.password = "Password must be at least 12 characters.";
  }

  return errors;
}

export function mapProblemDetailsToForm(problem) {
  const fieldErrors = {};
  let formError = null;

  if (Array.isArray(problem?.errors)) {
    for (const item of problem.errors) {
      if (item?.field && item?.message && !fieldErrors[item.field]) {
        fieldErrors[item.field] = item.message;
      }
    }
  }

  if (Object.keys(fieldErrors).length === 0) {
    formError = problem?.detail ?? problem?.title ?? "Validation failed.";
  }

  return { fieldErrors, formError };
}

export async function submitSignupForm({ values, postJson, onFieldErrors, onFormError, onSuccess }) {
  const clientErrors = validateSignupClient(values);
  if (Object.keys(clientErrors).length > 0) {
    onFieldErrors(clientErrors);
    return { ok: false, source: "client" };
  }

  const res = await postJson("/api/signup", values);
  if (res.ok) {
    onSuccess(res.body);
    return { ok: true };
  }

  if (res.status === 400 || res.status === 422) {
    const { fieldErrors, formError } = mapProblemDetailsToForm(res.body);
    onFieldErrors(fieldErrors);
    if (formError) onFormError(formError);
    return { ok: false, source: "server" };
  }

  onFormError("An unexpected server error occurred. Please try again.");
  return { ok: false, source: "server" };
}
```

### Step-by-Step Explanation
1. **`validateSignupClient(values)`:** Performs fast, synchronous checks for required fields, basic email syntax, and minimum password length before making any network request.
2. **Short-circuit on client failure:** If `clientErrors` is non-empty, `submitSignupForm` populates `onFieldErrors` immediately and skips the network call.
3. **RFC 9457 Problem Details mapping (`mapProblemDetailsToForm`):** When the server responds with `400` or `422`, it inspects `problem.errors` (e.g., `[{ field: "email", message: "Email is already registered." }]`) and attaches each message to the matching input key.
4. **Fallback form-level error:** If `problem.errors` is empty or missing (for example, a cross-field business rule like `"Account creation is disabled for this domain"`), `formError` receives `problem.detail` so the failure is never silently swallowed.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant F as Form (Client UX)
    participant API as Backend API
    participant DB as Database

    U->>F: Enter "alice" (no @) & blur
    F->>F: validateSignupClient()
    F-->>U: Inline error on email (0 network calls)

    U->>F: Fix to "alice@example.com" & submit
    F->>F: validateSignupClient() passes
    F->>API: POST /api/signup { email, password }
    API->>API: Authoritative schema validation
    API->>DB: INSERT INTO users ... (UNIQUE email)
    DB-->>API: UniqueViolation (23505)
    API-->>F: 422 Problem Details { errors: [{ field: "email", message: "Already registered" }] }
    F->>F: mapProblemDetailsToForm()
    F-->>U: Highlight email input with server message
```

## 7. Data Model & Constraints Required

Backend database constraints and RFC 9457 wire contract:

```sql
-- Authoritative DB constraints that back server validation
CREATE TABLE users (
    id          UUID PRIMARY KEY,
    email       TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    CONSTRAINT users_email_unique UNIQUE (email),
    CONSTRAINT users_email_nonempty CHECK (length(trim(email)) > 0)
);
```

RFC 9457 Problem Details response shape (`Content-Type: application/problem+json`, HTTP `422`):
```text
{
  "type": "https://example.com/probs/validation-error",
  "title": "Your request parameters didn't validate.",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "errors": [
    { "field": "email", "message": "Email is already registered." }
  ]
}
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Client-only + generic server banner):**
| Step | Input | Client Check | Server Check | UI Feedback |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `email: "bad"` | Fails | Not reached | `alert("Bad email")` |
| 2 | `email: "taken@x.com"` | Passes | `422` UniqueViolation | Generic `"Submission failed"` banner; email input not highlighted |
| 3 | Attacker sends `curl` with `email: ""` | Bypassed | **Missing** | **Corrupt empty email inserted into DB** |

**Fixed (Client UX + Authoritative Server + RFC 9457 Mapping):**
| Step | Input | Client Check | Server Check | UI Feedback |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `email: "bad"` | Fails (`< 1 ms`) | Not reached | Inline error under `email` input |
| 2 | `email: "taken@x.com"` | Passes | `422` Problem Details | Inline error `"Email is already registered."` under `email` input |
| 3 | Attacker sends `curl` with `email: ""` | Bypassed | `400` Problem Details | Rejected cleanly; DB remains valid |

## 9. Round Trips, Locks & Consistency Level

- **Client Validation:** 0 network round trips; catches ~80–90% of typos locally.
- **Server Validation:** 1 network round trip; enforces authoritative uniqueness via DB `UNIQUE` indexes (`READ COMMITTED` + unique index lock) so concurrent signups with the same email cannot race.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Unknown `field` name from backend** | Server returns `{ field: "user_email" }` while form input is named `email` | Share field naming conventions (or map aliases) and fall back to `formError` for unmapped fields. |
| **Client & server rules drift** | Client allows 8-char password; server requires 12 | Share a JSON Schema / Zod schema or keep server error messages descriptive when rules change. |
| **Stale server error persists on edit** | User fixes `email`, but server error stays visible until next submit | Clear `fieldErrors[field]` as soon as the user modifies that input. |
| **Accessibility of inline errors** | Screen readers don't announce newly appeared errors | Attach `aria-invalid="true"` and `aria-describedby="email-error"` on the input, with `role="alert"` or `aria-live="polite"` on the error text. |

## 11. Security & Privacy Notes

- **Never rely on client validation for security:** Client JS can be disabled, edited in DevTools, or bypassed entirely with `curl`.
- **Prevent account enumeration where required:** On login or password-reset forms, do not reveal `"Email not found"` vs `"Wrong password"`; use generic messages (`"Invalid credentials"`), whereas on signup forms, `"Email already registered"` is an explicit product trade-off.

## 12. Datastore Variants

- **Client State (React Hook Form / Formik / Vanilla):** Holds `values`, `touched`, `clientErrors`, and `serverErrors` merged per field.
- **PostgreSQL / MySQL / SQLite:** Enforce `NOT NULL`, `CHECK`, `FOREIGN KEY`, and `UNIQUE` constraints; catch constraint-violation error codes (`23505` in Postgres, `1062` in MySQL, `SQLITE_CONSTRAINT_UNIQUE` in SQLite) and translate them to `422` Problem Details.

## 13. Test Checklist

- [ ] Invalid email format triggers inline client error without firing a `fetch` call.
- [ ] Valid client input sends `POST` and maps `422` `problem.errors` onto the exact matching field.
- [ ] Editing a field clears its previous server error immediately.
- [ ] Unmapped server errors (no matching input) render in a form-level alert banner.
- [ ] Direct `curl` request bypassing the UI with invalid data still returns `400`/`422` from the server.

## 14. When NOT to Use It

- **Read-only search/filter inputs** where any arbitrary string is valid—don't block search with heavy validation; sanitize/escape on the server instead.

## 15. Related Patterns

- [UI State Machines](./01-ui-state-machines.md)
- [The Client Is Never Authoritative](./03-the-client-is-never-authoritative.md)
- [Double-Submit Prevention with Idempotency Keys](../02-mutations/01-double-submit-prevention-with-idempotency-keys.md)

## 16. Interview Questions

1. **If the server already validates every input, why bother validating on the client?**
   <details><summary>Answer</summary>For UX and latency: client validation gives sub-millisecond inline feedback without a network round trip and avoids wasting server/DB capacity on obvious typos.</details>
2. **How do you handle a server-side `UNIQUE` constraint violation without causing a TOCTOU race condition?**
   <details><summary>Answer</summary>Don't rely solely on a pre-check `SELECT` (two concurrent requests can both see 0 rows). Always enforce a database `UNIQUE` index, attempt the `INSERT`, catch the unique-violation error, and return `422` Problem Details.</details>
3. **What is RFC 9457 Problem Details and why is it useful for forms?**
   <details><summary>Answer</summary>RFC 9457 (formerly RFC 7807) standardizes HTTP error payloads (`type`, `title`, `status`, `detail`) and supports extension members like `errors: [{ field, message }]`, giving the frontend a predictable contract to highlight failing form fields.</details>

## 17. Exercises

1. Write a `mergeErrors(clientErrors, serverErrors)` helper that prioritizes active client errors while editing and clears stale server errors per field.
2. Add `aria-invalid` and `aria-describedby` wiring to a vanilla JS form validator.

## 18. Summary

- **Client validation** is for instant UX feedback; **Server validation** is for security and data integrity.
- Never trust client checks on the backend—always enforce schema, business rules, and DB constraints server-side.
- Return RFC 9457 Problem Details (`400`/`422`) with structured field errors so the UI can highlight the exact input to fix.

## 19. Further Reading

- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [MDN: Client-side form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)

---
**Navigation:** [Previous: UI State Machines](./01-ui-state-machines.md) | [Section Index](./README.md) | [Next: The Client Is Never Authoritative](./03-the-client-is-never-authoritative.md)
