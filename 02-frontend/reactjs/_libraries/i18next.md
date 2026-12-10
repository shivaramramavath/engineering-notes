# i18next (`i18next`, `react-i18next`)

- **Category**: Internationalization (i18n)
- **Package**: `i18next`, `react-i18next`, `i18next-browser-languagedetector`
- **Version tested**: `i18next@24.x`, `react-i18next@15.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/` | `model/` (translated strings passed as props to `ui/`)

---

## 1. Purpose & When to Use (and Not Use)

`i18next` + `react-i18next` provides full-featured internationalization (i18n) and localization (l10n) for React: namespaces, interpolation, CLDR pluralization (`_one`, `_other`), language detection, lazy-loaded JSON backends, and `<Trans>` for rich inline markup.

**Use `i18next` when:**
- Your app targets multiple locales with pluralization rules, gender/context variants, or lazy-loaded translation namespaces.
- You need framework-agnostic translation outside React (e.g. `domain/` error messages or `api/` toast notifications via a `Translator` interface).

**Do NOT use `i18next` when:**
- Your app is strictly single-language with no localization roadmap — plain copy constants are simpler and add zero bundle weight.
- You only need date/number/currency formatting — use native `Intl.NumberFormat` and `Intl.DateTimeFormat`.

---

## 2. Installation & Setup

```bash
npm install i18next react-i18next i18next-browser-languagedetector
```

Initialize once in `src/shared/i18n/config.ts` and import it in `src/main.tsx`:

```ts
// src/shared/i18n/config.ts
import i18n from 'i18next';
import LanguageDetector from 'i18next-browser-languagedetector';
import { initReactI18next } from 'react-i18next';

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    interpolation: {
      escapeValue: false, // React already escapes interpolated values
    },
    resources: {
      en: {
        common: {
          welcome: 'Welcome, {{name}}!',
          notifications_one: 'You have {{count}} notification',
          notifications_other: 'You have {{count}} notifications',
        },
      },
      es: {
        common: {
          welcome: '¡Bienvenido, {{name}}!',
          notifications_one: 'Tienes {{count}} notificación',
          notifications_other: 'Tienes {{count}} notificaciones',
        },
      },
    },
  });

export default i18n;
```

---

## 3. Minimal Layered Example

Keep `useTranslation()` in `model/` (or behind a `Translator` port) so `ui/` components stay pure, props-only, and trivial to test/story without an `I18nextProvider`:

```ts
// features/header/model/useGreetingViewModel.ts
import { useTranslation } from 'react-i18next';

export function useGreetingViewModel(username: string, unreadCount: number) {
  const { t, i18n } = useTranslation('common');

  return {
    greetingText: t('welcome', { name: username }),
    notificationText: t('notifications', { count: unreadCount }),
    activeLanguage: i18n.language,
    onChangeLanguage: (lang: 'en' | 'es') => {
      void i18n.changeLanguage(lang);
    },
  };
}
```

```tsx
// features/header/ui/GreetingBanner.tsx
// Presentational UI ONLY — zero react-i18next imports
export interface GreetingBannerProps {
  greetingText: string;
  notificationText: string;
  activeLanguage: string;
  onChangeLanguage: (lang: 'en' | 'es') => void;
}

export function GreetingBanner({
  greetingText,
  notificationText,
  activeLanguage,
  onChangeLanguage,
}: GreetingBannerProps) {
  return (
    <section className="rounded-lg border p-4">
      <h2 className="text-lg font-semibold">{greetingText}</h2>
      <p className="text-sm text-slate-600">{notificationText}</p>
      <div className="mt-3 flex gap-2">
        {(['en', 'es'] as const).map((lang) => (
          <button
            key={lang}
            type="button"
            aria-pressed={activeLanguage.startsWith(lang)}
            onClick={() => onChangeLanguage(lang)}
            className="rounded border px-2 py-1 text-xs uppercase"
          >
            {lang}
          </button>
        ))}
      </div>
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useTranslation(ns)` | Returns `{ t, i18n, ready }` | `model/` | Suspends if `useSuspense: true` with async backend |
| `t(key, params)` | Resolves translated string | `model/` / `shared/` | Supports `count` for CLDR pluralization |
| `<Trans i18nKey="...">` | Interpolates React elements inside copy | `ui/` (exception) | Use only when copy embeds links/bold tags |
| `i18n.changeLanguage(lng)` | Switches active locale asynchronously | `model/` | Sync `<html lang>` and `dir` (`rtl`/`ltr`) in an effect |
| `initReactI18next` | Binds `i18next` instance to React | `shared/i18n/` | Configure once at app startup |

---

## 5. Gotchas & Common Mistakes

- **Enabling `escapeValue: true`:** Double-escapes HTML entities in React (`&amp;` instead of `&`). Always set `interpolation: { escapeValue: false }`.
- **Splitting sentences across multiple keys:** Word order varies across languages (Subject-Object-Verb vs Subject-Verb-Object). Always translate complete sentences with `{{placeholders}}`.
- **Bundling every language in `main.tsx`:** Bloats initial JS download. Use `i18next-http-backend` to lazy-load only the active locale and namespace.
- **Forgetting `<html dir="rtl">` for Arabic/Hebrew/Persian:** Sync `document.documentElement.dir` and `document.documentElement.lang` whenever `i18n.language` changes.

---

## 6. Layer Fit & Replaceability

`i18next` belongs in **`shared/i18n/`** (setup) and **`model/`** (calling `useTranslation` and passing resolved strings into `ui/` props). When `ui/` receives plain `string` props (`greetingText`, `submitLabel`), Storybook stories and Vitest `ui/` tests need zero `I18nextProvider` boilerplate. To make `domain/` or `api/` messages localizable without coupling to `i18next`, define a `Translator` interface `(key: string, params?: Record<string, unknown>) => string` and inject `i18n.t` at the composition root.

---

## 7. Official Links & Further Reading

- [Official Docs (react.i18next.com)](https://react.i18next.com/)
- Deep dive in this track: [Specializations](../21-specializations/README.md) & [Accessibility](../08-accessibility/README.md)
