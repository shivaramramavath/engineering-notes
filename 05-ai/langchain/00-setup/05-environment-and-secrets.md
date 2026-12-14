# Environment & Secrets

> Standardized `.env.example`, `MODEL_NAME` configuration, and secret-hygiene rules so model IDs and API keys are never hard-coded in application code.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (Python & TypeScript) |
| **Level** | Beginner |
| **Prerequisites** | [02-setup-python.md](./02-setup-python.md), [03-setup-typescript.md](./03-setup-typescript.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete |
| **Python Baseline** | Python `3.14.0`, `python-dotenv`, `pydantic` |
| **TypeScript Baseline** | Node `v24.11.1`, `zod` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [`.env.example` Template](#2-envexample-template)
3. [Loading & Validating Config (Python & TypeScript)](#3-loading--validating-config-python--typescript)
4. [Pitfalls & Best Practices](#4-pitfalls--best-practices)
5. [Further Reading](#5-further-reading)

---

## 1. Concept & Mental Model
- **Never Hard-Code Model IDs:** Model names change frequently across vendors and environments (dev vs staging vs prod). Always read `MODEL_NAME` (and `EMBEDDING_MODEL_NAME`) from environment configuration.
- **Fail Fast at Startup:** Validate required environment variables once at application boot (with Pydantic in Python or Zod in TypeScript) rather than discovering a missing key mid-request.
- **Offline First:** In unit tests, inject fake providers ([04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md)) so tests pass with zero secrets configured.

---

## 2. `.env.example` Template

Commit `.env.example` to git; **never** commit `.env` (add `.env` and `.env.*` to `.gitignore`).

```dotenv
# Model selection (never hard-code model IDs in source files)
MODEL_PROVIDER=openai
MODEL_NAME=your-chat-model-id
EMBEDDING_MODEL_NAME=your-embedding-model-id

# Provider credentials (set in local .env or secret manager)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=

# LangSmith observability (optional in local dev)
LANGSMITH_TRACING=false
LANGSMITH_API_KEY=
LANGSMITH_PROJECT=langchain-app

# Redis cache & queue (optional)
REDIS_URL=redis://localhost:6379/0
```

---

## 3. Loading & Validating Config (Python & TypeScript)

### Python (`os.environ` + `python-dotenv` + Pydantic)
```python
import os
from dotenv import load_dotenv
from pydantic import BaseModel, Field

load_dotenv()


class AppConfig(BaseModel):
    model_provider: str = Field(default_factory=lambda: os.getenv("MODEL_PROVIDER", "fake"))
    model_name: str = Field(default_factory=lambda: os.environ["MODEL_NAME"])
    redis_url: str = Field(default_factory=lambda: os.getenv("REDIS_URL", "redis://localhost:6379/0"))
```

### TypeScript (Node 24 `--env-file` + `zod`)
Node 24 loads `.env` natively without extra packages:
```bash
node --env-file=.env dist/index.js
```

```typescript
import { z } from "zod";

const EnvSchema = z.object({
  MODEL_PROVIDER: z.string().default("fake"),
  MODEL_NAME: z.string().min(1),
  REDIS_URL: z.string().default("redis://localhost:6379/0"),
});

export const appConfig = EnvSchema.parse(process.env);
```

---

## 4. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Hard-coding model IDs in agents/chains | Both | Painful rollouts when models deprecate or differ by env | Always read `MODEL_NAME` from `AppConfig` / `appConfig` |
| Logging `process.env` or `os.environ` on startup errors | Both | Leaks `OPENAI_API_KEY` or `LANGSMITH_API_KEY` to logs | Log only non-secret fields (`MODEL_PROVIDER`, `MODEL_NAME`) |
| Committing `.env` to git | Both | Credential exposure and immediate key revocation | Keep `.env` in `.gitignore`; commit only `.env.example` |
| Enabling `LANGSMITH_TRACING=true` with sensitive PII | Both | Unredacted user data sent to tracing backend | Pair tracing with `piiRedactionMiddleware` or disable in sensitive environments |

---

## 5. Further Reading
- [LangSmith Docs](https://docs.smith.langchain.com/)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Provider Interface & Fake Model](./04-provider-interface-and-fake-model.md) | [Module Index](./README.md) | [Next: Python vs TypeScript Parity Table](./06-python-vs-typescript-parity-table.md)
