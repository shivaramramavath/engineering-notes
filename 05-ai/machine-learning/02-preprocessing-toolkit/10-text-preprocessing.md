# 10 — Text Preprocessing

> Convert raw text into sparse TF-IDF or bag-of-words matrices inside ColumnTransformer, reduce dimensionality with TruncatedSVD, and know when to step up to subword embeddings.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [05 — Scaling & Transforms](./05-scaling-and-transforms.md) |
| **Time to Read** | 13 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Text preprocessing cleans, tokenizes, and vectorizes unstructured strings into fixed-width numeric representations (bag-of-words counts, TF-IDF weights, or dense embeddings).
- **Problem Statement:** ML estimators require fixed-dimension numeric arrays, whereas raw text has variable length, punctuation, casing, and rare out-of-vocabulary (OOV) words.
- **Real-World Relevance:** `TfidfVectorizer` + `LogisticRegression` / `LinearSVC` remains one of the fastest, strongest, and cheapest baselines for spam filtering, ticket routing, and intent classification.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Normalization & Tokenization:** Lowercasing, stripping accents/punctuation, splitting into tokens (words or character n-grams).
  - **`CountVectorizer`:** Counts token occurrences per document, producing a sparse CSR matrix.
  - **`TfidfVectorizer`:** Weights term frequency (TF) by inverse document frequency $\text{IDF}(t) = \ln\frac{1+N}{1+\text{df}(t)} + 1$, downweighting ubiquitous words (`"the"`, `"is"`) and L2-normalizing each row.
  - **N-grams (`ngram_range=(1, 2)`):** Captures short phrases (`"not good"`) that unigrams miss.
  - **LSA / `TruncatedSVD`:** Compresses high-dimensional sparse TF-IDF matrices into dense low-rank components without centering (safe for sparse inputs!).

---

## 3. How It Works Internally
In `ml_toolkit/preprocess.py`, the `"text_tfidf"` recipe passes `roles.text` as a **1D string column name** (not `[roles.text]`, because `TfidfVectorizer` expects a 1D iterable of strings, unlike 2D tabular transformers) with `max_features=500`.

```mermaid
flowchart LR
    A["Raw Text Series (1D)"] --> B["Tokenize & Lowercase"]
    B --> C["Compute TF * IDF (Fit Vocab on Train Only)"]
    C --> D["L2-Normalized Sparse Matrix"]
    D --> E["Linear/NaiveBayes Directly or TruncatedSVD -> Trees"]
```

---

## 4. Interfaces & Abstractions
- Toolkit recipe: `build_preprocessor("text_tfidf", ColumnRoles(text="txt"))` in `ml_toolkit/preprocess.py` ([13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)).

---

