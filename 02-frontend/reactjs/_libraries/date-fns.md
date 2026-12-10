# date-fns (`date-fns`)

- **Category**: Utilities (Date & Time)
- **Package**: `date-fns`
- **Version tested**: `4.1.0` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `domain/` | `shared/utils/`

---

## 1. Purpose & When to Use (and Not Use)

`date-fns` provides modular, immutable, pure-function date utilities for TypeScript and JavaScript. Every function accepts a `Date` (or timestamp) and returns a new `Date` or primitive string without mutating inputs, making it 100% tree-shakable (~3 KB for `format` vs ~300 KB for legacy Moment.js).

**Use `date-fns` when:**
- You need deterministic date arithmetic (`addDays`, `subMonths`, `differenceInCalendarDays`, `isWithinInterval`) in pure `domain/` rules.
- You need custom format tokens (`format(date, 'yyyy-MM-dd')`) or localized relative timestamps (`formatDistanceToNow`).
- You need timezone-aware formatting via the official `@date-fns/tz` companion package.

**Do NOT use `date-fns` when:**
- Simple `Intl.DateTimeFormat` or `Intl.RelativeTimeFormat` (built into all modern browsers with zero bundle cost) already satisfies your formatting needs.
- You are tempted to import it inside a `ui/` component to compute business deadlines or billing intervals — keep date math in `domain/` and pass formatted strings or `Date` values to `ui/`.

---

## 2. Installation & Setup

```bash
npm install date-fns
```

Optional timezone support (`TZDate`):

```bash
npm install @date-fns/tz
```

No special Vite or TypeScript configuration is required. `date-fns` v4 ships first-class TypeScript types and full ESM tree-shaking.

---

## 3. Minimal Layered Example

Keep ISO parsing, deadline calculations, and formatting in `domain/` or `shared/utils/`, and pass plain display props into `ui/`:

```ts
// features/tasks/domain/taskDates.ts
// Pure TypeScript — ZERO React or DOM imports
import { addDays, endOfDay, format, formatDistanceToNow, isWithinInterval, parseISO, startOfDay } from 'date-fns';

export interface TaskScheduleView {
  formattedDueDate: string;
  relativeDue: string;
  isDueThisWeek: boolean;
  isoDateTime: string;
}

export function buildTaskScheduleView(dueAtIso: string, now: Date = new Date()): TaskScheduleView {
  const dueDate = parseISO(dueAtIso);
  const weekEnd = endOfDay(addDays(now, 7));

  return {
    formattedDueDate: format(dueDate, 'MMM d, yyyy'),
    relativeDue: formatDistanceToNow(dueDate, { addSuffix: true }),
    isDueThisWeek: isWithinInterval(dueDate, {
      start: startOfDay(now),
      end: weekEnd,
    }),
    isoDateTime: dueAtIso,
  };
}
```

```ts
// features/tasks/model/useTaskCardViewModel.ts
import { buildTaskScheduleView, type TaskScheduleView } from '../domain/taskDates';

export function useTaskCardViewModel(title: string, dueAtIso: string): {
  title: string;
  schedule: TaskScheduleView;
} {
  return {
    title,
    schedule: buildTaskScheduleView(dueAtIso),
  };
}
```

```tsx
// features/tasks/ui/TaskDueBadge.tsx
// Presentational UI ONLY — zero date-fns or domain imports
export interface TaskDueBadgeProps {
  title: string;
  formattedDueDate: string;
  relativeDue: string;
  isDueThisWeek: boolean;
  isoDateTime: string;
}

export function TaskDueBadge({
  title,
  formattedDueDate,
  relativeDue,
  isDueThisWeek,
  isoDateTime,
}: TaskDueBadgeProps) {
  return (
    <article className="rounded-lg border p-3">
      <h3 className="font-medium">{title}</h3>
      <p className={isDueThisWeek ? 'text-amber-600 text-sm' : 'text-slate-600 text-sm'}>
        <time dateTime={isoDateTime}>{formattedDueDate}</time> ({relativeDue})
      </p>
    </article>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `parseISO(isoString)` | Parses ISO 8601 string to `Date` | `domain/` | Avoids browser-inconsistent `new Date('YYYY-MM-DD')` UTC bugs |
| `format(date, pattern)` | Formats `Date` using Unicode tokens | `domain/` / `shared/utils/` | Uses `yyyy` (year) and `dd` (day-of-month), not `YYYY`/`DD` |
| `formatDistanceToNow(date, opts)` | Relative time string (`"3 hours ago"`) | `shared/utils/` | Pass `{ addSuffix: true }` and optional `{ locale }` |
| `addDays()`, `subMonths()` | Pure, immutable date arithmetic | `domain/` | Never mutates the input `Date` |
| `isWithinInterval(date, interval)` | Checks inclusive range `{ start, end }` | `domain/` | Pair with `startOfDay` / `endOfDay` for day-level checks |
| `differenceInCalendarDays(a, b)` | Calendar-day delta ignoring time-of-day | `domain/` | Safer than `differenceInDays` for billing/due-date rules |

---

## 5. Gotchas & Common Mistakes

- **Using `new Date('2026-05-12')` instead of `parseISO()`:** Date-only strings in `new Date()` are parsed as UTC midnight, which shifts backward by one day in negative UTC offsets. Always use `parseISO()`.
- **SSR Hydration Mismatch on `formatDistanceToNow`:** Server-rendered `"just now"` vs client-hydrated `"2 seconds ago"` triggers React hydration warnings. Render relative times after mount or pass an explicit `now` timestamp from a `Clock` interface.
- **Format Token Confusion (`YYYY` vs `yyyy`):** `date-fns` follows Unicode LDML tokens (`yyyy` = calendar year, `dd` = day of month). Using `YYYY` or `DD` throws a `RangeError` in v4.
- **Hardcoding `new Date()` in `domain/` Rules:** Inject `now: Date` (or a `Clock` port) as a parameter so domain unit tests are deterministic without fake timers.

---

## 6. Layer Fit & Replaceability

`date-fns` belongs in **`domain/`** (for business date math like due-date windows, billing cycles, and age checks) and **`shared/utils/`** (for pure display formatters). `ui/` components should receive already-formatted strings or primitives as props.

Because all functions are wrapped inside domain helpers (such as `buildTaskScheduleView`) or `shared/utils/formatDate.ts`, swapping `date-fns` for native `Temporal` (once universally available) or `Intl.DateTimeFormat` requires changing only those pure helper modules without touching `ui/` or `model/`.

---

## 7. Official Links & Further Reading

- [Official Docs (date-fns.org)](https://date-fns.org/)
- Deep dive in this track: [TypeScript with React](../04-typescript-with-react/README.md) & [Frontend Architecture](../20-frontend-architecture/README.md)
