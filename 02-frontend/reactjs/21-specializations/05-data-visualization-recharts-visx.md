# Data Visualization in React: Recharts vs. Visx

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes chart prop objects and custom tooltip callbacks; Visx (`@visx/*`) tree-shakes per package while Recharts (`recharts` v2.15+) bundles D3 modules internally (~45 KB gzipped).

---

## 1. Concept Overview

Visualizing data in React means choosing a rendering primitive and a level of abstraction:

1. **SVG (Scalable Vector Graphics)**: Declarative DOM nodes (`<svg>`, `<path>`, `<rect>`). Native React events (`onClick`, `onPointerEnter`), CSS styling, and DevTools inspection. Ideal up to ~2,000 elements.
2. **HTML5 Canvas**: Imperative bitmap drawing. Fast for 10,000+ points, but requires manual hit-testing and an accessible DOM fallback.
3. **WebGL**: GPU-accelerated rendering for 100,000+ live points.

**Recharts** provides batteries-included composite components (`<AreaChart>`, `<XAxis>`, `<Tooltip>`), whereas **Visx** (Airbnb) provides headless D3 math primitives (`@visx/scale`, `@visx/shape`) rendered as React SVG elements.

```mermaid
flowchart LR
    API["api/: MetricsApiClient"] --> Model["model/: useRevenueChartViewModel"]
    Domain["domain/: normalizeMetrics & Zod schema"] --> Model
    State["state/: timeframe & activeMetric"] --> Model
    Model -->|ChartPoint[] + callbacks| UI["ui/: RevenueChartView (Recharts / Visx)"]
```

In our layered architecture, **data fetching, Zod validation, scale domain clamping, and series aggregation live in `api/` and `domain/`**. The `ui/` chart component receives plain data arrays and emits `onSelectPoint(id)`—it never fetches data or imports `domain/` rules.

---

## 2. Key Mechanics & Architecture

| Dimension | Recharts (`recharts`) | Visx (`@visx/*`) |
| :--- | :--- | :--- |
| **Philosophy** | Batteries-included composite charts | Headless D3 primitives in React JSX |
| **Customization** | Props and custom slot components | 100% control over SVG nodes and scales |
| **Bundle Footprint** | ~45 KB gzipped | Modular (`@visx/scale` + `@visx/shape` ~12 KB) |
| **Best Used For** | Standard SaaS dashboards | Bespoke financial/scientific visualizations |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | SVG DOM elements commit during React's normal commit phase; `<ResponsiveContainer>` measures via `ResizeObserver` in a passive/layout effect. |
| **Batching Semantics** | Hover/brush updates inside React state batch normally in React 19; high-frequency crosshair tracking should stay in refs or `useTransition` to avoid jank. |
| **StrictMode Behavior** | Double-invoked effects expose uncleaned `ResizeObserver` instances or D3 imperative mutations if not properly disconnected in cleanup. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `data` transformations and `<Tooltip content={...} />` props, preventing Recharts from tearing down SVG animations on parent re-renders. |

---

## 3. Real-World Code Examples

### 3.1 `domain/` — Pure Schema & Series Aggregation (No React)

```ts
// src/features/analytics/domain/revenueMetrics.ts
import { z } from 'zod';

export const RawMetricSchema = z.object({
  month: z.string().min(1),
  revenue: z.number().nonnegative(),
  expenses: z.number().nonnegative(),
});

export type RawMetric = z.infer<typeof RawMetricSchema>;

export interface ChartMetricPoint {
  readonly label: string;
  readonly revenue: number;
  readonly expenses: number;
  readonly netMarginPct: number;
}

export function toChartSeries(rows: readonly RawMetric[]): ChartMetricPoint[] {
  return rows.map((row) => {
    const parsed = RawMetricSchema.parse(row);
    const margin =
      parsed.revenue === 0
        ? 0
        : Math.round(((parsed.revenue - parsed.expenses) / parsed.revenue) * 100);
    return {
      label: parsed.month,
      revenue: parsed.revenue,
      expenses: parsed.expenses,
      netMarginPct: margin,
    };
  });
}
```

### 3.2 `api/` & `model/` — Fake Client & View-Model Hook

