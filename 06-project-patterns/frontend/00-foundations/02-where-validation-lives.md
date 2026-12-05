# Where Validation Lives

- **Client Validation (UX):** Instant inline feedback (email format, required fields, min length) before hitting the network.
- **Server Validation (Security & Integrity):** Authoritative schema + business-rule + DB constraint checks; maps failures to RFC 9457 Problem Details field errors (`400`/`422`) rendered back onto the matching form inputs.
