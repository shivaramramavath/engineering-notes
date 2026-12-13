# CIA Triad

> **Summary:** The CIA triad—Confidentiality, Integrity, and Availability—is the foundational model for designing, evaluating, and communicating information security controls.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | Basic networking and operating systems concepts |
| **Interview Importance** | Editorial judgement: Core |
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
The **CIA triad** defines the three primary security objectives for any information system:
1. **Confidentiality:** Ensuring information is accessible only to authorised entities and protected from unauthorised disclosure (at rest, in transit, and in use).
2. **Integrity:** Ensuring information and systems remain accurate, complete, and unaltered by unauthorised or accidental modification.
3. **Availability:** Ensuring authorised users have timely, reliable access to systems and data when needed.

Modern frameworks often pair the CIA triad with **Non-Repudiation** (proof of origin/action) and **Authenticity** (verifying identity) as supporting properties.

## 2. Why It Exists
Without a shared classification model, engineering teams struggle to prioritise security controls or assess the impact of an incident. A hospital database, a public news site, and an air-traffic control system have very different security priorities:
- A hospital must protect patient privacy (**Confidentiality**) and dosage records (**Integrity**).
- A public news site cares less about confidentiality of published articles, but must prevent defacement (**Integrity**) and outages (**Availability**).
- An air-traffic control system prioritises real-time **Availability** and telemetry **Integrity** above all else.

The CIA triad gives architects, defenders, and auditors a common vocabulary to map business requirements to concrete technical controls.

## 3. Intuition & Analogy
Think of sending a sealed legal contract via a courier service:
- **Confidentiality** is the opaque, tamper-evident envelope—nobody in transit can read the contract.
- **Integrity** is the wax seal and notarised page numbers—if someone alters a single word or removes a page, the recipient immediately detects it.
- **Availability** is the courier actually delivering the envelope before the court deadline—a perfectly sealed letter that arrives a week late fails the mission.

## 4. How It Works
Every security incident violates one or more legs of the triad, and every defensive control reinforces one or more legs.

```mermaid
flowchart TD
    CIA["CIA Triad"]
    C["Confidentiality: Prevent Unauthorised Disclosure"]
    I["Integrity: Prevent Unauthorised Modification"]
    A["Availability: Ensure Timely Access"]

    CIA --> C
    CIA --> I
    CIA --> A

    C --> C1["Controls: Encryption (AES-GCM, TLS 1.3), Access Control (RBAC/ABAC), Data Masking"]
    I --> I1["Controls: Cryptographic Hashes (SHA-256), HMAC, Digital Signatures, Checksums, WORM Logs"]
    A --> A1["Controls: Redundancy, Load Balancing, Backups, Rate Limiting, DDoS Mitigation"]
```

Notice that **authentication** and **authorisation** sit underneath all three: you cannot enforce confidentiality if anyone can log in, you cannot preserve integrity if anyone can write, and you cannot guarantee availability if unauthenticated traffic exhausts resources.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Confidentiality** | Property that information is not disclosed to unauthorised individuals, entities, or processes. |
| **Integrity** | Property that data and system state have not been altered or destroyed in an unauthorised manner. |
| **Availability** | Property that systems and data are accessible and usable upon demand by an authorised entity. |
| **Non-Repudiation** | Assurance that the sender of information is provided with proof of delivery and the recipient is provided with proof of the sender's identity, so neither can deny the transaction. |
| **Authenticity** | Property that an entity or data source is genuine and can be verified as what it claims to be. |
| **AAA** | Authentication (who are you?), Authorisation (what can you do?), and Accounting/Auditing (what did you do?). |
| **Parkerian Hexad** | Donn Parker's 6-element extension adding Possession/Control, Authenticity, and Utility to CIA. |

## 6. Worked Example / Numerical
**Scenario:** An e-commerce checkout service processes 1,000 orders/minute. Evaluate how three different incidents map to CIA and quantify availability using an SLA target.

1. **Incident A:** A misconfigured cloud storage bucket exposes customer names and addresses publicly.
   - **Primary impact:** **Confidentiality** (unauthorised disclosure). Integrity and Availability of the checkout API are unaffected.
2. **Incident B:** A logic flaw allows a request to modify the `unit_price` field from `$100` to `$1` before payment capture.
   - **Primary impact:** **Integrity** (unauthorised modification of transaction data).
3. **Incident C:** A volumetric traffic flood saturates the API gateway for 45 minutes, returning HTTP `503`.
   - **Primary impact:** **Availability**.
   - **Availability Calculation (30-day month = $30 \times 24 \times 60 = 43,200$ minutes):**
     $$\text{Availability} = \frac{43,200 - 45}{43,200} = \frac{43,155}{43,200} \approx 99.8958\%$$
     If the service SLA is **99.9%** ("three nines", allowing $43.2$ minutes of downtime/month), a 45-minute outage **breaches** the SLA by $1.8$ minutes.

