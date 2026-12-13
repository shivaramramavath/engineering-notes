# Wireless Attacks Concepts and Defences

> **Summary:** Wireless (IEEE 802.11) networks broadcast frames over shared radio frequency (RF) space, exposing them to eavesdropping, rogue/evil-twin access points, and management-frame disruption unless protected by WPA3, Protected Management Frames (PMF), and 802.1X.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Sniffing, Spoofing, and MitM](./00-sniffing-spoofing-and-mitm.md), [Module 01: Cryptography](../01-cryptography/README.md) |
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
Wireless LANs (IEEE 802.11 / Wi-Fi) transmit data over unlicensed radio spectrum rather than physical Ethernet cables. Because anyone within RF range can receive or transmit radio frames, wireless security must solve both **link-layer confidentiality** and **access point / client authentication**:
- **RF Eavesdropping:** Capturing 802.11 frames in monitor mode over the air.
- **Rogue Access Point & Evil Twin:** An unauthorized AP plugged into a corporate network (Rogue AP) or broadcasting the same SSID as a legitimate network (Evil Twin) to lure clients into connecting and intercepting their traffic.
- **Deauthentication / Disassociation Attacks:** Forging unauthenticated 802.11 management frames to disconnect clients (causing DoS or forcing clients onto an Evil Twin).
- **Legacy Protocol Weaknesses:** Cryptographic flaws in deprecated standards—**WEP** (RC4 with short 24-bit IVs) and **WPA/TKIP**—or offline dictionary exposure in **WPA2-PSK** handshakes.

---

## 2. Why It Exists
Unlike wired Ethernet—where an attacker needs physical jack access—Wi-Fi signals bleed through walls, parking lots, and neighboring buildings. Early Wi-Fi standards (WEP, 1999) rushed weak cryptography to market, and even WPA2 (2004) originally left management frames (beacons, deauths) unauthenticated and used a 4-way handshake vulnerable to offline password guessing when weak Pre-Shared Keys (PSKs) were chosen. **WPA3** (2018) and **802.11w Protected Management Frames (PMF)** were introduced to close these structural gaps.

---

## 3. Intuition & Analogy
Imagine holding a meeting in a glass-walled conference room in a busy lobby:
- **Open Wi-Fi:** Speaking through a megaphone—anyone in the lobby hears everything.
- **WEP / Weak PSK:** Speaking in a simple code where everyone shares the same weak codeword written on a sticky note; outsiders can record the conversation and guess the codeword at home.
- **Evil Twin:** Someone sets up a fake reception desk outside with the exact same company sign, hoping employees hand over their badges or laptops.
- **WPA3-Enterprise + PMF + TLS:** Each employee authenticates individually with a unique cryptographic badge (802.1X/EAP-TLS), the AP proves its identity with a trusted certificate, management instructions are signed (PMF), and every conversation inside the room is also end-to-end encrypted (TLS).

---

## 4. How It Works
```mermaid
flowchart TB
    C["Wireless Client"] -->|"1. SAE / 802.1X Auth"| AP["Legitimate AP (WPA3 + PMF 802.11w)"]
    AP -->|"2. Server Cert Verified by Client (EAP-TLS)"| C
    AP -->|"3. Unique Per-Session Keys + Signed Mgmt Frames"| C
    E["Evil Twin / Deauth Spoofer"] -.->|"Forged Deauth Frame"| C
    C -.->|"Rejected: Invalid PMF MIC"| E
```

