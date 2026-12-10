# Docker & Containerized SPAs

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Multi-stage Docker builds run `tsc -b && vite build` (Rolldown + React Compiler 1.0) in a Node stage and copy only `dist/` into a minimal non-root Nginx Alpine stage (~50 MB).

---

## 1. Concept Overview

If your organization deploys exclusively via containers (Kubernetes, ECS, Cloud Run, Fly.io) or needs an edge Nginx proxy in front of the SPA, **Docker** packages your built React application and web server into a reproducible image. (If you only need static hosting, a CDN like Cloudflare Pages or Vercel is simpler.)

```mermaid
flowchart LR
    subgraph Stage1["Stage 1: Build (node:24-alpine)"]
        Lock["package-lock.json"] --> CI["npm ci"]
        CI --> Build["npm run build -> /app/dist"]
    end
    subgraph Stage2["Stage 2: Serve (nginx:alpine, non-root)"]
        Dist["/usr/share/nginx/html"] --> Nginx["Nginx (gzip + SPA fallback + security headers)"]
        Entry["/docker-entrypoint.d/40-config.sh"] --> RuntimeCfg["/config.js (runtime env)"]
    end
    Build -->|COPY --from=build| Dist
```

Runtime configuration (`window.__CONFIG__`) generated at container boot feeds `ConfigPort` cleanly, keeping `domain/`, `model/`, and `ui/` completely unaware of Docker or Nginx.

---

## 2. Key Mechanics & Architecture

1. **Multi-stage builds** strip Node, `node_modules`, and TypeScript source from the final image.
2. **Layer caching**: Copy `package.json` and `package-lock.json` and run `npm ci` *before* `COPY . .` so dependency layers stay cached across code edits.
3. **`.dockerignore`**: Exclude `node_modules`, `dist`, `.git`, and `.env*` so secrets never bake into image layers.
4. **Nginx `add_header` inheritance**: Defining `add_header` inside a `location` block **drops** all server-level `add_header` directives. Put security headers in a shared `include` snippet inside every `location`.
5. **Non-root & Health Checks**: Run Nginx as an unprivileged user (or `nginxinc/nginx-unprivileged:alpine`) and expose `/healthz`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Image build (`docker build`) compiles `dist/`; container boot (`/docker-entrypoint.d/`) writes `config.js` |
| **Batching Semantics** | N/A — Nginx serves static assets and proxies `/api` |
| **StrictMode Behavior** | Stripped during Stage 1 `vite build` (`NODE_ENV=production`) |
| **React Compiler Impact** | Compiled during Stage 1; Stage 2 serves pure static JS with zero Node runtime |

---

## 3. Real-World Code Examples

### Basic: Production Multi-Stage `Dockerfile` & `.dockerignore`

```dockerfile
# Dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine AS serve
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
COPY docker/40-config.sh /docker-entrypoint.d/40-config.sh
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
```

```text
# .dockerignore
node_modules
dist
.git
.env
.env.*
!.env.example
coverage
playwright-report
```

### Realistic: Nginx Config with Shared Security Headers & SPA Fallback

```nginx
# nginx/security-headers.conf
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-Frame-Options "DENY" always;
```

```nginx
# nginx/default.conf
server {
  listen 8080;
  server_name _;
  root /usr/share/nginx/html;
  index index.html;

  gzip on;
  gzip_types text/css application/javascript application/json image/svg+xml;
  gzip_min_length 1024;

  location = /healthz {
    access_log off;
    return 200 "ok\n";
  }

  location /assets/ {
    include /etc/nginx/snippets/security-headers.conf;
    add_header Cache-Control "public, max-age=31536000, immutable" always;
    try_files $uri =404;
  }

  location = /config.js {
    include /etc/nginx/snippets/security-headers.conf;
    add_header Cache-Control "no-cache, no-store, must-revalidate" always;
  }

  location / {
    include /etc/nginx/snippets/security-headers.conf;
    add_header Cache-Control "no-cache, no-store, must-revalidate" always;
    try_files $uri /index.html;
  }
}
```

### Edge Case: Runtime Config Injection at Container Boot

