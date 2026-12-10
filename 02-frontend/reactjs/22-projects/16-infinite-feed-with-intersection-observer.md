# Project 16: Infinite Feed with Intersection Observer (`infinite-feed-with-intersection-observer`)

> A paginated content feed built with a strict 6-layer architecture, combining `react-intersection-observer` v11.0.1 inside `shared/dom-hooks/`, TanStack Query v5 `useInfiniteQuery` in `api/` + `model/`, pure cursor deduplication in `domain/`, and a pure `ui/` feed list receiving a `sentinelRef` prop.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-16-infinite-feed-io` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | TanStack Query v5 (`useInfiniteQuery`) + Zustand v5 (Category Filter) |
| **Styling** | Tailwind CSS v4 + `react-intersection-observer` v11.0.1 |
| **Complexity Level** | Intermediate / Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
The Intersection Observer lifecycle lives in `shared/dom-hooks/useInfiniteSentinel.ts` so neither `ui/` nor `model/` couples directly to DOM observer setup. `model/useInfiniteArticlesViewModel` triggers `fetchNextPage()` when `inView` becomes `true` and `hasNextPage` is available, then passes `sentinelRef` down as a plain callback ref prop to `ui/ArticleFeedList`.

```text
+-------------------------------------------------------------------+
|              Infinite Feed + Intersection Observer Flow           |
|                                                                   |
|  [ ui/ArticleFeedList ]  (Renders items + <div ref={sentinelRef}>)|
|                 ^                                                 |
|                 | (plain props + sentinelRef)                     |
|  [ model/useInfiniteArticlesViewModel ]                           |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ shared/dom-hooks ] [ api/ArticlesApi ]  [ domain/feedRules ]   |
|  (react-intersection- (useInfiniteQuery)   (Zod v4 + dedupeById)  |
|   observer v11.0.1)                                               |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── dom-hooks/
│       └── useInfiniteSentinel.ts    # Neutral react-intersection-observer v11 wrapper
├── features/
│   └── infinite-feed/
│       ├── domain/
│       │   ├── articleSchema.ts      # Article & CursorPage Zod v4 schemas
│       │   └── feedRules.ts          # Pure dedupeById across overlapping cursors
│       ├── api/
│       │   └── articlesApi.ts        # ArticlesApiClient + infiniteQueryOptions + Fake
│       ├── state/
│       │   └── useFeedCategoryStore.ts
│       ├── model/
│       │   ├── useInfiniteArticlesViewModel.ts
│       │   └── InfiniteArticlesContainer.tsx
│       └── ui/
│           ├── CategoryTabs.tsx
│           └── ArticleFeedList.tsx   # Pure list + sentinelRef callback prop
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Shared DOM Hook (`src/shared/dom-hooks/useInfiniteSentinel.ts`)

```ts
// src/shared/dom-hooks/useInfiniteSentinel.ts
import { useEffect } from 'react';
import { useInView } from 'react-intersection-observer';

export interface InfiniteSentinelOptions {
  enabled: boolean;
  onReachEnd: () => void;
  rootMargin?: string;
}

export function useInfiniteSentinel({
  enabled,
  onReachEnd,
  rootMargin = '200px',
}: InfiniteSentinelOptions) {
  const { ref, inView } = useInView({ rootMargin });

  useEffect(() => {
    if (inView && enabled) {
      onReachEnd();
    }
  }, [inView, enabled, onReachEnd]);

  return { sentinelRef: ref };
}
```

### 2.2 Domain Layer (`src/features/infinite-feed/domain/articleSchema.ts`, `feedRules.ts`)

```ts
// src/features/infinite-feed/domain/articleSchema.ts
import { z } from 'zod';

export const ArticleSchema = z.object({
  id: z.string(),
  title: z.string(),
  category: z.enum(['all', 'react', 'architecture']),
  summary: z.string(),
});

export type Article = z.infer<typeof ArticleSchema>;

export interface CursorPage {
  items: Article[];
  nextCursor: string | null;
}
```

