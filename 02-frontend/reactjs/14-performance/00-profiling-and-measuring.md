# Profiling and Measuring

- **Topic**: `14-performance`
- **React version**: React 19+ (19.2+ Performance Tracks, `<Profiler>`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<Profiler>` is a diagnostic wrapper disabled in standard production builds; React 19.2+ emits native Performance Tracks in Chrome DevTools without manual instrumentation.

---

## 1. Concept Overview

The first rule of performance engineering is simple: **you cannot fix what you have not measured.** Intuition about bottlenecks is wrong surprisingly often—a component you suspect renders in sub-millisecond time while an unsplit charting dependency or a fetch waterfall dominates load time.

```text
1. Define the problem    "typing in search lags" or "dashboard LCP > 4s"
2. Measure a baseline    production build (`vite build && vite preview`), throttled CPU/network
3. Find the bottleneck   Chrome Performance / Network panel / React Profiler / Bundle treemap
4. Change ONE thing      isolate the fix (restructure, split, or virtualize)
5. Measure again         verify improvement in the same conditions
6. Keep or revert        remove complexity that did not move the needle
```

In a layered React architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`), profiling tells you **which layer** owns the bottleneck:
- **`api/` / network**: fetch waterfalls, oversized payloads, missing compression.
- **`domain/` / `model/`**: expensive synchronous filtering/sorting or unstable view-model references.
- **`ui/`**: excessive DOM nodes, layout thrashing, or unvirtualized lists.

---

## 2. Key Mechanics & Architecture

### Core Web Vitals & Diagnostic Mapping

| Metric | Measures | "Good" Threshold | Primary Layer / Fix |
| :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | Time until main content renders | ≤ 2.5 s | `api/` + bundling ([03](./03-code-splitting-and-lazy-loading.md), [05](./05-bundle-optimization.md), [06](./06-network-performance.md)) |
| **INP** (Interaction to Next Paint) | Responsiveness from input to next frame | ≤ 200 ms | `model/` + `ui/` ([01](./01-rendering-performance.md), [08](./08-web-workers-with-react.md)) |
| **CLS** (Cumulative Layout Shift) | Visual stability during load | ≤ 0.1 | `ui/` reserved dimensions, font fallbacks |

### Lab vs. Field Data

- **Lab (Lighthouse, Chrome DevTools)**: Controlled, repeatable, ideal for debugging and A/B verifying a single change. Always test with `vite build && vite preview`, **4×–6× CPU throttling**, **Fast/Slow 4G**, and an incognito window (no extensions).
- **Field (`web-vitals`, CrUX, RUM)**: Real-world devices and networks. Use lab data to **find and fix**, and field data to **confirm it matters**.

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | `<Profiler onRender>` fires during React's **commit phase** after DOM mutations; `PerformanceObserver` runs asynchronously on browser timeline entries. |
| **Batching Semantics** | React batches multiple `setState` calls in events/promises into a single commit, so `<Profiler>` reports one combined `actualDuration` per commit. |
| **StrictMode Behavior** | Development StrictMode double-invokes renders and effects; never trust absolute millisecond timings from dev mode. |
| **React Compiler Impact** | React Compiler 1.0 adds `Memo ✨` badges in React DevTools and eliminates most "parent rendered" noise from Profiler flamegraphs. |

---

## 3. Real-World Code Examples

### Layered Telemetry & Diagnostic Subtree

Keep browser telemetry (`web-vitals`, `PerformanceObserver`) in `api/` or `shared/` adapters—never inside presentational `ui/` components.

```ts
// src/features/telemetry/domain/vitals.ts
export interface VitalMetric {
  name: "LCP" | "INP" | "CLS";
  value: number;
  id: string;
}

export function isVitalPoor(metric: VitalMetric): boolean {
  if (metric.name === "LCP") return metric.value > 2500;
  if (metric.name === "INP") return metric.value > 200;
  return metric.value > 0.1;
}
```

```ts
// src/features/telemetry/api/vitalsReporter.ts
import { onCLS, onINP, onLCP } from "web-vitals";
import type { VitalMetric } from "../domain/vitals";

export interface TelemetrySink {
  send(metric: VitalMetric): void;
}

export function createBeaconSink(endpoint: string): TelemetrySink {
  return {
    send(metric) {
      navigator.sendBeacon(endpoint, JSON.stringify(metric));
    },
  };
}

export function subscribeWebVitals(sink: TelemetrySink): void {
  const report = (m: { name: VitalMetric["name"]; value: number; id: string }) => {
    sink.send({ name: m.name, value: m.value, id: m.id });
  };
  onLCP(report);
  onINP(report);
  onCLS(report);
}
```