1. **WPA3-Personal (SAE — Simultaneous Authentication of Equals):** Replaces WPA2's PSK 4-way handshake with a zero-knowledge password-authenticated key exchange (Dragonfly). Even if an attacker records the over-the-air exchange, they **cannot** run an offline dictionary attack against the passphrase and gain **Forward Secrecy**.
2. **WPA3-Enterprise (802.1X / EAP-TLS):** Eliminates shared passphrases entirely. Every user/device authenticates to a RADIUS server using individual credentials or X.509 client certificates, *and* the client validates the RADIUS server's certificate—preventing Evil Twin impersonation.
3. **Protected Management Frames (PMF / IEEE 802.11w):** Mandatory in WPA3 (optional in WPA2). Cryptographically signs/protects deauthentication and disassociation frames so forged spoofed disconnects are ignored.
4. **Wireless Intrusion Prevention System (WIPS):** Monitors RF channels for unauthorized SSIDs, rogue APs bridged to the wired LAN, and abnormal deauth floods.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **SSID** | Service Set Identifier; the human-readable network name broadcast by an AP (easily spoofed). |
| **Evil Twin** | A rogue AP advertising a legitimate-looking SSID to trick clients into associating. |
| **PMF (802.11w)** | Protected Management Frames; adds integrity/replay protection to 802.11 deauth/disassoc frames. |
| **SAE (Dragonfly)** | Simultaneous Authentication of Equals; WPA3-Personal's key exchange resisting offline dictionary attacks. |
| **802.1X / RADIUS** | Port-based network access control authenticating individual users/devices via a central authentication server. |
| **EAP-TLS** | Extensible Authentication Protocol using mutual TLS certificates (gold standard for enterprise Wi-Fi). |
| **WIPS** | Wireless Intrusion Prevention System; detects and locates rogue APs and RF attacks. |

---

## 6. Worked Example / Numerical
**Scenario:** Why WEP failed and why WPA2-PSK passphrase length matters.
- **WEP IV Collision:** WEP used a `24-bit` Initialization Vector (`2^24 = 16,777,216` possible values) concatenated with a static key in RC4. By the Birthday Paradox, a collision occurs after roughly `sqrt(2^24) = 4,096` packets—which on a busy Wi-Fi link takes seconds, allowing key recovery.
- **WPA2-PSK vs. WPA3-SAE:** In WPA2-PSK, an attacker capturing one 4-way handshake can test passwords *offline* on GPUs at `~500,000+` guesses/sec (PBKDF2-HMAC-SHA1, 4096 iterations). An 8-character lowercase password (`26^8 ≈ 2.09 * 10^11`) falls in days; a 20-character random passphrase (`~128 bits`) resists offline cracking, while **WPA3-SAE** forces *online* interaction per guess (rate-limited by the AP).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **WPA3-Enterprise (802.1X / EAP-TLS):**
  - *Pros:* Per-user/device revocation, mutual authentication (stops Evil Twins), no shared passphrase to leak when an employee leaves.
  - *Cons:* Requires PKI/certificate lifecycle management and RADIUS infrastructure.
- **WPA3-Personal (SAE):**
  - *Pros:* Stops offline dictionary attacks and adds forward secrecy without needing RADIUS.
  - *Cons:* Still uses one shared passphrase (if an employee leaves, you must rotate the PSK on every device); older IoT clients may lack WPA3 drivers (requiring WPA2/WPA3 transition mode, which re-exposes transition-mode downgrade considerations unless segmented).
- **Hidden SSIDs & MAC Filtering:**
  - *Pros:* Minimal clutter for casual users.
  - *Cons:* **Not a security control**—clients actively broadcast hidden SSIDs in probe requests, and MAC addresses are sent in plaintext and trivially spoofed.

---

## 8. Comparison Table

| Standard | Cipher | Auth Mechanism | Offline Cracking Resistant? | PMF (802.11w) | Status |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **WEP** | RC4 (24-bit IV) | Static shared key | No (broken in minutes) | No | Deprecated / Broken |
| **WPA (TKIP)** | RC4 + TKIP | PSK / 802.1X | No | No | Deprecated / Broken |
| **WPA2** | AES-CCMP | PSK / 802.1X | No (for weak PSK) | Optional | Legacy (use strong PSK/802.1X + PMF) |
| **WPA3** | AES-CCMP / GCMP-256 | SAE / 802.1X (192-bit suite) | Yes (SAE online-only) | Mandatory | Current Standard |

---

