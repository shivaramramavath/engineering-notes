# react-i18next (`react-i18next`)

- **Category**: Internationalization (i18n)
- **Package**: `react-i18next`, `i18next`
- **Version tested**: `react-i18next 15.x` | `i18next 24.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `model/` | `shared/` (`i18n` config) | `ui/` (`<Trans>`)

---

## 1. Purpose & When to Use (and Not Use)

`react-i18next` binds the `i18next` internationalization framework to React with `useTranslation()`, `<Trans>` (rich JSX interpolation), Suspense-based namespace lazy-loading, and TypeScript key/namespace autocomplete.

**Use it when:**
- Supporting multiple languages with pluralization, gender/context rules, namespace code-splitting, and runtime locale switching.

**Do NOT use it when:**
- Formatting dates, numbers, or currencies alone — native `Intl.DateTimeFormat` and `Intl.NumberFormat` require zero bundle weight.
- Building a single-language internal tool with no localization roadmap.

---

## 2. Installation & Setup

```bash
npm install i18next react-i18next
```

- Configure `i18next` once in `src/shared/i18n/i18n.ts` and augment `CustomTypeOptions` in `i18next.d.ts` for strict translation key checking.

---

## 3. Minimal Layered Example

Resolve translated strings in `model/` (or pass a `Translator` / pre-translated labels into `ui/`) so pure `ui/` components can be unit-tested with plain string props and zero i18n provider setup.

```ts
// src/features/checkout/model/useCheckoutSummaryViewModel.ts
import { useTranslation } from 'react-i18next';

export function useCheckoutSummaryViewModel(itemCount: number, totalFormatted: string) {
  const { t, i18n } = useTranslation('checkout');

  return {
    heading: t('summary.heading'),
    itemCountLabel: t('summary.itemCount', { count: itemCount }),
    totalFormatted,
    currentLocale: i18n.language,
    onChangeLanguage: (lng: string) => void i18n.changeLanguage(lng),
  };
}
```

```tsx
// src/features/checkout/ui/CheckoutSummaryView.tsx — UI only (zero i18n imports)
export interface CheckoutSummaryViewProps {
  heading: string;
  itemCountLabel: string;
  totalFormatted: string;
}

export function CheckoutSummaryView({
  heading,
  itemCountLabel,
  totalFormatted,
}: CheckoutSummaryViewProps) {
  return (
    <section className="rounded-lg border p-4">
      <h2 className="font-semibold">{heading}</h2>
      <p className="text-sm text-slate-600">{itemCountLabel}</p>
      <p className="mt-2 text-lg font-bold">{totalFormatted}</p>
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useTranslation(ns?)` | Returns `{ t, i18n, ready }` | `model/` | Triggers Suspense by default if namespace is loading |
| `<Trans i18nKey="...">` | Rich text interpolation with React elements | `ui/` | Use when links/bold tags appear inside translated sentences |
| `I18nextProvider` | Context provider for isolated/SSR instances | `app/` | Essential for per-request SSR isolation |
| `initReactI18next` | Plugin connecting `i18next` to React | `shared/i18n/` | Passed to `i18next.use(initReactI18next).init(...)` |

---

## 5. Gotchas & Common Mistakes

- **Concatenating translated fragments (`t('hello') + ' ' + name`):** Word order varies across languages. Always use interpolation (`t('greeting', { name })`).
- **Missing `<Suspense>` boundary when using `i18next-http-backend`:** `useTranslation` suspends while loading remote JSON namespaces unless `useSuspense: false` is configured.
- **Sharing a global `i18next` singleton in SSR:** Causes cross-request language leaks. Create a fresh instance per request and pass it via `<I18nextProvider i18n={instance}>`.

---

## 6. Layer Fit & Replaceability

Initialize `i18next` in `shared/i18n/`. Keep `useTranslation` in `model/` (passing translated strings as props to `ui/`) or behind a `shared/i18n/` wrapper so `ui/` tests require no i18n provider. Only `<Trans>` for inline rich markup lives in `ui/` when needed.

---

## 7. Official Links & Further Reading

- [Official Docs (`react.i18next.com`)](https://react.i18next.com/)
- Deep dive in this track: [i18next Reference Card](./i18next.md) and [Layered Architecture](../20-frontend-architecture/01-layered-architecture.md)
