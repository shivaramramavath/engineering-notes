# Production Checklist

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Verify production gates against the **deployed artifact** (staging then production)—never rely on local `vite dev` behavior or unchecked memory.

---

## 1. Concept Overview

The earlier notes explain *how* each production concern works. This note is the **release gate**: a structured checklist run before a launch, major release, or new environment so critical safeguards are never forgotten at 5 p.m. on release day.

```mermaid
flowchart LR
    Commit["Green CI Artifact (npm ci + tsc + eslint + vitest)"] --> Staging["Staging Deploy + Smoke & Header Audit"]
    Staging --> Gate{"Blocker Checks Pass?"}
    Gate -->|No| Fix["Fix & Re-build Artifact"]
    Gate -->|Yes| Prod["Promote Same Artifact to Production"]
    Prod --> Watch["First-Hour Watch (LoggerPort + TelemetryPort)"]
```

In our layered architecture:
- **`domain/`** defines release-gate rules (`ChecklistItem`, `canShipRelease` ensuring zero unresolved blockers).
- **`api/`** exposes health/header verification probes behind a `ReleaseProbePort` interface.
- **`model/`** manages release-readiness state (`useReleaseGateModel`) and logs sign-off via `LoggerPort`.
- **`ui/`** renders purely presentational checklist views (`ChecklistGateView`) with zero direct `fetch`, `localStorage`, or vendor imports.

---

## 2. Key Mechanics & Architecture

### Master Release Gate Matrix

| Category | **(Blocker)** Must-Pass Items | Verification Evidence |
| :--- | :--- | :--- |
| **1. Build & Config** | `npm ci` clean build; `tsc`, `eslint`, `vitest` green; zero secrets in `VITE_*` or `dist/` | CI run URL + `grep` of `dist/` |
| **2. Security** | HTTPS + redirect; server-enforced auth/authz; no unsanitized `dangerouslySetInnerHTML`; `sourcemap: "hidden"` | `curl -I` headers + CSP report check |
| **3. Performance** | Code-split routes; `index.html` `no-cache`, hashed assets `immutable`; LCP/INP/CLS checked on throttled mobile | Lighthouse CI + bundle budget |
| **4. Accessibility** | Keyboard navigation & visible focus; semantic labels; WCAG AA contrast; designed loading/empty/error states | Keyboard + screen-reader pass |
| **5. SEO & Metadata** | `<title>`, `robots.txt` (`noindex` on staging), custom 404 route | Staging `robots.txt` curl |
| **6. Reliability** | Root Error Boundary + React 19 root hooks; stale-chunk reload handling; token refresh tested | Forced error & offline test |
| **7. Testing & CI** | E2E Playwright smoke tests pass on built artifact; same artifact promoted staging -> prod | [Playwright](../18-testing-and-debugging/06-e2e-testing-playwright.md) report |
| **8. Deployment** | SPA fallback works on deep-link refresh; rehearsed rollback plan; backwards-compatible API | Rollback drill timestamp |
| **9. Observability** | `LoggerPort` (Sentry) live with uploaded maps + smoke test error; `TelemetryPort` (RUM p75) + release markers | Dashboard link + test event |
| **10. Privacy & Ops** | PII scrubbed in telemetry/replays; named owner + runbook; no Friday-evening unmonitored deploys | Runbook link + on-call owner |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Checklist evaluation runs pre-deploy (CI gates + staging) and post-deploy (smoke tests + first-hour telemetry watch). |
| **Batching Semantics** | Sign-off state updates in `model/` are batched by React 19; automated CI checks run in parallel jobs before artifact promotion. |
| **StrictMode Behavior** | Staging and production run without StrictMode double-invocation, so pre-prod verification MUST test the real `vite build` output. |
| **React Compiler Impact** | React Compiler 1.0 transforms happen at build time—verify the compiled production bundle, not uncompiled dev modules. |

---

## 3. Real-World Code Examples

### 1. Basic: `domain/` Release Gate Rules (Pure TS + Zod v4)

```ts
// features/release/domain/releaseGate.ts
import { z } from "zod";

export const ChecklistItemSchema = z.object({
  id: z.string(),
  category: z.enum(["build", "security", "performance", "reliability", "observability"]),
  label: z.string(),
  isBlocker: z.boolean(),
  passed: z.boolean(),
  evidenceUrl: z.string().optional(),
});

export type ChecklistItem = z.infer<typeof ChecklistItemSchema>;

export function getBlockingFailures(items: readonly ChecklistItem[]): ChecklistItem[] {
  return items.filter((item) => item.isBlocker && !item.passed);
}

export function canShipRelease(items: readonly ChecklistItem[]): boolean {
  return items.length > 0 && getBlockingFailures(items).length === 0;
}
```

