# Natural Language Processing (NLP) Basics

> **Summary:** NLP converts unstructured human text into numerical representations—evolving from sparse bag-of-words and TF-IDF counts to dense static embeddings and contextual Transformer representations—to solve classification, extraction, and generation tasks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Transformers & Attention Basics](../06-deep-learning-basics/05-transformers-and-attention-basics.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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

**Natural Language Processing (NLP)** is the branch of AI focused on enabling computers to parse, represent, understand, and generate human language. The core challenge is mapping discrete, variable-length text strings into fixed-dimensional or sequential numerical vectors that preserve syntactic and semantic meaning.

---

## 2. Why It Exists

1. **Computers Only Compute on Numbers:** Raw text cannot be multiplied by weight matrices; we need tokenisation and vectorisation.
2. **Polysemy & Context:** The word *"bank"* means different things in *"river bank"* vs. *"bank account"*. Representations evolved from frequency counts to context-aware embeddings to resolve ambiguity.
3. **Unstructured Enterprise Data:** Most real-world data (emails, tickets, contracts, medical notes, code) is unstructured text.

---

## 3. Intuition & Analogy

Think of representing a book to someone who cannot read words:
- **Bag of Words (BoW):** Give them an alphabetical tally sheet of how many times each word appears. They know the topic (*"goal," "referee"* $\to$ sports), but lose word order (*"dog bites man"* = *"man bites dog"*).
- **TF-IDF:** Highlight words that are frequent in *this* book but rare across the whole library (down-weighting *"the," "is"*).
- **Word2Vec (Static Embeddings):** Place every word on a 300D semantic map where *"king - man + woman $\approx$ queen"*. Every word gets one fixed pin on the map.
- **Contextual Embeddings (BERT / LLMs):** The pin moves dynamically depending on the sentence—*"apple"* sits near *"fruit"* in a recipe and near *"iPhone"* in a tech review.

---

## 4. How It Works

```mermaid
flowchart LR
    T["Raw Text"] --> P["Tokenisation & Normalisation"]
    P --> R{"Representation Era"}
    R -->|"Sparse"| S["BoW / TF-IDF / BM25"]
    R -->|"Dense Static"| W["Word2Vec / GloVe"]
    R -->|"Dense Contextual"| C["BERT / Transformer Embeddings"]
    S --> Task["Search, Classification, NER, QA, Generation"]
    W --> Task
    C --> Task
```

### Core Formulas
1. **TF-IDF (Term Frequency – Inverse Document Frequency):**
   ```text
   TF(t, d) = count(t in d) / total_terms(d)   (or raw count / log(1 + count))
   IDF(t, D) = log( N / df(t) )   (smoothed: log((1 + N) / (1 + df(t))) + 1)
   TF-IDF(t, d, D) = TF(t, d) * IDF(t, D)
   ```
2. **Cosine Similarity** between two vectors $u, v$:
   ```text
   cos(u, v) = (u . v) / (||u||_2 * ||v||_2)   in [-1, 1] (or [0, 1] for non-negative TF-IDF)
   ```

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Tokenisation** | Splitting text into units (words, characters, or subwords like BPE/WordPiece). |
| **Stemming vs. Lemmatisation** | Stemming chops suffixes crudely (*"studies" $\to$ "studi"*); Lemmatisation uses vocabulary/morphology to find the dictionary root (*"better" $\to$ "good"*). |
| **Bag of Words (BoW)** | Sparse vector of word counts; ignores grammar and word order (extended to $n$-grams to capture local order). |
| **TF-IDF / BM25** | Statistical weighting that boosts terms frequent in a document but rare across the corpus; BM25 adds length normalisation and TF saturation. |
| **Word2Vec (CBOW / Skip-gram)** | Learns static dense embeddings from local co-occurrence windows (*"you shall know a word by the company it keeps"*). |
| **NER / POS Tagging** | Token-level sequence labelling tasks: Named Entity Recognition (Person, Org, Loc) and Part-of-Speech tagging. |
| **Cosine Similarity** | Angle-based similarity metric invariant to vector magnitude/document length. |

---

## 6. Worked Example / Numerical

**1. TF-IDF Calculation:**
Corpus of $N = 100$ documents. Word *"neural"* appears in $df = 10$ documents; word *"the"* appears in $df = 100$ documents.
In Document $d$ (length $50$ words), *"neural"* appears $3$ times and *"the"* appears $5$ times.
Using $\text{IDF}(t) = \log_{10}(N / df(t))$:
- **For *"neural"*:**
  - $\text{TF} = 3 / 50 = 0.06$.
  - $\text{IDF} = \log_{10}(100 / 10) = \log_{10}(10) = 1.0$.
  - $\text{TF-IDF} = 0.06 \times 1.0 = \mathbf{0.06}$.
- **For *"the"*:**
  - $\text{TF} = 5 / 50 = 0.10$.
  - $\text{IDF} = \log_{10}(100 / 100) = \log_{10}(1) = 0.0$.
  - $\text{TF-IDF} = 0.10 \times 0.0 = \mathbf{0.00}$ (completely filtered out!).

**2. Cosine Similarity:**
Given $u = [1, 2, 0]$ and $v = [2, 4, 0]$:
- $u \cdot v = 1(2) + 2(4) + 0 = 10$.
- $\|u\|_2 = \sqrt{1^2 + 2^2} = \sqrt{5}$; $\|v\|_2 = \sqrt{2^2 + 4^2} = \sqrt{20} = 2\sqrt{5}$.
- $\cos(u, v) = \frac{10}{\sqrt{5} \cdot 2\sqrt{5}} = \frac{10}{10} = \mathbf{1.0}$ (identical direction despite $v$ being twice as long!).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **TF-IDF / BM25:**
  - *Pros:* Blazingly fast, zero GPU required, exact keyword/entity matching (e.g., error codes, SKUs, names), interpretable.
  - *Cons:* No semantic understanding (*"car"* and *"automobile"* have zero overlap); high-dimensional sparse vectors.
- **Word2Vec / GloVe:**
  - *Pros:* Compact dense vectors (100–300 dims), captures analogies and synonyms.
  - *Cons:* Static (cannot distinguish *"river bank"* vs. *"bank loan"*); out-of-vocabulary (OOV) failure on unseen words (partially fixed by FastText character $n$-grams).
- **Transformer / Contextual Embeddings:**
  - *Pros:* Resolves polysemy via full sentence context; handles OOV via subword tokenisation; SOTA accuracy.
  - *Cons:* Higher latency and GPU cost (though fast bi-encoders make dense retrieval practical at scale).

---

## 8. Comparison Table

| Method | Vector Type | Handles Word Order? | Handles Polysemy? | OOV Handling | Best Modern Use |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **BoW / TF-IDF / BM25** | Sparse ($V \sim 50\text{k}$) | $n$-grams only | No | Ignored | Lexical search (Elasticsearch), fast baselines |
| **Word2Vec / GloVe** | Dense static ($300$d) | No | No | Fails (FastText: subwords) | Lightweight recsys / non-contextual features |
| **BERT / Sentence-Transformers** | Dense contextual ($768$d) | Yes | Yes | Subwords (WordPiece/BPE) | Semantic search, RAG retrieval, classification |

---

## 9. Real-World Usage

- **Hybrid Search (RAG):** Combining **BM25** (exact keyword/ID match) + **Dense Embeddings** (semantic meaning) via Reciprocal Rank Fusion (RRF) outperforms either alone.
- **Fast Text Classification:** `TF-IDF + LogisticRegression` remains a tough-to-beat, sub-millisecond baseline for spam filtering, ticket routing, and sentiment analysis before reaching for an LLM.
- **Information Extraction:** Fine-tuned BERT/RoBERTa models for PII redaction (NER) and intent classification in production pipelines where LLM API calls are too slow/expensive.

---

## 10. Common Misconceptions

1. **"You always need an LLM or BERT for text classification."**
   - *Correction:* On clear topic/spam/intent datasets with thousands of labels, `TF-IDF + Linear/Logistic Regression` often achieves 90%+ of BERT's accuracy at $1000\times$ lower latency and cost.
2. **"Cosine similarity and Euclidean distance give completely different rankings on normalised vectors."**
   - *Correction:* When vectors are L2-normalised ($\|u\|_2 = \|v\|_2 = 1$), $\|u - v\|_2^2 = 2 - 2\cos(u, v)$, so Euclidean distance and Cosine similarity produce the **exact same** ranking!
3. **"Stopword removal is always good."**
   - *Correction:* Removing stopwords (*"not," "no," "to"*) destroys sentiment (*"not good"* $\to$ *"good"*) and hurts Transformer models that rely on grammatical structure.

---

## 11. Quick Revision

- **NLP pipeline:** Raw text $\to$ Tokenisation $\to$ Numerical representation $\to$ Model.
- **TF-IDF** boosts terms frequent in a document and rare across the corpus; **BM25** improves it with length normalisation and saturation.
- **Word2Vec** learns static dense vectors from local context (CBOW / Skip-gram), but assigns one vector per word regardless of context.
- **Contextual embeddings** (BERT/Transformers) dynamically represent words based on surrounding context and use subwords to avoid OOV issues.
- **Cosine similarity** measures angle (direction) rather than length, making it ideal for comparing documents/embeddings.
- **1-Minute Spoken Interview Answer:** *"NLP bridges human text and numerical ML models. Classical approaches like Bag-of-Words and TF-IDF build sparse frequency vectors—they are fast and still great for exact keyword search via BM25 and simple classification baselines, but they miss synonyms and context. Static embeddings like Word2Vec capture semantic similarity in dense vectors, yet assign one fixed vector per word regardless of meaning. Modern Transformer embeddings use subword tokenisation and self-attention to produce context-aware vectors that resolve polysemy, and in production we often combine BM25 and dense embeddings in hybrid search."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is TF-IDF and why is it better than raw word counts?</summary>

- **Concise Answer (2–5 sentences):** Raw word counts (Bag of Words) give huge weights to common filler words like *"the," "and," "is"* that appear everywhere and carry little topic signal. TF-IDF multiplies Term Frequency (how often a word appears in a document) by Inverse Document Frequency ($\log(N / df)$), which down-weights ubiquitous words and highlights distinctive, informative words.
- **Go Deeper:** In search engines, **BM25** refines TF-IDF by adding diminishing returns (saturation) to term frequency and normalising for document length.
- **Likely Follow-Up:** *What is the IDF of a word that appears in every document?* $\log(N/N) = 0$.
- **Common Trap:** Forgetting that TF-IDF still ignores word order and cannot match synonyms like *"doctor"* and *"physician"*.
</details>

<details>
<summary>2. [Basic] Explain the difference between Stemming and Lemmatisation.</summary>

- **Concise Answer (2–5 sentences):** Both reduce words to a base form, but **stemming** uses crude heuristic suffix-stripping rules (e.g., Porter Stemmer turns *"studies"* into *"studi"*), which is fast but can produce non-words. **Lemmatisation** uses a dictionary and morphological/POS analysis to return a valid base word or lemma (e.g., *"better"* $\to$ *"good"*, *"running"* $\to$ *"run"*).
- **Go Deeper:** Modern subword tokenisers (BPE/WordPiece) in Transformers largely replace manual stemming/lemmatisation.
- **Likely Follow-Up:** *When would you still use lemmatisation?* In classical keyword search indexing or topic modelling (LDA) to group inflections cleanly.
- **Common Trap:** Applying stemming/lemmatisation before feeding text into a pre-trained BERT/LLM—pre-trained models expect natural, unstemmed text!
</details>

<details>
<summary>3. [Basic] Why do we use Cosine Similarity instead of Euclidean Distance for text/embeddings?</summary>

- **Concise Answer (2–5 sentences):** Euclidean distance is sensitive to vector magnitude: two documents about the exact same topic—one 100 words long and one 1,000 words long—would have a large Euclidean distance in TF-IDF space simply due to length. Cosine similarity measures the **angle** between vectors, ignoring magnitude and focusing purely on directional/topical alignment.
- **Go Deeper:** If all embeddings are L2-normalised to unit length first, Euclidean distance and Cosine similarity are monotonically equivalent.
- **Likely Follow-Up:** *What range does Cosine similarity take?* $[-1, 1]$ in general; $[0, 1]$ for non-negative TF-IDF vectors.
- **Common Trap:** Thinking dot product and cosine similarity are identical—dot product equals cosine similarity *only* when vectors are L2-normalised.
</details>

<details>
<summary>4. [Intermediate] Compare Word2Vec (CBOW vs. Skip-gram) and explain its limitations.</summary>

- **Concise Answer (2–5 sentences):** Word2Vec learns dense embeddings by predicting words from local context windows: **CBOW** predicts a target word from its surrounding context words (faster, better for frequent words), while **Skip-gram** predicts surrounding context words from a target word (better for rare words). Its main limitations are **static embeddings** (one vector per word, failing on polysemy like *"bank"*) and **OOV failure** on unseen words.
- **Go Deeper:** Word2Vec uses **Negative Sampling** instead of a full vocabulary Softmax to make training over millions of words tractable.
- **Likely Follow-Up:** *How does FastText improve on Word2Vec?* FastText represents each word as a bag of character $n$-grams, allowing it to synthesise embeddings for unseen/misspelled words.
- **Common Trap:** Thinking Word2Vec considers global document-wide co-occurrence directly (GloVe does via matrix factorisation; Word2Vec uses sliding local windows).
</details>

<details>
<summary>5. [Intermediate] Why are subword tokenisers (BPE, WordPiece) used instead of word-level or character-level tokenisation?</summary>

- **Concise Answer (2–5 sentences):** Word-level tokenisation suffers from huge vocabularies (100k+ words) and fails completely on rare/new words (`<UNK>`). Character-level tokenisation avoids `<UNK>` but makes sequences $5\text{--}10\times$ longer, blowing up Transformer $O(T^2)$ attention cost. **Subword tokenisation** keeps common words intact while splitting rare words into frequent meaningful pieces (e.g., `"unhappiness" -> ["un", "happiness"]`), balancing vocabulary size (~32k–100k) with zero OOVs.
- **Go Deeper:** BPE (Byte-Pair Encoding) merges the most frequent adjacent byte/character pairs iteratively; WordPiece (BERT) merges pairs that maximise corpus likelihood.
- **Likely Follow-Up:** *Why do LLMs sometimes struggle with character-level tasks like counting letters in `"strawberry"`?* Because the model sees `"straw"` and `"berry"` as opaque token IDs, not individual characters!
- **Common Trap:** Assuming 1 word = 1 token (in English, 1 word averages ~1.3 tokens; in code or non-Latin scripts, it can be 2–4+ tokens per word).
</details>

<details>
<summary>6. [Intermediate] Explain the difference between Bi-Encoders and Cross-Encoders in semantic search.</summary>

- **Concise Answer (2–5 sentences):** A **Bi-Encoder** embeds the query and document *independently* into fixed vectors and scores them via cosine similarity—this allows pre-computing document embeddings offline and searching millions of docs in milliseconds via vector DBs (FAISS/HNSW). A **Cross-Encoder** concatenates `[CLS] query [SEP] doc` and runs full cross-attention between every query and document token, giving much higher accuracy but requiring $O(N)$ forward passes at query time.
- **Go Deeper:** Standard production retrieval uses a two-stage pipeline: **Bi-Encoder (or Hybrid BM25+Bi-Encoder)** retrieves top-100 candidates fast, then a **Cross-Encoder Reranker** re-scores the top-100 down to top-5.
- **Likely Follow-Up:** *Why can't you index Cross-Encoder vectors in a vector database?* Because a Cross-Encoder doesn't produce separate query and document vectors—it outputs a single joint relevance score.
- **Common Trap:** Using a Bi-Encoder alone when fine-grained token-level matching is needed, or trying to run a Cross-Encoder over 1 million documents per query.
</details>

<details>
<summary>7. [Advanced] How does Contrastive Learning (e.g., InfoNCE) train dense text embedding models?</summary>

- **Concise Answer (2–5 sentences):** Dense embedding models (like E5, BGE, OpenAI embeddings) are trained on `(query, positive_doc)` pairs alongside in-batch and hard negatives. Using the **InfoNCE** contrastive loss, the model maximises cosine similarity between the query and its positive passage while minimising similarity to all negative passages in the batch via a temperature-scaled Softmax.
- **Go Deeper:** **Hard negatives** (passages that share keywords with the query via BM25 but don't actually answer it) are critical for teaching the embedder semantic precision.
- **Likely Follow-Up:** *Why do embedding models often fail on negation (e.g., "not good" vs "good")?* Contrastive pre-training relies heavily on topic/entity overlap unless explicitly trained with hard-negative NLI/contradiction pairs.
- **Common Trap:** Using raw `[CLS]` or averaged token vectors from un-tuned BERT for cosine similarity—raw BERT embeddings suffer from **anisotropy** and perform worse than GloVe until fine-tuned with contrastive loss (Sentence-BERT).
</details>

<details>
<summary>8. [Advanced] What is BM25 and why is it still paired with dense embeddings in modern RAG?</summary>

- **Concise Answer (2–5 sentences):** BM25 is a probabilistic lexical ranking function that improves TF-IDF with **term-frequency saturation** (the 10th occurrence of a word adds much less than the 1st) and **document length normalisation**. Even the best dense embedders struggle with exact rare identifiers (part numbers, UUIDs, acronyms, names), where BM25 excels. Combining both in **Hybrid Search** captures both semantic intent and exact lexical precision.
- **Go Deeper:** Results from BM25 and dense search have incompatible score scales, so they are typically merged using **Reciprocal Rank Fusion (RRF)**: $\text{score}(d) = \sum \frac{1}{k + \text{rank}_i(d)}$.
- **Likely Follow-Up:** *What happens if a user searches for an exact error code `ERR_504_TIMEOUT` in a pure dense vector DB?* Dense embedders often map unseen error codes to generic "error" vectors and miss the exact match, whereas BM25 finds it immediately.
- **Common Trap:** Assuming dense vector search strictly dominates keyword search on every query type.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** In a corpus of $N = 1000$ documents, *"python"* appears in $50$ docs and *"code"* appears in $200$ docs. In a 100-word document, *"python"* appears $4$ times and *"code"* appears $4$ times. Compute their TF-IDF scores using $\text{TF} = \text{count}/\text{len}$ and $\text{IDF} = \log_{10}(N/df)$.
- **Solution:**
  - $\text{TF} = 4 / 100 = 0.04$ for both.
  - *"python"*: $\text{IDF} = \log_{10}(1000/50) = \log_{10}(20) \approx 1.301 \implies \text{TF-IDF} = 0.04 \times 1.301 \approx \mathbf{0.0520}$.
  - *"code"*: $\text{IDF} = \log_{10}(1000/200) = \log_{10}(5) \approx 0.699 \implies \text{TF-IDF} = 0.04 \times 0.699 \approx \mathbf{0.0280}$.

**Problem 2:** Compute the cosine similarity between $a = [1, 0, 1]$ and $b = [0, 1, 1]$.
- **Solution:**
  - $a \cdot b = 0 + 0 + 1 = 1$.
  - $\|a\|_2 = \sqrt{2}$, $\|b\|_2 = \sqrt{2}$.
  - $\cos(a, b) = 1 / (\sqrt{2} \cdot \sqrt{2}) = \mathbf{0.5}$ ($60^\circ$ angle).

---

## 14. Further Reading
- [Speech and Language Processing (Jurafsky & Martin)](https://web.stanford.edu/~jurafsky/slp3/)
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)
- [Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks (Reimers & Gurevych, 2019)](https://arxiv.org/abs/1908.10084)

---
**Navigation:** [Previous: —](#) | [Module Index](./README.md) | [Next: Computer Vision Basics](./01-computer-vision-basics.md)
