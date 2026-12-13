# Clickjacking

> **Summary:** Clickjacking (UI Redressing) tricks a user into clicking hidden or disguised elements of a target site embedded inside an attacker-controlled `<iframe>`, prevented by `Content-Security-Policy: frame-ancestors` and `X-Frame-Options`.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Cross-Site Request Forgery (CSRF)](./03-csrf.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Clickjacking** (UI Redressing, CWE-1021, under **`A06:2025` Insecure Design** / **`A02:2025` Security Misconfiguration**) is an interface-level attack where a malicious page embeds a legitimate target web application inside a transparent or disguised `<iframe>`, positioning a sensitive button (such as "Delete Account", "Approve OAuth", or "Transfer") directly underneath a harmless-looking decoy button ("Play Video" or "Claim Prize"). When the user clicks the decoy, their browser delivers the click to the target site's authenticated session.

---

## 2. Why It Exists
Browsers allow any website to embed another URL inside an `<iframe>` unless the target server explicitly opts out via HTTP response headers. Because the user's click is a genuine mouse event inside the target site's own iframe, **anti-CSRF tokens do not stop clickjacking**—the target page legitimately renders and submits its own CSRF token!

---

## 3. Intuition & Analogy
Imagine placing a transparent sheet of plastic over an ATM keypad and drawing "Free Coffee" right over the "Confirm $500 Transfer" button. You are genuinely pressing the ATM's real button with your own finger, but the visual overlay misled you about what you were confirming. Framing protections (`frame-ancestors` / `X-Frame-Options`) are like a rule that says: *"This ATM screen refuses to appear behind anyone else's glass."*

---

## 4. How It Works
```mermaid
flowchart TD
    A["Victim visits evil.example"] --> B["Page loads target.example inside<br/>transparent CSS opacity:0 iframe"]
    B --> C{"Target sends frame-ancestors 'none'<br/>or X-Frame-Options: DENY?"}
    C -- "Yes" --> D["Browser blocks framing -> Attack fails"]
    C -- "No" --> E["User clicks decoy button -> Click hits<br/>real authenticated button in iframe"]
```

### Primary Defences
1. **CSP `frame-ancestors` (Modern Standard):**
   - `Content-Security-Policy: frame-ancestors 'none';` — blocks all framing (replaces `X-Frame-Options: DENY`).
   - `Content-Security-Policy: frame-ancestors 'self';` — allows framing only by the same origin.
   - `Content-Security-Policy: frame-ancestors 'self' https://partner.example;` — allows specific trusted origins (supports multiple origins, unlike `X-Frame-Options`).
2. **`X-Frame-Options` (Legacy Browser Backstop):**
   - `X-Frame-Options: DENY` or `SAMEORIGIN`. (Note: `ALLOW-FROM` is obsolete and ignored by modern browsers.)
3. **`SameSite=Strict` / `Lax` Cookies (Secondary Effect):**
   - In modern browsers, `SameSite=Lax` and `Strict` cookies are **not** sent inside cross-site iframes, so the framed page renders as logged-out! However, apps using `SameSite=None` (e.g., embedded widgets) still need `frame-ancestors`.
4. **JavaScript Frame-Busting (Legacy Only):**
   - Old `if (top !== self) top.location = self.location` scripts can be bypassed via `<iframe sandbox>` attributes and should **never** replace HTTP headers.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **UI Redressing** | Umbrella term for visual deception attacks like clickjacking where UI elements are overlaid or disguised. |
| **`frame-ancestors`** | A CSP directive controlling which parent origins are permitted to embed the page in `<frame>`, `<iframe>`, `<object>`, or `<embed>`. |
| **`X-Frame-Options`** | Legacy HTTP response header (`DENY`, `SAMEORIGIN`) controlling iframe embedding. |
| **Frame-Busting** | Legacy client-side JavaScript attempting to break out of an iframe; unreliable compared to HTTP headers. |

---

## 6. Worked Example / Numerical
Consider an OAuth consent screen (`https://auth.example/oauth/authorize`) where a user clicks "Allow Access":

**Vulnerable response headers:**
```http
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: sid=xyz; SameSite=None; Secure; HttpOnly
```
Because `SameSite=None` is set and no framing headers exist, any site can frame `/oauth/authorize` at `opacity: 0.0001` and trick the user into clicking "Allow".

**Hardened response headers:**
```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
X-Frame-Options: DENY
```
When `evil.example` attempts `<iframe src="https://auth.example/oauth/authorize">`, the browser refuses to render the document inside the frame.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Defence | Pros | Cons / Trade-Offs |
| :--- | :--- | :--- |
| **CSP `frame-ancestors`** | Supports multiple allowlisted origins; checks entire ancestor chain | Requires modern browser (all current browsers support it) |
| **`X-Frame-Options: DENY / SAMEORIGIN`** | Universal legacy support | Cannot allowlist multiple external partner origins (`ALLOW-FROM` deprecated) |
| **Confirmation / Re-auth** | Protects high-risk actions even if framing is intentionally allowed | Adds friction to UX |
| **JS Frame-Busting** | None | Bypassable with `iframe sandbox="allow-forms allow-scripts"` (omitting `allow-top-navigation`) |

---

## 8. Comparison Table
| Aspect | Clickjacking | CSRF |
| :--- | :--- | :--- |
| **Mechanism** | Visually tricks user into clicking real UI in a hidden `<iframe>` | Silently triggers HTTP request from third-party page |
| **Stopped by Anti-CSRF Tokens?** | **No** (the real framed page submits its own valid token) | **Yes** |
| **Primary Defence** | `CSP: frame-ancestors` + `X-Frame-Options` | Anti-CSRF tokens + `SameSite` cookies + Fetch Metadata |

---

## 9. Real-World Usage
- **OAuth / Payment / Banking Screens:** Identity providers and payment gateways universally send `Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY` on login, consent, and checkout pages.
- **Embeddable SaaS Widgets:** Products that legitimately embed inside customer portals (e.g., analytics dashboards) dynamically set `frame-ancestors 'self' https://customer.example` per tenant.

---

## 10. Common Misconceptions
1. **"Anti-CSRF tokens prevent clickjacking."** — False. In clickjacking, the user interacts with the real target page inside the iframe, so the page's genuine CSRF token is included automatically.
2. **"Setting `X-Frame-Options: SAMEORIGIN` checks all ancestor frames."** — In older browsers, `SAMEORIGIN` only checked the top-level frame or immediate parent inconsistently; `CSP: frame-ancestors` validates the *entire* chain of nested ancestors.
3. **"Adding a JavaScript `if (window.top !== window.self)` check is enough."** — False. An attacker can use `<iframe sandbox="allow-forms allow-scripts">` to block top-level navigation and defeat JS frame-busting.

---

## 11. Quick Revision
- **Clickjacking** embeds a target page in a transparent/disguised `<iframe>` to hijack genuine user clicks.
- **CSRF tokens do NOT stop clickjacking** because the target page submits its own valid token.
- **Primary defence:** `Content-Security-Policy: frame-ancestors 'none'` (or `'self'` / explicit allowlist), paired with `X-Frame-Options: DENY` / `SAMEORIGIN` for legacy browsers.
- **Never rely on JavaScript frame-busting** (`top !== self`) as a primary control.
- **1-Minute Spoken Interview Answer:** "Clickjacking is a UI redressing attack where a malicious page loads a target site inside a transparent iframe and overlays a decoy button over a sensitive action like 'Delete Account' or 'Approve OAuth'. Anti-CSRF tokens don't stop it because the user is clicking the real target page, which submits its own valid token. The primary defence is sending `Content-Security-Policy: frame-ancestors 'none'`—or `'self'` or specific trusted origins—alongside `X-Frame-Options: DENY` for legacy browser compatibility."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is clickjacking, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Clickjacking embeds a target website inside a transparent or disguised `<iframe>` on a malicious page, tricking the user into clicking a sensitive button while thinking they are clicking a harmless decoy. Prevent it by sending `Content-Security-Policy: frame-ancestors 'none'` (or `'self'` / an explicit origin allowlist) and `X-Frame-Options: DENY` (or `SAMEORIGIN`) on HTTP responses.
- **Go Deeper:** `frame-ancestors` is preferred in modern browsers because it validates the entire ancestor chain and supports multiple allowlisted origins.
- **Likely Follow-Up:** *Does CSP `default-src 'none'` also cover `frame-ancestors`?* — **No!** `frame-ancestors` does *not* fall back to `default-src`; you must specify `frame-ancestors` explicitly.
- **Common Trap:** Relying on JavaScript frame-busting instead of HTTP headers.
</details>

<details>
<summary>2. [Basic] Why don't anti-CSRF tokens protect against clickjacking?</summary>

- **Concise Answer (2–5 sentences):** In CSRF, a third-party site forges a request without access to the target page's DOM, so it cannot read the CSRF token. In clickjacking, the browser loads the *actual* target page inside an iframe and the user clicks its real button—so the target page submits its own legitimate CSRF token.
- **Go Deeper:** This is why web apps need *both* CSRF defences (`SameSite` + CSRF tokens) and framing defences (`frame-ancestors`).
- **Likely Follow-Up:** *Does `SameSite=Lax` help against clickjacking?* — Yes, as a side effect: browsers withhold `SameSite=Lax` cookies inside cross-site iframes, though `frame-ancestors` should still always be sent.
- **Common Trap:** Assuming CSRF protection covers all cross-site UI attacks.
</details>

<details>
<summary>3. [Basic] Compare `CSP: frame-ancestors` and `X-Frame-Options`.</summary>

- **Concise Answer (2–5 sentences):** `X-Frame-Options` is the older header supporting only `DENY` and `SAMEORIGIN` (`ALLOW-FROM` is deprecated). `CSP: frame-ancestors` is the modern standard: it checks every frame in the ancestor chain, supports `'none'`, `'self'`, and multiple explicit origins, and takes precedence over `X-Frame-Options` in modern browsers.
- **Go Deeper:** Best practice is to send both `Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY` for maximum compatibility.
- **Likely Follow-Up:** *What happens if a site needs to be framed by two different partner domains?* — Use `CSP: frame-ancestors https://partner1.example https://partner2.example;` (impossible with `X-Frame-Options`).
- **Common Trap:** Using `X-Frame-Options: ALLOW-FROM https://...`, which Chrome and Safari ignore.
</details>

<details>
<summary>4. [Intermediate] Why is JavaScript frame-busting (`if (top !== self)`) considered obsolete?</summary>

- **Concise Answer (2–5 sentences):** Attackers can neutralise JavaScript frame-busting using the HTML5 `<iframe sandbox="allow-forms allow-scripts">` attribute—allowing the framed page's forms and scripts to work while omitting `allow-top-navigation`, which blocks the script from redirecting `top.location`. HTTP headers (`frame-ancestors` / `X-Frame-Options`) are enforced by the browser before rendering and cannot be bypassed this way.
- **Go Deeper:** Browser extensions or `onbeforeunload` prompts could also interfere with legacy JS frame-busting.
- **Likely Follow-Up:** *What if a legacy page cannot set HTTP headers?* — In modern architectures, headers should be set at the reverse proxy, CDN, or load balancer layer.
- **Common Trap:** Writing a `<script>` frame-buster in `<head>` and thinking the page is protected.
</details>

<details>
<summary>5. [Intermediate] Does `CSP: default-src 'self'` protect against clickjacking?</summary>

- **Concise Answer (2–5 sentences):** No. In the Content Security Policy specification, `frame-ancestors` does **not** fall back to `default-src`. If a policy only specifies `default-src 'self'`, any external site can still embed the page in an iframe. You must explicitly include `frame-ancestors 'none'` or `frame-ancestors 'self'`.
- **Go Deeper:** Similarly, `form-action` and `base-uri` do not fall back to `default-src`.
- **Likely Follow-Up:** *What is the difference between `frame-src` and `frame-ancestors`?* — `frame-src` restricts what URLs *your page* can embed in an iframe; `frame-ancestors` restricts which parent pages can embed *your page*.
- **Common Trap:** Confusing `frame-src` (outbound) with `frame-ancestors` (inbound).
</details>

<details>
<summary>6. [Intermediate] Can clickjacking work on pages that don't use cookies (e.g., public pages or `Bearer` token SPAs)?</summary>

- **Concise Answer (2–5 sentences):** If a page holds no authenticated state in an iframe (e.g., `Bearer` tokens aren't auto-attached or `SameSite=Lax` withholds cookies), an attacker can't hijack an authenticated action—unless the user is tricked into typing credentials or interacting with a public feature. Still, sending `frame-ancestors 'none'` on all pages (especially login/consent pages) prevents credential-phishing overlays and UI spoofing.
- **Go Deeper:** Framing a real login page with an overlay can also be used for credential harvesting or tricking password managers.
- **Likely Follow-Up:** *Should `/login` also have `frame-ancestors 'none'`?* — Yes, always.
- **Common Trap:** Leaving `/login` framable because "the user isn't logged in yet."
</details>

<details>
<summary>7. [Advanced] You build an embeddable widget that customers embed on `https://their-site.example`. How do you prevent clickjacking safely?</summary>

- **Concise Answer (2–5 sentences):** Dynamically set `Content-Security-Policy: frame-ancestors https://their-site.example` (validated against the customer's registered origin allowlist) rather than allowing `*`. For sensitive actions inside the widget (like deleting data or changing billing), open a separate top-level popup window or require explicit user confirmation/re-authentication.
- **Go Deeper:** Also scope `Access-Control-Allow-Origin` strictly and avoid `frame-ancestors *` on any page with authenticated actions.
- **Likely Follow-Up:** *What if the widget is embedded by thousands of unknown customer domains?* — Keep the widget read-only or low-privilege, and require a top-level window flow for any sensitive state changes.
- **Common Trap:** Setting `frame-ancestors *` on an authenticated widget.
</details>

<details>
<summary>8. [Advanced] How does `Cross-Origin-Opener-Policy` (COOP) relate to cross-window attacks like clickjacking?</summary>

- **Concise Answer (2–5 sentences):** While `frame-ancestors` controls `<iframe>` embedding, `Cross-Origin-Opener-Policy: same-origin` isolates top-level browsing contexts (popups/tabs) so a malicious opener cannot retain a `window.opener` handle or share a browsing context group with your tab. Together with `frame-ancestors`, COOP protects against both iframe-based UI redressing and cross-window tabnabbing/side-channel leaks.
- **Go Deeper:** Modern browsers already default `target="_blank"` links to `rel="noopener"`, and COOP reinforces that isolation at the HTTP header level.
- **Likely Follow-Up:** *Does COOP block iframes?* — No; `frame-ancestors` blocks iframes, while COOP isolates top-level windows.
- **Common Trap:** Thinking COOP replaces `frame-ancestors`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A web app sends `Content-Security-Policy: default-src 'self'; script-src 'self'` and omits `X-Frame-Options`. Can an external site embed it in an `<iframe>`?
- **Solution:** **Yes.** `frame-ancestors` does not fall back to `default-src`. **Fix:** Add `frame-ancestors 'none'` (or `'self'`) to CSP and `X-Frame-Options: DENY` (or `SAMEORIGIN`).

**Problem 2:** Why is `frame-src 'none'` ineffective for stopping clickjacking of your own site?
- **Solution:** `frame-src` only restricts what *your page* can embed inside its own iframes. To stop *other sites* from embedding your page, you need **`frame-ancestors 'none'`**.

---

## 14. Further Reading
- [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
- [MDN: CSP `frame-ancestors`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors)
- [MDN: `X-Frame-Options`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)

---
**Navigation:** [Previous: File Upload Risks](./08-file-upload-risks.md) | [Module Index](./README.md) | [Next: CORS, CSP & Security Headers](./10-cors-csp-and-security-headers.md)