### 2. Realistic: `api/` Header & Smoke Probe Behind `ReleaseProbePort`

```ts
// features/release/api/releaseProbePort.ts
export interface ProbeResult {
  readonly ok: boolean;
  readonly status: number;
  readonly hasCspHeader: boolean;
}

export interface ReleaseProbePort {
  verifyDeployedOrigin(url: string): Promise<ProbeResult>;
}

export function createFetchReleaseProbe(): ReleaseProbePort {
  return {
    async verifyDeployedOrigin(url) {
      const res = await fetch(url, { method: "HEAD" });
      return {
        ok: res.ok,
        status: res.status,
        hasCspHeader:
          res.headers.has("content-security-policy") ||
          res.headers.has("content-security-policy-report-only"),
      };
    },
  };
}
```

### 3. Edge Case: `model/` View-Model + Presentational `ui/` Gate View

```tsx
// features/release/model/useReleaseGateModel.ts
import { useState } from "react";
import type { LoggerPort } from "../../monitoring/domain/loggerPort";
import { canShipRelease, getBlockingFailures, type ChecklistItem } from "../domain/releaseGate";

export function useReleaseGateModel(initialItems: readonly ChecklistItem[], logger: LoggerPort) {
  const [items, setItems] = useState<readonly ChecklistItem[]>(initialItems);

  function toggleItem(id: string) {
    setItems((prev) =>
      prev.map((item) => (item.id === id ? { ...item, passed: !item.passed } : item)),
    );
  }

  function approveRelease(releaseSha: string) {
    if (!canShipRelease(items)) {
      logger.warn("release.blocked", { release: releaseSha, extra: { blockers: getBlockingFailures(items).length } });
      return false;
    }
    logger.info("release.approved", { release: releaseSha });
    return true;
  }

  return {
    items,
    readyToShip: canShipRelease(items),
    blockerCount: getBlockingFailures(items).length,
    toggleItem,
    approveRelease,
  };
}
```

```tsx
// features/release/ui/ChecklistGateView.tsx — UI ONLY (props in, events out)
interface GateItemView {
  readonly id: string;
  readonly label: string;
  readonly isBlocker: boolean;
  readonly passed: boolean;
}

interface ChecklistGateViewProps {
  items: readonly GateItemView[];
  readyToShip: boolean;
  blockerCount: number;
  onToggle: (id: string) => void;
  onApprove: () => void;
}

export function ChecklistGateView({
  items,
  readyToShip,
  blockerCount,
  onToggle,
  onApprove,
}: ChecklistGateViewProps) {
  return (
    <section aria-label="Production Release Gate" className="space-y-4 rounded-lg border p-4">
      <ul className="space-y-2">
        {items.map((item) => (
          <li key={item.id} className="flex items-center gap-2">
            <input
              id={item.id}
              type="checkbox"
              checked={item.passed}
              onChange={() => onToggle(item.id)}
            />
            <label htmlFor={item.id} className="text-sm">
              {item.isBlocker ? <strong>[Blocker] </strong> : null}
              {item.label}
            </label>
          </li>
        ))}
      </ul>
      <div className="flex items-center justify-between pt-2">
        <span role="status" className="text-sm font-medium">
          {readyToShip ? "Ready to ship" : `${blockerCount} blocker(s) remaining`}
        </span>
        <button
          type="button"
          disabled={!readyToShip}
          onClick={onApprove}
          className="rounded bg-slate-900 px-4 py-2 text-sm text-white disabled:opacity-40"
        >
          Approve Release
        </button>
      </div>
    </section>
  );
}
```

### 4. Failure Mode & Fix: Launch-Day Cadence

| Phase | Required Action |
| :--- | :--- |
| **Before** | Freeze unrelated PRs, run checklist against **staging**, confirm rollback owner & dashboard watcher. |
| **Deploy** | Promote the **same CI-tested artifact**; run post-deploy smoke test (deep link, login, 1 test transaction). |
| **First Hour** | Watch `LoggerPort` error rate, CSP reports, chunk-load failures, and `TelemetryPort` p75 vs previous release. **Roll back first, investigate second.** |
| **Ongoing** | Weekly error triage; monthly dependency audit; quarterly rollback drill and CSP/header review. |

