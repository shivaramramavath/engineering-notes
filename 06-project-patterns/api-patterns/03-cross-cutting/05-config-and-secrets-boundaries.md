# Config and Secrets Boundaries

> **Intent:** Validate all configuration and secrets at startup (**fail fast** if a required secret or URL is missing or malformed) behind a typed/frozen `Config` interface; never scatter `process.env` lookups across domain services.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Area** | Backend / Reliability & Security |
| **Prerequisites** | [Module Overview](./README.md) |
| **Datastores** | Environment Variables, Secrets Manager / Vault |
| **Estimated Time** | 15–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem
A deployment succeeds, health checks pass, and the API serves traffic for three hours—until the first customer clicks "Checkout" and the server crashes because `STRIPE_WEBHOOK_SECRET` was misspelled in the production environment. Scattering `process.env.FOO` across dozens of domain files delays missing-config failures until runtime, hides which variables a service actually needs, makes unit testing painful, and risks accidentally serializing or logging raw secrets when dumping config objects.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Scattered process.env lookups + silent undefined fallback
export async function signJwtNaive(payload) {
  // 1. If JWT_SECRET is missing, signs with `undefined` or crashes only at login time!
  // 2. Hardcoded fallback secret in production is a critical vulnerability.
  const secret = process.env.JWT_SECRET || 'dev-secret-123';
  return jwt.sign(payload, secret);
}

