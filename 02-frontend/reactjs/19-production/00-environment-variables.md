# Environment Variables

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 (Rolldown) statically replaces `import.meta.env.VITE_*` and `import.meta.env.DEV`/`PROD` at build time, enabling dead-branch elimination; React Compiler 1.0 treats validated `env` constants as immutable module-level values.

---

## 1. Concept Overview

An application behaves differently across environments: `localhost:3000` in development, `api.staging.example.com` in staging, and `api.example.com` in production. **Environment variables** keep that configuration out of source code so the same codebase runs everywhere.

In a frontend SPA, one rule overrides everything else:

> **Frontend environment variables are public.** Vite substitutes `import.meta.env.VITE_*` into the JavaScript bundle at build time. Anyone can inspect them in DevTools or `curl` your bundle.

Within the layered architecture, raw `import.meta.env` never leaks into `ui/`. Instead, `domain/` defines a [Zod](../GLOSSARY.md) v4 schema, `api/` or `shared/config/` reads and validates the source (build-time or runtime `window.__CONFIG__`) behind a `ConfigPort` interface, `model/` consumes it, and `ui/` receives plain display props.

```mermaid
flowchart LR
    EnvSource[".env / CI vars / config.js"] --> Adapter["config/viteConfigAdapter.ts (ConfigPort)"]
    Adapter --> Schema["domain/envSchema.ts (Zod v4 validation)"]
    Schema -->|Valid| AppModel["model/ (View-Models & ApiClient)"]
    Schema -->|Invalid| Crash["Fail fast at startup (EnvErrorBannerView)"]
    AppModel -->|Props only| UI["ui/ (Presentational Components)"]
```

---

## 2. Key Mechanics & Architecture

Vite loads `.env` files in strict precedence order and exposes **only** `VITE_`-prefixed keys to client code:

```text
.env                  loaded in every mode
.env.local            every mode, gitignored (local overrides)
.env.development      only for `vite` (dev server)
.env.production       only for `vite build`
.env.[mode]           only for `--mode <mode>` (e.g., staging)
.env.[mode].local     that mode, gitignored
```

More specific files win (`.env.production.local` > `.env.production` > `.env.local` > `.env`), and real OS/CI shell variables override all files. Commit `.env` (non-secret defaults) and `.env.example`; gitignore `*.local`.

For **build-once, deploy-many** pipelines, serve a `public/config.js` (with `Cache-Control: no-cache`) before `/src/main.tsx` so container or CDN entrypoints can inject `window.__CONFIG__` at startup without rebuilding.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Build-time static replacement (`import.meta.env.VITE_*`) or pre-render startup (`window.__CONFIG__` + Zod parse) |
| **Batching Semantics** | N/A — configuration is resolved once at module initialization before `createRoot(...).render()` |
| **StrictMode Behavior** | Double-invocation of components does not re-run module-level Zod validation; keep `initConfig()` outside React render |
| **React Compiler Impact** | Validated `env` is a static module-level constant; React Compiler 1.0 skips unnecessary dependency tracking on it |

---

## 3. Real-World Code Examples

### Basic: Type-Safe `import.meta.env` & Built-Ins

```ts
// src/vite-env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_SENTRY_DSN?: string;
  readonly VITE_ENABLE_DEVTOOLS?: "true" | "false";
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### Realistic: Layered Zod v4 Startup Validation (`domain/` + `api/` + `ui/`)

```ts
// src/features/config/domain/envSchema.ts (pure TS + Zod v4, zero React)
import { z } from "zod";

export const EnvSchema = z.object({
  VITE_API_URL: z.url({ error: "VITE_API_URL must be a valid URL" }),
  VITE_SENTRY_DSN: z.url().optional(),
  VITE_ENABLE_DEVTOOLS: z.enum(["true", "false"]).default("false"),
  VITE_TIMEOUT_MS: z.coerce.number().int().positive().default(5000),
});

export interface AppConfig {
  readonly apiUrl: string;
  readonly sentryDsn?: string;
  readonly enableDevtools: boolean;
  readonly timeoutMs: number;
}

