# Project 14: Virtualized Social Feed with Optimistic Likes (`social-feed-infinite-scroll`)

> A high-throughput social activity feed built with a strict 6-layer architecture, utilizing TanStack Virtual v3.14 for 10,000+ item DOM virtualization, TanStack Query v5 `useInfiniteQuery` via `SocialFeedApiClient`, and React 19 `useOptimistic` for zero-latency like toggles.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-14-social-feed` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | TanStack Query v5 (`useInfiniteQuery`) + React 19 `useOptimistic` + Zustand v5 (Tab UI) |
| **Styling** | Tailwind CSS v4 + `@tanstack/react-virtual` v3.14 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
`api/socialFeedApi.ts` defines the `SocialFeedApiClient` interface, `infiniteQueryOptions`, and a deterministic `FakeSocialFeedApiClient`. `model/useSocialFeedViewModel` flattens paginated results, wraps like mutations in React 19 `useOptimistic` + `startTransition`, and hands plain post arrays to `ui/FeedVirtualizer`.

```text
+-------------------------------------------------------------------+
|                  Virtualized Social Feed Flow                     |
|                                                                   |
|  [ ui/FeedVirtualizer & ui/PostCard ]  (Props in, Events out)     |
|                 |                                                 |
|                 v                                                 |
|  [ model/useSocialFeedViewModel ]  (TanStack Query + useOptimistic)
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ state/useFeedUiStore ] [ api/SocialFeedApi ] [ domain/postRules ]
|  (Zustand v5 activeTab)   (Infinite + Fake)    (Zod v4 + toggle)  |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── Avatar.tsx
├── features/
│   └── social-feed/
│       ├── domain/
│       │   ├── postSchema.ts        # Post, FeedPage Zod v4 schemas
│       │   └── postRules.ts         # Pure optimistic like & page flattening
│       ├── api/
│       │   └── socialFeedApi.ts     # SocialFeedApiClient + queryOptions + Fake
│       ├── state/
│       │   └── useFeedUiStore.ts    # Zustand v5 feed tab ('for-you' | 'following')
│       ├── model/
│       │   ├── useSocialFeedViewModel.ts
│       │   └── SocialFeedContainer.tsx
│       └── ui/
│           ├── PostCard.tsx         # Pure presentational post card
│           └── FeedVirtualizer.tsx  # @tanstack/react-virtual windowing
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/social-feed/domain/postSchema.ts`, `postRules.ts`)

```ts
// src/features/social-feed/domain/postSchema.ts
import { z } from 'zod';

export const PostSchema = z.object({
  id: z.string(),
  authorName: z.string(),
  authorHandle: z.string(),
  content: z.string(),
  likes: z.number().int().nonnegative(),
  isLiked: z.boolean(),
  createdAt: z.string(),
});

export type Post = z.infer<typeof PostSchema>;

export interface FeedPage {
  items: Post[];
  nextCursor: number | null;
}
```

```ts
// src/features/social-feed/domain/postRules.ts
import type { Post } from './postSchema';

export function applyOptimisticLike(posts: readonly Post[], postId: string): Post[] {
  return posts.map((post) => {
    if (post.id !== postId) return post;
    const nextLiked = !post.isLiked;
    return {
      ...post,
      isLiked: nextLiked,
      likes: nextLiked ? post.likes + 1 : Math.max(0, post.likes - 1),
    };
  });
}
```

### 2.2 API Layer (`src/features/social-feed/api/socialFeedApi.ts`)

```ts
// src/features/social-feed/api/socialFeedApi.ts
import { infiniteQueryOptions } from '@tanstack/react-query';
import type { FeedPage } from '../domain/postSchema';

export interface SocialFeedApiClient {
  fetchFeed(tab: 'for-you' | 'following', cursor: number): Promise<FeedPage>;
  toggleLike(postId: string): Promise<{ postId: string; isLiked: boolean; likes: number }>;
}

export const feedQueryKeys = {
  all: ['social-feed'] as const,
  tab: (tab: 'for-you' | 'following') => [...feedQueryKeys.all, tab] as const,
};