```ts
// src/features/analytics/api/metricsClient.ts
import type { RawMetric } from '../domain/revenueMetrics';

export interface MetricsApiClient {
  fetchMonthlyRevenue(range: '6m' | '12m'): Promise<RawMetric[]>;
}

export function createFakeMetricsClient(): MetricsApiClient {
  const seed: RawMetric[] = [
    { month: 'Jan', revenue: 42000, expenses: 28000 },
    { month: 'Feb', revenue: 49000, expenses: 31000 },
    { month: 'Mar', revenue: 62000, expenses: 35000 },
    { month: 'Apr', revenue: 58000, expenses: 33000 },
  ];
  return {
    async fetchMonthlyRevenue(range) {
      return range === '6m' ? seed : [...seed, { month: 'May', revenue: 71000, expenses: 40000 }];
    },
  };
}
```

```ts
// src/features/analytics/model/useRevenueChartViewModel.ts
import { useState, useTransition } from 'react';
import { useQuery } from '@tanstack/react-query';
import type { MetricsApiClient } from '../api/metricsClient';
import { toChartSeries } from '../domain/revenueMetrics';

export function useRevenueChartViewModel(client: MetricsApiClient) {
  const [range, setRange] = useState<'6m' | '12m'>('6m');
  const [selectedMonth, setSelectedMonth] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  const { data = [], isLoading } = useQuery({
    queryKey: ['metrics', range],
    queryFn: () => client.fetchMonthlyRevenue(range),
    select: toChartSeries,
  });

  const changeRange = (next: '6m' | '12m') => {
    startTransition(() => setRange(next));
  };

  return {
    points: data,
    range,
    selectedMonth,
    isLoading: isLoading || isPending,
    onChangeRange: changeRange,
    onSelectMonth: setSelectedMonth,
  };
}
```

### 3.3 `ui/` — Presentational Recharts & Visx Views (Props Only)

```tsx
// src/features/analytics/ui/RevenueChartView.tsx
import {
  ResponsiveContainer,
  AreaChart,
  Area,
  XAxis,
  YAxis,
  Tooltip,
  CartesianGrid,
} from 'recharts';

export interface RevenuePointProps {
  readonly label: string;
  readonly revenue: number;
  readonly expenses: number;
  readonly netMarginPct: number;
}

interface RevenueChartViewProps {
  points: readonly RevenuePointProps[];
  range: '6m' | '12m';
  isLoading: boolean;
  onChangeRange: (next: '6m' | '12m') => void;
  onSelectMonth: (month: string) => void;
}

export function RevenueChartView({
  points,
  range,
  isLoading,
  onChangeRange,
  onSelectMonth,
}: RevenueChartViewProps) {
  return (
    <section aria-label="Monthly revenue and expenses" className="rounded-xl border p-4">
      <div className="mb-3 flex items-center justify-between">
        <h2 className="text-base font-semibold">Revenue vs. Expenses</h2>
        <div role="group" aria-label="Date range" className="flex gap-2">
          {(['6m', '12m'] as const).map((option) => (
            <button
              key={option}
              type="button"
              aria-pressed={range === option}
              onClick={() => onChangeRange(option)}
              className="rounded border px-2 py-1 text-xs"
            >
              {option.toUpperCase()}
            </button>
          ))}
        </div>
      </div>

      {isLoading ? (
        <p role="status" className="text-sm text-slate-500">Loading chart…</p>
      ) : (
        <div className="h-72 w-full">
          <ResponsiveContainer width="100%" height="100%">
            <AreaChart
              data={[...points]}
              onClick={(state) => {
                if (state?.activeLabel) onSelectMonth(String(state.activeLabel));
              }}
            >
              <CartesianGrid strokeDasharray="3 3" vertical={false} />
              <XAxis dataKey="label" />
              <YAxis tickFormatter={(v: number) => `$${v / 1000}k`} />
              <Tooltip />
              <Area type="monotone" dataKey="revenue" stroke="#2563eb" fill="#bfdbfe" />
              <Area type="monotone" dataKey="expenses" stroke="#ef4444" fill="#fecaca" />
            </AreaChart>
          </ResponsiveContainer>
        </div>
      )}
    </section>
  );
}
```

### 3.4 Edge Case: Visx Scale Clamping & Zero-Height Guard