export function parseAppConfig(raw: Record<string, unknown>): AppConfig {
  const result = EnvSchema.safeParse(raw);
  if (!result.success) {
    const issues = result.error.issues.map((i) => `${i.path.join(".")}: ${i.message}`).join("; ");
    throw new Error(`Invalid environment configuration: ${issues}`);
  }
  return {
    apiUrl: result.data.VITE_API_URL,
    sentryDsn: result.data.VITE_SENTRY_DSN,
    enableDevtools: result.data.VITE_ENABLE_DEVTOOLS === "true",
    timeoutMs: result.data.VITE_TIMEOUT_MS,
  };
}
```

```ts
// src/features/config/api/configPort.ts
import { parseAppConfig, type AppConfig } from "../domain/envSchema";

export interface ConfigPort {
  getConfig(): AppConfig;
}

export function createViteConfigAdapter(): ConfigPort {
  const runtime = (globalThis as { __CONFIG__?: Record<string, unknown> }).__CONFIG__;
  const merged = { ...import.meta.env, ...runtime };
  const config = parseAppConfig(merged);
  return { getConfig: () => config };
}
```

```tsx
// src/features/config/ui/EnvErrorBannerView.tsx (presentational only)
export interface EnvErrorBannerViewProps {
  readonly title: string;
  readonly details: string;
}

export function EnvErrorBannerView({ title, details }: EnvErrorBannerViewProps) {
  return (
    <div role="alert" className="rounded-md border border-red-300 bg-red-50 p-4 text-red-900">
      <h2 className="font-semibold">{title}</h2>
      <p className="mt-1 font-mono text-sm">{details}</p>
    </div>
  );
}
```

### Edge Case: Using `loadEnv` in `vite.config.ts`

`import.meta.env` does not exist inside `vite.config.ts`. Use `loadEnv` for server-side proxy targets without leaking them to the client:

```ts
// vite.config.ts
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");
  return {
    server: { proxy: { "/api": { target: env.DEV_API_TARGET ?? "http://localhost:3000", changeOrigin: true } } },
    define: { __APP_VERSION__: JSON.stringify(env.APP_VERSION ?? "dev") },
  };
});
```

### Failure Mode & Fix: Boolean String Coercion

```ts
// Bad: "false" is a non-empty string, so Boolean("false") === true
if (import.meta.env.VITE_FEATURE_X) { /* always runs when set to "false"! */ }

// Fix: validate via Zod enum(["true", "false"]) in domain/envSchema.ts
```

```text
Output:
parseAppConfig({ VITE_API_URL: "not-a-url" })
-> Error: Invalid environment configuration: VITE_API_URL: VITE_API_URL must be a valid URL
```

### Modern React 19: Passing Config via `<Context value={...}>`

```tsx
// src/app/AppProviders.tsx
import { createContext } from "react";
import type { ConfigPort } from "../features/config/api/configPort";

export const ConfigContext = createContext<ConfigPort | null>(null);