### 5. Modern React 19: Stale-Chunk Recovery Boundary

During rolling deploys, users with open tabs may request old lazy-route chunks that no longer exist on the CDN. Keep previous release assets briefly or reload once on `ChunkLoadError` inside your route Error Boundary, reporting via `onCaughtError`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Putting checklist validation or `fetch` probes inside `ui/` | Couples presentational components to network/business rules and prevents pure props testing. | Keep `canShipRelease` in `domain/`, probes in `api/`, and pass plain props to `ui/`. |
| Ticking checklist items from memory without evidence | Unverified assumptions ("CSP is probably fine") cause production outages. | Require a CI link, `curl -I` output, or staging screenshot per blocker item. |
| Rebuilding a fresh artifact for production after testing staging | Different build timestamps or dependency resolutions can introduce untested bugs. | Build once in CI, verify on staging, and promote the exact same immutable artifact. |
| No rehearsed rollback procedure | First rollback attempt happens under incident pressure, turning a 2-minute revert into a 45-minute outage. | Rehearse rollbacks quarterly and keep previous release chunk assets available during rollout. |
| Shipping Friday afternoon with no on-call watcher | Regressions sit unmonitored over the weekend, compounding user impact. | Deploy during staffed hours with a named release owner watching dashboards. |
| Leaving launch shortcuts permanent (report-only CSP, debug flags) | Temporary safety valves decay into permanent security/performance gaps. | Schedule a post-launch week-1 cleanup to enforce CSP and remove temporary flags. |

---

## 5. React Internals: Beneath the Abstraction

Production readiness depends on two React 19 runtime boundaries:
1. **Error Boundary & Root Hook Unwinding:** A missing root Error Boundary lets a single render throw unmount the entire React root, leaving a blank white screen. Wiring `createRoot` with `onUncaughtError` + `onCaughtError` ensures every Fiber unwind is reported to `LoggerPort`.
2. **Code-Splitting & Suspense:** `React.lazy` routes suspend the Fiber subtree until the chunk loads. If a deploy deletes old hashed chunks, the rejected chunk promise bubbles to the nearest Error Boundary—making a chunk-recovery boundary essential for zero-downtime releases.

---

## 6. Performance, Bundling & React Compiler

- **Verify the compiled output:** Run `vite build` + `vite preview` and inspect bundle chunks (`rollup-plugin-visualizer` or Vite stats) to confirm no dev-only libraries or oversized dependencies slipped in.
- **Caching matrix:** Serve `index.html` with `Cache-Control: no-cache, no-store, must-revalidate` and hashed `assets/*.js` with `public, max-age=31536000, immutable`.
- **React Compiler 1.0:** Confirm ESLint (`eslint-plugin-react-hooks` v7+) reports zero compiler bailouts on critical interactive routes before release.

---

## 7. Accessibility (a11y) & Usability

- Run an automated scan (`axe`) plus a manual **keyboard-only** pass on login, navigation, forms, and dialogs before shipping.
- Ensure every route updates `document.title`, manages focus on transitions, and provides designed **loading, empty, and error states** with clear next steps.
- In `ChecklistGateView`, `role="status"` announces remaining blockers dynamically without stealing focus.

---

## 8. Testing & Verification Patterns

### Domain Unit Test

```ts
// features/release/domain/releaseGate.test.ts
import { describe, expect, it } from "vitest";
import { canShipRelease, type ChecklistItem } from "./releaseGate";

describe("releaseGate", () => {
  it("blocks release when any blocker has not passed", () => {
    const items: ChecklistItem[] = [
      { id: "1", category: "security", label: "HTTPS enforced", isBlocker: true, passed: false },
      { id: "2", category: "performance", label: "Font subset", isBlocker: false, passed: false },
    ];
    expect(canShipRelease(items)).toBe(false);
  });
});
```

### View-Model Test with Fake `LoggerPort`

