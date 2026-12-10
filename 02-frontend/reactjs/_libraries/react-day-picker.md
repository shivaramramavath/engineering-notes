# React DayPicker (`react-day-picker`)

- **Category**: UI Primitives / Forms
- **Package**: `react-day-picker`
- **Version tested**: `9.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

`react-day-picker` (v9) is a customizable, accessible calendar and date-picker component for React. It supports single date, multiple dates, date ranges (`mode="range"`), localization (`date-fns` locales), disabled date matchers, and full keyboard grid navigation (arrow keys, PageUp/PageDown).

**Use it when:**
- Building inline calendars, booking date-range pickers, or custom popover date inputs (such as shadcn/ui `<Calendar>`).

**Do NOT use it when:**
- A simple birthdate or form date input without custom range rules is all you need — `<input type="date" />` is zero-bundle and native on mobile.
- Performing date math or timezone conversions inside `ui/` — keep date calculations in `domain/` (`date-fns`).

---

## 2. Installation & Setup

```bash
npm install react-day-picker date-fns
```

- `react-day-picker` v9 ships its own `date-fns` v4 compatibility and bundled TypeScript types (`DateRange`).
- Import `react-day-picker/style.css` if you are not styling `classNames` with Tailwind.

---

## 3. Minimal Layered Example

Keep `DayPicker` inside `shared/ui/` receiving `selected`, `disabledBefore`, and `onSelect` props from `model/`.

```tsx
// src/shared/ui/DateRangeCalendar.tsx — UI only (no api/, state/, or model/ imports)
import { DayPicker, type DateRange } from 'react-day-picker';
import 'react-day-picker/style.css';

export interface DateRangeCalendarProps {
  selected: DateRange | undefined;
  minDate?: Date;
  onSelect: (range: DateRange | undefined) => void;
}

export function DateRangeCalendar({
  selected,
  minDate,
  onSelect,
}: DateRangeCalendarProps) {
  return (
    <DayPicker
      mode="range"
      selected={selected}
      onSelect={onSelect}
      disabled={minDate ? { before: minDate } : undefined}
      numberOfMonths={2}
    />
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<DayPicker mode="single \| range \| multiple">` | Core calendar grid | `shared/ui/` | v9 replaced `fromDate`/`toDate` with `startMonth`/`endMonth` |
| `selected` + `onSelect` | Controlled selection props | `shared/ui/` | Types narrow automatically based on `mode` |
| `disabled` | Matcher for unselectable dates | `shared/ui/` | Accepts `{ before }`, `{ after }`, `Date[]`, or predicate |
| `classNames` / `components` | Tailwind & custom element overrides | `shared/ui/` | Used by shadcn/ui `<Calendar>` |
| `DateRange` | Type `{ from?: Date; to?: Date }` | `domain/` / `ui/` | Re-export or map in `model/` |

---

## 5. Gotchas & Common Mistakes

- **Using v8 props (`fromDate`, `toDate`, `classNames` keys) in v9:** `react-day-picker` v9 renamed several props and CSS class keys (`startMonth`/`endMonth`, updated `UI` enum keys). Check v9 migration docs when copying older snippets.
- **Timezone off-by-one bugs when serializing `Date`:** `DayPicker` produces local-midnight `Date` objects. Convert to ISO date strings (`YYYY-MM-DD`) in `domain/` before sending to an API.
- **Putting booking blackout rules inside `ui/`:** Compute `minDate` or `disabledDates` in `domain/`/`model/` and pass them as plain props to `DateRangeCalendar`.

---

## 6. Layer Fit & Replaceability

`react-day-picker` belongs in `shared/ui/`. Wrapping it in `<DatePicker>` or `<DateRangeCalendar>` isolates v9-specific `classNames` and `DateRange` props from feature forms, making it easy to swap for React Aria `<RangeCalendar>` if needed.

---

## 7. Official Links & Further Reading

- [Official Docs (`daypicker.dev`)](https://daypicker.dev/)
- Deep dive in this track: [Form Controls](../09-ui-components/06-form-controls.md) and [Design System Field Components (UI Only)](../06-forms/19-design-system-field-components-ui-only.md)
