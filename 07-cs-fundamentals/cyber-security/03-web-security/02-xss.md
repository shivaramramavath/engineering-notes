# Cross-Site Scripting (XSS)

> **Summary:** Cross-Site Scripting (XSS) is a client-side injection flaw (`A05:2025`) where untrusted data is rendered into a web page and executed as JavaScript in the victim's browser, prevented by context-aware output encoding, safe DOM APIs, and a strict Content Security Policy (CSP).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md) |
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
**Cross-Site Scripting (XSS)** (CWE-79, under **`A05:2025` Injection**) occurs when an application includes untrusted data in a web page or client-side DOM without proper context-aware encoding or sanitisation. The victim's browser cannot tell legitimate site scripts apart from injected scripts, so the injected script executes with the full privileges of that **origin** (able to read DOM content, make authenticated API calls, or perform actions as the user).

---

## 2. Why It Exists
Web browsers execute HTML, CSS, and JavaScript delivered from the same origin under the **Same-Origin Policy (SOP)**. Because HTML documents mix structural markup, inline event handlers, attributes, URLs, and scripts in a single text stream, rendering raw user input (such as a search term or profile bio) without encoding allows data to break out into an executable context.

---

## 3. Intuition & Analogy
Imagine a theatre stage where the scriptwriter prints audience suggestions directly onto the actors' cue cards. If an audience member submits `"Hello"`, the actor says `"Hello"`. If they submit `"Hello. [STAGE DIRECTION: Hand the stage keys to the front row]"`, and the printer doesn't mark it clearly as spoken dialogue, the actor obeys the stage direction. **Context-aware output encoding** puts quotation marks and literal escaping around the audience text so the actor always treats it as harmless dialogue, never as a stage direction.

---

## 4. How It Works
XSS has three primary delivery patterns:
1. **Stored (Persistent) XSS:** Untrusted input is saved in the database (e.g., a comment or profile name) and rendered unencoded to every user who views that page.
2. **Reflected (Non-Persistent) XSS:** Untrusted input in an HTTP request (e.g., `?q=...`) is immediately echoed back unencoded in the server's HTTP response.
3. **DOM-based XSS:** The server response is static, but client-side JavaScript reads an untrusted source (e.g., `location.search`) and writes it to an unsafe DOM sink (e.g., `element.innerHTML`).

```mermaid
flowchart LR
    A["Untrusted Input (URL, Form, DB)"] --> B{"Encoding / Safe Sink Applied?"}
    B -- "No (Raw HTML / innerHTML)" --> C["Browser Parses Input as Script"]
    C --> D["Executes in Victim's Origin"]
    B -- "Yes (Context-Aware Encoding / textContent)" --> E["Browser Renders Harmless Literal Text"]
```

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Output Encoding** | Converting characters (`<`, `>`, `&`, `"`, `'`) into safe representations (like `&lt;`) for the specific HTML/attribute/JS/URL context. |
| **Safe DOM Sink** | DOM APIs like `textContent` or `innerText` that insert text without parsing HTML or executing scripts (unlike `innerHTML`). |
| **HTML Sanitiser** | A library (e.g., DOMPurify) that parses rich HTML and strips dangerous tags/attributes (`<script>`, `onerror`, `javascript:` URLs) when rich text is required. |
| **`HttpOnly` Cookie** | A cookie flag that blocks `document.cookie` access from JavaScript, limiting token theft if XSS occurs (though XSS can still issue authenticated `fetch` requests). |
| **CSP** | Content Security Policy; an HTTP response header restricting where scripts may load from and disabling unsafe inline scripts. |

---

## 6. Worked Example / Numerical
Consider a harmless illustration of rendering a user's display name in a greeting:

**Vulnerable server template (raw interpolation):**
```html
<!-- Raw input: <span class="badge">Guest</span> -->
<p>Welcome, {{ raw_username }}</p>
```
If `raw_username` contains HTML/script markup, the browser parses it as active DOM elements.

**Safe server template (HTML-body encoding):**
```html
<!-- Escaped output: &lt;span class=&quot;badge&quot;&gt;Guest&lt;/span&gt; -->
<p>Welcome, {{ html_escape(raw_username) }}</p>
```
The browser displays the literal characters `<span ...>` as plain text.