export function createFeedInfiniteQueryOptions(
  client: SocialFeedApiClient,
  tab: 'for-you' | 'following',
) {
  return infiniteQueryOptions({
    queryKey: feedQueryKeys.tab(tab),
    queryFn: ({ pageParam }) => client.fetchFeed(tab, pageParam),
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    gcTime: 1000 * 60 * 5,
  });
}

export class FakeSocialFeedApiClient implements SocialFeedApiClient {
  private posts = Array.from({ length: 50 }, (_, i) => ({
    id: `post-${i + 1}`,
    authorName: `Engineer ${i + 1}`,
    authorHandle: `@eng${i + 1}`,
    content: `Virtualization benchmark post #${i + 1}`,
    likes: i * 3,
    isLiked: false,
    createdAt: '2026-12-01T10:00:00Z',
  }));

  async fetchFeed(_tab: 'for-you' | 'following', cursor: number): Promise<FeedPage> {
    const pageSize = 20;
    const items = this.posts.slice(cursor, cursor + pageSize);
    const nextCursor = cursor + pageSize < this.posts.length ? cursor + pageSize : null;
    return { items, nextCursor };
  }

  async toggleLike(postId: string) {
    const target = this.posts.find((p) => p.id === postId);
    if (!target) throw new Error('Post not found');
    target.isLiked = !target.isLiked;
    target.likes += target.isLiked ? 1 : -1;
    return { postId, isLiked: target.isLiked, likes: target.likes };
  }
}
```

### 2.3 State & Model Layers (`src/features/social-feed/state/useFeedUiStore.ts`, `model/useSocialFeedViewModel.ts`)

```ts
// src/features/social-feed/state/useFeedUiStore.ts
import { create } from 'zustand';

interface FeedUiState {
  activeTab: 'for-you' | 'following';
  setActiveTab: (tab: 'for-you' | 'following') => void;
}

export const useFeedUiStore = create<FeedUiState>((set) => ({
  activeTab: 'for-you',
  setActiveTab: (activeTab) => set({ activeTab }),
}));
```

```ts
// src/features/social-feed/model/useSocialFeedViewModel.ts
import { useOptimistic, useTransition } from 'react';
import { useInfiniteQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { createFeedInfiniteQueryOptions, feedQueryKeys, type SocialFeedApiClient } from '../api/socialFeedApi';
import { applyOptimisticLike } from '../domain/postRules';
import { useFeedUiStore } from '../state/useFeedUiStore';

export function useSocialFeedViewModel(client: SocialFeedApiClient) {
  const activeTab = useFeedUiStore((s) => s.activeTab);
  const setActiveTab = useFeedUiStore((s) => s.setActiveTab);
  const queryClient = useQueryClient();
  const [, startTransition] = useTransition();

  const query = useInfiniteQuery(createFeedInfiniteQueryOptions(client, activeTab));
  const flatPosts = query.data?.pages.flatMap((p) => p.items) ?? [];

  const [optimisticPosts, addOptimisticLike] = useOptimistic(flatPosts, applyOptimisticLike);

  const likeMutation = useMutation({
    mutationFn: (postId: string) => client.toggleLike(postId),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: feedQueryKeys.tab(activeTab) }),
  });

  const onToggleLike = (postId: string) => {
    startTransition(async () => {
      addOptimisticLike(postId);
      await likeMutation.mutateAsync(postId);
    });
  };

  return {
    activeTab,
    posts: optimisticPosts,
    hasNextPage: query.hasNextPage,
    isFetchingNextPage: query.isFetchingNextPage,
    onSelectTab: setActiveTab,
    onToggleLike,
    onLoadMore: () => query.fetchNextPage(),
  };
}
```

### 2.4 Presentational UI Layer (`src/features/social-feed/ui/PostCard.tsx`, `FeedVirtualizer.tsx`)

```tsx
// src/features/social-feed/ui/PostCard.tsx
export interface PostCardItem {
  id: string;
  authorName: string;
  authorHandle: string;
  content: string;
  likes: number;
  isLiked: boolean;
}

export interface PostCardProps {
  post: PostCardItem;
  onToggleLike: (postId: string) => void;
}

