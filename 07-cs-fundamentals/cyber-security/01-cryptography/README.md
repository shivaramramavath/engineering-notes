# Module 01: Cryptography (`01-cryptography/`)

> **Scope:** Defensive and educational coverage of modern cryptography—from symmetric AEAD ciphers, RSA/ECC, and ECDHE forward secrecy to cryptographic hashing, HMAC, digital signatures, PKI, password storage (Argon2id & NIST SP 800-63B Rev. 4), CSPRNGs, OWASP `A04:2025` cryptographic failures, and NIST Post-Quantum Cryptography (FIPS 203/204/205 & IR 8547).

## Prerequisites
- [Module 00: Security Foundations](../00-foundations/README.md)

## Contents
| # | Topic | Key Concepts | Level | Status |
| :-: | :--- | :--- | :---: | :---: |
| 00 | [Symmetric Encryption & Modes](./00-symmetric-encryption-and-modes.md) | AES-GCM, ChaCha20-Poly1305, AEAD, why ECB leaks, nonce reuse | Beginner | Complete |
| 01 | [Asymmetric Encryption: RSA & ECC](./01-asymmetric-encryption-rsa-and-ecc.md) | RSA-OAEP, ECC (P-256 / Curve25519), key-size equivalence, hybrid encryption | Intermediate | Complete |
| 02 | [Key Exchange & Forward Secrecy](./02-key-exchange.md) | DH, ECDH, ECDHE, Forward Secrecy, MitM defense, TLS 1.3 (RFC 8446) | Intermediate | Complete |
| 03 | [Cryptographic Hashing & Integrity](./03-hashing-and-integrity.md) | SHA-256, SHA-3, collision resistance, birthday bound, hashing != encryption | Beginner | Complete |
| 04 | [MAC and HMAC](./04-mac-and-hmac.md) | HMAC construction, length-extension defense, constant-time comparison | Intermediate | Complete |
| 05 | [Digital Signatures](./05-digital-signatures.md) | Hash-then-Sign, RSA-PSS, ECDSA nonce hazard, Ed25519, non-repudiation | Intermediate | Complete |
| 06 | [PKI and Digital Certificates](./06-pki-and-certificates.md) | X.509, Root/Intermediate CAs, SAN, OCSP Stapling, Certificate Transparency, ACME | Intermediate | Complete |
| 07 | [Password Storage & KDFs](./07-password-storage.md) | Argon2id, bcrypt, scrypt, salts & peppers, NIST SP 800-63B Rev. 4 | Intermediate | Complete |
| 08 | [Randomness: TRNG, PRNG, and CSPRNG](./08-randomness.md) | Hardware entropy, predictable PRNGs vs CSPRNGs, `getrandom()`, modulo bias | Beginner | Complete |
| 09 | [Cryptographic Failures (OWASP A04:2025)](./09-cryptographic-failures-concepts.md) | OWASP Top 10:2025 `A04:2025`, weak modes, hardcoded secrets, side-channels | Intermediate | Complete |
| 10 | [Post-Quantum Cryptography Overview](./10-post-quantum-overview.md) | Shor vs Grover, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), NIST IR 8547 | Advanced | Complete |

## Learning Outcomes
After completing this module, you will be able to:
1. Select appropriate modern primitives for confidentiality, integrity, authentication, and non-repudiation (AEAD, ECDHE, HMAC-SHA256, Ed25519/RSA-PSS).
2. Explain clearly why **hashing $\neq$ encryption $\neq$ encoding**, and why **Argon2id** + per-user salts are required for passwords under **NIST SP 800-63B Rev. 4**.
3. Diagnose and remediate common **OWASP `A04:2025`** cryptographic failures (ECB mode, nonce reuse, weak PRNGs, disabled TLS verification).
4. Describe the **NIST Post-Quantum Cryptography** standards (**FIPS 203 ML-KEM**, **FIPS 204 ML-DSA**, **FIPS 205 SLH-DSA**) and the **NIST IR 8547** 2030/2035 migration timeline.

---
**Next Module:** [Module 02: Identity and Access Management](../02-identity-and-access/README.md)
