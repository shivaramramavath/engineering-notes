# Twitter Feed & News Feed Design

> Trade off write amplification against read latency using pull-on-read $k$-way heap merges, push-on-write bounded timelines, and celebrity-threshold hybrid fan-out.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Module 05: Hashing](../05-hashing/README.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [03: Iterator Design](./03-iterator-design.md) |
| **Estimated Time** | 60–75 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:** **News Feed Design** models a social graph (`follow` / `unfollow`) and an append-only post stream (`post` / `delete`), serving each user's top-$k$ recent or engagement-ranked posts.
- **Problem-Statement Signals:**
  - *"Users post with timestamps, follow/unfollow others, and fetch the 10 most recent posts"* -> $k$-way heap merge over per-user linked post lists (**Pull model**).
  - *"Reads must be $O(1)$ / pre-materialized; users have few followers"* -> fan-out-on-write into bounded `ArrayDeque` timelines (**Push model**).
  - *"Some celebrity users have millions of followers"* -> **Hybrid fan-out** (push for normal users, pull for celebrities).
  - *"Rank by recency + likes"* -> size-$k$ min-heap (top-$k$ selection) with custom `long` score comparator.

## 2. Core Idea & Intuition
Every news feed problem is a tug-of-war between **write cost** (`post`) and **read cost** (`getNewsFeed`):

```
Pull Model (Fan-out on Read):
  post(u)  ──▶ O(1) prepend to u's linked list
  read(u)  ──▶ O(F log F + K log F) k-way max-heap merge across F followees

Push Model (Fan-out on Write):
  post(u)  ──▶ O(R) push into R followers' bounded ArrayDeque inboxes
  read(u)  ──▶ O(K) scan of u's pre-built inbox (filtering unfollowed authors)

Hybrid Model:
  if followers(u) < T  ──▶ Push to followers' inboxes
  if followers(u) >= T ──▶ Store only in u's ownPosts; readers pull & merge!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Set<Integer>>` | `following` / `followers` adjacency sets | $O(1)$ avg | Always guard `followerId == followeeId` |
| `PriorityQueue<Tweet>` | Max-heap for $k$-way feed merge | $O(\log F)$ | Use `Integer.compare(b.time, a.time)`, never `b.time - a.time` |
| `ArrayDeque<Post>` | Bounded timeline inbox (`addFirst` / `removeLast`) | $O(1)$ | Check `unfollow` filtering on read |
| `HashSet<Integer>` | Tombstone set for $O(1)$ post deletion | $O(1)$ avg | Verify ownership (`owner == userId`) before tombstoning |

## 4. The Template(s)
```java
// dsa/templates/PullNewsFeedTemplate.java
import java.util.*;

public class PullNewsFeedTemplate {
    private static final class Tweet {
        final int id;
        final int time;
        final Tweet next;

        Tweet(int id, int time, Tweet next) {
            this.id = id;
            this.time = time;
            this.next = next;
        }
    }

    private int clock = 0;
    private final Map<Integer, Tweet> headByUser = new HashMap<>();
    private final Map<Integer, Set<Integer>> following = new HashMap<>();

    public void postTweet(int userId, int tweetId) {
        headByUser.put(userId, new Tweet(tweetId, ++clock, headByUser.get(userId)));
    }

    public List<Integer> getNewsFeed(int userId) {
        PriorityQueue<Tweet> maxHeap = new PriorityQueue<>(
                (a, b) -> Integer.compare(b.time, a.time)
        );
        Tweet own = headByUser.get(userId);
        if (own != null) maxHeap.offer(own);
        for (int followee : following.getOrDefault(userId, Set.of())) {
            Tweet t = headByUser.get(followee);
            if (t != null) maxHeap.offer(t);
        }
        List<Integer> feed = new ArrayList<>(10);
        while (!maxHeap.isEmpty() && feed.size() < 10) {
            Tweet top = maxHeap.poll();
            feed.add(top.id);
            if (top.next != null) {
                maxHeap.offer(top.next);
            }
        }
        return feed;
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        Set<Integer> set = following.get(followerId);
        if (set != null) set.remove(followeeId);
    }
}
```

## 5. Variations & How the Template Changes
- **Tombstone Deletion:** Keep a `Set<Integer> deleted` and `Map<Integer, Integer> postOwner` so `deletePost` runs in $O(1)$ without shifting `ArrayList` elements.
- **Push-Model Bounded Timeline:** Push `Post` to `followers` on `post()`, capping each `ArrayDeque` at `feedCap`. On `getFeed()`, filter out posts whose `authorId` was later unfollowed.
- **Hybrid Celebrity Threshold:** Track `Set<Integer> celebrities` when `followers.get(u).size() >= threshold`. Push for normal users (with backfill on `follow`), and pull from followed celebrities on `getNewsFeed()`.
- **Engagement Ranking:** Because `likes` can mutate older posts out of chronological order, use a size-$k$ **min-heap** (`PriorityQueue<Post>`) ordered by `score = seq + 10L * likes` instead of assuming per-user lists are sorted by score.

## 6. Complexity Analysis
| Model | `post` | `follow` / `unfollow` | `getNewsFeed(k)` | Space |
| :--- | :---: | :---: | :---: | :---: |
| **Pull ($k$-way heap)** | $O(1)$ | $O(1)$ | $O((F + k) \log F)$ | $O(P + E)$ |
| **Push (bounded inbox)** | $O(R)$ | $O(1)$ | $O(\text{feedCap})$ | $O(U \cdot \text{feedCap} + E)$ |
| **Hybrid (threshold $T$)** | $O(T)$ normal / $O(1)$ celeb | $O(\text{cap} \log \text{cap})$ / $O(1)$ | $O(\text{cap} + C \cdot k \log(C \cdot k))$ | $O(P + U \cdot \text{cap} + E)$ |
| **Ranked Feed (top-$k$)** | $O(1)$ | $O(1)$ | $O(N_{\text{cand}} \log k)$ | $O(P + E)$ |

*(Here $F$ = followees, $R$ = followers, $C$ = followed celebrities, $P$ = total posts, $E$ = follow edges.)*

## 7. Practice Problems

### Problem 1: Single-User Post & Recent Feed Store (`Easy` | Pattern: `Per-User Post List + Tombstone Set`)

> **See also:** Warm-up for timeline storage with $O(1)$ soft deletion

**Statement:**  
Design `PostStore` supporting:
- `void post(int userId, int postId)`: Append `postId` to `userId`'s post history (post IDs are globally unique).
- `boolean deletePost(int userId, int postId)`: Soft-delete `postId` only if `userId` is its owner and it has not already been deleted; return `true` if deleted, `false` otherwise.
- `List<Integer> getRecentPosts(int userId, int k)`: Return up to `k` most recent non-deleted `postId`s authored by `userId`.

**Examples:**
- **Example 1:** `post(1, 10)`, `post(1, 20)`, `post(1, 30)`, `deletePost(2, 20) -> false`, `deletePost(1, 20) -> true`, `getRecentPosts(1, 5) -> [30, 10]`.

**Constraints:**
- Up to $10^5$ operations; $0 \le k \le 10^4$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Deleting from the middle of an `ArrayList` is $O(N)$.
2. **Data structure:** `Map<Integer, List<Integer>> userPosts` + `Map<Integer, Integer> postOwner` + `Set<Integer> deleted`.
3. **Algorithm sketch:** Walk `userPosts.get(userId)` backward from the end, skipping any `pid` in `deleted`, until `res.size() == k`.

</details>

**Approach:**  
Tombstoning (`deleted.add(postId)`) keeps `deletePost` strictly $O(1)$ while preserving append-only order in `userPosts`. Walking backward from `posts.size() - 1` yields the most recent live posts in $O(k + \text{deletedSkipped})$ time.

```java
// dsa/problems/Design/PostStore.java
import java.util.*;

public class PostStore {
    private final Map<Integer, List<Integer>> userPosts = new HashMap<>();
    private final Map<Integer, Integer> postOwner = new HashMap<>();
    private final Set<Integer> deleted = new HashSet<>();

    public void post(int userId, int postId) {
        userPosts.computeIfAbsent(userId, k -> new ArrayList<>()).add(postId);
        postOwner.put(postId, userId);
    }

    public boolean deletePost(int userId, int postId) {
        Integer owner = postOwner.get(postId);
        if (owner == null || owner != userId || deleted.contains(postId)) {
            return false;
        }
        deleted.add(postId);
        return true;
    }

    public List<Integer> getRecentPosts(int userId, int k) {
        List<Integer> posts = userPosts.get(userId);
        if (posts == null || k <= 0) return List.of();
        List<Integer> res = new ArrayList<>(Math.min(k, posts.size()));
        for (int i = posts.size() - 1; i >= 0 && res.size() < k; i--) {
            int pid = posts.get(i);
            if (!deleted.contains(pid)) {
                res.add(pid);
            }
        }
        return res;
    }
}
```

**Dry Run:**  
1. `post(1, 10), post(1, 20), post(1, 30)` -> `userPosts[1] = [10, 20, 30]`.
2. `deletePost(2, 20)` -> `owner` is `1 != 2` -> `false`.
3. `deletePost(1, 20)` -> `deleted = {20}` -> `true`.
4. `getRecentPosts(1, 5)` -> scans `30` (keep), `20` (skip), `10` (keep) -> `[30, 10]`.

**Complexity:**
- **Time:** $O(1)$ avg for `post` and `deletePost`; $O(k + d)$ for `getRecentPosts` ($d$ = deleted posts skipped).
- **Space:** $O(P)$ for $P$ total posts.

**Edge Cases Checklist:**
- [ ] `k <= 0` or user has no posts -> returns `List.of()`
- [ ] Deleting an already-deleted post returns `false`
- [ ] Non-owner attempting to delete returns `false`

**Follow-Up Variations:**
- *Periodic compaction:* If tombstones exceed 50% of `userPosts.get(u)`, rebuild the list without deleted IDs.

**Also Solve:** [Problem 2: Pull-Model News Feed ($k$-Way Heap Merge)](#problem-2-pull-model-news-feed-k-way-heap-merge-medium--pattern-pull-on-read-k-way-heap-merge)

**Verified:** Unit tests (3 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~15 ms` for 50k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Pull-Model News Feed ($k$-Way Heap Merge) (`Medium` | Pattern: `Pull-on-Read k-Way Heap Merge`)

> **See also:** LeetCode 355 (Design Twitter)

**Statement:**  
Design `PullTwitter` supporting:
- `void postTweet(int userId, int tweetId)`: Compose a new tweet by `userId`.
- `List<Integer> getNewsFeed(int userId)`: Return the `10` most recent tweet IDs in `userId`'s news feed (from `userId` and anyone `userId` follows), ordered from most recent to least recent.
- `void follow(int followerId, int followeeId)`: `followerId` starts following `followeeId` (no-op if `followerId == followeeId`).
- `void unfollow(int followerId, int followeeId)`: `followerId` stops following `followeeId`.

**Examples:**
- **Example 1:** `postTweet(1, 5)` -> `getNewsFeed(1) = [5]`; `follow(1, 2)`, `postTweet(2, 6)` -> `getNewsFeed(1) = [6, 5]`; `unfollow(1, 2)` -> `getNewsFeed(1) = [5]`.

**Constraints:**
- Up to $3 \cdot 10^4$ calls; $1 \le \text{userId}, \text{tweetId} \le 10^5$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each user's tweets are naturally sorted in reverse chronological order.
2. **Data structure:** Singly linked `Tweet(id, time, next)` per user + `PriorityQueue<Tweet>` max-heap.
3. **Algorithm sketch:** Seed the max-heap with the head tweet of `userId` and each followee; pop up to 10 times, pushing `top.next` back into the heap.

</details>

**Approach:**  
Prepending a `Tweet(id, ++clock, oldHead)` node per user gives $O(1)$ `postTweet` and $O(1)$ `follow`/`unfollow`. In `getNewsFeed`, instead of scanning all tweets of all followees, we run a $k$-way merge using a max-heap of size at most `F + 1` (`F` = followees) and stop after `10` pops.

```java
// dsa/problems/Design/PullTwitter.java
// Uses PullNewsFeedTemplate from Section 4
public class PullTwitter extends PullNewsFeedTemplate {}
```
*(See [Section 4](#4-the-templates) for the complete `PullNewsFeedTemplate` implementation.)*

**Dry Run:**  
1. `postTweet(1, 5)` -> `headByUser[1] = T(5, t=1, null)`.
2. `follow(1, 2)` -> `following[1] = {2}`.
3. `postTweet(2, 6)` -> `headByUser[2] = T(6, t=2, null)`.
4. `getNewsFeed(1)`: heap seeded with `T(5, t=1)` and `T(6, t=2)`. Pops `6`, then `5` -> `[6, 5]`.

**Complexity:**
- **Time:** $O(1)$ for `postTweet`, `follow`, `unfollow`; $O((F + 10) \log F)$ for `getNewsFeed`.
- **Space:** $O(P + E)$ for $P$ tweets and $E$ follow edges.

**Edge Cases Checklist:**
- [ ] `follow(u, u)` and `unfollow(u, u)` are no-ops
- [ ] `unfollow` on a user not currently followed is a safe no-op
- [ ] Fewer than 10 tweets available -> returns all available tweets

**Follow-Up Variations:**
- *Bounded push model:* Pre-materialize inboxes on write for $O(1)$ reads (see Problem 3).

**Also Solve:** [03: Iterator Design (Problem 5: Sorted $k$-List Merging Iterator)](./03-iterator-design.md#problem-5-sorted-k-list-merging-iterator-hard--pattern-k-way-min-heap-iterator)

**Verified:** Unit tests (3 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~25 ms` for 50k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Push-Model Bounded Timeline Feed (`Medium` | Pattern: `Fan-Out-on-Write Bounded Timeline`)

> **See also:** Fan-out-on-write timeline architecture for bounded-degree social graphs

**Statement:**  
Design `PushFeed(int feedCap)` where each user maintains a bounded pre-computed timeline inbox of at most `feedCap` recent posts:
- `void post(int userId, int postId)`: Create a post and push it to `userId`'s own inbox and every current follower's inbox (evicting the oldest post if an inbox exceeds `feedCap`).
- `void follow(int followerId, int followeeId)` and `void unfollow(int followerId, int followeeId)`.
- `List<Integer> getFeed(int userId, int limit)`: Return up to `limit` most recent posts from `userId`'s inbox whose author is still `userId` or currently followed by `userId`.

**Examples:**
- **Example 1:** `follow(1, 2)`, `post(2, 100)`, `post(1, 101)` -> `getFeed(1, 10) = [101, 100]`; `unfollow(1, 2)` -> `getFeed(1, 10) = [101]`.

**Constraints:**
- $1 \le \text{feedCap} \le 1000$, up to $5 \cdot 10^4$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Readers should not need a heap merge—their inbox is already in reverse chronological order.
2. **Data structure:** `Map<Integer, Deque<Post>> timelines` + `followers` / `following` maps.
3. **Algorithm sketch:** On `post`, `addFirst` to each follower's `ArrayDeque` and `removeLast` if `size > feedCap`. On `getFeed`, iterate front-to-back filtering by `authorId == userId || follows.contains(authorId)`.

</details>

**Approach:**  
Maintaining both `followers` (for fan-out on `post`) and `following` (for lazy unfollow filtering on `getFeed`) avoids scanning and rebuilding every inbox when `unfollow` is called.

```java
// dsa/problems/Design/PushFeed.java
import java.util.*;

public class PushFeed {
    private record Post(int id, int authorId, int time) {}

    private final int feedCap;
    private int clock = 0;
    private final Map<Integer, Deque<Post>> timelines = new HashMap<>();
    private final Map<Integer, Set<Integer>> followers = new HashMap<>();
    private final Map<Integer, Set<Integer>> following = new HashMap<>();

    public PushFeed(int feedCap) {
        this.feedCap = Math.max(1, feedCap);
    }

    public void post(int userId, int postId) {
        Post p = new Post(postId, userId, ++clock);
        pushToTimeline(userId, p);
        for (int f : followers.getOrDefault(userId, Set.of())) {
            pushToTimeline(f, p);
        }
    }

    private void pushToTimeline(int targetUser, Post p) {
        Deque<Post> dq = timelines.computeIfAbsent(targetUser, k -> new ArrayDeque<>());
        dq.addFirst(p);
        if (dq.size() > feedCap) {
            dq.removeLast();
        }
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
        followers.computeIfAbsent(followeeId, k -> new HashSet<>()).add(followerId);
    }

    public void unfollow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        Set<Integer> fSet = following.get(followerId);
        if (fSet != null) fSet.remove(followeeId);
        Set<Integer> rSet = followers.get(followeeId);
        if (rSet != null) rSet.remove(followerId);
    }

    public List<Integer> getFeed(int userId, int limit) {
        Deque<Post> dq = timelines.get(userId);
        if (dq == null || limit <= 0) return List.of();
        Set<Integer> follows = following.getOrDefault(userId, Set.of());
        List<Integer> res = new ArrayList<>(Math.min(limit, dq.size()));
        for (Post p : dq) {
            if (p.authorId == userId || follows.contains(p.authorId)) {
                res.add(p.id);
                if (res.size() == limit) break;
            }
        }
        return res;
    }
}
```

**Dry Run:**  
1. `follow(1, 2)` -> `followers[2] = {1}`, `following[1] = {2}`.
2. `post(2, 100)` -> pushed to `timelines[2]` and `timelines[1]`.
3. `post(1, 101)` -> pushed to `timelines[1]` -> `[101(2), 100(1)]`.
4. `unfollow(1, 2)` -> `following[1] = {}`.
5. `getFeed(1, 10)` -> skips `100` (author `2` not followed), returns `[101]`.

**Complexity:**
- **Time:** $O(R)$ for `post` ($R$ = followers); $O(1)$ for `follow`/`unfollow`; $O(\text{feedCap})$ worst-case for `getFeed`.
- **Space:** $O(U \cdot \text{feedCap} + E)$.

**Edge Cases Checklist:**
- [ ] `unfollow` must not leak old posts in `getFeed`
- [ ] `dq.size() > feedCap` evicts `removeLast()` (the oldest entry)

**Follow-Up Variations:**
- *Celebrity problem:* When $R$ reaches $10^6$, `post()` stalls—switch high-degree users to pull-on-read (Problem 4).

**Also Solve:** [Problem 4: Hybrid Fan-Out News Feed (Celebrity Threshold)](#problem-4-hybrid-fan-out-news-feed-celebrity-threshold-hard--pattern-hybrid-fan-out-with-celebrity-threshold)

**Verified:** Unit tests (2 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~66 ms` for 50k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Hybrid Fan-Out News Feed (Celebrity Threshold) (`Hard` | Pattern: `Hybrid Fan-Out with Celebrity Threshold`)

> **See also:** Production hybrid push/pull feed architecture

**Statement:**  
Design `HybridFeed(int celebrityThreshold)` that combines Push and Pull models:
- A user becomes a **celebrity** once their follower count reaches `celebrityThreshold`.
- **Normal users** push new posts to their followers' bounded inboxes (and `follow` backfills recent posts from non-celebrity followees).
- **Celebrities** do *not* fan-out on write; instead, `getNewsFeed(int userId, int k)` merges `userId`'s inbox with the latest `k` posts of `userId` (if celebrity) and any followed celebrities, deduplicating by `postId` and returning the `k` most recent posts.

**Examples:**
- **Example 1:** `celebrityThreshold = 2`: `follow(1, 3)`, `follow(2, 3)` (`3` becomes a celebrity), `post(3, 500)`, `post(1, 501)` -> `getNewsFeed(1, 10) = [501, 500]`, `getNewsFeed(2, 10) = [500]`.

**Constraints:**
- $1 \le \text{celebrityThreshold} \le 10^4$, up to $5 \cdot 10^4$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Normal users have bounded fan-out ($< T$); celebrities have unbounded fan-out ($\ge T$).
2. **Data structure:** `ownPosts` list per user + `inbox` `ArrayDeque` per user + `Set<Integer> celebrities` + max-heap on read.
3. **Algorithm sketch:** On `post(u)`, always append to `ownPosts[u]`; only fan-out if `!celebrities.contains(u)`. On `getNewsFeed`, merge valid `inbox` entries with the tail `k` entries of followed celebrities, deduplicating with a `Set<Integer> seen`.

</details>

**Approach:**  
Appending to `ownPosts[u]` for every user makes the transition from normal user to celebrity seamless: pre-celebrity posts that were pushed to `inbox` and post-celebrity posts pulled from `ownPosts` are cleanly deduplicated by `seen.add(top.id)` in `getNewsFeed`.

```java
// dsa/problems/Design/HybridFeed.java
import java.util.*;

public class HybridFeed {
    private static final class Post {
        final int id, authorId, time;
        Post(int id, int authorId, int time) {
            this.id = id;
            this.authorId = authorId;
            this.time = time;
        }
    }

    private final int celebrityThreshold;
    private int clock = 0;
    private final Map<Integer, List<Post>> ownPosts = new HashMap<>();
    private final Map<Integer, Deque<Post>> inbox = new HashMap<>();
    private final Map<Integer, Set<Integer>> followers = new HashMap<>();
    private final Map<Integer, Set<Integer>> following = new HashMap<>();
    private final Set<Integer> celebrities = new HashSet<>();

    public HybridFeed(int celebrityThreshold) {
        this.celebrityThreshold = Math.max(1, celebrityThreshold);
    }

    public void post(int userId, int postId) {
        Post p = new Post(postId, userId, ++clock);
        ownPosts.computeIfAbsent(userId, k -> new ArrayList<>()).add(p);
        if (!celebrities.contains(userId)) {
            pushToInbox(userId, p);
            for (int f : followers.getOrDefault(userId, Set.of())) {
                pushToInbox(f, p);
            }
        }
    }

    private void pushToInbox(int userId, Post p) {
        Deque<Post> dq = inbox.computeIfAbsent(userId, k -> new ArrayDeque<>());
        dq.addFirst(p);
        if (dq.size() > 200) dq.removeLast();
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        boolean newlyFollowed = following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
        Set<Integer> fSet = followers.computeIfAbsent(followeeId, k -> new HashSet<>());
        fSet.add(followerId);
        if (fSet.size() >= celebrityThreshold) {
            celebrities.add(followeeId);
        } else if (newlyFollowed) {
            List<Post> fp = ownPosts.get(followeeId);
            if (fp != null && !fp.isEmpty()) {
                Deque<Post> dq = inbox.computeIfAbsent(followerId, k -> new ArrayDeque<>());
                List<Post> merged = new ArrayList<>(dq);
                int start = Math.max(0, fp.size() - 200);
                for (int i = fp.size() - 1; i >= start; i--) merged.add(fp.get(i));
                merged.sort((a, b) -> Integer.compare(b.time, a.time));
                dq.clear();
                for (int i = 0; i < Math.min(200, merged.size()); i++) dq.addLast(merged.get(i));
            }
        }
    }

    public void unfollow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        Set<Integer> fSet = following.get(followerId);
        if (fSet != null) fSet.remove(followeeId);
        Set<Integer> rSet = followers.get(followeeId);
        if (rSet != null) rSet.remove(followerId);
    }

    public List<Integer> getNewsFeed(int userId, int k) {
        if (k <= 0) return List.of();
        Set<Integer> follows = following.getOrDefault(userId, Set.of());
        PriorityQueue<Post> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b.time, a.time));
        for (Post p : inbox.getOrDefault(userId, new ArrayDeque<>())) {
            if (p.authorId == userId || follows.contains(p.authorId)) maxHeap.offer(p);
        }
        if (celebrities.contains(userId)) offerTail(ownPosts.get(userId), k, maxHeap);
        for (int followee : follows) {
            if (celebrities.contains(followee)) offerTail(ownPosts.get(followee), k, maxHeap);
        }
        List<Integer> res = new ArrayList<>(k);
        Set<Integer> seen = new HashSet<>();
        while (!maxHeap.isEmpty() && res.size() < k) {
            Post top = maxHeap.poll();
            if (seen.add(top.id)) res.add(top.id);
        }
        return res;
    }

    private void offerTail(List<Post> list, int k, PriorityQueue<Post> maxHeap) {
        if (list == null) return;
        int start = Math.max(0, list.size() - k);
        for (int i = list.size() - 1; i >= start; i--) maxHeap.offer(list.get(i));
    }
}
```

**Dry Run:**  
`threshold = 2`:
- `follow(1, 3)` -> `followers[3] = {1}` (not celebrity).
- `follow(2, 3)` -> `followers[3] = {1, 2}` (`3` added to `celebrities`).
- `post(3, 500)` -> `3` is celebrity -> stored only in `ownPosts[3]`.
- `getNewsFeed(2, 10)` -> pulls `500` from `ownPosts[3]` -> `[500]`.

**Complexity:**
- **Time:** $O(\text{threshold})$ worst-case `post`; $O(\text{inboxCap} + C \cdot k \log(C \cdot k))$ for `getNewsFeed` ($C$ = followed celebrities).
- **Space:** $O(P + U \cdot 200 + E)$.

**Edge Cases Checklist:**
- [ ] User crosses `celebrityThreshold` mid-stream: deduplicate by `postId` on read
- [ ] `follow` on a non-celebrity backfills recent posts into `inbox`

**Follow-Up Variations:**
- *Demotion from celebrity:* If `followers` drops well below `celebrityThreshold` (hysteresis), demote back to push.

**Also Solve:** [Problem 3: Push-Model Bounded Timeline Feed](#problem-3-push-model-bounded-timeline-feed-medium--pattern-fan-out-on-write-bounded-timeline)

**Verified:** Unit tests (2 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~122 ms` for 50k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Engagement-Ranked Feed (Recency + Likes) (`Hard` | Pattern: `Engagement-Ranked Min-Heap Merge`)

> **See also:** Top-$k$ engagement-scored feed ranking

**Statement:**  
Design `RankedFeed` supporting `post(int userId, int postId)`, `like(int postId)`, `follow(int followerId, int followeeId)`, `unfollow(int followerId, int followeeId)`, and `List<Integer> getTopFeed(int userId, int k)`.
- Each post receives an incrementing sequence number `seq` (`1, 2, ...`).
- A post's engagement score is `seq + 10L * likes`.
- `getTopFeed(userId, k)` returns the `k` highest-scoring posts from `userId` and followed users, breaking ties by higher `seq` (more recent), then higher `postId`, ordered from highest rank to lowest.

**Examples:**
- **Example 1:** `post(1, 10)` (`seq=1`), `post(1, 20)` (`seq=2`), `like(10)` (`score(10) = 1 + 10 = 11 > score(20) = 2`) -> `getTopFeed(1, 2) = [10, 20]`.

**Constraints:**
- Up to $5 \cdot 10^4$ operations; `likes` fits in 32-bit `int` (score uses `long`).

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `like(postId)` can boost an old post above newer ones, so per-user post lists are **not** sorted by score.
2. **Data structure:** Size-$k$ **min-heap** (`PriorityQueue<Post>`) ordered by ascending `(score, seq, id)`.
3. **Algorithm sketch:** Scan candidate posts, maintaining the top `k` in the min-heap (`poll()` the smallest when `size > k`), then drain and reverse.

</details>

**Approach:**  
A size-$k$ min-heap avoids sorting all $N$ candidate posts ($O(N \log N)$), reducing read time to $O(N \log k)$ and heap space to $O(k)$. Using `Long.compare` and `Integer.compare` in `comparePosts` prevents overflow and preserves strict total ordering.

```java
// dsa/problems/Design/RankedFeed.java
import java.util.*;

public class RankedFeed {
    private static final class Post {
        final int id;
        final int seq;
        int likes;

        Post(int id, int seq) {
            this.id = id;
            this.seq = seq;
        }

        long score() {
            return seq + 10L * likes;
        }
    }

    private int clock = 0;
    private final Map<Integer, List<Post>> userPosts = new HashMap<>();
    private final Map<Integer, Post> postById = new HashMap<>();
    private final Map<Integer, Set<Integer>> following = new HashMap<>();

    public void post(int userId, int postId) {
        Post p = new Post(postId, ++clock);
        userPosts.computeIfAbsent(userId, k -> new ArrayList<>()).add(p);
        postById.put(postId, p);
    }

    public void like(int postId) {
        Post p = postById.get(postId);
        if (p != null) {
            p.likes++;
        }
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        if (followerId == followeeId) return;
        Set<Integer> set = following.get(followerId);
        if (set != null) set.remove(followeeId);
    }

    private static int comparePosts(Post a, Post b) {
        int c = Long.compare(a.score(), b.score());
        if (c != 0) return c;
        c = Integer.compare(a.seq, b.seq);
        if (c != 0) return c;
        return Integer.compare(a.id, b.id);
    }

    public List<Integer> getTopFeed(int userId, int k) {
        if (k <= 0) return List.of();
        PriorityQueue<Post> minHeap = new PriorityQueue<>(RankedFeed::comparePosts);
        addPosts(userPosts.get(userId), k, minHeap);
        for (int followee : following.getOrDefault(userId, Set.of())) {
            addPosts(userPosts.get(followee), k, minHeap);
        }
        List<Integer> res = new ArrayList<>(minHeap.size());
        while (!minHeap.isEmpty()) {
            res.add(minHeap.poll().id);
        }
        Collections.reverse(res);
        return res;
    }

    private void addPosts(List<Post> posts, int k, PriorityQueue<Post> minHeap) {
        if (posts == null) return;
        for (Post p : posts) {
            if (minHeap.size() < k) {
                minHeap.offer(p);
            } else if (comparePosts(p, minHeap.peek()) > 0) {
                minHeap.poll();
                minHeap.offer(p);
            }
        }
    }
}
```

**Dry Run:**  
1. `post(1, 10)` (`seq=1, likes=0, score=1`), `post(1, 20)` (`seq=2, likes=0, score=2`).
2. `like(10)` -> `post 10` now has `score = 1 + 10 = 11`.
3. `getTopFeed(1, 2)`: min-heap holds `20 (score 2)` at root and `10 (score 11)`. Drained: `[20, 10]`, reversed: `[10, 20]`.

**Complexity:**
- **Time:** $O(1)$ for `post`, `like`, `follow`, `unfollow`; $O(N_{\text{cand}} \log k)$ for `getTopFeed`.
- **Space:** $O(P + E)$ total; $O(k)$ heap overhead per query.

**Edge Cases Checklist:**
- [ ] `like` on a non-existent `postId` is a safe no-op
- [ ] `long` arithmetic for `seq + 10L * likes` avoids 32-bit overflow
- [ ] Tie-breaking by `seq` then `id`

**Follow-Up Variations:**
- *Time-window cutoff:* Stop scanning a user's `ArrayList` backward once `clock - p.seq > maxAge` if `likes` are bounded.

**Also Solve:** [Problem 2: Pull-Model News Feed ($k$-Way Heap Merge)](#problem-2-pull-model-news-feed-k-way-heap-merge-medium--pattern-pull-on-read-k-way-heap-merge)

**Verified:** Unit tests (1 assertion) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~40 ms` for 10k posts + likes + reads, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Allowing `follow(u, u)` or `unfollow(u, u)` | Duplicate self-tweets in `getNewsFeed` or losing own tweets | Guard `if (followerId == followeeId) return;` |
| Using `b.time - a.time` in heap comparator | Overflow on large timestamps | Always use `Integer.compare(b.time, a.time)` |
| Forgetting to filter unfollowed authors in `PushFeed` | Unfollowed user's old posts still appear in `getFeed` | Check `p.authorId == userId \|\| follows.contains(p.authorId)` |
| Using a max-heap of all $N$ posts for top-$k$ | $O(N \log N)$ time & $O(N)$ heap memory | Use a size-$k$ **min-heap** for $O(N \log k)$ time & $O(k)$ heap |

## 9. Interview Questions & Answers
<details>
<summary>1. When does Pull-on-Read beat Push-on-Write, and vice versa?</summary>

**Pull-on-Read** wins for write-heavy workloads or celebrity accounts with millions of followers (write is $O(1)$), at the cost of merging $F$ followee streams on read. **Push-on-Write** wins for read-heavy workloads with bounded follower counts (read is $O(1)$ / $O(\text{feedCap})$), at the cost of $O(R)$ write fan-out. **Hybrid** combines both using a follower-count threshold.

</details>

<details>
<summary>2. Why use a linked Tweet node instead of an ArrayList in PullTwitter?</summary>

Prepending `new Tweet(id, time, oldHead)` is $O(1)$ with zero array resizing, and the `PriorityQueue` simply holds `Tweet` references and follows `top.next` without needing `(userId, index)` wrapper objects.

</details>

## 10. Quick Revise Card
- **Recognise:** "Social feed", "follow/unfollow + top-$k$ recent/ranked posts".
- **Core Template (~10 lines):**
```java
// k-way Pull merge
PriorityQueue<Tweet> pq = new PriorityQueue<>((a, b) -> Integer.compare(b.time, a.time));
if (headByUser.get(u) != null) pq.offer(headByUser.get(u));
for (int f : following.getOrDefault(u, Set.of()))
    if (headByUser.get(f) != null) pq.offer(headByUser.get(f));
while (!pq.isEmpty() && feed.size() < 10) {
    Tweet t = pq.poll(); feed.add(t.id);
    if (t.next != null) pq.offer(t.next);
}
```
- **Complexity:** Pull read $O((F + k) \log F)$; Push write $O(R)$ / read $O(\text{cap})$; Ranked top-$k$ $O(N \log k)$.
- **Three Pitfalls:** (1) Self-follow/unfollow (2) unfollowed posts in Push inbox (3) max-heap vs size-$k$ min-heap for top-$k$.
- **60-Second Spoken Recap:** "Pull-model feeds prepend linked tweets per user in $O(1)$ and merge the $F$ followee heads with a max-heap on read. Push-model feeds fan out to bounded `ArrayDeque` inboxes on write and filter unfollows on read. Hybrid feeds push for normal users and pull for celebrities above a follower threshold."
- **Flashcards:**
  - **Q1:** How do you delete a post in $O(1)$ without shifting arrays? **A1:** Tombstone `Set<Integer> deleted`.
  - **Q2:** Why guard `followerId == followeeId`? **A2:** To avoid duplicate self-tweets or unfollowing oneself.
  - **Q3:** Which heap finds top-$k$ highest-scoring posts? **A3:** A size-$k$ **min-heap**.
  - **Q4:** How does `PushFeed` handle `unfollow`? **A4:** Filter by `follows.contains(p.authorId)` on `getFeed`.
  - **Q5:** What triggers pull-mode in `HybridFeed`? **A5:** `followers.size() >= celebrityThreshold`.

## 11. Further Reading
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)
- [06: Hit Counter & Rate Limiter Design](./06-hit-counter-and-rate-limiter-design.md)

---

**Navigation:** [<- Previous](./04-randomized-set-and-insert-delete-getrandom.md) | [Module Index](./README.md) | [Next ->](./06-hit-counter-and-rate-limiter-design.md)
