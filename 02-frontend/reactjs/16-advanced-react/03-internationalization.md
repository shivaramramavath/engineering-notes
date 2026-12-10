# Internationalization (i18n)

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (with native `<title>`/`<meta>` metadata + `Intl` browser APIs)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Split locale JSON catalogs with Vite dynamic `import()` so only the active language loads; React Compiler 1.0 auto-memoizes `Intl` formatters when pure.

---

## 1. Concept Overview

**Internationalization (i18n)** is engineering an application so it *can* adapt to multiple languages and regions. **Localization (l10n)** is supplying the translations, formats, and layout rules for a specific locale (`en-US`, `de-DE`, `ar-EG`).

The hardest part of i18n is not translating strings—it is eliminating **hidden English assumptions**: sentence word order, singular/plural rules (Arabic has 6 plural forms), date/number separators, currency placement, text expansion (~30% longer in German), and right-to-left (RTL) mirroring.

```text
domain/ (locale types, currency codes, UTC dates)
   │
   ▼
api/ & state/ (I18nPort interface + i18next/react-intl adapter, lazy locale loader)
   │
   ▼
model/ (useInboxViewModel: translates keys, formats Intl values, syncs <html lang/dir>)
   │
   ▼
ui/ (InboxView: receives pre-formatted strings & translated labels as plain props!)
```

**Where it sits in the 6-layer architecture:** Put the translation library (`i18next`, `react-intl`, `Lingui`) behind an **`I18nPort`** interface in `shared/` or `state/`. The `model/` view-model calls `i18n.t(...)` and `Intl` formatters, passing plain localized strings to `ui/`. Presentational `ui/` components stay completely agnostic of `i18next` and are tested with simple string props.

---

## 2. Key Mechanics & Architecture

1. **Message catalogs & pluralization**: Key-based JSON (`react-i18next`) or ICU MessageFormat (`react-intl`, `Lingui`). Keys use `{{count}}` with locale-aware suffixes (`_zero`, `_one`, `_two`, `_few`, `_many`, `_other`).
2. **Browser `Intl` APIs**: Zero-bundle-cost formatting via `Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`, `Intl.PluralRules`, and `Intl.Collator`.
3. **Logical CSS properties**: `ms-*`, `pe-*`, `text-start`, `inset-inline-start` automatically mirror when `<html dir="rtl">` is set.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Translation lookup & `Intl` formatting run in **render** (`model/`); `<html lang/dir>` sync runs in **commit (`useEffect`)** |
| **Batching Semantics** | Language switch triggers a single batched re-render across subscribed consumers |
| **StrictMode Behavior** | Double-runs `<html lang/dir>` effect in dev; idempotent DOM attribute assignment |
| **React Compiler Impact** | Compiler 1.0 caches `new Intl.NumberFormat(locale, opts)` instances automatically if constructed inside a pure hook/component |

---

## 3. Real-World Code Examples

### 3.1 Basic: `Intl` Formatting in `domain/` (Zero React, Zero Libraries)

```ts
// shared/utils/formatters.ts — pure TypeScript, zero React
export function formatCurrency(amount: number, currency: string, locale: string): string {
  return new Intl.NumberFormat(locale, { style: "currency", currency }).format(amount);
}

export function formatShortDate(isoUtc: string, locale: string, timeZone?: string): string {
  return new Intl.DateTimeFormat(locale, { dateStyle: "medium", timeZone }).format(new Date(isoUtc));
}
```

### 3.2 Realistic: `I18nPort` Interface + View-Model + Pure UI (`state/` + `model/` + `ui/`)

```ts
// shared/i18n/i18nPort.ts — replaceable translation port
export interface I18nPort {
  readonly language: string;
  readonly dir: "ltr" | "rtl";
  t: (key: string, params?: Record<string, string | number>) => string;
  changeLanguage: (lng: string) => Promise<void>;
}
```

```ts
// features/inbox/model/useInboxViewModel.ts — composes I18nPort + domain data
import { useEffect } from "react";
import type { I18nPort } from "../../../shared/i18n/i18nPort";
import { formatCurrency } from "../../../shared/utils/formatters";

export function useInboxViewModel(i18n: I18nPort, unreadCount: number, balanceCents: number) {
  useEffect(() => {
    document.documentElement.lang = i18n.language;
    document.documentElement.dir = i18n.dir;
  }, [i18n.language, i18n.dir]);

  return {
    title: i18n.t("inbox.title"),
    unreadLabel: i18n.t("inbox.unread", { count: unreadCount }),
    formattedBalance: formatCurrency(balanceCents / 100, "EUR", i18n.language),
    switchToArabic: () => void i18n.changeLanguage("ar"),
  };
}
```