```ts
// features/release/model/useReleaseGateModel.test.ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { LoggerPort } from "../../monitoring/domain/loggerPort";
import { useReleaseGateModel } from "./useReleaseGateModel";

describe("useReleaseGateModel", () => {
  it("logs approval only when all blockers pass", () => {
    const logger: LoggerPort = { info: vi.fn(), warn: vi.fn(), error: vi.fn(), setUser: vi.fn() };
    const { result } = renderHook(() =>
      useReleaseGateModel([{ id: "sec-1", category: "security", label: "CSP live", isBlocker: true, passed: false }], logger),
    );

    act(() => {
      expect(result.current.approveRelease("sha-1")).toBe(false);
    });
    expect(logger.warn).toHaveBeenCalledWith("release.blocked", expect.any(Object));
  });
});
```

### UI Props-Only Test

```tsx
// features/release/ui/ChecklistGateView.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ChecklistGateView } from "./ChecklistGateView";

describe("ChecklistGateView", () => {
  it("disables Approve button when blockers remain", () => {
    render(
      <ChecklistGateView
        items={[{ id: "1", label: "Root Error Boundary", isBlocker: true, passed: false }]}
        readyToShip={false}
        blockerCount={1}
        onToggle={vi.fn()}
        onApprove={vi.fn()}
      />,
    );
    expect(screen.getByRole("button", { name: /approve release/i })).toBeDisabled();
    expect(screen.getByRole("status")).toHaveTextContent("1 blocker(s) remaining");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `ReactDOM.render` + manual `<meta>` / head libraries | Upgrade to `createRoot` and add Error Boundaries before production launch. |
| **React 18** | Concurrent rendering, `Suspense` code-splitting, `onRecoverableError` | Verify chunk-load Error Boundaries and hydration mismatch monitoring. |
| **React 19.3** | Native `<title>`/`<meta>` metadata, root `onCaughtError`/`onUncaughtError`, React Compiler 1.0 | Include native metadata, root hooks, and compiler lint checks in CI release gates. |

---

## 10. Security & Hardening

- **Blocker checks:** HTTPS redirect, server-side authorization on every endpoint, zero secrets in `dist/`, hidden source maps, and strict CSP/HSTS headers verified via `curl -I` on the deployed origin.
- **Supply chain:** Pin Node and package versions via `npm ci` + committed lockfile; audit dependencies and CI action permissions.
- **Data hygiene:** Confirm `noindex` on staging `robots.txt` and PII masking on all error/replay tools.

---

## 11. Real-World Case Study

A SaaS team skipped the "same artifact staging -> production" and "post-deploy smoke test" checklist items before a major release. Production rebuilt with a slightly newer minor dependency that broke a date parser on Safari, while `index.html` was cached with `max-age=3600` on the CDN. Users received mismatched HTML and JS chunks for an hour. Adopting this checklist—specifically immutable artifact promotion, `index.html` `no-cache`, and a 3-minute rollback drill—eliminated repeat deploy incidents.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you promote the exact same build artifact from staging to production?</summary>

Rebuilding for production can pull different lockfile/transitive resolutions or environment timing differences, meaning you never actually tested the exact bytes users receive. Building once and injecting runtime config guarantees staging and production run identical code.
</details>

<details>
<summary>2. What HTTP `Cache-Control` headers should `index.html` vs. hashed JS/CSS assets use?</summary>

`index.html` must use `no-cache, no-store, must-revalidate` so browsers always fetch the latest chunk manifest. Content-hashed JS/CSS assets (`app.a1b2c3.js`) should use `public, max-age=31536000, immutable`.
</details>

<details>
<summary>3. Why do stale-chunk errors happen during frontend deployments, and how do you prevent them?</summary>

Users with open tabs still reference old chunk filenames from the previous `index.html`. If a deploy deletes old assets immediately, lazy-route navigation fails with a chunk load error. Keep previous assets briefly on the CDN and wrap lazy routes in an Error Boundary that reloads once.
</details>

<details>
<summary>4. What is the difference between a blocker item and a non-blocker item in a launch checklist?</summary>

Blockers (secrets in bundle, missing HTTPS, no root Error Boundary, broken SPA fallback, unverified error monitoring) must never ship. Non-blockers can be scheduled post-launch only with an explicit owner and documented risk acceptance.
</details>

<details>
<summary>5. Why must `robots.txt` differ between staging and production?</summary>

Staging and preview URLs should serve `Disallow: /` (or `X-Robots-Tag: noindex`) so search engines never index pre-release features or test data.
</details>

<details>
<summary>6. What should happen in the first hour after a production frontend deploy?</summary>

A named owner watches `LoggerPort` error rates, new issues, CSP violation reports, chunk errors, and `TelemetryPort` p75 Web Vitals against the previous release—following a "roll back first, investigate second" rule if key metrics degrade.
</details>

<details>
<summary>7. Why is checking `curl -I` on the deployed site better than checking `vite.config.ts`?</summary>

Security headers (CSP, HSTS, `X-Content-Type-Options`), caching headers, and SPA fallback rules are enforced by your CDN, Nginx, or edge gateway—not Vite's build config.
</details>

<details>
<summary>8. How does React 19's `createRoot` improve production reliability checklists?</summary>

It provides standardized `onUncaughtError`, `onCaughtError`, and `onRecoverableError` hooks so you can verify a single central error-reporting pipeline instead of auditing dozens of ad-hoc `componentDidCatch` blocks.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Filter Incomplete Blockers by Category</summary>

Write a pure `domain/` helper `getIncompleteByCategory(items, category)` returning items that have not passed.

```ts
import type { ChecklistItem } from "./releaseGate";

