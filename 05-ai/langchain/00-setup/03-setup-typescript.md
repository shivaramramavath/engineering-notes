# TypeScript Setup (Written Once)

> Reproducible Node 24 LTS + ESM + strict TypeScript workspace setup for LangChain v1.x using `zod` and `vitest`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (TypeScript / Node.js) |
| **Level** | Beginner |
| **Prerequisites** | [01-versions-and-migration-guide.md](./01-versions-and-migration-guide.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete |
| **TypeScript Baseline** | Node `v24.11.1`, `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Package Installation](#2-package-installation)
3. [`package.json` & `tsconfig.json` Baseline](#3-packagejson--tsconfigjson-baseline)
4. [Type Checking & Testing](#4-type-checking--testing)
5. [Pitfalls & Best Practices](#5-pitfalls--best-practices)
6. [Further Reading](#6-further-reading)

---

## 1. Concept & Mental Model
- **Single Source of Setup:** Install commands, ESM configuration, `tsconfig.json`, and `vitest` setup live **once** in this note. All subsequent TypeScript notes in `05-ai/langchain/` assume this baseline without repeating setup boilerplate.
- **ESM First:** Modern `@langchain/*` packages and `@langchain/mcp-adapters` target native ES Modules (`"type": "module"`). Node 24 LTS also executes `.ts` / `.mts` files directly via built-in type-stripping, while `tsc --noEmit` enforces strict type safety.

---

## 2. Package Installation

```bash
npm init -y
npm install langchain @langchain/core @langchain/langgraph langsmith zod
npm install -D typescript @types/node vitest
```

> **Optional Provider & Cache Packages:** Install only the partner adapters you use (e.g., `@langchain/openai`, `@langchain/anthropic`, `@langchain/mcp-adapters`, `ioredis`).

---

## 3. `package.json` & `tsconfig.json` Baseline

### `package.json`
```json
{
  "name": "langchain-ts-app",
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
    "langchain": "^1.6.11",
    "langsmith": "^0.14.0",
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
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["node"]
  },
  "include": ["src/**/*.ts", "tests/**/*.ts"]
}
```

---

## 4. Type Checking & Testing

```bash
npm run typecheck
npm test
```

**Verified Local Scratch Versions (`E:\Learning\LC-scratch\ts\`):**
```text
Node.js v24.11.1
@langchain/core ^1.5.4
@langchain/langgraph ^1.8.0
langchain ^1.6.11
zod ^4.6.7
typescript ^7.0.2
vitest ^5.1.2
```

---

## 5. Pitfalls & Best Practices

| Pitfall / Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Leaving `"type": "commonjs"` in `package.json` | `SyntaxError: Cannot use import statement outside a module` | Set `"type": "module"` in `package.json` and use `"module": "NodeNext"` |
| Missing `@types/node` in `devDependencies` | `error TS2591: Cannot find name 'process'` during `tsc --noEmit` | Install `@types/node` and include `"types": ["node"]` in `tsconfig.json` |
| Version skew between `@langchain/core` and partner packages | TypeScript structural errors on `BaseChatModel` or `Runnable` | Deduplicate lockfile (`npm dedupe`) and keep `@langchain/core` aligned |
| Using `zod` v3 vs v4 syntax inconsistently | Schema inference or `.toJSONSchema()` mismatches | Standardize on the installed `zod` major version (`zod ^4.6.7`) across tools and structured output |

---

## 6. Further Reading
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [Vitest Documentation](https://vitest.dev/)

---

**Navigation:** [Prev: Python Setup](./02-setup-python.md) | [Module Index](./README.md) | [Next: Provider Interface & Fake Model](./04-provider-interface-and-fake-model.md)
