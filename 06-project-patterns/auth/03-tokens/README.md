# Auth Module 03: Tokens

Cryptographic random tokens, token hashing, JWTs vs opaque tokens, atomic one-time token consumption, and atomic refresh token rotation.

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Secure Random Tokens](./00-secure-random-tokens.md) | CSPRNG entropy & encoding |
| 01 | [Token Hashing](./01-token-hashing.md) | Storing SHA-256 digests instead of raw secrets |
| 02 | [JWT Access Tokens](./02-jwt-access-tokens.md) | Claims, short TTLs, `alg` safety, revocation limits |
| 03 | [Opaque Tokens](./03-opaque-tokens.md) | Store-backed revocable tokens |
| 04 | [Refresh Token Rotation](./04-refresh-token-rotation.md) | Rotating tokens & reuse detection |
| 05 | [Atomic Rotation (Redis Concept)](./05-atomic-rotation-lua.md) | Why single-threaded atomic compare-and-swap matters |
| 06 | [Token Storage](./06-token-storage.md) | HttpOnly cookies vs memory vs browser storage |
| 07 | [JWT Algorithms & Keys](./07-jwt-algorithms-and-keys.md) | EdDSA/ES256/RS256 & JWKS key rotation |
| 08 | [Email Verification Tokens](./08-email-verification-tokens.md) | Single-use verification flow |
| 09 | [Reset Tokens](./09-reset-tokens.md) | Single-use password reset flow |
| 10 | [Atomic One-Time Token Consumption](./10-atomic-one-time-token-consumption.md) | `DELETE ... RETURNING` / `UPDATE ... RETURNING` |
| 11 | [Atomic Refresh Rotation as Compare-and-Swap](./11-atomic-refresh-rotation-as-compare-and-swap.md) | SQL & Redis CAS rotation without races |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [02 Passwords](../02-passwords/README.md) | [Auth Track](../README.md) | [04 Sessions](../04-sessions/README.md) |
