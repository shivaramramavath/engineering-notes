# React Helmet Async (`react-helmet-async`)

- **Category**: Routing / Document Metadata
- **Package**: `react-helmet-async`
- **Version tested**: `2.x` / `3.x` (React 19 SSR-compatible releases, verified late 2026)
- **Maintenance status**: Maintained (for legacy/SSR compatibility; **prefer React 19 native metadata hoisting first**)
- **Architecture layer**: `app/` | `model/`

---

## 1. Purpose & When to Use (and Not Use)

> **React 19 First!** React 19 natively hoists `<title>`, `<meta>`, and `<link>` rendered anywhere in your component tree straight into `<head>`—both on the client and during SSR—without any third-party library.

`react-helmet-async` is a thread-safe (per-request `HelmetProvider` context) document `<head>` manager originally created for React 16–18 SPAs and SSR apps. It remains maintained for React 19 SSR compatibility in existing codebases or framework-agnostic SSR pipelines that rely on `helmetData.helmet.title.toString()` string extraction.

**Use it when:**
- Maintaining an existing SSR codebase that extracts `<head>` tags via `helmetContext` on the server or relies on `Helmet` priority/overrides across nested routes.

**Do NOT use it when:**
- Starting a new React 19+ SPA or SSR project — render native React 19 `<title>{pageTitle}</title>` and `<meta name="description" content={desc} />` directly (or use your framework's route `meta` export in React Router / TanStack Router).

---

## 2. Installation & Setup

For new React 19 apps, **no package is needed**:

```tsx
// React 19 native document metadata (recommended)
export function ProductPageHead({ title, description }: { title: string; description: string }) {
  return (
    <>
      <title>{title}</title>
      <meta name="description" content={description} />
    </>
  );
}
```

If maintaining a legacy/SSR `react-helmet-async` setup:

```bash
npm install react-helmet-async
```

---

## 3. Minimal Layered Example

Keep document metadata orchestration in `app/` or route `model/` shells, driven by `domain/` or route data—never hardcoded inside reusable `shared/ui/` components.

```tsx
// src/app/DocumentHead.tsx — Legacy/SSR compatibility wrapper
import { Helmet, HelmetProvider } from 'react-helmet-async';
import type { ReactNode } from 'react';

export function AppHeadProvider({ children }: { children: ReactNode }) {
  return <HelmetProvider>{children}</HelmetProvider>;
}

export interface PageMetaProps {
  title: string;
  description: string;
}

export function PageMeta({ title, description }: PageMetaProps) {
  return (
    <Helmet>
      <title>{title}</title>
      <meta name="description" content={description} />
    </Helmet>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| Native `<title>` / `<meta>` / `<link>` | React 19 built-in head hoisting | `app/` / route shell | **Preferred** in React 19+; zero dependencies |
| `<HelmetProvider>` | Isolates head state per SSR request | `app/` | Prevents cross-request metadata leaks |
| `<Helmet>` | Declarative head tag manager | `app/` / route shell | Last mounted `<Helmet>` wins on duplicate `title`/`meta` |
| `helmetContext` | Extracts SSR head strings on server | `app/` server entry | Used with `renderToString` / custom SSR |

---

## 5. Gotchas & Common Mistakes

- **Installing `react-helmet-async` in a greenfield React 19 app:** Unnecessary bundle weight when React 19 native `<title>` and `<meta>` hoisting work out of the box.
- **Using the old `react-helmet` package instead of `react-helmet-async`:** `react-helmet` uses global mutable state (`react-side-effect`) that leaks metadata between concurrent SSR requests and breaks React 19 strict mode.
- **Rendering `<title>` inside reusable `shared/ui/` cards:** Document metadata belongs at the route/page shell level, not inside leaf UI components.

---

## 6. Layer Fit & Replaceability

Wrapping head tags in `<PageMeta title={...} description={...} />` in `app/DocumentHead.tsx` isolates `react-helmet-async` to a single file. Migrating to React 19 native `<title>`/`<meta>` hoisting is then a one-line change inside `PageMeta` with zero edits to routes or features.

---

## 7. Official Links & Further Reading

- [React 19 `<title>` Docs (`react.dev`)](https://react.dev/reference/react-dom/components/title)
- [Official Repo (`react-helmet-async` on GitHub)](https://github.com/staylor/react-helmet-async)
- Deep dive in this track: [React 19 Features](../15-concurrent-and-modern-react/05-react-19-features.md) and [Server Components & SSR](../15-concurrent-and-modern-react/07-server-components-and-ssr.md)
