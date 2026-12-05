# Auth Module 04: Sessions

Server-side sessions, Redis and cookie session patterns, multi-device management, logout/revocation, CSRF protection, and JWT vs Sessions trade-offs.

| # | Note | Focus |
| :---: | :--- | :--- |
| 00 | [Session Basics](./00-session-basics.md) | Stateful session lifecycle & rotation on login |
| 01 | [Redis Sessions](./01-redis-sessions.md) | TTL, sliding expiration & per-user session sets |
| 02 | [Cookie Sessions](./02-cookie-sessions.md) | `HttpOnly`, `Secure`, `SameSite`, `__Host-` prefix |
| 03 | [Multi-Device Sessions](./03-multi-device.md) | Listing & revoking individual devices |
| 04 | [Logout & Revocation](./04-logout-and-revocation.md) | Single-session vs logout-everywhere |
| 05 | [CSRF Protection](./05-csrf.md) | Origin checks, `SameSite`, synchronizer tokens |
| 06 | [JWT vs Sessions](./06-jwt-vs-sessions.md) | Choosing stateless vs stateful auth |

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [03 Tokens](../03-tokens/README.md) | [Auth Track](../README.md) | [05 MFA](../05-mfa/README.md) |
