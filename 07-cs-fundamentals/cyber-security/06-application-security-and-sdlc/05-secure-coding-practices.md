# Secure Coding Practices

> **Summary:** Secure coding practices are defensive programming habits—such as strict input validation, context-aware output encoding, parameterised queries, safe memory/error handling, and least-privilege defaults—that prevent common vulnerabilities at the source-code level.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Secure SDLC](./00-secure-sdlc.md), [OWASP Top 10:2025 Overview](../03-web-security/00-owasp-top-10-overview.md) |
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
**Secure coding practices** are language- and framework-level engineering standards designed to eliminate whole classes of vulnerabilities (Injection `A05:2025`, Broken Access Control `A01:2025`, Cryptographic Failures `A04:2025`, and Mishandling of Exceptional Conditions `A10:2025`) while writing code.

Core pillars include:
1. **Input Validation (Allowlisting):** Checking type, length, format, and range at trust boundaries.
2. **Parameterisation & Context-Aware Encoding:** Separating code from data (prepared statements for SQL, auto-escaping templates for HTML/JS).
3. **Explicit Authorisation Checks:** Verifying object-level ownership on every request.
4. **Safe Error Handling (`A10:2025`):** Failing closed without leaking stack traces, SQL errors, or internal paths.
5. **Memory & Concurrency Safety:** Using bounds-checked abstractions or memory-safe languages, and guarding against race conditions (TOCTOU).

## 2. Why It Exists
Firewalls and WAFs are perimeter Band-Aids—they cannot understand application intent or fix unsafe code paths. Secure coding exists because:
- **Code Is the Primary Attack Surface:** Most injection, XSS, path traversal, and authorisation bugs stem from a handful of unsafe APIs (string concatenation in SQL, `eval()`, `dangerouslySetInnerHTML`, raw `strcpy`).
- **Paved Roads Scale Better Than Audits:** Replacing unsafe patterns with safe-by-default frameworks (ORMs, React JSX auto-escaping, memory-safe Rust/Go/Java) eliminates entire bug classes permanently.

## 3. Intuition & Analogy
Think of **prepared statements vs. string concatenation** like a printed cheque vs. a blank note. If you write *"Pay [blank] dollars"* on a blank note and let the customer fill in the line, they might write *"100 and also transfer the whole account."* A prepared statement is a structured form with typed boxes: the SQL engine compiles the instruction (*"look up user where id = ?"*) first, and the input box is strictly treated as inert data—it can never rewrite the form's instructions.

## 4. How It Works
Every untrusted input crosses a trust boundary and should pass through a layered defensive pipeline before reaching a sensitive sink.

```mermaid
flowchart LR
    In["Untrusted Input"] --> Val["1. Schema & Allowlist Validation<br/>(Type, Length, Range)"]
    Val --> Authz["2. Server-Side AuthN & AuthZ<br/>(Verify Ownership / Role)"]
    Authz --> Sink["3. Safe Sink API<br/>(Prepared Statement / Safe Parser)"]
    Sink --> Out["4. Context-Aware Output Encoding<br/>(HTML / JSON / URL)"]
    Sink -. "On Error" .-> Fail["5. Fail-Closed Generic Response<br/>+ Internal Structured Log"]
```