```ts
// src/features/infinite-feed/domain/feedRules.ts
import type { Article } from './articleSchema';

/** Deduplicates articles when cursor pagination shifts due to newly inserted items. */
export function dedupeArticles(pages: ReadonlyArray<{ items: readonly Article[] }>): Article[] {
  const seen = new Set<string>();
  const result: Article[] = [];
  for (const page of pages) {
    for (const item of page.items) {
      if (!seen.has(item.id)) {
        seen.add(item.id);
        result.push(item);
      }
    }
  }
  return result;
}
```

### 2.3 API & State Layers (`src/features/infinite-feed/api/articlesApi.ts`, `state/useFeedCategoryStore.ts`)

```ts
// src/features/infinite-feed/api/articlesApi.ts
import { infiniteQueryOptions } from '@tanstack/react-query';
import type { Article, CursorPage } from '../domain/articleSchema';

export interface ArticlesApiClient {
  listArticles(category: Article['category'], cursor: string | null): Promise<CursorPage>;
}

export const articleQueryKeys = {
  all: ['articles'] as const,
  category: (category: Article['category']) => [...articleQueryKeys.all, category] as const,
};

export function createArticlesInfiniteOptions(
  client: ArticlesApiClient,
  category: Article['category'],
) {
  return infiniteQueryOptions({
    queryKey: articleQueryKeys.category(category),
    queryFn: ({ pageParam }) => client.listArticles(category, pageParam),
    initialPageParam: null as string | null,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    gcTime: 1000 * 60 * 5,
  });
}

export class FakeArticlesApiClient implements ArticlesApiClient {
  private readonly items: Article[] = Array.from({ length: 35 }, (_, i) => ({
    id: `art-${i + 1}`,
    title: `Engineering Note #${i + 1}`,
    category: i % 2 === 0 ? 'react' : 'architecture',
    summary: 'Deep dive into layered React 19 architecture.',
  }));

  async listArticles(category: Article['category'], cursor: string | null): Promise<CursorPage> {
    const filtered =
      category === 'all' ? this.items : this.items.filter((a) => a.category === category);
    const start = cursor ? Number(cursor) : 0;
    const pageSize = 10;
    const slice = filtered.slice(start, start + pageSize);
    const nextCursor = start + pageSize < filtered.length ? String(start + pageSize) : null;
    return { items: slice, nextCursor };
  }
}
```

```ts
// src/features/infinite-feed/state/useFeedCategoryStore.ts
import { create } from 'zustand';
import type { Article } from '../domain/articleSchema';

interface FeedCategoryState {
  category: Article['category'];
  setCategory: (category: Article['category']) => void;
}

export const useFeedCategoryStore = create<FeedCategoryState>((set) => ({
  category: 'all',
  setCategory: (category) => set({ category }),
}));
```

### 2.4 Model & UI Layers (`src/features/infinite-feed/model/useInfiniteArticlesViewModel.ts`, `ui/ArticleFeedList.tsx`)

```ts
// src/features/infinite-feed/model/useInfiniteArticlesViewModel.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { useInfiniteSentinel } from '../../../shared/dom-hooks/useInfiniteSentinel';
import { createArticlesInfiniteOptions, type ArticlesApiClient } from '../api/articlesApi';
import { dedupeArticles } from '../domain/feedRules';
import { useFeedCategoryStore } from '../state/useFeedCategoryStore';

