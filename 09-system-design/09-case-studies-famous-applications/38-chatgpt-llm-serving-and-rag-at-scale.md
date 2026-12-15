# ChatGPT: LLM Serving and RAG at Scale (Real-World Case Study)

> How large-scale LLM inference platforms manage massive KV-cache memory, separate compute-bound prefill from memory-bandwidth-bound decode, stream tokens via SSE, and retrieve grounded context from billion-scale RAG vector stores under viral load.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [AI in Applications](../../05-ai/ai-in-applications/README.md), [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
| **Time to Read** | 35–45 minutes |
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
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Streaming Conversational Inference:** Accept multi-turn prompts (up to 128K+ context tokens) and stream generated tokens over Server-Sent Events (SSE) in real time.
2. **Retrieval-Augmented Generation (RAG):** Embed user queries, search private/web vector + keyword indexes, re-rank chunks, and inject grounded context before generation.
3. **Conversation History & Attachments:** Persist multi-turn threads, tool-call outputs, and uploaded documents reliably.
4. **Tiered Routing & Safety:** Route requests to appropriate model tiers (e.g., fast/small vs. flagship reasoning) and enforce real-time safety/moderation guardrails.

### Non-Functional Requirements
- **TTFT (Time to First Token):** `p95 < 500–1000 ms` (hosted); **TPOT (Time Per Output Token):** `15–25 ms` (~40–65 tokens/sec, faster than human reading speed).
- **Availability:** `99.95%` (graceful model fallback / rate limiting over silent hangs).
- **Scale Target (Illustrative):** 100M DAU, 1B prompts/day (avg 500 input + 400 output tokens), 10B RAG chunks.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`. For foundational LLM/RAG patterns, see [AI in Applications](../../05-ai/ai-in-applications/README.md).

### Assumptions
- **DAU:** 100M users/day, 10 prompts/day = `1B` prompts/day
- **Tokens:** 500 avg input tokens + 400 avg output tokens per prompt
- **Reference Model (Illustrative 70B Dense, GQA-8):** 80 layers, 8 KV heads, `head_dim=128`, `fp16` (`2 B`)
- **RAG Corpus:** 10B document chunks, `1536`-dim embeddings

### QPS, Throughput & Memory
| Metric | Average | 3x Daily Peak | 10x Spike | 100x Viral Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Prompt QPS** | `11,574` | `34,722` | `115,741` | `1,157,407` |
| **Output Tokens/sec** | `4,629,630` | `13,888,889` | `46,296,296` | `462,962,963` |

- **KV-Cache Memory Math:**
  $$\text{KV per token} = 2\text{ (K+V)} \times 80\text{ layers} \times 8\text{ KV heads} \times 128\text{ dim} \times 2\text{ B} = \mathbf{320\text{ KB/token}}$$
  For a `4,096`-token conversation: $4,096 \times 320\text{ KB} = \mathbf{1.25\text{ GB}}$ VRAM *per concurrent request*! On an `8x H100 (640 GB VRAM)` node (`~140 GB` weights -> `~500 GB` KV budget), max concurrency is ~400 requests—making **PagedAttention** and **prefix caching** mandatory.
- **RAG Vector Index:** $10^{10} \text{ chunks} \times 1536 \times 4\text{ B (fp32)} = \mathbf{55.88\text{ TB}}$ (`13.97 TB` with `int8` scalar quantization).

---

## 3. API Design

```http
POST /v1/chat/completions
  Headers: Authorization: Bearer <jwt>, Idempotency-Key: <uuid>
  Body: { "conversation_id": "c_81", "messages": [...], "stream": true, "use_rag": true }
  -> 200 OK (Content-Type: text/event-stream)
     data: {"delta": "Here", "token_idx": 1}
     data: {"delta": " is", "token_idx": 2}
     data: [DONE]
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Partitioning | Why |
| :--- | :--- | :--- | :--- |
| **Conversations & Messages** | Sharded PostgreSQL / Cassandra | `user_id`, `conversation_id` | Fast append + paginated thread history. |
| **KV-Cache (GPU + Offload)** | GPU HBM + Host DRAM / NVMe | `(prefix_hash, block_id)` | Paged virtual memory blocks enable zero-copy system-prompt sharing. |
| **Semantic & Prefix Cache** | Redis / Valkey (Vector + Hash) | `embedding` / `prompt_prefix_hash` | Short-circuits identical/near-identical queries (`< 10 ms` vs `500 ms` GPU). |
| **RAG Hybrid Index** | Sharded Vector DB + BM25 (e.g., Qdrant/Milvus/ES) | `tenant_id` / `namespace` | Combines dense ANN + sparse BM25 lexical match + metadata ACL filters. |
| **Usage & Billing Ledger** | Kafka -> ClickHouse / Postgres | `user_id` | Accurate async token accounting and rate-limit enforcement. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Client (SSE)"] --> GW["API Gateway + Token Limiter"]
    GW -->|"1. Check Cache"| SC["Semantic / Safety Filter"]
    SC -->|"2. Retrieve Context"| RAG["Hybrid RAG (Vector + BM25)"]
    SC -->|"3. Route by Prefix"| RT["KV-Aware Router"]
    RT -->|"4. Compute-Bound"| PF["Prefill GPU Pool"]
    PF -->|"5. Transfer KV Blocks (RDMA)"| DC["Decode GPU Pool"]
    DC -->|"6. Stream Tokens"| GW
```
*Legend: Requests pass safety & semantic cache checks, optionally hydrate RAG context, and route via KV-prefix affinity to disaggregated Prefill and Decode GPU pools.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: Continuous Batching & PagedAttention
Naive static batching pads every request to the longest sequence in the batch and waits for all requests to finish—wasting > 60% of GPU FLOPs and HBM.
- **Continuous (Iteration-Level) Batching:** As soon as one request in a batch emits `<EOS>`, a new waiting request is slotted into the batch at the very next forward-pass step.
- **PagedAttention (Virtual Memory for KV-Cache):** Splits each request's KV-cache into fixed-size **blocks** (e.g., 16 tokens/block) stored non-contiguously in GPU HBM. Eliminates internal/external memory fragmentation (`< 4%` waste) and enables **Copy-on-Write prefix sharing** so 1,000 users sharing the same `4,000`-token system prompt or RAG document share **1** physical KV-cache copy in HBM!

### Deep Dive 2: Prefill / Decode Disaggregation
LLM inference has two completely different hardware bottlenecks:
- **Prefill (processing the prompt):** Compute-bound (matrix-matrix multiplication). High parallelism; one long 32K-token prefill stalls all other requests sharing that GPU, causing huge TPOT jitter!
- **Decode (generating 1 token at a time):** Memory-bandwidth-bound (streaming model weights + KV-cache from HBM for each token).
- **Disaggregated Architecture:** Run **Prefill** on dedicated compute-optimized GPU pools, transfer the generated KV-cache blocks over high-speed **NVLink / InfiniBand RDMA** to **Decode** GPU pools optimized for memory bandwidth and batch size. Result: smooth `15–20 ms` TPOT without prefill-induced stalls.

### Deep Dive 3: Hybrid RAG & Re-Ranking
Pure vector search misses exact acronyms, error codes, and SKU numbers (`ERR_CONNECTION_RESET`).
- **Two-Stage Hybrid Retrieval:** Run dense ANN (`int8` quantized) + sparse BM25 in parallel (partitioned by `tenant_id` for strict ACL isolation), fuse via **Reciprocal Rank Fusion (RRF)**, and run a fast cross-encoder re-ranker on the top 50 -> top 8 chunks before injecting into the prompt.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Prompt QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `11.6K` | Continuous batching + PagedAttention (vLLM/TensorRT-LLM) on `8x H100` nodes, hybrid RAG. |
| **10x** | `116K` | **Prefill/Decode disaggregation**, **KV-prefix-aware routing** (consistent-hash on prompt prefix so multi-turn follow-ups hit warm KV cache), speculative decoding (draft model predicts 3–5 tokens verified in 1 pass). |
| **100x** | `1.16M` | Multi-tier model routing (route simple queries to 8B distilled/quantized FP8 models), global semantic caching for trending queries, aggressive token-bucket quotas per tier. |
| **Multi-Region** | Global | Route to nearest region with spare GPU capacity; replicate conversation metadata async; keep RAG tenant indexes regional for data residency (GDPR). |

---

## 8. Bottlenecks & Hot Spots

1. **GPU HBM Capacity & Memory Bandwidth:** Dictates max concurrent batch size and tokens/sec; long-context requests (`64K–128K`) can OOM an entire decode node if unthrottled.
2. **Multi-Turn Prefix Re-Computation:** If a user's 2nd turn lands on a different GPU replica than turn 1, the entire 20K-token history must be prefilled again!
3. **Thundering Herd on Viral Feature Launch:** Millions of users simultaneously upload images or trigger a newly launched model ("Ghibli-style image" / viral benchmark).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** Viral social-media trend or outage of a competitor drives **10x–100x** prompt QPS (`116K–1.16M` QPS).
- **Without Protection:** GPU queues grow unbounded -> `TTFT` exceeds `30s` -> clients disconnect and retry -> GPUs waste 100% of FLOPs computing tokens for already-disconnected sockets!
- **With Protection:**
  1. **Cancel-on-Disconnect:** Immediately abort GPU decode iterations when the client SSE TCP socket closes (`simulation, illustrative`: reclaims **25–40%** of wasted GPU cycles during overload).
  2. **Priority Queues & Admission Control:** Paid/API-SLA traffic gets dedicated reserved capacity; free tier enters bounded queues with `TTFT` deadline shedding (`reject if est_wait > 5s`).
  3. **Graceful Degradation Ladder:**
     - *10x:* Route ambiguous/simple prompts to **smaller distilled/FP8 quantized models** (`3x` higher throughput); disable expensive cross-encoder RAG re-ranking (use RRF only); cap max output tokens (`4,096 -> 1,024`).
     - *100x:* Serve **semantic-cache hits** for common queries; temporarily disable long-context (`> 8K`) & heavy tool/code-interpreter sandboxes for free tier; enforce strict per-user token-rate limits with `429 Retry-After`.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **GPU Node ECC / XID Error** | Active SSE streams drop mid-generation | DCGM / NCCL watchdog | Client reconnects with `conversation_id` + partial text; router shifts to healthy GPU replica. |
| **KV-Prefix Router Hot Spot** | 1 GPU pool overloaded by shared system prompt | Queue depth / HBM > 90% | **Consistent hashing with bounded loads**: spill overflow requests to least-loaded replica and replicate prefix KV blocks. |
| **RAG Vector DB Slowdown** | `TTFT` spikes > `2s` | `p99 > 200 ms` circuit breaker | Timeout RAG at `150 ms` and proceed with generation using BM25/cached context or parametric knowledge (with disclaimer). |
| **Client Disconnect Storm** | Orphaned GPU decode jobs | SSE write error / `RST` | Propagate cancellation token down to inference engine scheduler to free KV blocks on next iteration. |

---

## 11. Consistency & Correctness Choices

- **Conversation History:** **Read-Your-Own-Writes** (user always sees their just-sent prompt and streamed response in turn $N+1$).
- **RAG Index Freshness:** **Eventual consistency** (`seconds to minutes` for newly uploaded docs or web crawl updates).
- **Usage / Token Quota:** **Eventually consistent** async deduction via Kafka (`~1–5s` lag) paired with an approximate in-memory Redis token bucket at the gateway to block runaway loops instantly.

---

## 12. Security & Abuse Prevention

- **Prompt Injection & Jailbreaks:** Dual-layer input/output safety classifiers + strict separation of system instructions from untrusted RAG/web-retrieved text.
- **Tenant Isolation in RAG:** Mandatory `tenant_id` / `acl_group` pre-filtering inside the vector/BM25 query—never post-filter after top-$K$ retrieval (prevents data leakage and empty results).
- **Token-Exhaustion DoS:** Cap max input/output tokens per request and rate-limit by **estimated token cost** (`TPM` + `RPM`), not just HTTP request count.

---

## 13. Observability & SLOs

- **SLOs:** Availability `99.95%`; `TTFT p95 < 800 ms`; `TPOT p95 < 25 ms`; RAG Retrieval `p95 < 100 ms`.
- **Key Metrics:** GPU HBM KV-cache utilization (%), prefix-cache hit rate, prefill vs. decode queue depth, aborted-on-disconnect token %, and `tokens/sec/GPU`.

---

## 14. Cost & Efficiency

- **FP8 / INT4 Quantization + Speculative Decoding:** Quantizing weights to FP8 halves HBM footprint and doubles memory-bandwidth-bound decode speed; speculative decoding boosts single-user decode speed `2x–3x`.
- **Prefix Caching:** Sharing KV-cache blocks for system prompts and few-shot examples cuts prefill GPU FLOPs by **50–80%** on agentic/RAG workloads.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Inference Scheduling** | Continuous batching + PagedAttention | Static batching | Higher scheduler complexity, but **2x–4x** higher GPU throughput and near-zero KV waste. |
| **Cluster Topology** | Prefill / Decode disaggregation | Colocated prefill+decode | Requires fast RDMA (`InfiniBand`) KV transfer, but eliminates TPOT stalls from long prefills. |
| **RAG Search** | Hybrid Dense + BM25 + RRF | Dense vector-only | Slightly higher infra footprint, but catches exact IDs/acronyms that embeddings miss. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why is LLM decode memory-bandwidth-bound while prefill is compute-bound?</summary>

- During **prefill**, all $N$ input tokens are processed in parallel as large matrix-matrix multiplications (`GEMM`), saturating Tensor Cores (compute-bound). During **decode**, generating 1 token requires reading **all** model weights (e.g., `140 GB`) and the entire KV-cache from HBM for a tiny vector-matrix operation (`GEMV`)—so HBM bandwidth (`~3.35 TB/s` on H100), not FLOPs, is the bottleneck.

</details>

<details>
<summary>2. How does KV-cache-aware routing work without sticky sessions breaking load balance?</summary>

- Compute a hash of the first $K$ tokens (system prompt + conversation prefix) and use **consistent hashing with bounded loads** (e.g., Maglev/Jump Hash + queue-depth cap). Multi-turn requests naturally land on the GPU replica holding their warm KV cache, while overloaded replicas spill to the next-best node.

</details>

<details>
<summary>3. If a user uploads a 50-page PDF and immediately asks a question, how do you avoid 30-second RAG indexing lag?</summary>

- For single-session small uploads (`< 100 KB` text), bypass the global distributed vector DB entirely: either inject the text directly into the 128K context window (with prefix caching for follow-up questions!) or embed/search it in-memory on the session worker in `< 200 ms`.

</details>

<details>
<summary>4. Why must RAG ACL filtering happen BEFORE or DURING ANN search, not after?</summary>

- If you fetch global top-10 chunks and then filter out unauthorized documents, all 10 might belong to other tenants—leaving the user with **0 results** (and leaking existence via latency/empty responses). Pass `tenant_id` / `acl` bitmasks into the HNSW/IVF traversal (**filtered ANN**).

</details>

<details>
<summary>5. What happens when a GPU decode node's KV-cache HBM hits 100% mid-batch?</summary>

- **Preemption:** PagedAttention either **swaps** the lowest-priority request's KV blocks to host CPU DRAM over PCIe or **evicts/recomputes** them later when HBM frees up, preventing an OOM crash of the entire batch.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put an LLM behind FastAPI, load the model with HuggingFace `generate()`, and store docs in Pinecone." (Static batching OOMs or crawls at `< 5` QPS, no KV-cache math, no streaming/cancellation, no prefill/decode isolation.)
- **Strong Answer:** Quantifies **KV-cache VRAM per token** (`320 KB/token`), explains **continuous batching + PagedAttention**, **prefill/decode disaggregation**, **KV-prefix-aware routing**, **hybrid RAG with pre-filtered ACLs**, and **cancel-on-disconnect + model-tier fallback** under 10x/100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **Continuous (Iteration-Level) Batching** (Orca, Yu et al., OSDI 2022).<br>- **PagedAttention & vLLM** block-based KV-cache management and prefix sharing (Kwon et al., SOSP 2023; [vLLM](https://docs.vllm.ai/)).<br>- **Prefill/Decode Disaggregation** for eliminating TPOT interference (DistServe / Splitwise, 2024).<br>- **SSE (`text/event-stream`)** streaming and TTFT/TPOT latency characteristics (`SD_FACTS.md`, 2026). |
| **INFERRED** | - Exact KV-cache routing thresholds, bounded-load consistent hashing, and multi-tier FP8 model fallback ladders in production ChatGPT-scale clusters. |
| **OUR DESIGN** | - Complete illustrative capacity math (`100M DAU`, `11.6K` avg / `1.16M` 100x prompt QPS, `320 KB/token` KV-cache, `55.88 TB` RAG index), API contracts, and 10x/100x overload/cancellation controls. |

---

## 19. Sources & Further Reading
- [AI in Applications (Repo Cross-Link)](../../05-ai/ai-in-applications/README.md)
- [vLLM: Efficient Memory Management for Large Language Model Serving with PagedAttention (SOSP 2023)](https://arxiv.org/abs/2309.06180)
- [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving (OSDI 2024)](https://arxiv.org/abs/2401.09670)

---

**Navigation:** [Prev: 37 DoorDash / Swiggy / Zomato Delivery Logistics](./37-doordash-swiggy-zomato-delivery-logistics.md) | [Module Index](./README.md) | [Next: 39 Cloudflare Anycast Edge & DDoS Mitigation](./39-cloudflare-anycast-edge-and-ddos-mitigation.md)
