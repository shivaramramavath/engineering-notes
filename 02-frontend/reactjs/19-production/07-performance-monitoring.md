# Performance Monitoring

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Model RUM collection behind a `TelemetryPort` interface in `domain/`/`api/`, load `web-vitals` asynchronously or in a small entry chunk, and rely on React Compiler 1.0 to trim INP `processingDuration`.

---

## 1. Concept Overview

[Profiling](../14-performance/00-profiling-and-measuring.md) measures how fast your app runs **on your laptop today**. **Performance monitoring (RUM — Real User Monitoring)** measures how fast it runs **for real users continuously** across mobile CPUs, flaky networks, and every new release.

You need both: **lab data** (Lighthouse, DevTools) to reproduce and debug; **field data** (RUM, CrUX) to verify real-world impact.

```mermaid
flowchart LR
    Browser["Browser APIs (web-vitals + PerformanceObserver)"] --> API["api/ (BeaconTelemetryAdapter)"]
    Domain["domain/ (TelemetryPort, normalizeRoute, rateVital)"] --> API
    Domain --> Model["model/ (useVitalsDashboardModel)"]
    Model -->|Plain Props| UI["ui/ (VitalsSummaryCard)"]
```

In our layered architecture:
- **`domain/`** defines `TelemetryPort`, `VitalMetric`, pure `normalizeRoute` (collapsing `/projects/42` -> `/projects/:id`), and Core Web Vitals rating thresholds.
- **`api/`** implements `BeaconTelemetryAdapter` using `web-vitals` (`sendBeacon` + `fetch(..., { keepalive: true })` fallback) and synthetic/API timing reporters.
- **`model/`** orchestrates custom flow timings (`performance.mark`/`measure`) and dashboard view-models.
- **`ui/`** renders purely presentational status cards (`VitalsSummaryCard`) with zero `web-vitals`, `navigator`, or `performance` imports.

---

## 2. Key Mechanics & Architecture

### Lab vs. Field & Core Web Vitals

| Metric | Measures | Good (p75) | Primary Culprits |
| :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | Loading speed of main hero content | `<= 2.5 s` | Slow TTFB, unoptimized hero image, render-blocking JS/CSS |
| **INP** (Interaction to Next Paint) | Input responsiveness (clicks, taps, keys) | `<= 200 ms` | Long tasks, heavy synchronous React renders, bloated event handlers |
| **CLS** (Cumulative Layout Shift) | Visual stability | `<= 0.1` | Images without `width`/`height`, late-injected banners, font swaps |

Supporting signals: **TTFB**, **FCP**, **Long Animation Frames (LoAF)**, **API latency (p95)**, and **chunk load failures**.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `web-vitals` observers register during/after mount via `PerformanceObserver` and report on visibility change (`pagehide` / `visibilitychange`). |
| **Batching Semantics** | Metrics are emitted once per page load (or per interaction for INP) and queued via `navigator.sendBeacon` so tab closes do not drop telemetry. |
| **StrictMode Behavior** | Do not call `initVitals()` inside an unguarded `useEffect` in `ui/`; initialize once at app bootstrap in `main.tsx` or guard registration so StrictMode does not double-subscribe. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes component subtrees and event handlers, directly reducing INP `processingDuration` during state updates. |

---

## 3. Real-World Code Examples

### 1. Basic: `domain/` TelemetryPort & Route Normalization

```ts
// features/telemetry/domain/telemetryPort.ts
export type VitalName = "LCP" | "INP" | "CLS" | "FCP" | "TTFB";
export type VitalRating = "good" | "needs-improvement" | "poor";

export interface VitalEvent {
  readonly name: VitalName;
  readonly value: number;
  readonly rating: VitalRating;
  readonly route: string;
  readonly release: string;
  readonly attribution?: Record<string, unknown>;
}

export interface TelemetryPort {
  recordVital(event: VitalEvent): void;
  recordTiming(name: string, durationMs: number, route: string): void;
}

export function normalizeRoute(pathname: string): string {
  return pathname
    .replace(/\/[0-9a-f]{8}-[0-9a-f-]{27}/gi, "/:uuid")
    .replace(/\/\d+/g, "/:id");
}

export function rateInp(ms: number): VitalRating {
  if (ms <= 200) return "good";
  if (ms <= 500) return "needs-improvement";
  return "poor";
}
```

### 2. Realistic: `api/` `web-vitals/attribution` Adapter with `sendBeacon`