## 7. Advantages, Disadvantages & Trade-Offs
- **Strengths:** Simple, universal, maps cleanly to compliance frameworks (ISO/IEC 27001, NIST) and incident severity classification.
- **Limitations:** Does not explicitly capture **non-repudiation**, **privacy** (collection/consent rules even when data is confidential), or **physical possession** (e.g., an encrypted laptop is stolen—confidentiality holds, but availability and possession are lost).
- **Inherent Trade-Offs:**
  - *Security vs. Usability / Availability:* Strict multi-factor checks or aggressive rate-limiting improve confidentiality and integrity, but overly sensitive rules can lock out legitimate users (hurting availability).
  - *Confidentiality vs. Auditability:* End-to-end encryption protects confidentiality, but makes network-level inspection (DLP/IDS) harder.

## 8. Comparison Table
| Dimension | Confidentiality | Integrity | Availability |
| :--- | :--- | :--- | :--- |
| **Core Question** | Who can read this? | Can this be trusted / altered? | Can authorised users reach this now? |
| **Example Threat** | Eavesdropping, data exfiltration | Tampering, man-in-the-middle modification | DDoS, ransomware encryption, hardware failure |
| **Primary Controls** | TLS 1.3, AES-GCM, RBAC/ABAC | HMAC, digital signatures, input validation | Multi-AZ failover, backups, CDN, rate limits |
| **Failure Example** | Leaked PII database | Altered bank transfer amount | Checkout API down during peak sale |

## 9. Real-World Usage
- **NIST FIPS 199 / SP 800-53:** Categorises federal information systems as Low, Moderate, or High impact separately across Confidentiality, Integrity, and Availability.
- **Incident Triage (SOC):** Analysts tag alerts by CIA impact to determine escalation (e.g., Integrity breach on a production database triggers immediate containment and forensic snapshot).
- **Cloud Architecture:** Teams use KMS/TLS for Confidentiality, signed container images and immutable logs for Integrity, and Multi-Region active-active deployments for Availability.

## 10. Common Misconceptions
- **"Encryption guarantees integrity."** False. Basic encryption (e.g., unauthenticated AES-CBC or AES-CTR) hides plaintext (**Confidentiality**) but can still be bit-flipped by an attacker. You need **Authenticated Encryption** (AEAD, like AES-GCM or ChaCha20-Poly1305) or an HMAC to protect **Integrity**.
- **"Hashing provides confidentiality."** False. Hashing is a one-way function for **Integrity** verification (and password storage with salting/work factors); it is not encryption.
- **"Availability isn't a security concern—it's just ops/SRE."** False. Ransomware, DDoS, and resource-exhaustion bugs are direct security threats to availability.

## 11. Quick Revision
- **CIA Triad:** Confidentiality (no unauthorised reading), Integrity (no unauthorised modification), Availability (timely access for authorised users).
- **Supporting Properties:** Authenticity (genuine identity) and Non-Repudiation (undeniable proof of origin/action).
- **Confidentiality Controls:** Encryption at rest/in transit, least-privilege access control, data classification.
- **Integrity Controls:** Cryptographic hashes, HMAC, digital signatures, AEAD ciphers, ACID transactions, immutable audit logs.
- **Availability Controls:** Redundancy, tested backups, DDoS mitigation, graceful degradation, rate limiting.
- **Key Trade-Off:** Overly rigid confidentiality/integrity controls (e.g., aggressive WAF/account lockouts) can degrade availability.
- **1-Minute Spoken Interview Answer:** "The CIA triad stands for Confidentiality, Integrity, and Availability—the three core goals of information security. Confidentiality ensures only authorised parties can read data, typically enforced via encryption and access controls. Integrity ensures data and systems aren't altered without authorisation, enforced via cryptographic hashes, HMACs, digital signatures, and validation. Availability ensures authorised users can reliably access systems when needed, supported by redundancy, backups, and DDoS protection. In practice, every security control involves trade-offs among these three—for example, aggressive lockout policies protect confidentiality but can hurt availability—and modern systems also layer on authenticity and non-repudiation."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Define the CIA triad and give one concrete technical control for each pillar.</summary>