```sh
#!/bin/sh
# docker/40-config.sh (must have chmod +x)
set -eu
cat > /usr/share/nginx/html/config.js <<EOF
window.__CONFIG__ = {
  VITE_API_URL: "${API_URL:-/api}",
  VITE_SENTRY_DSN: "${SENTRY_DSN:-}"
};
EOF
```

### Failure Mode & Fix: Missing Security Headers Due to `add_header` Override

```text
# Failure: add_header X-Frame-Options DENY at server level disappears inside location /assets/
# because location /assets/ defines add_header Cache-Control!
# Fix: include /etc/nginx/snippets/security-headers.conf in every location block.
```

### Modern React 19: Validating Container-Injected Config with Zod v4

```ts
// src/features/config/domain/runtimeConfig.ts (pure TS + Zod v4)
import { z } from "zod";

export const RuntimeConfigSchema = z.object({
  VITE_API_URL: z.string().min(1),
  VITE_SENTRY_DSN: z.string().optional(),
});

export type RuntimeConfig = z.infer<typeof RuntimeConfigSchema>;
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Single-stage Node image in prod | Ships ~1 GB image with source & `node_modules` | Use multi-stage build copying only `dist/` into Nginx Alpine |
| Running `COPY . .` before `npm ci` | Invalidates npm cache on every source edit | Copy `package*.json` first, run `npm ci`, then `COPY . .` |
| Missing `.env*` in `.dockerignore` | Leaks local credentials into build layers | Add `.env` and `.env.*` to `.dockerignore` |
| Server-level `add_header` only | Location `add_header Cache-Control` drops server headers | `include` security headers inside every `location` block |
| Running Nginx as `root` | Larger blast radius if container is compromised | Use `nginxinc/nginx-unprivileged:alpine` on port `8080` |
| Tagging prod images `:latest` | Impossible to trace or roll back reliably | Tag with Git commit SHA (`acme-web:a1b2c3d`) |

---

## 5. React Internals: Beneath the Abstraction

Inside the container, Nginx serves static compiled React 19.3 chunks without Node.js. When `40-config.sh` writes `/config.js`, `<script src="/config.js"></script>` executes synchronously before `/src/main.tsx`. Thus `ConfigPort` resolves `window.__CONFIG__` before React initializes `createRoot()` or builds the root Fiber tree.

---

## 6. Performance, Bundling & React Compiler

- **Image size**: Multi-stage `nginxinc/nginx-unprivileged:1.27-alpine` stays under ~55 MB, speeding up Kubernetes pod autoscaling and cold pulls.
- **Gzip compression**: Compresses JS/CSS/SVG responses on the fly when no upstream CDN handles Brotli.

---

## 7. Accessibility (a11y) & Usability

- Ensure `/healthz` returns `200 ok` cleanly without interfering with SPA routes, and ensure deep links return `index.html` so keyboard/screen-reader users bookmarking nested routes land on the intended view.

---

## 8. Testing & Verification Patterns

```bash
# Build, run, and verify headers + healthcheck locally
docker build -t acme-web:test .
docker run --rm -d -p 8080:8080 -e API_URL="https://staging.api.test" --name web-test acme-web:test
curl -i http://127.0.0.1:8080/healthz
curl -i http://127.0.0.1:8080/config.js
curl -i http://127.0.0.1:8080/projects/42
docker stop web-test
```

```text
Expected Output:
HTTP/1.1 200 OK (for /healthz -> "ok")
HTTP/1.1 200 OK (for /config.js -> Cache-Control: no-cache, X-Content-Type-Options: nosniff)
HTTP/1.1 200 OK (for /projects/42 -> serves index.html)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Node 14/16 + CRA `build/` folder | Upgrade to Node 24 Alpine + Vite `dist/` |
| **React 18** | Multi-stage Nginx + `VITE_*` `ARG` builds | Add `40-config.sh` for build-once runtime config |
| **React 19** | React Compiler 1.0 in Stage 1 + non-root Nginx | Use `nginx-unprivileged` + Zod v4 runtime config parsing |

---

## 10. Security & Hardening

- **Non-root container**: `nginxinc/nginx-unprivileged` runs as UID `101` (`nginx`), not `root`.
- **Image scanning**: Run `trivy image` in CI to catch OS/OpenSSL CVEs in Alpine layers.
- **Shell injection safety**: In `40-config.sh`, never interpolate untrusted user input—only controlled container env vars.