export function useInfiniteArticlesViewModel(client: ArticlesApiClient) {
  const category = useFeedCategoryStore((s) => s.category);
  const setCategory = useFeedCategoryStore((s) => s.setCategory);

  const query = useInfiniteQuery(createArticlesInfiniteOptions(client, category));
  const articles = query.data ? dedupeArticles(query.data.pages) : [];

  const { sentinelRef } = useInfiniteSentinel({
    enabled: Boolean(query.hasNextPage) && !query.isFetchingNextPage,
    onReachEnd: () => {
      void query.fetchNextPage();
    },
  });

  return {
    category,
    articles,
    isLoading: query.isPending,
    isFetchingNextPage: query.isFetchingNextPage,
    hasNextPage: Boolean(query.hasNextPage),
    sentinelRef,
    onCategoryChange: setCategory,
  };
}
```

```tsx
// src/features/infinite-feed/ui/ArticleFeedList.tsx
import type { Ref } from 'react';

export interface ArticleCardItem {
  id: string;
  title: string;
  category: string;
  summary: string;
}

export interface ArticleFeedListProps {
  articles: readonly ArticleCardItem[];
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  sentinelRef: Ref<HTMLDivElement>;
}

export function ArticleFeedList({
  articles,
  hasNextPage,
  isFetchingNextPage,
  sentinelRef,
}: ArticleFeedListProps) {
  return (
    <div className="mx-auto max-w-2xl space-y-3 p-4">
      {articles.map((article) => (
        <article key={article.id} className="rounded-xl border border-slate-200 bg-white p-4">
          <span className="text-xs font-semibold uppercase text-blue-600">{article.category}</span>
          <h3 className="mt-1 text-base font-bold text-slate-900">{article.title}</h3>
          <p className="mt-1 text-sm text-slate-600">{article.summary}</p>
        </article>
      ))}
      {hasNextPage && (
        <div ref={sentinelRef} className="py-6 text-center text-xs text-slate-500">
          {isFetchingNextPage ? 'Loading more articles...' : 'Scroll for more'}
        </div>
      )}
    </div>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  ...tseslint.configs.recommended,
  reactHooks.configs.flat.recommended,
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            '**/api/**',
            '**/state/**',
            '**/model/**',
            '**/domain/**',
            'react-intersection-observer',
            '@tanstack/react-query',
          ],
        },
      ],
    },
  },
);
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-import-observer-or-query',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(react-intersection-observer|@tanstack/react-query|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/infinite-feed/ui/BadFeedList.tsx — VIOLATION DEMO
import { useInView } from 'react-intersection-observer'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/infinite-feed/domain/feedRules.test.ts
import { describe, expect, it } from 'vitest';
import { dedupeArticles } from './feedRules';

describe('dedupeArticles', () => {
  it('removes duplicate article IDs across pages', () => {
    const result = dedupeArticles([
      { items: [{ id: '1', title: 'A', category: 'react', summary: '' }] },
      {
        items: [
          { id: '1', title: 'A', category: 'react', summary: '' },
          { id: '2', title: 'B', category: 'react', summary: '' },
        ],
      },
    ]);
    expect(result.map((a) => a.id)).toEqual(['1', '2']);
  });
});
```

```tsx
// src/features/infinite-feed/ui/ArticleFeedList.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { ArticleFeedList } from './ArticleFeedList';

describe('ArticleFeedList', () => {
  it('renders articles and sentinel when hasNextPage is true', () => {
    render(
      <ArticleFeedList
        articles={[{ id: '1', title: 'Layered React', category: 'react', summary: 'Clean UI' }]}
        hasNextPage={true}
        isFetchingNextPage={false}
        sentinelRef={vi.fn()}
      />,
    );
    expect(screen.getByText('Layered React')).toBeInTheDocument();
    expect(screen.getByText('Scroll for more')).toBeInTheDocument();
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **`sentinelRef` passed as a React 19 `Ref<HTMLDivElement>` prop:** `ui/ArticleFeedList` does not import `react-intersection-observer`, making it trivial to test in Vitest without mocking `IntersectionObserver` in every UI component test.
2. **Cursor deduplication in `domain/`:** Real-world feeds shift when new posts are published between page fetches; `dedupeArticles` guarantees stable React keys.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run build
```
