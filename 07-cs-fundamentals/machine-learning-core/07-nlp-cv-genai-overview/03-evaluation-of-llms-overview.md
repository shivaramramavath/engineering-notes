# Evaluation of LLMs Overview

> **Summary:** Evaluating Large Language Models requires combining intrinsic likelihood metrics (Perplexity), reference-based overlap scores (BLEU/ROUGE), capability benchmarks (MMLU/HumanEval), LLM-as-a-Judge, and RAG-specific faithfulness/relevance checks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [LLM Basics](./02-llm-basics.md), [Evaluation](../04-evaluation/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-is)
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

**LLM Evaluation** is the systematic measurement of a language model or LLM-powered application (like RAG or an agent) across **fluency, factual accuracy, reasoning, instruction following, safety, and latency/cost**. Unlike single-label classification, open-ended text generation has many valid answers, requiring a multi-layered evaluation stack.

---

## 2. Why It Exists

1. **Many Valid Outputs:** Exact string match fails when *"The cat sat on the mat"* and *"A feline rested on the rug"* are both completely valid.
2. **Silent Regressions:** Changing a system prompt, chunk size, or model checkpoint can fix one edge case while silently breaking formatting, tone, or faithfulness elsewhere.
3. **Benchmark Contamination:** Public benchmarks (like MMLU) can leak into pre-training corpora, inflating scores without real generalisation.

---

## 3. Intuition & Analogy

Grading an essay exam is very different from grading a multiple-choice quiz:
- **Perplexity** measures how *surprised* a student is when reading normal English—low surprise means fluent grammar, not necessarily factual truth.
- **BLEU / ROUGE** are like grading an essay by counting how many exact phrases match a single answer key—great for translation/summarisation rough checks, terrible if a student paraphrases well.
- **Human Eval / LLM-as-a-Judge** is hiring a rubric-guided teaching assistant to grade essays on accuracy, clarity, and adherence to constraints.
- **RAG Triad** checks three things separately: *Did the librarian fetch the right book? Did the student stick to what's in the book (faithfulness)? Did they actually answer the question?*

---

## 4. How It Works

```mermaid
flowchart TD
    E["LLM Evaluation Stack"] --> I["Intrinsic: Perplexity (exp(Cross-Entropy))"]
    E --> O["Lexical Overlap: BLEU, ROUGE, Exact Match"]
    E --> B["Standard Benchmarks: MMLU, GSM8K, HumanEval (pass@k)"]
    E --> R["RAG Triad: Context Relevance, Faithfulness, Answer Relevance"]
    E --> J["Preference: LLM-as-a-Judge & Human Arena (Elo)"]
```

### Core Formulas
1. **Perplexity (PPL):** Exponentiated average negative log-likelihood over $T$ tokens:
   ```text
   PPL = exp( - (1/T) * sum_{t=1..T} log P(x_t | x_{<t}) ) = exp(CrossEntropyLoss)
   ```
   Lower PPL = model assigns higher probability to the test text.
2. **BLEU (Precision-oriented, Machine Translation):** Measures clipped $n$-gram precision with a brevity penalty.
3. **ROUGE-N / ROUGE-L (Recall-oriented, Summarisation):**
   ```text
   ROUGE-1 Recall = (overlapping unigrams) / (total unigrams in reference)
   ```
4. **`pass@k` (Code Generation):** Probability that at least 1 of $k$ generated samples passes all unit tests.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Perplexity (PPL)** | $\exp(\text{Cross-Entropy})$; effective branching factor (how many equally likely words the model is choosing between). |
| **BLEU / ROUGE** | $n$-gram lexical overlap metrics; BLEU emphasises precision (translation), ROUGE emphasises recall (summarisation). |
| **BERTScore** | Computes semantic similarity between candidate and reference tokens using contextual BERT embeddings instead of exact word matches. |
| **LLM-as-a-Judge** | Using a strong LLM (e.g., GPT-4/Claude) with a structured rubric to score or pairwise-compare model outputs. |
| **RAG Triad** | Three core RAG metrics: **Context Relevance** (retrieval), **Faithfulness / Groundedness** (no hallucination beyond context), and **Answer Relevance** (addresses user query). |
| **`pass@k`** | Functional correctness metric for code generation evaluated by running unit tests. |
| **Data Contamination** | When benchmark test questions appear in the LLM's pre-training data, inflating scores. |