## 5. Minimal Verified Example
> **Setup:** Uses `build_preprocessor("text_tfidf", roles)` from `ml_toolkit/preprocess.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

prep = build_preprocessor("text_tfidf", ColumnRoles(text="txt"))
X_tfidf = prep.fit_transform(df)
print(X_tfidf.shape, type(X_tfidf).__name__)
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
(10, 12) csr_matrix  # capped at max_features=500; 12 unique tokens in sample df
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Passing `[roles.text]` (list) to `TfidfVectorizer` in `ColumnTransformer` | `ColumnTransformer` passes a 2D DataFrame for list selectors | `TfidfVectorizer` treats column names as documents (outputs 1 row!) | Pass bare string `roles.text` (handled in `ml_toolkit`) |
| Fitting `TfidfVectorizer` before splitting | Vocabulary and IDF weights include test documents | Data leakage of test-set term frequencies | Fit `TfidfVectorizer` inside `Pipeline` / `ColumnTransformer` |
| Using `PCA` instead of `TruncatedSVD` on TF-IDF | `PCA` requires centering (`X - mean`) | `TypeError: PCA does not support sparse input` | Use `TruncatedSVD` (`get_model("truncated_svd")`) |
| Removing all stop words blindly in sentiment tasks | `"not"`, `"no"`, `"never"` are in default stop-word lists | `"not good"` collapses to `"good"` (flips sentiment!) | Keep negation words or use `ngram_range=(1, 2)` |

---

## 7. Best Practices
- Cap vocabulary size with `max_features` (e.g., `500`–`20,000`) and `min_df=2` to drop typos and bound memory.
- For tree-based models on text + tabular data, compress TF-IDF with `TruncatedSVD(n_components=20..100)` before concatenating with numeric features.
- For semantic similarity, synonyms, or long-context nuance where bag-of-words fails, step up to pretrained sentence/transformer embeddings.

---

## 8. When to Use & Comparison

| Representation | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`TfidfVectorizer`** | Fast baselines, keyword/topic classification, high interpretability | Synonym-heavy semantic matching or word-order tasks | Millisecond inference & tiny CPU footprint; no word order |
| **`CountVectorizer`** | Naive Bayes (`MultinomialNB`) or topic modeling (LDA) | Linear/SVM where document length varies wildly | Simple counts; unnormalized for doc length |
| **TF-IDF + `TruncatedSVD`** | Feeding text into GBDT/RF/k-NN alongside tabular features | Need exact keyword feature weights | Dense compact vectors; loses per-word interpretability |
| **Subword / Transformer Embeddings** | Semantic search, QA, nuanced sentiment | Strict <5ms CPU-only serving budget | Rich semantics; requires GPU/ONNX & larger memory |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache `TfidfVectorizer.vocabulary_` and `idf_` inside the serialized `Pipeline` artifact.
- **Background Work:** If using heavy transformer embeddings for batch document indexing, run embedding generation asynchronously via worker queues.
- **Telemetry:** Monitor OOV (out-of-vocabulary) token rate in production; a spike in all-zero TF-IDF vectors signals language shift or corrupted text encoding (e.g., mojibake).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must ColumnTransformer receive a string column name (roles.text) rather than a list ([roles.text]) for TfidfVectorizer?</summary>

- **Concise Answer:** In scikit-learn's `ColumnTransformer`, passing a `str` extracts a 1D `Series` of document strings, which `TfidfVectorizer` expects. Passing a 1-element `list` extracts a 2D `DataFrame`, and iterating over a DataFrame yields column *names* rather than row texts.
- **Go Deeper:** Notice in `ml_toolkit/preprocess.py` that `text_tfidf` passes `roles.text`, whereas `datetime_features` passes `[roles.datetime_col]` because `DatetimeFeatureExtractor` expects a 2D DataFrame (`X.iloc[:, 0]`).
- **Common Trap:** Wrapping `roles.text` in `[roles.text]` for consistency and getting a `(1, 1)` output matrix instead of `(N, vocab_size)`.
</details>

<details>
<summary>2. [Intermediate] Why do we use TruncatedSVD instead of PCA to reduce dimensionality of TF-IDF matrices?</summary>

- **Concise Answer:** `PCA` centers the data by subtracting the column mean, which turns a sparse TF-IDF matrix into a dense matrix and can blow up RAM. `TruncatedSVD` factorizes the uncentered sparse matrix directly (Latent Semantic Analysis).
- **Go Deeper:** For example, a `100,000 x 50,000` sparse TF-IDF matrix with 0.1% density takes ~40 MB sparse, but **40 GB** dense if centered by `PCA`.
- **Common Trap:** Calling `.toarray()` just to make `PCA` run, causing an OOM crash on real corpora.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Handle missing text values before TfidfVectorizer</summary>

- **Task:** Why does `TfidfVectorizer` crash if a text column contains `np.nan` / `None`, and how do you fix it?
- **Solution:**
```text
TfidfVectorizer expects strings and raises ValueError: np.nan is an invalid document.
Fix: Fill missing text with "" (empty string) before vectorizing—e.g. df["txt"].fillna("") or a FunctionTransformer(lambda s: s.fillna("")).
```
</details>

---

## 12. Summary & Cheat Sheet
- Use `TfidfVectorizer` (`"text_tfidf"` in `ml_toolkit`) as your fast, strong text baseline.
- Pass `roles.text` as a 1D string to `ColumnTransformer`, never a list.
- Use `TruncatedSVD` (never `PCA`) on sparse text matrices.

---

## 13. Further Reading
- [scikit-learn Working With Text Data](https://scikit-learn.org/stable/tutorial/text_data/working_with_text_data.html)

---

**Navigation:** [Prev: 09 — Imbalanced Data](./09-imbalanced-data.md) | [Module Index](./README.md) | [Next: 11 — Image Preprocessing](./11-image-preprocessing.md)