export function getIncompleteByCategory(
  items: readonly ChecklistItem[],
  category: ChecklistItem["category"],
): ChecklistItem[] {
  return items.filter((item) => item.category === category && !item.passed);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Validate Evidence URLs on Passed Blockers</summary>

Write a pure function `missingEvidenceIds(items)` returning IDs of passed blockers that lack an `evidenceUrl`.

```ts
import type { ChecklistItem } from "./releaseGate";

export function missingEvidenceIds(items: readonly ChecklistItem[]): string[] {
  return items
    .filter((item) => item.isBlocker && item.passed && !item.evidenceUrl?.trim())
    .map((item) => item.id);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Fake `ReleaseProbePort` for Staging Tests</summary>

Implement a deterministic fake `ReleaseProbePort` for testing origin header checks without network calls.

```ts
import type { ProbeResult, ReleaseProbePort } from "./releaseProbePort";

export function createFakeReleaseProbe(result: ProbeResult): ReleaseProbePort {
  return {
    verifyDeployedOrigin: async () => result,
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Compute Release Readiness Percentage</summary>

Add a pure `domain/` selector `getReadinessPercent(items)` returning `0` for empty arrays and rounded percentage otherwise.

```ts
import type { ChecklistItem } from "./releaseGate";

export function getReadinessPercent(items: readonly ChecklistItem[]): number {
  if (items.length === 0) return 0;
  const passed = items.filter((item) => item.passed).length;
  return Math.round((passed / items.length) * 100);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Presentational `ReleaseStatusBadge` with Accessible Semantics</summary>

Build a `ui/` badge component that displays `Ready` or `Blocked` with explicit text and `aria-live="polite"`.

```tsx
interface ReleaseStatusBadgeProps {
  readyToShip: boolean;
  blockerCount: number;
}

export function ReleaseStatusBadge({ readyToShip, blockerCount }: ReleaseStatusBadgeProps) {
  return (
    <span
      role="status"
      aria-live="polite"
      className={`inline-flex items-center rounded-full px-3 py-1 text-xs font-semibold ${
        readyToShip ? "bg-emerald-100 text-emerald-900" : "bg-red-100 text-red-900"
      }`}
    >
      {readyToShip ? "Ready for Production" : `Blocked (${blockerCount})`}
    </span>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `useReleaseGateModel` Toggle & Approval Flow</summary>

Write a Vitest test toggling a blocker to `passed: true` and asserting `approveRelease` returns `true` and logs `release.approved`.

```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { LoggerPort } from "../../monitoring/domain/loggerPort";
import { useReleaseGateModel } from "./useReleaseGateModel";

describe("release approval flow", () => {
  it("approves after toggling the blocker", () => {
    const logger: LoggerPort = { info: vi.fn(), warn: vi.fn(), error: vi.fn(), setUser: vi.fn() };
    const { result } = renderHook(() =>
      useReleaseGateModel([{ id: "b1", category: "build", label: "CI green", isBlocker: true, passed: false }], logger),
    );

    act(() => result.current.toggleItem("b1"));
    act(() => {
      expect(result.current.approveRelease("abc123")).toBe(true);
    });
    expect(logger.info).toHaveBeenCalledWith("release.approved", { release: "abc123" });
  });
});
```
</details>

---

**Navigation:** [← Previous: 07 — Performance Monitoring](./07-performance-monitoring.md) | [Module Index](./README.md) | [Next: 09 — CSP & XSS Hardening →](./09-csp-and-xss-hardening.md)