Key defensive rules:
- **Allowlist > Denylist:** Reject everything not explicitly permitted (e.g., `^[a-zA-Z0-9_-]{3,20}$`), rather than trying to strip bad substrings like `<script>` (which attackers bypass via case/encoding tricks).
- **Safe Defaults & Fail-Closed (`A10:2025`):** In `try/catch` blocks, ensure an exception denies access rather than falling through to an `allow` branch; return generic error IDs to clients and log full details internally.
- **Immutable/Safe APIs:** Prefer `execFile(cmd, argsArray)` over `exec(shellString)` to prevent OS command injection; use `crypto.timingSafeEqual` for secret/HMAC comparisons to prevent timing side-channels.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Allowlist Validation** | Accepting only inputs matching a strict known-good schema/pattern and rejecting all others. |
| **Parameterised Query** | A SQL query where structure is compiled separately from bound data parameters, preventing SQL injection. |
| **Context-Aware Encoding** | Escaping output specifically for its destination context (HTML body, HTML attribute, JS string, URL query). |
| **Fail-Closed (Fail-Safe Default)** | Ensuring errors, timeouts, or unhandled exceptions result in denying access rather than granting it. |
| **TOCTOU** | Time-of-Check to Time-of-Use; a race condition where a resource state changes between validation and execution. |
| **`A10:2025` Mishandling of Exceptional Conditions** | OWASP Top 10:2025 category covering uncaught exceptions, fail-open logic, and sensitive error disclosures. |

## 6. Worked Example / Numerical
**Scenario:** Compare two implementations of a balance-transfer endpoint to see how **TOCTOU race conditions** and **SQL injection** occur and how secure coding fixes them.

**Vulnerable Pseudocode:**
```pseudo
// 1. SQLi risk + 2. TOCTOU race condition (read-then-write without lock)
balance = db.query("SELECT balance FROM accounts WHERE id = " + req.userId)
if balance >= req.amount:
    // Two concurrent requests can both pass this check before either deducts!
    db.query("UPDATE accounts SET balance = balance - " + req.amount + " WHERE id = " + req.userId)
```

**Secure Pseudocode:**
```pseudo
// 1. Validate amount > 0 (type & range)
// 2. Use parameterised atomic conditional update inside a DB transaction
rowsUpdated = db.execute(
    "UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?",
    [validatedAmount, authUserId, validatedAmount]
)
if rowsUpdated == 0:
    return 400 "Insufficient funds" // Fail closed; no stack trace leaked
```
**Result:**
- Parameterised `?` placeholders eliminate SQL injection (`A05:2025`).
- Using `authUserId` from the verified session (not `req.userId`) prevents IDOR (`A01:2025`).
- Atomic `WHERE balance >= ?` in a single `UPDATE` eliminates the TOCTOU race condition (even if 10 concurrent requests arrive simultaneously, only valid ones succeed).

## 7. Advantages, Disadvantages & Trade-Offs
| Practice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Strict Allowlist Validation** | Stops malformed data early; shrinks attack surface. | Can reject legitimate edge cases (e.g., Unicode names with apostrophes like `O'Connor`) if regexes are overly restrictive. |
| **Memory-Safe Languages (Rust, Go, Java)** | Eliminates buffer overflows and use-after-free by design. | Migration cost for legacy C/C++ codebases; GC pauses (Java/Go) or steeper learning curve (Rust). |
| **Fail-Closed Error Handling** | Prevents bypasses and info leaks (`A10:2025`). | Poorly designed fallbacks can cause availability friction if transient errors aren't retried cleanly. |

## 8. Comparison Table
| Vulnerability Class | Insecure Pattern | Secure Coding Pattern |
| :--- | :--- | :--- |
| **SQL Injection (`A05:2025`)** | `"SELECT * FROM users WHERE id=" + id` | Prepared statement / ORM parameter binding |
| **XSS (`A05:2025`)** | `el.innerHTML = userBio` | `el.textContent = userBio` or auto-escaping framework |
| **Command Injection** | `os.system("ping " + host)` | `subprocess.run(["ping", "-c", "1", host], shell=False)` |
| **Path Traversal** | `open("/uploads/" + filename)` | Map ID -> random UUID key; or `realpath()` prefix check |
| **Timing Attack** | `if token == expected_token:` | `hmac.compare_digest(token, expected_token)` |
| **Insecure Randomness** | `Math.random()` / `random.randint()` | CSPRNG (`secrets.token_bytes()`, `crypto.randomBytes()`) |

