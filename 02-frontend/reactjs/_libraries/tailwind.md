# Tailwind CSS v4 (`tailwindcss`, `@tailwindcss/vite`)

- **Category**: Styling
- **Package**: `tailwindcss`, `@tailwindcss/vite`
- **Version tested**: `4.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/` | `app/` (`index.css`)

---

## 1. Purpose & When to Use (and Not Use)

Tailwind CSS v4 is a Rust/Lightning CSS-powered utility-first styling engine. Unlike v3, v4 eliminates `tailwind.config.js`, `postcss.config.js`, and manual `content: [...]` globs: design tokens are declared directly in CSS using `@theme`, and `@tailwindcss/vite` handles zero-config scanning inside Vite 8.

**Use Tailwind CSS v4 when:**
- You want rapid, consistent, co-located utility styling in `shared/ui/` and `ui/` with CSS-native `@theme` design tokens and built-in `@container` queries.
- You use `shadcn/ui` or Radix UI primitives styled with `data-[state=*]` variants.

**Do NOT use Tailwind CSS v4 when:**
- Your team strictly mandates CSS Modules or runtime CSS-in-JS.
- You are tempted to construct dynamic class names via string interpolation (`\`bg-${color}-500\``) — Tailwind's static scanner cannot detect runtime strings.

---

## 2. Installation & Setup

```bash
npm install tailwindcss @tailwindcss/vite
```

Register the plugin in `vite.config.ts`:

```ts
// vite.config.ts
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Declare your CSS entry point and `@theme` tokens in `src/index.css`:

```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand-primary: #2563eb;
  --color-brand-accent: #f59e0b;
  --font-display: "Inter", system-ui, sans-serif;
  --radius-card: 0.75rem;
}
```

---

## 3. Minimal Layered Example

Keep variant/status decisions in `domain/` or `ui/` static lookup maps (never dynamic string interpolation):

```tsx
// features/billing/ui/PlanStatusCard.tsx
// Presentational UI ONLY — uses @theme tokens and native @container queries
export type PlanTier = 'free' | 'pro' | 'enterprise';

const TIER_BADGE_CLASSES: Record<PlanTier, string> = {
  free: 'bg-slate-100 text-slate-700',
  pro: 'bg-brand-primary text-white',
  enterprise: 'bg-brand-accent text-slate-950',
};

export interface PlanStatusCardProps {
  planName: string;
  tier: PlanTier;
  summary: string;
}

export function PlanStatusCard({ planName, tier, summary }: PlanStatusCardProps) {
  return (
    <article className="@container rounded-card border bg-white p-5 shadow-sm">
      <div className="flex flex-col gap-3 @sm:flex-row @sm:items-center @sm:justify-between">
        <div>
          <h3 className="font-display text-lg font-semibold text-slate-900">{planName}</h3>
          <p className="text-sm text-slate-600">{summary}</p>
        </div>
        <span className={`self-start rounded-full px-3 py-1 text-xs font-medium ${TIER_BADGE_CLASSES[tier]}`}>
          {tier.toUpperCase()}
        </span>
      </div>
    </article>
  );
}
```

---

## 4. Key API Reference

| Export / Directive / Utility | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `@import "tailwindcss";` | Entry point replacing `@tailwind base/components/utilities` | `app/` (`index.css`) | Single-line CSS import |
| `@theme { --color-*: ... }` | Declares CSS variables + generates utility classes | `app/` (`index.css`) | Replaces `tailwind.config.js` `theme.extend` |
| `@container` / `@sm:` / `@md:` | Built-in container queries | `ui/` | Responds to parent container width, not viewport |
| `@custom-variant dark (...)` | Customizes class-based dark mode selector | `app/` (`index.css`) | Use `(&:where(.dark, .dark *))` for `.dark` class toggle |
| `twMerge` / `cn()` | Deduplicates conflicting utility overrides | `shared/utils/` | Essential for `shared/ui/` components accepting `className` |

---

## 5. Gotchas & Common Mistakes

- **Creating a legacy `tailwind.config.js` in a v4 project:** Ignored by default in v4; define tokens in CSS with `@theme`.
- **Dynamic class string interpolation (`\`text-${tone}-600\``):** Purged from the production CSS bundle because Tailwind scans source files statically. Always map variants to full literal class strings (`Record<Variant, string>`).
- **Installing `postcss` and `autoprefixer` manually:** Unnecessary with `@tailwindcss/vite`, which bundles Lightning CSS.
- **Using `!important` to override component classes:** Causes specificity wars; use `tailwind-merge` (`cn()`) in `shared/ui/`.

---

## 6. Layer Fit & Replaceability

Tailwind CSS v4 belongs exclusively in **`app/index.css`** (theme tokens) and **`shared/ui/` + `ui/`** (presentational markup). `domain/`, `api/`, `state/`, and `model/` have zero knowledge of CSS classes. Because `@theme` exposes standard CSS custom properties (`--color-brand-primary`), non-Tailwind libraries like Recharts or SVG icons can consume the exact same design tokens via `var(--color-brand-primary)`.

---

## 7. Official Links & Further Reading

- [Official Docs (tailwindcss.com)](https://tailwindcss.com/docs)
- Deep dive in this track: [Styling](../07-styling/README.md) & [shadcn/ui](./shadcn-ui.md)
