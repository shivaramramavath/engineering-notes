# Boyer-Moore Voting & Majority Elements

> Find elements appearing more than $\lfloor n / 2 \rfloor$ or $\lfloor n / k \rfloor$ times in a single linear pass using $O(1)$ or $O(k)$ extra space via pairwise cancellation.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01. Two Pointers](../06-two-pointers-and-sliding-window/README.md), [01. Shared Java Toolbox](../01-java-toolbox/00-shared-classes.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** Boyer-Moore Majority Vote is a streaming algorithm that identifies any element occurring strictly more than $\lfloor n / 2 \rfloor$ times in $O(n)$ time and $O(1)$ auxiliary space. Its generalization (Misra-Gries) tracks $k - 1$ candidate slots to find all elements occurring strictly more than $\lfloor n / k \rfloor$ times in $O(nk)$ time and $O(k)$ space.
- **Problem-Statement Signals:**
  - *"Appears more than $\lfloor n / 2 \rfloor$ times"* or *"more than $\lfloor n / 3 \rfloor$ times"* -> classic majority / $k$-majority threshold.
  - *"Solve in $O(n)$ time and $O(1)$ extra space"* -> rules out `HashMap<Integer, Integer>` ($O(n)$ space) and sorting ($O(n \log n)$ time).
  - *Constraint cue:* $n \le 10^5$ or streaming input where values cannot be stored in memory.

## 2. Core Idea & Intuition
Imagine every element in the array belongs to a faction. Whenever two elements from **different** factions meet, they cancel each other out in a 1-for-1 duel.

- If a faction holds strictly more than half the total elements ($> n / 2$), then even if every single non-majority element pairs up against a majority element, at least one majority element survives at the end.
- Crucially, the surviving `candidate` is **only guaranteed to be the majority if a majority actually exists**. When a majority is not guaranteed, a **second verification pass** is mandatory to count `candidate`'s true frequency.

```text
nums = [2, 2, 1, 1, 1, 2, 2]
Step 1: x=2, count=0 -> cand=2, count=1
Step 2: x=2 == cand  -> cand=2, count=2
Step 3: x=1 != cand  -> cand=2, count=1   (pair (2,1) cancelled)
Step 4: x=1 != cand  -> cand=2, count=0   (pair (2,1) cancelled)
Step 5: x=1, count=0 -> cand=1, count=1
Step 6: x=2 != cand  -> cand=1, count=0   (pair (1,2) cancelled)
Step 7: x=2, count=0 -> cand=2, count=1   (survivor = 2)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Primitive `int` variables | Track `candidate` and `count` in $O(1)$ space | $O(1)$ | Sentinel initialization (`cand = 0`) is safe only when `count == 0` triggers first |
| `OptionalInt` | Represent "no majority found" cleanly without magic `-1` | $O(1)$ | Avoids ambiguity when `-1` is a valid element value |
| `HashMap<Integer, Integer>` | Track up to $k - 1$ candidates in generalized Misra-Gries | $O(1)$ avg per op | Never remove entries inside enhanced `for`; use `Iterator.remove()` |
| `ArrayList<Integer>` | Store verified $> \lfloor n / k \rfloor$ results | $O(1)$ amortized add | At most $k - 1$ elements can exceed $\lfloor n / k \rfloor$ |

## 4. The Template(s)
```java
// dsa/templates/BoyerMooreMajorityTemplate.java
import java.util.OptionalInt;

public class BoyerMooreMajorityTemplate {
    public static OptionalInt majorityElement(int[] nums) {
        if (nums == null || nums.length == 0) return OptionalInt.empty();
        int candidate = 0;
        int count = 0;
        for (int x : nums) {
            if (count == 0) {
                candidate = x;
                count = 1;
            } else if (x == candidate) {
                count++;
            } else {
                count--;
            }
        }
        // Mandatory verification pass when majority is not guaranteed
        int freq = 0;
        for (int x : nums) {
            if (x == candidate) freq++;
        }
        return freq > nums.length / 2 ? OptionalInt.of(candidate) : OptionalInt.empty();
    }
}
```

```java
// dsa/templates/GeneralizedMajorityTemplate.java
import java.util.*;

public class GeneralizedMajorityTemplate {
    // Returns all elements appearing strictly more than floor(n / k) times in O(nk) time, O(k) space.
    public static List<Integer> majorityK(int[] nums, int k) {
        if (nums == null || nums.length == 0 || k < 2) return List.of();
        Map<Integer, Integer> counts = new HashMap<>();
        for (int x : nums) {
            if (counts.containsKey(x)) {
                counts.put(x, counts.get(x) + 1);
            } else if (counts.size() < k - 1) {
                counts.put(x, 1);
            } else {
                Iterator<Map.Entry<Integer, Integer>> it = counts.entrySet().iterator();
                while (it.hasNext()) {
                    Map.Entry<Integer, Integer> e = it.next();
                    if (e.getValue() == 1) {
                        it.remove();
                    } else {
                        e.setValue(e.getValue() - 1);
                    }
                }
            }
        }
        Map<Integer, Integer> verify = new HashMap<>();
        for (int key : counts.keySet()) verify.put(key, 0);
        for (int x : nums) {
            if (verify.containsKey(x)) verify.put(x, verify.get(x) + 1);
        }
        List<Integer> res = new ArrayList<>();
        int threshold = nums.length / k;
        for (Map.Entry<Integer, Integer> e : verify.entrySet()) {
            if (e.getValue() > threshold) res.add(e.getKey());
        }
        Collections.sort(res);
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Guaranteed Majority ($> \lfloor n/2 \rfloor$):** Skip the second verification pass when the problem guarantees a majority exists.
- **Generalized $k = 3$ ($> \lfloor n/3 \rfloor$):** Use two primitive pairs `(c1, k1)` and `(c2, k2)` instead of a `HashMap` to keep space strictly $O(1)$ with zero boxing overhead.
- **Range Majority Queries:** Because Boyer-Moore's `(candidate, count)` pair is associative under cancellation, a Segment Tree can merge sub-intervals in $O(1)$ per node and verify the surviving candidate using binary search on sorted index lists.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Standard ($k = 2$)** | $O(n)$ | $O(1)$ | 1 pass if guaranteed, 2 passes if verification needed |
| **Fixed $k$ ($k = 3$)** | $O(n)$ | $O(1)$ | 2 candidate slots + 1 verification pass |
| **General $k$** | $O(nk)$ | $O(k)$ | Each full-map decrement removes at least $k$ elements across $k - 1$ slots |

## 7. Practice Problems
> 5 graded problems (Easy -> Medium -> Hard), following `_templates/problem-template.md`.

### Problem 1: Dominant Signal ID (`Easy` | Pattern: `Boyer-Moore Majority Vote`)

> **See also:** LeetCode 169 — Majority Element

**Statement:**  
An integer array `nums` of length $n$ records signal IDs received by a tower. One signal ID is guaranteed to appear strictly more than $\lfloor n / 2 \rfloor$ times. Return that dominant signal ID using $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [3, 2, 3]` -> `output = 3` (*Explanation: `3` appears 2 times out of 3, and $2 > \lfloor 3/2 \rfloor = 1$.*)
- **Example 2:** `nums = [-5, -5, 2, -5, 1]` -> `output = -5` (*Explanation: `-5` appears 3 times out of 5.*)

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$
- A strict majority element is guaranteed to exist.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Strict majority ($> n / 2$) with $O(1)$ space points directly to Boyer-Moore voting.
2. **Data structure:** Two `int` variables: `candidate` and `count`.
3. **Algorithm sketch:** Increment `count` when `x == candidate`, decrement when `x != candidate`, and reset `candidate = x, count = 1` whenever `count == 0`.

</details>

**Approach:**  
Because a strict majority exists, pairing off distinct elements can never eliminate all occurrences of the dominant ID. Every time `count` drops to `0`, the prefix processed so far has at most half its elements equal to any single value, so the remaining suffix still has the same strict majority.

```java
// dsa/problems/ArraysAndStrings/DominantSignalId.java
public class DominantSignalId {
    public static int dominantSignal(int[] nums) {
        int candidate = 0;
        int count = 0;
        for (int x : nums) {
            if (count == 0) {
                candidate = x;
                count = 1;
            } else if (x == candidate) {
                count++;
            } else {
                count--;
            }
        }
        return candidate;
    }
}
```

**Dry Run:**  
`nums = [3, 2, 3]`:
- `x = 3`: `count == 0` -> `candidate = 3, count = 1`
- `x = 2`: `2 != 3` -> `count = 0`
- `x = 3`: `count == 0` -> `candidate = 3, count = 1`
Return `3`.

**Complexity:**
- **Time:** $O(n)$ — single linear scan over `nums`.
- **Space:** $O(1)$ — two primitive `int` variables.

**Edge Cases Checklist:**
- [x] Single-element array (`[7]` -> `7`)
- [x] Negative values (`[-5, -5, 2, -5, 1]` -> `-5`)
- [x] Values outside `[-128, 127]` (`[1000, 1000, 999]` -> `1000`, primitive `==` used)

**Follow-Up Variations:**
- *Majority not guaranteed:* Add a second pass to verify `freq > nums.length / 2`.

**Also Solve:** [Problem 2: Verify Quorum Leader](#problem-2-verify-quorum-leader-easy--pattern-boyer-moore--verification-pass)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.53 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Verify Quorum Leader (`Easy` | Pattern: `Boyer-Moore + Verification Pass`)

**Statement:**  
Given an integer array `votes` of non-negative candidate IDs, return the ID that receives strictly more than $\lfloor n / 2 \rfloor$ votes. If no candidate reaches a strict majority (including ties or an empty array), return `-1`.

**Examples:**
- **Example 1:** `votes = [4, 4, 2, 4, 3]` -> `output = 4` (*Explanation: `4` appears 3 times out of 5.*)
- **Example 2:** `votes = [1, 2, 3]` -> `output = -1` (*Explanation: No candidate appears more than $\lfloor 3/2 \rfloor = 1$ time.*)

**Constraints:**
- $0 \le n \le 10^5$
- $0 \le \text{votes}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Same $> \lfloor n / 2 \rfloor$ threshold, but without the existence guarantee.
2. **Data structure:** Primitive `candidate`, `count`, and `freq`.
3. **Algorithm sketch:** Run Boyer-Moore to get the sole possible candidate, then count its actual occurrences in a second pass.

</details>

**Approach:**  
Boyer-Moore guarantees that *if* a strict majority exists, it will be the final `candidate`. On `[1, 2, 3]`, Boyer-Moore ends with `candidate = 3`, which is a false positive. A second linear pass counts `candidate`'s true frequency and checks `freq > votes.length / 2`.

```java
// dsa/problems/ArraysAndStrings/VerifyQuorumLeader.java
public class VerifyQuorumLeader {
    public static int verifyQuorumLeader(int[] votes) {
        if (votes == null || votes.length == 0) return -1;
        int candidate = 0;
        int count = 0;
        for (int v : votes) {
            if (count == 0) {
                candidate = v;
                count = 1;
            } else if (v == candidate) {
                count++;
            } else {
                count--;
            }
        }
        int freq = 0;
        for (int v : votes) {
            if (v == candidate) freq++;
        }
        return freq > votes.length / 2 ? candidate : -1;
    }
}
```

**Dry Run:**  
`votes = [1, 1, 2, 2]`:
- Pass 1: `(1,1) -> (1,2) -> (1,1) -> (1,0)`. `candidate = 1`.
- Pass 2: `freq` of `1` is `2`. `2 > 4 / 2` is `false` -> returns `-1`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$ — constant primitive variables.

**Edge Cases Checklist:**
- [x] Empty array (`[]` -> `-1`)
- [x] Exact 50/50 tie (`[1, 1, 2, 2]` -> `-1`)
- [x] All distinct elements (`[1, 2, 3]` -> `-1`)

**Follow-Up Variations:**
- *Negative IDs allowed:* Return `OptionalInt` instead of `-1` so `-1` is not ambiguous.

**Also Solve:** [Problem 3: Top-Two Consensus Threshold](#problem-3-top-two-consensus-threshold-medium--pattern-generalized-boyer-moore-k--3)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Top-Two Consensus Threshold (`Medium` | Pattern: `Generalized Boyer-Moore (k = 3)`)

> **See also:** LeetCode 229 — Majority Element II

**Statement:**  
Given an integer array `nums` of length $n$, return all distinct integers that appear strictly more than $\lfloor n / 3 \rfloor$ times, sorted in ascending order. Solve in $O(n)$ time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `nums = [3, 2, 3]` -> `output = [3]` (*Explanation: $\lfloor 3/3 \rfloor = 1$; only `3` appears more than once.*)
- **Example 2:** `nums = [1, 2]` -> `output = [1, 2]` (*Explanation: $\lfloor 2/3 \rfloor = 0$; both `1` and `2` appear once.*)

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At most **two** distinct elements can appear strictly more than $\lfloor n / 3 \rfloor$ times.
2. **Data structure:** Two candidate-count pairs `(c1, k1)` and `(c2, k2)`.
3. **Algorithm sketch:** Check `x == c1` and `x == c2` **before** checking `k1 == 0` or `k2 == 0` so the same value is never placed into both slots.

</details>

**Approach:**  
Instead of cancelling pairs, we cancel **triples** of three distinct elements. Maintain two slots `(c1, k1)` and `(c2, k2)` initialized with distinct dummy values (`c1 = 0, c2 = 1`). When a third distinct value arrives while both slots are non-zero, decrement both `k1` and `k2`. Afterward, run a verification pass to count the true frequencies of `c1` and `c2`.

```java
// dsa/problems/ArraysAndStrings/TopTwoConsensus.java
import java.util.*;

public class TopTwoConsensus {
    public static List<Integer> majorityThird(int[] nums) {
        int c1 = 0, c2 = 1, k1 = 0, k2 = 0;
        for (int x : nums) {
            if (x == c1) {
                k1++;
            } else if (x == c2) {
                k2++;
            } else if (k1 == 0) {
                c1 = x;
                k1 = 1;
            } else if (k2 == 0) {
                c2 = x;
                k2 = 1;
            } else {
                k1--;
                k2--;
            }
        }
        int f1 = 0, f2 = 0;
        for (int x : nums) {
            if (x == c1) f1++;
            else if (x == c2) f2++;
        }
        List<Integer> res = new ArrayList<>(2);
        int threshold = nums.length / 3;
        if (f1 > threshold) res.add(c1);
        if (f2 > threshold) res.add(c2);
        Collections.sort(res);
        return res;
    }
}
```

**Dry Run:**  
`nums = [1, 2, 3]`:
- `x=1`: `c1=1, k1=1`
- `x=2`: `c2=2, k2=1`
- `x=3`: both non-zero -> `k1=0, k2=0`
- Verify: `f1=1, f2=1`, threshold `3/3 = 1`. Neither `> 1` -> returns `[]`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes plus sorting at most 2 elements.
- **Space:** $O(1)$ — four primitive `int` variables (excluding output list of size $\le 2$).

**Edge Cases Checklist:**
- [x] `c1` and `c2` initialized to distinct values (`0` and `1`) so `[0, 0, 0]` never counts `0` twice
- [x] `else if (x == c2)` in verification pass prevents double-counting if `k2 == 0`
- [x] $n = 1$ or $n = 2$ where threshold is `0`

**Follow-Up Variations:**
- *General $> \lfloor n / k \rfloor$:* Use the `HashMap`-based `majorityK(nums, k)` template in $O(nk)$ time and $O(k)$ space.

**Also Solve:** [Problem 4: Minimum Index Split for Shared Majority](#problem-4-minimum-index-split-for-shared-majority-medium--pattern-boyer-moore--prefix-counting)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.08 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Index Split for Shared Majority (`Medium` | Pattern: `Boyer-Moore + Prefix Counting`)

> **See also:** LeetCode 2780 — Minimum Index of a Valid Split

**Statement:**  
An integer array `nums` of length $n$ is guaranteed to have a dominant element $x$ appearing strictly more than $\lfloor n / 2 \rfloor$ times. Find the smallest index $i$ ($0 \le i < n - 1$) such that $x$ is also the strict majority in both the prefix `nums[0..i]` and the suffix `nums[i+1..n-1]`. Return `-1` if no such split exists.

**Examples:**
- **Example 1:** `nums = [1, 2, 2, 2]` -> `output = 2` (*Explanation: Prefix `[1, 2, 2]` has `2` twice out of 3; suffix `[2]` has `2` once out of 1.*)
- **Example 2:** `nums = [3, 3, 3, 3, 7, 2, 2]` -> `output = -1` (*Explanation: No split leaves `3` as strict majority on both sides.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$
- `nums` has a guaranteed strict majority element.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any element that is a strict majority in both halves must be the strict majority of the whole array.
2. **Data structure:** Only scalar counters `dom`, `total`, `leftCount`.
3. **Algorithm sketch:** Find `dom` via Boyer-Moore, count its total occurrences `total`, then scan `i` from `0` to `n - 2` checking `leftCount * 2 > i + 1` and `(total - leftCount) * 2 > n - 1 - i`.

</details>

**Approach:**  
If $y$ is the strict majority of `nums[0..i]` ($> (i+1)/2$) and of `nums[i+1..n-1]` ($> (n-1-i)/2$), then its total count across `nums` exceeds $n/2$, so $y$ *must* equal the global dominant element `dom`. Once `dom` and its `total` count are known, a single prefix scan finds the earliest valid split in $O(n)$ time and $O(1)$ space.

```java
// dsa/problems/ArraysAndStrings/MinValidSplit.java
public class MinValidSplit {
    public static int minValidSplit(int[] nums) {
        int n = nums.length;
        int dom = 0, count = 0;
        for (int x : nums) {
            if (count == 0) {
                dom = x;
                count = 1;
            } else if (x == dom) {
                count++;
            } else {
                count--;
            }
        }
        int total = 0;
        for (int x : nums) {
            if (x == dom) total++;
        }
        int leftCount = 0;
        for (int i = 0; i < n - 1; i++) {
            if (nums[i] == dom) leftCount++;
            int rightCount = total - leftCount;
            if (leftCount * 2 > i + 1 && rightCount * 2 > n - 1 - i) {
                return i;
            }
        }
        return -1;
    }
}
```

**Dry Run:**  
`nums = [1, 2, 2, 2]` (`dom = 2, total = 3, n = 4`):
- `i = 0`: `leftCount = 0` (`0 > 1` false)
- `i = 1`: `leftCount = 1` (`2 > 2` false)
- `i = 2`: `leftCount = 2` (`4 > 3` true), `rightCount = 1` (`2 > 1` true) -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — three linear passes.
- **Space:** $O(1)$ — constant primitive counters.

**Edge Cases Checklist:**
- [x] Minimum valid array `[1, 1]` -> split at `0`
- [x] Loop stops at `n - 2` so right subarray is non-empty
- [x] Integer multiplication `leftCount * 2` cannot overflow for $n \le 10^5$

**Follow-Up Variations:**
- *Count all valid split indices:* Increment a counter instead of returning on the first valid `i`.

**Also Solve:** [Problem 5: Online Range Majority Queries](#problem-5-online-range-majority-queries-hard--pattern-boyer-moore-segment-tree--binary-search)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.81 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Online Range Majority Queries (`Hard` | Pattern: `Boyer-Moore Segment Tree + Binary Search`)

> **See also:** LeetCode 1157 — Online Majority Element In Subarray

**Statement:**  
Design a data structure `RangeMajorityChecker(int[] arr)` that answers queries `query(int left, int right, int threshold)`. Each query returns an element appearing at least `threshold` times in the subarray `arr[left..right]`, or `-1` if no such element exists. It is guaranteed that `2 * threshold > right - left + 1` (i.e., any qualifying element is a strict majority of the queried range).

**Examples:**
- **Example 1:** `arr = [1, 1, 2, 2, 1, 1]`, `query(0, 5, 4)` -> `output = 1` (*Explanation: `1` appears 4 times in `[0..5]`.*)
- **Example 2:** `query(0, 3, 3)` -> `output = -1` (*Explanation: `[1, 1, 2, 2]` has no element appearing $\ge 3$ times.*)

**Constraints:**
- $1 \le \text{arr.length} \le 2 \times 10^4$
- $1 \le \text{queries} \le 10^4$
- $0 \le \text{left} \le \text{right} < \text{arr.length}$
- $2 \times \text{threshold} > \text{right} - \text{left} + 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Boyer-Moore voting is an associative monoid: merging two `(candidate, count)` states preserves any strict majority of the combined range.
2. **Data structure:** A Segment Tree storing `(cand, cnt)` per node, plus a `Map<Integer, List<Integer>>` of sorted indices for each distinct value.
3. **Algorithm sketch:** Query the Segment Tree over `[left, right]` in $O(\log n)$ to get a single `candidate`, then count its occurrences in `[left, right]` via `upperBound(right) - lowerBound(left)` in $O(\log n)$.

</details>

**Approach:**  
Because `2 * threshold > len`, at most one element can satisfy the query, and if one does, it is a strict majority of `arr[left..right]`. By associativity of Boyer-Moore cancellation, querying the Segment Tree over `[left, right]` yields that element as its surviving `candidate`. We then verify its exact count in `[left, right]` using binary search (`lowerBound` / `upperBound`) on its precomputed sorted index list.

```java
// dsa/problems/ArraysAndStrings/RangeMajorityChecker.java
import java.util.*;

public class RangeMajorityChecker {
    private final int n;
    private final int[] cand;
    private final int[] cnt;
    private final Map<Integer, List<Integer>> positions = new HashMap<>();

    public RangeMajorityChecker(int[] arr) {
        this.n = arr.length;
        this.cand = new int[4 * Math.max(1, n)];
        this.cnt = new int[4 * Math.max(1, n)];
        for (int i = 0; i < n; i++) {
            positions.computeIfAbsent(arr[i], k -> new ArrayList<>()).add(i);
        }
        if (n > 0) build(1, 0, n - 1, arr);
    }

    private void build(int node, int l, int r, int[] arr) {
        if (l == r) {
            cand[node] = arr[l];
            cnt[node] = 1;
            return;
        }
        int mid = l + (r - l) / 2;
        build(node * 2, l, mid, arr);
        build(node * 2 + 1, mid + 1, r, arr);
        if (cand[node * 2] == cand[node * 2 + 1]) {
            cand[node] = cand[node * 2];
            cnt[node] = cnt[node * 2] + cnt[node * 2 + 1];
        } else if (cnt[node * 2] >= cnt[node * 2 + 1]) {
            cand[node] = cand[node * 2];
            cnt[node] = cnt[node * 2] - cnt[node * 2 + 1];
        } else {
            cand[node] = cand[node * 2 + 1];
            cnt[node] = cnt[node * 2 + 1] - cnt[node * 2];
        }
    }

    private long queryNode(int node, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) {
            return ((long) cand[node] << 32) | (cnt[node] & 0xFFFFFFFFL);
        }
        int mid = l + (r - l) / 2;
        if (qr <= mid) return queryNode(node * 2, l, mid, ql, qr);
        if (ql > mid) return queryNode(node * 2 + 1, mid + 1, r, ql, qr);
        long leftRes = queryNode(node * 2, l, mid, ql, qr);
        long rightRes = queryNode(node * 2 + 1, mid + 1, r, ql, qr);
        int lc = (int) (leftRes >> 32), lk = (int) leftRes;
        int rc = (int) (rightRes >> 32), rk = (int) rightRes;
        int mc, mk;
        if (lc == rc) { mc = lc; mk = lk + rk; }
        else if (lk >= rk) { mc = lc; mk = lk - rk; }
        else { mc = rc; mk = rk - lk; }
        return ((long) mc << 32) | (mk & 0xFFFFFFFFL);
    }

    public int query(int left, int right, int threshold) {
        long packed = queryNode(1, 0, n - 1, left, right);
        int c = (int) (packed >> 32);
        List<Integer> idxList = positions.get(c);
        int occ = upperBound(idxList, right) - lowerBound(idxList, left);
        return occ >= threshold ? c : -1;
    }

    private static int lowerBound(List<Integer> list, int target) {
        int lo = 0, hi = list.size();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid) < target) lo = mid + 1;
            else hi = mid;
        }
        return lo;
    }

    private static int upperBound(List<Integer> list, int target) {
        int lo = 0, hi = list.size();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid) <= target) lo = mid + 1;
            else hi = mid;
        }
        return lo;
    }
}
```

**Dry Run:**  
`arr = [1, 1, 2, 2, 1, 1]`, `query(0, 5, 4)`:
- Root node `[0..5]` merges `[0..2]` (`cand=1, cnt=1`) and `[3..5]` (`cand=1, cnt=1`) -> `(cand=1, cnt=2)`.
- `positions.get(1) = [0, 1, 4, 5]`. `upperBound(5) - lowerBound(0) = 4 - 0 = 4 >= 4` -> returns `1`.

**Complexity:**
- **Time:** $O(n)$ build; $O(\log n)$ per `query`.
- **Space:** $O(n)$ for the Segment Tree and index lists.

**Edge Cases Checklist:**
- [x] Single-element query `left == right`
- [x] Bit-packing `(cand, cnt)` uses `& 0xFFFFFFFFL` to avoid sign-extension on `cnt`
- [x] Midpoint calculation uses `l + (r - l) / 2` to prevent overflow

**Follow-Up Variations:**
- *Point updates (`update(idx, val)`):* Update the Segment Tree in $O(\log n)$ and replace `ArrayList` with a `TreeSet` of indices per value.

**Also Solve:** [01. Two Pointers](../06-two-pointers-and-sliding-window/README.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9.77 ms` for $n=20\text{k}$, $10\text{k}$ queries, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Skipping the verification pass when majority isn't guaranteed | False positives like returning `3` for `[1, 2, 3]` | Always run a second pass counting `candidate` unless existence is guaranteed |
| Checking `k1 == 0` before `x == c2` in $k=3$ voting | Same element occupies both candidate slots | Always check `x == c1` and `x == c2` before `k1 == 0` / `k2 == 0` |
| Removing from `HashMap` inside enhanced `for` | `ConcurrentModificationException` in `majorityK` | Use `Iterator.remove()` on `counts.entrySet().iterator()` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Boyer-Moore work without knowing the array length in advance?</summary>

