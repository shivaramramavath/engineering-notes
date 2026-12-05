# API Keys and Quotas

- Issue `<prefix>_<keyId>_<secret>`, store `SHA-256(secret)`, enforce scopes and per-key Redis rate limits (`429` + `Retry-After`) and monthly quota floors.
- See [API Keys & S2S Auth](../../auth/10-advanced-flows/01-api-keys-and-service-to-service-auth.md).