## 9. Real-World Usage
- **Safe-by-Default Frameworks:** React/Angular automatically HTML-escape JSX/template expressions; Django/SQLAlchemy parameterise queries by default unless developers opt into `raw()` / `mark_safe()`.
- **C/C++ Hardening:** Where C/C++ is required (kernels, browsers), teams enable compiler protections (`-fstack-protector-strong`, ASLR, Control Flow Integrity), static analysers, and progressively rewrite parsers in Rust.
- **OWASP ASVS (Application Security Verification Standard):** Engineering teams use ASVS Level 1/2 checklists during PR reviews to verify auth, validation, crypto, and error-handling hygiene.

## 10. Common Misconceptions
- **"Client-side validation in React/HTML protects the backend."** Attackers bypass browser UIs using `curl` or proxies; client validation is for UX only—security validation **must** happen server-side.
- **"Sanitising SQL characters (like stripping `'`) prevents SQL injection."** Denylists fail against numeric contexts, encoding tricks, or second-order SQLi; only parameterised queries/prepared statements separate code from data.
- **"Using `UUID` or `try/catch` makes everything safe."** Empty `catch (e) {}` blocks can silently skip security checks and fail open (`A10:2025`).

## 11. Quick Revision
- **Validate on the server** using strict **allowlists** (type, length, range, format)—never rely on client-side checks or denylists.
- **Separate code from data:** use parameterised queries for SQL, `shell=False` argument arrays for OS commands, and context-aware encoding for HTML/JS/URLs.
- **Check authorisation on every object access** using the server-verified user identity, not client-supplied IDs.
- **Fail closed (`A10:2025`):** catch exceptions explicitly, deny access on failure, and return generic error messages while logging details internally.
- Use **CSPRNGs** for tokens and **constant-time comparison** for secrets/HMACs.
- **1-Minute Spoken Interview Answer:** "Secure coding prevents vulnerabilities right in the source code by applying safe-by-default patterns at every trust boundary. That means validating all inputs server-side with strict allowlists, separating code from data using parameterised SQL queries and context-aware output encoding, enforcing object-level authorisation on every request, and handling errors fail-closed without leaking stack traces—which maps to OWASP A10:2025. We also use CSPRNGs for security tokens, constant-time comparisons for secrets, and atomic database updates to prevent TOCTOU race conditions."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is allowlist input validation preferred over denylist (blacklist) validation?</summary>

- **Concise Answer (2–5 sentences):** Denylist validation tries to block known bad patterns (like `SELECT` or `<script>`), which attackers routinely bypass using alternate encodings, mixed case, comments, or nested payloads (`<scr<script>ipt>`). Allowlist validation defines the exact permitted characters, format, and range (e.g., an integer between 1 and 100) and rejects everything else, making bypasses far harder.
- **Go Deeper:** Note that input validation is **not** a substitute for parameterised queries or output encoding—for example, a valid last name like `O'Connor` contains an apostrophe that is legitimate data and must be handled safely by prepared statements, not blocked by validation.
- **Likely Follow-Up:** Where is denylist validation still used? Mostly as a secondary WAF layer or for known-malicious IP/hash feeds, never as the primary code-level defence.
- **Common Trap:** Relying on regex stripping (`input.replace("<script>", "")`) instead of proper context-aware encoding.
</details>

<details>
<summary>2. [Basic] Why must input validation always be performed on the server even if the frontend already validates it?</summary>

- **Concise Answer (2–5 sentences):** Frontend validation runs in the user's browser, which the user completely controls. An attacker can bypass JavaScript validation in seconds by sending HTTP requests directly with `curl` or intercepting traffic with an HTTP proxy. Client-side validation improves user experience, while server-side validation enforces security.
- **Go Deeper:** The same applies to hidden form fields, disabled UI buttons, and client-side role flags—the server must re-verify every invariant and permission.
- **Likely Follow-Up:** Should we still keep client-side validation? Yes, for immediate UX feedback and reducing accidental bad requests.
- **Common Trap:** Treating React/HTML5 `required` or `maxlength` attributes as security controls.
</details>