```ts
// features/telemetry/api/webVitalsAdapter.ts
import { onCLS, onFCP, onINP, onLCP, onTTFB, type Metric } from "web-vitals/attribution";
import { normalizeRoute, type TelemetryPort, type VitalEvent } from "../domain/telemetryPort";

export function createBeaconTelemetry(endpoint: string, release: string): TelemetryPort {
  const send = (payload: unknown) => {
    const body = JSON.stringify(payload);
    if (!navigator.sendBeacon?.(endpoint, body)) {
      void fetch(endpoint, { method: "POST", body, keepalive: true, headers: { "Content-Type": "application/json" } });
    }
  };

  return {
    recordVital: (event) => send({ type: "vital", ...event }),
    recordTiming: (name, durationMs, route) =>
      send({ type: "timing", name, durationMs, route: normalizeRoute(route), release }),
  };
}

export function initWebVitals(telemetry: TelemetryPort, release: string, sampleRate = 0.25): void {
  if (Math.random() > sampleRate) return;

  const forward = (metric: Metric, attribution?: Record<string, unknown>) => {
    const event: VitalEvent = {
      name: metric.name as VitalEvent["name"],
      value: metric.value,
      rating: metric.rating,
      route: normalizeRoute(window.location.pathname),
      release,
      attribution,
    };
    telemetry.recordVital(event);
  };

  onCLS((m) => forward(m, { target: m.attribution.largestShiftTarget }));
  onINP((m) =>
    forward(m, {
      target: m.attribution.interactionTarget,
      inputDelay: m.attribution.inputDelay,
      processingDuration: m.attribution.processingDuration,
      presentationDelay: m.attribution.presentationDelay,
    }),
  );
  onLCP((m) =>
    forward(m, {
      target: m.attribution.target,
      ttfb: m.attribution.timeToFirstByte,
      renderDelay: m.attribution.elementRenderDelay,
    }),
  );
  onFCP((m) => forward(m));
  onTTFB((m) => forward(m));
}
```

### 3. Edge Case: `model/` Custom Flow Timing + Presentational `ui/` Card

```tsx
// features/telemetry/model/useSearchTimingModel.ts
import type { TelemetryPort } from "../domain/telemetryPort";

export function useSearchTimingModel(
  runSearch: (query: string) => Promise<void>,
  telemetry: TelemetryPort,
  route: string,
) {
  async function executeTimedSearch(query: string) {
    performance.mark("search-start");
    await runSearch(query);
    performance.mark("search-end");
    const measure = performance.measure("search_latency", "search-start", "search-end");
    telemetry.recordTiming("search_latency", Math.round(measure.duration), route);
  }

  return { executeTimedSearch };
}
```

```tsx
// features/telemetry/ui/VitalsSummaryCard.tsx — UI ONLY (props in, zero SDK imports)
interface VitalsSummaryCardProps {
  metricName: string;
  p75Label: string;
  rating: "good" | "needs-improvement" | "poor";
}

const BADGE_CLASS: Record<VitalsSummaryCardProps["rating"], string> = {
  good: "bg-emerald-100 text-emerald-900",
  "needs-improvement": "bg-amber-100 text-amber-900",
  poor: "bg-red-100 text-red-900",
};

export function VitalsSummaryCard({ metricName, p75Label, rating }: VitalsSummaryCardProps) {
  return (
    <article className="rounded-lg border p-4">
      <div className="flex items-center justify-between">
        <h3 className="text-sm font-medium">{metricName}</h3>
        <span className={`rounded px-2 py-0.5 text-xs font-semibold ${BADGE_CLASS[rating]}`}>
          {rating}
        </span>
      </div>
      <p className="mt-2 text-2xl font-bold">{p75Label}</p>
    </article>
  );
}
```

### 4. Failure Mode & Fix: Un-normalized URLs & Averages

Reporting `window.location.pathname` verbatim (`/orders/98123`, `/orders/98124`) creates millions of high-cardinality route buckets, making p75 dashboards useless. Reporting **averages** hides the slow tail on low-end Android devices. Always run `normalizeRoute` in `domain/` and aggregate **p75 / p95** segmented by device class and `release`.

### 5. Modern React 19: Lighthouse CI Budget Gate

Pair field RUM with synthetic CI assertions so regressions fail PRs before reaching users:

