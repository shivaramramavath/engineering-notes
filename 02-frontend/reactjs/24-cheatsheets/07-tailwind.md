# Tailwind CSS v4 Cheatsheet

> **Version baseline:** `tailwindcss` v4.x + `@tailwindcss/vite` (Rust/Lightning CSS) | **Layer:** `ui/` & `shared/ui/`

---

## 1. CSS-First Setup (`src/index.css`)

Tailwind v4 replaces `tailwind.config.js` with CSS-native `@import`, `@theme`, `@utility`, and automatic content detection.

```css
@import "tailwindcss";

@theme {
  --color-brand-primary: #0284c7;
  --color-brand-accent: #f59e0b;
  --color-surface: #ffffff;
  --color-surface-muted: #f8fafc;
  --font-display: "Inter", system-ui, sans-serif;
  --breakpoint-3xl: 120rem;
}

@custom-variant dark (&:where(.dark, .dark *));

@utility card-surface {
  @apply rounded-xl border border-slate-200 bg-surface p-4 shadow-xs;
}
```

---

## 2. Layout, Grid & Container Query Utilities

| Category | Utility Classes | Behavior |
| :--- | :--- | :--- |
| **Flexbox Row** | `flex items-center justify-between gap-4` | Horizontally spaced row, vertically centered |
| **Responsive Grid** | `grid grid-cols-1 md:grid-cols-3 gap-6` | 1-col mobile, 3-col desktop |
| **Container Query** | `class="@container"` + `@md:grid-cols-2` | Responds to parent container width, not viewport |
| **Centering** | `grid place-items-center` | Dead-center child horizontally and vertically |
| **Equal Size** | `size-10` | Sets `width: 2.5rem; height: 2.5rem` |
| **Aspect Ratio** | `aspect-video` (16:9), `aspect-square` (1:1) | Fixed responsive aspect ratio |

---

## 3. Dynamic Class Merging (`cn()`)

```ts
// shared/utils/cn.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// `p-4` cleanly overrides `p-2` without CSS specificity bugs:
cn('p-2 bg-white text-slate-900', isCompact ? 'p-1' : 'p-4');
```

---

## 4. Tailwind v3 -> v4 Migration Quick-Table

| Tailwind v3 | Tailwind v4 |
| :--- | :--- |
| `tailwind.config.js` (`theme.extend`) | `@theme { --color-*: ...; }` in CSS |
| `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` |
| `bg-black bg-opacity-50` | `bg-black/50` |
| `shadow-sm` / `rounded-sm` / `blur-sm` | `shadow-xs` / `rounded-xs` / `blur-xs` |
| `ring` (3px default) | `ring` is 1px (`ring-3` for 3px) |
| `w-8 h-8` | `size-8` |

---

**Navigation:** [← Previous: Zustand v5](./06-zustand.md) | [Module Index](./README.md) | [Next: shadcn/ui & Radix UI →](./08-shadcn-ui.md)