- **Concise Answer (2–5 sentences):** Confidentiality prevents unauthorised disclosure of data (e.g., TLS 1.3 in transit or AES-256-GCM at rest). Integrity prevents unauthorised or undetected modification of data (e.g., HMAC-SHA256 or digital signatures). Availability ensures authorised users can access systems reliably (e.g., multi-zone load balancing and automated DDoS mitigation).
- **Go Deeper:** Controls often reinforce multiple pillars: TLS 1.3 with AEAD ciphers protects both confidentiality and integrity in transit, while access control lists prevent unauthorised reads (confidentiality) and unauthorised writes (integrity).
- **Likely Follow-Up:** Which pillar does a SHA-256 checksum protect? *Answer:* Integrity only—anyone can compute a hash, so it does not hide data (confidentiality).
- **Common Trap:** Saying "hashing protects confidentiality" or "backups protect integrity" (backups primarily restore *availability* after loss, though immutable backups also help preserve *integrity* against ransomware).
</details>

<details>
<summary>2. [Basic] How does ransomware impact the CIA triad?</summary>

- **Concise Answer (2–5 sentences):** Ransomware primarily attacks **Availability** by encrypting victim files so the organisation cannot use them. Modern "double-extortion" ransomware also exfiltrates data before encrypting it, creating a **Confidentiality** breach, and may tamper with backups or logs, impacting **Integrity**.
- **Go Deeper:** Defenders counter the availability impact with offline/immutable backups (3-2-1-1-0 rule) and counter the confidentiality impact with data minimisation, network segmentation, and egress monitoring.
- **Likely Follow-Up:** If you have clean backups and restore them, is the incident completely resolved? *Answer:* No—if data was exfiltrated, confidentiality was still breached and regulatory notification may apply.
- **Common Trap:** Treating ransomware as purely an availability issue and ignoring data exfiltration.
</details>

<details>
<summary>3. [Basic] What is the difference between Integrity and Authenticity / Non-Repudiation?</summary>

- **Concise Answer (2–5 sentences):** Integrity means data has not been altered since it was created or sent. Authenticity verifies *who* created or sent it, and Non-Repudiation ensures the sender cannot later deny having sent it. A plain SHA-256 hash checks integrity against accidental corruption, whereas a digital signature provides integrity, authenticity, and non-repudiation.
- **Go Deeper:** Without authenticity, an attacker could replace both a message and its plain hash. Using an asymmetric private key to sign the hash binds the integrity check to a specific identity.
- **Likely Follow-Up:** Does an HMAC provide non-repudiation? *Answer:* No—because both sender and receiver share the same secret key, either party could have generated the HMAC.
- **Common Trap:** Confusing HMAC (symmetric integrity + authenticity between two parties) with digital signatures (asymmetric non-repudiation verifiable by third parties).
</details>

<details>
<summary>4. [Intermediate] Give an example where improving Confidentiality directly harms Availability or Integrity.</summary>

- **Concise Answer (2–5 sentences):** Strict account-lockout rules (e.g., locking an account for 24 hours after 3 failed logins) protect confidentiality against brute-force guessing, but an attacker can intentionally trigger lockouts for known usernames, causing a denial-of-service (**Availability** impact). Similarly, encrypting all internal service traffic without TLS inspection can blind an IDS, delaying detection of tampered payloads.
- **Go Deeper:** Modern authentication systems mitigate the lockout DoS trade-off by using exponential backoff, CAPTCHAs/risk-based challenges, or per-IP rate limiting rather than hard account locks.
- **Likely Follow-Up:** How does NIST SP 800-63B recommend handling failed login attempts? *Answer:* Rate-limiting consecutive failed attempts (e.g., throttling/backoff) rather than permanent lockouts that enable DoS.
- **Common Trap:** Assuming security controls only ever have positive effects on all three CIA pillars simultaneously.
</details>

<details>
<summary>5. [Intermediate] A web application serves static public documentation over HTTP (not HTTPS). Which CIA pillars are at risk?</summary>

- **Concise Answer (2–5 sentences):** Even though the documentation is public (so **Confidentiality** of the content itself is not a concern), serving over plain HTTP puts **Integrity** at risk because an on-path attacker can inject malicious scripts or alter download links in transit. It also harms **Availability** if an attacker injects redirects or breaks page rendering, and leaks user browsing metadata.
- **Go Deeper:** This is why HTTPS is mandatory even for public static sites—TLS guarantees server authenticity and transport integrity, preventing tampering by ISPs, captive portals, or rogue Wi-Fi operators.
- **Likely Follow-Up:** Does HTTPS protect against a compromised origin server? *Answer:* No—TLS only protects data in transit between client and server, not data at rest on a compromised server.
- **Common Trap:** Saying "public data doesn't need HTTPS because confidentiality doesn't matter."
</details>

<details>
<summary>6. [Intermediate] How do you classify a SQL Injection vulnerability using the CIA triad?</summary>