---

## 6. Worked Example / Numerical

**1. Perplexity Calculation:**
Suppose a language model assigns probabilities $[0.5, 0.25, 0.5, 0.25]$ to a 4-token test sequence:
- Natural log probabilities ($\ln$): $\ln(0.5) \approx -0.6931$, $\ln(0.25) \approx -1.3863$.
- Average Negative Log-Likelihood (Cross-Entropy Loss):
  ```text
  CE = (0.6931 + 1.3863 + 0.6931 + 1.3863) / 4 = 4.1588 / 4 = 1.0397
  ```
- **Perplexity:**
  ```text
  PPL = exp(1.0397) = 2.828   (or geometrically: (1/0.5 * 1/0.25 * 1/0.5 * 1/0.25)^(1/4) = 8^(1/2) = 2.828)
  ```
Interpretation: On average, the model is as uncertain as choosing uniformly among $2.83$ tokens per step.

**2. ROUGE-1 Precision, Recall, F1:**
- Reference: `"the cat sat on the mat"` (6 unigrams).
- Candidate: `"the cat slept on the mat"` (6 unigrams).
- Overlapping unigrams: `{"the", "cat", "on", "the", "mat"}` = $5$ tokens.
- $\text{Precision} = 5/6 \approx 0.833$, $\text{Recall} = 5/6 \approx 0.833$, $\text{F1} = \mathbf{0.833}$.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Perplexity:** Fast, automatic, no human labels needed—but **cannot** compare models with different tokenisers/vocabularies directly, and low PPL doesn't guarantee factual accuracy or instruction following.
- **BLEU / ROUGE:** Cheap and deterministic—but blind to synonyms/paraphrasing and insensitive to factual contradictions (*"The drug cured the patient"* vs. *"The drug killed the patient"* shares almost all unigrams!).
- **LLM-as-a-Judge:** Scales cheaply and correlates well (~80%+) with human preference—but suffers from **position bias** (preferring Option A), **verbosity bias** (preferring longer answers), and **self-enhancement bias**.
- **Human Evaluation (Chatbot Arena / Elo):** Gold standard for open-ended quality—but slow, expensive, and hard to run in CI/CD.

---

## 8. Comparison Table

| Metric / Method | Needs Reference Text? | Captures Semantics? | Detects Hallucination? | Best Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **Perplexity** | No (raw text only) | No | No | Pre-training / quantisation sanity check |
| **BLEU / ROUGE** | Yes | No (exact $n$-grams) | No | Translation / extractive summarisation |
| **BERTScore** | Yes | Yes (embeddings) | Weak | Paraphrase-tolerant text similarity |
| **`pass@k` / Exact Match** | Unit tests / gold answer | Functional | Yes (code/math) | Code gen, math, structured JSON extraction |
| **LLM-as-a-Judge** | Optional (rubric) | Yes | Yes (with context) | CI/CD regression, RAG faithfulness, tone |
| **Human Eval (Elo)** | No | Yes | Yes | Final model release & safety auditing |

---

## 9. Real-World Usage

- **RAG Evaluation Frameworks (RAGAS, TruLens):** Measure **Retrieval** (`Context Precision@K`, `Context Recall`) separately from **Generation** (`Faithfulness` via NLI/LLM-judge claim verification, `Answer Relevance`).
- **CI/CD Guardrails for LLM Apps:** Running a golden dataset of 100–500 curated edge cases on every prompt/model change using deterministic schema checks (JSON/regex) + `pass@1` + LLM-as-a-Judge rubric scoring.
- **Quantisation Validation:** Checking Perplexity drift before and after 4-bit/8-bit quantisation (e.g., AWQ/GPTQ) to ensure weights didn't degrade.

