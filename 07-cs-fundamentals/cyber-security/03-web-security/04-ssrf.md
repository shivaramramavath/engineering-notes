# Server-Side Request Forgery (SSRF)

> **Summary:** Server-Side Request Forgery (SSRF) is an access-control flaw—merged into **`A01:2025` Broken Access Control**—where an application fetches a remote resource using an unvalidated user-supplied URL, allowing access to internal services or cloud metadata endpoints; prevented by strict egress allowlists, DNS/IP validation, and metadata hardening (IMDSv2).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md), [Cross-Site Request Forgery (CSRF)](./03-csrf.md) |
| **Interview Importance** | Editorial judgement: Common |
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
**Server-Side Request Forgery (SSRF)** (CWE-918) occurs when a server-side application accepts a URL, hostname, or IP address from an untrusted user (for webhooks, link previews, PDF generators, or image imports) and issues an outbound HTTP/network request to that destination without strict validation. In **OWASP Top 10:2025**, SSRF was merged into **`A01:2025` Broken Access Control** because it represents a failure to enforce access boundaries on the server's outbound network requests.

---

## 2. Why It Exists
Modern web applications sit inside private VPCs, Kubernetes clusters, or cloud environments alongside internal microservices, admin panels, and instance metadata services (`169.254.169.254`). Those internal endpoints often trust requests coming from inside the same network. When a public-facing web server acts as an unvalidated HTTP proxy for user-supplied URLs, external callers gain indirect reachability into that trusted internal network.

---

## 3. Intuition & Analogy
Imagine a secure office building where external visitors must stay in the lobby, while employees inside can walk freely into the server room and HR archive. If the receptionist in the lobby agrees to fetch *any* envelope from *any* room number written on a sticky note by a visitor—and hand the contents back—the visitor can read internal HR files without ever leaving the lobby. **SSRF prevention** means the receptionist only fetches from an approved list of public mailrooms (allowlist) and refuses requests for internal room numbers.

---

## 4. How It Works
```mermaid
flowchart LR
    U["External User"] -->|"1. Submits URL parameter"| S["Web Server (inside VPC)"]
    S -->|"2. Validates scheme, domain & resolved IP"| D{"Allowed Public Destination?"}
    D -- "No (Private/Loopback/Metadata IP)" --> R["403 / Rejected"]
    D -- "Yes (Allowlisted External Host)" --> E["External Internet Target"]
    S -.->|"If unvalidated: reaches internal targets"| I["Internal API / Cloud Metadata (169.254.169.254)"]
```

### Key Bypass Vectors Defences Must Address
1. **IP Representation Tricks:** Blocklists checking `"127.0.0.1"` miss IPv6 loopback (`[::1]`), decimal/hex IP forms, or `0.0.0.0`. Always parse and validate the **resolved IP address** using a standard IP library (`ipaddress` / `net.IP`).
2. **HTTP Redirects:** A safe-looking public URL might return `302 Found` pointing to `169.254.169.254`. Disable automatic redirects or re-validate every redirect target.
3. **DNS Rebinding / TOCTOU:** Checking DNS once and then letting the HTTP client resolve DNS a second time can race between a public IP and an internal IP. Resolve DNS once, validate the IP, and connect directly to that validated IP (or pin it in the socket dialer).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **IMDSv2** | AWS Instance Metadata Service v2; requires a `PUT` session token with `X-aws-ec2-metadata-token` and a hop limit, blocking simple `GET`-based SSRF against `169.254.169.254`. |
| **Egress Allowlist** | A strict list of permitted external domains/IPs and ports that a server is allowed to contact. |
| **RFC 1918 / Loopback / Link-Local** | Private (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), loopback (`127.0.0.0/8`, `::1`), and link-local (`169.254.0.0/16`, `fe80::/10`) IP ranges that must never be reachable via user-supplied URLs. |
| **DNS Rebinding** | Time-of-check to time-of-use (TOCTOU) race where a domain resolves to a public IP during validation and an internal IP during the actual HTTP connection. |
| **Blind SSRF** | SSRF where the server does not return the fetched response body to the user, though internal side effects or timing differences may still occur. |

---

## 6. Worked Example / Numerical
Consider a "Fetch Avatar from URL" feature:

