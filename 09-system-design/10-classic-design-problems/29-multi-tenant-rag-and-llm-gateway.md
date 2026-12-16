# Multi-Tenant RAG & LLM Gateway (Classic System Design Problem)

> Design a production multi-tenant Retrieval-Augmented Generation (RAG) and LLM Gateway platform supporting strict tenant data isolation, hybrid vector+keyword retrieval, token-aware rate limiting, semantic caching, and multi-provider failover under 10x–100x burst traffic.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [LLM Serving & RAG](../../05-ai/ai-in-applications/README.md), [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Document Ingestion Pipeline:** Upload PDFs/docs per tenant, parse, chunk, embed, and index into a vector + keyword store with document-level ACLs.
- **Multi-Tenant Hybrid Retrieval:** Retrieve top-$K$ chunks using **Dense Vector + BM25 Lexical Search** fused via Reciprocal Rank Fusion (RRF), strictly scoped to `tenant_id` and user ACLs, followed by optional cross-encoder reranking.
- **LLM Gateway:** Unified OpenAI-compatible proxy supporting streaming SSE responses, **TPM (Tokens/Min) & RPM rate limiting**, semantic caching, prompt-injection/PII guardrails, and automatic fallback across LLM providers/regions.

### Non-Functional Requirements
- **TTFT (Time-To-First-Token):** p95 `< 800 ms` (retrieval `< 120 ms` + hosted LLM TTFT `250–1000 ms`, per `SD_FACTS.md`).
- **Tenant Isolation:** Zero cross-tenant data leakage (strict query-time ACL + shard/collection isolation for enterprise tenants).
- **Availability:** `99.95%` gateway availability even if a single upstream LLM provider has an outage or `429` storm.

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Tenants & Corpus:** 10,000 tenants, 500M total document chunks, 1,536-dim embeddings.
- **Gateway Traffic:** 100M LLM requests/day, Peak Factor 5x.
- **Token Budget:** Average 2,000 tokens/request (1,500 input context + 500 output).

### Worked Math
- **Vector Memory Footprint (500M chunks $\times$ 1,536 dims):**
  - Raw `float32` (`4 B`): $500 \times 10^6 \times 1{,}536 \times 4\text{ B} = 3.07\text{ TB}$ RAM!
  - **Scalar Quantized `int8` (`1 B`):** $768.0\text{ GB}$ RAM (4x savings with `< 1%` recall loss when rescored).
  - **HNSW Graph Overhead** (`M=16` $\approx 32$ links $\times 4\text{ B} = 128\text{ B/vec}$): $500 \times 10^6 \times 128\text{ B} = 64.0\text{ GB}$ RAM.
  - Total `int8` + HNSW in RAM $\approx 832\text{ GB}$ (easily fits across ~10–12 `128 GB` vector nodes with replication).
- **LLM Gateway QPS & Token Throughput:**
  - Avg QPS: $\frac{100 \times 10^6}{86{,}400} \approx 1{,}157\text{ req/s}$.
  - Peak QPS (5x): $\approx 5{,}787\text{ req/s}$ (**10x:** `57.9k/s`, **100x:** `578.7k/s`).
  - Peak Token Rate: $5{,}787\text{ req/s} \times 2{,}000\text{ tokens} \approx 11{,}574{,}074\text{ tokens/s}$ ($\approx 694\text{M TPM}$!).

---

## 3. API Design

```text
# Document Ingestion (Async)
POST /v1/tenants/{tenant_id}/documents
Body: { "doc_url": "s3://...", "acl_groups": ["eng", "finance"] }
Response: 202 Accepted { "job_id": "ing_442" }

# RAG + LLM Chat Completion (SSE Streaming)
POST /v1/chat/completions
Headers: Authorization: Bearer <tenant_api_key>
Body: { "model": "gpt-4o-or-fallback", "rag_namespace": "kb_prod", "stream": true, "messages": [...] }
Response: text/event-stream (chunked SSE tokens + citations)
```

---

## 4. Data Model & Storage Choices

| Component | Storage / Tech Choice | Why |
| :--- | :--- | :--- |
| **Chunk Text & Metadata** | PostgreSQL 18 / S3 | Store raw text & ACL metadata outside vector RAM to keep HNSW lean. |
| **Vector + BM25 Index** | Qdrant / Milvus / OpenSearch (Hybrid) | Native `tenant_id` payload filtering, `int8` quantization, and sparse+dense hybrid search. |
| **Semantic Cache & Rate Limits** | Redis 8 (Vector Sets + Lua Token Bucket) | Sub-ms semantic similarity cache (`cosine > 0.96`) + atomic TPM/RPM token buckets. |
| **Ingestion Queue** | Apache Kafka 4.0 | Decouples heavy PDF OCR/chunking/embedding from live query traffic. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Tenant App / User"] -->|"1. Chat Req"| GW["LLM Gateway (Auth + PII + TPM Limit)"]
    GW -->|"2. Semantic Cache Check"| SC["Redis 8 (Vector Cache)"]
    SC -->|"Cache Hit (< 5ms)"| U
    GW -->|"3. Hybrid Search + ACL"| VDB["Vector + BM25 Store (int8 HNSW)"]
    VDB -->|"Top-50 Chunks"| RR["Reranker (Top-5)"]
    RR -->|"4. Augmented Prompt"| ROUTER["Model Router + Circuit Breaker"]
    ROUTER -->|"Primary"| LLM1["LLM Provider A / vLLM"]
    ROUTER -->|"Fallback on 429/5xx"| LLM2["LLM Provider B / Small Model"]
    LLM1 -->|"5. SSE Token Stream"| GW --> U
```

**Legend:**
- **Dual-Stage Rate Limiting:** Gateway checks **estimated input + max_tokens** against the tenant's **TPM bucket** *before* calling the LLM, then reconciles actual `usage.total_tokens` from the response stream.
- **Model Router:** Tracks per-provider TTFT, error rate, and remaining `x-ratelimit-remaining-tokens` headers to fail over seamlessly.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Multi-Tenant Vector Isolation (Pre-Filtering vs. Per-Tenant Indexes)
- **Shared Index + Post-Filtering (Broken):** Searching global top-10 and *then* filtering `WHERE tenant_id = 't_9'` often returns **0 results** if Tenant 9 is small!
- **Shared Index + HNSW Pre-Filtering (Good for 9,900 SMB Tenants):** Evaluate `tenant_id` + `acl_groups` bitmask *during* HNSW graph traversal (supported natively in Qdrant/Milvus/pgvector). Avoids creating 10,000 tiny indexes.
- **Dedicated Shards/Collections (Required for Top-100 Enterprise Tenants):** Enterprise tenants with 10M+ chunks get dedicated collections/shards for physical isolation, custom retention, and zero noisy-neighbor search latency.

### 6.2 Token-Bucket TPM Rate Limiting (Not Just RPM!)
A 100-token prompt costs 100x less GPU/quota than a 10,000-token RAG prompt.
- **Pre-Check + Post-Reconcile:** Estimate `prompt_tokens ≈ len(text)/4` + `reserved_output = 500`. Deduct from Redis Lua Token Bucket (`TPM`). When the SSE stream finishes, refund `(reserved - actual)` tokens!

### 6.3 Semantic Caching & Cache Poisoning Prevention
- Embed the user query and check Redis 8 Vector Sets for `cosine_similarity >= 0.96` **strictly scoped by `(tenant_id, acl_hash, model_version)`**.
- Never share semantic cache entries across tenants or different ACL groups (otherwise User B could receive User A's confidential HR answer!).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (5.8k req/s, 832 GB vectors):** 12 vector nodes (`int8` + disk-backed `float32` rescore), Redis 8 cluster for semantic cache/TPM, multi-provider LLM routing.
- **10x (58k req/s):**
  - **Prompt Compression & Context Pruning:** Rerank top-50 chunks down to top-5 (`1,500 -> 600` tokens), cutting LLM token cost and GPU TTFT by >50%.
  - **Tiered Vector Storage:** Keep hot tenants' HNSW graphs in RAM, warm/cold tenants on NVMe (`mmap` / DiskANN), reducing RAM cost by 5x.
- **100x (580k req/s):** **Small-Model Routing (Cascading):** Route simple/FAQ queries (`80%` of traffic) to a fast, cheap distilled model (`8B` hosted on dedicated vLLM/SGLang with prefix caching) and reserve frontier `70B+/hosted` models for complex reasoning.
- **Multi-Region:** Geo-route tenants to regional gateways (GDPR/data residency); each region hosts its own vector shards and local LLM inference endpoints.

---

## 8. Bottlenecks & Hot Spots

1. **Upstream LLM Provider `429` Limits:** Even if your gateway scales to 100k QPS, an external API caps you at 10M TPM. **Fix:** Multi-region/multi-provider account pooling + self-hosted vLLM/SGLang overflow pool.
2. **Mega-Tenant Re-Indexing Storm:** An enterprise tenant re-uploads 5M documents, saturating the embedding GPU cluster and HNSW write locks. **Fix:** Separate **Ingest/Embedding Worker Queues** with per-tenant fair scheduling (Weighted Fair Queuing) and throttle background HNSW compaction.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x–100x Traffic Burst:**
  1. **Semantic Cache** absorbs repeated viral/support questions in `< 5 ms` with zero LLM cost.
  2. **Model Downgrade Ladder:** When primary frontier models hit `429` or queue depth > threshold, automatically degrade to **faster/smaller fallback models** (`gpt-4o -> gpt-4o-mini / local 8B`), or reduce RAG `top_k` (`10 -> 3` chunks) to cut TPM usage by 60%.
  3. **Priority Queuing & Shedding:** Prioritize interactive user chat over background batch summarization jobs; return `429 Retry-After` with jitter for free-tier burst abuse.
- **Long-Lived SSE Connection Exhaustion:** At 100k concurrent streaming responses, Envoy/Go gateways hold 100k open sockets. Use non-blocking `epoll` async proxies with strict idle-stream timeouts (`30s` between tokens).

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Upstream LLM Provider Outage** | All requests to Provider A | `5xx`/`429` rate > 20% | Circuit breaker trips in `< 5s`; Model Router fails over to Provider B or self-hosted vLLM. |
| **Vector DB Shard Slow/Down** | Retrieval fails for subset | Search p99 > 300ms | Degrade to BM25-only lexical search or skip RAG context (`best-effort` LLM answer with disclaimer). |
| **Semantic Cache (Redis) Down** | Higher LLM cost/latency | Connection timeout (`5ms`) | Fail-open: bypass semantic cache and proceed directly to Vector DB + LLM. |

---

## 11. Consistency & Correctness Choices

- **Document Updates & Deletions:** Near-real-time eventual consistency (`5–30s` ingestion lag). **Critical:** When a document is deleted or ACLs are revoked, immediately `DELETE` its chunks by `doc_id` and **invalidate the tenant's semantic cache** so deleted secrets aren't served from cache!

---

## 12. Security & Abuse Prevention

- **Prompt Injection & Data Exfiltration:** Validate retrieved chunks with lightweight classifiers; enforce **system-prompt separation** and never let retrieved text invoke privileged tools without explicit user confirmation.
- **PII Redaction:** Run fast NER/regex PII scrubbing (`SSN`, credit cards, API keys) at the gateway *before* sending prompts to external LLM APIs and before logging telemetry.
- **Strict ACL Enforcement:** Always intersect retrieved chunks with the authenticated user's `acl_groups` *inside* the retrieval query—never rely on the LLM prompt to "ignore unauthorized docs."

---

## 13. Observability & SLOs

- **SLOs:** Gateway availability `99.95%`, Retrieval p95 `< 120 ms`, End-to-end TTFT p95 `< 800 ms`.
- **Key Metrics:** TTFT & Inter-Token Latency (ITL) per provider, semantic cache hit rate, TPM/RPM utilization, retrieval Recall@K / MRR, hallucination/groundedness eval scores.

---

## 14. Cost & Efficiency

- **Biggest Cost:** LLM inference tokens (`$`) + Vector RAM (`3 TB` raw `float32`).
- **Optimizations:**
  1. **`int8` / Binary Quantization + DiskANN** cuts vector RAM by 4x–8x.
  2. **Semantic Caching + Prefix Caching** (caching shared system/RAG prefixes in vLLM/hosted APIs) cuts token spend by 30–60%.
  3. **Small-Model Cascading** routes 70–80% of simple queries to 10x cheaper models.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Tenant Isolation** | Hybrid (Pre-filter for SMB + Dedicated for Enterprise) | 10,000 separate vector DBs | Avoids operational sprawl & idle RAM waste vs. careful payload-filter testing. |
| **Vector Precision** | `int8` in RAM + `float32` rescore | Full `float32` in RAM | 4x RAM savings (~2.3 TB saved) vs. negligible `< 1%` recall delta. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle streaming (`stream=true`) when the upstream LLM fails halfway through generating a response?</summary>

Once HTTP `200` + SSE headers are sent, you cannot return a `502` or seamlessly switch models mid-sentence (different tokenizers/context). Emit a structured SSE error event (`event: error`, `retryable: true`) and close the stream cleanly, allowing the client SDK to retry the full turn on a fallback provider.

</details>

<details>
<summary>2. Why does "Post-Filtering" break multi-tenant RAG?</summary>

If Tenant A has 50 documents out of 500M global chunks, a global HNSW `top_k=20` search will almost certainly return 20 chunks belonging to *other* larger tenants, and post-filtering `tenant_id == A` leaves **0 results**. Pre-filtering (or per-tenant HNSW subgraphs) guarantees `top_k` results *within* Tenant A's corpus.

</details>

<details>
<summary>3. How do you prevent a user from bypassing rate limits by opening 100 concurrent streaming requests?</summary>

Combine **RPM + TPM + Max-Concurrent-Streams** per `tenant_id` in Redis (increment active stream counter on open, decrement on `finally`/close with a 120s safety TTL). Reject excess concurrent streams immediately with `429`.

</details>

<details>
<summary>4. What happens if an LLM provider's response is cached in the Semantic Cache, and then a user's document ACLs are tightened?</summary>

Include `acl_groups_hash` (sorted hash of the user's current roles) in the semantic cache key/filter, and maintain a per-tenant `acl_epoch` counter incremented whenever permissions or documents change—instantly invalidating stale cached answers.

</details>

<details>
<summary>5. How do you evaluate whether a change to chunk size or embedding model actually improved RAG quality?</summary>

Maintain a **Golden Evaluation Dataset** (curated `(query, expected_doc_ids, reference_answer)` pairs per domain) and run automated CI/CD evals measuring **Retrieval Recall@10** and **LLM-as-a-Judge Faithfulness / Answer Relevance** before promoting index/prompt changes.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Embed PDFs into Pinecone/pgvector, send the top-5 chunks to OpenAI, and return the response."* (Ignores multi-tenant pre-filtering/ACLs, `3 TB` float32 RAM cost, TPM vs. RPM rate limiting, semantic cache poisoning, and `429` failover.)
- **Strong Answer:** Calculates **3.07 TB `float32` vs 768 GB `int8` + 64 GB HNSW**, designs **hybrid pre-filtered HNSW + BM25 RRF + reranking**, implements **TPM token-bucket pre-check + post-reconcile**, **ACL-scoped semantic caching**, and **model-downgrade + provider failover** under 10x–100x spikes.

---

## 18. Further Reading
- [LLM Serving & RAG Architecture Notes](../../05-ai/ai-in-applications/README.md)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Distributed Cache Service](./28-distributed-cache-service.md) | [Module Index](./README.md) | [Next: Technology Deep Dives](../11-technology-deep-dives/README.md)