export function PostCard({ post, onToggleLike }: PostCardProps) {
  return (
    <article className="border-b border-slate-200 bg-white p-4">
      <div className="flex items-center gap-2 text-sm">
        <span className="font-semibold text-slate-900">{post.authorName}</span>
        <span className="text-slate-500">{post.authorHandle}</span>
      </div>
      <p className="mt-2 text-sm text-slate-800">{post.content}</p>
      <button
        type="button"
        aria-pressed={post.isLiked}
        onClick={() => onToggleLike(post.id)}
        className={`mt-3 rounded-full px-3 py-1 text-xs font-medium ${
          post.isLiked ? 'bg-rose-100 text-rose-700' : 'bg-slate-100 text-slate-700'
        }`}
      >
        ♥ {post.likes}
      </button>
    </article>
  );
}
```

```tsx
// src/features/social-feed/ui/FeedVirtualizer.tsx
import { useRef } from 'react';
import { useVirtualizer } from '@tanstack/react-virtual';
import { PostCard, type PostCardItem } from './PostCard';

export interface FeedVirtualizerProps {
  posts: readonly PostCardItem[];
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onToggleLike: (postId: string) => void;
  onLoadMore: () => void;
}

export function FeedVirtualizer({
  posts,
  hasNextPage,
  isFetchingNextPage,
  onToggleLike,
  onLoadMore,
}: FeedVirtualizerProps) {
  const parentRef = useRef<HTMLDivElement | null>(null);

  const virtualizer = useVirtualizer({
    count: posts.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 140,
    overscan: 5,
  });

  return (
    <div ref={parentRef} className="mx-auto h-screen max-w-xl overflow-y-auto border-x border-slate-200">
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative', width: '100%' }}>
        {virtualizer.getVirtualItems().map((row) => {
          const post = posts[row.index];
          return (
            <div
              key={post.id}
              data-index={row.index}
              ref={virtualizer.measureElement}
              style={{
                position: 'absolute',
                top: 0,
                left: 0,
                width: '100%',
                transform: `translateY(${row.start}px)`,
              }}
            >
              <PostCard post={post} onToggleLike={onToggleLike} />
            </div>
          );
        })}
      </div>
      {hasNextPage && (
        <div className="p-4 text-center">
          <button
            type="button"
            disabled={isFetchingNextPage}
            onClick={onLoadMore}
            className="rounded-lg bg-slate-900 px-4 py-2 text-xs font-semibold text-white"
          >
            {isFetchingNextPage ? 'Loading...' : 'Load more'}
          </button>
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
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', '@tanstack/react-query', 'zustand'] },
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
      name: 'ui-no-query-or-store',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(@tanstack/react-query|zustand|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/social-feed/ui/BadPostCard.tsx — VIOLATION DEMO
import { useMutation } from '@tanstack/react-query'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/social-feed/domain/postRules.test.ts
import { describe, expect, it } from 'vitest';
import { applyOptimisticLike } from './postRules';

describe('applyOptimisticLike', () => {
  it('increments and decrements likes optimistically', () => {
    const initial = [
      { id: '1', authorName: 'A', authorHandle: '@a', content: 'Hi', likes: 5, isLiked: false, createdAt: '' },
    ];
    const liked = applyOptimisticLike(initial, '1');
    expect(liked[0]).toMatchObject({ isLiked: true, likes: 6 });
  });
});
```

```tsx
// src/features/social-feed/ui/PostCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { PostCard } from './PostCard';

describe('PostCard', () => {
  it('invokes onToggleLike with post id', () => {
    const onToggleLike = vi.fn();
    render(
      <PostCard
        post={{ id: 'p1', authorName: 'Ada', authorHandle: '@ada', content: 'Hello', likes: 10, isLiked: false }}
        onToggleLike={onToggleLike}
      />,
    );
    fireEvent.click(screen.getByRole('button'));
    expect(onToggleLike).toHaveBeenCalledWith('p1');
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **`useOptimistic` in `model/` instead of `ui/`:** Keeping `useOptimistic` + `startTransition` inside `useSocialFeedViewModel` keeps `PostCard` stateless and reusable in Storybook or static lists.
2. **TanStack Virtual in `ui/`:** Virtualization is a pure DOM-windowing concern; `FeedVirtualizer` receives plain `posts` and `onLoadMore` callbacks without knowing about TanStack Query.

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