```tsx
// src/features/analytics/ui/SparklineView.tsx
import { scaleLinear } from '@visx/scale';
import { LinePath } from '@visx/shape';
import { curveMonotoneX } from '@visx/curve';

interface SparklineViewProps {
  values: readonly number[];
  width: number;
  height: number;
  label: string;
}

export function SparklineView({ values, width, height, label }: SparklineViewProps) {
  if (width <= 0 || height <= 0 || values.length === 0) return null;

  const min = Math.min(...values);
  const max = Math.max(...values);
  const yDomain: [number, number] = min === max ? [min - 1, max + 1] : [min, max];

  const xScale = scaleLinear({ domain: [0, Math.max(1, values.length - 1)], range: [4, width - 4] });
  const yScale = scaleLinear({ domain: yDomain, range: [height - 4, 4] });

  return (
    <svg width={width} height={height} role="img" aria-label={label}>
      <LinePath
        data={[...values]}
        x={(_, i) => xScale(i)}
        y={(d) => yScale(d)}
        curve={curveMonotoneX}
        stroke="#2563eb"
        strokeWidth={2}
      />
    </svg>
  );
}
```

```text
Output:
toChartSeries([{ month: 'Jan', revenue: 42000, expenses: 28000 }])
-> [{ label: 'Jan', revenue: 42000, expenses: 28000, netMarginPct: 33 }]
SparklineView with flat values [10, 10, 10] clamps yDomain to [9, 11] instead of dividing by zero.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useQuery` inside `<RevenueChartView>` | Couples `ui/` to server cache and breaks props-only testing | Fetch in `model/` via `api/` interface and pass `points` as props |
| Rendering 15,000 SVG `<circle>` nodes | Browser layout/paint chokes on thousands of DOM nodes | Downsample (LTTB) in `domain/` or switch to HTML5 `<canvas>` |
| `<ResponsiveContainer>` inside flex child with no height | Parent resolves to `0px` height; Recharts renders nothing | Give the wrapper an explicit height (`h-72`) or `minHeight` |
| Inline `data.map(...)` without React Compiler / memo | New array identity resets Recharts transitions on every render | Transform via `select` in TanStack Query or `domain/` mapper in `model/` |
| Flat domain `[10, 10]` passed to `scaleLinear` | D3 scale maps all points to `NaN` or center line unexpectedly | Guard `min === max` with `[min - 1, max + 1]` padding |
| Passing raw `d3.select(ref.current)` mutations in render | Conflicts with React Fiber reconciliation and StrictMode | Use Visx declarative SVG components or isolate D3 in `useEffect` cleanup |

---

## 5. React Internals: Beneath the Abstraction

Visx and Recharts both target React DOM's SVG host instances (`SVGSVGElement`, `SVGPathElement`). During reconciliation, React diffs SVG attributes (`d`, `stroke`, `transform`) just like HTML attributes. The critical bottleneck is **SVG path string generation**: computing `d="M..."` for 5,000 points on every hover state change forces React to re-run the component, recompute D3 bezier splines, and patch a massive `d` string attribute.

Isolating hover crosshair state into a separate overlay `<svg>` sibling or driving it via a `useRef` + pointer coordinates keeps the heavy `<LinePath>` subtree untouched.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes JSX subtrees (`<CartesianGrid />`, `<XAxis />`) and callback props (`tickFormatter`), eliminating unnecessary Recharts child re-renders when unrelated UI state changes.
- **Tree-shaking**: Import `@visx/scale` and `@visx/shape` individually rather than `@visx/visx` umbrella packages.
- **Code splitting**: Lazy-load heavy analytics views (`React.lazy(() => import('./RevenueChartView'))`) behind route-level `<Suspense>` so initial landing pages pay 0 KB for charting libraries.

---

## 7. Accessibility (a11y) & Usability

- **SVG semantics**: Add `role="img"` and a descriptive `aria-label` on standalone `<svg>` charts, or `aria-hidden="true"` when paired with a visually hidden `<table>` containing the exact data points for screen readers.
- **Keyboard navigation**: Never rely solely on mouse hover tooltips. Provide keyboard-focusable data points or a companion summary table/toggle (`Show data table`).
- **Color contrast & redundancy**: Use distinct stroke dash patterns (`strokeDasharray`) or markers alongside color so color-blind users can distinguish series (WCAG 2.2 AA).

---

## 8. Testing & Verification Patterns

```ts
// src/features/analytics/domain/revenueMetrics.test.ts
import { describe, it, expect } from 'vitest';
import { toChartSeries } from './revenueMetrics';

describe('toChartSeries', () => {
  it('computes netMarginPct and handles zero revenue', () => {
    expect(toChartSeries([{ month: 'Jan', revenue: 0, expenses: 100 }])).toEqual([
      { label: 'Jan', revenue: 0, expenses: 100, netMarginPct: 0 },
    ]);
  });
});
```