---

## 11. Real-World Case Study

A healthcare platform needed HIPAA-compliant on-prem deployments across three customer clusters. By adopting a multi-stage `nginx-unprivileged` image tagged by commit SHA and injecting `API_URL` via `40-config.sh` at container startup, they shipped a single audited image to all clusters with verified security headers on every Nginx `location`.

---

## 12. Interview Q&A

<details>
<summary>1. Why use a multi-stage Dockerfile for a React SPA?</summary>

Building requires Node and `node_modules` (~500 MB–1 GB), while serving only needs Nginx and `dist/` (~50 MB). Multi-stage builds keep build tools, source code, and dev dependencies out of production images.
</details>

<details>
<summary>2. Why copy `package.json` and `package-lock.json` before `COPY . .`?</summary>

Docker caches layers sequentially. Installing dependencies before copying application source ensures `npm ci` is cached unless the lockfile changes.
</details>

<details>
<summary>3. What is the Nginx `add_header` inheritance gotcha?</summary>

If a `location` block defines any `add_header` directive (like `Cache-Control`), Nginx discards all `add_header` directives from the parent `server` block. You must `include` shared security headers in each `location`.
</details>

<details>
<summary>4. How do you support "build once, deploy many" in a Dockerized Vite app?</summary>

Use an entrypoint script in `/docker-entrypoint.d/` to write container environment variables into `/usr/share/nginx/html/config.js` at boot, served with `Cache-Control: no-cache`.
</details>

<details>
<summary>5. Why exclude `.env*` in `.dockerignore`?</summary>

`.dockerignore` prevents local `.env` files containing developer credentials from being sent to the Docker daemon or baked into intermediate image layers.
</details>

<details>
<summary>6. Why avoid tagging production Docker images with `:latest`?</summary>

`:latest` is mutable and gives no audit trail. Tagging with the Git commit SHA (or immutable digest) guarantees traceability and instant rollbacks.
</details>

<details>
<summary>7. Why run `nginxinc/nginx-unprivileged` instead of `nginx:alpine`?</summary>

Standard `nginx:alpine` starts as `root` to bind port 80. `nginx-unprivileged` binds port 8080 as a non-root user, adhering to container least-privilege standards.
</details>

<details>
<summary>8. Why include `try_files $uri =404;` inside `location /assets/`?</summary>

It ensures missing hashed JS chunks return a real 404 instead of falling back to `index.html`, preventing `Unexpected token '<'` parse errors.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `.dockerignore` for a Vite + Vitest + Playwright repo</summary>

```text
node_modules
dist
.git
.env
.env.*
!.env.example
coverage
playwright-report
test-results
```
</details>

<details>
<summary>Exercise 2 (Easy): Add an Nginx `/healthz` endpoint without access logs</summary>

```nginx
location = /healthz {
  access_log off;
  return 200 "ok\n";
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Write a shared `security-headers.conf` and include it in `/assets/`</summary>

```nginx
# security-headers.conf
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# inside server {}
location /assets/ {
  include /etc/nginx/snippets/security-headers.conf;
  add_header Cache-Control "public, max-age=31536000, immutable" always;
  try_files $uri =404;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a `40-config.sh` entrypoint script with safe defaults</summary>

```sh
#!/bin/sh
set -eu
cat > /usr/share/nginx/html/config.js <<EOF
window.__CONFIG__ = {
  VITE_API_URL: "${API_URL:-/api}",
  VITE_ENV: "${APP_ENV:-production}"
};
EOF
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a two-stage `Dockerfile` pinned to Node 24 Alpine & unprivileged Nginx</summary>

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine AS serve
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```
</details>

<details>
<summary>Exercise 6 (Hard): Add an Nginx `/api/` reverse proxy block for same-origin requests</summary>

```nginx
location /api/ {
  proxy_pass http://backend:3000/;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
}
```
</details>

---

**Navigation:** [← Previous: 02 — Deployment](./02-deployment.md) | [Module Index](./README.md) | [Next: 04 — CI/CD →](./04-ci-cd.md)
