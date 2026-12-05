# Versioning and Compatibility

- **Prefer additive evolution** (add optional fields; never rename/remove or change field types in place).
- When a breaking change is unavoidable, introduce `/v2/...`, emit `Deprecation: true` + `Sunset: <date>` headers on `/v1/...`, and follow Tolerant Reader on clients.