- **Concise Answer (2–5 sentences):** SQL Injection can violate all three pillars depending on the query and database permissions. `SELECT` injection leaks restricted rows (**Confidentiality**), `UPDATE`/`INSERT` injection alters records (**Integrity**), and `DROP TABLE` or heavy `SLEEP()` queries cause outages (**Availability**).
- **Go Deeper:** Enforcing least privilege on the database user (e.g., read-only role for reporting) limits integrity/availability blast radius, while parameterised queries (prepared statements) eliminate the injection vector itself.
- **Likely Follow-Up:** Which OWASP Top 10:2025 category covers SQL Injection? *Answer:* `A05:2025` Injection.
- **Common Trap:** Claiming SQLi is only a confidentiality (data leak) issue.
</details>

<details>
<summary>7. [Advanced] Explain why the Parkerian Hexad was proposed and what gaps in the CIA triad it addresses.</summary>

- **Concise Answer (2–5 sentences):** Donn Parker proposed the Parkerian Hexad (Confidentiality, Possession/Control, Integrity, Authenticity, Availability, Utility) because the CIA triad struggles with scenarios like stolen encrypted media or corrupted-but-readable data. For example, if a thief steals an encrypted laptop, confidentiality is intact, but **Possession/Control** is lost; if you lose the decryption key, the data is intact and available on disk, but **Utility** is zero.
- **Go Deeper:** While the Parkerian Hexad is more granular for forensic and legal analysis, the CIA triad remains the standard shorthand in engineering and compliance (e.g., ISO 27001, NIST FIPS 199).
- **Likely Follow-Up:** How does "Utility" differ from "Availability"? *Answer:* Availability means you can access the bits; Utility means the bits are in a usable form (e.g., not encrypted with a lost key or in an unreadable proprietary format).
- **Common Trap:** Treating Parkerian Hexad as a replacement for CIA in standard interviews rather than a complementary refinement.
</details>

<details>
<summary>8. [Advanced] In a distributed microservices system, how does the CAP theorem interact with the CIA triad?</summary>

- **Concise Answer (2–5 sentences):** During a network partition, the CAP theorem forces a choice between **Consistency** (all nodes see the same latest write) and **Availability** (every request receives a non-error response). Choosing AP preserves CIA **Availability** at the cost of temporary data staleness (a bounded **Integrity/Consistency** trade-off), whereas choosing CP preserves strict **Integrity** by rejecting writes/reads on the minority partition (reducing **Availability**).
- **Go Deeper:** Financial ledgers typically choose CP (preventing double-spends/integrity loss), while product catalogues or social feeds choose AP with eventual consistency.
- **Likely Follow-Up:** Is CAP "Consistency" identical to CIA "Integrity"? *Answer:* No—CAP consistency is linearizability across replicas under network partitions, whereas CIA integrity covers unauthorised tampering as well as correctness.
- **Common Trap:** Equating CAP consistency directly with security integrity without noting the adversarial vs. fault-tolerance distinction.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each event by the primary CIA pillar(s) affected and name one preventative control:
1. An attacker modifies a container image in a registry before deployment.
2. A developer accidentally commits an API secret to a public Git repository.
3. A misconfigured autoscaler fails to scale out during a traffic spike, causing timeouts.

<details>
<summary>Solution</summary>

1. **Integrity** (supply-chain tampering). *Control:* Image signing and verification (e.g., Sigstore/Cosign) plus least-privilege registry push permissions.
2. **Confidentiality** (secret exposure). *Control:* Pre-commit secret scanning, CI/CD secret detection, and short-lived OIDC/IAM credentials instead of static keys.
3. **Availability** (service outage). *Control:* Load testing, proper autoscaling policies, circuit breakers, and rate limiting.
</details>

**Problem 2:** A SaaS platform promises **99.95%** monthly availability in a 30-day month ($43,200$ minutes). During the month, it suffers one 12-minute outage due to a failed TLS certificate renewal and one 15-minute outage due to a DDoS event. Did it meet its SLA?

<details>
<summary>Solution</summary>

- Allowed downtime for $99.95\%$: $43,200 \times (1 - 0.9995) = 43,200 \times 0.0005 = 21.6\text{ minutes}$.
- Actual downtime: $12 + 15 = 27\text{ minutes}$.
- Actual availability: $\frac{43,200 - 27}{43,200} = 99.9375\%$.
- **Result:** No, it breached the SLA by $5.4$ minutes.
</details>

## 14. Further Reading
- [NIST FIPS 199: Standards for Security Categorization of Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/199/final)
- [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/cyberframework)
- [ISO/IEC 27000 Information Security Management Systems Overview](https://www.iso.org/standard/73906.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Threats, Vulnerabilities, and Risk](./01-threats-vulnerabilities-and-risk.md)
