# YouTube: Delivery with CDN & Adaptive Bitrate (`04`)

> **Case Study Part 1 (`04` of `11`)** — Delivering **`97–292 Tbps`** of video egress with sub-2-second startup using **MPEG-DASH / HLS**, **Google Global Cache (GGC)** inside ISP networks, **Origin Shields**, and **Zipfian cache-admission policies**.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study (Part `04`: Delivery & CDN) |
| **Level** | Advanced |
| **Prerequisites** | [03 Storage Tiering & Metadata](./03-youtube-storage-tiering-and-metadata.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN](#1-source-discipline-documented-vs-inferred-vs-our-design)
2. [Adaptive Bitrate Streaming: DASH, HLS & HTTP/3 (QUIC)](#2-adaptive-bitrate-streaming-dash-hls--http3-quic)
3. [Multi-Tier CDN & Google Global Cache (GGC)](#3-multi-tier-cdn--google-global-cache-ggc)
4. [Zipfian Popularity & Cache Admission (Simulation)](#4-zipfian-popularity--cache-admission-simulation)
5. [Scaling (1x -> 10x -> 100x) & Unexpected Traffic](#5-scaling-1x---10x---100x--unexpected-traffic)
6. [Curveball Follow-Up Questions](#6-curveball-follow-up-questions)
7. [Sources & Further Reading](#7-sources--further-reading)

---

## 1. Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN

| Category | What Is Covered in This Note |
| :--- | :--- |
| **DOCUMENTED** | **Google Edge & Peering Network (`https://peering.google.com/`):** Google deploys **Google Global Cache (GGC)** appliances directly inside ISP networks to serve popular YouTube traffic locally, backed by **Edge PoPs** at IXPs and Google's private WAN. **HTTP/3 over QUIC** (`RFC 9114` / `RFC 9000`) and **Maglev** consistent-hash L4 load balancing (`Eisenbud et al., NSDI 2016`). |
| **INFERRED** | Two-stage Origin Shield + Request Coalescing between GGC/Edge PoPs and core origin storage; "one-hit wonder" Bloom-filter cache admission to protect GGC SSDs from long-tail thrashing; dynamic DNS/Anycast + control-plane redirection when a GGC node saturates. |
| **OUR DESIGN** | Zipfian popularity simulation (`47.4%`–`70.7%` hit concentration), ABR startup/upswitch heuristics, and 100x thundering-herd mitigation. |

---

## 2. Adaptive Bitrate Streaming: DASH, HLS & HTTP/3 (QUIC)

Rather than downloading a monolithic `.mp4`, the player fetches a **manifest** (`.mpd` for DASH, `.m3u8` for HLS) listing available `5-second` CMAF segments across resolutions and codecs (`H.264`, `VP9`, `AV1`).

### Client ABR Control Loop (**OUR DESIGN**)
1. **Fast Startup (`t = 0 s`):** Player requests `Segment_0` at a conservative resolution (`360p` or `480p`) so **Time-To-First-Frame (TTFF) < 1.5 s** even on slow links.
2. **Bandwidth + Buffer Estimation:** Using EWMA of segment download throughput *and* current playback buffer depth (`target 15–30 s`):
   - **Buffer Healthy (`> 15 s`) + High Throughput:** Step up to `1080p`/`4K` on the next `5s` IDR boundary.
   - **Buffer Draining (`< 6 s`):** Immediately step down to `480p`/`360p` to prevent a rebuffer stall.
3. **Why HTTP/3 (QUIC) Matters:** Over lossy cellular networks, TCP head-of-line blocking stalls multiplexed HTTP/2 streams. QUIC eliminates cross-stream head-of-line blocking and supports **0-RTT** connection resumption when users switch Wi-Fi <-> 5G.

---

## 3. Multi-Tier CDN & Google Global Cache (GGC)

```mermaid
flowchart LR
    V["Viewer Client"] -->|"1. Fetch Seg (QUIC/H3)"| GGC["Tier 1: ISP GGC Node (On-Net)"]
    GGC -->|"2. Miss -> Edge Fill"| PoP["Tier 2: Google Edge PoP (IXP)"]
    PoP -->|"3. Miss (Coalesced)"| Shd["Tier 3: Origin Shield"]
    Shd -->|"4. Single Origin Read"| Orig["Tier 4: Colossus / Segment Store"]
```

**Legend:**
- **Tier 1 (`GGC`, **DOCUMENTED**):** Google-managed servers inside ISP data centers. Serves popular YouTube segments over the ISP's internal LAN—saving expensive upstream transit and keeping RTT `< 5–15 ms`.
- **Tier 2 (`Edge PoP`, **DOCUMENTED**):** Regional Google PoPs at major IXPs with larger disk pools, handling GGC misses and long-tail regional caching.
- **Tier 3 (`Origin Shield`, **INFERRED** / **OUR DESIGN**):** A regional caching/coalescing layer in front of core storage. Uses **consistent hashing on `video_id`** so all PoPs route misses for `video_id = X` to the *same* shield node, collapsing `1,000` concurrent PoP misses into **1** origin read.

---

## 4. Zipfian Popularity & Cache Admission (Simulation)

Video popularity follows a steep **Zipf distribution**: a tiny fraction of videos accounts for the majority of bytes served.

> **Simulation (`simulation, illustrative`):** Verified in `E:\Learning\SD-scratch\youtube_part1_sim.py` (`N = 100,000` active videos in a metro, Zipf exponent `s = 0.9`):
> - **Top `1%` (`1,000` videos):** **`47.4%`** of all segment requests.
> - **Top `5%` (`5,000` videos):** **`63.1%`** of all segment requests.
> - **Top `10%` (`10,000` videos):** **`70.7%`** of all segment requests.

### Preventing Cache Pollution ("One-Hit Wonders")
If a GGC node caches every single video on its *first* request, the `30%` long tail of one-off views constantly evicts hot videos. **Solution (**OUR DESIGN**):**
- **2-Hit Admission Filter:** Track recently seen segment keys in a compact **Counting Bloom Filter** (or TinyLFU). Only admit a segment to GGC SSD on its **2nd or 3rd** request within a window, while `1st`-hit misses stream straight through from the Edge PoP.

---

## 5. Scaling (1x -> 10x -> 100x) & Unexpected Traffic

- **1x -> 10x:** Add regional CDN PoPs + Origin Shield with consistent hashing (`Maglev`-style).
- **10x -> 100x:** Push Tier-1 GGC appliances directly into ISP eyeball networks; switch popular streams to `AV1` (`20–30%+` less egress bandwidth at the same visual quality).
- **Unexpected Traffic Behaviors:**
  1. **Scheduled Premiere / Viral Breaking News (100x Flash Crowd):** Millions click play at the exact same second.
     - *Mitigation:* **Pre-warm** GGC & Edge PoPs for scheduled premieres; **request coalescing (singleflight)** at GGC, Edge PoP, and Origin Shield so only `1` fetch hits origin per segment; serve manifests with `Cache-Control: max-age=2, stale-while-revalidate=10`.
  2. **GGC Node Saturation or Drain:** An ISP GGC cluster hits `100%` NIC capacity (`100–400 Gbps`) or goes offline for maintenance.
     - *Mitigation:* The playback control plane (which generates the signed CDN base URLs in the watch response) monitors real-time GGC health/utilization and **overflows** a percentage of new sessions to the nearest **Edge PoP** (`Tier 2`).
  3. **BGP Route Flap /ISP Link Cut:** Traffic abruptly shifts across PoPs. Consistent hashing (**Maglev**) minimizes cache key remapping so healthy PoPs don't suffer a total cache-miss storm.

---

## 6. Curveball Follow-Up Questions

<details>
<summary>1. Why not put 100% of all YouTube videos on GGC nodes?</summary>

GGC appliances inside ISP racks have finite rack space, power, and SSD/HDD capacity (tens to hundreds of TBs, not exabytes). Because `1–10%` of videos generate `47–71%` of traffic (Zipfian skew), caching only the hot head at the ISP edge maximizes transit savings per GB of SSD while leaving the exabyte long tail in regional PoPs and core Colossus storage.
</details>

<details>
<summary>2. How does the player know *which* GGC node or Edge PoP to fetch segments from?</summary>

When the client loads `/watch`, the **playback control plane** inspects the client's IP/ASN, ISP GGC health, and video popularity, and embeds a **geo/load-balanced signed CDN hostname** (e.g., `rr3---sn-xxx.googlevideo.com`) directly inside the manifest/playback URLs. If that node degrades, subsequent manifest refreshes or mid-stream fallback URLs redirect the player to a backup PoP.
</details>

<details>
<summary>3. What happens if a viewer's ISP has NO GGC node or the GGC node is full?</summary>

The request seamlessly falls back to the nearest **Google Edge PoP** via BGP peering (`peering.google.com`). Latency increases slightly (e.g., `15–40 ms` instead of `5 ms`), which is easily masked by the player's `15–30 s` ABR playback buffer.
</details>

<details>
<summary>4. Why are video segments typically 2–5 seconds instead of 60 seconds?</summary>

Shorter segments (`2–5 s`) allow the ABR player to react quickly when a user walks into an elevator (bandwidth drops `10x`), switching down to `360p` within `5 seconds` instead of stalling for `60 seconds`. They also enable fast seeking and fine-grained CDN range caching. Conversely, `< 1 s` segments increase HTTP request overhead and reduce video compression efficiency (more frequent keyframes).
</details>

<details>
<summary>5. How do you protect Origin Shield from a DDoS attack using cache-busting random query parameters?</summary>

CDN edge nodes **strip unrecognized query parameters** before computing the cache key and forwarding to Origin Shield, and validate **HMAC-signed URL tokens** at the edge (`Tier 1/2`)—dropping unauthenticated or tampered requests before they ever reach Origin Shield.
</details>

---

## 7. Sources & Further Reading
- **Google Peering & Edge Network (GGC):** [https://peering.google.com/](https://peering.google.com/)
- **Google Cloud Media CDN Overview:** [https://cloud.google.com/media-cdn/docs/overview](https://cloud.google.com/media-cdn/docs/overview)
- **Google Research (NSDI 2016) — Maglev: A Fast and Reliable Software Network Load Balancer:** [https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)

---

**Navigation:** [Prev: 03 Storage Tiering & Metadata](./03-youtube-storage-tiering-and-metadata.md) | [Module Index](./README.md) | [Next: 05 View Counts, Likes & Comments](./05-youtube-view-counts-likes-and-comments-at-scale.md)