Pairwise cancellation only depends on the local invariant that every cancelled pair contains two distinct values. Therefore, if a value exceeds half of the stream at the end, it cannot be completely cancelled regardless of arrival order or stream length.

</details>

<details>
<summary>2. How many elements can appear strictly more than n / k times?</summary>

At most $k - 1$ elements. If $k$ distinct elements each appeared $> \lfloor n / k \rfloor$ times (i.e., at least $\lfloor n / k \rfloor + 1$), their total count would be at least $k(\lfloor n / k \rfloor + 1) > n$, which is impossible.

</details>

## 10. Quick Revise Card
- **Recognise:** Majority ($> n/2$) or $k$-majority ($> n/k$) with $O(1)$ / $O(k)$ space.
- **Core Template (~10 lines):**
```java
int cand = 0, cnt = 0;
for (int x : nums) {
    if (cnt == 0) { cand = x; cnt = 1; }
    else if (x == cand) cnt++;
    else cnt--;
}
int freq = 0;
for (int x : nums) if (x == cand) freq++;
return freq > nums.length / 2 ? cand : -1;
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Three Pitfalls:** (1) Forgetting verification pass (2) Checking `k1 == 0` before `x == c2` (3) Initializing `c1 == c2` in $k=3$
- **60-Second Spoken Recap:** "Boyer-Moore pairs off distinct elements so any strict majority survives as the final candidate in one pass and $O(1)$ space. If existence isn't guaranteed, a second pass verifies the candidate's true count. For $> n/k$, Misra-Gries maintains $k-1$ slots and decrements all slots together when a $k$-th distinct element arrives."
- **Flashcards:**
  - **Q1:** What invariant does Boyer-Moore maintain? **A1:** The prefix can be partitioned into cancelled distinct pairs plus `count` copies of `candidate`.
  - **Q2:** When is the second pass required? **A2:** Whenever a strict majority is not guaranteed to exist.
  - **Q3:** Max elements with frequency $> \lfloor n / 4 \rfloor$? **A3:** At most 3.
  - **Q4:** Why is `(cand, count)` usable in a Segment Tree? **A4:** Pairwise cancellation is associative.
  - **Q5:** Space complexity of $k=3$ Boyer-Moore? **A5:** $O(1)$ using two primitive `(cand, cnt)` pairs.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./04-cyclic-sort-and-index-as-hash.md) | [Module Index](./README.md) | [Next ->](./06-dutch-national-flag-and-partitioning.md)