<details>
<summary>3. [Basic] How do parameterised queries (prepared statements) prevent SQL injection?</summary>

- **Concise Answer (2–5 sentences):** Parameterised queries send the SQL template (`SELECT * FROM users WHERE email = ?`) to the database engine to be parsed and compiled first, and then send the user input separately as a typed parameter. Because the query execution plan is already fixed, the database treats the parameter strictly as data—never as executable SQL syntax—even if it contains quotes or SQL keywords.
- **Go Deeper:** One caveat: SQL **identifiers** (table names, column names, `ORDER BY` direction) cannot be parameterised in standard SQL. For dynamic sorting, map user input against a strict server-side allowlist (e.g., `{"name": "name", "date": "created_at"}`).
- **Likely Follow-Up:** Can stored procedures still be vulnerable to SQL injection? Yes, if the stored procedure internally concatenates strings with `EXEC(...)` instead of using parameters.
- **Common Trap:** Claiming "we use an ORM so SQL injection is impossible"—ORMs are still vulnerable if developers use raw query string interpolation.
</details>

<details>
<summary>4. [Intermediate] What is OWASP `A10:2025` (Mishandling of Exceptional Conditions), and how do you code against it?</summary>

- **Concise Answer (2–5 sentences):** `A10:2025` covers failures where applications handle errors, timeouts, or edge-case states unsafely—such as failing open (granting access when an auth check throws an exception), crashing into denial of service, or leaking stack traces and SQL queries to users. You prevent it by using explicit fail-closed `try/catch` blocks, returning generic error messages with a correlation ID to clients, and logging full diagnostics securely on the server.
- **Go Deeper:** Resource cleanup in `finally` / `defer` / `with` blocks also matters: leaking database connections or file descriptors during exceptions can turn minor errors into a DoS.
- **Likely Follow-Up:** Give an example of "failing open." A middleware checks `if (!authService.isBanned(user)) allow()`, and when `authService` times out, the `catch` block logs a warning and calls `next()`, letting banned users through.
- **Common Trap:** Wrapping entire functions in `catch (Exception e) { return true; }` or returning raw exception messages in API JSON responses.
</details>