**Step-by-step defensive pipeline:**
1. **Scheme check:** Allow only `https:` (and `http:` if strictly needed). Reject `file:`, `gopher:`, `ftp:`, `dict:`.
2. **Domain / Port check:** Allow only port `443` (or `80`). If the feature only integrates with specific partners, enforce a strict **domain allowlist** (`cdn.partner.example`).
3. **DNS resolution + IP validation:** Resolve the hostname once and reject any IP matching:
   - Loopback (`127.0.0.0/8`, `::1`)
   - Private RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)
   - Link-local / Cloud Metadata (`169.254.0.0/16`, `fe80::/10`)
   - Unspecified (`0.0.0.0/8`, `::`) and IPv4-mapped IPv6 (`::ffff:127.0.0.1`)
4. **Pinned connection & no redirects:** Connect directly to the validated IP (preserving the `Host` header and TLS SNI) with **redirects disabled** (`followRedirects = false`).
5. **Network-layer isolation (defence in depth):** Run the fetcher in an isolated egress-only subnet or proxy with firewall rules blocking all RFC 1918 and `169.254.169.254` traffic, and enforce **IMDSv2** on cloud instances.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Pros | Cons / Trade-Offs |
| :--- | :--- | :--- |
| **Strict Domain Allowlist** | Strongest application-level control | Only works when destinations are known in advance (e.g., OAuth/webhooks with fixed partners) |
| **Isolated Egress Proxy / VPC Firewall** | Protects even if app-level URL parser has a bug | Adds infrastructure hop and proxy maintenance |
| **IMDSv2 / Metadata Hop-Limit = 1** | Stops cloud credential theft via simple `GET` SSRF and containers | Does not protect other internal VPC microservices |
| **String Blocklist (`if "127.0.0.1" in url`)** | Easy to write | **Easily bypassed** via IPv6, redirects, or DNS rebinding; never rely on string blocklists |

---

## 8. Comparison Table
| Aspect | SSRF | CSRF |
| :--- | :--- | :--- |
| **OWASP Top 10:2025** | `A01:2025` Broken Access Control | `A01:2025` Broken Access Control |
| **Who Sends the Forged Request?** | The **server** (usually inside a private network) | The **victim's browser** |
| **Target** | Internal services, cloud metadata, or third-party hosts | The web application where the victim is logged in |
| **Abused Trust** | Network/VPC trust in the server's IP | Browser's ambient session cookies |
| **Primary Defence** | Egress allowlists, IP/DNS pinning, IMDSv2, VPC egress firewall | Anti-CSRF tokens, `SameSite` cookies, Fetch Metadata |

---

## 9. Real-World Usage
- **Webhook Delivery Services:** SaaS platforms delivering user-configured webhooks route all outbound webhook traffic through a dedicated egress proxy (like Smokescreen) that blocks private/metadata IP ranges and disables redirects.
- **Document/PDF Renderers:** Headless browsers converting HTML to PDF run in sandboxed containers with zero access to internal VPC networks or instance metadata.
- **Cloud Hardening:** AWS accounts enforce IMDSv2 (`HttpTokens: required`) organisation-wide via Service Control Policies (SCPs).

---

## 10. Common Misconceptions
1. **"Checking `url.startswith('https://')` and blocking `'localhost'` prevents SSRF."** — False. A public domain controlled by an attacker can resolve via DNS to `127.0.0.1` or `169.254.169.254`, or return a `302` redirect to an internal IP.
2. **"If the server doesn't return the response body, SSRF is harmless."** — False. **Blind SSRF** can still trigger state-changing internal API calls, probe internal ports via timing, or interact with internal services.
3. **"SSRF is still `A10` in OWASP Top 10:2025."** — False. In **OWASP Top 10:2025**, SSRF was merged into **`A01:2025` Broken Access Control**.

---

## 11. Quick Revision
- **SSRF** (under **`A01:2025` Broken Access Control**) lets an attacker coerce a server into making outbound requests to unintended internal or external destinations.
- **Never rely on URL string blocklists**—they are bypassed by DNS resolution, alternate IP encodings, IPv6, and HTTP redirects.
- **Primary defences:** Strict **allowlists** where possible; otherwise **resolve DNS once, validate the IP is public, pin the IP, and disable redirects**.
- **Infrastructure defence in depth:** Dedicated **egress proxy**, VPC firewall blocking RFC 1918 + `169.254.169.254`, and **IMDSv2** on cloud VMs.
- **1-Minute Spoken Interview Answer:** "SSRF, which is now part of A01:2025 Broken Access Control, happens when a server fetches a user-supplied URL without strict validation, allowing external callers to reach internal VPC services or cloud metadata endpoints like 169.254.169.254. String blocklists fail because of redirects, alternate IP formats, and DNS rebinding. The right defence is layered: use a strict domain allowlist whenever possible; if arbitrary public URLs are required, allow only HTTPS, resolve DNS once, verify the resolved IP isn't private, loopback, or link-local, disable redirects, and route traffic through an isolated egress proxy with IMDSv2 enforced."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is SSRF, and why was it merged into `A01:2025` Broken Access Control?</summary>

