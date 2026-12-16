# 05 — Testing Your Own Solutions

> How to catch off-by-one bugs, integer overflows, and subtle edge cases locally before submitting — using unit tests and randomized brute-force stress testing.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [01 — Problem-Solving Framework](./01-problem-solving-framework.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Why Local Testing Matters](#1-why-local-testing-matters)
2. [The Edge-Case Checklist](#2-the-edge-case-checklist)
3. [Randomized Brute-Force Stress Testing](#3-randomized-brute-force-stress-testing)
4. [Complete Verified Example (`StressTestDemo`)](#4-complete-verified-example-stresstestdemo)
5. [Enabling Java `assert` Locally](#5-enabling-java-assert-locally)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. Why Local Testing Matters

Submitting blindly to an online judge wastes time and hides *why* a solution failed (especially when hidden test cases are not shown). In an interview, there is no "Run All Tests" button at all — you are the test runner.

A complete local verification has three layers:
1. **Unit & Edge-Case Tests:** Hand-crafted inputs covering boundaries.
2. **Randomized Brute-Force Stress Test:** Compare your fast $O(N)$ / $O(N \log N)$ solution against a dead-simple $O(N^2)$ / $O(2^N)$ oracle on 2,000 tiny random inputs.
3. **Max-Constraint Timing Check:** Run the optimal solution on $N = \text{max}$ to verify zero `StackOverflowError`, zero `OutOfMemoryError`, and fast runtime.

## 2. The Edge-Case Checklist

Always test these before declaring a solution done:

| Category | Cases to Test |
| :--- | :--- |
| **Size** | Empty (`n = 0`), single element (`n = 1`), two elements (`n = 2`) |
| **Values** | All zeros, all negative, all identical (`[5, 5, 5, 5]`), strictly increasing/decreasing |
| **Bounds & Overflow** | `Integer.MAX_VALUE`, `Integer.MIN_VALUE`, sum exceeding `2^31 - 1` (requires `long`) |
| **Structure** | Disconnected graph, single-node tree, skewed chain tree, self-loops / duplicate edges |
| **Query / Target** | Target smaller than min, larger than max, not present, multiple occurrences |

## 3. Randomized Brute-Force Stress Testing

When your optimal algorithm feels clever (e.g., two pointers, greedy, monotonic stack, DP), **never trust it without a stress test**:

1. Write `solveBrute(...)`: 10–15 lines, obviously correct, slow ($O(N^2)$ or $O(2^N)$).
2. Generate small random inputs ($N \in [1, 50]$) with a **fixed `Random(42L)` seed** so any failure is 100% reproducible.
3. Run 2,000+ iterations comparing `solveBrute` and `solveOptimal`.
4. The moment they disagree, print the tiny failing input and trace it by hand!

## 4. Complete Verified Example (`StressTestDemo`)

Below is a complete, runnable verification harness for Maximum Subarray Sum (Kadane's $O(N)$ algorithm vs. $O(N^2)$ brute force):

```java
// StressTestDemo.java
import java.util.Random;

public final class StressTestDemo {

    // Optimal Kadane's algorithm: O(n) time, O(1) space
    static long maxSubarrayOptimal(int[] nums) {
        long best = nums[0];
        long cur = nums[0];
        for (int i = 1; i < nums.length; i++) {
            cur = Math.max(nums[i], cur + nums[i]);
            best = Math.max(best, cur);
        }
        return best;
    }

    // Brute-force oracle: O(n^2) time, O(1) space
    static long maxSubarrayBrute(int[] nums) {
        long best = Long.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            long sum = 0;
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                if (sum > best) best = sum;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        // 1. Unit tests + edge cases
        assert maxSubarrayOptimal(new int[]{-5}) == -5L;
        assert maxSubarrayOptimal(new int[]{-3, -1, -7}) == -1L;
        assert maxSubarrayOptimal(new int[]{2, -1, 3, -2, 4}) == 6L;
        assert maxSubarrayOptimal(new int[]{1_000_000_000, 1_000_000_000, 1_000_000_000}) == 3_000_000_000L;

        // 2. Randomized brute-force stress test (2,000 cases, seed=42)
        Random rng = new Random(42L);
        int cases = 2000;
        for (int t = 0; t < cases; t++) {
            int n = 1 + rng.nextInt(50);
            int[] arr = new int[n];
            for (int i = 0; i < n; i++) {
                arr[i] = rng.nextInt(201) - 100;
            }
            long expected = maxSubarrayBrute(arr);
            long actual = maxSubarrayOptimal(arr);
            if (expected != actual) {
                throw new AssertionError("Mismatch on case " + t + ": expected=" + expected + " actual=" + actual);
            }
        }

        // 3. Max-constraint timing check (N = 200,000)
        int maxN = 200_000;
        int[] big = new int[maxN];
        for (int i = 0; i < maxN; i++) {
            big[i] = rng.nextInt(2_000_001) - 1_000_000;
        }
        long start = System.nanoTime();
        long res = maxSubarrayOptimal(big);
        long end = System.nanoTime();

        System.out.printf("StressTestDemo PASSED: 4 unit + %d random cases (seed=42), N=%d in %.2f ms (res=%d)%n",
                cases, maxN, (end - start) / 1e6, res);
    }
}
```

**Verified:** 4 unit/edge cases + 2,000 randomized brute-force stress cases (seed=42) passed on JDK 25.0.1 LTS; N=200,000 indicative runtime 0.16 ms.

## 5. Enabling Java `assert` Locally

Java `assert` statements are **disabled by default** at runtime! Always pass `-ea` (enable assertions) when running your tests:

```powershell
javac --release 25 -Xlint:all -d out src/StressTestDemo.java
java -ea -cp out StressTestDemo
```

For stress tests that must always fail loudly even without `-ea`, prefer `if (expected != actual) throw new AssertionError(...)`.

## 6. Quick Revise Card

- **3-Layer Verification:** Unit/edge cases $\rightarrow$ 2,000 random brute-force comparisons (`Random(42L)`) $\rightarrow$ max-$N$ timing check.
- **Remember `-ea`:** `java -ea` enables `assert`; `throw new AssertionError(...)` always runs.
- **Top Edge Cases:** `n = 1`, all negatives, duplicates, `int` overflow (`10^9 + 10^9`).

---

**Navigation:** [<- Previous](./04-how-to-practise-and-track-progress.md) | [Module Index](./README.md) | [Next ->](./06-fast-io-and-contest-template-in-java.md)