---

## 10. Common Misconceptions

1. **"You can compare Perplexity directly between Llama 3 (128k vocab) and Mistral (32k vocab)."**
   - *Correction:* Different tokenisers split the same text into different numbers of tokens $T$ and have different vocabulary sizes, making raw per-token Perplexity incomparable across tokenisers! (Use **bits-per-byte** or **bits-per-character** instead.)
2. **"High ROUGE / BLEU means a good chatbot."**
   - *Correction:* Chatbots paraphrase heavily and can hallucinate with high $n$-gram overlap; BLEU/ROUGE correlate poorly with modern instruction-following quality.
3. **"LLM-as-a-Judge is unbiased."**
   - *Correction:* Judge LLMs exhibit **position bias**, **verbosity bias**, and **self-preference**; mitigate by swapping A/B order, using binary/rubric scales (1–5 with criteria), and calibrating against a small human-labelled set.

---

## 11. Quick Revision

- **Perplexity** $= \exp(\text{Cross-Entropy})$; measures next-token fluency, not factual truth, and cannot be compared across different tokenisers.
- **BLEU** (precision-focused, translation) and **ROUGE** (recall-focused, summarisation) measure exact $n$-gram overlap and miss semantics/negation.
- **Execution/Exact metrics** (`pass@k` for code, Exact Match for math/JSON) are gold-standard deterministic checks where available.
- **RAG Triad** separates retrieval quality (`Context Relevance/Recall`) from generation quality (`Faithfulness`, `Answer Relevance`).
- **LLM-as-a-Judge** scales rubric grading to CI/CD, provided you control for **position** and **verbosity bias**.
- **1-Minute Spoken Interview Answer:** *"Evaluating LLMs requires matching the metric to the task because open-ended text has many valid answers. At the model level, Perplexity measures next-token fluency, while deterministic benchmarks like HumanEval pass@k or GSM8K test code and math correctness. Classical lexical metrics like BLEU and ROUGE miss paraphrases and factual errors, so for open-ended generation and RAG we use the RAG Triad—separating retrieval recall from generation faithfulness—alongside rubric-based LLM-as-a-Judge in CI/CD, mitigating position and verbosity bias by swapping pairwise order and calibrating against human labels."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is Perplexity, and why can't you compare it across models with different tokenisers?</summary>

- **Concise Answer (2–5 sentences):** Perplexity is $\exp(\text{Cross-Entropy Loss})$, representing the effective number of equally likely choices the model faces at each token (lower is better). Because Cross-Entropy is averaged per *token*, two models with different tokenisers split the same sentence into different token counts $T$ and predict over different vocabulary sizes, making per-token Perplexity apples-to-oranges.
- **Go Deeper:** To compare across tokenisers fairly, normalise total negative log-likelihood by **UTF-8 bytes** or **characters** (**Bits Per Byte, BPB**).
- **Likely Follow-Up:** *Can a model with low Perplexity still hallucinate?* Yes—Perplexity only measures how predictable text is, not whether a specific fact is true.
- **Common Trap:** Reporting raw token-level PPL to compare GPT-4 vs. Llama 2 vs. Gemma.
</details>

<details>
<summary>2. [Basic] Compare BLEU and ROUGE. Why are they insufficient for modern LLM evaluation?</summary>

- **Concise Answer (2–5 sentences):** BLEU measures $n$-gram **precision** (used in machine translation), while ROUGE measures $n$-gram **recall** (used in summarisation). Both rely on exact surface-level word overlap against reference strings, so they penalise valid paraphrases with different synonyms and fail to catch subtle factual inversions (like dropping `"not"`).
- **Go Deeper:** **BERTScore** improves on both by matching tokens using contextual cosine similarity in embedding space rather than exact string equality.
- **Likely Follow-Up:** *What does the `L` in ROUGE-L stand for?* **Longest Common Subsequence**, which captures sentence-level word order without requiring consecutive $n$-grams.
- **Common Trap:** Using BLEU/ROUGE to evaluate creative writing or open-ended QA.
</details>

