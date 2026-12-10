# Recharts (`recharts`)

- **Category**: Data Visualization
- **Package**: `recharts`
- **Version tested**: `2.15+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/`

---

## 1. Purpose & When to Use (and Not Use)

Recharts is a composable, declarative SVG charting library for React. You build charts by nesting JSX primitives (`<ResponsiveContainer>`, `<AreaChart>`, `<XAxis>`, `<YAxis>`, `<Tooltip>`, `<Area>`), making it ideal for SaaS analytics dashboards and metric cards.

**Use `recharts` when:**
- You need responsive, standard business charts (line, area, bar, pie, composed) with custom React tooltips and Tailwind styling.
- Your series has under ~2,000 visible SVG points per chart.

**Do NOT use `recharts` when:**
- You render 10,000+ live streaming data points per second — SVG DOM nodes will lag; use Canvas/WebGL (`uPlot`, `echarts`, `deck.gl`) instead.
- You are tempted to fetch or transform raw API DTOs inside the chart component — map DTOs into chart points in `domain/` and fetch them in `api/` + `model/`.

---

## 2. Installation & Setup

```bash
npm install recharts
```

Give every `<ResponsiveContainer>` a parent element with an explicit height (e.g. `h-64` or `min-h-[260px]`), otherwise Recharts renders a `0x0` container and logs a width/height warning.

---

## 3. Minimal Layered Example

Transform API DTOs into chart-ready series in `domain/`, fetch in `model/`, and keep Recharts strictly in `ui/`:

```ts
// features/analytics/domain/revenueChartMapper.ts
// Pure TypeScript — zero React or Recharts imports
export interface RevenueDto {
  isoMonth: string;
  cents: number;
}

export interface RevenueChartPoint {
  label: string;
  revenueUsd: number;
}

export function mapRevenueToChartPoints(dtos: RevenueDto[]): RevenueChartPoint[] {
  return dtos.map((d) => ({
    label: d.isoMonth,
    revenueUsd: Math.round(d.cents / 100),
  }));
}
```

```tsx
// features/analytics/ui/RevenueAreaChart.tsx
// Presentational UI ONLY — receives mapped RevenueChartPoint[] via props
import {
  Area,
  AreaChart,
  CartesianGrid,
  ResponsiveContainer,
  Tooltip,
  XAxis,
  YAxis,
} from 'recharts';

export interface RevenuePoint {
  label: string;
  revenueUsd: number;
}

export interface RevenueAreaChartProps {
  title: string;
  points: RevenuePoint[];
  disableAnimation?: boolean;
}

export function RevenueAreaChart({
  title,
  points,
  disableAnimation = false,
}: RevenueAreaChartProps) {
  return (
    <figure className="h-72 w-full rounded-xl border bg-white p-4" aria-label={title}>
      <figcaption className="mb-2 text-sm font-semibold text-slate-900">{title}</figcaption>
      <div className="h-56 w-full">
        <ResponsiveContainer width="100%" height="100%">
          <AreaChart data={points}>
            <CartesianGrid strokeDasharray="3 3" vertical={false} />
            <XAxis dataKey="label" />
            <YAxis tickFormatter={(val: number) => `$${(val / 1000).toFixed(0)}k`} />
            <Tooltip />
            <Area
              type="monotone"
              dataKey="revenueUsd"
              stroke="var(--color-blue-600, #2563eb)"
              fill="var(--color-blue-200, #bfdbfe)"
              isAnimationActive={!disableAnimation}
            />
          </AreaChart>
        </ResponsiveContainer>
      </div>
    </figure>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<ResponsiveContainer>` | Observes parent size and scales SVG | `ui/` | Parent MUST have explicit non-zero height |
| `<AreaChart>` / `<LineChart>` / `<BarChart>` | Root chart coordinate container | `ui/` | Accepts `data={points}` array |
| `<XAxis>` / `<YAxis>` | Axis ticks, domain, and formatters | `ui/` | Use `tickFormatter` for currency/units |
| `<Tooltip content={...} />` | Hover/focus inspection overlay | `ui/` | Pass a custom typed React component for branded tooltips |
| `isAnimationActive={false}` | Disables SVG path tweening | `ui/` | Critical for live-streaming telemetry or Vitest/Playwright stability |

---

## 5. Gotchas & Common Mistakes

- **Mounting `<ResponsiveContainer>` inside an unsized flex child:** Without explicit height (`h-64`) and `min-w-0` in flex/grid layouts, charts collapse to `0x0`.
- **Animating high-frequency live feeds:** Default animations restart on every tick, causing frame drops. Set `isAnimationActive={false}` for streaming data.
- **Zero accessibility fallback:** Screen readers cannot interpret raw `<path>` vectors. Wrap charts in `<figure aria-label={...}>` and offer a toggleable data table for critical metrics.
- **Hardcoding hex colors everywhere:** Use CSS custom properties (`var(--color-brand-primary)`) so dark mode and theme tokens stay consistent.

---

## 6. Layer Fit & Replaceability

Recharts is strictly a **`ui/`** visualization component. `domain/` owns DTO-to-point mapping and aggregation, `api/` owns fetching, and `model/` wires them together. Because `RevenueAreaChart` only accepts `{ title, points }`, you can swap Recharts for Visx, Chart.js, or ECharts inside `ui/` without changing any `domain/`, `api/`, or `model/` code.

---

## 7. Official Links & Further Reading

- [Official Docs (recharts.org)](https://recharts.org/)
- Deep dive in this track: [UI Components](../09-ui-components/README.md) & [Performance](../14-performance/README.md)