- **Concise Answer (2–5 sentences):** SSRF occurs when a server makes an outbound network request to a destination controlled by an untrusted user without validating where it points. It was merged into `A01:2025` Broken Access Control because it is fundamentally an access-control failure at the server's outbound network boundary—allowing an external caller to access internal resources they are not authorised to reach.
- **Go Deeper:** Instead of failing to check inbound authorisation on `/admin`, SSRF fails to check outbound authorisation on what hosts the server can contact on a user's behalf.
- **Likely Follow-Up:** *What is a common high-impact target of SSRF in cloud environments?* — The cloud Instance Metadata Service (`169.254.169.254`), which can expose temporary IAM role credentials if IMDSv1 is enabled.
- **Common Trap:** Confusing SSRF (server makes the request) with CSRF (victim's browser makes the request).
</details>

<details>
<summary>2. [Basic] Why is blocking `"localhost"` and `"127.0.0.1"` in the URL string insufficient?</summary>

- **Concise Answer (2–5 sentences):** String checks only inspect the literal hostname before DNS resolution or redirects occur. A custom domain can resolve to `127.0.0.1` via DNS, a public URL can return a `302` redirect to `169.254.169.254`, and IPv6 (`[::1]`) or alternate IP notations bypass literal string matching.
- **Go Deeper:** You must parse the URL with a standard parser, resolve the IP, validate the parsed IP object against non-public CIDR ranges, and disable redirects.
- **Likely Follow-Up:** *Which IP ranges should always be blocked for user-supplied URLs?* — Loopback (`127.0.0.0/8`, `::1`), RFC 1918 private ranges, link-local (`169.254.0.0/16`, `fe80::/10`), and unspecified (`0.0.0.0/8`).
- **Common Trap:** Using a regex on the hostname string instead of validating the resolved IP object.
</details>

<details>
<summary>3. [Intermediate] How do HTTP redirects defeat naive SSRF checks, and how do you fix that?</summary>

- **Concise Answer (2–5 sentences):** If a server validates the initial URL (which points to a legitimate public IP), and then its HTTP client automatically follows a `302` redirect to `http://169.254.169.254/`, the second request bypasses the initial check. The fix is to disable automatic redirect following in the HTTP client—or, if redirects are required, intercept each redirect hop and run the full URL/IP validation again.
- **Go Deeper:** Most webhook and image-fetcher services should simply reject `3xx` redirects (`followRedirects = false`).
- **Likely Follow-Up:** *What about non-HTTP schemes like `file://` or `gopher://`?* — Explicitly allow only `https:` (and `http:` if necessary) before making any connection.
- **Common Trap:** Validating the URL before calling `requests.get(url)` without passing `allow_redirects=False`.
</details>

<details>
<summary>4. [Intermediate] What is DNS rebinding in the context of SSRF, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** DNS rebinding is a time-of-check to time-of-use (TOCTOU) race condition. During validation, a hostname with a 0-second TTL resolves to a safe public IP; milliseconds later, when the HTTP library resolves the hostname again to open the TCP socket, the DNS server returns `127.0.0.1` or `169.254.169.254`. To prevent it, resolve DNS once, validate the IP, and connect directly to that exact IP address (or enforce IP checks inside the custom socket dialer).
- **Go Deeper:** When connecting directly to the pinned IP over HTTPS, ensure the TLS client still verifies the certificate against the original hostname (SNI) and sets the `Host` header properly.
- **Likely Follow-Up:** *Can network-level egress rules also stop DNS rebinding?* — Yes; a firewall or egress proxy blocking private/metadata IPs at the network layer stops the packet regardless of how DNS resolved.
- **Common Trap:** Thinking DNS caching alone solves it without pinning the validated IP in the connection layer.
</details>

<details>
<summary>5. [Intermediate] How does AWS IMDSv2 mitigate SSRF against the instance metadata service?</summary>

- **Concise Answer (2–5 sentences):** IMDSv1 accepted simple unauthenticated `GET` requests to `169.254.169.254`, which many SSRF bugs could trigger easily. IMDSv2 requires a session-oriented flow: first a `PUT` request with a TTL header to obtain a secret token, and then passing that token in a custom `X-aws-ec2-metadata-token` header on `GET` requests, plus an IP hop limit (default 1) that blocks routed container traffic.
- **Go Deeper:** While IMDSv2 blocks simple `GET`-only SSRF and open reverse proxies, an SSRF that allows arbitrary HTTP methods *and* custom headers could still interact with it—so application-level SSRF fixes and IAM least privilege remain essential.
- **Likely Follow-Up:** *Why does the hop limit matter?* — A hop limit of 1 prevents metadata packets from crossing a container bridge or NAT boundary.
- **Common Trap:** Assuming IMDSv2 makes SSRF completely harmless—internal VPC services and databases are still at risk.
</details>

<details>
<summary>6. [Intermediate] What is Blind SSRF, and why does it still matter?</summary>

- **Concise Answer (2–5 sentences):** Blind SSRF occurs when the server fetches the user-supplied URL but does not return the response body to the user (for example, a webhook trigger or background link-checker). It still matters because the outbound request can trigger state-changing actions on internal services, send internal network requests, or leak timing/status-code side channels.
- **Go Deeper:** Even if only `200 OK` vs `500 Timeout` is observable, an attacker can map open internal ports.
- **Likely Follow-Up:** *How do you detect and prevent Blind SSRF?* — Prevent it with the exact same allowlist/IP-pinning/egress-proxy controls, and monitor outbound VPC flow logs for unexpected internal connection attempts.
- **Common Trap:** Downgrading SSRF to "Informational" just because the response body isn't echoed.
</details>

<details>
<summary>7. [Advanced] Design a safe architecture for a SaaS webhook delivery system that must call arbitrary customer URLs.</summary>

- **Concise Answer (2–5 sentences):** Route all webhook deliveries through a dedicated, stateless egress proxy running in an isolated VPC subnet with no access to internal microservices or cloud metadata. The proxy enforces `https:` only, disables redirects, resolves DNS once, blocks all non-public IP ranges (IPv4 and IPv6), pins the validated IP on the socket, and enforces strict connection/read timeouts.
- **Go Deeper:** Add rate limiting per customer/destination IP and sign webhook payloads with HMAC-SHA256 so customers can verify authenticity.
- **Likely Follow-Up:** *Why put the proxy in a separate subnet/VPC?* — So even a zero-day bypass in the HTTP client library cannot reach internal production databases or control planes at the network layer.
- **Common Trap:** Running webhook deliveries directly from the main API monolith's process and VPC subnet.
</details>

<details>
<summary>8. [Advanced] Can HTML-to-PDF generators or SVG renderers introduce SSRF? How do you harden them?</summary>

- **Concise Answer (2–5 sentences):** Yes. Server-side HTML-to-PDF tools (like headless Chromium) or SVG/XML parsers (`<img src="...">`, `<iframe src="...">`, or external entities) fetch external resources referenced in the document, which causes SSRF if user-supplied HTML is rendered on the server. Harden them by disabling network access in the renderer, running it in an isolated sandboxed container with no internal network routes, or stripping external resource references before rendering.
- **Go Deeper:** For XML parsers, disable external entity resolution (XXE) altogether.
- **Likely Follow-Up:** *Why is disabling `<script>` tags not enough in an HTML-to-PDF tool?* — Even static HTML tags like `<img>`, `<link>`, or CSS `url(...)` cause the server-side renderer to issue HTTP requests.
- **Common Trap:** Assuming SSRF only happens in explicit "fetch URL" API endpoints.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A developer writes:
```pseudo
if url.startsWith("https://") and not url.contains("169.254.169.254"):
    fetch(url, followRedirects=True)
```
List three ways this check can be bypassed.
- **Solution:**
  1. **HTTP Redirects:** A public HTTPS URL returns `302` to `http://169.254.169.254/`.
  2. **DNS Resolution:** A public domain resolves to `127.0.0.1`, `10.0.0.1`, or `169.254.169.254`.
  3. **Alternate IP / IPv6 notation:** `https://[::ffff:169.254.169.254]/` or decimal/hex IP forms bypass the literal string check.

**Problem 2:** Why should a webhook worker run in an isolated egress subnet rather than the main application subnet?
- **Solution:** Network-level isolation ensures that even if an application-level URL validator has a bug or DNS rebinding race, VPC firewall/routing rules physically prevent packets from reaching internal databases, admin services, or cloud metadata.

---

## 14. Further Reading
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Top 10:2025 — A01 Broken Access Control](https://owasp.org/Top10/)
- [AWS Docs: Use IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)

---
**Navigation:** [Previous: Cross-Site Request Forgery (CSRF)](./03-csrf.md) | [Module Index](./README.md) | [Next: Broken Access Control & IDOR](./05-broken-access-control-and-idor.md)