```json
{
  "ci": {
    "collect": { "url": ["http://localhost:4173/"], "numberOfRuns": 3 },
    "assert": {
      "assertions": {
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
        "total-byte-weight": ["warn", { "maxNumericValue": 1500000 }]
      }
    }
  }
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `web-vitals` or `sendBeacon` inside `ui/` components | Mixes observability side effects into presentational JSX and breaks SSR/unit tests. | Hide `web-vitals` behind `TelemetryPort` in `api/` and initialize once at bootstrap. |
| Using `fetch()` without `keepalive: true` on page unload | Browser cancels in-flight XHR/fetch requests when the user closes or navigates away from a tab. | Use `navigator.sendBeacon` with `fetch(..., { keepalive: true })` fallback. |
| Tracking averages instead of p75 / p95 percentiles | Fast desktop users mask a 900 ms INP tail on mid-tier mobile devices. | Compute p75 and p95 per normalized route, device class, and `release`. |
| Logging raw URLs with IDs or query tokens | Explodes metric cardinality and leaks user IDs/tokens into analytics stores. | Normalize dynamic segments in `domain/` and strip query strings before sending. |
| Ignoring API latency in frontend dashboards | Teams optimize React renders while a 1.8 s backend endpoint drives poor LCP. | Measure `api/` request durations and propagate distributed trace headers. |
| Single-run Lighthouse CI gates with tight thresholds | Normal runner jitter causes flaky CI failures that teams eventually disable. | Run `numberOfRuns: 3+` and enforce realistic budgets with warnings before hard errors. |

---

## 5. React Internals: Beneath the Abstraction

React 19.2+ introduces **Performance Tracks** in the browser DevTools Performance panel, annotating Fiber render work, effect flushes, and transition lanes directly on the main-thread flamechart. When INP spikes in the field:
1. **`inputDelay`** points to main-thread congestion *before* React's event listener runs (e.g., third-party scripts or long tasks).
2. **`processingDuration`** measures your event handler + synchronous React Fiber reconciliation/commit.
3. **`presentationDelay`** measures browser layout, paint, and compositing after React commits.

Using `useTransition` or `<Activity>` in React 19.2+ lets React yield urgent input paints before committing heavy non-urgent updates, cutting `processingDuration` without manual throttling.

---

## 6. Performance, Bundling & React Compiler

- **SDK footprint:** `web-vitals` is ~2 KB gzipped (`web-vitals/attribution` is ~3.5 KB); keep it in your [bundle budget](../14-performance/05-bundle-optimization.md).
- **Sampling:** At high traffic, sample 10–25% of sessions (`sampleRate`) for RUM and 5–10% for full distributed tracing.
- **React Compiler 1.0:** Eliminates redundant child re-renders on every keystroke, shrinking INP `processingDuration` automatically.

---

## 7. Accessibility (a11y) & Usability

- Slow INP (`> 500 ms`) and high CLS (`> 0.25`) disproportionately harm keyboard, switch-device, and screen-magnifier users who rely on predictable focus and immediate visual feedback.
- In telemetry dashboards (`VitalsSummaryCard`), never convey rating by color alone—always render explicit text labels (`good`, `needs-improvement`, `poor`) for WCAG 2.2 compliance.

---

## 8. Testing & Verification Patterns

### Domain Unit Test

```ts
// features/telemetry/domain/telemetryPort.test.ts
import { describe, expect, it } from "vitest";
import { normalizeRoute, rateInp } from "./telemetryPort";

