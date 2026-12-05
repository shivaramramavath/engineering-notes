# Auth Module 02: Passwords

Password hashing, policy, single-statement race-free signup, single-query login with lockout fields, constant-time/uniform responses, and reset flows.

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Hashing with Argon2id](./00-hashing-argon2id.md) | Memory-hard hashing & OWASP parameters |
| 01 | [Password Policy](./01-password-policy.md) | Length, breached-password checks, no arbitrary rules |
| 02 | [Register & Login](./02-register-and-login.md) | End-to-end password registration & login |
| 03 | [Password Change & Reset](./03-password-change-and-reset.md) | Safe reset & session invalidation |
| 04 | [Single-Statement Signup (Check & Create)](./04-single-statement-signup-check-and-create.md) | One-DB-hit `ON CONFLICT DO NOTHING RETURNING` |
| 05 | [Login in One Query with Lockout Fields](./05-login-in-one-query-with-lockout-fields.md) | Fetching hash + lockout state in 1 round trip |
| 06 | [Constant-Time & Uniform Responses](./06-constant-time-and-uniform-responses.md) | Preventing user-enumeration & timing leaks |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [01 Fundamentals](../01-fundamentals/README.md) | [Auth Track](../README.md) | [03 Tokens](../03-tokens/README.md) |
