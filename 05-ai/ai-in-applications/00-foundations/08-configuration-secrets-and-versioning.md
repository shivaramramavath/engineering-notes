# Configuration, Secrets & Versioning (`08-configuration-secrets-and-versioning.md`)

> Fail-fast environment validation with Pydantic and Zod, secret redaction, and pinning **model**, **prompt**, **index**, and **schema** versions to prevent silent cache poisoning and serving skew.

| Metadata | Value |
| :--- | :--- |
| **Module** | `00-foundations` |
| **Level** | Foundational / Production |
| **Tools Involved** | Pydantic v2 (`BaseSettings` / `SecretStr`), Zod v4, `.env.example`, Redis versioned keys, OTel `gen_ai.*` |
| **Prerequisites** | [06-project-layout-fastapi.md](./06-project-layout-fastapi.md), [07-project-layout-nestjs-and-nextjs.md](./07-project-layout-nestjs-and-nextjs.md) |
| **Status** | Complete (Pydantic + Zod validation & versioned key tests verified in scratch) |

---

## Table of Contents
1. [Why Config & Version Pinning Are First-Class AI Concerns](#1-why-config--version-pinning-are-first-class-ai-concerns)
2. [Canonical `.env.example` (Defined Once Here)](#2-canonical-envexample-defined-once-here)
3. [Architecture: Config & Version Propagation](#3-architecture-config--version-propagation)
4. [The Four Pins: Model, Prompt, Index, Schema](#4-the-four-pins-model-prompt-index-schema)
5. [Python Implementation (Pydantic v2 + `SecretStr`)](#5-python-implementation-pydantic-v2--secretstr)
6. [TypeScript Implementation (Zod Env Schema)](#6-typescript-implementation-zod-env-schema)
7. [Failure Modes, Retries & Guardrails](#7-failure-modes-retries--guardrails)
8. [Test Plan & Contract Verification](#8-test-plan--contract-verification)
9. [Observability, Caching & Cost Control](#9-observability-caching--cost-control)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. Why Config & Version Pinning Are First-Class AI Concerns

In traditional CRUD apps, a deploy changes code while the database schema stays backward-compatible. In AI applications, **four independent artifacts** evolve on different schedules—models, prompts, vector indexes, and structured output schemas. Using mutable aliases (`latest`) or hard-coded model IDs causes:
- **Silent cache poisoning:** A prompt edit (`v1.1` → `v1.2`) returns stale `v1.1` answers from Redis.
- **Embedding/index mismatch:** Querying an `idx-2026-11-01` vector index with a new `EMBEDDING_MODEL_NAME` silently degrades recall to random noise.
- **Credential leaks:** Printing config objects or tracebacks exposes `LLM_API_KEY` in logs.

---

## 2. Canonical `.env.example` (Defined Once Here)

> **Convention:** `.env.example` is documented once in `00-foundations/` and referenced by all pattern and blueprint notes without repetition. Never commit real `.env` files.

```dotenv
# --- Runtime & Adapter Selection ---
APP_ENV=development
USE_FAKES=true

# --- Pinned AI Artifact Versions (Never hard-code in source!) ---
MODEL_NAME=fake-llm-v1
EMBEDDING_MODEL_NAME=fake-embed-v1
PROMPT_VERSION=v1.2
INDEX_VERSION=idx-2026-12-14
SCHEMA_VERSION=s2

# --- Secrets (Injected by Vault / Cloud Secrets Manager in prod) ---
LLM_API_KEY=replace-with-secret

# --- Backing Infrastructure ---
REDIS_URL=redis://localhost:6379/0
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
```

---

## 3. Architecture: Config & Version Propagation

```mermaid
flowchart LR
    Env["Env / Secrets Manager"] -->|"Fail-fast parse at boot"| Config["Validated Config (Pydantic / Zod)"]
    Config -->|"MODEL_NAME + PROMPT_VERSION + INDEX_VERSION + SCHEMA_VERSION"| CacheKey["Versioned Redis Key"]
    Config -->|"INDEX_VERSION + EMBEDDING_MODEL_NAME"| VectorFilter["VectorStore Metadata Filter"]
    Config -->|"MODEL_NAME"| OTel["OTel gen_ai.request.model"]
    Config -->|"SecretStr / Redacted"| Adapter["LLMClient Adapter (never logged)"]
```

---

## 4. The Four Pins: Model, Prompt, Index, Schema

| Artifact | Example Pin | Where Enforced | What Breaks Without It |
| :--- | :--- | :--- | :--- |
| **Model** | `MODEL_NAME` (immutable snapshot) | `LLMClient` adapter + OTel `gen_ai.request.model` | Provider silent weight updates alter tone/JSON reliability |
| **Prompt** | `PROMPT_VERSION=v1.2` | Prompt registry + Redis cache key | Stale cached responses served after prompt edits |
| **Index** | `INDEX_VERSION=idx-2026-12-14` | `VectorStore` collection/namespace + metadata | Mixed chunk sizes or mismatched embedding spaces |
| **Schema** | `SCHEMA_VERSION=s2` | Pydantic / Zod output parser + Redis cache key | Deserialization crashes when reading cached structured JSON |

---

## 5. Python Implementation (Pydantic v2 + `SecretStr`)

> In full applications, inherit from `pydantic_settings.BaseSettings` (`pydantic-settings`). Below is the core Pydantic v2 validation + `SecretStr` + versioned cache key builder verified in `E:\Learning\AIA-scratch\py\test_08_config_versioning.py`.

```python
import hashlib
import os
from pydantic import BaseModel, Field, SecretStr

class AppSettings(BaseModel):
    model_name: str = Field(min_length=1)
    embedding_model_name: str = Field(min_length=1)
    prompt_version: str = Field(pattern=r"^v\d+\.\d+$")
    index_version: str = Field(pattern=r"^idx-\d{4}-\d{2}-\d{2}$")
    schema_version: str = Field(pattern=r"^s\d+$")
    redis_url: str = Field(default="redis://localhost:6379/0")
    llm_api_key: SecretStr

def build_versioned_cache_key(tenant_id: str, settings: AppSettings, normalized_input: str) -> str:
    digest = hashlib.sha256(normalized_input.encode("utf-8")).hexdigest()[:16]
    return (
        f"aia:{tenant_id}:{settings.model_name}:{settings.prompt_version}:"
        f"{settings.index_version}:{settings.schema_version}:{digest}"
    )
```

**Observed Output (scratch-verified via `pytest`):**
```text
..\AIA-scratch\py\test_08_config_versioning.py::test_settings_validation_and_secret_redaction PASSED [ 66%]
..\AIA-scratch\py\test_08_config_versioning.py::test_settings_fail_fast_on_bad_version PASSED [100%]
```

---

## 6. TypeScript Implementation (Zod Env Schema)

```typescript
import { createHash } from "node:crypto";
import { z } from "zod";

export const EnvSchema = z.object({
  MODEL_NAME: z.string().min(1),
  EMBEDDING_MODEL_NAME: z.string().min(1),
  PROMPT_VERSION: z.string().regex(/^v\d+\.\d+$/, "Must pin immutable prompt version (e.g. v1.2)"),
  INDEX_VERSION: z.string().regex(/^idx-\d{4}-\d{2}-\d{2}$/, "Must pin index snapshot date"),
  SCHEMA_VERSION: z.string().regex(/^s\d+$/, "Must pin output schema version"),
  REDIS_URL: z.string().default("redis://localhost:6379/0"),
  LLM_API_KEY: z.string().min(1),
});

export type AppConfig = z.infer<typeof EnvSchema>;

export function buildVersionedCacheKey(tenantId: string, cfg: AppConfig, normalizedInput: string): string {
  const digest = createHash("sha256").update(normalizedInput).digest("hex").slice(0, 16);
  return `aia:${tenantId}:${cfg.MODEL_NAME}:${cfg.PROMPT_VERSION}:${cfg.INDEX_VERSION}:${cfg.SCHEMA_VERSION}:${digest}`;
}
```

**Observed Output (scratch-verified via Vitest):**
```text
 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ test_08_zod_config.test.ts (2 tests) 8ms
```

---

## 7. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Mutable version tag (`latest`, `prod`) | Non-reproducible evals & silent regressions | Reject non-pinned formats at boot with regex patterns in Pydantic/Zod |
| Missing `LLM_API_KEY` discovered on first user request | Late 500 errors in production | Parse and validate all env vars in `lifespan()` / `main.ts` before listening |
| Logging `repr(settings)` or `JSON.stringify(cfg)` | Secret key exposure in log aggregators | Use `SecretStr` in Python and strip/redact secret fields in TS logger serializers |
| Cache key missing `prompt_version` or `schema_version` | Stale answers or schema validation crashes | Always generate keys via shared `build_versioned_cache_key()` helper |

---

## 8. Test Plan & Contract Verification
- **Valid Boot Test:** Assert valid pinned config parses cleanly, `SecretStr` masks `LLM_API_KEY` in `repr()`, and cache keys include all four version pins.
- **Fail-Fast Rejection Test:** Assert unpinned tags (e.g., `PROMPT_VERSION="latest"`) raise `ValidationError` (Python) or `safeParse().success === false` (TypeScript).

---

## 9. Observability, Caching & Cost Control
- **Telemetry:** Emit `gen_ai.request.model`, `app.prompt_version`, `app.index_version`, and `app.schema_version` on every root AI span so regressions can be bisected by version.
- **Caching:** Version-pinned Redis keys eliminate manual `FLUSHDB` during deployments—old keys expire naturally via TTL while new traffic hits clean keys.
- **Cost Control:** Pinning `MODEL_NAME` in env config enables instant cost-saving rollbacks (e.g., switching traffic to a smaller model) without redeploying application code.

---

## 10. Interview Questions

<details>
<summary>1. [Intermediate] Why include <code>prompt_version</code> and <code>schema_version</code> in Redis cache keys?</summary>

- **Concise Answer:** Changing a prompt template or structured output schema changes the expected response for the exact same user input; without those pins in the key, Redis serves stale or unparseable JSON.
- **Go Deeper:** Including all four pins (`model`, `prompt`, `index`, `schema`) enables zero-downtime blue/green deploys where old and new pods safely share the same Redis cluster.
- **Common Trap:** Manually running `redis-cli FLUSHALL` on deploy, which wipes rate-limit counters and user sessions alongside LLM caches.
</details>

<details>
<summary>2. [Advanced] How do you coordinate an embedding model upgrade without downtime?</summary>

- **Concise Answer:** Build a new vector index under a new `INDEX_VERSION` using the new `EMBEDDING_MODEL_NAME`, run offline retrieval evals, and atomically flip `INDEX_VERSION` + `EMBEDDING_MODEL_NAME` together in config.
- **Go Deeper:** Never overwrite vectors in place with a different embedding model—old and new vectors are mathematically incompatible in cosine/dot-product space.
- **Common Trap:** Updating `EMBEDDING_MODEL_NAME` in `.env` while keeping `INDEX_VERSION` pointing at the old collection.
</details>

---

## 11. Further Reading
- [FastAPI Model Versioning & Rollout](../../../03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Pydantic v2 Secret Types](https://docs.pydantic.dev/latest/api/types/#pydantic.types.SecretStr)
- [Zod Documentation](https://zod.dev/)

---

**Navigation:** [Prev: Project Layout (NestJS & Next.js)](./07-project-layout-nestjs-and-nextjs.md) | [Module Index](./README.md) | [Next: Single-Tool Patterns](../01-single-tool-patterns/README.md)