export async function connectBillingNaive() {
  // Missing BILLING_TIMEOUT_MS becomes NaN!
  const timeout = Number(process.env.BILLING_TIMEOUT_MS);
  return createClient({ url: process.env.BILLING_URL, timeout });
}
```
**Why the naive approach breaks:**
- **Delayed failure:** Missing `BILLING_URL` or `STRIPE_KEY` is only discovered when that specific code path runs in production.
- **Dangerous fallbacks:** `|| 'dev-secret-123'` allows a misconfigured production container to boot and sign tokens with a publicly known key.
- **Type bugs:** `process.env` values are always strings (or `undefined`). `Number('5000ms')` yields `NaN`, and `Boolean('false')` evaluates to `true`!
- **Untestable coupling:** Tests must mutate global `process.env` and remember to restore it between test cases.

## 3. Forces and Constraints
- **Fail Fast at Boot:** Parse, coerce, and validate all required environment variables before opening the HTTP port or accepting queue jobs.
- **Explicit Boundary:** Only the composition root (`src/config/loadConfig.js`) reads `process.env`. Domain services receive only the narrow config slice they need (e.g., `{ jwtSecret, tokenTtlSec }`).
- **Immutability & Redaction:** Deep-freeze the resulting `Config` object and keep secrets out of logs and error messages (only report *which* key failed validation, never its value).

## 4. The Pattern
Centralize environment parsing in a single `loadConfig(env)` module executed at startup. Validate types, URLs, numeric bounds, and required secrets; crash immediately with a clear list of missing/invalid keys if validation fails; then pass explicit, frozen config slices into services.

```mermaid
flowchart TD
    Boot["Process Startup"] --> Load["loadConfig(process.env)"]
    Load --> Validate{"All required keys valid?"}
    Validate -->|No| Crash["Log missing/invalid key names ONLY -> process.exit(1)"]
    Validate -->|Yes| Freeze["Deep-freeze Config object"]
    Freeze --> Inject["Inject narrow config slices into Services"]
    Inject --> Listen["Start HTTP Server / Workers"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
function loadConfig(env):
  errors = []
  port = parseIntInRange(env["PORT"] ?? "3000", 1, 65535, errors)
  dbUrl = requireValidUrl(env["DATABASE_URL"], ["postgres:", "postgresql:"], errors)
  jwtSecret = requireMinLength(env["JWT_SECRET"], 32, errors)
  redisUrl = requireValidUrl(env["REDIS_URL"], ["redis:", "rediss:"], errors)

  if errors is not empty:
    throw ConfigValidationError("Invalid startup config: " + join(errors, ", "))

  return deepFreeze({
    server: { port },
    db: { url: dbUrl },
    auth: { jwtSecret },
    redis: { url: redisUrl }
  })
```

### Clean JavaScript Implementation
```js
function requireString(env, key, errors, { minLength = 1 } = {}) {
  const val = env[key];
  if (typeof val !== 'string' || val.trim().length < minLength) {
    errors.push(`${key} (required string, minLength=${minLength})`);
    return null;
  }
  return val.trim();
}

function requireUrl(env, key, allowedProtocols, errors) {
  const raw = requireString(env, key, errors);
  if (!raw) return null;
  try {
    const parsed = new URL(raw);
    if (!allowedProtocols.includes(parsed.protocol)) {
      errors.push(`${key} (protocol must be one of ${allowedProtocols.join(', ')})`);
      return null;
    }
    return raw;
  } catch {
    errors.push(`${key} (must be a valid URL)`);
    return null;
  }
}

function parseIntBounded(env, key, defaultVal, min, max, errors) {
  const raw = env[key];
  if (raw === undefined || raw === '') return defaultVal;
  const num = Number(raw);
  if (!Number.isInteger(num) || num < min || num > max) {
    errors.push(`${key} (must be integer between ${min} and ${max})`);
    return defaultVal;
  }
  return num;
}

function deepFreeze(obj) {
  if (obj && typeof obj === 'object') {
    Object.freeze(obj);
    for (const val of Object.values(obj)) {
      deepFreeze(val);
    }
  }
  return obj;
}

export function loadConfig(env = process.env) {
  const errors = [];

  const config = {
    nodeEnv: env.NODE_ENV ?? 'development',
    port: parseIntBounded(env, 'PORT', 3000, 1, 65535, errors),
    database: {
      url: requireUrl(env, 'DATABASE_URL', ['postgres:', 'postgresql:'], errors),
      queryTimeoutMs: parseIntBounded(env, 'DB_QUERY_TIMEOUT_MS', 5000, 100, 60000, errors),
    },
    auth: {
      jwtSecret: requireString(env, 'JWT_SECRET', errors, { minLength: 32 }),
    },
    billing: {
      webhookSecret: requireString(env, 'STRIPE_WEBHOOK_SECRET', errors, { minLength: 16 }),
    },
  };

  if (errors.length > 0) {
    // Report ONLY key names and constraints — never print env values!
    throw new Error(`Startup configuration failed:\n - ${errors.join('\n - ')}`);
  }

  return deepFreeze(config);
}

// Composition root usage:
// const config = loadConfig(process.env);
// const authService = createAuthService({ jwtSecret: config.auth.jwtSecret });
```

### Step-by-Step Explanation
1. **Explicit Validators (`requireString`, `requireUrl`, `parseIntBounded`):** Enforce presence, minimum secret length (e.g., 32 chars for `JWT_SECRET`), URL protocol (`postgres:`/`postgresql:`), and integer bounds (`PORT` 1–65535).
2. **Collect All Errors:** Instead of crashing on the first missing key, `loadConfig` collects all invalid keys so an engineer fixes all missing env vars in one deploy cycle.
3. **Secret-Safe Error Output:** The thrown error lists only key names and expected constraints—never the raw values of `env[key]`.
4. **`deepFreeze(config)`:** Guarantees no module can mutate configuration at runtime.
5. **Narrow Injection:** Services receive `{ jwtSecret: config.auth.jwtSecret }`, never the entire `config` object or `process.env`.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Runtime as Container / Node.js
    participant Loader as loadConfig(env)
    participant Services as Domain Services
    participant HTTP as HTTP Server

    Runtime->>Loader: Boot process (process.env)
    alt Missing or invalid secret/URL
        Loader-->>Runtime: Throw Error("Startup configuration failed: JWT_SECRET...")
        Runtime->>Runtime: Exit code 1 (before listening / failing health check)
    else All config valid
        Loader-->>Runtime: Frozen Config object
        Runtime->>Services: Inject narrow config slices
        Runtime->>HTTP: app.listen(config.port)
    end
```

## 7. Data Model & Constraints Required
```text
Required Startup Contract (Example):
- PORT                  : integer [1..65535], default 3000
- DATABASE_URL          : valid URL with protocol postgres: or postgresql:
- DB_QUERY_TIMEOUT_MS   : integer [100..60000], default 5000
- JWT_SECRET            : string, minLength 32 (no default in prod)
- STRIPE_WEBHOOK_SECRET : string, minLength 16 (no default in prod)
```

## 8. Trace Tables (Naive vs Fixed)

| Step | Naive (`process.env` scattered) | Fixed (`loadConfig` boundary) |
| :--- | :--- | :--- |
| 1 | Container boots with missing `JWT_SECRET`. | Container boots; `loadConfig(process.env)` runs first. |
| 2 | Health check `/health` returns `200 OK`; deploy marked healthy. | `loadConfig` detects missing `JWT_SECRET` and throws immediately. |
| 3 | 2 hours later, first user logs in -> signs JWT with `'dev-secret-123'` or crashes. | Container exits with code 1; orchestrator halts rollout and keeps old healthy pods. |

## 9. Round Trips, Locks & Consistency Level
- **Round Trips:** Zero per-request overhead; `loadConfig` runs once at process startup.
- **Locks:** None; the frozen config object is read-only across all requests.
- **Consistency Level:** Immutable per-process snapshot. For zero-downtime secret rotation, support dual-key verification (e.g., `JWT_SECRETS=new,old`) or reload via Secrets Manager hook on a controlled boundary.

## 10. Failure Modes & Edge Cases
- **Boolean String Trap:** In JavaScript, `Boolean("false")` is `true`. Always parse booleans explicitly: `val === 'true' ? true : val === 'false' ? false : error`.
- **Optional vs Required by Environment:** Local dev may not use TLS Redis (`redis:` vs `rediss:`); encode environment-specific rules explicitly rather than silently falling back to insecure defaults in production.
- **Monorepo / CLI Scripts:** Migration scripts or workers should import only the config slice they need (e.g., `loadDbConfig`) so a DB migration doesn't fail because `STRIPE_WEBHOOK_SECRET` isn't set in the migration job.

## 11. Security & Privacy Notes
- **Never Log Secrets:** Never `console.log(config)` at startup. If you log startup config for debugging, log a redacted summary (`{ port: 3000, jwtSecretSet: true }`).
- **Never Bake Secrets into Client Bundles:** In frontend builds (Vite/Next.js), only explicitly prefixed public variables (`NEXT_PUBLIC_*` / `VITE_*`) may enter the browser bundle; server secrets must stay strictly behind the API boundary.
- **No Hardcoded Production Fallbacks:** Never write `process.env.SECRET || 'fallback'` for cryptographic keys.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Validate connection strings and pool/timeout bounds at startup before running migrations or serving traffic.
- **Redis:** Validate `redis://` or `rediss://` URL and key prefix at startup.
- **Secrets Managers (AWS Secrets Manager, GCP Secret Manager, Vault):** Fetch secrets into memory during the async bootstrap step *before* calling `loadConfig(mergedEnv)`, keeping the exact same `Config` interface.
- **Client State:** Client apps should validate public runtime config (e.g., `apiBaseUrl`) at app mount and render a clear error boundary if misconfigured.

## 13. Test Checklist
- [ ] Verify `loadConfig({})` throws an error listing all missing required keys (`DATABASE_URL`, `JWT_SECRET`, `STRIPE_WEBHOOK_SECRET`).
- [ ] Verify `loadConfig` rejects `JWT_SECRET` shorter than 32 characters without including the secret value in the error message.
- [ ] Verify `loadConfig` rejects `PORT=99999` or `PORT=abc`.
- [ ] Verify mutating `config.auth.jwtSecret = 'x'` throws a `TypeError` in strict mode because the object is frozen.
- [ ] Verify domain services accept `{ jwtSecret }` directly in tests without touching `process.env`.

## 14. When NOT to Use It
- **Dynamic per-tenant settings or runtime rollout percentages** — those belong in a database or [Feature Flags](./03-feature-flags.md) store, not static startup environment config.

## 15. Related Patterns
- [Feature Flags](./03-feature-flags.md)
- [Safe Defaults for Limits](./06-safe-defaults-for-limits.md)
- [Layers and Interfaces](../00-foundations/00-layers-and-interfaces.md)

## 16. Interview Questions
1. **Why is failing fast at startup better than lazily reading `process.env` inside request handlers?**
   <details><summary>Answer</summary>If a required secret or URL is missing, failing at startup prevents the container from passing health checks and receiving production traffic. Lazy reading lets a broken deployment go live and fail hours later on specific user paths—or worse, fall back to `undefined` or a weak default.</details>
2. **Why should `loadConfig` report only the key name on validation failure, not the value?**
   <details><summary>Answer</summary>Startup crash logs are often shipped to centralized log aggregators or CI output. Printing a partially invalid secret (e.g., a 20-char API key that failed a 32-char check) would leak that secret into logs.</details>
3. **Why pass narrow config slices (`{ jwtSecret }`) to services instead of importing `config` globally?**
   <details><summary>Answer</summary>Explicit dependency injection makes each service's configuration requirements visible in its constructor and lets unit tests pass mock values directly without mutating global `process.env`.</details>

## 17. Exercises
1. Add an explicit `parseBoolean(env, key, defaultVal, errors)` helper to `loadConfig` that accepts only `'true'`/`'false'` (case-insensitive) and rejects `'yes'` or `'1'` if strict.
2. Write a `redactConfigForLog(config)` helper that outputs `{ port, database: { queryTimeoutMs }, auth: { jwtSecret: '[REDACTED]' } }`.

## 18. Summary
- Validate all environment variables, URLs, numeric bounds, and secrets once at startup (**fail fast**).
- Freeze the resulting `Config` object and inject narrow slices into domain services.
- Never scatter `process.env` lookups across domain logic, never use hardcoded secret fallbacks, and never log secret values.

## 19. Further Reading
- [The Twelve-Factor App — III. Config](https://12factor.net/config)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---
**Navigation:** [Previous: Request Context and Correlation IDs](./04-request-context-and-correlation-ids.md) | [Section Index](./README.md) | [Next: Safe Defaults for Limits](./06-safe-defaults-for-limits.md)