<details>
<summary>3. [Basic] How do you evaluate a RAG system separately for Retrieval vs. Generation?</summary>

- **Concise Answer (2–5 sentences):** You must evaluate Retrieval and Generation independently so you know which component failed. For **Retrieval**, measure `Context Recall@K` (did the true answer chunk appear in the top-$K$?) and `MRR / NDCG` (was it ranked near the top?). For **Generation**, measure **Faithfulness** (are all claims in the answer supported by the retrieved context, with zero hallucination?) and **Answer Relevance** (did it actually answer the user's question?).
- **Go Deeper:** If Retrieval Recall is 50%, upgrading from an 8B LLM to GPT-4 won't fix your RAG—you must fix chunking, embeddings, or hybrid search first!
- **Likely Follow-Up:** *How is Faithfulness typically automated?* Decompose the answer into atomic claims and use an NLI model or LLM-as-a-Judge to check if each claim is entailed by the retrieved chunks.
- **Common Trap:** Only measuring end-to-end answer accuracy and blindly blaming the LLM when retrieval actually failed.
</details>

<details>
<summary>4. [Intermediate] What are the known biases of LLM-as-a-Judge and how do you mitigate them?</summary>

- **Concise Answer (2–5 sentences):** LLM judges exhibit **position bias** (favouring whichever response appears first in pairwise comparison), **verbosity bias** (preferring longer, more formal answers even if fluffier), and **self-enhancement bias** (favouring outputs from the same model family). Mitigate them by running pairwise comparisons twice with swapped A/B order, using explicit binary/rubric criteria rather than vague 1–10 scores, and calibrating against a human-annotated golden set.
- **Go Deeper:** Asking the judge to output a brief **chain-of-thought critique before the score** significantly improves alignment with human raters.
- **Likely Follow-Up:** *Why are 1–5 rubrics with explicit anchor definitions better than 1–100 scales?* LLMs have poor calibration on fine-grained 1–100 numbers; discrete 1–3 or binary Pass/Fail criteria are far more reproducible.
- **Common Trap:** Using the exact same model to both generate answers and judge them without human calibration.
</details>

<details>
<summary>5. [Intermediate] What does `pass@k` mean in code generation benchmarks like HumanEval?</summary>

- **Concise Answer (2–5 sentences):** `pass@k` measures the probability that at least one out of $k$ independently generated code solutions passes all hidden unit tests. For example, `pass@1` tests whether the model gets it right on the first try, while `pass@10` tests whether it can solve the problem within 10 samples (useful when paired with automated test execution).
- **Go Deeper:** To avoid high variance when estimating `pass@k` directly, Chen et al. (Codex, 2021) sample $n \ge k$ completions, count $c$ passing ones, and compute the unbiased estimator $1 - \binom{n-c}{k}/\binom{n}{k}$.
- **Likely Follow-Up:** *Why is unit-test execution better than BLEU/CodeBLEU for code?* Two completely different algorithms (e.g., iterative vs. recursive) have low $n$-gram overlap yet are both 100% functionally correct.
- **Common Trap:** Computing `pass@10` by simply generating 10 samples once without using the unbiased estimator.
</details>

<details>
<summary>6. [Intermediate] What is Benchmark / Data Contamination and how do teams detect it?</summary>

- **Concise Answer (2–5 sentences):** Data contamination occurs when public test sets (e.g., MMLU, GSM8K) leak into an LLM's pre-training web crawl, allowing the model to memorise answers rather than reason. Teams mitigate and detect it via $n$-gram deduplication against training corpora, evaluating on **freshly released/private held-out benchmarks** (e.g., LiveBench, GSM-Symbolic with perturbed numbers), and checking if the model assigns abnormally low perplexity to exact benchmark phrasing.
- **Go Deeper:** In GSM-Symbolic (Mirzadeh et al., 2024), simply changing names and numbers in GSM8K problems revealed significant accuracy drops in models that had overfit to the static test set.
- **Likely Follow-Up:** *How does Chatbot Arena avoid contamination?* It uses live, unseen user prompts in blind pairwise A/B battles evaluated via Elo ratings.
- **Common Trap:** Treating a high static benchmark score as proof of production reliability on proprietary tasks.
</details>

<details>
<summary>7. [Advanced] How do you design an evaluation suite for a production LLM feature before launch?</summary>

- **Concise Answer (2–5 sentences):** Start with a **curated golden dataset** (100–500 real/representative inputs covering happy paths, edge cases, and adversarial prompts). Layer fast **deterministic checks** (valid JSON schema, regex/PII leaks, latency/token budgets) first, followed by **reference/execution checks** where ground truth exists, and **rubric-based LLM-as-a-Judge** (groundedness, tone, completeness) for open-ended quality. Gate CI/CD deployments on these automated evals and monitor live production with user feedback + sampled human audits.
- **Go Deeper:** Track **error taxonomies** (e.g., retrieval miss vs. hallucination vs. format error) so you know what to fix rather than staring at one aggregate score.
- **Likely Follow-Up:** *How do you handle non-determinism in CI evals?* Set `temperature = 0` during regression runs and run multiple seeds for stochastic metrics.
- **Common Trap:** Launching with "vibes-based" manual spot-checking of 5 prompts and no automated regression suite.
</details>

<details>
<summary>8. [Advanced] What is Chatbot Arena (LMSYS) and how does the Elo / Bradley-Terry rating system work?</summary>

- **Concise Answer (2–5 sentences):** Chatbot Arena crowdsources blind pairwise A/B comparisons: a user enters a prompt, sees responses from two anonymous models, and votes on which is better. Ratings are computed using the **Bradley-Terry model** (a statistical generalisation of chess Elo), where the probability that model $A$ beats model $B$ depends on the difference in their latent scores $R_A - R_B$.
- **Go Deeper:** Unlike sequential Elo (which depends on match order), Bradley-Terry fits all historical votes simultaneously via maximum likelihood, giving stable confidence intervals.
- **Likely Follow-Up:** *What are the limitations of crowdsourced Arena Elo?* Users tend to favour **confident, verbose, nicely formatted** responses even when subtle factual errors are present, and Arena prompts skew toward general chat rather than specialised enterprise domains.
- **Common Trap:** Assuming #1 on Chatbot Arena automatically means #1 for your domain-specific SQL, medical, or low-latency task.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A model achieves an average Cross-Entropy loss of $\ln(4) \approx 1.3863$ on a validation set. What is its Perplexity?
- **Solution:**
  - $\text{PPL} = \exp(1.3863) = \exp(\ln 4) = \mathbf{4.0}$.

**Problem 2:** Compute ROUGE-1 Precision, Recall, and F1 for:
- Reference: `"AI improves medical diagnosis"` (4 words)
- Candidate: `"AI greatly improves medical imaging diagnosis"` (6 words)
- **Solution:**
  - Matching unigrams: `{"AI", "improves", "medical", "diagnosis"}` $= 4$.
  - $\text{Precision} = 4 / 6 \approx \mathbf{0.667}$.
  - $\text{Recall} = 4 / 4 = \mathbf{1.000}$.
  - $\text{F1} = \frac{2 \times (4/6) \times 1}{(4/6) + 1} = \frac{8/6}{10/6} = \mathbf{0.800}$.

---

## 14. Further Reading
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (Zheng et al., 2023)](https://arxiv.org/abs/2306.05685)
- [RAGAS: Automated Evaluation of Retrieval Augmented Generation (Es et al., 2023)](https://arxiv.org/abs/2309.15217)
- [Evaluating Large Language Models Trained on Code — pass@k (Chen et al., 2021)](https://arxiv.org/abs/2107.03374)

---
**Navigation:** [Previous: LLM Basics](./02-llm-basics.md) | [Module Index](./README.md) | [Next: —](#)
