# Turborepo: High-Performance Monorepo Task Runner & Build Cache

> Complete guide to **Turborepo**: what it is, how its package/task graph and content-addressed caching work internally, and how to set up, configure (`turbo.json`), filter, prune for Docker, and share a Remote Cache in production.

| Metadata | Details |
| :--- | :--- |
| **Category** | Production Tooling |
| **Difficulty** | Intermediate → Advanced |
| **Prerequisites** | [21-production-tooling/02-monorepos.md](./02-monorepos.md), [21-production-tooling/05-ci-and-deployment.md](./05-ci-and-deployment.md) |
| **Turborepo Baseline** | Turborepo v2.x (`tasks` schema), Node.js 20+ / 24 LTS, pnpm/npm/yarn workspaces |
| **Official Docs** | [turborepo.dev](https://turborepo.dev) |

---

## Table of Contents
1. [What Is Turborepo?](#1-what-is-turborepo)
2. [Why Use Turborepo? (The Problem It Solves)](#2-why-use-turborepo-the-problem-it-solves)
3. [Core Concepts](#3-core-concepts)
4. [How It Works Internally](#4-how-it-works-internally)
5. [How to Use Turborepo (Step-by-Step)](#5-how-to-use-turborepo-step-by-step)
6. [Filtering, Affected Detection & Graph Inspection](#6-filtering-affected-detection--graph-inspection)
7. [Remote Caching & CI/CD Integration](#7-remote-caching--cicd-integration)
8. [Docker Builds with `turbo prune`](#8-docker-builds-with-turbo-prune)
9. [Comparison: Turborepo vs. Alternatives](#9-comparison-turborepo-vs-alternatives)
10. [Common Mistakes & Pitfalls](#10-common-mistakes--pitfalls)
11. [Best Practices](#11-best-practices)
12. [Interview Questions](#12-interview-questions)
13. [Quick Cheat Sheet](#13-quick-cheat-sheet)

---

## 1. What Is Turborepo?

**Turborepo** (`turbo`) is a high-performance **build system and task runner** (written in Rust) for JavaScript and TypeScript monorepos.

Three key distinctions clarify what Turborepo is—and what it is **not**:
- **Not a package manager:** You still use `pnpm`, `npm`, `yarn`, or `bun` workspaces to install dependencies and link local packages (`workspace:*`). Turborepo reads your workspace configuration and runs scripts across those packages.
- **Not a bundler/compiler:** You still use `tsc`, `tsup`, `vite`, `next`, `eslint`, or `vitest` inside each package's `package.json` scripts. Turborepo **orchestrates** *when*, *in what order*, and *whether* those scripts need to run.
- **Not Turbopack:** **Turbopack** is Next.js's incremental Rust bundler (`next dev --turbopack`); **Turborepo** is the monorepo task runner and cache layer (`turbo run build`). See [Next.js Turbopack & Bundlers](../../../02-frontend/nextjs/00-setup/07-turbopack-and-bundlers.md).

---

## 2. Why Use Turborepo? (The Problem It Solves)

In a monorepo with `apps/web`, `apps/api`, and shared packages (`packages/ui`, `packages/db`, `packages/config`), naive workspace commands like `pnpm -r build` hit three walls:

1. **Wasted Rebuilds:** Changing a single typo in `apps/web` causes CI to rebuild `packages/ui`, `packages/db`, and `apps/api` from scratch.
2. **Manual Ordering:** Running `pnpm -r --parallel test` can fail if `apps/web` tests run before `packages/ui` finishes building its `dist/` types.
3. **Slow CI Feedback:** Every developer and every CI runner repeats identical work that someone else on the team already computed minutes earlier.

Turborepo solves all three with:
- **Topological Task Scheduling:** Executes upstream package tasks before downstream consumers (`^build`), maximizing CPU parallelism across independent branches.
- **Content-Addressed Local Cache:** Hashes task inputs; on a cache hit, restores build artifacts (`dist/`, `.next/`) and replays terminal logs in milliseconds (`>>> FULL TURBO`).
- **Remote Caching:** Shares those cached artifacts across teammates and CI runners.

---

## 3. Core Concepts

### 3.1 Package Graph vs. Task Graph
Turborepo builds two directed acyclic graphs (DAGs):
1. **Package Graph:** Derived automatically from your workspace `package.json` `dependencies` and `devDependencies` (e.g., `apps/web` depends on `@repo/ui` and `@repo/utils`).
2. **Task Graph:** Derived from `turbo.json`'s `tasks` rules (`dependsOn`). A single package-level dependency expands into concrete task nodes (e.g., `@repo/ui#build` → `apps/web#build`).

```mermaid
flowchart LR
  U["@repo/utils#build"] --> UI["@repo/ui#build"]
  U --> API["apps/api#build"]
  UI --> WEB["apps/web#build"]
  WEB --> WEBT["apps/web#test"]
```

### 3.2 `turbo.json` (`tasks` Schema, v2.x)
> **Note:** Turborepo v2.x replaced the older `pipeline` key with **`tasks`**.

| Key | Purpose | Example |
| :--- | :--- | :--- |
| `dependsOn` | Task execution order. `^build` = run `build` in workspace dependencies first; `build` (no `^`) = run `build` in the *same* package first. | `["^build"]`, `["build"]` |
| `inputs` | File globs hashed for cache keys. Defaults to all tracked files in the package directory. | `["src/**", "package.json"]` |
| `outputs` | Generated files/folders saved to and restored from cache. | `["dist/**", ".next/**", "!.next/cache/**"]` |
| `env` / `globalEnv` | Environment variables included in the task hash (so changing `API_URL` invalidates cache). | `["NEXT_PUBLIC_API_URL"]` |
| `cache` | Set `false` for side-effect or watch tasks (`dev`). Default `true`. | `false` |
| `persistent` | Marks a long-running process (dev server). Finite tasks cannot `dependsOn` a persistent task. | `true` |

---

## 4. How It Works Internally

When you run `turbo run build`, Turborepo executes four steps:

1. **Discover Workspaces:** Reads `pnpm-workspace.yaml` (or `package.json` `workspaces`) and constructs the Package Graph.
2. **Compute Task Hashes:** For each task node in the Task Graph, Turborepo computes a deterministic hash from:
   - File contents matching `inputs` (using Git hashes / file hashing)
   - Declared `env` and `globalEnv` values
   - `globalDependencies` (e.g., root `tsconfig.json`, lockfile)
   - The hashes of all upstream `dependsOn` tasks
   - The task definition and CLI flags
3. **Cache Lookup (Local → Remote):**
   - Checks local cache (`.turbo/cache` / `node_modules/.cache/turbo`).
   - If configured, checks Remote Cache over HTTP.
   - **Cache Hit:** Skips execution, unpacks cached `outputs` onto disk, and replays saved stdout/stderr.
4. **Execute & Store (Cache Miss):**
   - Runs the underlying `package.json` script once upstream dependencies finish.
   - On exit code `0`, archives `outputs` + logs into the local cache and uploads asynchronously to Remote Cache.

---

## 5. How to Use Turborepo (Step-by-Step)

### Step 1: Create a New Monorepo (or Add to Existing)

**Option A — Scaffold a starter monorepo:**
```bash
npx create-turbo@latest
```

**Option B — Add Turborepo to an existing `pnpm` workspace:**
```bash
pnpm add -D -w turbo
```

Ensure your root `package.json` defines `"packageManager"` (required by Turborepo v2.x) and workspace scripts:
```json
{
  "name": "my-monorepo",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "typecheck": "turbo run typecheck"
  },
  "devDependencies": {
    "turbo": "^2.5.0"
  }
}
```

And `pnpm-workspace.yaml`:
```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### Step 2: Configure Root `turbo.json`
```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "typecheck": {
      "dependsOn": ["^typecheck"],
      "outputs": ["*.tsbuildinfo"]
    },
    "lint": {
      "dependsOn": ["^lint"],
      "outputs": []
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["src/**", "test/**", "*.config.*"],
      "outputs": ["coverage/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```
> **Tip:** `$TURBO_DEFAULT$` preserves Turborepo's default package-file inputs while letting you append or exclude extra files (for example `"!README.md"` so docs edits don't bust build caches).

### Step 3: Run Tasks
```bash
# Run build across all apps and packages
pnpm build

# Run multiple tasks in one command
npx turbo run lint typecheck test build

# Start all dev servers with the interactive TUI
pnpm dev
```

On the second run with no source changes, Turborepo prints `cache hit, replaying logs` and finishes with `>>> FULL TURBO`.

---

## 6. Filtering, Affected Detection & Graph Inspection

Large monorepos should rarely run tasks on *every* package.

| Command | What It Does |
| :--- | :--- |
| `turbo run build --filter=web` | Builds `web` **only** (assumes dependencies are already built or cached). |
| `turbo run build --filter=web...` | Builds `web` **and all its upstream dependencies** (`...` suffix = include dependencies). |
| `turbo run test --filter=...@repo/ui` | Tests `@repo/ui` **and all downstream dependents** (`...` prefix = include consumers). |
| `turbo run test --filter=[main...HEAD]` | Runs `test` only for packages changed between `main` and `HEAD`. |
| `turbo run build test --affected` | Built-in shorthand targeting packages impacted by the current branch vs base branch. |
| `turbo run build --graph=graph.svg` | Exports a visual Graphviz/SVG diagram of the exact Task Graph. |
| `turbo run build --dry=json` | Dry-run: prints computed hashes, cache status (`HIT`/`MISS`), and env vars without executing scripts. |
| `turbo query affected` | Programmatically queries affected packages/tasks (Turborepo v2.2+). |

---

## 7. Remote Caching & CI/CD Integration

Local caching speeds up your laptop; **Remote Caching** shares build artifacts across your whole team and CI runners.

### Option A: Hosted Remote Cache (Vercel)
```bash
npx turbo login
npx turbo link
```

### Option B: Self-Hosted Remote Cache (S3 / Custom Server)
Set environment variables in CI:
```bash
export TURBO_API="https://turbo-cache.internal.example.com"
export TURBO_TEAM="my-team"
export TURBO_TOKEN="${{ secrets.TURBO_TOKEN }}"
```

### Controlling Read/Write Permissions (`TURBO_CACHE`)
For untrusted pull requests from forks, allow reading from the remote cache without letting untrusted code poison it:
```bash
# Trusted main branch CI (read + write)
export TURBO_CACHE="local:rw,remote:rw"

# Untrusted PR / fork CI (read-only remote)
export TURBO_CACHE="local:rw,remote:r"
```

### Example GitHub Actions Step
```yaml
- name: Build & Test Affected Packages
  run: npx turbo run lint typecheck test build --affected
  env:
    TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
    TURBO_TEAM: ${{ vars.TURBO_TEAM }}
```

---

## 8. Docker Builds with `turbo prune`

Copying the entire monorepo into a `Dockerfile` breaks Docker layer caching whenever *any* unrelated app changes. **`turbo prune <app> --docker`** creates a minimal `out/` directory containing only:
- `out/json/`: pruned `package.json` files + lockfile (for `pnpm install` layer caching)
- `out/full/`: source code for `<app>` and its workspace dependencies only

```dockerfile
FROM node:24-alpine AS base
RUN corepack enable

FROM base AS pruner
WORKDIR /app
COPY . .
RUN npx turbo prune api --docker

FROM base AS builder
WORKDIR /app
COPY --from=pruner /app/out/json/ .
RUN pnpm install --frozen-lockfile
COPY --from=pruner /app/out/full/ .
RUN npx turbo run build --filter=api...

FROM base AS runner
WORKDIR /app
COPY --from=builder /app/apps/api/dist ./dist
CMD ["node", "dist/index.js"]
```

---

## 9. Comparison: Turborepo vs. Alternatives

| Tool | Primary Strength | Learning Curve | Best Fit |
| :--- | :--- | :---: | :--- |
| **Turborepo** | Fast Rust task runner, minimal `turbo.json`, Remote Cache, `turbo prune` | Low | JS/TS monorepos wanting fast caching without heavy plugins |
| **Nx** | Rich code generators, plugin ecosystem, polyglot support, affected graph | Medium–High | Large enterprise monorepos needing scaffolding & strict module boundaries |
| **pnpm `-r` / npm workspaces** | Zero extra tools, simple dependency linking | Very Low | Small repos (< 5 packages) where full rebuilds take < 10s |
| **Bazel** | Hermetic, polyglot (Go/C++/Java/TS), reproducible sandboxing | High | Multi-language orgs requiring strict hermetic builds |

---

## 10. Common Mistakes & Pitfalls

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| **Missing `outputs` in `turbo.json`** | `>>> FULL TURBO` cache hit happens, but `dist/` or `.next/` is missing on disk! | Explicitly list every build artifact directory in `"outputs": ["dist/**"]`. |
| **Undeclared `env` variables** | Staging and production share the same cached bundle with the wrong API URL. | Add build-time env vars to `"env"` or `"globalEnv"`, or use `.env` in `inputs`. |
| **Caching `.next/cache`** | Massive cache archives uploaded/downloaded on every CI run. | Exclude internal bundler caches: `[".next/**", "!.next/cache/**"]`. |
| **Depending on a `persistent` task** | Turborepo errors because `dev` never exits. | Mark `dev` with `"persistent": true`, `"cache": false` and use `dependsOn: ["^build"]` (build upstream packages once before starting `dev`). |
| **Missing `packageManager` in root `package.json`** | Turborepo v2+ fails to resolve workspace lockfile/package manager. | Set `"packageManager": "pnpm@10.0.0"` (matching your tool). |

---

## 11. Best Practices

1. **Keep `package.json` scripts small and single-purpose:** Separate `lint`, `typecheck`, `test`, and `build` so Turborepo can parallelize and cache each independently.
2. **Use `--dry=json` or `--summarize` when debugging cache misses:** Never guess why a cache missed—inspect the exact input file/env hashes that changed.
3. **Exclude non-code files from `inputs`:** Use `["$TURBO_DEFAULT$", "!README.md", "!**/*.md"]` so documentation updates don't invalidate builds.
4. **Always use `turbo prune --docker` for container builds:** Keeps Docker images small and prevents unrelated apps from busting `pnpm install` layers.
5. **Pair with TypeScript Project References or JIT internal packages:** See [02-monorepos.md](./02-monorepos.md) for structuring internal `@repo/*` packages cleanly.

---

## 12. Interview Questions

<details>
<summary>1. How does Turborepo decide whether a task is a cache hit or a cache miss?</summary>

Turborepo computes a deterministic content-addressed hash for each task node using: the contents of files matching `inputs` (defaulting to all tracked files in that package), declared `env` / `globalEnv` variables, `globalDependencies`, CLI arguments, and the hashes of upstream `dependsOn` tasks. If that hash exists in the local or remote cache, it skips execution, restores `outputs`, and replays saved stdout/stderr.

</details>

<details>
<summary>2. What is the difference between `"dependsOn": ["^build"]` and `"dependsOn": ["build"]`?</summary>

- `"^build"` (with caret `^`) is a **topological dependency**: it waits for the `build` task of **all upstream workspace dependencies** to complete before running the current package's task.
- `"build"` (without caret) is a **same-package dependency**: it waits for the `build` task **within the same package** (e.g., `test` depending on `build` in the same package).

</details>

<details>
<summary>3. Why should `turbo prune <app> --docker` be used in CI Docker builds?</summary>

Copying the entire monorepo into a `Dockerfile` invalidates the `pnpm install` layer whenever any unrelated app changes its `package.json`. `turbo prune <app> --docker` emits `out/json/` (only the lockfile and `package.json` files needed by `<app>` and its workspace dependencies) and `out/full/` (only the required source files), preserving Docker layer caching and shrinking build contexts.

</details>

<details>
<summary>4. How do you prevent untrusted pull requests from poisoning your Remote Cache?</summary>

Configure `TURBO_CACHE="local:rw,remote:r"` (read-only remote cache) for untrusted PRs/forks, or omit `TURBO_TOKEN` write credentials on untrusted workflows so PRs can benefit from cache hits without writing artifacts back to shared storage.

</details>

---

## 13. Quick Cheat Sheet

```bash
# Scaffold / install
npx create-turbo@latest
pnpm add -D -w turbo

# Run tasks
npx turbo run build test lint
npx turbo run build --filter=web...        # web + upstream dependencies
npx turbo run test --filter=[main...HEAD]  # changed packages only
npx turbo run build --affected             # affected by current branch
npx turbo run build --dry=json             # debug cache hashes
npx turbo prune api --docker               # minimal Docker context in ./out

# Remote cache
npx turbo login && npx turbo link
```

**Navigation:** [<- Previous: Logging & Observability](./06-logging-and-observability.md) | [Module Index](./README.md)
