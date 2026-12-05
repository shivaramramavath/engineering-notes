# Constant-Time and Uniform Responses

> **Intent:** Prevent attackers from discovering valid emails/accounts via differing HTTP status codes, error messages, or Argon2id response-time gaps.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [00-hashing-argon2id.md](./00-hashing-argon2id.md), [01-enumeration-protection.md](../08-hardening/01-enumeration-protection.md) |
| **Datastores** | Any |
| **Estimated Time** | 15 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode](#5-pseudocode)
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
If `POST /login` returns in **5 ms** when an email does not exist, and **220 ms** when the email exists (because Argon2id ran), an attacker can enumerate every registered email in your database just by measuring response latency. Similarly, returning `"User not found"` vs `"Wrong password"` leaks existence directly.

## 2. The Naive Approach (and Why It Fails)
```pseudo
FUNCTION naiveVerify(repo, hasher, email, password)
    user = CALL repo.findByEmail(email)
    IF user IS NULL
        RETURN error(404, "No such user")    // 5 ms + explicit leak!
    END IF
    IF NOT CALL hasher.verify(user.hash, password)
        RETURN error(401, "Wrong password")  // 220 ms + explicit leak!
    END IF
END FUNCTION
```

## 3. Forces and Constraints
- Must equalize **both** response body/status **and** compute time across valid and invalid accounts.
- Must use constant-time byte comparison (`constantTimeEquals`) for HMACs/token hashes.

## 4. The Pattern
1. **Dummy Hash Verification**: If the user is not found, verify the candidate password against a precomputed `DUMMY_ARGON2ID_HASH` so Argon2id still runs for ~200 ms.
2. **Uniform Responses**: Return identical status codes and wording on login (`401 Invalid credentials`), signup (`202 Accepted`), and forgot-password (`202 If an account exists, an email was sent`).
3. **Async Email Dispatch**: Enqueue emails to a background worker rather than blocking the HTTP response (since sending an email only for existing users would create a 400 ms SMTP timing leak!).

## 5. Pseudocode
```pseudo
CONSTANT DUMMY_HASH = "$argon2id$v=19$m=19456,t=2,p=1$..."

FUNCTION uniformLogin(repo, hasher, email, password)
    user = CALL repo.findByEmail(LOWERCASE(TRIM(email)))
    hashToCheck = IF user IS NOT NULL THEN user.passwordHash ELSE DUMMY_HASH
    ok = CALL hasher.verify(hashToCheck, password)

    IF user IS NULL OR NOT ok
        RETURN status(401, "Invalid email or password")
    END IF
    RETURN status(200, user.id)
END FUNCTION
```

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant Attacker
    participant API
    participant DB
    participant Hasher

    Attacker->>API: POST /login (unknown@x.com)
    API->>DB: SELECT user (~3ms)
    DB-->>API: NULL
    API->>Hasher: verify(DUMMY_HASH, pw) (~200ms)
    API-->>Attacker: 401 Invalid email or password (~203ms)
```

## 7. Data Model & Constraints Required
- No extra DB tables; ensure `DUMMY_HASH` uses the **exact same** Argon2id cost parameters as active user hashes.

## 8. Trace Tables (Naive vs Fixed)
| Path | Naive Latency & Status | Fixed Latency & Status |
| :--- | :--- | :--- |
| Unknown email | ~5 ms, `404` | ~203 ms, `401 Invalid email or password` |
| Known email, wrong password | ~203 ms, `401` | ~203 ms, `401 Invalid email or password` |

## 9. Round Trips, Locks & Consistency Level
- **Round trips:** 1 `SELECT` (unchanged).

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Compiler/JIT optimizes away unused dummy verify** | Timing gap returns | Incorporate `user IS NOT NULL AND ok` cleanly after verify |
| **SMTP call inside request handler** | Forgot-password takes 500 ms for real users, 5 ms for fake | Always enqueue email sends asynchronously |

## 11. Security & Privacy Notes
- Combine uniform responses with **rate limiting** so attackers cannot brute-force credentials.

## 12. Datastore Variants
- Datastore-independent; applies to SQL, MongoDB, DynamoDB, and Redis lookups equally.

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Unknown vs known wrong password | Measure status, body, and p50 latency | Identical status/body; latency within noise floor |

## 14. When NOT to Use It
- Internal admin tools behind SSO where UX clarity outweighs external enumeration risk.

## 15. Related Patterns
- [Enumeration Protection](../08-hardening/01-enumeration-protection.md)

## 16. Interview Questions
<details>
<summary>1. Why does forgot-password still leak user existence even with a uniform message if it sends email synchronously?</summary>
Connecting to an SMTP/email API takes 100–500 ms only when the user exists, creating a clear timing side channel. Always enqueue emails asynchronously.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Uniform Forgot-Password Handler</summary>
```pseudo
FUNCTION requestReset(repo, queue, email)
    user = CALL repo.findByEmail(LOWERCASE(TRIM(email)))
    IF user IS NOT NULL
        ENQUEUE queue, "send_reset_email", { userId: user.id }
    END IF
    RETURN status(202, "If that email is registered, a reset link has been sent.")
END FUNCTION
```
</details>

## 18. Summary
- Equalize **status**, **body**, **Argon2id work** (dummy hash), and **async email dispatch**.

## 19. Further Reading
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Login in One Query](./05-login-in-one-query-with-lockout-fields.md) | [02 Passwords](./README.md) | [03 Tokens](../03-tokens/README.md) |
