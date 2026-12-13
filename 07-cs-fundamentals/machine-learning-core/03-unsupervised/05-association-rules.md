# Association Rules (Apriori & FP-Growth)

> **Summary:** Unsupervised pattern-mining algorithms that discover frequent co-occurring itemsets and directional "if-then" rules ($A \Rightarrow B$) in transactional data, ranked by Support, Confidence, and Lift.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Anomaly Detection](./04-anomaly-detection.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Association Rule Mining (Market Basket Analysis) finds interpretable co-occurrence rules of the form $A \Rightarrow B$ (where $A$ and $B$ are disjoint itemsets) from a database of transactions $T$, evaluated using three core metrics:
- **Support:** $\text{Supp}(A \cup B) = P(A \cap B)$ (how often $A$ and $B$ appear together).
- **Confidence:** $\text{Conf}(A \Rightarrow B) = P(B \mid A) = \frac{\text{Supp}(A \cup B)}{\text{Supp}(A)}$ (conditional probability of $B$ given $A$).
- **Lift:** $\text{Lift}(A \Rightarrow B) = \frac{\text{Conf}(A \Rightarrow B)}{\text{Supp}(B)} = \frac{P(A \cap B)}{P(A)P(B)}$ (how much more likely $B$ is when $A$ is present vs. baseline).

---

## 2. Why It Exists
With $M$ products in a store, there are $2^M - 1$ possible itemsets—checking every combination by brute force is impossible. Association rule algorithms like **Apriori** and **FP-Growth** prune the exponential search space using the **anti-monotonicity (downward closure)** property of support.

---

## 3. Intuition & Analogy
Imagine scanning 10,000 grocery receipts to decide which items to place near each other. If **Bread** and **Butter** appear together in 20% of carts, and 80% of people who buy Bread also buy Butter, that's a strong rule—*unless* 85% of *everyone* buys Butter anyway! **Lift** checks whether Bread genuinely boosts Butter purchases ($\text{Lift} > 1$) or if Butter is just universally popular ($\text{Lift} \le 1$).

---

## 4. How It Works

```mermaid
flowchart LR
    A["Transaction Database T"] --> B["Stage 1: Find Frequent Itemsets (Support >= min_supp)"]
    B --> C{"Algorithm?"}
    C -- "Apriori" --> D["Generate Candidates & Prune Infrequent Subsets Level-by-Level"]
    C -- "FP-Growth" --> E["Compress Transactions into FP-Tree (No Candidate Generation)"]
    D --> F["Stage 2: Generate Rules A => B with Confidence >= min_conf"]
    E --> F
    F --> G["Rank & Filter by Lift > 1"]
```

### Step-by-Step Mechanics
1. **Apriori Principle (Anti-Monotonicity):** If an itemset is **infrequent** ($\text{Supp} < \text{min\_supp}$), *all* of its supersets must also be infrequent and can be pruned immediately without scanning the database.
2. **Apriori Algorithm:** Finds frequent 1-itemsets $L_1$, joins them to form candidate 2-itemsets $C_2$, prunes any candidate with an infrequent subset, scans $T$ to count support, and repeats level-by-level ($L_k \to C_{k+1}$).
3. **FP-Growth (Frequent Pattern Growth):** Scans the database only **twice** to build a compressed prefix tree (**FP-Tree**) of frequent items, then mines frequent itemsets recursively without generating candidate sets—orders of magnitude faster than Apriori.
4. **Rule Generation:** From each frequent itemset $S$, generate rules $A \Rightarrow (S \setminus A)$ passing `min_conf`, and rank by **Lift** ($> 1$ indicates positive association).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Support** | Fraction of all transactions containing itemset $X$: $\frac{\text{count}(X)}{N}$. |
| **Confidence** | Conditional probability $P(B \mid A) = \frac{\text{Supp}(A \cup B)}{\text{Supp}(A)}$. |
| **Lift** | Ratio $\frac{P(A \cap B)}{P(A)P(B)}$; $>1$ positive association, $=1$ independent, $<1$ negative association. |
| **Apriori Property** | Any subset of a frequent itemset must also be frequent (support is anti-monotonic). |
| **FP-Tree** | Compressed prefix tree storing transaction frequencies for fast candidate-free mining. |

---

## 6. Worked Example / Numerical
Given **5 transactions**:
1. `{Bread, Milk}`
2. `{Bread, Diaper, Beer, Eggs}`
3. `{Milk, Diaper, Beer, Cola}`
4. `{Bread, Milk, Diaper, Beer}`
5. `{Bread, Milk, Diaper, Cola}`

Evaluate the rule **$\{\text{Bread}, \text{Milk}\} \Rightarrow \{\text{Diaper}\}$**:

1. **Counts out of $N = 5$:**
   - $\{\text{Bread}, \text{Milk}\}$ appears in T1, T4, T5 $\rightarrow \text{count} = 3 \implies \text{Supp} = \frac{3}{5} = \mathbf{0.60}$
   - $\{\text{Diaper}\}$ appears in T2, T3, T4, T5 $\rightarrow \text{count} = 4 \implies \text{Supp} = \frac{4}{5} = \mathbf{0.80}$
   - $\{\text{Bread}, \text{Milk}, \text{Diaper}\}$ appears in T4, T5 $\rightarrow \text{count} = 2 \implies \text{Supp} = \frac{2}{5} = \mathbf{0.40}$

2. **Compute Confidence:**
   $$\text{Conf}(\{\text{Bread}, \text{Milk}\} \Rightarrow \{\text{Diaper}\}) = \frac{0.40}{0.60} = \frac{2}{3} \approx \mathbf{0.667} \text{ (66.7\%)}$$

3. **Compute Lift:**
   $$\text{Lift} = \frac{0.667}{0.80} = \frac{0.40}{0.60 \times 0.80} = \frac{0.40}{0.48} \approx \mathbf{0.833}$$
   *(Notice! Even though Confidence is 66.7%, **Lift $= 0.833 < 1$** because 80% of all shoppers buy Diapers anyway—buying Bread+Milk actually correlates *negatively* with Diapers here!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Completely unsupervised, produces human-readable `if-then` business rules.
  - Works on variable-length sparse baskets without feature engineering.
- **Disadvantages:**
  - **Apriori** requires multiple full database scans and suffers candidate-generation blowup when `min_supp` is low.
  - Ignores **item order** (sequential patterns need PrefixSpan/Sequential Pattern Mining) and **quantities/prices**.
  - **Spurious rules:** With many items, rare coincidences can pass thresholds unless filtered by Lift, Conviction, or statistical tests.

---

## 8. Comparison Table
| Aspect | Apriori | FP-Growth |
| :--- | :--- | :--- |
| **Database Scans** | $k_{\max} + 1$ scans (one per itemset size) | **2 scans** |
| **Candidate Generation?** | Yes ($C_k$ generated & counted) | **No** (prefix-tree mining) |
| **Speed** | Slow on large/dense data | **Much faster (10x–100x)** |
| **Memory** | Stores candidate sets | Stores compressed FP-Tree |

---

## 9. Real-World Usage
- **E-Commerce & Retail Cross-Selling:** "Frequently Bought Together" bundles and store shelf placement.
- **Clickstream & Healthcare Co-Occurrence:** Discovering co-occurring symptoms/diagnoses or co-visited web pages.

---

## 10. Common Misconceptions
- **"High Confidence means a strong causal rule."** False! As shown in our worked example, high confidence can happen purely because the consequent $B$ is very common ($\text{Supp}(B) = 0.80$). Always check **Lift $> 1$**—and remember Lift still measures *correlation*, not *causation*.
- **"Confidence and Lift are symmetric ($A \Rightarrow B$ equals $B \Rightarrow A$)."** False for Confidence ($\text{Conf}(A \Rightarrow B) \ne \text{Conf}(B \Rightarrow A)$), **true for Support and Lift** ($\text{Lift}(A \Rightarrow B) = \text{Lift}(B \Rightarrow A)$).

---

## 11. Quick Revision
- **Support** $= P(A \cap B)$; **Confidence** $= P(B \mid A)$; **Lift** $= \frac{P(A \cap B)}{P(A)P(B)}$.
- **High Confidence can be misleading** if $B$ is a popular item; always verify **Lift $> 1$**.
- **Apriori Principle:** If an itemset is infrequent, all its supersets are infrequent.
- **FP-Growth** avoids candidate generation using a compressed FP-Tree in 2 DB scans—much faster than Apriori.
- **1-Minute Spoken Interview Answer:** "Association rule mining discovers interpretable co-occurrence rules $A \Rightarrow B$ in transactional data using three metrics: Support (how often $A$ and $B$ occur together), Confidence (conditional probability of $B$ given $A$), and Lift (the ratio of observed co-occurrence to what we'd expect by chance). Apriori prunes the exponential search space using the downward-closure property—if an itemset is infrequent, its supersets are too—while FP-Growth speeds this up dramatically using a compressed prefix tree in just two passes without generating candidates. A classic pitfall is trusting high Confidence alone when $B$ is simply a popular item; you must check Lift $> 1$."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Define Support, Confidence, and Lift, and explain why Confidence alone is insufficient.</summary>

- **Concise Answer (2–5 sentences):** **Support** is $P(A \cap B)$ (frequency of the pair). **Confidence** is $P(B \mid A)$ (how often $B$ appears in transactions with $A$). **Lift** is $\frac{P(B \mid A)}{P(B)}$ (how much $A$ increases the likelihood of $B$ over baseline). Confidence alone is misleading when $B$ is a universally popular item (e.g., milk or shopping bags), where $P(B \mid A)$ can be 80% even if $P(B) = 85\%$ ($\text{Lift} < 1$).
- **Go Deeper:** Lift $= 1$ means $A$ and $B$ are statistically independent; Lift $> 1$ means positive association.
- **Likely Follow-Up:** Is Lift symmetric? *Answer:* Yes, $\frac{P(A \cap B)}{P(A)P(B)}$ is identical for $A \Rightarrow B$ and $B \Rightarrow A$.
- **Common Trap:** Ranking rules solely by Confidence.
</details>

<details>
<summary>2. [Basic] Explain the Apriori (anti-monotonicity) principle.</summary>

- **Concise Answer (2–5 sentences):** Support is anti-monotonic: adding more items to an itemset can never increase its support ($\text{Supp}(X \cup Y) \le \text{Supp}(X)$). Therefore, if an itemset $X$ is infrequent ($\text{Supp}(X) < \text{min\_supp}$), every superset of $X$ is guaranteed to be infrequent and can be pruned immediately without counting it.
- **Go Deeper:** Without this pruning, mining $M$ items would require checking $2^M - 1$ itemsets.
- **Likely Follow-Up:** Does Confidence also obey anti-monotonicity? *Answer:* No—adding an item to the antecedent $A$ can *increase* Confidence!
- **Common Trap:** Confusing subsets and supersets (a subset of a *frequent* itemset is frequent; a superset of an *infrequent* itemset is infrequent).
</details>

<details>
<summary>3. [Basic] Why is FP-Growth faster than Apriori?</summary>

- **Concise Answer (2–5 sentences):** Apriori generates huge candidate itemsets at each level $k$ and scans the entire database repeatedly to count them. FP-Growth scans the database only **twice**, compresses transactions into a prefix tree (**FP-Tree**) in memory, and extracts frequent itemsets recursively from conditional pattern bases without ever generating candidates.
- **Go Deeper:** The bottleneck in Apriori is $C_2$ (all pairs of frequent 1-items) and repeated I/O scans.
- **Likely Follow-Up:** When might Apriori still be used over FP-Growth? *Answer:* If the FP-Tree does not fit in RAM on massive datasets (though distributed Spark FP-Growth exists).
- **Common Trap:** Saying FP-Growth finds *different* itemsets than Apriori—both find the exact same frequent itemsets for a given `min_supp`.
</details>

<details>
<summary>4. [Intermediate] What is the "Rare Item Problem" in Association Rule Mining?</summary>

- **Concise Answer (2–5 sentences):** Using a single global `min_supp` creates a dilemma: if `min_supp` is high, rare but high-value rules (e.g., luxury watch $\Rightarrow$ extended warranty) are pruned away; if `min_supp` is lowered enough to catch rare items, common items explode into millions of trivial rules. Fixes include using **multiple minimum supports** (MIS-Apriori) or filtering by **Lift / Conviction** after lowering `min_supp`.
- **Go Deeper:** Conviction $\frac{1 - \text{Supp}(B)}{1 - \text{Conf}(A \Rightarrow B)}$ measures implication strength while accounting for $B$'s baseline frequency and directionality.
- **Likely Follow-Up:** Does Lift solve the rare-item explosion? *Answer:* Lift can actually over-score ultra-rare coincidences (1 transaction with both $A$ and $B$ out of 10,000 gives $\text{Lift} = 10{,}000$), so a minimum support floor or chi-square test is still needed.
- **Common Trap:** Setting `min_supp = 0.0001` without realizing Lift will surface 1-off coincidences.
</details>

<details>
<summary>5. [Intermediate] Compare Association Rule Mining vs. Collaborative Filtering for recommendations.</summary>

- **Concise Answer (2–5 sentences):** Association rules are **session/basket-level** (`if cart has A, suggest B`) and ignore user identity and long-term history, making them great for anonymous checkout cross-sells and explainability. Collaborative Filtering models **user-item preference matrices** across all historical interactions, capturing personalized tastes and latent factors.
- **Go Deeper:** In production, e-commerce sites often use both: Collaborative Filtering/Two-Tower models on the homepage, and Association Rules / Co-occurrence in the shopping cart.
- **Likely Follow-Up:** Which handles cold-start *users* (anonymous guests) better? *Answer:* Association rules, because they only need the current basket/session.
- **Common Trap:** Treating association rules as personalized user-level recommendations.
</details>

<details>
<summary>6. [Intermediate] How do you handle continuous numeric features (e.g., `age`, `income`) in Association Rule Mining?</summary>

- **Concise Answer (2–5 sentences):** Standard Apriori/FP-Growth operates on discrete binary items. Continuous features must first be **discretized (binned)** into categorical intervals (e.g., quantile binning or domain buckets like `age_18_25`, `income_high`) and one-hot encoded into transaction items.
- **Go Deeper:** Bin width trades off support vs. precision: too-narrow bins have low support; too-wide bins lose signal.
- **Likely Follow-Up:** How do you avoid losing boundary information when binning? *Answer:* Use overlapping intervals or decision-tree-based supervised discretization if a target exists.
- **Common Trap:** Feeding raw continuous columns directly into Apriori.
</details>

<details>
<summary>7. [Intermediate] What is Conviction, and how does it differ from Lift?</summary>

- **Concise Answer (2–5 sentences):** Lift is symmetric ($\text{Lift}(A \Rightarrow B) = \text{Lift}(B \Rightarrow A)$) and ignores rule direction. **Conviction** is directional: $\text{Conv}(A \Rightarrow B) = \frac{1 - \text{Supp}(B)}{1 - \text{Conf}(A \Rightarrow B)}$, measuring how much more often $A$ and $\neg B$ would co-occur if they were independent vs. observed. $\text{Conv} = \infty$ for a 100%-confidence rule and $1$ when independent.
- **Go Deeper:** Because Conviction is asymmetric, it distinguishes $A \Rightarrow B$ from $B \Rightarrow A$ cleanly.
- **Likely Follow-Up:** When is Conviction undefined? *Answer:* When $\text{Conf}(A \Rightarrow B) = 1.0$ (denominator is $0$, indicating a strict implication).
- **Common Trap:** Assuming Lift tells you which direction ($A \Rightarrow B$ vs. $B \Rightarrow A$) is stronger.
</details>

<details>
<summary>8. [Advanced] Why doesn't Association Rule Mining imply causation, and how can you test if a rule is statistically significant?</summary>

- **Concise Answer (2–5 sentences):** Lift $> 1$ only measures marginal co-occurrence, which can be confounded by a third variable (e.g., holiday season boosting both turkey and cranberry sauce). To check statistical significance against random chance, apply a **Chi-Square ($\chi^2$) test** or **Fisher's Exact Test** on the $2 \times 2$ contingency table of $(A, B)$ with Bonferroni/FDR correction for multiple hypothesis testing—and run an A/B test to verify causal lift.
- **Go Deeper:** Mining thousands of candidate rules creates a massive **multiple-comparisons problem**, so p-values must be adjusted.
- **Likely Follow-Up:** What is Simpson's Paradox in association rules? *Answer:* An association that appears positive globally can reverse when stratified by a confounder (e.g., store region or user segment).
- **Common Trap:** Deploying high-Lift rules as causal interventions without A/B testing.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** In 1,000 receipts, Coffee appears in 400, Croissant in 200, and both together in 150. Compute Support, Confidence, and Lift for $\text{Coffee} \Rightarrow \text{Croissant}$.
- **Solution:**
  - $\text{Supp} = \frac{150}{1000} = 0.15$.
  - $\text{Conf} = \frac{150}{400} = 0.375$.
  - $\text{Lift} = \frac{0.375}{200/1000} = \frac{0.375}{0.20} = \mathbf{1.875}$ (strong positive association!).

---

## 14. Further Reading
- [MLxtend Frequent Patterns (Apriori & FP-Growth) Docs](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/apriori/)
- [Agrawal & Srikant (1994) — Fast Algorithms for Mining Association Rules (Apriori)](https://www.vldb.org/conf/1994/P487.PDF)

---
**Navigation:** [Previous: Anomaly Detection](./04-anomaly-detection.md) | [Module Index](./README.md) | [Next: Recommender System Basics](./06-recommender-system-basics.md)