```tsx
// src/features/analytics/ui/SparklineView.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { SparklineView } from './SparklineView';

describe('SparklineView', () => {
  it('renders an accessible SVG with a path', () => {
    render(<SparklineView values={[10, 20, 15]} width={120} height={40} label="MRR trend" />);
    const svg = screen.getByRole('img', { name: 'MRR trend' });
    expect(svg.querySelector('path')).not.toBeNull();
  });
});
```

```text
Output:
 ✓ src/features/analytics/domain/revenueMetrics.test.ts (1)
 ✓ src/features/analytics/ui/SparklineView.test.tsx (1)
Test Files  2 passed (2)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Recharts v2 relied on `findDOMNode` in older tooltips; manual `useMemo` required. | Upgrade Recharts to v2.13+ to remove `findDOMNode` warnings. |
| **React 18** | Concurrent rendering exposed non-idempotent D3 mutations; `useTransition` added. | Wrap range/filter updates in `startTransition` for heavy charts. |
| **React 19.3** | `findDOMNode` removed; `ref` is a regular prop; React Compiler 1.0 auto-memoizes chart props. | Remove `forwardRef` wrappers around custom chart tooltips and use `recharts` v2.15+ / `@visx/*` v3.12+. |

---

## 10. Security & Hardening

- **Untrusted labels & SVG injection**: Never pass raw user strings into `dangerouslySetInnerHTML` inside custom chart tooltips. Render JSX text nodes (`<p>{label}</p>`) so React escapes HTML automatically.
- **Numeric validation**: Validate API payloads with Zod (`z.number().finite()`) in `domain/` so `Infinity` or `NaN` values cannot corrupt SVG `d` path attributes.

---

## 11. Real-World Case Study

A SaaS billing dashboard originally rendered 18,000 daily data points in a single Recharts `<LineChart>`, causing 900 ms frame drops when toggling date ranges. Moving aggregation into `domain/downsampleLttb.ts` (Largest-Triangle-Three-Buckets downsampling to 250 points), wrapping range switches in `startTransition` inside `model/useRevenueChartViewModel.ts`, and keeping `ui/RevenueChartView.tsx` strictly presentational cut interaction latency below 16 ms and enabled instant unit testing of the downsampler in isolation.

---

## 12. Interview Q&A

<details>
<summary>1. When would you choose Visx over Recharts?</summary>

Choose **Recharts** for standard dashboards (line, bar, area, pie) where speed of delivery matters. Choose **Visx** when you need bespoke layouts (heatmaps, sankey, custom brush/zoom), strict bundle-size control via individual `@visx/*` packages, or direct control over D3 scales and SVG attributes.

</details>

<details>
<summary>2. Why does SVG performance degrade past ~2,000 data points, and how do you fix it?</summary>

Each SVG element is a full DOM node with style, layout, and hit-testing overhead. Fix it by downsampling in `domain/` (e.g., LTTB), virtualizing, or switching the chart surface to HTML5 `<canvas>` / WebGL.

</details>

<details>
<summary>3. Why does `&lt;ResponsiveContainer&gt;` sometimes render with 0px height?</summary>

`<ResponsiveContainer width="100%" height="100%">` relies on its parent's computed CSS height. Inside a flex column or auto-sized `<div>` without an explicit height, `100%` resolves to `0px`. Give the parent an explicit height (e.g., `h-72`) or set `minHeight`.

</details>

<details>
<summary>4. How do you keep a charting component compliant with strict `ui/` layer rules?</summary>

Keep `api/` fetching, Zod validation, and D3/LTTB data shaping in `domain/` and `model/`. The `ui/` chart component only accepts plain `points` arrays, display flags, and callbacks like `onSelectMonth`.

</details>

<details>
<summary>5. How does React Compiler 1.0 improve Recharts performance?</summary>

Recharts compares prop identities on child components (`<Area>`, `<Tooltip content={...} />`). React Compiler 1.0 automatically memoizes inline objects and JSX elements, preventing unnecessary SVG animation resets.

</details>

<details>
<summary>6. How do you make an SVG chart accessible to screen-reader and keyboard users?</summary>

Pair the visual `<svg>` (`aria-hidden="true"` or `role="img"` + `aria-label`) with a visually hidden `<table>` of the underlying values and keyboard-focusable controls for inspecting data points.

</details>

<details>
<summary>7. What happens if `scaleLinear` receives a flat domain like `[50, 50]`?</summary>

A zero-width domain causes division by zero or collapses all coordinates to one edge. Guard `min === max` in `domain/` or the scale helper by expanding to `[min - 1, max + 1]`.

</details>

<details>
<summary>8. How do you test a chart component in Vitest without mocking `fetch`?</summary>

Because `ui/` is props-only, pass deterministic `points` fixtures directly to `<RevenueChartView />` in Vitest + Testing Library, and test `toChartSeries` in `domain/` as pure TypeScript.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure Domain Downsampler</summary>

Write a pure `domain/` function `strideDownsample<T>(items: readonly T[], maxPoints: number): T[]` that preserves the first and last items when `items.length > maxPoints`.

```ts
export function strideDownsample<T>(items: readonly T[], maxPoints: number): T[] {
  if (maxPoints < 2 || items.length <= maxPoints) return [...items];
  const step = (items.length - 1) / (maxPoints - 1);
  return Array.from({ length: maxPoints }, (_, i) => items[Math.round(i * step)]!);
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible Empty-State Chart Wrapper</summary>

Update `SparklineView` so that when `values.length === 0`, it renders an accessible `<p role="status">No data available</p>` instead of `null`.

```tsx
export function SafeSparkline({ values, width, height, label }: { values: readonly number[]; width: number; height: number; label: string }) {
  if (values.length === 0) return <p role="status">No data available</p>;
  return <svg width={width} height={height} role="img" aria-label={label} />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Visually Hidden Data Table Fallback</summary>

Add a `<table className="sr-only">` inside `RevenueChartView` that exposes `label`, `revenue`, and `expenses` to screen readers.

```tsx
<table className="sr-only">
  <caption>Monthly Revenue and Expenses</caption>
  <thead><tr><th>Month</th><th>Revenue</th><th>Expenses</th></tr></thead>
  <tbody>
    {points.map((p) => (
      <tr key={p.label}><td>{p.label}</td><td>{p.revenue}</td><td>{p.expenses}</td></tr>
    ))}
  </tbody>
</table>
```

</details>

<details>
<summary>Exercise 4 (Medium): View-Model Hook Test with Fake Client</summary>

Test `useRevenueChartViewModel` with `renderHook` and `createFakeMetricsClient()` to verify switching range to `'12m'` loads May's data.

```tsx
import { renderHook, act, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { createFakeMetricsClient } from '../api/metricsClient';
import { useRevenueChartViewModel } from './useRevenueChartViewModel';

// Wrap with fresh QueryClientProvider, call result.current.onChangeRange('12m'),
// and assert waitFor(() => expect(result.current.points.at(-1)?.label).toBe('May')).
```

</details>

<details>
<summary>Exercise 5 (Hard): Dual-Layer Crosshair Overlay</summary>

Build a `ui/` Visx chart where `<LinePath>` is memoized/static and a sibling `<svg>` overlay tracks pointer X position via `onPointerMove` without re-rendering the path layer.

```tsx
export function CrosshairOverlay({ width, height, activeX }: { width: number; height: number; activeX: number | null }) {
  if (activeX === null) return null;
  return (
    <svg width={width} height={height} className="pointer-events-none absolute inset-0" aria-hidden="true">
      <line x1={activeX} y1={0} x2={activeX} y2={height} stroke="#64748b" strokeDasharray="4 2" />
    </svg>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Canvas High-Density Scatter Layer</summary>

Implement a `ui/` `<canvas>` scatter plot component that draws 20,000 `{ x: number; y: number }` points in `useEffect` with `devicePixelRatio` scaling and proper cleanup.

```tsx
import { useEffect, useRef } from 'react';

export function CanvasScatterView({ points, width, height }: { points: readonly { x: number; y: number }[]; width: number; height: number }) {
  const ref = useRef<HTMLCanvasElement>(null);
  useEffect(() => {
    const canvas = ref.current;
    const ctx = canvas?.getContext('2d');
    if (!canvas || !ctx) return;
    const dpr = window.devicePixelRatio || 1;
    canvas.width = width * dpr;
    canvas.height = height * dpr;
    ctx.scale(dpr, dpr);
    ctx.clearRect(0, 0, width, height);
    ctx.fillStyle = '#2563eb';
    for (const p of points) ctx.fillRect(p.x, p.y, 2, 2);
  }, [points, width, height]);
  return <canvas ref={ref} style={{ width, height }} aria-label="High-density scatter plot" role="img" />;
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 06 — Interactive Mapping: Leaflet vs. MapLibre GL →](./06-maps-with-leaflet-maplibre.md)
