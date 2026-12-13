# Wi-Fi Security (WEP, WPA2 vs WPA3)

> **Summary:** Wireless LAN security evolved from broken WEP/WPA1 to **WPA2** (AES-CCMP) and **WPA3**, which replaces vulnerable Pre-Shared Key handshakes with **SAE (Simultaneous Authentication of Equals)** to block offline dictionary attacks and provide Forward Secrecy.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [PKI & Certificates](./02-pki-and-certificates.md), [Physical & Data Link Module](../01-physical-and-data-link/README.md) |
| **Interview Importance** | Editorial judgement: Common |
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
IEEE **802.11** wireless networks broadcast radio frames through the air where anyone in range can listen. Wi-Fi Alliance security standards protect wireless links across four generations:
- **WEP (1999) & WPA (2003):** Obsolete protocols using broken RC4 stream ciphers and tiny 24-bit IVs.
- **WPA2 (2004, IEEE 802.11i):** Standardized **AES-CCMP** encryption; uses a 4-way handshake for Personal (PSK) or 802.1X/RADIUS for Enterprise.
- **WPA3 (2018):** Replaces WPA2-Personal's PSK handshake with **SAE (Dragonfly)** to stop offline password guessing, adds **Forward Secrecy**, mandates **Protected Management Frames (PMF)**, and introduces **OWE** for open public Wi-Fi.

---

## 2. Why It Exists
Unlike wired Ethernet—where an attacker needs physical access to a switch port—Wi-Fi broadcasts over open radio waves. WPA2 solved WEP/TKIP's cipher weaknesses, *but* WPA2-Personal still had three major gaps:
1. **Offline Dictionary Attacks:** Capturing a single 4-way handshake allowed an attacker to test millions of passwords/sec offline on a GPU without ever talking to the router again.
2. **No Forward Secrecy:** Knowing the Wi-Fi password allowed decrypting past recorded WPA2 traffic.
3. **Open Public Wi-Fi:** Café/airport open networks sent everything in cleartext at Layer 2.

WPA3 directly fixes all three.

---

## 3. Intuition & Analogy
- **WPA2-Personal:** You and the router both know a secret password. During the 4-way handshake, you exchange signed nonces derived directly from that password. If someone overhears that handshake, they can take it home and try guessing the password a billion times offline until the math matches.
- **WPA3-Personal (SAE):** Instead of proving the password directly in a static challenge, you and the router perform a **zero-knowledge password-authenticated key exchange** (Dragonfly). Each guess requires an active, live round trip with the router (which rate-limits/locks out guesses), and every session generates a brand-new ephemeral key (Forward Secrecy).

---

## 4. How It Works

### WPA2 4-Way Handshake vs WPA3 SAE
```mermaid
sequenceDiagram
    participant STA as Client Device (STA)
    participant AP as Access Point (Router)

    Note over STA,AP: WPA2-Personal (4-Way Handshake)
    AP->>STA: 1. ANonce
    STA->>AP: 2. SNonce + MIC (computed using PMK = PBKDF2(PSK, SSID))
    Note over STA,AP: Eavesdropper capturing (1)+(2) can brute-force PSK offline!
    AP->>STA: 3. GTK + MIC
    STA->>AP: 4. ACK

    Note over STA,AP: WPA3-Personal (SAE / Dragonfly)
    STA<->AP: Commit + Confirm Exchange (Password-Authenticated Key Exchange)
    Note over STA,AP: Fresh Ephemeral PMK per session (Forward Secrecy; no offline brute-force!)
    STA<->AP: 4-Way Handshake (derives PTK for AES-CCMP/GCMP)
```

### Key Mechanics
1. **WPA2-Personal (PSK):**
   - Derives the Pairwise Master Key (`PMK`) statically from `PBKDF2(passphrase, SSID)`.
   - Uses a 4-way handshake to derive a per-session `PTK` for **AES-CCMP** encryption.
   - **PMF (802.11w)** was optional in WPA2, leaving management frames (like `Deauth`) unauthenticated.