**Safe client-side DOM update:**
```javascript
// Unsafe sink: parses HTML
// el.innerHTML = userInput;

// Safe sink: treats input strictly as text
el.textContent = userInput;
```

**Why context matters:**
HTML-entity encoding (`&lt;`) works inside HTML element bodies (`<p>...</p>`), but is **not** enough if you place input inside a `href` attribute (`<a href="{{ input }}">`), where a `javascript:` URI scheme can still execute without `<` or `>`. Always validate URLs to allow only `https:` or `http:` schemes.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Role | Trade-Offs |
| :--- | :--- | :--- |
| **Auto-Escaping Templates (React JSX, Jinja2, Go `html/template`)** | Primary defence for HTML | Must avoid escape hatches (`dangerouslySetInnerHTML`, `\|safe`) |
| **Safe DOM APIs (`textContent`)** | Primary defence for DOM XSS | Cannot render rich formatting |
| **HTML Sanitiser (DOMPurify)** | Required for user-authored rich HTML | Must stay updated; misconfigured allowlists can re-introduce risk |
| **Strict CSP (nonces / hashes)** | Defence-in-depth | Requires refactoring inline scripts and event handlers |
| **`HttpOnly` Cookies** | Reduces session-cookie theft | Does not stop XSS from making authenticated requests on the user's behalf |

---

## 8. Comparison Table
| Feature | Stored XSS | Reflected XSS | DOM-Based XSS |
| :--- | :--- | :--- | :--- |
| **Where Payload Lives** | Server database | HTTP request (query/form) | Client-side URL/storage/DOM |
| **Server Sends Unencoded Input?** | Yes | Yes | No (client JS creates it) |
| **User Interaction Needed** | Viewing the affected page | Clicking a crafted link/form | Clicking a crafted link/hash |
| **Primary Fix** | Encode on output + sanitise rich HTML | Encode on output | Use `textContent` / safe DOM APIs |

---

## 9. Real-World Usage
- **Modern Frontend Frameworks:** React (JSX `{value}`), Angular, and Vue automatically HTML-escape interpolated text by default.
- **Rich-Text Editors:** Blogs and issue trackers that allow Markdown or formatted HTML render it through a strict allowlist sanitiser (such as DOMPurify) and often serve user-uploaded previews from a separate sandboxed origin.
- **Cookie & Header Hardening:** Production apps combine auto-escaping with `HttpOnly` session cookies and a nonce-based CSP.

---

## 10. Common Misconceptions
1. **"`HttpOnly` cookies prevent XSS."** — False. `HttpOnly` only prevents JavaScript from reading `document.cookie`. An XSS script running in the user's browser can still call `fetch()` with the browser automatically attaching cookies, or capture keystrokes on the page.
2. **"HTML-escaping `<` and `>` stops all XSS."** — False. Unquoted HTML attributes, `href="javascript:..."` URLs, and JavaScript string literals require **context-specific** encoding or URL-scheme allowlisting.
3. **"Client-side input validation stops XSS."** — False. Attackers can send requests directly via `curl` or a proxy, bypassing browser validation; defence must happen on output rendering and server/client sinks.

---

## 11. Quick Revision
- **XSS (`A05:2025`)** executes untrusted script inside the victim's browser origin.
- **Three types:** **Stored** (persisted in DB), **Reflected** (echoed from request), **DOM-based** (client JS writes untrusted source to unsafe sink).
- **Primary defence:** **Context-aware output encoding** (HTML body, attribute, JS, URL) and **safe DOM APIs** (`textContent`).
- **Rich HTML:** Use a maintained allowlist **HTML sanitiser** (e.g., DOMPurify).
- **Defence in depth:** **CSP** (no `unsafe-inline`, nonce/hash-based), **`HttpOnly`** cookies, and URL scheme validation (`http:`/`https:` only).
- **1-Minute Spoken Interview Answer:** "Cross-Site Scripting happens when untrusted input is rendered in a browser context where it's interpreted as executable JavaScript, running with the full permissions of that origin. It comes in three forms: Stored, Reflected, and DOM-based. The primary defence is context-aware output encoding—using auto-escaping templates on the server and safe DOM sinks like `textContent` on the client—plus validating URLs to `http:` or `https:` when rendering links. For defence in depth, we add a strict Content Security Policy to block inline scripts and `HttpOnly` cookies to protect session tokens."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Stored, Reflected, and DOM-based XSS?</summary>

