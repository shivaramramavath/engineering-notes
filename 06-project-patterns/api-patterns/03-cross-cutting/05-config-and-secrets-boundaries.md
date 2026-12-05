# Config and Secrets Boundaries

- Validate all config at startup (**fail fast** if a required secret/URL is missing) behind a `Config` interface; never scatter `env` lookups across domain services.