2. **WPA3-Personal (SAE):**
   - Uses **Simultaneous Authentication of Equals (SAE)** (Dragonfly PAKE) to establish a fresh `PMK` per connection—blocking offline dictionary attacks and providing **Forward Secrecy**.
   - **Mandatory PMF (802.11w):** Prevents unauthenticated deauthentication floods.
3. **WPA3-Enterprise (802.1X / EAP-TLS):**
   - Uses a **RADIUS** authentication server so every employee logs in with unique credentials or X.509 client certificates (no shared password!). Adds an optional **192-bit CNSA** cryptographic suite for high-security environments.
4. **Enhanced Open (OWE — Opportunistic Wireless Encryption):**
   - Encrypts "open" public Wi-Fi (no password needed) via unauthenticated Diffie-Hellman so passive bystanders cannot sniff L2 Wi-Fi frames.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **AES-CCMP / GCMP** | Strong AES-based authenticated encryption modes used in WPA2 (CCMP) and WPA3 (CCMP/GCMP). |
| **TKIP** | Obsolete RC4-based transitional cipher from WPA1 (deprecated; slows Wi-Fi to 54 Mbps). |
| **SAE (Dragonfly)** | WPA3's Password-Authenticated Key Exchange blocking offline dictionary attacks. |
| **PMF (802.11w)** | Protected Management Frames; cryptographically authenticates Wi-Fi control/deauth frames. |
| **802.1X / RADIUS** | Enterprise authentication framework giving each user unique credentials/certs instead of one shared PSK. |
| **OWE (Enhanced Open)** | Opportunistic Wireless Encryption (RFC 8110) encrypting open public Wi-Fi without a password. |

---

## 6. Worked Example / Numerical

**Scenario:** Why does WPA3's elimination of offline brute-force matter?
- Suppose a home router uses an 8-character lowercase+digit password ($36^8 \approx 2.8 \times 10^{12}$ combinations).
- **Under WPA2-Personal:** A captured 4-way handshake allows an attacker's GPU cluster to test `~1,000,000` PBKDF2-SHA1 guesses/sec offline: $\frac{2.8 \times 10^{12}}{10^6} \approx \mathbf{32\text{ days}}$ (and common dictionary words fall in seconds).
- **Under WPA3-SAE:** Each guess requires an **online** SAE exchange with the AP. Even at `10` attempts/sec before AP rate-limiting kicks in, testing $2.8 \times 10^{12}$ combinations would take **>8,800 years**.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **WPA3-Only vs WPA2/WPA3 Transition Mode:** Pure WPA3 gives full SAE + PMF protection, *but* breaks older IoT devices (smart bulbs, printers) that only support WPA2. Transition Mode supports both, *but* allows downgrade attacks against WPA2 clients—so enterprises often put legacy IoT on a separate WPA2 VLAN.
- **Personal (PSK/SAE) vs Enterprise (802.1X):** Shared passphrases are simple for homes, *but* unusable in offices because firing one employee would require changing the Wi-Fi password on every laptop. **802.1X/RADIUS** lets you revoke a single user's certificate/account instantly.

---

## 8. Comparison Table

| Feature | WEP (Legacy) | WPA (TKIP) | WPA2 (AES-CCMP) | WPA3 (SAE / 192-bit) |
| :--- | :--- | :--- | :--- | :--- |
| **Encryption Cipher** | RC4 (broken) | RC4 + TKIP (broken) | **AES-CCMP** | **AES-CCMP / GCMP-256** |
| **Personal Auth** | Static Key | 4-Way Handshake (PSK) | 4-Way Handshake (PSK) | **SAE (Dragonfly)** |
| **Offline Dictionary Attack** | N/A (cracked in min) | Vulnerable | **Vulnerable** | **Protected (Online only)** |
| **Forward Secrecy** | No | No | No | **Yes** |
| **PMF (802.11w)** | No | No | Optional | **Mandatory** |
| **Open Wi-Fi Encryption** | None | None | None | **OWE (Enhanced Open)** |

