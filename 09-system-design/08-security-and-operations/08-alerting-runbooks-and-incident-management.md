# Alerting, Runbooks & Incident Management

> Paging engineers **only on fast error-budget burn** (never on noisy CPU spikes), pairing every page with an executable **runbook**, and running structured **incident command (ICS)** + **blameless postmortems**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`07-slis-slos-slas-and-error-budgets.md`](./07-slis-slos-slas-and-error-budgets.md), [`../07-reliability-and-unexpected-traffic/20-incident-response-and-postmortems.md`](../07-reliability-and-unexpected-traffic/20-incident-response-and-postmortems.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Symptom-Based (Burn-Rate) Alerting:** Paging only when user-facing **SLOs are burning error budget dangerously fast**, rather than paging on cause-based noise (`CPU > 80%`).
- **Runbooks:** Concise, step-by-step operational playbooks linked directly in every alert (*"How to verify -> How to mitigate in < 5 min -> How to escalate"*).
- **Incident Management (ICS):** Structured roles (**Incident Commander [IC]**, **Operations Lead**, **Communications Lead**) so responders focus on **mitigation first, root cause second**.

---

## 2. Intuition & Mental Model
- **Naive Threshold Alerting = Car Alarm That Rings Every Time a Leaf Falls:** After 20 false alarms at 3 AM, on-call engineers mute the channel (alert fatigue) and sleep through a real break-in.
- **Multi-Window Burn-Rate Alerting = Smoke + Heat Detector:** Fires a **Page** only if error budget is burning fast right now *and* has been burning across both a long window (e.g., 1h) and a short window (e.g., 5m)—filtering out transient 10-second blips and auto-resolving immediately once fixed.
- **Core Invariant:** **Mitigate first, debug second** (rollback, shed load, fail over—never spend 30 minutes reading code while customers see 500s).

---

## 3. How It Works Inside
1. **Multi-Window, Multi-Burn-Rate (MWMBR) Alerting:**
   - **Page (High Burn):** Fires if **both** `1h_burn >= 14.4x` AND `5m_burn >= 14.4x` (or `6h_burn >= 6x` AND `30m_burn >= 6x`).
   - **Ticket (Slow Burn):** Fires Slack/Jira ticket (no 3 AM page) if `24h_burn >= 3x` AND `2h_burn >= 3x`.
2. **Incident Response Loop:**
   - Alert fires -> On-call opens linked **Runbook** -> Declares **SEV1/SEV2** if not mitigated in 10 min -> **IC** coordinates war room & status page while **Ops Lead** rolls back or sheds load -> Post-recovery **Blameless Postmortem** produces concrete action items.

```mermaid
flowchart LR
    SLI[SLO Burn Rate] -->|14.4x in 1h AND 5m| PAGE[Page On-Call]
    SLI -->|3x in 24h AND 2h| TKT[Create Ticket]
    PAGE -->|Open Linked| RB[Runbook: Rollback / Shed]
    RB -->|Not Fixed in 10m| ICS[Declare Incident + IC]
    ICS -->|Mitigated| PM[Blameless Postmortem]
```
*Legend: Solid lines = automated alert routing & escalation; MWMBR prevents flapping and false pages.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py` (assuming a **99.9% 30-day SLO**, where total error budget = **0.10%** = **43.2 minutes** over **720 hours**):

| Burn Rate ($B$) | Observed Error Rate | Budget Consumed | Alert Window | Time to Exhaust 30d Budget | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **14.4x** | **1.44%** | **2.0%** | 1h (and 5m) | **50.0 hours** | **Page immediately** |
| **6.0x** | **0.60%** | **5.0%** | 6h (and 30m) | **120.0 hours** | **Page immediately** |
| **3.0x** | **0.30%** | **10.0%** | 24h (and 2h) | **240.0 hours** | **Ticket (next business day)** |
| **1.0x** | **0.10%** | **100.0%** | 720h (30d) | **720.0 hours** | Healthy steady-state ceiling |

**Why the short window (`5m` / `30m`) matters:** If a 100% outage lasts 2 minutes and self-heals, the 1h window alone would keep paging for 58 minutes after recovery! Requiring `5m_burn >= 14.4x` **auto-resolves the alert in 5 minutes**.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | System Scale | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 5–10 services | Alert fatigue from static CPU/latency thresholds. | Migrate to **MWMBR SLO alerts** + 1 runbook per page. |
| **10x (Spike)** | 50+ services | **Alert Storm:** One shared DB outage triggers 50 pages simultaneously, blinding the IC. | **Alert correlation / root-cause grouping** + **dependency suppression** (page DB owner + edge IC, suppress downstream noise). |
| **100x (Extreme)** | 500+ services | Alerting/metrics pipeline itself lags or goes down during a massive regional outage. | **Dead-man's-switch (Watchdog)** alert + **out-of-band external synthetic probes** (Pingdom/ThousandEyes) on a separate cloud provider. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Alert Storm During Outage** | PagerDuty/Slack flooded with 200+ alerts in 60 seconds; responders miss the real root cause. | Every microservice pages independently on the same downstream DB/network failure. | Group alerts by `(cluster, severity)`; alert primarily on **user-facing edge SLOs** + **core infra saturation**. |
| **Alert Fatigue (Cry Wolf)** | Engineers ignore or auto-archive pages; real SEV1 goes unnoticed for 40 min. | Paging on non-actionable causes (`CPU > 75%`, `Disk > 60%`) or transient blips. | Enforce **"Every Page Must Be Actionable & Urgent"**; delete or demote to tickets any alert that doesn't require human action within 30 min. |
| **Stale / Broken Runbooks** | On-call wastes 25 minutes running deprecated `kubectl` commands during a spike. | Runbooks aren't updated when services evolve. | Store runbooks in Git alongside service code; test them quarterly during **Game Days / Chaos exercises**. |
| **Monitoring-Dependent Paging** | Total regional outage produces **zero** alerts! | Alertmanager runs inside the same cluster/AZ that just went down. | Run **external black-box probes** and Alertmanager in an independent region/account. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Multi-Window Burn-Rate (MWMBR)** | High precision, low false positives, fast detection of big outages, auto-resets quickly. | Slightly slower detection on very small, slow-burn regressions (takes 6h–24h). | Primary user-facing SLO paging. |
| **Static Threshold (`5xx > 1% for 5m`)** | Dead simple to configure and understand. | Noisy at low traffic (1 failed health check = 50% error rate!) and misses slow burns. | Small systems or simple black-box pingers. |
| **Anomaly / ML Alerting** | Adapts to diurnal traffic curves without manual tuning. | High false-positive rate during legitimate viral/holiday spikes. | Informational dashboards/tickets (rarely for 3 AM pages). |

---

## 8. When to Use (and When NOT to Use)
- **Page ONLY when:** (1) users are actively impacted (or will be within minutes, e.g., disk full in 1h), AND (2) a human can take immediate mitigating action.
- **Do NOT page on `CPU > 80%`** if autoscaling is handling it and SLOs are 100% green—that's a capacity ticket, not a 3 AM emergency.
- **Do NOT conduct blameful postmortems**—punishing engineers for honest mistakes guarantees people hide near-misses instead of fixing systemic guardrails.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you page on symptoms (SLO burn rate) instead of causes (high CPU)?</summary>

- **Concise Answer:** High CPU doesn't hurt users if latency and error rates are healthy (in fact, high utilization means good cost efficiency); paging on symptoms ensures every 3 AM wake-up corresponds to real user impact.
- **Go Deeper:** Keep cause metrics (CPU, queue depth, GC pause) on dashboards and runbooks so once paged, the responder can diagnose *why* in seconds.
- **Common Trap:** Creating 30 alerts per microservice for every internal resource metric.
</details>

<details>
<summary>2. [Intermediate] Explain how Multi-Window Multi-Burn-Rate (MWMBR) alerting avoids both false positives and slow recovery.</summary>

- **Concise Answer:** Combining a long window (1h) with a short window (5m) ensures a brief 30-second blip doesn't page, while the 5m condition makes the alert **auto-resolve within 5 minutes** once the incident is mitigated.
- **Go Deeper:** Using multiple burn-rate tiers (14.4x for fast outages, 6x for medium brownouts, 3x ticket for slow leaks) catches both total outages and subtle regressions.
- **Common Trap:** Alerting on a 1-hour average alone—it stays firing for ~55 minutes *after* you fixed the bug!
</details>

<details>
<summary>3. [Intermediate] What are the key roles in an Incident Command System (ICS) during a SEV1 outage?</summary>

- **Concise Answer:** **Incident Commander (IC)** owns coordination and decisions (does *not* touch keyboards to debug), **Operations Lead** executes technical mitigations (rollback, failover, load shedding), and **Communications Lead** updates stakeholders/status pages.
- **Go Deeper:** Separating IC from Ops Lead prevents "tunnel vision" where everyone stares at one terminal and nobody notices a second cascading failure or updates customers.
- **Common Trap:** Having 15 engineers all running uncoordinated `kubectl` commands in the same production cluster.
</details>

<details>
<summary>4. [Advanced] During a 10x traffic spike, a low-traffic endpoint (`10 RPS` -> `100 RPS`) has 2 errors and triggers a `>1% error rate` page. How do you prevent low-traffic alert noise?</summary>

- **Concise Answer:** Add a **minimum request-volume guard** (or **absolute bad-event count** threshold) alongside the burn-rate rule, or aggregate SLIs at the service/journey level rather than per-endpoint.
- **Go Deeper:** Google SRE Workbook recommends checking both `burn_rate > threshold` and `total_bad_events > min_count` for low-QPS endpoints.
- **Common Trap:** Using pure percentage thresholds on endpoints that receive 1 request per minute.
</details>

<details>
<summary>5. [Advanced] How do you ensure your alerting system still works when your primary cloud region is having an outage?</summary>

- **Concise Answer:** Run a **dead-man's-switch (Watchdog)** alert from an independent region/SaaS, and monitor public endpoints via **external multi-region synthetic probes**.
- **Go Deeper:** Store runbooks and status-page credentials outside the production cluster so a broken Kubernetes/SSO doesn't lock responders out of their own playbooks.
- **Common Trap:** Hosting Alertmanager, Grafana, runbooks, and your status page inside the exact same Kubernetes cluster they are supposed to monitor.
</details>

---

## 10. Further Reading
- [Google SRE Workbook — Alerting on SLOs (Ch. 5)](https://sre.google/workbook/alerting-on-slos/)
- [Google SRE Book — Managing Incidents (Ch. 14) & Postmortem Culture (Ch. 15)](https://sre.google/sre-book/managing-incidents/)
- [PagerDuty Incident Response Documentation](https://response.pagerduty.com/)

---

**Navigation:** [Prev: 07 SLIs, SLOs, SLAs & Error Budgets](./07-slis-slos-slas-and-error-budgets.md) | [Module Index](./README.md) | [Next: 09 Deployment Strategies & Rollbacks](./09-deployment-strategies-and-rollbacks.md)
