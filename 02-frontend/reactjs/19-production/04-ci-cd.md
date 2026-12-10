# CI/CD Pipelines & Quality Gates

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: CI runs ESLint 10 (with React Compiler diagnostics), `tsc -b` (TypeScript 7.0), Vitest 5.1, `vite build`, and Playwright against the single built `dist/` artifact.

---

## 1. Concept Overview

**Continuous Integration (CI)** verifies every pull request automatically (lint, typecheck, unit/integration tests, build, E2E). **Continuous Delivery/Deployment (CD)** ships verified artifacts to staging and production without manual laptop scripts.

```mermaid
flowchart LR
    PR["PR / Push"] --> Fast["ESLint 10 + tsc -b (seconds)"]
    Fast --> Test["Vitest 5.1 (domain/ + model/ + ui/)"]
    Test --> Build["vite build -> dist/ artifact"]
    Build --> E2E["Playwright against dist/"]
    E2E --> Deploy["Deploy SAME artifact (Staging -> Production)"]
```

Order checks **fastest-first** so cheap static errors fail in seconds, and **build once, deploy many** by passing the `dist/` artifact (or commit-SHA Docker image) through staging to production.

---

## 2. Key Mechanics & Architecture

- **Reproducible installs**: Always run `npm ci` with a pinned `.nvmrc` Node version.
- **Layer-aware testing in CI**: Fast Vitest runs test `domain/` (Zod v4), `model/` (`renderHook` with fake `TelemetryPort`/`LoggerPort`), and `ui/` (props-only RTL + `axe`), while Playwright validates the real built `dist/`.
- **Pipeline security**: Set `permissions: contents: read`, pin third-party GitHub Actions to commit SHAs for sensitive workflows, use OIDC instead of long-lived cloud keys, and never interpolate untrusted PR titles in `run:` scripts.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Automated CI runner lifecycle prior to CDN/container deployment |
| **Batching Semantics** | Parallelizable jobs (`lint`, `typecheck`, `vitest`) -> serialized `build` -> `e2e` -> `deploy` |
| **StrictMode Behavior** | Vitest RTL tests run in React 19 dev mode; Playwright tests run against production `dist/` |
| **React Compiler Impact** | `eslint-plugin-react-hooks` v7+ checks Compiler rules during the CI `lint` step |

---

## 3. Real-World Code Examples

### Basic: Fast-Fail GitHub Actions CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:run
      - run: npm run build
        env:
          VITE_API_URL: ${{ vars.API_URL }}
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist
          retention-days: 7
```

### Realistic: E2E & Production Deploy with Environment Approval

```yaml
# .github/workflows/ci.yml (continued)
  e2e:
    needs: verify
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - uses: actions/download-artifact@v4
        with: { name: dist, path: dist }
      - run: npx playwright test --project=chromium

  deploy-production:
    needs: [verify, e2e]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with: { name: dist, path: dist }
      - run: ./scripts/deploy.sh dist
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

### Edge Case: Safe Untrusted Input Handling in Workflows

```yaml
# Bad: script injection if PR title contains $(...) or backticks!
# - run: echo "PR: ${{ github.event.pull_request.title }}"

# Fix: pass untrusted strings via env:
- name: Log PR title safely
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: printf '%s\n' "$PR_TITLE"
```

### Failure Mode & Fix: Architecture Boundary Regression Caught in CI

```text
# ESLint 10 flat config (no-restricted-imports) fails CI when ui/ imports api/ or state/:
src/features/checkout/ui/ErrorFallbackView.tsx
  2:1  error  '@sentry/react' import is restricted in ui/ layer  no-restricted-imports
```

### Modern React 19: ESLint 10 Flat Config Enforcing Compiler & Layer Rules

```js
// eslint.config.js (excerpt)
import reactHooks from "eslint-plugin-react-hooks";

export default [
  reactHooks.configs.flat.recommended, // includes React Compiler 1.0 diagnostics
  {
    files: ["**/ui/**/*.{ts,tsx}"],
    rules: {
      "no-restricted-imports": ["error", {
        patterns: ["**/api/**", "**/state/**", "**/model/**", "@tanstack/react-query", "zustand", "@sentry/*"],
      }],
    },
  },
];
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Rebuilding `dist/` in the deploy job | Ships an artifact different from what E2E tested | Upload `dist/` from `verify` and download it in `e2e` & `deploy` |
| Using `npm install` in CI | Non-deterministic installs; ignores lockfile | Use `npm ci` with `cache: npm` |
| Putting `VITE_*` on build secrets | Secrets get compiled into public JS bundles | Store deploy/sourcemap tokens in `secrets.*` without `VITE_` |
| Interpolating `${{ github.event.* }}` in `run:` | Enables arbitrary shell command injection | Pass untrusted values through `env:` variables |
| Broad `permissions: write-all` | Compromised action can push code or steal secrets | Set `permissions: contents: read` at workflow root |
| Checking out PR forks with `pull_request_target` | Runs untrusted fork code with repo secrets | Use standard `pull_request` for untrusted code |

---

## 5. React Internals: Beneath the Abstraction

Running `eslint-plugin-react-hooks` v7+ in CI executes React Compiler's static analyzer on every PR. It flags Rules-of-React violations (mutating props/state in render, reading refs during render, conditional hooks) before Vite 8.4 even compiles the Fiber tree.

---

## 6. Performance, Bundling & React Compiler

- **Pipeline speed**: `concurrency.cancel-in-progress: true`, `cache: npm`, and Vitest sharding (`vitest run --shard=1/3`) keep PR feedback under 10 minutes.
- **Bundle budget gate**: Fail PRs if `dist/assets/index-*.js` exceeds your gzipped KB budget (see [Bundle Optimization](../14-performance/05-bundle-optimization.md)).

---

## 7. Accessibility (a11y) & Usability

- Run `axe` checks inside Vitest component tests and Playwright E2E smoke suites as a CI quality gate so accessibility regressions block merges automatically.

---

## 8. Testing & Verification Patterns

```bash
# Exact CI verification sequence locally before pushing
npm ci
npm run lint
npm run typecheck
npm run test:run
npm run build
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `.eslintrc.json` + Jest + CRA build | Migrate to ESLint 10 flat config + Vitest 5.1 |
| **React 18** | Separate `eslint-plugin-react-compiler` (experimental) | Merge into `eslint-plugin-react-hooks` v7+ |
| **React 19** | Built-in Compiler diagnostics + Playwright on Vite 8.4 `dist/` | Enforce layer boundaries + Compiler rules in `eslint.config.js` |

