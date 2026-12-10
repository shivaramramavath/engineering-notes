# React Markdown (`react-markdown`)

- **Category**: UI Primitives / Content Rendering
- **Package**: `react-markdown`
- **Version tested**: `10.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/ui/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`react-markdown` safely renders Markdown strings into React elements via `remark` and `rehype` AST pipelines—**without** `dangerouslySetInnerHTML`. Because it builds a virtual DOM tree instead of injecting raw HTML, it prevents XSS by default and lets you map Markdown tags (`a`, `code`, `pre`, `table`) to your own `shared/ui/` components.

**Use it when:**
- Rendering user-generated Markdown (comments, AI chat responses, docs, release notes) safely.
- Customizing code blocks, links, or callouts using `components={{ ... }}`.

**Do NOT use it when:**
- Rendering static build-time documentation pages where MDX (`@mdx-js/react`) compiles Markdown at build time with zero runtime parser weight.
- Enabling `rehype-raw` on untrusted user input without `rehype-sanitize` — raw HTML re-introduces XSS risks.

---

## 2. Installation & Setup

```bash
npm install react-markdown remark-gfm
```

- `remark-gfm` adds GitHub Flavored Markdown (tables, strikethrough, task lists, autolinks).
- If you add `rehype-raw` for embedded HTML, always pair it with `rehype-sanitize`.

---

## 3. Minimal Layered Example

Wrap `Markdown` in a `shared/ui/MarkdownRenderer.tsx` component so plugin configuration and safe link rules stay centralized.

```tsx
// src/shared/ui/MarkdownRenderer.tsx — UI only (no api/, state/, or model/ imports)
import Markdown from 'react-markdown';
import remarkGfm from 'remark-gfm';

export interface MarkdownRendererProps {
  content: string;
}

export function MarkdownRenderer({ content }: MarkdownRendererProps) {
  return (
    <div className="prose prose-slate max-w-none">
      <Markdown
        remarkPlugins={[remarkGfm]}
        components={{
          a: ({ href, children, ...props }) => (
            <a
              href={href}
              target="_blank"
              rel="noopener noreferrer"
              className="text-blue-600 underline"
              {...props}
            >
              {children}
            </a>
          ),
        }}
      >
        {content}
      </Markdown>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Markdown>` | Default export rendering Markdown to React | `shared/ui/` | Safe by default; ignores raw HTML unless `rehype-raw` is added |
| `remarkPlugins` | Markdown AST plugins (e.g. `remarkGfm`) | `shared/ui/` | Transforms mdast before converting to HTML AST |
| `rehypePlugins` | HTML AST plugins (e.g. `rehypeSanitize`) | `shared/ui/` | Transforms hast before rendering React elements |
| `components` | Map HTML tag names to custom React components | `shared/ui/` | Great for syntax-highlighted `<pre>` / `<code>` |
| `urlTransform` | Filters/sanitizes `href` and `src` protocols | `shared/ui/` | Default blocks `javascript:` URLs |

---

## 5. Gotchas & Common Mistakes

- **Adding `rehype-raw` without `rehype-sanitize`:** Untrusted Markdown containing `<script>` or `<img onerror=...>` becomes an XSS vulnerability if raw HTML is parsed unsanitized.
- **Re-creating `remarkPlugins` / `components` objects on every render in hot streaming UIs:** In AI token-streaming chat views, hoist plugin arrays to module scope so React doesn't needlessly tear down custom elements.
- **Fetching Markdown inside `ui/`:** `model/`/`api/` fetches the Markdown string and passes `content: string` as a prop to `MarkdownRenderer`.

---

## 6. Layer Fit & Replaceability

`react-markdown` belongs strictly in `shared/ui/`. Wrapping it in `<MarkdownRenderer content={...} />` shields features from `remark`/`rehype` plugin upgrades and makes swapping to a build-time MDX pipeline or another parser trivial.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-markdown` on GitHub)](https://github.com/remarkjs/react-markdown)
- Deep dive in this track: [Semantic HTML](../08-accessibility/00-semantic-html.md)