<details>
<summary>5. [Intermediate] What is a TOCTOU (Time-of-Check to Time-of-Use) race condition, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** TOCTOU occurs when a program checks a condition (like sufficient balance, a file's permissions, or whether a coupon is unused) and then acts on it in a separate step, allowing a concurrent request or process to alter the state in between. You fix it by making the check and update **atomic**—such as using a single conditional SQL `UPDATE ... WHERE balance >= amount`, database row locks (`SELECT ... FOR UPDATE`), or atomic filesystem operations.
- **Go Deeper:** In web apps, attackers exploit TOCTOU by firing dozens of parallel HTTP requests at the exact same millisecond (e.g., redeeming a single-use gift card 10 times).
- **Likely Follow-Up:** Can an in-memory mutex in Node.js/Python fix a TOCTOU bug in production? Only on a single process; in multi-instance deployments, locking must live in the database or a distributed lock.
- **Common Trap:** Checking `if (coupon.used == false)` in application code and then updating `coupon.used = true` in a separate query.
</details>

<details>
<summary>6. [Intermediate] Why should secret tokens or HMAC signatures be compared using constant-time functions?</summary>

- **Concise Answer (2–5 sentences):** Standard string comparison (`==`) returns `false` on the very first mismatched byte. An attacker measuring tiny response-time differences across thousands of requests can deduce a secret byte-by-byte (a **timing side-channel attack**). Constant-time functions like `hmac.compare_digest` or `crypto.timingSafeEqual` always compare every byte in fixed time regardless of where a mismatch occurs.
- **Go Deeper:** Even over networks with jitter, statistical averaging over repeated requests can leak short MACs or API tokens if early-exit comparisons are used.
- **Likely Follow-Up:** What about comparing `Math.random()` vs CSPRNG for generating those tokens? Always use a CSPRNG (`crypto.randomBytes`, `secrets.token_urlsafe`) because non-cryptographic PRNGs have predictable internal states.
- **Common Trap:** Using `==` for webhook HMAC verification and assuming network latency hides timing differences.
</details>

<details>
<summary>7. [Advanced] How do you securely implement a file-download or file-upload feature to prevent path traversal and stored XSS?</summary>

- **Concise Answer (2–5 sentences):** Never use user-supplied filenames directly in filesystem paths; generate a random UUID as the storage key and store the original filename only as metadata. Serve downloads from a separate sandboxed domain/bucket with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` so uploaded HTML/SVG files cannot execute JavaScript in your main origin. On upload, validate magic bytes, enforce size limits, and scan/re-encode untrusted media.
- **Go Deeper:** If you must resolve a relative path on disk, canonicalise it with `realpath()`/`Path.resolve()` and verify that the resolved path starts with the exact intended base directory plus a path separator.
- **Likely Follow-Up:** Why is `X-Content-Type-Options: nosniff` important? It stops browsers from MIME-sniffing a `.txt` or `.jpg` file containing HTML/JS and executing it as a script.
- **Common Trap:** Only checking `filename.endsWith(".png")` or `filename.replace("../", "")` (bypassed by `....//`).
</details>

<details>
<summary>8. [Advanced] How does context-aware output encoding prevent XSS better than generic input stripping?</summary>

- **Concise Answer (2–5 sentences):** Different output contexts interpret characters differently: `<` is special in HTML body, `"` breaks out of an HTML attribute, `'` or `\` breaks out of a JavaScript string, and `javascript:` is dangerous inside an `href` URL. Generic input stripping either breaks legitimate text or misses context-specific vectors (like `href="javascript:..."`, which has no `<script>` tag). Context-aware encoding escapes data specifically for the exact sink where it is rendered.
- **Go Deeper:** Modern frameworks (React JSX, Go `html/template`) apply context-aware encoding automatically, but developers break this protection whenever they use escape hatches (`dangerouslySetInnerHTML`, `v-html`, or unvalidated `href={userUrl}`).
- **Likely Follow-Up:** How do you safely validate a user-supplied URL for an `<a href>`? Parse the URL and strictly allowlist only `https:` and `http:` schemes.
- **Common Trap:** HTML-encoding a string and then dropping it into an unquoted `<script>var x = ...;</script>` block or `href` attribute.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Spot two vulnerabilities in this Node.js snippet and rewrite it securely:
```text
app.get('/sort', (req, res) => {
  const col = req.query.col || 'created_at';
  db.query(`SELECT id, title FROM posts ORDER BY ${col}`);
});
```
- **Solution:**
  1. **SQL Injection (`A05:2025`):** `col` is interpolated directly into `ORDER BY` (which cannot use `?` parameter binding).
  2. **Missing Error Handling (`A10:2025`):** Unhandled query errors could crash or leak DB details.
  - **Fix:** Map `req.query.col` through an explicit allowlist:
    `const ALLOWED = { created_at: 'created_at', title: 'title' }; const safeCol = ALLOWED[req.query.col] ?? 'created_at';` and wrap the query in a `try/catch` returning a generic `500` error.

**Problem 2:** Why is `if (path.includes("..")) throw Error()` insufficient to stop path traversal?
- **Solution:** Attackers can use URL encoding (`%2e%2e%2f`), double encoding, or OS-specific separators (`\`). The robust fix is canonicalising the full path (`path.resolve(baseDir, userPath)`) and asserting `resolved.startsWith(baseDir + path.sep)`—or better, never using user input in file paths at all.

## 14. Further Reading
- [OWASP Secure Coding Practices — Quick Reference Guide](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---
**Navigation:** [Previous: Software Supply Chain Security](./04-software-supply-chain-security.md) | [Module Index](./README.md) | [Next: DevSecOps](./06-devsecops.md)