## 9. Real-World Usage
- **Enterprise Campuses:** Deploy **WPA3-Enterprise (EAP-TLS)** for corporate laptops, **VLAN segmentation** for guest/BYOD Wi-Fi (isolated from internal corporate subnets), and **WIPS** sensors to locate rogue APs plugged into conference-room Ethernet jacks.
- **Home & Small Office:** Use **WPA3-Personal** (with a long random passphrase) and disable **WPS (Wi-Fi Protected Setup)** PIN mode, which is historically vulnerable to brute-force attacks.
- **Zero Trust Assumption:** Even on WPA3-Enterprise, applications still enforce **TLS 1.3** end-to-end so the local wireless hop is never solely trusted.

---

## 10. Common Misconceptions
- **"Hiding our SSID and enabling MAC filtering secures our Wi-Fi."** Both SSIDs and MAC addresses are transmitted unencrypted in 802.11 headers; anyone in monitor mode can read and spoof them in seconds.
- **"WPA2-Personal is completely broken."** WPA2 with AES-CCMP and a long, high-entropy passphrase (20+ random characters) + PMF remains resistant to practical cracking, though WPA3 is strictly superior.
- **"Disabling Wi-Fi on a guest network stops Evil Twins."** An Evil Twin can broadcast your corporate SSID from a parking lot even if your internal APs are properly configured—only **802.1X with strict RADIUS server certificate validation** stops clients from trusting the Evil Twin.

---

## 11. Quick Revision
- Wi-Fi operates over shared RF space, exposing it to **eavesdropping**, **Evil Twin APs**, and **forged deauthentication**.
- **WEP** and **WPA/TKIP** are cryptographically broken; never use them.
- **WPA3-Personal (SAE)** prevents offline dictionary attacks and provides forward secrecy.
- **WPA3-Enterprise (802.1X / EAP-TLS)** provides per-user/device identity and mutual certificate validation (defeating Evil Twins).
- **PMF (802.11w)** signs management frames to prevent forged deauth DoS; **mandatory in WPA3**.
- **Hidden SSIDs, MAC filtering, and WPS PINs** do not provide meaningful security (disable WPS!).
- **1-Minute Spoken Interview Answer:** "Because Wi-Fi broadcasts over shared radio frequencies, anyone in range can sniff frames, spoof management frames like deauthentication, or set up an Evil Twin AP using the same SSID. Legacy WEP and WPA-TKIP are cryptographically broken, and WPA2-PSK is vulnerable to offline dictionary attacks if the passphrase is weak. Today's standard is WPA3: WPA3-Personal uses SAE to block offline password guessing and add forward secrecy, while WPA3-Enterprise uses 802.1X and EAP-TLS so both client and network authenticate with certificates, preventing Evil Twins. Enabling Protected Management Frames (802.11w) stops forged deauths, disabling WPS closes PIN brute-force gaps, and segmenting guest/IoT VLANs limits blast radius—while end-to-end TLS protects application traffic."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are WEP and WPA-TKIP considered insecure today?</summary>

- **Concise Answer (2–5 sentences):** WEP uses RC4 with a tiny 24-bit Initialization Vector that repeats quickly on active networks, allowing attackers to recover the key from captured packets. WPA-TKIP was a stopgap wrapper around RC4 that still suffers from key-recovery and integrity weaknesses; both are replaced by AES-CCMP/GCMP in WPA2 and WPA3.
- **Go Deeper:** In 2004, WPA2 introduced AES-CCMP, which remains cryptographically sound when paired with strong authentication.
- **Likely Follow-Up:** *Is hiding the SSID or using MAC allowlisting a good fix for WEP?* No—both SSIDs and MAC addresses are visible in plaintext 802.11 frames.
- **Common Trap:** Confusing WEP's cryptographic failure with WPA2's AES-CCMP (which is still strong).
</details>

<details>
<summary>2. [Basic] What is an Evil Twin attack, and how does 802.1X / EAP-TLS prevent it?</summary>