---

## 9. Real-World Usage
- **Home & Small Office:** Use **WPA3-Personal** (or WPA2-AES only on a separate IoT SSID) with a strong 15+ character passphrase and WPS (Wi-Fi Protected Setup) disabled.
- **Corporate & University Campuses (e.g., eduroam):** Use **WPA2/WPA3-Enterprise (802.1X + EAP-TLS/PEAP)** backed by RADIUS so every user/device has unique identity credentials.
- **Airports & Cafés:** Modern hotspots increasingly deploy **OWE (Enhanced Open)** alongside HTTPS.

---

## 10. Common Misconceptions
- **"Hiding my Wi-Fi SSID (hidden network) makes it secure."** False. Client devices constantly broadcast the hidden SSID in plaintext probe requests wherever they go, and any Wi-Fi scanner still sees the BSSID. Use WPA3 + a strong passphrase instead.
- **"MAC address filtering protects my Wi-Fi."** False. MAC addresses are broadcast in plaintext on every Wi-Fi frame and can be trivially spoofed in software.
- **"If I connect to open public Wi-Fi with OWE, the café router can't see my traffic."** False. OWE only encrypts traffic *between your laptop and the café's access point* against *other bystanders*; the café router itself still sees unencrypted HTTP/DNS unless you use HTTPS + DoH/VPN.

---

## 11. Quick Revision
- **WEP/WPA1 (TKIP)** are broken—never use.
- **WPA2** uses **AES-CCMP**, but WPA2-Personal is vulnerable to **offline dictionary attacks** on captured 4-way handshakes and lacks Forward Secrecy.
- **WPA3** introduces **SAE (Dragonfly)** to stop offline guessing, adds **Forward Secrecy**, mandates **PMF (802.11w)**, and adds **OWE** for open networks.
- **Enterprise Wi-Fi (802.1X / RADIUS)** authenticates individual users/certificates instead of a shared password.
- **MAC filtering and hidden SSIDs** provide zero real security.
- **1-Minute Spoken Interview Answer:** "Wi-Fi security evolved from broken WEP and WPA-TKIP to WPA2 with AES-CCMP and now WPA3. While WPA2's AES encryption is strong, WPA2-Personal derives its master key directly from the shared password, allowing anyone who captures a 4-way handshake to run fast offline dictionary attacks—and it lacks Forward Secrecy. WPA3-Personal fixes both by replacing the static PSK handshake with SAE (Simultaneous Authentication of Equals), which blocks offline brute-force, provides Forward Secrecy per session, and mandates Protected Management Frames to stop deauthentication floods. For organizations, WPA2/WPA3-Enterprise uses 802.1X and RADIUS so every user authenticates individually rather than sharing one password."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is WPA3-Personal much more secure than WPA2-Personal?</summary>

- **Concise Answer (2–5 sentences):** WPA2-Personal uses a static Pre-Shared Key handshake that lets an eavesdropper capture the 4-way handshake and run millions of offline password guesses per second. WPA3-Personal replaces it with **SAE (Simultaneous Authentication of Equals)**, forcing every guess to happen online against the router, adding **Forward Secrecy**, and mandating **Protected Management Frames (PMF)**.
- **Go Deeper:** Even if a WPA3 password is eventually leaked, past recorded traffic cannot be decrypted because SAE generates fresh ephemeral keys per session.
- **Likely Follow-Up:** Does WPA2 with a 20-character random password still hold up well? (Yes—offline brute-forcing a truly random 20-char passphrase is computationally infeasible, though WPA3 is still preferred.)
- **Common Trap:** Thinking WPA2's AES-CCMP cipher itself was broken (it's the *PSK handshake* and lack of Forward Secrecy that WPA3 fixed).
</details>

<details>
<summary>2. [Basic] Why shouldn't an organization use WPA2/WPA3-Personal (PSK) for corporate Wi-Fi?</summary>

