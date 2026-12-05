# Per-User and Per-IP Limits

- **Unauthenticated endpoints (`/login`, `/signup`):** Limit by **IP + normalized email** (and subnet `/64` for IPv6) using trusted reverse-proxy `X-Forwarded-For` parsing (rightmost untrusted hop).
- **Authenticated endpoints:** Key by `userId` / `tenantId` / `apiKeyId` so shared office NAT IPs don't throttle legitimate teammates.
