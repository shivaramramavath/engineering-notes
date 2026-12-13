# Email Protocols (SMTP, IMAP, POP3)

> **Summary:** Internet email separates message submission and server-to-server delivery (**SMTP**) from client mailbox retrieval (**IMAP** for multi-device synchronization and **POP3** for simple download-and-delete), secured via TLS and authenticated via SPF, DKIM, and DMARC.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [DNS in Depth](./03-dns-in-depth.md), [Transport Layer Module](../03-transport-layer/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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
Email uses a **store-and-forward** architecture split across three primary TCP-based application-layer protocols:
1. **SMTP (Simple Mail Transfer Protocol, RFC 5321):** A **push** protocol used to submit outgoing mail from a client to its mail server (ports **587** / **465**) and relay mail between servers (port **25**).
2. **IMAP (Internet Message Access Protocol, RFC 9051):** A **pull** protocol (ports **143** / **993** IMAPS) that keeps messages on the mail server and synchronizes folders, flags (`Read`, `Starred`), and partial fetches across multiple devices.
3. **POP3 (Post Office Protocol v3, RFC 1939):** A simpler **pull** protocol (ports **110** / **995** POP3S) designed to download messages to a single local device and optionally delete them from the server.

---

## 2. Why It Exists
Unlike instant messaging, email recipients are not always online when a message is sent. Therefore:
- Senders cannot push directly to a recipient's laptop; **SMTP** delivers the message to an always-on **Mail Transfer Agent (MTA)** discovered via DNS `MX` records.
- Recipients later fetch their mail from their mailbox server at their convenience using **IMAP** or **POP3**.

---

## 3. Intuition & Analogy
Think of physical postal mail:
- **SMTP** is the **postal truck & sorting system**: you drop a letter in a mailbox (Submission, port 587), and regional post offices relay it to the recipient's local post office (Relay, port 25).
- **POP3** is a **P.O. Box you empty**: you drive to the post office, take all your letters home, and the P.O. Box is now empty (other devices won't see them).
- **IMAP** is a **shared cloud filing cabinet**: the letters stay organized in folders at the post office; your phone, laptop, and tablet all view the same state (`Read`, `Archived`, `Sent`).

---

## 4. How It Works

### End-to-End Email Delivery & Retrieval Flow
```mermaid
flowchart LR
    Sender["Sender MUA (Laptop)"] -- "SMTP Submission (587/465)" --> MSA["Sender Mail Server (MSA/MTA)"]
    MSA -- "DNS MX Lookup for recipient.com" --> DNS["DNS Server"]
    MSA -- "SMTP Relay (25 + STARTTLS)" --> RecMTA["Recipient MTA"]
    RecMTA --> Store["Mailbox Store (MDA)"]
    Store -- "IMAP (993) / POP3 (995)" --> RecMUA["Recipient MUA (Phone/Laptop)"]
```

### Step-by-Step Mechanics
1. **Mail Submission:** Alice's Mail User Agent (MUA) authenticates to `smtp.alice.com` over **port 587** (with `STARTTLS`) or **port 465** (implicit TLS) and sends the email (`MAIL FROM`, `RCPT TO`, `DATA`).
2. **DNS MX Resolution & Relay:** `alice.com`'s MTA queries DNS for `bob.com`'s `MX` records (e.g., `10 mx1.bob.com`). It connects to `mx1.bob.com` on **TCP port 25** (upgrading to TLS via `STARTTLS` when supported) and pushes the message.
3. **Authentication & Anti-Spoofing (SPF, DKIM, DMARC):**
   - **SPF (Sender Policy Framework):** DNS `TXT` record listing which IP addresses are authorized to send mail for `alice.com`.
   - **DKIM (DomainKeys Identified Mail):** Cryptographic signature in the email header verified against `alice.com`'s public key in DNS `TXT`.
   - **DMARC:** Policy in DNS `TXT` telling receivers what to do (`none`, `quarantine`, `reject`) if SPF/DKIM fail and alignement mismatches.
4. **Retrieval:** Bob's phone and laptop connect to `imap.bob.com` on **port 993 (IMAPS)** to sync folders, or a legacy client connects via **POP3 (995)** to download and purge.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **MUA (Mail User Agent)** | Client email app (Thunderbird, Apple Mail, Outlook) or webmail interface. |
| **MSA / MTA / MDA** | Mail Submission Agent (receives from MUA), Mail Transfer Agent (relays server-to-server), Mail Delivery Agent (writes to mailbox). |
| **STARTTLS** | Command that upgrades a plaintext TCP connection (e.g., port 25, 143, 587) to TLS. |
| **MIME** | Multipurpose Internet Mail Extensions; encodes attachments, HTML, and non-ASCII text inside 7-bit ASCII SMTP messages. |
| **SPF / DKIM / DMARC** | DNS-published email authentication standards preventing domain spoofing and spam. |

---

## 6. Worked Example / Numerical

**Scenario:** A company sends a 10 MB PDF attachment via SMTP. Because SMTP historically operates on 7-bit ASCII text, **MIME Base64 encoding** converts every 3 bytes (24 bits) of binary data into 4 ASCII characters (6 bits each):
- **Base64 overhead:** $\frac{4}{3} \approx 1.333\times$ (+33.3% size increase).
- **Encoded attachment size:** $10\text{ MB} \times \frac{4}{3} = \mathbf{13.33\text{ MB}}$ (plus ~1–2% for line breaks and MIME headers).
- If 50 recipients are on the same remote domain (`bob.com`), SMTP sends **1 copy** of the 13.33 MB `DATA` payload with 50 `RCPT TO` headers, rather than 50 separate 13.33 MB transfers.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **IMAP vs POP3:** IMAP enables seamless multi-device sync and server-side search, *but* consumes server storage and requires persistent connectivity. POP3 minimizes server storage and works well offline, *but* fragments mailbox state across devices.
- **Port 587 vs Port 25:** Port 25 is for unauthenticated server-to-server relay (often blocked by residential ISPs to stop spam bots); Port 587/465 requires user authentication for client submission.
- **Opportunistic `STARTTLS` vs Implicit TLS:** `STARTTLS` is backward-compatible, *but* vulnerable to active downgrade attacks unless enforced by **MTA-STS** or **DANE**.

---

## 8. Comparison Table

| Feature | SMTP | IMAP | POP3 |
| :--- | :--- | :--- | :--- |
| **Role** | Send / Relay (Push) | Retrieve & Sync (Pull) | Download (Pull) |
| **Default Ports (Plain / TLS)** | 25, 587 / 465 | 143 / 993 | 110 / 995 |
| **Where Mail Lives** | In transit (relays) | **On server** (synced) | **On client** (deleted on server by default) |
| **Multi-Device Sync** | N/A | **Yes** (folders, read flags) | **No** |
| **Partial Fetch (Headers first)** | N/A | **Yes** | Limited (`TOP`), usually full download |

---

## 9. Real-World Usage
- **Transactional Email APIs (SendGrid, AWS SES, Postmark):** Apps often call an HTTPS REST API, which then relays the message over SMTP with DKIM/SPF signing to recipient MTAs.
- **Webmail (Gmail, Outlook):** Uses HTTPS between browser and web server, while the backend still communicates with external domains via **SMTP** on port 25.
- **Port Blocking:** Cloud providers and ISPs block outbound port 25 by default to prevent compromised VMs from sending spam; apps must submit via port 587/465 or an API.

---

## 10. Common Misconceptions
- **"SMTP is used to download emails into Outlook/Apple Mail."** False. SMTP only *sends* mail; Outlook/Apple Mail uses **IMAP** (or POP3 / Exchange) to *receive* mail.
- **"Port 25 and Port 587 are interchangeable."** False. Port 25 is for server-to-server MTA relay; Port 587 (or 465) is for authenticated client-to-MSA submission.
- **"SPF alone prevents someone from spoofing my `From:` display address."** False. SPF checks the `MAIL FROM` (envelope) domain, not the visible `From:` header. **DMARC** enforces alignment between the visible `From:` header and SPF/DKIM.

---

## 11. Quick Revision
- **SMTP** = Push (send/relay): port **25** (relay), **587** (`STARTTLS` submission), **465** (implicit TLS submission).
- **IMAP** = Pull & Sync (port **993** TLS): keeps mail on server, syncs folders/flags across devices.
- **POP3** = Pull & Delete (port **995** TLS): downloads mail to one device, minimal server state.
- **MIME** encodes binary attachments (Base64 = +33% overhead) for SMTP.
- **SPF** (authorized sender IPs), **DKIM** (cryptographic message signature), **DMARC** (alignment & rejection policy).
- **1-Minute Spoken Interview Answer:** "Email uses a store-and-forward model split between sending and receiving protocols. SMTP is the push protocol: clients submit authenticated mail on ports 587 or 465, and mail servers look up the recipient domain's DNS MX record to relay messages over port 25. For receiving, POP3 (port 995) simply downloads messages to one device and typically deletes them from the server, whereas IMAP (port 993) keeps mail on the server and synchronizes folders and read flags across multiple devices. Because SMTP was designed without built-in sender verification, modern email relies on DNS-based SPF, DKIM, and DMARC records to authenticate senders and prevent domain spoofing."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between SMTP, IMAP, and POP3?</summary>

- **Concise Answer (2–5 sentences):** SMTP is a push protocol used to send and relay emails between clients and mail servers. IMAP and POP3 are pull protocols used by clients to retrieve mail from their mailbox server: IMAP keeps emails on the server and syncs state across multiple devices, while POP3 downloads emails to a single local device and usually removes them from the server.
- **Go Deeper:** Modern webmail (like Gmail in a browser) hides IMAP/POP3 behind HTTPS, though third-party mail apps still use IMAP (993) and SMTP (587/465).
- **Likely Follow-Up:** Which protocol uses DNS `MX` records? (SMTP, when an MTA needs to find the recipient domain's mail server.)
- **Common Trap:** Saying POP3 is used to send email.
</details>

<details>
<summary>2. [Basic] Why do email clients use port 587 or 465 instead of port 25 to send mail?</summary>

- **Concise Answer (2–5 sentences):** Port 25 is designated for unauthenticated server-to-server SMTP relaying, and most residential ISPs and cloud providers block outbound port 25 to stop spam bots. Port 587 (`STARTTLS`) and port 465 (implicit TLS) are designated for authenticated **Mail Submission** from user clients to their own mail provider.
- **Go Deeper:** Historically RFC 8314 recommended port 465 (implicit TLS) over 587 (`STARTTLS`) for submission so encryption starts immediately before any protocol bytes are exchanged.
- **Likely Follow-Up:** What happens if a server listens on port 25 without authentication and relays for anyone? (It becomes an "open relay" and gets blacklisted globally within minutes.)
- **Common Trap:** Thinking port 25 is encrypted by default.
</details>

<details>
<summary>3. [Intermediate] How do SPF, DKIM, and DMARC work together to prevent email spoofing?</summary>

- **Concise Answer (2–5 sentences):** **SPF** publishes a DNS `TXT` record listing IP addresses allowed to send mail for a domain. **DKIM** attaches a cryptographic signature to the email headers/body so the receiver can verify with a DNS public key that the message wasn't altered. **DMARC** ties them together by requiring the visible `From:` header domain to align with SPF or DKIM, and tells the receiver whether to reject or quarantine failures.
- **Go Deeper:** Without DMARC alignment, an attacker could pass SPF using their own `bounce@attacker.com` envelope address while forging `From: ceo@company.com` in the displayed header.
- **Likely Follow-Up:** What happens to DKIM if a mailing list server modifies the email subject line or appends a footer? (The DKIM signature breaks, which is why ARC — Authenticated Received Chain — was created.)
- **Common Trap:** Thinking SPF alone protects the visible `From:` address.
</details>

<details>
<summary>4. [Intermediate] What is MIME and why does email need it?</summary>

- **Concise Answer (2–5 sentences):** MIME (Multipurpose Internet Mail Extensions) extends SMTP's original 7-bit ASCII text-only format to support non-ASCII characters (UTF-8), HTML formatting, and binary attachments like PDFs and images. It uses Base64 encoding to represent binary bytes as safe ASCII text, adding roughly 33% size overhead.
- **Go Deeper:** MIME also defines `Content-Type: multipart/mixed` and `multipart/alternative` boundaries so a single email can carry plain text, HTML, and attachments together.
- **Likely Follow-Up:** Why does Base64 add 33% overhead? (It maps 3 bytes = 24 bits into 4 ASCII characters of 6 bits each.)
- **Common Trap:** Assuming SMTP natively streams raw binary files like HTTP does.
</details>

<details>
<summary>5. [Intermediate] Compare IMAP over port 143 (`STARTTLS`) vs port 993 (`IMAPS`).</summary>

- **Concise Answer (2–5 sentences):** Port 143 starts as a plaintext TCP connection and relies on the client sending a `STARTTLS` command to upgrade to TLS. Port 993 (`IMAPS`) uses **implicit TLS**, negotiating the TLS handshake immediately upon TCP connection before any IMAP commands are exchanged.
- **Go Deeper:** Implicit TLS (993 for IMAP, 465 for SMTP) is preferred in RFC 8314 because an active network attacker cannot strip the `STARTTLS` advertisement to force a plaintext downgrade.
- **Likely Follow-Up:** What is MTA-STS? (A standard allowing domains to publish a policy over HTTPS requiring strict TLS for server-to-server SMTP port 25.)
- **Common Trap:** Assuming `STARTTLS` is always immune to downgrade attacks.
</details>

<details>
<summary>6. [Intermediate] Why does IMAP allow fetching just email headers or specific MIME parts?</summary>

- **Concise Answer (2–5 sentences):** IMAP treats a mailbox as a structured server-side database, allowing clients to request only message envelopes (`Subject`, `From`, `Date`) or individual MIME body parts without downloading large attachments. This saves bandwidth and battery on mobile devices compared to POP3, which typically downloads the entire message.
- **Go Deeper:** IMAP also supports `IDLE` (RFC 2177), letting the server push real-time notifications when new mail arrives without constant polling.
- **Likely Follow-Up:** How does IMAP `IDLE` work at the TCP level? (The client holds an open TCP connection and sends `IDLE`, and the server writes a notification line when a new message arrives.)
- **Common Trap:** Thinking IMAP has to download every attachment to show your inbox list.
</details>

<details>
<summary>7. [Advanced] Explain what happens if a domain has two `MX` records with priorities `10` and `20`, and `10` is unreachable.</summary>

- **Concise Answer (2–5 sentences):** Lower `MX` preference numbers have higher priority, so the sending MTA always attempts to connect to priority `10` first. If priority `10` times out or refuses TCP connection on port 25, the sender falls back to priority `20` (a backup MX), which queues the mail and retries delivery to the primary server later.
- **Go Deeper:** If two `MX` records share the *same* priority (e.g., both `10`), the sending MTA distributes load across them (often randomly) for high availability.
- **Likely Follow-Up:** What if a domain has *no* `MX` record at all? (Per RFC 5321, the sending MTA falls back to looking up the domain's `A`/`AAAA` record.)
- **Common Trap:** Thinking a higher `MX` number (`20`) means higher priority.
</details>

<details>
<summary>8. [Advanced] Why do modern organizations still struggle with end-to-end email encryption despite TLS on ports 25/587/993?</summary>

- **Concise Answer (2–5 sentences):** TLS in SMTP/IMAP only encrypts traffic **in transit** between hops (client-to-MSA, MTA-to-MTA, MDA-to-client); every intermediate mail server still reads the plaintext email in memory and on disk. True end-to-end encryption requires the sender and receiver to encrypt the body themselves using **PGP/GPG** or **S/MIME** before handing it to SMTP.
- **Go Deeper:** Even with PGP or S/MIME, email metadata (`To`, `From`, `Subject`, timestamps) remains unencrypted so MTAs can route the message.
- **Likely Follow-Up:** Why isn't PGP widely adopted by everyday consumers? (Key management, key discovery, and multi-device private key syncing remain difficult UX challenges.)
- **Common Trap:** Confusing hop-by-hop TLS transport encryption with end-to-end encryption.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** An email server receives a message claiming to be `From: billing@bank.com`, sent from IP `198.51.100.77`. The `bank.com` DNS has:
   - `TXT`: `"v=spf1 ip4:203.0.113.0/24 -all"`
   - `TXT (_dmarc)`: `"v=DMARC1; p=reject;"`
   No valid DKIM signature is present. What action should the receiving MTA take?
   - **Solution:**
     1. **SPF check:** `198.51.100.77` is not in `203.0.113.0/24`, and `-all` is a hard fail -> **SPF Fails**.
     2. **DKIM check:** Missing -> **DKIM Fails**.
     3. **DMARC evaluation:** Both SPF and DKIM failed, and `p=reject` -> The receiving MTA **rejects** the email at SMTP time (e.g., `550 5.7.1`) and does not deliver it.

2. **Problem:** A user has a 15 MB binary video file to email. How large will the Base64-encoded attachment be inside the SMTP `DATA` payload?
   - **Solution:** $15\text{ MB} \times \frac{4}{3} = \mathbf{20\text{ MB}}$ (plus minor header/CRLF overhead). Because many mail servers enforce a 25 MB total message limit, files above ~18 MB often fail Base64 encoding limits and require cloud storage links instead.

---

## 14. Further Reading
- [RFC 5321: Simple Mail Transfer Protocol (SMTP) (IETF)](https://www.rfc-editor.org/rfc/rfc5321)
- [RFC 9051: Internet Message Access Protocol (IMAP) v4rev2 (IETF)](https://www.rfc-editor.org/rfc/rfc9051)
- [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC) (IETF)](https://www.rfc-editor.org/rfc/rfc7489)

---
**Navigation:** [Previous: DNS in Depth](./03-dns-in-depth.md) | [Module Index](./README.md) | [Next: SSH, FTP & Telnet](./05-ssh-ftp-telnet.md)