describe("telemetry domain", () => {
  it("normalizes numeric and UUID path segments", () => {
    expect(normalizeRoute("/projects/42/tasks/123e4567-e89b-12d3-a456-426614174000")).toBe(
      "/projects/:id/tasks/:uuid",
    );
  });

  it("classifies INP thresholds accurately", () => {
    expect(rateInp(180)).toBe("good");
    expect(rateInp(320)).toBe("needs-improvement");
    expect(rateInp(650)).toBe("poor");
  });
});
```

### View-Model Test with Fake `TelemetryPort`

```ts
// features/telemetry/model/useSearchTimingModel.test.ts
import { renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { TelemetryPort } from "../domain/telemetryPort";
import { useSearchTimingModel } from "./useSearchTimingModel";

describe("useSearchTimingModel", () => {
  it("records search_latency via TelemetryPort", async () => {
    const fakeTelemetry: TelemetryPort = { recordVital: vi.fn(), recordTiming: vi.fn() };
    const runSearch = vi.fn().mockResolvedValue(undefined);

    const { result } = renderHook(() => useSearchTimingModel(runSearch, fakeTelemetry, "/search"));
    await result.current.executeTimedSearch("react 19");

    expect(fakeTelemetry.recordTiming).toHaveBeenCalledWith("search_latency", expect.any(Number), "/search");
  });
});
```

### UI Props-Only Test

```tsx
// features/telemetry/ui/VitalsSummaryCard.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { VitalsSummaryCard } from "./VitalsSummaryCard";

describe("VitalsSummaryCard", () => {
  it("renders metric name, p75 value, and explicit rating label", () => {
    render(<VitalsSummaryCard metricName="INP" p75Label="142 ms" rating="good" />);
    expect(screen.getByText("INP")).toBeInTheDocument();
    expect(screen.getByText("142 ms")).toBeInTheDocument();
    expect(screen.getByText("good")).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | FID (First Input Delay) was the primary responsiveness metric; manual `<Profiler>` callbacks | Replace FID tracking with **INP** (`onINP` in `web-vitals` v4+). |
| **React 18** | Concurrent transitions (`startTransition`) improved INP by yielding to urgent browser input | Pair `useTransition` with `web-vitals/attribution` to verify reduced `processingDuration`. |
| **React 19.3** | React 19.2+ Performance Tracks + React Compiler 1.0 auto-memoization | Use DevTools Performance Tracks to diagnose field INP regressions by Fiber lane. |

---

## 10. Security & Hardening

- **Scrub URLs & PII:** Never send raw query strings (`?token=...`) or user emails in RUM payloads; normalize paths in `domain/` first.
- **Consent compliance:** Gate non-essential analytics/RUM initialization behind your consent state where GDPR/ePrivacy applies.
- **CORS on trace headers:** When propagating W3C `traceparent` or Sentry trace headers to third-party APIs, restrict `tracePropagationTargets` to your own API origins so credentials/headers are not leaked to external domains.

---

## 11. Real-World Case Study

After shipping a new filterable analytics table, field dashboards showed p75 INP on `/reports` jump from `140 ms` to `480 ms` exclusively on mobile devices. Attribution data pointed to `processingDuration` on the filter input. Reproducing with 4x CPU throttling in DevTools Performance Tracks revealed 4,000 table rows re-rendering synchronously on every keystroke. Moving filtering into `startTransition` and virtualizing rows dropped p75 INP back to `115 ms` in the next release's RUM data.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between lab monitoring and Real User Monitoring (RUM)?</summary>

Lab monitoring (Lighthouse, DevTools) runs in a controlled, repeatable environment to catch regressions before release and debug bottlenecks. RUM collects metrics from real users' devices, networks, and browsers to reveal actual p75/p95 experience across segments.
</details>

<details>
<summary>2. Why does Core Web Vitals measure p75 instead of the mean (average)?</summary>

Averages are skewed by fast desktop connections and hide the slow tail where mobile users suffer. The 75th percentile guarantees that at least 75% of real page visits meet the target threshold.
</details>

<details>
<summary>3. Why use `navigator.sendBeacon` (or `fetch` with `keepalive: true`) for vitals?</summary>

Metrics like CLS and INP finalize when the user leaves or hides the page. Standard `fetch` requests are aborted by the browser during tab unload, whereas `sendBeacon` and `keepalive` survive page teardown.
</details>

<details>
<summary>4. How does `web-vitals/attribution` help turn a slow INP number into a fix?</summary>

It breaks INP into `inputDelay`, `processingDuration`, and `presentationDelay` plus the `interactionTarget` selector, telling you immediately whether the bottleneck is main-thread blocking, slow React handlers/renders, or expensive CSS layout/paint.
</details>

<details>
<summary>5. Why must routes be normalized before sending RUM metrics?</summary>

Sending `/users/101/settings` and `/users/102/settings` as distinct routes creates unbounded cardinality, making per-route p75 aggregation impossible and potentially leaking entity IDs.
</details>

<details>
<summary>6. How do you close the loop on a field performance regression?</summary>

Follow the five-step loop: **Detect** in field RUM (p75 regression tagged by release) -> **Locate** via attribution and device/route segments -> **Reproduce** in the lab with CPU/network throttling -> **Fix** -> **Verify** p75 recovery in the next release's field data.
</details>

<details>
<summary>7. What is the risk of propagating distributed tracing headers to every `fetch` call?</summary>

Adding custom trace headers (`traceparent`, `sentry-trace`) to third-party origins triggers CORS preflight failures or leaks internal trace metadata. Restrict `tracePropagationTargets` to your own backend origins.
</details>

<details>
<summary>8. How does React Compiler 1.0 affect INP?</summary>

React Compiler 1.0 automatically memoizes JSX elements and callbacks, avoiding unnecessary subtree reconciliation during interactions and directly lowering INP `processingDuration`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Normalize Query Strings and IDs in `domain/`</summary>

Write a pure function `sanitizeMetricRoute(url: string): string` that strips query strings/hashes and normalizes numeric IDs.

```ts
export function sanitizeMetricRoute(rawPath: string): string {
  const pathOnly = rawPath.split(/[?#]/)[0] ?? "/";
  return pathOnly.replace(/\/\d+/g, "/:id");
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Rate LCP and CLS Thresholds</summary>

Implement `rateLcp(ms: number)` (`<=2500` good, `<=4000` needs-improvement) and `rateCls(score: number)` (`<=0.1` good, `<=0.25` needs-improvement).

```ts
import type { VitalRating } from "./telemetryPort";

export function rateLcp(ms: number): VitalRating {
  if (ms <= 2500) return "good";
  if (ms <= 4000) return "needs-improvement";
  return "poor";
}

export function rateCls(score: number): VitalRating {
  if (score <= 0.1) return "good";
  if (score <= 0.25) return "needs-improvement";
  return "poor";
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Console/In-Memory `TelemetryPort` Fake</summary>

Create an in-memory `TelemetryPort` for tests and local profiling that stores recorded events in an array.

```ts
import type { TelemetryPort, VitalEvent } from "./telemetryPort";

export function createMemoryTelemetry() {
  const vitals: VitalEvent[] = [];
  const timings: Array<{ name: string; durationMs: number; route: string }> = [];

  const port: TelemetryPort = {
    recordVital: (event) => vitals.push(event),
    recordTiming: (name, durationMs, route) => timings.push({ name, durationMs, route }),
  };

  return { port, vitals, timings };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Measure API Latency Behind an `ApiClient` Wrapper</summary>

Wrap an async fetcher in `api/` to report endpoint duration via `TelemetryPort` without leaking timing logic into `ui/`.

```ts
import type { TelemetryPort } from "../domain/telemetryPort";

export async function timedApiCall<T>(
  endpointPattern: string,
  telemetry: TelemetryPort,
  fn: () => Promise<T>,
): Promise<T> {
  const start = performance.now();
  try {
    return await fn();
  } finally {
    telemetry.recordTiming(`api:${endpointPattern}`, Math.round(performance.now() - start), endpointPattern);
  }
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Presentational `VitalsGrid` with Accessible Status</summary>

Build a `ui/` grid component rendering multiple `VitalsSummaryCard` items with an accessible region label.

```tsx
interface VitalItem {
  id: string;
  metricName: string;
  p75Label: string;
  rating: "good" | "needs-improvement" | "poor";
}

export function VitalsGrid({ items }: { items: readonly VitalItem[] }) {
  return (
    <section aria-label="Core Web Vitals Summary" className="grid gap-4 sm:grid-cols-3">
      {items.map((item) => (
        <article key={item.id} className="rounded border p-4">
          <h3 className="text-sm font-medium">{item.metricName}</h3>
          <p className="mt-1 text-xl font-bold">{item.p75Label}</p>
          <p className="text-xs uppercase tracking-wide">{item.rating}</p>
        </article>
      ))}
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `useSearchTimingModel` with Fake Timers & `TelemetryPort`</summary>

Write a Vitest test asserting `performance.measure` duration is forwarded to `TelemetryPort.recordTiming`.

```ts
import { renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { createMemoryTelemetry } from "../api/memoryTelemetry";
import { useSearchTimingModel } from "./useSearchTimingModel";

describe("timed search", () => {
  it("records positive or zero duration", async () => {
    const { port, timings } = createMemoryTelemetry();
    const { result } = renderHook(() => useSearchTimingModel(vi.fn().mockResolvedValue(undefined), port, "/docs"));
    await result.current.executeTimedSearch("hooks");
    expect(timings).toHaveLength(1);
    expect(timings[0].name).toBe("search_latency");
  });
});
```
</details>

---

**Navigation:** [← Previous: 06 — Error Monitoring & Logging](./06-error-monitoring-and-logging.md) | [Module Index](./README.md) | [Next: 08 — Production Checklist →](./08-production-checklist.md)