---

## 10. Security & Hardening

- **OIDC over static keys**: Prefer short-lived OIDC federation to AWS/GCP/Azure instead of long-lived `secrets.DEPLOY_TOKEN`.
- **Environment approvals**: Require human review on `environment: production` before production secrets are unlocked.
- **Supply chain**: Enable Dependabot/Renovate grouped PRs and run `npm audit --audit-level=high` in CI.

---

## 11. Real-World Case Study

A SaaS team suffered recurring "works in CI, broken in prod" incidents because their deploy job ran `vite build` a second time with slightly different environment flags. Switching to a single `dist/` artifact uploaded by `verify`, tested by Playwright, and promoted untouched to `staging` and `production` eliminated build drift completely.

---

## 12. Interview Q&A

<details>
<summary>1. Why should CI order checks fastest-first?</summary>

Running `lint` and `typecheck` (seconds) before unit tests, `vite build`, and Playwright E2E (minutes) gives developers immediate feedback and avoids wasting runner minutes on broken syntax.
</details>

<details>
<summary>2. What does "build once, deploy many" mean in CI/CD?</summary>

Build one artifact per commit, test that exact artifact in staging/E2E, and promote the same artifact to production using runtime configuration rather than rebuilding.
</details>

<details>
<summary>3. Why is `${{ github.event.pull_request.title }}` inside `run:` dangerous?</summary>

An attacker can open a PR with shell metacharacters in the title, causing command injection on the CI runner. Always pass untrusted inputs via `env:`.
</details>

<details>
<summary>4. How do `vars.*` and `secrets.*` differ in GitHub Actions?</summary>

`vars.*` are for non-secret config like `VITE_API_URL` and appear unmasked in logs. `secrets.*` are encrypted, masked in logs, and used for deploy or source-map upload tokens.
</details>

<details>
<summary>5. Why set `permissions: contents: read` at the workflow level?</summary>

Least privilege: if a third-party action or test script is compromised, the `GITHUB_TOKEN` cannot push malicious commits or alter releases.
</details>

<details>
<summary>6. Why is `pull_request_target` risky with untrusted forks?</summary>

`pull_request_target` runs in the base repository's context with access to secrets. Checking out and executing fork PR code under it can leak secrets.
</details>

<details>
<summary>7. How can you enforce `ui/` layer purity in CI?</summary>

Configure ESLint 10 `no-restricted-imports` (and/or `dependency-cruiser`) to fail `npm run lint` whenever `**/ui/**` imports `api/`, `state/`, `model/`, or data-fetching libraries.
</details>

<details>
<summary>8. Why use `concurrency: cancel-in-progress: true` on PR workflows?</summary>

When a developer pushes a new commit to a PR, canceling the superseded CI run saves compute time and prevents stale status checks.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `concurrency` and `permissions` to a GitHub Actions workflow</summary>

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Vitest sharding matrix to parallelize unit tests</summary>

```yaml
strategy:
  matrix:
    shard: [1/3, 2/3, 3/3]
steps:
  - run: npx vitest run --shard=${{ matrix.shard }}
```
</details>

<details>
<summary>Exercise 3 (Medium): Add a bundle-size check step after `vite build`</summary>

```yaml
- name: Check entry bundle size (< 250 KB)
  run: |
    SIZE=$(wc -c < dist/assets/index-*.js)
    echo "Entry size: $SIZE bytes"
    [ "$SIZE" -lt 256000 ]
```
</details>

<details>
<summary>Exercise 4 (Medium): Write an ESLint 10 flat-config rule blocking `domain/` from importing React</summary>

```js
export default [
  {
    files: ["**/domain/**/*.ts"],
    rules: {
      "no-restricted-imports": ["error", { patterns: ["react", "react-dom", "**/ui/**", "**/api/**"] }],
    },
  },
];
```
</details>

<details>
<summary>Exercise 5 (Hard): Configure a staging deploy job followed by a manual-approval production job</summary>

```yaml
deploy-staging:
  needs: [verify, e2e]
  if: github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  environment: staging
  steps:
    - uses: actions/download-artifact@v4
      with: { name: dist, path: dist }
    - run: ./scripts/deploy.sh dist

deploy-production:
  needs: deploy-staging
  runs-on: ubuntu-latest
  environment: production
  steps:
    - uses: actions/download-artifact@v4
      with: { name: dist, path: dist }
    - run: ./scripts/deploy.sh dist
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Playwright smoke test config targeting `vite preview` in CI</summary>

```ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  webServer: {
    command: "npm run preview -- --port 4173",
    port: 4173,
    reuseExistingServer: !process.env.CI,
  },
  use: { baseURL: "http://localhost:4173" },
});
```
</details>

---

**Navigation:** [← Previous: 03 — Docker](./03-docker.md) | [Module Index](./README.md) | [Next: 05 — Security →](./05-security.md)