### Measuring Subtree Commits & Long Tasks

```tsx
// src/features/projects/model/ProfiledProjectsContainer.tsx
import { Profiler, type ProfilerOnRenderCallback } from "react";
import { ProjectsTable } from "../ui/ProjectsTable";
import { useProjectsViewModel } from "./useProjectsViewModel";

const handleRender: ProfilerOnRenderCallback = (id, phase, actualDuration) => {
  if (import.meta.env.DEV && actualDuration > 16) {
    console.warn(`[Profiler] ${id} (${phase}) took ${actualDuration.toFixed(1)}ms`);
  }
};

export function ProfiledProjectsContainer() {
  const vm = useProjectsViewModel();
  return (
    <Profiler id="ProjectsTable" onRender={handleRender}>
      <ProjectsTable items={vm.items} onSelect={vm.selectProject} />
    </Profiler>
  );
}
```

```ts
// src/shared/utils/observeLongTasks.ts
export function observeLongTasks(onLongTask: (duration: number) => void): () => void {
  if (typeof PerformanceObserver === "undefined") return () => {};
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      onLongTask(entry.duration);
    }
  });
  observer.observe({ type: "longtask", buffered: true });
  return () => observer.disconnect();
}
```

```text
Output (DevTools Console during diagnostic run):
[Profiler] ProjectsTable (mount) took 22.4ms
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Profiling a dev build for absolute timings** | Dev builds include warnings, dev-only checks, and StrictMode double-renders. | Measure absolute timings on `vite build && vite preview` with CPU throttling. |
| **Optimizing without a baseline** | Guessing leads to premature `memo` clutter while real bottlenecks remain. | Record baseline Profiler + Network traces before editing code. |
| **Treating every re-render as a bug** | Fast, small re-renders cost microseconds; React is designed for them. | Focus on slow commits or high-frequency updates on large trees. |
| **Calling `web-vitals` or `performance.mark` inside `ui/`** | Couples presentational components to browser/analytics side effects. | Keep telemetry in `api/` or `model/` wrappers; keep `ui/` pure props. |
| **Chasing a Lighthouse 100 score** | Synthetic lab scores fluctuate and ignore actual user journeys. | Pair lab diagnostics with field RUM metrics (`LCP`, `INP`, `CLS`). |
| **Changing five things at once** | Impossible to know which change helped or hurt. | Change one variable, re-measure, and revert if ineffective. |

---

## 5. React Internals: Beneath the Abstraction

- **React 19.2+ Performance Tracks**: React exposes custom scheduler and component tracks directly inside Chrome DevTools' Performance panel, aligning React render/commit phases with browser layout, paint, and long tasks (> 50 ms) on the same timeline.
- **Fiber Commit Timing**: `<Profiler>` reads `actualDuration` (time spent rendering the committed subtree) and `baseDuration` (estimated time without memoization) from the Fiber tree during the commit phase.
- **React DevTools "Why did this render?"**: Compares previous and current Fiber `memoizedProps`, `memoizedState`, and hook linked lists to report whether a render was triggered by parent render, state, props, or context.

---

## 6. Performance, Bundling & React Compiler

- **Production Profiling Build**: Standard production builds strip `<Profiler>` callbacks and DevTools hooks. Use React's `profiling` build (`react-dom/profiling`) only in staging/diagnostic environments when you need production-speed flamegraphs.
- **React Compiler 1.0 Visibility**: Components compiled by React Compiler 1.0 show a `Memo ✨` badge in React DevTools. If a component lacks the badge, check ESLint (`eslint-plugin-react-hooks` v7+) for Rules of React violations causing a compiler bailout.
- **Bundle Budget**: Watch `vite build` output and fail CI if initial chunks exceed your gzipped budget ([05](./05-bundle-optimization.md)).

---

## 7. Accessibility (a11y) & Usability

- **CLS & Layout Stability**: Unsized images, late-injected banners, or mismatched loading skeletons shift interactive buttons under a user's pointer/screen-reader focus, failing WCAG 2.2 usability expectations. Always reserve space with `width`/`height` or `aspect-ratio`.
- **Keyboard & Screen Reader Latency**: High INP (> 200 ms) makes keyboard navigation (`Tab`, `Arrow` keys) and screen-reader announcements feel broken. Profile keyboard interactions with 4× CPU throttling.

---

## 8. Testing & Verification Patterns

```ts
// src/features/telemetry/domain/vitals.test.ts
import { describe, expect, it } from "vitest";
import { isVitalPoor } from "./vitals";

