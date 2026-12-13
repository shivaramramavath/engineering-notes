# Kerberos Overview

> **Summary:** Kerberos is a ticket-based network authentication protocol using symmetric-key cryptography and a trusted Key Distribution Centre (KDC) so users can authenticate to services without sending passwords over the network.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [SSO, SAML, OAuth, and OIDC](./01-sso-saml-oauth-oidc.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20 min |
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
**Kerberos** (RFC 4120, developed at MIT) is a network authentication protocol that provides **mutual authentication** and **Single Sign-On (SSO)** across untrusted local/enterprise networks using **symmetric encryption** and time-limited **tickets**.

Its central trusted authority is the **Key Distribution Centre (KDC)**, which contains two logical services:
1. **AS (Authentication Server):** Verifies the user's identity and issues a **Ticket Granting Ticket (TGT)**.
2. **TGS (Ticket Granting Server):** Accepts a valid TGT and issues service-specific **Service Tickets (ST)** for target servers (e.g., file server, database, HTTP service).

## 2. Why It Exists
Before Kerberos, internal network services either sent plaintext passwords over the wire (vulnerable to passive sniffing) or required users to re-type passwords for every printer, file share, and database. Kerberos ensures:
- **Passwords never travel across the network** (not even in the initial request—the user's password-derived key is only used to decrypt the KDC's reply).
- **Mutual authentication:** Both the client *and* the target server prove their identities to each other.
- **Stateless service verification:** The target server doesn't even need to contact the KDC on every request—it simply decrypts the Service Ticket using its own shared secret with the KDC.

## 3. Intuition & Analogy
Think of a **theme park**:
1. **AS (Front Gate):** You show your ID once at the entrance booth and receive a **day wristband (TGT)** valid for 8 hours.
2. **TGS (Ride Ticket Booth):** Whenever you want to ride a specific roller coaster, you flash your wristband (TGT) at the booth and get a **single-ride ticket (Service Ticket)** for that coaster—without showing your ID again.
3. **Target Service (Ride Operator):** The ride operator checks that your single-ride ticket is stamped with the ride's secret stamp and hasn't expired—without calling the front gate.

## 4. How It Works
The Kerberos v5 exchange has three phases (often remembered as **AS-REQ/REP**, **TGS-REQ/REP**, **AP-REQ/REP**):

```mermaid
sequenceDiagram
    participant C as Client (User)
    participant AS as KDC: Auth Server (AS)
    participant TGS as KDC: Ticket Granting Server
    participant S as Target Service (e.g. File Server)

    Note over C,AS: Phase 1: Obtain TGT
    C->>AS: 1. AS-REQ (User ID + pre-auth timestamp encrypted with User Key)
    AS->>C: 2. AS-REP (Session Key_CTGS encrypted w/ User Key + TGT encrypted w/ TGS Key)

    Note over C,TGS: Phase 2: Obtain Service Ticket
    C->>TGS: 3. TGS-REQ (TGT + Authenticator encrypted w/ Session Key_CTGS + Service SPN)
    TGS->>C: 4. TGS-REP (Session Key_CS + Service Ticket encrypted w/ Service Key)

    Note over C,S: Phase 3: Authenticate to Service
    C->>S: 5. AP-REQ (Service Ticket + Authenticator encrypted w/ Session Key_CS)
    S->>C: 6. AP-REP (Optional mutual auth timestamp encrypted w/ Session Key_CS)
```

### Why Clock Synchronisation (NTP) Matters
Every **Authenticator** includes a **timestamp**. Kerberos requires clocks across clients, KDC, and servers to stay within a tight skew window (default **5 minutes**) to prevent captured tickets/authenticators from being replayed.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **KDC (Key Distribution Centre)** | Trusted server holding secret keys for all principals; runs both AS and TGS. |
| **TGT (Ticket Granting Ticket)** | Master session ticket issued by the AS, encrypted with the `krbtgt` key, used to request Service Tickets. |
| **Service Ticket (ST)** | Ticket issued by the TGS for a specific Service Principal Name (SPN), encrypted with that service's secret key. |
| **SPN (Service Principal Name)** | Unique identifier for a service instance in a Kerberos realm (e.g., `HTTP/intranet.corp.local`). |
| **Authenticator** | Short-lived message containing client ID + current timestamp, encrypted with the session key to prove possession and stop replay. |
| **Realm** | Administrative domain in Kerberos (typically uppercase, e.g., `CORP.LOCAL`). |
| **PAC (Privilege Attribute Certificate)** | Microsoft Active Directory extension inside tickets carrying user group memberships (authorisation data). |

## 6. Worked Example / Numerical
**Key Count Scaling in Symmetric Networks (Why a KDC Exists):**
Suppose an enterprise has **$N = 1,000$** principals (users + services) that need to authenticate mutually using symmetric keys:
- **Without a KDC (pairwise keys):** Every principal must share a unique secret key with every other principal:
  $$\text{Total keys} = \frac{N(N - 1)}{2} = \frac{1,000 \times 999}{2} = \mathbf{499,500\text{ keys}}$$
- **With a Kerberos KDC:** Each principal only shares **1 long-term secret key** with the KDC:
  $$\text{Total keys} = N = \mathbf{1,000\text{ keys}}$$
  This reduces key management from $O(N^2)$ to $O(N)$—the fundamental reason KDCs exist.

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:** Fast symmetric crypto; no plaintext passwords on the wire; mutual authentication; true enterprise SSO without target servers needing to store user passwords.
- **Cons:**
  - **Single Point of Failure:** If the KDC is offline, no new tickets can be issued (mitigated by redundant Domain Controllers).
  - **Clock Sensitivity:** >5-minute clock drift breaks authentication across the realm.
  - **On-Prem / Network Coupling:** Designed for internal LANs/VPNs (port `88`); less suited to internet/mobile SaaS apps than OIDC/SAML.
  - **High-Value `krbtgt` Key:** Compromising the KDC's `krbtgt` key allows forging arbitrary TGTs ("Golden Ticket" risk), requiring strict Tier-0 hardening and periodic `krbtgt` key rotation.

## 8. Comparison Table
| Dimension | Kerberos v5 | OIDC / OAuth 2.1 | SAML 2.0 |
| :--- | :--- | :--- | :--- |
| **Primary Environment** | Enterprise LAN / Active Directory / Hadoop | Internet, Mobile, Cloud APIs, SPAs | Enterprise Web SaaS |
| **Cryptography** | **Symmetric** (AES-256) | **Asymmetric** (RS256/ES256/EdDSA) + TLS | **Asymmetric** (XML DSig) + TLS |
| **Token / Artifact** | Binary Tickets (TGT, ST) | JSON / JWT | XML Assertions |
| **Default Port / Transport** | TCP/UDP `88` | HTTPS `443` | HTTPS `443` |
| **Requires Direct KDC Reachability?** | Client must reach KDC (`88`) | Client & App use HTTPS redirects/JWKS | Browser relays XML via HTTPS |

## 9. Real-World Usage
- **Microsoft Active Directory (AD):** Kerberos v5 is the default authentication protocol for Windows domain logins, SMB file shares, and internal enterprise apps.
- **Big Data & Infrastructure:** Apache Hadoop, Kafka, and PostgreSQL/SSH environments use Kerberos (`GSSAPI`) for strong internal service-to-service and user-to-cluster authentication.
- **MITRE ATT&CK Defensive Note:** Because Kerberos is central to AD, defenders monitor KDC logs for anomalous `TGS-REQ` spikes (indicating offline password cracking attempts against weak service account passwords—mitigated by using long random Managed Service Account passwords and AES-256 instead of legacy RC4).

## 10. Common Misconceptions
- **"Kerberos uses public-key cryptography."** False. Standard Kerberos v5 uses **symmetric cryptography** (AES-128/AES-256), though an optional extension (**PKINIT**, RFC 4556) allows smart cards/certificates during the initial AS exchange.
- **"The client can read the TGT."** False. The TGT is encrypted with the KDC's own secret key (`krbtgt`); the client treats it as an opaque blob and only forwards it to the TGS.
- **"Kerberos handles authorisation."** Nuance: Core Kerberos only does **authentication**; authorisation (which groups a user belongs to) is carried in extensions like Active Directory's **PAC** or handled by the target application.

## 11. Quick Revision
- **Kerberos:** Symmetric-key, ticket-based **mutual authentication** + SSO protocol (port `88`, RFC 4120).
- **KDC = AS + TGS:** AS issues **TGT**; TGS exchanges TGT for **Service Ticket (ST)**.
- **Client Cannot Read Tickets:** TGT is encrypted with `krbtgt` key; ST is encrypted with the target service's key.
- **Replay Prevention:** Encrypted **Authenticator** with timestamp; requires **NTP clock sync** ($\le 5$ min skew).
- **Hardening:** Enforce AES-256 (disable legacy RC4/DES), use Group Managed Service Accounts (gMSA) with high-entropy keys, and protect Tier-0 Domain Controllers.
- **1-Minute Spoken Interview Answer:** "Kerberos is a ticket-based network authentication protocol used heavily in Active Directory and internal enterprise environments. Instead of sending passwords over the network, a client authenticates to a trusted Key Distribution Centre's Authentication Server to receive a Ticket Granting Ticket (TGT). The client then presents that TGT to the Ticket Granting Server to obtain a Service Ticket for a specific application, which it sends along with a timestamped Authenticator to prove possession. Kerberos uses fast symmetric encryption, provides mutual authentication, and requires tight clock synchronisation—typically within five minutes—to prevent ticket replay."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the two main components of a Kerberos KDC, and what does each issue?</summary>

- **Concise Answer (2–5 sentences):** A KDC contains the **Authentication Server (AS)** and the **Ticket Granting Server (TGS)**. The AS verifies the user's initial identity and issues a **Ticket Granting Ticket (TGT)**; the TGS accepts that TGT and issues **Service Tickets (ST)** for specific target services.
- **Go Deeper:** Splitting AS and TGS means the user's password-derived key is used only once at login, while subsequent service requests use the temporary session key inside the TGT.
- **Likely Follow-Up:** Does the target server (e.g., file server) need to contact the KDC when a client connects? *Answer:* No—the Service Ticket is encrypted with the target server's own secret key, so the server decrypts and validates it locally.
- **Common Trap:** Thinking the client decrypts the TGT or Service Ticket (it cannot; it only decrypts its *copy* of the session key).
</details>

<details>
<summary>2. [Basic] Why does Kerberos require tight clock synchronisation (NTP)?</summary>

- **Concise Answer (2–5 sentences):** To prevent **replay attacks**, the client sends an **Authenticator** containing a current timestamp encrypted with the session key alongside every ticket. If clocks between the client, KDC, and target server drift by more than the allowed skew (typically **5 minutes**), valid requests are rejected as potential replays.
- **Go Deeper:** Servers also maintain a short replay cache of recently seen authenticators within the 5-minute window so even an immediate sub-second replay is blocked.
- **Likely Follow-Up:** What happens in practice when a VM's clock drifts by 10 minutes in an Active Directory domain? *Answer:* Kerberos authentication fails (`KRB_AP_ERR_SKEW`), often breaking domain logins and file shares until NTP resyncs.
- **Common Trap:** Saying timestamps are only for logging/auditing rather than active replay protection.
</details>

<details>
<summary>3. [Basic] How does Kerberos achieve Mutual Authentication?</summary>

- **Concise Answer (2–5 sentences):** In Phase 3 (`AP-REQ`), the client proves its identity to the server because only the legitimate client has the session key (received from the TGS) needed to encrypt the Authenticator. In `AP-REP`, the server proves its identity back to the client by decrypting the Service Ticket (proving it holds the real service key) and returning the client's timestamp encrypted with that same session key.
- **Go Deeper:** Mutual authentication prevents a rogue server from impersonating a legitimate database or file server to capture client traffic.
- **Likely Follow-Up:** Is `AP-REP` always sent? *Answer:* Only when the client requests mutual authentication (which modern protocols like SMB/RPC/HTTP Negotiate do).
- **Common Trap:** Thinking Kerberos only authenticates the user to the server.
</details>

<details>
<summary>4. [Intermediate] Why is Kerberos preferred over legacy NTLM in Windows networks?</summary>

- **Concise Answer (2–5 sentences):** Kerberos supports **mutual authentication**, **stronger encryption (AES-256)**, **delegation controls**, and **centralised ticket lifetimes** via the KDC, whereas legacy NTLM uses weaker challenge-response hashes without server authentication and is highly susceptible to NTLM relay attacks.
- **Go Deeper:** Hardening Windows environments involves auditing and disabling NTLM wherever possible and enforcing Kerberos with AES encryption.
- **Likely Follow-Up:** Why does Windows sometimes silently fall back to NTLM? *Answer:* When connecting by raw IP address instead of hostname/SPN, or when the KDC is unreachable.
- **Common Trap:** Assuming Kerberos is active just because a server is domain-joined—always verify SPNs and disable NTLM fallback where feasible.
</details>

<details>
<summary>5. [Intermediate] Explain the defensive controls against Kerberos service-ticket offline cracking (e.g., weak SPN keys) and `krbtgt` compromise.</summary>

- **Concise Answer (2–5 sentences):** Because a TGS Service Ticket is encrypted with the target service account's secret key, weak human-chosen passwords on service accounts can be cracked offline if a ticket is requested. Defenders prevent this by using **Group Managed Service Accounts (gMSA)** (automatic 120+ char random keys), enforcing **AES-256** (disabling legacy RC4), and protecting/periodically rotating the **`krbtgt`** account key twice to invalidate forged TGTs.
- **Go Deeper:** Rotating `krbtgt` *twice* (with a replication pause in between) is necessary because Active Directory retains the *current* and *previous* `krbtgt` key to avoid breaking in-flight tickets.
- **Likely Follow-Up:** Why is disabling RC4 (`etype 23`) so impactful? *Answer:* RC4-HMAC is orders of magnitude faster to brute-force on GPUs than AES-256-CTS-HMAC-SHA1.
- **Common Trap:** Setting a normal 12-character password on a service account with an SPN.
</details>

<details>
<summary>6. [Intermediate] Why is Kerberos rarely used directly for public internet SaaS applications?</summary>

- **Concise Answer (2–5 sentences):** Kerberos requires the client to have direct network connectivity (port `88`) to the KDC and uses binary UDP/TCP tickets tightly coupled to a single realm/trust. Internet SaaS apps sit outside the corporate LAN, so browsers and mobile devices use **SAML 2.0** or **OIDC** over HTTPS (`443`), where the browser relays signed assertions without direct KDC port access.
- **Go Deeper:** In hybrid setups, users log into an on-prem AD/IdP via Kerberos (transparent desktop SSO) and the IdP then issues SAML/OIDC tokens to cloud SaaS apps.
- **Likely Follow-Up:** How does a hybrid enterprise bridge internal Kerberos to cloud SaaS? *Answer:* Via an IdP connector/agent (e.g., Entra Connect / Okta AD Agent) or Integrated Windows Auth on an internal IdP.
- **Common Trap:** Exposing Kerberos port `88` directly to the public internet.
</details>

<details>
<summary>7. [Advanced] What is a Service Principal Name (SPN), and what breaks if an SPN is missing or duplicated?</summary>

- **Concise Answer (2–5 sentences):** An **SPN** (e.g., `HTTP/app.corp.local`) uniquely maps a network service instance to the Active Directory account whose key encrypts its Service Tickets. If the SPN is missing, the TGS cannot find the account and falls back to NTLM or fails; if the same SPN is registered on two different accounts, the KDC cannot determine which key to use and ticket issuance fails.
- **Go Deeper:** SPNs are also critical for browser-based Kerberos (SPNEGO): the browser builds the SPN from the URL hostname it is visiting.
- **Likely Follow-Up:** What happens if a CNAME DNS alias points to a server without registering the alias SPN? *Answer:* Kerberos fails because the client requests a ticket for the CNAME hostname, not the A-record hostname.
- **Common Trap:** Overlooking SPN registration when putting a load balancer or DNS alias in front of an internal web app.
</details>

<details>
<summary>8. [Advanced] Compare Kerberos Delegation risks (Unconstrained vs. Constrained) from a defensive architecture view.</summary>

- **Concise Answer (2–5 sentences):** **Unconstrained Delegation** allows a front-end server to cache a user's full **TGT** and impersonate that user to *any* service in the domain—creating a massive blast radius if that server is compromised. **Constrained Delegation** restricts the server to impersonating users *only* to an explicit allowlist of target SPNs (Least Privilege).
- **Go Deeper:** Defenders should audit and eliminate Unconstrained Delegation across all non-Domain-Controller servers, migrating to Constrained Delegation (or Resource-Based Constrained Delegation) with protocol transition disabled unless strictly required.
- **Likely Follow-Up:** Which security principle does Unconstrained Delegation violate? *Answer:* **Least Privilege** (and Least Common Mechanism).
- **Common Trap:** Enabling "Trust this computer for delegation to any service" during troubleshooting and leaving it on in production.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Trace which key encrypts each item in Kerberos v5:
1. The TGT inside `AS-REP`
2. The Service Ticket inside `TGS-REP`
3. The Authenticator inside `AP-REQ`

<details>
<summary>Solution</summary>

1. **TGT:** Encrypted with the KDC's **`krbtgt` secret key**.
2. **Service Ticket:** Encrypted with the **target service's secret key**.
3. **Authenticator:** Encrypted with the **Client-to-Service session key (`Session Key_CS`)**.
</details>

**Problem 2:** An internal web app (`https://portal.corp.local`) suddenly prompts users for username/password boxes (falling back to NTLM) after moving behind a new load balancer, even though users are logged into Windows. Name two likely Kerberos root causes.

<details>
<summary>Solution</summary>

1. **Missing or Duplicate SPN:** `HTTP/portal.corp.local` is not registered on the service account (or is registered on two accounts).
2. **Clock Skew:** The new server or load balancer's NTP clock drifted >5 minutes from the Domain Controllers.
</details>

## 14. Further Reading
- [IETF RFC 4120: The Kerberos Network Authentication Service (V5)](https://datatracker.ietf.org/doc/html/rfc4120)
- [MIT Kerberos Documentation](https://web.mit.edu/kerberos/)
- [Microsoft: Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

---
**Navigation:** [Previous: Authorisation Models](./03-authorisation-models.md) | [Module Index](./README.md) | [Next: Zero Trust](./05-zero-trust.md)