- **Concise Answer (2–5 sentences):** With Personal mode, every employee shares the exact same passphrase. When an employee leaves or a laptop is lost, you must rotate the password on every device in the building, and you have no per-user audit trail. **Enterprise mode (802.1X + RADIUS)** gives each user or device unique credentials or client certificates that can be revoked individually.
- **Go Deeper:** PSK also allows any insider who knows the shared key to potentially decrypt other coworkers' traffic in WPA2-Personal.
- **Likely Follow-Up:** What is EAP-TLS in 802.1X? (An authentication method where both the RADIUS server and the client device authenticate mutually using X.509 certificates.)
- **Common Trap:** Setting up a shared "CompanyWiFi" PSK for 500 employees.
</details>

<details>
<summary>3. [Intermediate] What are Protected Management Frames (PMF / 802.11w), and why did WPA3 make them mandatory?</summary>

- **Concise Answer (2–5 sentences):** In classic 802.11/WPA2, management frames (like `Deauthentication` and `Disassociation`) were sent unencrypted and unauthenticated, allowing anyone in radio range to forge a deauth frame and kick clients off the network. **PMF (802.11w)** cryptographically signs management frames after association so forged deauth frames are ignored.
- **Go Deeper:** Unauthenticated deauth frames were also used to force WPA2 clients to reconnect so attackers could capture the 4-way handshake.
- **Likely Follow-Up:** Does PMF stop RF jamming at the physical layer? (No—physical-layer radio interference cannot be stopped by cryptography.)
- **Common Trap:** Assuming WPA2 enables PMF by default on all routers (it was optional in WPA2 and often disabled for compatibility).
</details>

<details>
<summary>4. [Intermediate] What is OWE (Enhanced Open) in WPA3, and what does it protect against?</summary>

- **Concise Answer (2–5 sentences):** **OWE (Opportunistic Wireless Encryption)** encrypts traffic on open, passwordless public Wi-Fi networks (cafés, airports) using an unauthenticated Diffie-Hellman key exchange. It prevents *other nearby Wi-Fi users* from passively sniffing your Layer 2 frames, though it does not authenticate the router itself—so you still need HTTPS.
- **Go Deeper:** Before OWE, anyone with a laptop in Wi-Fi monitor mode at an airport could capture unencrypted DNS queries and HTTP traffic of everyone else on the open SSID.
- **Likely Follow-Up:** Does OWE stop an "Evil Twin" rogue access point? (No—because OWE is unauthenticated; only HTTPS/VPN/802.1X prevents Evil Twin interception.)
- **Common Trap:** Thinking OWE provides authentication of the access point.
</details>

<details>
<summary>5. [Intermediate] Why are "Hidden SSID" and "MAC Address Filtering" considered weak security controls?</summary>

- **Concise Answer (2–5 sentences):** Both are "security through obscurity." A hidden SSID still causes client devices to broadcast the network name in probe requests, and MAC addresses are transmitted in cleartext in every 802.11 frame header—meaning anyone in range can read an allowed MAC address and spoof it in seconds.
- **Go Deeper:** Worse, hidden SSIDs can actually *reduce* privacy because your laptop continuously shouts the hidden network's name wherever you travel.
- **Likely Follow-Up:** What is MAC randomization on modern phones/laptops? (Generating random MAC addresses when scanning/connecting to prevent physical location tracking across Wi-Fi networks.)
- **Common Trap:** Relying on MAC filtering instead of WPA2/WPA3 encryption.
</details>

<details>
<summary>6. [Intermediate] What is the KRACK vulnerability (conceptually), and how was it fixed?</summary>

- **Concise Answer (2–5 sentences):** KRACK (Key Reinstallation Attack, 2017) was a protocol flaw in WPA2's 4-way handshake where replaying Message 3 tricked a client into reinstalling the same session key and resetting its packet nonce—breaking AES-CCMP confidentiality. It was fixed via OS/client firmware patches that forbid reinstalling an already-used key.
- **Go Deeper:** Notably, KRACK did *not* reveal the Wi-Fi password, and HTTPS traffic inside the Wi-Fi tunnel remained encrypted by TLS.
- **Likely Follow-Up:** Why does resetting a nonce break AES-CCMP (CTR mode)? (Reusing a stream-cipher/CTR keystream with the same nonce allows XORing two ciphertexts to recover plaintext.)
- **Common Trap:** Thinking KRACK required replacing all Wi-Fi hardware (software patches on clients/APs fixed it).
</details>