describe("isVitalPoor", () => {
  it("flags INP above 200ms as poor", () => {
    expect(isVitalPoor({ name: "INP", value: 240, id: "v1" })).toBe(true);
    expect(isVitalPoor({ name: "INP", value: 120, id: "v2" })).toBe(false);
  });
});
```

```ts
// src/features/telemetry/api/vitalsReporter.test.ts
import { describe, expect, it, vi } from "vitest";
import type { TelemetrySink } from "./vitalsReporter";

describe("TelemetrySink contract", () => {
  it("accepts a fake sink without browser beacon calls", () => {
    const sent: string[] = [];
    const fakeSink: TelemetrySink = {
      send: vi.fn((m) => sent.push(m.name)),
    };
    fakeSink.send({ name: "LCP", value: 1800, id: "m1" });
    expect(sent).toEqual(["LCP"]);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy `<Profiler>`; FID was the primary responsiveness metric | DevTools Profiler required manual correlation with Chrome timeline. |
| **React 18** | Concurrent rendering; `useTransition` splits urgent vs. non-urgent work | INP replaced FID (2024); measure full interaction-to-paint latency. |
| **React 19 (19.2–19.3)** | Native DevTools Performance Tracks (19.2+); React Compiler 1.0 `Memo ✨` | Prefer Performance Tracks + `web-vitals` over ad-hoc console timers. |

---

## 10. Security & Hardening

- **No Sensitive Data in Telemetry**: Never serialize PII, auth tokens, or full query strings inside `sendBeacon` performance payloads.
- **Private Source Maps**: Keep production source maps private (upload to error/RUM monitoring only) so stack traces in profiling/telemetry don't expose proprietary source publicly.

---

## 11. Real-World Case Study

**Scenario**: A team notices typing in a dashboard search bar feels sluggish. Instead of guessing and wrapping every table cell in `memo`, they:
1. Build with `vite build && vite preview` and enable 4× CPU throttling.
2. Record the typing interaction in Chrome Performance + React DevTools Profiler.
3. Discover a 90 ms Long Task in `model/useDashboardViewModel` synchronously sorting 15,000 rows on every keystroke, plus `ui/DataTable` rendering all 15,000 DOM nodes.
4. Fix the data structure + virtualize the table ([04](./04-virtualization.md)), then re-measure to confirm Long Tasks disappear.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you never trust absolute timings from a React development build?</summary>

Development builds run extra prop/key/hook validations, emit console warnings, and double-invoke renders and effects under `<StrictMode>`. Always measure absolute timings against a production build (`vite build && vite preview`) with CPU throttling enabled.
</details>

<details>
<summary>2. What is the difference between LCP, INP, and CLS, and what causes each?</summary>

**LCP** measures loading speed of the largest above-the-fold element (fixed via bundle splitting, caching, image priority). **INP** measures interaction responsiveness to the next painted frame (fixed via smaller renders, transitions, Web Workers). **CLS** measures unexpected layout shifts (fixed via explicit image/skeleton dimensions).
</details>

<details>
<summary>3. When do you use Chrome's Performance panel vs. React DevTools Profiler?</summary>

Use the **React DevTools Profiler** to learn *which* components rendered, *how many times*, and *why* (props, state, context, parent). Use **Chrome's Performance panel** on a production build to see main-thread truth: Long Tasks (> 50 ms), scripting vs. layout/paint, and React 19.2+ Performance Tracks.
</details>

<details>
<summary>4. What is a Long Task and why does the 50 ms threshold matter?</summary>

Any main-thread task taking longer than 50 ms blocks input event handling, preventing the browser from hitting 60fps (16.6 ms/frame) and pushing INP toward poor thresholds (> 200 ms).
</details>

<details>
<summary>5. How does `<Profiler>` work and should it stay in production?</summary>

`<Profiler id="..." onRender={...}>` measures render and commit durations for its subtree during the commit phase. It adds overhead and is stripped in standard production builds, so use it as a diagnostic tool or with a dedicated profiling build.
</details>

<details>
<summary>6. Why is lab data (Lighthouse) insufficient on its own?</summary>

Lighthouse runs on a single synthetic device/network profile on initial load. It cannot capture post-login interactions, real-world low-end Android devices, or actual user navigation paths—which is why field RUM via `web-vitals` is essential.
</details>

<details>
<summary>7. How do you detect unused JavaScript in Chrome DevTools?</summary>

Open the **Coverage** tab (`More tools -> Coverage`), reload and interact with the page, and inspect the percentage of unused bytes per chunk—this highlights code that should be tree-shaken or lazy-loaded.
</details>

<details>
<summary>8. What does the `Memo ✨` badge in React DevTools indicate?</summary>

It indicates that React Compiler 1.0 successfully analyzed and auto-memoized that component or hook at build time.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a Pure Vital Threshold Checker</summary>

Write a pure `domain/` helper `classifyVital(metric)` returning `"good" | "needs-improvement" | "poor"` for `LCP`, `INP`, and `CLS`.

```ts
// src/features/telemetry/domain/classifyVital.ts
export type VitalRating = "good" | "needs-improvement" | "poor";

export function classifyVital(name: "LCP" | "INP" | "CLS", value: number): VitalRating {
  if (name === "LCP") return value <= 2500 ? "good" : value <= 4000 ? "needs-improvement" : "poor";
  if (name === "INP") return value <= 200 ? "good" : value <= 500 ? "needs-improvement" : "poor";
  return value <= 0.1 ? "good" : value <= 0.25 ? "needs-improvement" : "poor";
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Dev-Only Profiler Wrapper</summary>

Wrap a presentational `MetricsList` component in `<Profiler>` inside a `model/` container so `ui/MetricsList.tsx` stays completely unaware of profiling.

```tsx
// src/features/telemetry/model/MetricsContainer.tsx
import { Profiler } from "react";
import { MetricsList, type MetricItem } from "../ui/MetricsList";

export function MetricsContainer({ items }: { items: MetricItem[] }) {
  return (
    <Profiler
      id="MetricsList"
      onRender={(id, phase, actualDuration) => {
        if (import.meta.env.DEV) console.debug(`${id}:${phase}=${actualDuration.toFixed(1)}ms`);
      }}
    >
      <MetricsList items={items} />
    </Profiler>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a `performance.mark` Timing Helper</summary>

Create a pure utility that measures synchronous work with `performance.mark` / `performance.measure` and returns both the result and duration.

```ts
// src/shared/utils/measureSync.ts
export function measureSync<T>(label: string, fn: () => T): { result: T; durationMs: number } {
  const start = `${label}-start`;
  const end = `${label}-end`;
  performance.mark(start);
  const result = fn();
  performance.mark(end);
  const entry = performance.measure(label, start, end);
  return { result, durationMs: entry.duration };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Test a `TelemetrySink` Adapter with Vitest</summary>

Write a Vitest unit test verifying that `subscribeWebVitals` can be tested with an injected fake sink without hitting `/analytics`.

```ts
// src/features/telemetry/api/sink.test.ts
import { describe, expect, it } from "vitest";
import type { TelemetrySink } from "./vitalsReporter";

it("records metrics into an in-memory fake sink", () => {
  const recorded: string[] = [];
  const fake: TelemetrySink = { send: (m) => recorded.push(`${m.name}:${m.value}`) };
  fake.send({ name: "CLS", value: 0.02, id: "c1" });
  expect(recorded).toEqual(["CLS:0.02"]);
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Detect Long Tasks with Cleanup Hook in `shared/dom-hooks`</summary>

Create a neutral `useLongTaskMonitor` hook in `shared/dom-hooks/` that reports tasks exceeding a threshold without any business logic.

```ts
// src/shared/dom-hooks/useLongTaskMonitor.ts
import { useEffect } from "react";

export function useLongTaskMonitor(thresholdMs: number, onExceed: (duration: number) => void): void {
  useEffect(() => {
    if (typeof PerformanceObserver === "undefined") return;
    const observer = new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (entry.duration >= thresholdMs) onExceed(entry.duration);
      }
    });
    observer.observe({ type: "longtask", buffered: true });
    return () => observer.disconnect();
  }, [thresholdMs, onExceed]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Diagnostic Checklist for a Slow Dashboard</summary>

Write a diagnostic plan for a dashboard with LCP = 4.2 s and INP = 380 ms:
1. Run `vite build && vite preview` + Chrome Network panel to see if LCP is blocked by a large JS chunk or API waterfall.
2. Run `rollup-plugin-visualizer` to spot oversized dependencies in the entry chunk.
3. Record typing/filtering in Chrome Performance (4× CPU) to isolate > 50 ms Long Tasks.
4. Use React Profiler ("Record why each component rendered") to distinguish wasted parent re-renders from genuinely expensive `domain/` calculations.
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Rendering Performance →](./01-rendering-performance.md)