```tsx
// features/inbox/ui/InboxView.tsx — strictly presentational, logical CSS only
export interface InboxViewProps {
  title: string;
  unreadLabel: string;
  formattedBalance: string;
  onSwitchArabic: () => void;
}

export function InboxView({ title, unreadLabel, formattedBalance, onSwitchArabic }: InboxViewProps) {
  return (
    <section className="ms-4 border-s ps-4 text-start">
      <h1 className="text-xl font-bold">{title}</h1>
      <p>{unreadLabel}</p>
      <p>{formattedBalance}</p>
      <button type="button" onClick={onSwitchArabic}>العربية</button>
    </section>
  );
}
```

### 3.3 Edge Case: Lazy-Loading Locale Bundles in Vite 8.4

```ts
// shared/i18n/loadLocale.ts
export async function loadLocaleBundle(
  lng: string,
  addBundle: (lng: string, messages: Record<string, unknown>) => void
) {
  const mod = await import(`./locales/${lng}.json`);
  addBundle(lng, mod.default);
}
```

### 3.4 Failure Mode & Fix: Concatenating Fragments & Manual Plurals

```tsx
// ✗ Failure: breaks word order in Japanese/German and plural forms in Arabic/Polish
<p>{t("you_have")} {count} {count === 1 ? t("message") : t("messages")}</p>

// ✓ Fix: single interpolated key with library pluralization
<p>{t("inbox.unread", { count })}</p>
```

### 3.5 Modern React 19: Native `<title>` & `<meta>` Localization

