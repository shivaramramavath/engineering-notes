# HTTPS and the TLS Handshake (TLS 1.3, RFC 8446)

> **Summary:** HTTPS wraps HTTP in Transport Layer Security (TLS 1.3, RFC 8446) to provide confidentiality, integrity, and server authentication in 1-RTT (or 0-RTT on resumption), though destination domains remain visible to the network via DNS and SNI unless Encrypted Client Hello (ECH) and DoH/DoT are used.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [HTTP Methods & Headers](./01-http-methods-status-codes-headers-cookies-caching.md), [PKI & Certificates](../05-network-security/02-pki-and-certificates.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**HTTPS** (HTTP Secure) is HTTP running over an encrypted **TLS (Transport Layer Security)** channel (default TCP/UDP port **443**). **TLS 1.3 (RFC 8446)** is the current standard, providing three core guarantees:
1. **Confidentiality:** Payload data (URLs, headers, cookies, body) is encrypted with symmetric AEAD ciphers (e.g., AES-GCM, ChaCha20-Poly1305).
2. **Integrity:** Any tampering in transit invalidates the authentication tag and aborts the connection.
3. **Authentication:** The server proves ownership of its domain via an X.509 certificate signed by a trusted Certificate Authority (CA).

---

## 2. Why It Exists
Plain HTTP sends everything in cleartext—any router, Wi-Fi hotspot, or ISP can read passwords and inject malicious scripts. Earlier TLS versions (TLS 1.0–1.2) suffered from:
- **Slow handshakes:** TLS 1.2 required **2 RTT** before sending HTTP data.
- **Legacy cryptographic flaws:** Supported static RSA key exchange (no Forward Secrecy), CBC padding oracles, RC4, and SHA-1.

TLS 1.3 (RFC 8446) cuts the handshake to **1 RTT** (0-RTT for resumed sessions), mandates **Forward Secrecy** via ephemeral Diffie-Hellman (ECDHE), and removes all legacy weak ciphers.

---

## 3. Intuition & Analogy
Imagine meeting a bank teller in a crowded lobby:
1. **Asymmetric Crypto (Handshake):** You check the teller's government-issued ID (X.509 Certificate), and you both use a mathematical trick (ECDHE) to agree on a secret shared codebook while everyone watches—without ever saying the secret aloud.
2. **Symmetric Crypto (Data Transfer):** Now that you share the secret codebook, you speak in fast, encrypted shorthand (AES-GCM) for the rest of the conversation.
3. **SNI Visibility:** Even though your conversation is encrypted, you still had to walk up to the window labeled `"example.com"` (plaintext SNI) and ask the lobby directory where it is (plaintext DNS)—unless you used an encrypted directory (DoH) and sealed envelope (ECH).

---

## 4. How It Works

### TLS 1.3 1-RTT Full Handshake (RFC 8446)
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: TCP 3-Way Handshake (1 RTT) completes first (unless QUIC)
    C->>S: ClientHello (TLS versions, cipher suites, SNI, KeyShare [ECDHE])
    Note over S: Picks cipher, computes shared secret from Client KeyShare + Server KeyShare
    S-->>C: ServerHello (chosen cipher, Server KeyShare)
    S-->>C: {EncryptedExtensions, Certificate, CertificateVerify, Finished}
    Note over C: Verifies CA chain & signature, computes shared secret
    C->>S: {Finished} + [Encrypted HTTP Request]
    S-->>C: [Encrypted HTTP Response]
```

### Key Mechanics
1. **1-RTT Handshake:** In TLS 1.2, the client waited for `ServerHello` before sending its key exchange share (2 RTT). In TLS 1.3, the client *guesses* the server's preferred group (usually `x25519`) and sends its `KeyShare` immediately inside `ClientHello`, cutting handshake latency in half (**1 RTT**).
2. **0-RTT Early Data (Session Resumption):**
   - On a prior visit, the server issues a `NewSessionTicket` (Pre-Shared Key / PSK).
   - On return, the client sends encrypted HTTP data *inside the very first flight* alongside `ClientHello`.
   - **Replay Caveat:** 0-RTT data is **not replay-protected**—an eavesdropper could capture and re-send the first UDP/TCP flight. Therefore, 0-RTT must only be used for **idempotent** requests (`GET`, `HEAD`), never for `POST` payments or mutations.
3. **What TLS 1.3 Drops:** Static RSA key exchange (no Forward Secrecy), CBC mode ciphers, RC4, MD5, SHA-1, and TLS compression (CRIME attack).
4. **Network Visibility (Critical Distinction):**
   - **Hidden by HTTPS:** Full URL path (`/checkout?id=5`), query parameters, HTTP headers, cookies, and request/response body.
   - **Still Visible to the Network:** Destination IP address, port (`443`), packet sizes/timing, **DNS queries** (unless using **DoH** / **DoT**), and the **SNI (Server Name Indication)** in `ClientHello` (unless using **ECH — Encrypted Client Hello**).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **ECDHE** | Elliptic Curve Diffie-Hellman Ephemeral; key exchange generating fresh per-session keys. |
| **Forward Secrecy (PFS)** | Property where compromising a server's long-term private key cannot decrypt past recorded sessions. |
| **AEAD** | Authenticated Encryption with Associated Data (e.g., AES-GCM, ChaCha20-Poly1305); encrypts and authenticates together. |
| **SNI (Server Name Indication)** | Cleartext TLS `ClientHello` extension telling the server which hostname the client wants (needed for multi-tenant hosting). |
| **ECH (Encrypted Client Hello)** | TLS extension encrypting the `ClientHello` (including SNI) using a public key fetched via DNS `HTTPS` records. |
| **0-RTT Early Data** | Sending application data in the first TLS flight using a cached PSK; fast but vulnerable to replay attacks. |
| **ALPN** | Application-Layer Protocol Negotiation; `ClientHello` extension negotiating `h2` (HTTP/2) or `http/1.1` during the TLS handshake. |

---

## 6. Worked Example / Numerical

**Scenario:** Compare total time to first HTTP response byte over a link with `RTT = 60 ms` (ignoring DNS):
1. **TLS 1.2 over TCP:**
   - TCP Handshake: `1 RTT` (`60 ms`)
   - TLS 1.2 Handshake (`ClientHello` -> `ServerHello/Cert` -> `KeyExchange/Finished` -> `Finished`): `2 RTT` (`120 ms`)
   - HTTP Request -> Response: `1 RTT` (`60 ms`)
   - **Total:** `4 RTT` = `240 ms`.
2. **TLS 1.3 (1-RTT) over TCP:**
   - TCP Handshake: `1 RTT` (`60 ms`)
   - TLS 1.3 Handshake (`ClientHello + KeyShare` -> `ServerHello + Cert + Finished`): `1 RTT` (`60 ms`)
   - HTTP Request (sent with client `Finished`) -> Response: `1 RTT` (`60 ms`)
   - **Total:** `3 RTT` = `180 ms` (25% faster than TLS 1.2).
3. **TLS 1.3 (0-RTT) over QUIC (HTTP/3):**
   - `ClientHello + Early HTTP GET` -> `ServerHello + HTTP Response`: `1 RTT` = `60 ms`.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Asymmetric vs Symmetric Hybrid:** Asymmetric crypto (RSA/ECDSA/ECDHE) is ~1000x slower than symmetric crypto (AES-GCM), so TLS uses asymmetric crypto *only* during the handshake to authenticate and agree on symmetric session keys.
- **0-RTT Speed vs Replay Risk:** 0-RTT saves 1 RTT on resumed connections, but servers must disable it for non-idempotent endpoints or enforce strict single-use ticket anti-replay caches.
- **ECH + DoH Privacy vs Enterprise Inspection:** Encrypting DNS and SNI protects user privacy from ISPs, *but* breaks traditional corporate/parental network filters that rely on cleartext SNI to block domains.

---

## 8. Comparison Table

| Feature | TLS 1.2 (RFC 5246) | TLS 1.3 (RFC 8446) |
| :--- | :--- | :--- |
| **Full Handshake Latency** | 2 RTT | **1 RTT** |
| **Resumption Latency** | 1 RTT | **0 RTT** (with replay caveat) |
| **Forward Secrecy** | Optional (only with DHE/ECDHE) | **Mandatory** (ephemeral DH only) |
| **Static RSA Key Exchange** | Allowed | **Removed** |
| **Weak Ciphers (RC4, CBC, SHA-1)** | Allowed | **Removed** (AEAD only) |
| **Server Certificate Encryption** | Cleartext | **Encrypted** |
| **SNI Visibility** | Cleartext | Cleartext (unless **ECH** is used) |

---

## 9. Real-World Usage
- **TLS Termination at Load Balancers / Reverse Proxies:** Services like Nginx, Envoy, and Cloudflare terminate TLS at the edge so backend servers don't bear handshake CPU overhead.
- **ALPN for HTTP/2:** Browsers negotiate HTTP/2 (`h2`) inside the TLS `ClientHello` via ALPN, avoiding extra round trips.
- **PQC Migration (NIST FIPS 203):** Modern browsers and CDNs deploy hybrid key exchange (`X25519MLKEM768`) inside TLS 1.3 `KeyShare` to protect against "Harvest Now, Decrypt Later" quantum threats.

---

## 10. Common Misconceptions
- **"HTTPS hides which website I am visiting from my ISP or Wi-Fi router."** **False.** Standard HTTPS only encrypts the *path* and *payload*. The destination IP, **DNS query**, and **SNI** (hostname in `ClientHello`) are still sent in cleartext unless **DoH/DoT** and **ECH (Encrypted Client Hello)** are both enabled.
- **"TLS uses RSA to encrypt all my web traffic."** False. TLS 1.3 only uses RSA/ECDSA for *digital signatures* (`CertificateVerify`), ECDHE for key exchange, and symmetric AEAD (AES-GCM / ChaCha20) for bulk data.
- **"TLS 1.3 0-RTT is completely secure for all requests."** False. 0-RTT early data is vulnerable to replay attacks and must only be used for idempotent `GET` requests.

---

## 11. Quick Revision
- **TLS 1.3 (RFC 8446)** provides confidentiality, integrity, and server authentication in **1 RTT** (vs 2 RTT in TLS 1.2).
- **Mandatory Forward Secrecy:** Ephemeral Diffie-Hellman (ECDHE) only; static RSA key exchange is removed.
- **AEAD only:** AES-GCM and ChaCha20-Poly1305; RC4, CBC, MD5, and SHA-1 are removed.
- **0-RTT Early Data:** Sends data in the first flight using a PSK, but lacks replay protection—safe only for idempotent requests.
- **HTTPS Visibility:** Hides URL paths, headers, and bodies, **NOT** the destination domain—DNS and SNI remain visible unless **DoH/DoT + ECH** are used.
- **1-Minute Spoken Interview Answer:** "HTTPS secures HTTP using TLS 1.3, defined in RFC 8446. Compared to TLS 1.2's 2-RTT handshake, TLS 1.3 achieves a 1-RTT full handshake because the client includes its ephemeral ECDHE key share right inside the initial ClientHello. It also removes insecure legacy primitives like static RSA, CBC, and SHA-1, mandating Forward Secrecy and AEAD ciphers like AES-GCM. For returning clients, TLS 1.3 supports 0-RTT early data via session tickets, though it lacks replay protection and must be restricted to idempotent requests. Importantly, HTTPS encrypts the URL path, headers, and body, but does not hide the destination domain from the network—DNS queries and the TLS SNI extension remain visible unless paired with DoH/DoT and Encrypted Client Hello (ECH)."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does TLS use both asymmetric and symmetric encryption?</summary>

- **Concise Answer (2–5 sentences):** Asymmetric cryptography (certificates, signatures, ECDHE) solves the problem of authenticating the server and agreeing on a shared secret over an untrusted network, but it is computationally slow. Once the handshake establishes a shared session key, TLS switches to fast symmetric AEAD encryption (like AES-GCM) for all bulk data transfer.
- **Go Deeper:** Symmetric encryption also produces much smaller ciphertext overhead per packet than asymmetric padding.
- **Likely Follow-Up:** Which symmetric ciphers does TLS 1.3 support? (AEAD ciphers only: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305, AES-128-CCM.)
- **Common Trap:** Thinking RSA encrypts the HTTP payload directly.
</details>

<details>
<summary>2. [Basic] Does HTTPS hide the website domain you visit from your ISP or network admin?</summary>

- **Concise Answer (2–5 sentences):** No—standard HTTPS encrypts the URL path, query string, headers, and body, but **not** the destination domain. The network can still see the destination IP address, the unencrypted DNS lookup, and the plaintext **SNI** (Server Name Indication) in the TLS `ClientHello`. Hiding the domain requires combining encrypted DNS (DoH/DoT) with **ECH (Encrypted Client Hello)**.
- **Go Deeper:** Even with DoH and ECH, the destination IP address remains visible in the IP header, though shared CDNs (like Cloudflare) host millions of domains on the same IP, making IP-to-domain mapping ambiguous.
- **Likely Follow-Up:** What is SNI and why does it exist? (Server Name Indication tells a multi-tenant server which certificate to present before encryption begins.)
- **Common Trap:** Claiming "With HTTPS, nobody on the network can tell what site you're visiting."
</details>

<details>
<summary>3. [Intermediate] How did TLS 1.3 reduce the full handshake from 2 RTT to 1 RTT?</summary>

- **Concise Answer (2–5 sentences):** In TLS 1.2, the client waited for `ServerHello` to learn which key-exchange parameters to use before sending its own key share, taking 2 RTT. In TLS 1.3, the client predicts the server's supported group (typically `x25519`) and sends its ECDHE `KeyShare` inside the initial `ClientHello`, allowing both sides to derive the shared secret in 1 RTT.
- **Go Deeper:** If the client's guess is wrong, the server responds with a `HelloRetryRequest`, adding 1 extra RTT—though `x25519` succeeds the vast majority of the time.
- **Likely Follow-Up:** Is the server's certificate encrypted in TLS 1.3? (Yes—everything after `ServerHello` is encrypted, unlike TLS 1.2.)
- **Common Trap:** Confusing the TCP 3-way handshake RTT with the TLS handshake RTT.
</details>

<details>
<summary>4. [Intermediate] What is Forward Secrecy (PFS), and how does TLS 1.3 enforce it?</summary>

- **Concise Answer (2–5 sentences):** Forward Secrecy guarantees that even if an attacker records encrypted traffic today and later steals the server's long-term private key, they still cannot decrypt the past traffic. TLS 1.3 enforces it by removing static RSA key exchange and mandating ephemeral Diffie-Hellman (ECDHE), where session keys are generated from temporary per-connection keys that are discarded afterward.
- **Go Deeper:** The server's long-term private key is only used to *sign* the handshake (`CertificateVerify`) to prove identity, never to encrypt the session key.
- **Likely Follow-Up:** What is the "Harvest Now, Decrypt Later" threat? (Adversaries recording ECDHE traffic today to break it with future quantum computers—mitigated by post-quantum ML-KEM.)
- **Common Trap:** Thinking changing the server's SSL certificate every year gives Forward Secrecy with static RSA.
</details>

<details>
<summary>5. [Intermediate] Explain TLS 1.3 0-RTT Early Data and its major security caveat.</summary>

- **Concise Answer (2–5 sentences):** 0-RTT allows a returning client to use a cached Pre-Shared Key (PSK) from a previous session to send encrypted HTTP data inside the very first `ClientHello` flight, saving 1 RTT. Its major caveat is **lack of replay protection**: an attacker can intercept and replay that first packet, causing the server to execute the request twice.
- **Go Deeper:** Because of replay risk, servers must only accept 0-RTT for safe, idempotent requests (`GET`, `HEAD`) or enforce strict single-use ticket tracking.
- **Likely Follow-Up:** Does 0-RTT have Forward Secrecy? (If the PSK ticket key is compromised, 0-RTT data can be decrypted, though the server immediately rotates to ECDHE for the rest of the connection.)
- **Common Trap:** Enabling 0-RTT globally for `POST` APIs or financial transactions.
</details>

<details>
<summary>6. [Intermediate] What is ALPN and why is it important for HTTP/2?</summary>

- **Concise Answer (2–5 sentences):** ALPN (Application-Layer Protocol Negotiation) is a TLS extension sent in `ClientHello` where the client lists supported application protocols (e.g., `["h2", "http/1.1"]`) and the server picks one in `ServerHello`. It allows HTTP/2 to be negotiated during the TLS handshake with zero extra round trips.
- **Go Deeper:** Without ALPN, the client would have to establish TLS, send an HTTP/1.1 request, and then perform an `Upgrade: h2c` dance, costing an extra RTT.
- **Likely Follow-Up:** Can HTTP/2 run without TLS? (The RFC allows `h2c` cleartext, but major browsers only support HTTP/2 over TLS.)
- **Common Trap:** Confusing ALPN with SNI (SNI picks the *hostname/certificate*; ALPN picks the *application protocol*).
</details>

<details>
<summary>7. [Advanced] Why did TLS 1.3 remove CBC-mode ciphers and RSA key exchange?</summary>

- **Concise Answer (2–5 sentences):** CBC-mode ciphers used separate MAC-then-Encrypt constructions that led to devastating padding oracle attacks (like POODLE and Lucky13). Static RSA key exchange lacked Forward Secrecy and suffered from Bleichenbacher padding oracle attacks. TLS 1.3 mandates AEAD ciphers (encrypt-and-authenticate in one step) and ephemeral Diffie-Hellman.
- **Go Deeper:** Removing negotiation of legacy ciphers also drastically simplified the TLS 1.3 state machine and prevented downgrade attacks.
- **Likely Follow-Up:** How does TLS 1.3 prevent downgrade attacks if a middlebox tries to force TLS 1.2? (TLS 1.3 servers embed a special sentinel value in the `ServerHello.random` field that TLS 1.3 clients check.)
- **Common Trap:** Thinking AES itself was broken—AES is fine; it was the *CBC mode* and *MAC-then-Encrypt* framing that were vulnerable.
</details>

<details>
<summary>8. [Advanced] How does Encrypted Client Hello (ECH) work conceptually?</summary>

- **Concise Answer (2–5 sentences):** ECH solves the plaintext SNI leak by splitting `ClientHello` into an unencrypted outer hello (with a generic public CDN name) and an encrypted inner hello containing the real target SNI. The client obtains the server's ECH public key beforehand via DNS `HTTPS` (SVCB) records, ideally over DoH/DoT.
- **Go Deeper:** Because a CDN or front-end proxy holds the ECH private key, it decrypts the inner `ClientHello` and routes the connection to the true backend domain without middleboxes ever seeing the real SNI.
- **Likely Follow-Up:** If ECH is used without DoH/DoT, is the domain hidden? (No—the plaintext DNS query still leaks the domain.)
- **Common Trap:** Thinking ECH hides the destination IP address.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A user connects to `https://bank.example.com/transfer?to=alice` over public Wi-Fi using standard TLS 1.3 (no DoH, no ECH). List which pieces of information a passive Wi-Fi eavesdropper **can** see and which they **cannot** see.
   - **Solution:**
     - **Can see:** Client & server IP addresses, port `443`, DNS query for `bank.example.com`, plaintext SNI `bank.example.com` in `ClientHello`, packet sizes and timing.
     - **Cannot see:** The path `/transfer`, query `?to=alice`, cookies, `Authorization` headers, or the response body.

2. **Problem:** Calculate the total handshake + first-byte latency for a new TLS 1.3 connection over TCP vs a resumed 0-RTT TLS 1.3 connection over QUIC, given `RTT = 40 ms`.
   - **Solution:**
     - **New TLS 1.3 over TCP:** TCP (`1 RTT`) + TLS 1.3 (`1 RTT`) + HTTP Request/Response (`1 RTT`) = `3 RTT` = `120 ms`.
     - **Resumed 0-RTT over QUIC:** Client sends `ClientHello + PSK + Early HTTP GET` in flight 1; server replies with `ServerHello + HTTP Response` = `1 RTT` = `40 ms`.

---

## 14. Further Reading
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3 (IETF)](https://www.rfc-editor.org/rfc/rfc8446)
- [Cloudflare: Encrypted Client Hello (ECH) Overview](https://blog.cloudflare.com/encrypted-client-hello/)

---
**Navigation:** [Previous: HTTP Methods, Status Codes, Headers, Cookies & Caching](./01-http-methods-status-codes-headers-cookies-caching.md) | [Module Index](./README.md) | [Next: DNS in Depth](./03-dns-in-depth.md)