- **Concise Answer (2–5 sentences):** An Evil Twin is a malicious access point broadcasting the same SSID as a legitimate network to trick nearby devices into connecting so the attacker can intercept or manipulate traffic. With 802.1X/EAP-TLS, the client verifies the enterprise RADIUS server's X.509 certificate (signed by the organization's trusted CA) before completing authentication, so the Evil Twin cannot impersonate the corporate network.
- **Go Deeper:** Crucially, endpoints must be configured via MDM/GPO to **pin/validate the RADIUS server certificate** and *not* prompt users to "click Trust" on unknown certificates.
- **Likely Follow-Up:** *What happens if a user connects to an Evil Twin mimicking an open coffee-shop Wi-Fi?* End-to-end TLS 1.3 + HSTS on websites still protects web sessions, or a VPN protects all IP traffic.
- **Common Trap:** Thinking changing the SSID name stops Evil Twins—the attacker simply copies the new SSID.
</details>

<details>
<summary>3. [Intermediate] How does WPA3-Personal (SAE) improve on WPA2-Personal (PSK)?</summary>

- **Concise Answer (2–5 sentences):** WPA2-PSK's 4-way handshake allows a passive eavesdropper to capture the handshake and run billions of offline GPU password guesses per second. WPA3 replaces PSK with SAE (Simultaneous Authentication of Equals), a zero-knowledge key exchange that forces an active online interaction per guess and provides Forward Secrecy.
- **Go Deeper:** Even if the Wi-Fi passphrase is later compromised, previously captured WPA3-SAE traffic cannot be decrypted retroactively.
- **Likely Follow-Up:** *What is the risk of WPA2/WPA3 Transition Mode?* Clients that support both may be tricked into downgrading to WPA2-PSK unless transition mode is phased out.
- **Common Trap:** Assuming WPA3-Personal gives each employee a unique login—it still uses a single shared passphrase (use WPA3-Enterprise for per-user identity).
</details>

<details>
<summary>4. [Intermediate] What are Protected Management Frames (802.11w), and what attack do they mitigate?</summary>

- **Concise Answer (2–5 sentences):** In classic 802.11, management frames like deauthentication and disassociation were unauthenticated, allowing anyone in RF range to spoof a disconnect from the AP. IEEE 802.11w (PMF) adds cryptographic integrity and replay protection to these frames, causing clients to ignore forged deauths.
- **Go Deeper:** PMF is optional in WPA2 and **mandatory** in WPA3.
- **Likely Follow-Up:** *Does PMF stop all wireless DoS?* No—a physical-layer RF jammer flooding the 2.4/5/6 GHz spectrum can still disrupt radio reception, though jamming is noisy and easily localized.
- **Common Trap:** Thinking PMF encrypts the SSID beacon itself (beacons remain public so clients can discover networks).
</details>

<details>
<summary>5. [Intermediate] What is the difference between a Rogue AP and an Evil Twin?</summary>

- **Concise Answer (2–5 sentences):** A Rogue AP is any unauthorized access point physically connected to the organization's internal wired network (e.g., an employee plugging a cheap router into an office wall jack), bypassing perimeter controls. An Evil Twin is a rogue AP that specifically mimics a legitimate SSID to lure wireless clients.
- **Go Deeper:** A Rogue AP plugged into an internal LAN is dangerous even with a random SSID, because it bridges external wireless attackers directly onto the internal subnet.
- **Likely Follow-Up:** *How do you prevent Rogue APs on wired ports?* Use **802.1X** wired port authentication and **WIPS** RF monitoring.
- **Common Trap:** Using the two terms interchangeably without distinguishing wired-bridge risk vs. SSID-impersonation risk.
</details>

<details>
<summary>6. [Intermediate] Why should Wi-Fi Protected Setup (WPS) be disabled?</summary>

- **Concise Answer (2–5 sentences):** WPS's 8-digit PIN mechanism validates the first 4 digits and the next 3 digits separately (the 8th is a checksum), reducing the brute-force space from `10^8` to just `10^4 + 10^3 = 11,000` attempts—allowing rapid PIN recovery and disclosure of the Wi-Fi passphrase.
- **Go Deeper:** Even with rate-limiting lockouts, WPS introduces unnecessary attack surface on consumer and SMB routers.
- **Likely Follow-Up:** *Does disabling WPS affect normal WPA2/WPA3 clients?* Not at all; normal clients authenticate via PSK/SAE or 802.1X.
- **Common Trap:** Leaving WPS enabled on corporate branch routers by default.
</details>

