# vLLM & Triton Inference Serving (Component Deep Dive)

> High-throughput LLM and ML inference engines using PagedAttention, continuous batching, and tensor parallelism—turning GPU VRAM bandwidth from a 3x-wasted bottleneck into maximum token throughput, while requiring strict token-budget load shedding under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Compute / AI & ML Inference |
| **Level** | Advanced |
| **Prerequisites** | [Load Balancing & Gateways](../01-networking-and-protocols/README.md), [Kubernetes Scheduling & Autoscaling](./16-kubernetes-scheduling-and-autoscaling.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

LLM inference has two distinct phases:
1. **Prefill (Prompt processing):** Compute-bound; processes all input tokens in parallel to produce the first token (**TTFT** — Time To First Token).
2. **Decode (Token generation):** **Memory-bandwidth-bound**; generates one token at a time, reading the entire model's weights and **KV Cache** from GPU HBM on every step (**ITL** — Inter-Token Latency).

Naive serving pre-allocates contiguous VRAM for `max_seq_len` per request (wasting **60–80% of VRAM** to fragmentation) and waits for the longest request in a static batch to finish before admitting new ones. **vLLM** solves this with **PagedAttention** (virtualized non-contiguous KV cache blocks) and **continuous iteration-level batching**, while **NVIDIA Triton Inference Server** provides multi-framework (TensorRT-LLM, ONNX, PyTorch) model orchestration, dynamic batching, and multi-model GPU sharing.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Req["Incoming Prompts"] --> Sched["Continuous Batching Scheduler"]
    Sched -->|"Prefill / Decode Step"| Engine["GPU Workers (Tensor Parallel NVLink)"]
    Engine <-->|"Paged KV Blocks"| VRAM["GPU HBM (Model Weights + KV Cache Pool)"]
    VRAM -->|"Evict / Preempt"| CPU["CPU RAM Swap / Recompute"]
    Engine -->|"Stream Tokens (SSE)"| Req
```

**Legend:**
- **Continuous Batching:** Instead of waiting for an entire batch of 32 requests to finish generating, the scheduler inserts new waiting requests and evicts finished ones **at every single token step**.
- **PagedAttention:** Splits each request's KV cache into fixed-size **blocks** (e.g., 16 tokens/block) stored non-contiguously in GPU VRAM, mapped via a block table—cutting KV memory waste to **<4%** and enabling **Prefix Caching** (sharing system-prompt KV blocks across requests via copy-on-write).
- **Triton Inference Server:** Acts as a unified serving plane (gRPC/HTTP) supporting **TensorRT-LLM** backends, **ensemble pipelines** (e.g., tokenizer → embedding → reranker), and **concurrent model execution** across MIG/GPU instances.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **Tensor Parallelism (`TP`)** | `TP = 1, 2, 4, 8` within a single NVLink node; **never** span TP across slow Ethernet | Splits matrix multiplications across GPUs; requires NVLink `AllReduce` on every layer |
| **Quantization (`FP8` / `AWQ` / `GPTQ`)** | Use **FP8** on H100s or **INT4 AWQ** for memory-bound decode | Halves/quarters model weight VRAM, leaving more room for KV cache and boosting decode speed ~1.5–2x |
| **Chunked Prefill** | Enable `--enable-chunked-prefill` | Splits huge 32k-token prefills into chunks so they don't stall active decode requests' ITL |
| **Prefix Caching** | Enable `--enable-prefix-caching` for shared system prompts / RAG contexts | Skips redundant prefill compute, cutting TTFT dramatically |
| **Prefill-Decode Disaggregation** | Separate Prefill GPUs from Decode GPUs at high scale | Prevents bursty long prompts from degrading decode inter-token latency |

### Worked Sizing Example (Illustrative)
Consider **Llama-3-70B** (80 layers, **GQA with 8 KV heads**, `head_dim = 128`, `FP16` = 2 bytes) on **8× H100 80 GiB** (`640 GiB` total; weights = `~140 GiB`, leaving **`~450 GiB` usable KV cache**):
- **KV cache per token:** `2 (K+V) * 80 layers * 8 KV heads * 128 head_dim * 2 B = 327,680 B` (**`320.0 KiB/token`**).
- **KV cache per 4,096-token request:** `320.0 KiB * 4,096 = 1.25 GiB/request`.
- **Max concurrent 4k-token requests:** `450 GiB / 1.25 GiB = 360` concurrent requests (with PagedAttention; naive contiguous allocation would fit ~70–100).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Horizontal Scale (1x → 10x):** Add stateless GPU replicas behind a **KV-cache-aware router** (routing requests with shared prefixes to the replica holding that prefix in cache).
- **Where It Stops (10x → 100x):**
  1. **GPU Supply & Cold-Start Wall:** Spinning up a new `8× H100` node + downloading 140 GB model weights from S3 takes **3–10 minutes**—far slower than CPU microservice autoscaling.
  2. **KV Cache Exhaustion:** Long contexts (32k–128k tokens) consume 10–40 GiB *per request*, forcing the scheduler to **preempt** active requests or stall new admissions.
  3. **AllReduce Network Limit:** Scaling `TP > 8` across nodes hits InfiniBand/RoCE latency limits on every transformer layer.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **KV Cache Exhaustion / Preemption Storm** | Requests swap to CPU RAM or recompute repeatedly; throughput collapses | Cap `max_num_seqs` and `max_model_len`; enforce **token-bucket admission control** |
| **Prefill Head-of-Line Blocking** | One 64k-token prompt freezes token streaming for 50 active chat users (ITL spikes >500 ms) | Enable **Chunked Prefill** or deploy **Prefill/Decode disaggregation** |
| **GPU OOM on Weight Load** | Engine crashes on startup | Tune `--gpu-memory-utilization 0.90` (leave 10% headroom for PyTorch/CUDA activations) |
| **NCCL Hang / Silent GPU ECC Error** | One GPU in a `TP=8` group hangs, freezing all requests | Enable health checks on `/health` + Kubernetes GPU device-plugin node-problem-detector to drain bad nodes |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (Normal Traffic Surge):**
  - Continuous batching increases GPU utilization from ~20% to ~85% without proportional latency degradation—decode throughput scales sub-linearly with batch size until compute-bound.
- **100x Spike (Viral Launch / Agentic Loop):**
  - GPU queues fill within seconds; TTFT climbs from `300 ms` to `30s+`, triggering client timeouts and **retry storms** (which re-queue expensive prefills!).
  - **Survival Pattern:**
    1. **Queue-Depth & TTFT Load Shedding:** Reject requests at the gateway (`429 Too Many Requests` with `Retry-After`) when estimated queue wait exceeds SLA (e.g., `>5s`).
    2. **Token-Rate Limiting:** Rate-limit per tenant by **tokens/min (TPM)**, not just RPS (a single 100k-token prompt costs 100x a 1k-token prompt).
    3. **Semantic Caching & Model Routing:** Route simple queries to a smaller, faster model (e.g., 8B) and reserve 70B+ GPUs for complex prompts.

---

## 7. Trade-Offs & Alternatives

| Engine | Strengths | Weaknesses | Best Fit |
| :--- | :--- | :--- | :--- |
| **vLLM** | Fastest open-source adoption, PagedAttention, prefix caching, OpenAI-compatible API | Python-heavy scheduler overhead at extreme tiny-model RPS | General LLM serving (Llama, Qwen, Mistral) on NVIDIA/AMD GPUs |
| **TensorRT-LLM + Triton** | Peak NVIDIA kernel performance (FP8/FP4, custom plugins), multi-model ensembles | Longer engine compilation step per GPU architecture | Maximum throughput/latency optimization on homogeneous NVIDIA fleets |
| **SGLang** | **RadixAttention** (tree-based prefix caching), fast structured JSON decoding | Newer ecosystem | Agentic workflows, multi-turn chat, heavy shared-prefix RAG |
| **Managed APIs (Bedrock / OpenAI / Vertex)** | Zero GPU ops, absorbs spikes (up to quota) | Higher per-token cost at steady high volume; data residency/rate-limit constraints | Early-stage products or spiky workloads without ML infra teams |

---

## 8. When to Use (and When NOT to Use)

**Use vLLM / Triton when:**
- You have **steady GPU utilization** (>40–50% across the day) where self-hosting cuts token costs by 2–5x over SaaS APIs, or you have strict **data-privacy / latency** requirements.

**Do NOT self-host vLLM / Triton when:**
- Your traffic is **tiny or extremely spiky** (100x bursts with 1% baseline)—paying for idle `8× H100` nodes 24/7 costs far more than serverless per-token APIs.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** vLLM, NVIDIA Triton + TensorRT-LLM, SGLang, Ray Serve / KServe, Prometheus + DCGM Exporter.
- **Critical Monitoring Signals:**
  - `TTFT` (Time To First Token, p50/p99) & `ITL` (Inter-Token Latency, p50/p99).
  - `vllm:gpu_cache_usage_perc` (approaching `100%` triggers preemptions).
  - `vllm:num_requests_waiting` (queue depth).
  - `DCGM_FI_DEV_GPU_UTIL` & HBM memory bandwidth utilization.
- **Cost Notes:** LLM serving is priced by **GPU-hours** (`$2–$4/hr` per H100). Maximizing **tokens/sec/$** via FP8 quantization, PagedAttention, and prefix caching directly reduces unit inference cost.

---

## 10. Interview Questions

<details>
<summary>1. Why is LLM prefill compute-bound while decode is memory-bandwidth-bound?</summary>

During **prefill**, all *N* prompt tokens are processed in a single parallel matrix-matrix multiplication (`GEMM`), maximizing GPU Tensor Core arithmetic intensity. During **decode**, only 1 token is generated per step (`GEMV`), so the GPU spends most of its time streaming gigabytes of model weights and KV cache from HBM into SRAM for a tiny computation—making decode bottlenecked by **HBM memory bandwidth**.

</details>

<details>
<summary>2. How does PagedAttention solve GPU VRAM fragmentation?</summary>

Traditional servers pre-allocate a contiguous block of VRAM for `max_seq_len` (e.g., 4,096 tokens) per request, wasting 60–80% of memory when most responses are only 300 tokens. **PagedAttention** allocates KV cache dynamically in small, fixed-size **pages/blocks** (e.g., 16 tokens) scattered anywhere in VRAM, reducing waste to **<4%** and allowing larger batch sizes.

</details>

<details>
<summary>3. What is Continuous Batching, and why is it critical for latency?</summary>

In static batching, if 1 request in a batch of 16 generates 2,000 tokens while the other 15 finish at 100 tokens, 15 batch slots sit idle waiting for the straggler. **Continuous (iteration-level) batching** checks after *every single token step*, immediately freeing finished slots and inserting new waiting requests—dramatically increasing throughput and cutting queue wait time.

</details>

<details>
<summary>4. Why do you rate-limit LLM gateways by Tokens Per Minute (TPM) rather than Requests Per Second (RPS)?</summary>

A 100-token chat message and a 64,000-token document summary are both "1 request," yet the 64k-token request consumes **~640x more KV cache and prefill compute**. Rate-limiting by RPS allows a few huge prompts to OOM or stall the entire cluster; **TPM + max concurrent KV cache** protects GPU capacity accurately.

</details>

<details>
<summary>5. How do you prevent long RAG prompts from ruining streaming smoothness for other users?</summary>

Enable **Chunked Prefill** (breaking a 32k prefill into 512-token chunks interleaved with decode steps) or use **Prefill-Decode Disaggregation** (routing prefills to dedicated prefill GPUs and transferring the KV cache over NVLink/RDMA to dedicated decode GPUs).

</details>

---

## 11. Further Reading

- Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP 2023)
- vLLM Documentation: https://docs.vllm.ai/
- NVIDIA Triton Inference Server & TensorRT-LLM: https://developer.nvidia.com/triton-inference-server

---

**Navigation:** [Prev: pgvector, Qdrant & Milvus](./18-pgvector-qdrant-and-milvus.md) | [Module Index](./README.md) | [Next: Low-Level Design](../12-low-level-design/README.md)