- **Concise Answer (2–5 sentences):** Stored XSS saves untrusted input in the server's database and serves it unencoded to anyone viewing that page. Reflected XSS echoes untrusted input immediately from the HTTP request into the response without encoding. DOM-based XSS happens purely on the client when JavaScript reads an untrusted source (like `location.search`) and passes it to an unsafe sink (like `innerHTML`) without the server ever reflecting it.
- **Go Deeper:** Because DOM-based XSS never touches the server response HTML, server-side output encoding cannot fix it—you must fix the client-side JavaScript sink.
- **Likely Follow-Up:** *Which type is easiest to miss in server-side code review?* — DOM-based XSS, because it lives in frontend JavaScript rather than backend templates.
- **Common Trap:** Confusing Stored XSS with SQL injection just because it uses a database.
</details>

<details>
<summary>2. [Basic] Why is `element.textContent` safer than `element.innerHTML`?</summary>

- **Concise Answer (2–5 sentences):** `innerHTML` invokes the browser's HTML parser on the assigned string, creating DOM elements and potentially executing event handlers or scripts. `textContent` inserts the string strictly as a plain text node, so characters like `<` and `>` are displayed literally and never parsed as HTML.
- **Go Deeper:** Similarly, avoid `document.write()`, `insertAdjacentHTML()`, and `eval()` with untrusted data.
- **Likely Follow-Up:** *What if you actually need to render bold/italic HTML from a user?* — Sanitise the HTML first using a battle-tested allowlist library like DOMPurify before assigning it.
- **Common Trap:** Using `innerHTML` and trying to strip `<script>` tags with a simple regex (easily bypassed via other tags/attributes).
</details>

<details>
<summary>3. [Basic] Does setting the `HttpOnly` flag on session cookies prevent XSS?</summary>

- **Concise Answer (2–5 sentences):** No. `HttpOnly` prevents JavaScript from reading `document.cookie`, which stops direct cookie exfiltration. However, an XSS payload still executes inside the victim's authenticated origin and can send `fetch()` requests (cookies are attached automatically by the browser) or alter page content.
- **Go Deeper:** `HttpOnly` is an essential defence-in-depth control, not a root-cause fix for XSS.
- **Likely Follow-Up:** *What about `localStorage` for storing tokens?* — `localStorage` is always readable by JavaScript on the origin, so any XSS can read tokens stored there.
- **Common Trap:** Claiming "`HttpOnly` makes XSS harmless."
</details>

<details>
<summary>4. [Intermediate] Why is "context-aware" output encoding necessary instead of a single `htmlEscape()` function?</summary>

- **Concise Answer (2–5 sentences):** Different parts of an HTML document follow different parsing rules. HTML-entity encoding (`&lt;`, `&quot;`) protects HTML element bodies and double-quoted attributes, but it does not stop a `javascript:` URI inside `<a href="...">` or an unquoted attribute breakout, nor is it safe inside a `<script>` block. Each context requires its own encoding or validation rule.
- **Go Deeper:** For URLs (`href`, `src`), enforce an allowlist of schemes (`https:`, `http:`) before rendering.
- **Likely Follow-Up:** *How should you pass server data into client-side JavaScript safely?* — Serialise it as JSON inside a `<script type="application/json">` data block and parse it with `JSON.parse()`, rather than interpolating into inline JS.
- **Common Trap:** Using `htmlEscape()` inside `<script>var x = "{{ val }}";</script>` and assuming it is safe.
</details>

<details>
<summary>5. [Intermediate] How does a Content Security Policy (CSP) help mitigate XSS?</summary>