<details>
<summary>7. [Advanced] Explain the security risk of WPA2/WPA3 Transition Mode and how to segment legacy IoT devices.</summary>

- **Concise Answer (2–5 sentences):** WPA2/WPA3 Transition Mode broadcasts both WPA2-PSK and WPA3-SAE on the same SSID so older devices can connect. Because WPA2 clients still accept the legacy 4-way handshake, an attacker can trick a dual-capable client into downgrading to WPA2 or capture a WPA2 handshake from a legacy device. Best practice is running a **pure WPA3** SSID for modern devices and an isolated **WPA2-AES VLAN** for legacy IoT.
- **Go Deeper:** Isolating IoT onto its own VLAN with strict firewall rules also prevents a compromised smart bulb from reaching laptops or NAS drives.
- **Likely Follow-Up:** Why should TKIP never be enabled in a transition SSID? (TKIP caps Wi-Fi speeds at 802.11g 54 Mbps and has known cryptographic breaks.)
- **Common Trap:** Leaving WPA2/WPA3 Transition Mode enabled on a sensitive corporate network forever.
</details>

<details>
<summary>8. [Advanced] How does 802.1X / EAP-TLS protect against Evil Twin Wi-Fi access points?</summary>

- **Concise Answer (2–5 sentences):** In **EAP-TLS** (WPA2/WPA3-Enterprise), the client verifies the **RADIUS server's X.509 certificate** (signed by the company's internal CA) *before* completing authentication or trusting the network. A rogue Evil Twin AP broadcasting the same corporate SSID cannot forge the RADIUS server's private key/certificate, so the client refuses to connect.
- **Go Deeper:** In weaker enterprise modes like PEAP-MSCHAPv2, users must ensure their OS validates the RADIUS server's certificate/domain—otherwise an Evil Twin could capture password hashes.
- **Likely Follow-Up:** What are the three roles in 802.1X? (Supplicant [client], Authenticator [AP/switch], Authentication Server [RADIUS].)
- **Common Trap:** Configuring PEAP without checking "Validate server certificate" on client laptops.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A small company has 40 employees and 15 smart printers/IoT sensors (which only support WPA2). They want strong Wi-Fi security without letting IoT devices access employee laptops. Design their SSID/VLAN setup.
   - **Solution:**
     - **SSID 1 (`Corp-WiFi`):** **WPA3-Enterprise (802.1X + EAP-TLS)** on VLAN 10 (corporate laptops/phones only; per-user certs).
     - **SSID 2 (`Corp-IoT`):** **WPA2-Personal (AES-CCMP only, strong random 24-char PSK)** on VLAN 20, with firewall rules blocking VLAN 20 -> VLAN 10 completely.

2. **Problem:** Why does disabling **WPS (Wi-Fi Protected Setup)** matter on a WPA2/WPA3 home router?
   - **Solution:** WPS uses an 8-digit PIN (effectively split into two 4-digit halves: $10^4 + 10^3 = 11,000$ possibilities), which can be brute-forced online in hours on older routers to recover the Wi-Fi passphrase—completely bypassing WPA2/WPA3 strength.

---

## 14. Further Reading
- [Wi-Fi Alliance: WPA3 Security Specification Overview](https://www.wi-fi.org/discover-wi-fi/security)
- [RFC 8110: Opportunistic Wireless Encryption (OWE)](https://www.rfc-editor.org/rfc/rfc8110)

---
**Navigation:** [Previous: Common Network Attacks & Defences](./03-common-network-attacks-and-defences.md) | [Module Index](./README.md) | [Next: Zero Trust Networking Overview](./05-zero-trust-overview.md)
