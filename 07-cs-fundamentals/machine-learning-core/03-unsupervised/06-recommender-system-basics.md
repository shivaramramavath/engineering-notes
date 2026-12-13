# Recommender System Basics

> **Summary:** Personalized information-filtering systems that predict user preferences and rank relevant items using Content-Based Filtering, Collaborative Filtering (neighborhood & matrix factorization/SVD), or Hybrid multi-stage architectures.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Association Rules](./05-association-rules.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
A Recommender System estimates a user $u$'s utility or preference for an item $i$ from historical **explicit feedback** (1–5 star ratings) or **implicit feedback** (clicks, watch time, purchases) and presents a ranked top-$K$ list. The main paradigms are **Content-Based Filtering**, **Collaborative Filtering** (Memory-Based & Model-Based Matrix Factorization), and **Hybrid / Two-Stage Retrieval-and-Ranking** systems.

---

## 2. Why It Exists
Modern catalogs contain millions of videos, products, or songs—users cannot browse them manually, and simple keyword search fails when users don't know what they want. Recommender systems turn sparse historical interactions into personalized discovery, driving engagement and revenue.

---

## 3. Intuition & Analogy
- **Content-Based:** "You liked *Inception* (sci-fi, Nolan, DiCaprio), so here is *Interstellar* (sci-fi, Nolan)." (Matches item attributes to your profile.)
- **User-Based Collaborative Filtering:** "Alice and Bob both loved movies X and Y; Bob also loved Z, so Alice will probably love Z." (Wisdom of similar peers.)
- **Matrix Factorization (SVD/ALS):** Instead of raw item IDs, discover 20 hidden "taste dimensions" (e.g., how dark, fast-paced, or romantic a movie is) and match each user's taste vector $\mathbf{p}_u$ with each item's attribute vector $\mathbf{q}_i$ via dot product $\mathbf{p}_u^\top \mathbf{q}_i$.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Millions of Items"] --> B["Stage 1: Candidate Generation (Two-Tower / ANN / Item-CF)"]
    B --> C["~500 Candidates"]
    C --> D["Stage 2: Ranking Model (GBDT / DeepFM / DLRM)"]
    D --> E["Stage 3: Re-Ranking (Diversity, Freshness, Business Rules)"]
    E --> F["Top-K Recommendations"]
```

### Core Approaches
1. **Content-Based Filtering:** Builds an item profile $\mathbf{v}_i$ (tags, text embeddings, genre) and user profile $\mathbf{u}_u$ (average of liked items), ranking by Cosine Similarity $\frac{\mathbf{u}_u^\top \mathbf{v}_i}{\|\mathbf{u}_u\|\|\mathbf{v}_i\|}$.
2. **Memory-Based Collaborative Filtering (CF):**
   - **User-User CF:** Find $k$ users most similar to $u$ (via Cosine or Pearson correlation) and take a weighted average of their ratings for item $i$.
   - **Item-Item CF:** Find $k$ items most similar to items $u$ already liked (more stable than User-User because item catalogs change slower than user tastes).
3. **Model-Based CF (Matrix Factorization / ALS / SVD):**
   Factorize sparse interaction matrix $\mathbf{R} \in \mathbb{R}^{U \times I}$ into low-rank latent matrices $\mathbf{P} \in \mathbb{R}^{U \times k}$ and $\mathbf{Q} \in \mathbb{R}^{I \times k}$:
   $$\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$$
   Trained via SGD or Alternating Least Squares (ALS) on observed entries with $L_2$ regularization.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Explicit vs. Implicit Feedback** | Explicit = direct ratings (1–5 stars); Implicit = behavioral signals (clicks, watch time, skips). |
| **Cold-Start Problem** | Difficulty recommending for *new users* or *new items* with zero interaction history. |
| **Matrix Factorization** | Decomposing sparse user-item matrix $\mathbf{R} \approx \mathbf{P}\mathbf{Q}^\top$ into $k$ latent factors. |
| **Alternating Least Squares (ALS)** | Optimization alternating between fixing $\mathbf{P}$ (solving $\mathbf{Q}$ linearly) and fixing $\mathbf{Q}$ (solving $\mathbf{P}$). |
| **Two-Tower Architecture** | Neural retrieval model encoding users and items separately so top-$K$ candidates can be found via ANN search. |
| **NDCG@K / MAP@K / Recall@K** | Ranking evaluation metrics accounting for position order and graded relevance. |

---

## 6. Worked Example / Numerical
Suppose User $U$ rated 4 movies: $\mathbf{u} = [5, 3, 0, 1]$, and User $V$ rated them: $\mathbf{v} = [4, 0, 0, 1]$ (where $0$ means unrated).

1. **Compute Cosine Similarity between $U$ and $V$:**
   - Dot product: $\mathbf{u} \cdot \mathbf{v} = (5)(4) + (3)(0) + (0)(0) + (1)(1) = 20 + 0 + 0 + 1 = \mathbf{21}$
   - Norms:
     $$\|\mathbf{u}\|_2 = \sqrt{5^2 + 3^2 + 0^2 + 1^2} = \sqrt{35} \approx 5.9161$$
     $$\|\mathbf{v}\|_2 = \sqrt{4^2 + 0^2 + 0^2 + 1^2} = \sqrt{17} \approx 4.1231$$
   - Cosine Similarity:
     $$\cos(\mathbf{u}, \mathbf{v}) = \frac{21}{5.9161 \times 4.1231} = \frac{21}{24.3926} \approx \mathbf{0.8609}$$

2. **Predict User $V$'s Rating for Movie 2 (which $U$ rated $3$):**
   Using $U$ as the single neighbor (or weighted average across neighbors): $\hat{r}_{V, 2} \approx 3.0$ (or baseline-adjusted using mean-centered ratings).

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Content-Based:** Solves **new-item cold start** and gives transparent explanations; suffers from **filter bubble** (overspecialization, zero serendipity).
- **Collaborative Filtering (CF):** Discovers unexpected cross-genre recommendations (serendipity) with zero item metadata; suffers from **cold start** (new users & new items) and **extreme sparsity** ($> 99\%$ missing entries).
- **Hybrid / Two-Stage:** Combines CF + Content features + contextual signals (device, time); higher engineering complexity.

---

## 8. Comparison Table
| Aspect | Content-Based | Item-Item CF | Matrix Factorization (SVD/ALS) | Two-Tower + Ranking |
| :--- | :--- | :--- | :--- | :--- |
| **Data Needed** | Item metadata + user history | User-item interactions | User-item interactions | Interactions + rich features |
| **New-Item Cold Start** | **Handles well** | Fails | Fails | **Handles well (item features)** |
| **New-User Cold Start** | Needs onboarding prefs | Fails | Fails | Needs context/popularity |
| **Serendipity** | Low (filter bubble) | High | High | High |
| **Scale** | Fast | $O(I^2)$ or ANN | Scales to millions (ALS) | **Billions of items** |

---

## 9. Real-World Usage
- **Video & Music Streaming:** Multi-stage retrieval + ranking optimizing watch time, completion rate, and diversity.
- **E-Commerce:** Personalized homepages, "Customers who viewed this also viewed," and cart upsells.

---

## 10. Common Misconceptions
- **"Matrix Factorization in recommenders is standard linear-algebra SVD."** Not quite! Classic SVD requires a dense matrix (no missing values). Recommender "SVD" (FunkSVD / ALS) optimizes only over *observed* entries with regularization to avoid imputing millions of zeros.
- **"Offline RMSE on ratings equals online business success."** False! Predicting 4.2 vs. 4.3 stars accurately doesn't guarantee users click or stay engaged; ranking metrics (**NDCG@K, Recall@K**) and **online A/B tests** (CTR, watch time, retention) are what matter.

---

## 11. Quick Revision
- **Content-Based:** Matches item features to user profile; handles new items, risks filter bubbles.
- **Collaborative Filtering:** Uses user-item interaction patterns; handles serendipity, suffers **cold start** & sparsity.
- **Matrix Factorization:** $\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$ trained on observed entries (SGD/ALS).
- **Production Architecture:** Two-stage **Candidate Generation** (ANN/Two-Tower) $\rightarrow$ **Ranking** (GBDT/Deep) $\rightarrow$ **Re-ranking** (diversity/freshness).
- **Evaluation:** Offline **NDCG@K, Recall@K, MAP@K** + diversity/novelty; Online **A/B tests**.
- **1-Minute Spoken Interview Answer:** "Recommender systems predict user preferences using either Content-Based Filtering—matching item attributes to a user's history—or Collaborative Filtering, which learns from user-item interaction patterns via neighborhood similarity or Matrix Factorization ($\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$). Content-based handles new-item cold start but creates filter bubbles, while collaborative filtering enables serendipity but struggles with cold-start users and items. In production, large-scale systems use a hybrid two-stage pipeline: fast candidate retrieval via Two-Tower embeddings and ANN search, followed by a rich ranking model and diversity re-ranking, evaluated offline with NDCG@K and online via A/B testing."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Content-Based Filtering and Collaborative Filtering.</summary>

- **Concise Answer (2–5 sentences):** Content-Based Filtering recommends items with similar metadata/features to what the user already liked; it works for new items immediately but can trap users in a narrow "filter bubble." Collaborative Filtering relies on shared user-item interaction patterns (ignoring item metadata), enabling serendipitous cross-genre discovery, but fails on cold-start users and items with no interactions.
- **Go Deeper:** Modern hybrid systems combine both by feeding item/user metadata alongside learned collaborative embeddings.
- **Likely Follow-Up:** Which is easier to explain to a user? *Answer:* Content-Based ("Because you watched Sci-Fi") or Item-Item CF ("Because you watched Movie X").
- **Common Trap:** Saying Collaborative Filtering needs item tags or descriptions.
</details>

<details>
<summary>2. [Basic] What is the Cold-Start Problem, and how do you solve it?</summary>

- **Concise Answer (2–5 sentences):** Cold start occurs when a **new user** or **new item** has zero interaction history, so pure Collaborative Filtering has no signal. For **new items**, use content-based features (text/image embeddings, category tags) and exploration bandits; for **new users**, use popularity/trending baselines, onboarding preference quizzes, and contextual signals (location, device, referral source).
- **Go Deeper:** Contextual Bandits (e.g., Thompson Sampling, LinUCB) balance exploiting known hits with exploring new items to gather interactions quickly.
- **Likely Follow-Up:** Which is harder in e-commerce—new-user or new-item cold start? *Answer:* Both matter, but new-user cold start is critical because anonymous visitors bounce in seconds.
- **Common Trap:** Suggesting Matrix Factorization alone as a fix for cold start.
</details>

<details>
<summary>3. [Basic] Why is Item-Item Collaborative Filtering usually preferred over User-User CF?</summary>

- **Concise Answer (2–5 sentences):** In most platforms, there are far more users than items ($U \gg I$), and item relationships (e.g., *Harry Potter 1* $\leftrightarrow$ *Harry Potter 2*) are much more stable over time than individual user tastes. Therefore, Item-Item similarity matrices are smaller, can be precomputed offline, and generalize better.
- **Go Deeper:** Amazon famously popularized Item-to-Item CF for scalable real-time cart recommendations.
- **Likely Follow-Up:** When might User-User CF still be useful? *Answer:* Small communities or news/social feeds where items expire in hours and user cohorts are stable.
- **Common Trap:** Computing an online $U \times U$ similarity matrix for 50 million users.
</details>

<details>
<summary>4. [Intermediate] How does Matrix Factorization work for recommendations, and how is it trained?</summary>

- **Concise Answer (2–5 sentences):** Matrix Factorization approximates the sparse rating matrix $\mathbf{R}$ as $\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$, learning a $k$-dimensional latent vector for each user and item. Unlike standard SVD, it minimizes regularized squared error (or BPR/pairwise loss for implicit feedback) **only over observed entries** using **SGD** or **Alternating Least Squares (ALS)**.
- **Go Deeper:** Including user bias $b_u$ and item bias $b_i$ captures systematic effects (harsh raters, blockbuster movies) so $\mathbf{p}_u^\top \mathbf{q}_i$ focuses purely on personalized affinity.
- **Likely Follow-Up:** Why is ALS popular in distributed systems like Spark? *Answer:* Fixing $\mathbf{P}$ makes solving for each $\mathbf{q}_i$ an independent closed-form ridge regression, trivially parallelizable across machines.
- **Common Trap:** Filling missing entries in $\mathbf{R}$ with `0` and running standard linear-algebra `np.linalg.svd` (which treats "unseen" as "hated"!).
</details>

<details>
<summary>5. [Intermediate] Compare Explicit vs. Implicit feedback, and how modeling differs.</summary>

- **Concise Answer (2–5 sentences):** **Explicit feedback** (star ratings) directly expresses positive and negative sentiment, though most entries are missing. **Implicit feedback** (clicks, views, purchases) is abundant and passively collected, but contains only positive-ish signals—no negative ratings—and is noisy (accidental clicks, unclicked items could be unseen rather than disliked). Implicit systems use **confidence-weighted ALS** (Hu et al.) or **Bayesian Personalized Ranking (BPR)** with negative sampling.
- **Go Deeper:** Negative sampling must distinguish "exposed and skipped" (stronger negative) from "never shown" (unknown).
- **Likely Follow-Up:** Why is watch-time or completion rate better than raw clicks? *Answer:* Clicks optimize for clickbait; watch-time/completion better reflects genuine satisfaction.
- **Common Trap:** Treating missing implicit interactions as hard negative labels ($y=0$) without confidence weighting or exposure awareness.
</details>

<details>
<summary>6. [Intermediate] Explain the Two-Stage Retrieval + Ranking architecture used in large-scale recommenders.</summary>

- **Concise Answer (2–5 sentences):** Scoring millions of items with a heavy neural or GBDT ranker per request is too slow. **Stage 1 (Retrieval / Candidate Generation)** uses fast lightweight models—like **Two-Tower** neural networks + **ANN (FAISS/HNSW)** or Item-CF—to narrow millions of items down to ~500 candidates in milliseconds. **Stage 2 (Ranking)** scores those ~500 candidates using rich cross-features and context, followed by **Stage 3 (Re-ranking)** for diversity and business rules.
- **Go Deeper:** Two-Tower decouples user tower $f(\mathbf{x}_u)$ and item tower $g(\mathbf{x}_i)$ so item embeddings can be precomputed and indexed in ANN.
- **Likely Follow-Up:** Why not use a single cross-feature neural network for all 10 million items? *Answer:* Cross-features between user and item prevent precomputing item embeddings, forcing $10\text{M}$ forward passes per query.
- **Common Trap:** Ignoring latency/serving constraints when designing a recommender.
</details>

<details>
<summary>7. [Intermediate] How do you evaluate a Recommender System offline, and what beyond-accuracy metrics matter?</summary>

- **Concise Answer (2–5 sentences):** Evaluate ranking quality using **NDCG@K** (rewards relevant items placed higher in the top $K$), **Recall@K**, and **MAP@K**, split **temporally** (train on past, test on future) to avoid data leakage. Beyond accuracy, measure **Coverage** (catalog fraction recommended), **Diversity** (intra-list dissimilarity), **Novelty**, and **Popularity Bias**—before validating in an online **A/B test**.
- **Go Deeper:** Random train/test splitting leaks future information (e.g., predicting a user watched *Season 1* from *Season 2*).
- **Likely Follow-Up:** Why is NDCG@K preferred over Precision@K? *Answer:* NDCG accounts for *rank position* (1st vs. 10th) and *graded relevance* (click vs. purchase).
- **Common Trap:** Using random k-fold CV on timestamped user interactions.
</details>

<details>
<summary>8. [Advanced] What is Selection / Exposure Bias in recommenders, and how does it create feedback loops?</summary>

- **Concise Answer (2–5 sentences):** Users can only click items the previous system chose to show them (exposure bias) and tend to click top positions regardless of quality (**position bias**). Training naively on logged clicks reinforces whatever was already shown, starving new/long-tail items and amplifying popularity bias. Mitigations include **Inverse Propensity Scoring (IPS)**, **position-bias modeling** (treating position as a feature at training, zeroing/fixing it at serving), and **controlled random exploration**.
- **Go Deeper:** Without exploration, offline datasets cannot tell whether an unshown item is bad or simply unseen.
- **Likely Follow-Up:** How do you separate position bias from true relevance? *Answer:* Model $P(\text{click}) = P(\text{examine} \mid \text{pos}) \cdot P(\text{relevant} \mid u, i)$ (e.g., via randomized position swaps or dual-tower dropout/IPS).
- **Common Trap:** Assuming historical click logs represent unbiased ground-truth user preferences.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A Movie recommender predicts $\hat{r}_{ui} = \mu + b_u + b_i + \mathbf{p}_u^\top \mathbf{q}_i$ with global mean $\mu = 3.5$, user bias $b_u = -0.3$, item bias $b_i = +0.6$, $\mathbf{p}_u = [0.8, 0.2]$, $\mathbf{q}_i = [0.5, -1.0]$. Compute $\hat{r}_{ui}$.
- **Solution:** $\mathbf{p}_u^\top \mathbf{q}_i = (0.8)(0.5) + (0.2)(-1.0) = 0.4 - 0.2 = 0.2$. $\hat{r}_{ui} = 3.5 - 0.3 + 0.6 + 0.2 = \mathbf{4.0}$.

**Problem 2:** Compute DCG@3 for a ranked list whose ground-truth relevance scores are $[3, 0, 2]$ using $\sum_{i=1}^3 \frac{\text{rel}_i}{\log_2(i + 1)}$.
- **Solution:** $\frac{3}{\log_2(2)} + \frac{0}{\log_2(3)} + \frac{2}{\log_2(4)} = \frac{3}{1} + 0 + \frac{2}{2} = \mathbf{4.0}$.

---

## 14. Further Reading
- [Google Developers — Recommendation Systems Course](https://developers.google.com/machine-learning/recommendation)
- [Koren, Bell, Volinsky (2009) — Matrix Factorization Techniques for Recommender Systems](https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf)
- [Covington et al. (2016) — Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)

---
**Navigation:** [Previous: Association Rules](./05-association-rules.md) | [Module Index](./README.md) | Next: —