```tsx
// React 19 hoists <title> and <meta> to <head> natively without react-helmet-async
export function LocalizedPageHead({ title, description }: { title: string; description: string }) {
  return (
    <>
      <title>{title}</title>
      <meta name="description" content={description} />
    </>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Concatenating translated fragments** | Grammar, gender, and word order vary across languages | Use a single key with interpolation (`{{name}}`) or `<Trans>` |
| **Manual `count === 1 ? ... : ...` plurals** | Many languages have 0, 2, few, many, and other plural categories | Pass `{ count }` to i18next/ICU or `Intl.PluralRules` |
| **Using physical CSS (`ml-4`, `text-left`)** | Layout fails to mirror when `dir="rtl"` is active | Use logical CSS (`ms-4`, `pe-4`, `text-start`, `border-s`) |
| **Confusing locale with currency** | Formatting `49.9` in `de-DE` does not mean the price is in EUR | Always store and pass explicit ISO currency codes (`USD`, `EUR`) |
| **Sharing a global i18n singleton on SSR** | Concurrent server requests leak one user's language to another | Create a per-request i18n instance on the server |
| **Importing `useTranslation()` inside `ui/` atoms** | Couples pure presentational components to `react-i18next` | Translate in `model/` via `I18nPort`; pass strings as props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

`react-i18next` and `react-intl` subscribe to language/catalog changes via React Context (or `useSyncExternalStore` in custom adapters). When `i18n.changeLanguage(lng)` resolves after lazy-loading the JSON chunk, the provider updates its state, triggering a batched re-render of all subscribed consumers. Because `document.documentElement.lang` is a side effect, it must run in `useEffect` (commit passive phase), never during render.

---

## 6. Performance, Bundling & React Compiler

- **Code splitting**: Never bundle 20 locale JSONs into the main chunk. Vite 8.4 (Rolldown) automatically splits dynamic `import(\`./locales/${lng}.json\`)` into per-locale chunks.
- **Cache `Intl` instances**: Constructing `new Intl.NumberFormat()` inside a 1,000-row table loop is expensive. Memoize formatters per `(locale, options)` (or let React Compiler 1.0 cache them).

---

## 7. Accessibility (a11y) & Usability

- **`<html lang>` and `dir`**: Screen readers select pronunciation rules from `lang`; missing or stale `lang` causes Spanish or Arabic text to be read with an English voice (WCAG 2.2 SC 3.1.1).
- **Inline language spans**: Mark foreign phrases with `<span lang="fr">...</span>` (WCAG 2.2 SC 3.1.2).
- **Bidirectional user content**: Wrap user-generated strings of unknown direction in `<bdi>` so punctuation doesn't jump.
- **Translated `aria-label` and `alt`**: Never leave accessibility attributes in hardcoded English.

---

## 8. Testing & Verification Patterns

```ts
// features/inbox/model/useInboxViewModel.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect, vi } from "vitest";
import type { I18nPort } from "../../../shared/i18n/i18nPort";
import { useInboxViewModel } from "./useInboxViewModel";

describe("useInboxViewModel", () => {
  it("formats balance and syncs document lang/dir", async () => {
    const fakeI18n: I18nPort = {
      language: "de-DE",
      dir: "ltr",
      t: (key, params) => `${key}:${JSON.stringify(params ?? {})}`,
      changeLanguage: vi.fn().mockResolvedValue(undefined),
    };

    const { result } = renderHook(() => useInboxViewModel(fakeI18n, 3, 4990));
    expect(result.current.unreadLabel).toBe('inbox.unread:{"count":3}');
    expect(result.current.formattedBalance).toContain("49,90");
    expect(document.documentElement.lang).toBe("de-DE");

    await act(async () => {
      result.current.switchToArabic();
    });
    expect(fakeI18n.changeLanguage).toHaveBeenCalledWith("ar");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-helmet-async` needed for localized `<title>`/`<meta>` | Wrap app in `HelmetProvider` |
| **React 18** | Streaming SSR requires per-request i18n instances + Suspense for lazy locales | Avoid module-level `i18n` singletons on the server |
| **React 19.3** | Native `<title>`/`<meta>` hoisting + `use(Promise)` for locale loading | Replace `react-helmet-async` in new SPAs; keep `I18nPort` behind `model/` |

---

## 10. Security & Hardening

- **XSS in interpolated translations**: Never use `dangerouslySetInnerHTML` for translated strings with links; use `<Trans>` component mapping so React escapes interpolated user values (`{{name}}`).
- **Locale path traversal**: Validate `lng` against an explicit allowlist (`["en", "es", "de", "ar"]`) before passing to dynamic `import()` or HTTP backend URLs.

---

## 11. Real-World Case Study

An enterprise checkout app originally hardcoded `en-US` strings and `$` signs across 80 UI components. Expanding to Germany and UAE broke button widths, currency symbols, and RTL alignment.

**Layered Refactor:**
1. Created `shared/i18n/i18nPort.ts` wrapping `react-i18next` + typed key schema.
2. Moved all `t()` and `Intl.NumberFormat` calls into `model/` view-models.
3. Replaced physical Tailwind classes (`ml-`, `pr-`, `text-left`) with logical utilities (`ms-`, `pe-`, `text-start`) across `ui/`.
4. Added a Vitest key-parity check ensuring `de.json` and `ar.json` match every key in `en.json`.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you never concatenate translated string fragments?</summary>

Word order, grammatical gender, and case endings differ across languages. Splitting `"You have " + count + " messages"` forces translators into English syntax. Always use a single key with named interpolation (`"You have {{count}} messages"`).
</details>

<details>
<summary>2. How does Intl.NumberFormat handle currency vs. locale?</summary>

The `locale` controls digit grouping, decimal separators, and symbol placement (`1.234,56 €` vs `€1,234.56`), while `currency` (`"EUR"`, `"USD"`) determines *which* currency is displayed. Currency must come from domain data, never inferred from the user's locale.
</details>

<details>
<summary>3. Why is a global i18n singleton dangerous in SSR?</summary>

A Node/Edge server handles concurrent requests for different users. Mutating a shared `i18n.changeLanguage("es")` singleton causes race conditions where User A's request renders in User B's language. Create a fresh i18n instance per request.
</details>

<details>
<summary>4. What is the difference between physical and logical CSS properties?</summary>

Physical properties (`margin-left`, `text-align: left`) always refer to the screen's left edge. Logical properties (`margin-inline-start`, `text-align: start`) follow the document's `dir` (`ltr` or `rtl`) and flip automatically for Arabic/Hebrew.
</details>

<details>
<summary>5. Why should you cache Intl formatter instances?</summary>

Instantiating `new Intl.NumberFormat(...)` parses locale data and options each time. Caching one instance per `(locale, options)` in `useMemo` (or letting React Compiler 1.0 cache it) avoids repeated overhead inside lists.
</details>

<details>
<summary>6. How do you handle rich text (like links) inside a translated sentence?</summary>

Use a component interpolation primitive like `react-i18next`'s `<Trans i18nKey="terms" components={{ 1: <a href="/terms" /> }} />` so translators can move the link anywhere in the sentence without raw HTML injection.
</details>

<details>
<summary>7. Why must document.documentElement.lang be updated when language changes?</summary>

Assistive technologies (screen readers) use `<html lang="...">` to choose the speech synthesizer's pronunciation engine, and browsers use it for hyphenation and spellcheck.
</details>

<details>
<summary>8. What is pseudo-localization and why is it useful?</summary>

Pseudo-localization transforms source strings into accented, ~30% longer placeholders (e.g., `[Ṧàvé Çhàñĝéš ~~~]`) during development to immediately expose hardcoded English strings and fixed-width layout clipping before hiring translators.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Locale-Aware Currency & Date Helper in domain/</summary>

Write pure TypeScript formatters for currency and relative time using `Intl`.

```ts
export function formatPrice(amount: number, currency: string, locale: string): string {
  return new Intl.NumberFormat(locale, { style: "currency", currency }).format(amount);
}

export function formatDaysAgo(days: number, locale: string): string {
  return new Intl.RelativeTimeFormat(locale, { numeric: "auto" }).format(-days, "day");
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Convert Physical CSS to Logical RTL-Safe Classes</summary>

Refactor a card header from physical Tailwind classes to logical ones.

```tsx
export function CardHeader({ title, badge }: { title: string; badge: string }) {
  return (
    <header className="flex items-center justify-between border-s-4 ps-3 text-start">
      <h2 className="me-2 font-semibold">{title}</h2>
      <span className="ms-auto rounded px-2 py-0.5">{badge}</span>
    </header>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Locale Precedence Resolver</summary>

Implement a pure `resolveLocale` function following `URL -> saved -> browser -> fallback` against an allowlist.

```ts
const SUPPORTED = ["en", "es", "de", "ar"] as const;
type SupportedLocale = (typeof SUPPORTED)[number];

export function resolveLocale(
  urlLang: string | undefined,
  savedLang: string | null,
  browserLangs: readonly string[]
): SupportedLocale {
  const isSupported = (l?: string | null): l is SupportedLocale =>
    SUPPORTED.includes(l as SupportedLocale);

  if (isSupported(urlLang)) return urlLang;
  if (isSupported(savedLang)) return savedLang;
  const match = browserLangs.map((b) => b.split("-")[0]).find(isSupported);
  return match ?? "en";
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Safe Dynamic Locale Loader with Allowlist</summary>

Guard dynamic `import()` against invalid locale strings before loading JSON bundles.

```ts
const ALLOWED_LOCALES = new Set(["en", "es", "de", "ar"]);

export async function loadSafeLocale(locale: string): Promise<Record<string, unknown>> {
  if (!ALLOWED_LOCALES.has(locale)) {
    throw new Error(`Unsupported locale: ${locale}`);
  }
  const mod = await import(`./locales/${locale}.json`);
  return mod.default as Record<string, unknown>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Key-Parity Test Across Locale JSON Files</summary>

Write a Vitest unit test ensuring `es` and `ar` catalogs contain the exact same keys as `en`.

```ts
import { describe, it, expect } from "vitest";

function flattenKeys(obj: Record<string, unknown>, prefix = ""): string[] {
  return Object.entries(obj).flatMap(([k, v]) => {
    const path = prefix ? `${prefix}.${k}` : k;
    return typeof v === "object" && v !== null ? flattenKeys(v as Record<string, unknown>, path) : [path];
  });
}

describe("locale key parity", () => {
  it("matches base English keys", () => {
    const en = { inbox: { title: "Inbox", unread_one: "1" } };
    const es = { inbox: { title: "Bandeja", unread_one: "1" } };
    expect(flattenKeys(es).sort()).toEqual(flattenKeys(en).sort());
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Language Switcher View-Model + UI</summary>

Build `useLanguageSwitcher(i18n)` in `model/` and `LanguageSwitcherView` in `ui/`.

```tsx
// model/useLanguageSwitcher.ts
import type { I18nPort } from "../../../shared/i18n/i18nPort";

export function useLanguageSwitcher(i18n: I18nPort) {
  return {
    currentLanguage: i18n.language,
    options: [
      { code: "en", label: "English" },
      { code: "ar", label: "العربية" },
    ],
    onSelectLanguage: (code: string) => void i18n.changeLanguage(code),
  };
}

// ui/LanguageSwitcherView.tsx — strictly props-only
export function LanguageSwitcherView({
  currentLanguage,
  options,
  onSelectLanguage,
}: {
  currentLanguage: string;
  options: readonly { code: string; label: string }[];
  onSelectLanguage: (code: string) => void;
}) {
  return (
    <select aria-label="Language" value={currentLanguage} onChange={(e) => onSelectLanguage(e.target.value)}>
      {options.map((opt) => (
        <option key={opt.code} value={opt.code}>{opt.label}</option>
      ))}
    </select>
  );
}
```
</details>

---

**Navigation:** [← Previous: 02 — External Stores](./02-external-stores.md) | [Module Index](./README.md) | [Next: 04 — Custom Renderers (`react-reconciler`) →](./04-custom-renderers-reconciler.md)
