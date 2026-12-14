# TypeScript Setup (Written Once)

> Reproducible Node 24 LTS + ESM + strict TypeScript workspace setup for LangGraph v1.x using `@langchain/langgraph`, `@langchain/langgraph-checkpoint-sqlite`, `zod`, `tsc`, and `vitest`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (TypeScript / Node.js) |
| **Level** | Beginner |
| **Prerequisites** | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete |
| **TypeScript Baseline** | Node `v24.11.1`, `@langchain/langgraph ^1.8.0`, `@langchain/langgraph-checkpoint-sqlite ^1.1.1`, `@langchain/core ^1.5.4`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Package Installation](#2-package-installation)
3. [`package.json` & `tsconfig.json` Baseline](#3-packagejson--tsconfigjson-baseline)
4. [Environment Variables (`.env`)](#4-environment-variables-env)
5. [Type Checking & Testing](#5-type-checking--testing)
6. [Pitfalls & Best Practices](#6-pitfalls--best-practices)
7. [Further Reading](#7-further-reading)

---

## 1. Concept & Mental Model
- **Single Source of Setup:** Install commands, ESM configuration, `tsconfig.json`, `.env` conventions, and `vitest` setup live **once** in this note. All subsequent TypeScript notes in `05-ai/langgraph/` assume this baseline without repeating setup boilerplate.
- **ESM First:** Modern `@langchain/langgraph` packages target native ES Modules (`"type": "module"`). Node 24 LTS (`v24.11.1`) executes `.ts` / `.mts` files directly via `--experimental-strip-types` (built-in type stripping), while `tsc --noEmit` enforces strict type safety.

---

## 2. Package Installation

```bash
npm init -y
npm install @langchain/langgraph @langchain/langgraph-checkpoint-sqlite @langchain/core zod
npm install -D typescript @types/node vitest
```

> **Optional Production Checkpointers:**
> - Postgres: `npm install @langchain/langgraph-checkpoint-postgres`
> - Redis: `npm install @langchain/langgraph-checkpoint-redis`

---

## 3. `package.json` & `tsconfig.json` Baseline

### `package.json`
```json
{
  "name": "langgraph-ts-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  "dependencies": {
    "@langchain/core": "^1.5.4",
    "@langchain/langgraph": "^1.8.0",
    "@langchain/langgraph-checkpoint-sqlite": "^1.1.1",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@types/node": "^24.0.0",
    "typescript": "^7.0.2",
    "vitest": "^5.1.2"
  }
}
```

### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true,
    "noEmit": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*.ts", "tests/**/*.ts"]
}
```

---

## 4. Environment Variables (`.env`)

Node 24 supports native `.env` loading via `node --env-file=.env`:

```dotenv
# Model selection for live provider adapter (offline tests use FakeChatProvider)
MODEL_NAME=gpt-4o-mini

# Restrict msgpack checkpoint deserialization to safe types in production
LANGGRAPH_STRICT_MSGPACK=true
```

---

## 5. Type Checking & Testing

```bash
# Strict static type check
npm run typecheck

# Run deterministic unit tests
npm test

# Run a standalone TypeScript script directly in Node 24
node --experimental-strip-types src/example.mts
```

---

## 6. Pitfalls & Best Practices

| Pitfall / Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Omitting `"type": "module"` in `package.json` | `ERR_REQUIRE_ESM` or CJS/ESM interop failures | Set `"type": "module"` and use `"module": "NodeNext"` (or `.mts` for standalone scripts) |
| Importing `createReactAgent` from `@langchain/langgraph/prebuilt` | Deprecation warning in v1.x | Use `createAgent` from `"langchain"` or custom `StateGraph` |
| Missing `noUncheckedIndexedAccess` | Silent `undefined` bugs when indexing `state.messages[0]` | Enable `"noUncheckedIndexedAccess": true` in `tsconfig.json` |
| Mixing incompatible `@langchain/core` versions | Type errors on `BaseChatModel` or `BaseMessage` | Keep `@langchain/core` aligned with `@langchain/langgraph` |

---

## 7. Further Reading
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [Node.js TypeScript Type Stripping](https://nodejs.org/api/typescript.html)
- [Vitest Documentation](https://vitest.dev/)

---

**Navigation:** [Prev: 02 Python Setup](./02-setup-python.md) | [Module Index](./README.md) | [Next: 04 Provider Interface & Fake Model](./04-provider-interface-and-fake-model.md)
