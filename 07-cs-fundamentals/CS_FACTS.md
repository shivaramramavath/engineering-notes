# CS Fundamentals Verified Baseline Facts (`CS_FACTS.md`)

> **Verified:** December 2026 | **Source Policy:** Authoritative RFCs, NIST, OWASP, PostgreSQL/MySQL docs, Linux man-pages only.

---

## 1. Networking & Transport Standards (IETF RFCs)
- **TCP:** **RFC 9293** (Transmission Control Protocol; obsoletes RFC 793).
- **TLS 1.3:** **RFC 8446** (1-RTT standard handshake, optional 0-RTT early data with replay caveats; drops static RSA key exchange and CBC/RC4/SHA-1).
- **QUIC:** **RFC 9000** (UDP-based multiplexed encrypted transport eliminating transport-level head-of-line blocking).
- **HTTP Semantics:** **RFC 9110** (defines methods, status codes, headers, caching semantics across HTTP/1.1, HTTP/2, HTTP/3; obsoletes RFC 7230–7235 semantics).
- **HTTP/2:** **RFC 9113** (binary framing over single TCP connection, multiplexing, HPACK; obsoletes RFC 7540).
- **HTTP/3:** **RFC 9114** (HTTP semantics over QUIC + QPACK header compression).
- **DNS:** **RFC 1034 / RFC 1035** (domain names, resource records, hierarchical resolution).
- **BGP-4:** **RFC 4271** (path-vector exterior gateway routing).

## 2. Cyber Security Standards (OWASP & NIST)
- **OWASP Top 10:2025** (`owasp.org`):
  1. `A01:2025` Broken Access Control (SSRF merged in)
  2. `A02:2025` Security Misconfiguration
  3. `A03:2025` Software Supply Chain Failures
  4. `A04:2025` Cryptographic Failures
  5. `A05:2025` Injection
  6. `A06:2025` Insecure Design
  7. `A07:2025` Authentication Failures
  8. `A08:2025` Software or Data Integrity Failures
  9. `A09:2025` Security Logging and Alerting Failures
  10. `A10:2025` Mishandling of Exceptional Conditions
- **NIST CSF 2.0:** Adds **Govern (GV)** alongside Identify, Protect, Detect, Respond, Recover.
- **NIST SP 800-61 Rev. 3 (April 2025):** Maps incident response onto NIST CSF 2.0 functions/subcategories.
- **NIST SP 800-63B Rev. 4 (July 2025):** Minimum 15 chars for single-factor passwords (8 chars with MFA), >=64-char max support with spaces/Unicode, forbids forced periodic rotation and arbitrary composition rules, mandates breached/common password blocklists.
- **NIST Post-Quantum Cryptography (PQC) Standards & IR 8547:**
  - **FIPS 203 (ML-KEM):** Key encapsulation (replaces RSA/ECDH key exchange). ML-KEM-768 default: 1,184 B public key, 1,088 B ciphertext.
  - **FIPS 204 (ML-DSA):** Digital signatures (replaces RSA/ECDSA). ML-DSA-65 default: 1,952 B public key, 3,309 B signature.
  - **FIPS 205 (SLH-DSA):** Stateless hash-based signatures (`SHA2`/`SHAKE`).
  - **NIST IR 8547:** Classical public-key algorithms (RSA/ECC) designated for deprecation after 2030 and disallowance after 2035.

## 3. Databases (PostgreSQL & MySQL InnoDB)
- **PostgreSQL:** Default isolation level = **Read Committed** (fresh MVCC snapshot per SQL statement). `Read Uncommitted` behaves as `Read Committed`. `Serializable` uses Serializable Snapshot Isolation (SSI).
- **MySQL (InnoDB):** Default isolation level = **Repeatable Read** (MVCC snapshot at first consistent read of transaction; Next-Key Locking = record lock + gap lock prevents phantom reads for locking reads).