export function AppProviders({ configPort, children }: { configPort: ConfigPort; children: React.ReactNode }) {
  return <ConfigContext value={configPort}>{children}</ConfigContext>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Putting API secrets in `VITE_*` | Vite inlines all `VITE_*` values into client JS | Keep secrets on your backend; proxy `/api` from the browser |
| Reading `import.meta.env` inside `ui/` | Couples presentational components to Vite globals | Inject `ConfigPort` into `model/`; pass plain props to `ui/` |
| Treating `.env` strings as booleans | `"false"` is truthy in JavaScript | Parse with Zod `z.enum(["true", "false"])` in `domain/` |
| Editing host env vars without rebuilding | Build-time replacement freezes values in `dist/` | Rebuild per env, or load runtime `window.__CONFIG__` |
| Using `import.meta.env` in `vite.config.ts` | Config executes in Node before Vite client transform | Call `loadEnv(mode, process.cwd(), "")` in `vite.config.ts` |
| Skipping startup validation | Missing vars surface later as `undefined/users` 404s | Validate at startup with Zod `safeParse` and fail loudly |

---

## 5. React Internals: Beneath the Abstraction

When Vite 8.4 (Rolldown) compiles your bundle, `import.meta.env.PROD` and `import.meta.env.VITE_API_URL` are replaced at the AST level before minification. Dead branches like `if (import.meta.env.DEV) { renderDevTools(); }` become `if (false) { ... }` and are stripped completely from the module graph—meaning React never allocates Fiber nodes or hook slots for dev-only subtrees in production.

---

## 6. Performance, Bundling & React Compiler

- **Dead-branch elimination**: Guarding dev-only diagnostics with `import.meta.env.DEV` lets Rolldown tree-shake entire modules out of `dist/`.
- **Zod v4 footprint**: Using `zod/mini` or keeping `EnvSchema` small adds minimal overhead while eliminating runtime `undefined` bugs.
- **React Compiler 1.0**: Module-level frozen `AppConfig` objects are recognized as stable values, avoiding redundant memoization checks in `model/` hooks.

---

## 7. Accessibility (a11y) & Usability

- When configuration fails at startup, render `EnvErrorBannerView` with `role="alert"` so screen readers announce the failure immediately without trapping keyboard focus.
- Never expose raw stack traces or internal infrastructure URLs in user-facing fallback banners; show a clear support code or release SHA.

---

## 8. Testing & Verification Patterns

```ts
// src/features/config/domain/envSchema.test.ts (Vitest 5.1, zero React)
import { describe, expect, it } from "vitest";
import { parseAppConfig } from "./envSchema";

describe("parseAppConfig", () => {
  it("parses valid env values and coerces booleans/numbers", () => {
    const cfg = parseAppConfig({
      VITE_API_URL: "https://api.example.com",
      VITE_ENABLE_DEVTOOLS: "true",
      VITE_TIMEOUT_MS: "8000",
    });
    expect(cfg).toEqual({
      apiUrl: "https://api.example.com",
      sentryDsn: undefined,
      enableDevtools: true,
      timeoutMs: 8000,
    });
  });

  it("throws descriptive error when VITE_API_URL is invalid", () => {
    expect(() => parseAppConfig({ VITE_API_URL: "bad" })).toThrow(/VITE_API_URL/);
  });
});
```

```tsx
// src/features/config/ui/EnvErrorBannerView.test.tsx (props-only, zero providers)
import { render, screen } from "@testing-library/react";
import { EnvErrorBannerView } from "./EnvErrorBannerView";

test("renders accessible alert banner", () => {
  render(<EnvErrorBannerView title="Config Error" details="Missing API URL" />);
  expect(screen.getByRole("alert")).toHaveTextContent("Missing API URL");
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `process.env.REACT_APP_*` (CRA / Webpack `DefinePlugin`) | Migrate `REACT_APP_*` to `VITE_*` and `import.meta.env` |
| **React 18** | Vite `import.meta.env` standard; `<Context.Provider>` | Centralize `import.meta.env` in a typed Zod config module |
| **React 19** | `<Context value={...}>` shorthand; Compiler 1.0 stable | Provide `ConfigPort` via `<ConfigContext value={adapter}>` |

---

## 10. Security & Hardening

- **Public vs. Secret**: API URLs, Sentry DSNs, and Stripe publishable keys are safe in `VITE_*` (still restrict third-party keys by domain/quota). Database passwords, Stripe secret keys, JWT signing keys, and `SENTRY_AUTH_TOKEN` **must never** have the `VITE_` prefix.
- **CI Separation**: Pass public config as `vars.API_URL` and build-time secrets (like source-map upload tokens) as `secrets.SENTRY_AUTH_TOKEN` without `VITE_`.
- **Runtime `config.js`**: Serve with `Cache-Control: no-cache` and never embed user tokens or PII inside `window.__CONFIG__`.

---

## 11. Real-World Case Study

An enterprise SaaS team promoted a single Docker image from staging to production. By validating `window.__CONFIG__` merged with `import.meta.env` inside `createViteConfigAdapter()` (`ConfigPort`) and parsing with Zod v4 `EnvSchema` before `createRoot()`, a misconfigured Kubernetes ConfigMap failed immediately in staging smoke tests instead of silently sending production traffic to `undefined/v1/orders`.

---

## 12. Interview Q&A

<details>
<summary>1. Why are `VITE_*` environment variables never secret?</summary>

Vite statically replaces `import.meta.env.VITE_*` with literal strings in the compiled JavaScript bundle. Anyone who loads the page can read those strings in browser DevTools or via `curl`.
</details>

<details>
<summary>2. How does Vite's `.env` file precedence work?</summary>

More specific mode files override general ones: `.env.[mode].local` > `.env.[mode]` > `.env.local` > `.env`. Real OS/CI environment variables override all `.env` files.
</details>

<details>
<summary>3. Why does `if (import.meta.env.VITE_FLAG)` cause bugs when set to `"false"`?</summary>

All environment variables are strings. `"false"` is a non-empty string, which evaluates to truthy in JavaScript. Always parse flags explicitly with `=== "true"` or Zod `z.enum(["true", "false"])`.
</details>

<details>
<summary>4. What is the difference between build-time and runtime configuration?</summary>

Build-time config bakes values into `dist/` during `vite build`, requiring a rebuild per environment. Runtime config loads values at page load (e.g., `/config.js` with `Cache-Control: no-cache`), enabling "build once, deploy many."
</details>

<details>
<summary>5. How do you access environment variables inside `vite.config.ts`?</summary>

`import.meta.env` is unavailable in `vite.config.ts` because it runs in Node. Use `loadEnv(mode, process.cwd(), "")` inside `defineConfig(({ mode }) => ...)`.
</details>

<details>
<summary>6. Why validate environment variables with Zod at startup?</summary>

Startup Zod validation fails loudly with a clear field-level message before React mounts, rather than letting `undefined` propagate into broken API URLs or silent runtime failures.
</details>

<details>
<summary>7. How do you use a third-party secret API key safely from a React SPA?</summary>

Never put it in the frontend. Send requests to your own backend or serverless proxy, which attaches the secret key server-side and forwards the request.
</details>

<details>
<summary>8. Where do environment variables belong in a layered React architecture?</summary>

The Zod schema lives in `domain/`, the `ConfigPort` adapter reading `import.meta.env` / `window.__CONFIG__` lives in `api/` or `shared/config/`, `model/` consumes `ConfigPort`, and `ui/` only receives plain props.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a Zod v4 schema for `VITE_API_URL` and `VITE_MAX_RETRIES`</summary>

```ts
import { z } from "zod";

export const Schema = z.object({
  VITE_API_URL: z.url(),
  VITE_MAX_RETRIES: z.coerce.number().int().min(0).max(5).default(3),
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Add TypeScript declarations in `vite-env.d.ts`</summary>

```ts
/// <reference types="vite/client" />
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_MAX_RETRIES?: string;
}
interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a fake `ConfigPort` for Vitest tests</summary>

```ts
import type { ConfigPort } from "./configPort";
import type { AppConfig } from "../domain/envSchema";

export function createFakeConfigPort(overrides: Partial<AppConfig> = {}): ConfigPort {
  const config: AppConfig = {
    apiUrl: "https://fake.api.test",
    enableDevtools: false,
    timeoutMs: 3000,
    ...overrides,
  };
  return { getConfig: () => config };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Merge runtime `window.__CONFIG__` safely over `import.meta.env`</summary>

```ts
import { parseAppConfig } from "../domain/envSchema";

export function loadMergedConfig(win: { __CONFIG__?: Record<string, unknown> } = window) {
  return parseAppConfig({
    VITE_API_URL: win.__CONFIG__?.API_URL ?? import.meta.env.VITE_API_URL,
    VITE_SENTRY_DSN: win.__CONFIG__?.SENTRY_DSN ?? import.meta.env.VITE_SENTRY_DSN,
  });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Render a presentational `EnvErrorBannerView` when startup config fails</summary>

```tsx
import { createRoot } from "react-dom/client";
import { createViteConfigAdapter } from "./features/config/api/configPort";
import { EnvErrorBannerView } from "./features/config/ui/EnvErrorBannerView";

const root = createRoot(document.getElementById("root")!);
try {
  const configPort = createViteConfigAdapter();
  root.render(<App configPort={configPort} />);
} catch (err) {
  const details = err instanceof Error ? err.message : "Unknown configuration error";
  root.render(<EnvErrorBannerView title="Application Configuration Error" details={details} />);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a `vite.config.ts` dev proxy using `loadEnv`</summary>

```ts
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");
  return {
    server: {
      proxy: {
        "/api": {
          target: env.DEV_API_TARGET ?? "http://localhost:4000",
          changeOrigin: true,
        },
      },
    },
  };
});
```
</details>

---

**Navigation:** — | [Module Index](./README.md) | [Next: 01 — Build →](./01-build.md)