<details>
<summary>7. [Advanced] Why is client-side RADIUS certificate validation critical in WPA2/WPA3-Enterprise?</summary>

- **Concise Answer (2–5 sentences):** In EAP-PEAP or EAP-TTLS, if a client fails to validate the RADIUS server's certificate against a pinned enterprise CA, an Evil Twin can present its own certificate and capture the user's inner authentication challenge/credentials. Enforcing strict server-certificate validation via MDM/GPO prevents credential capture.
- **Go Deeper:** Moving from PEAP-MSCHAPv2 (password-based inner auth) to **EAP-TLS** (mutual certificates) eliminates passwords over the air completely.
- **Likely Follow-Up:** *How do you deploy EAP-TLS at scale?* Using an internal PKI (ADCS/SCEP/ACME) integrated with MDM (Intune/Jamf) to auto-enroll device certificates.
- **Common Trap:** Deploying 802.1X with "Do not verify server certificate" checked on employee laptops.
</details>

<details>
<summary>8. [Advanced] How should an enterprise architect Wi-Fi for Corporate Laptops, BYOD/Guests, and IoT Devices?</summary>

- **Concise Answer (2–5 sentences):** Place each trust tier on a separate SSID/VLAN: Corporate laptops on **WPA3-Enterprise (EAP-TLS)** with internal access; Guest/BYOD on an isolated internet-only VLAN with client-to-client isolation; and IoT devices on a segmented VLAN with strict firewall egress rules and MAC/PSK-per-device (or IoT onboarding) since many lack 802.1X support.
- **Go Deeper:** Client isolation (blocking peer-to-peer Wi-Fi traffic on the guest AP) prevents one infected guest device from ARP-spoofing or scanning other guests.
- **Likely Follow-Up:** *Why shouldn't IoT devices share the corporate SSID?* IoT devices often run outdated OSes and lack 802.1X, making them a soft entry point into the corporate LAN.
- **Common Trap:** Putting corporate laptops and smart TVs/printers on the same flat Wi-Fi VLAN.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A small company uses WPA2-PSK with a 9-character dictionary-based passphrase, WPS enabled, and no guest network isolation. List three prioritized improvements.
- **Solution:**
  1. Disable **WPS** immediately on all access points.
  2. Upgrade to **WPA3-Personal** (or WPA3-Enterprise if RADIUS/MDM is available) with a long, high-entropy passphrase (20+ random characters) and enable **PMF (802.11w)**.
  3. Create a separate **Guest VLAN/SSID** with client isolation and no access to internal corporate subnets.

**Problem 2:** Employees report random Wi-Fi disconnects in a lobby, followed by a new pop-up asking to trust an unknown certificate for the corporate SSID. What is happening, and what two controls stop it?
- **Solution:** This is a **deauthentication + Evil Twin** attack attempting to lure clients onto a rogue AP. **Controls:** (1) Enforce **PMF (802.11w)** / WPA3 so forged deauth frames are ignored, and (2) configure managed endpoints via MDM to **strictly pin the enterprise RADIUS CA** and disallow manual user trust overrides.

---

## 14. Further Reading
- [Wi-Fi Alliance — WPA3 Security Specification Overview](https://www.wi-fi.org/discover-wi-fi/security)
- [NIST SP 800-153 — Guidelines for Securing Wireless Local Area Networks (WLANs)](https://csrc.nist.gov/pubs/sp/800/153/final)
- [IEEE 802.11w — Protected Management Frames Standard](https://standards.ieee.org/ieee/802.11w/4477/)

---
**Navigation:** [Previous: Firewalls, IDS, IPS, and SIEM](./04-firewalls-ids-ips-and-siem.md) | [Module Index](./README.md) | [Next: Virtual Private Networks (VPNs)](./06-vpns.md)