- **Concise Answer (2–5 sentences):** CSP is an HTTP response header that tells the browser which script sources are trusted. A strict CSP disables `unsafe-inline` scripts and `eval()`, requiring scripts to match a cryptographically random per-request `nonce` or a hash. Even if an attacker injects markup into the HTML, the browser refuses to execute inline scripts lacking the valid nonce.
- **Go Deeper:** CSP is a strong second line of defence (defence-in-depth), not an excuse to skip output encoding.
- **Likely Follow-Up:** *Why is `script-src 'self'` alone often weak?* — If the site hosts JSONP endpoints, AngularJS, or user-uploaded JS under `'self'`, attackers may still abuse those endpoints.
- **Common Trap:** Configuring CSP with `script-src 'self' 'unsafe-inline'`, which defeats its XSS protection.
</details>

<details>
<summary>6. [Intermediate] Why does a simple regex that strips `<script>` tags fail to stop XSS?</summary>

- **Concise Answer (2–5 sentences):** HTML has dozens of ways to trigger JavaScript beyond `<script>` tags—such as inline event handlers on images or SVG elements, or `javascript:` URLs. Regexes also struggle with nested tags, case variations, and browser HTML-parser quirks. A real HTML parser with an allowlist (like DOMPurify) is required.
- **Go Deeper:** Blocklist filtering ("remove bad tags") almost always misses edge cases, whereas allowlist sanitisation ("keep only `<b>`, `<i>`, `<p>` with safe attributes") is robust.
- **Likely Follow-Up:** *When should you sanitise input—on input or on output?* — Encode/sanitise at the point of output (or right before rendering rich HTML) because you may render the same data in multiple contexts (HTML, CSV, JSON).
- **Common Trap:** Writing custom string-replace rules like `.replace("<script>", "")`.
</details>

<details>
<summary>7. [Intermediate] How does React's JSX protect against XSS, and where can developers still break it?</summary>

- **Concise Answer (2–5 sentences):** React automatically escapes values interpolated inside JSX (`<div>{userInput}</div>`) before inserting them into the DOM, treating them as text. Developers can still introduce XSS by using `dangerouslySetInnerHTML` with unsanitised HTML, or by passing unvalidated `javascript:` URLs into `<a href={userUrl}>`.
- **Go Deeper:** Ref-based direct DOM manipulation (`ref.current.innerHTML = ...`) also bypasses React's escaping.
- **Likely Follow-Up:** *How do you safely use `dangerouslySetInnerHTML` if needed?* — Sanitise the string with DOMPurify immediately before passing it in.
- **Common Trap:** Assuming React apps cannot have XSS vulnerabilities.
</details>

<details>
<summary>8. [Advanced] Compare XSS and CSRF in terms of trust boundaries.</summary>

- **Concise Answer (2–5 sentences):** CSRF abuses the browser's trust in a *user's session* from another origin (tricking the browser into sending an authenticated request), but the attacker cannot read the response due to the Same-Origin Policy. XSS breaks the *site's own origin* by running attacker JavaScript inside it—meaning XSS can read responses, steal data, and bypass CSRF tokens completely.
- **Go Deeper:** Because XSS runs inside the same origin, an XSS script can simply read any anti-CSRF token from the DOM or a response and include it in forged requests.
- **Likely Follow-Up:** *If an app has XSS, do CSRF tokens protect it?* — No; XSS bypasses CSRF defences on that origin.
- **Common Trap:** Confusing which vulnerability requires Same-Origin execution (XSS) versus cross-origin request triggering (CSRF).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A web app renders a user's website link as `<a href="{{ user_url }}">Profile</a>` using a template engine that auto-escapes `<`, `>`, `"`, and `'`. Is this safe against XSS?
- **Solution:** **No.** HTML-entity escaping does not block `javascript:` URLs because `javascript:...` requires no `<` or `>` characters. **Fix:** Validate `user_url` on the server/client to allow only `http:` or `https:` schemes before rendering.

**Problem 2:** A single-page app reads `?name=...` from `window.location.search` and displays it with `document.getElementById("greeting").innerHTML = "Hi " + name`. Identify the XSS type and fix it.
- **Solution:** **DOM-based XSS.** Fix by replacing `innerHTML` with `textContent`: `document.getElementById("greeting").textContent = "Hi " + name;`.

---

## 14. Further Reading
- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [MDN: Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)

---
**Navigation:** [Previous: SQL Injection](./01-sql-injection.md) | [Module Index](./README.md) | [Next: Cross-Site Request Forgery (CSRF)](./03-csrf.md)
