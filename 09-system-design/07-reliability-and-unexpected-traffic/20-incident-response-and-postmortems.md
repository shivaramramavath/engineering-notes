# Incident Response and Postmortems (System Design Pattern)

> When a 100x traffic spike or dependency outage breaches automated defenses, availability is governed by Mean Time to Recover (MTTR): fast triage via clear Incident Command roles, immediate mitigation before root-cause hunting, and blameless postmortems that turn human pain into automated guardrails.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Module Index](./README.md), [Chaos Engineering and Resilience Testing](./19-chaos-engineering-and-resilience-testing.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

Even the best-designed systems hit novel failure modes under **10x–100x** unexpected spikes. During a live SEV-1 outage, uncoordinated teams lose precious minutes to:
- **Heroism & Chaos:** Ten engineers SSH into different boxes, restarting pods or flipping flags simultaneously without telling each other, worsening retry storms.
- **Root-Cause Rabbit Holes:** Engineers spend 40 minutes reading stack traces to understand *why* a bug happened instead of executing a `30-second` rollback or load-shedding switch to stop customer bleeding.
- **Alert Fatigue:** Paging on `CPU > 80%` instead of SLO burn rate drowns real spike outages in noise.
- **Blame Culture:** Punishing the engineer who pushed the config causes people to hide mistakes, guaranteeing the same outage repeats six months later.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Mitigate Fast vs. Preserve Forensics** | Restarting a wedged DB or flushing a cache restores service in `2 min`, but may destroy heap dumps/logs needed to find the root cause. |
| **Alert Sensitivity vs. Fatigue** | Tight thresholds catch `10x` spikes in `30 s`, but noisy alerts burn out on-call engineers who start ignoring pages. |
| **Blamelessness vs. Accountability** | Blameless postmortems assume engineers acted rationally with the tools available, while holding the *organization* accountable for completing systemic action items. |
| **Manual Playbooks vs. Automation** | Humans take minutes to wake up and type commands; automated circuit breakers react in milliseconds, but buggy automation can amplify an outage. |

---

## 3. The Pattern & Diagram

Structured incident response separates **Mitigation (stop the bleeding)** from **Investigation (postmortem)** and decomposes **MTTR** into `TTD + TTM + TTR`:

```mermaid
flowchart LR
    Alert["SLO Burn Alert (TTD: 1-5m)"] --> IC["Assign IC + Ops + Comms"]
    IC --> Mitigate["Mitigate First: Shed Load / Rollback / Failover (TTM: 3-10m)"]
    Mitigate --> Recover["Verify SLO Recovery (TTR: 6-30m)"]
    Recover --> PM["Blameless Postmortem (Timeline + 5 Whys)"]
    PM --> Actions["Prioritized P0/P1 Guardrails (SLO-gated)"]
```

**Legend:** `TTD` = Time to Detect, `TTM` = Time to Mitigate, `TTR` = Time to Resolve. Mitigation always precedes deep root-cause analysis.

---

## 4. Step-by-Step Flow

1. **Detect (`TTD`):** Alert on **symptom-based SLO burn rates** (e.g., *"5xx > 1% for 2 minutes"* or *"checkout p99 > 1 s"*) rather than cause-based CPU spikes.
2. **Coordinate (ICS Roles):**
   - **Incident Commander (IC):** Owns the incident, delegates tasks, prevents duplicate work; does *not* debug directly.
   - **Operations Lead:** Executes mitigations (feature-flag kill switches, WAF rate limits, rollback, traffic drain).
   - **Communications Lead:** Updates internal stakeholders and external status pages every `15–30 min`.
3. **Mitigate First (`TTM`):** Under a `10x/100x` spike, apply reversible levers immediately:
   - Flip static-degradation / load-shedding feature flags.
   - Roll back the most recent deploy/config push.
   - Shift traffic away from an impaired region or enable edge WAF "Under Attack" mode.
4. **Verify Recovery (`TTR`):** Confirm error rates, `p99`, and DB connection pools return to steady state—beware of post-outage **thundering herds** when re-enabling shed traffic.
5. **Blameless Postmortem:** Within 48 hours, write a timeline, contributing factors (systemic, not human error), what went well, and **concrete, owner-assigned action items** (e.g., *"Add 500ms statement_timeout"* instead of *"Be more careful with SQL"*).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Simulation, illustrative — verified via Python model in `E:\Learning\SD-scratch\sim_part3.py`)*

**Availability Impact of MTTR (`365 days = 525,600 minutes`):**

| Incident Response Maturity | Breakdown (`TTD + TTM + TTR`) | Annual Downtime (`4` Major Spike Incidents/Year) | Achieved Availability |
| :--- | :--- | :--- | :--- |
| **Ad-hoc Response (`MTTR = 45 min`)** | `TTD 5m` + `TTM 10m` (no kill switch) + `TTR 30m` (manual DB restart + cache warm) | `4 × 45 = 180 min/year` | **`99.9658%`** (misses `99.99%` four-nines SLA) |
| **Runbook + Kill-Switch Response (`MTTR = 10 min`)** | `TTD 1m` (SLO burn alert) + `TTM 3m` (1-click load-shed/rollback) + `TTR 6m` (auto-drain) | `4 × 10 = 40 min/year` | **`99.9924%`** (achieves **`99.99%`** four-nines SLA) |

**Behaviour Under 10x and 100x Spikes:**
- **At 10x:** Without pre-tested runbooks, engineers spend `15+ min` debating whether the spike is organic or an attack. With pre-built spike dashboards (Edge RPS vs. Origin RPS vs. DB Conns), `TTM` drops under `3 min`.
- **At 100x:** Dashboards and alerting pipelines themselves can lag or drop metrics during a `100x` flood! Keep a lightweight out-of-band status probe and pre-authorized emergency levers (edge WAF block/challenge, static fallback page) that don't depend on the overloaded origin.

---

## 6. Where It Breaks

1. **Action Items That Never Ship:** Writing a great postmortem with 10 "P1 action items" that sit in Jira for a year is pure theater. Tie postmortem P0 items to sprint capacity or freeze feature launches when the error budget is exhausted.
2. **Observability Overload During 100x Spikes:** High-cardinality logging/tracing can saturate your observability pipeline right when you need it most. Use tail-based or adaptive sampling (`1%` during spikes) and dedicated metrics paths for SLOs.
3. **Blameless in Name Only:** If leadership asks *"Who pushed this?"* in the postmortem review, engineers stop reporting near-misses. Focus strictly on *"How did our system allow a single config change to take down production without a canary check?"*

---

## 7. Variants & Combining with Other Patterns

- **Multi-Window SLO Burn-Rate Alerting (Google SRE Workbook):** Page fast (`2 min`) on `14.4x` burn rate (catches `100x` outages immediately) and ticket slowly on `1x` burn rate (zero wake-up noise).
- **Combine with Spike Playbooks:** Pair ICS roles with pre-written playbooks ([23-spike-playbooks.md](./23-spike-playbooks.md)) so `TTM` is a checklist execution, not improvisation.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Google SRE Book ("Managing Incidents" & "Postmortem Culture", 2016):** Formalized the Incident Command System (ICS) adapted from firefighting, blameless postmortems, and error-budget-driven reliability governance (`https://sre.google/sre-book/`).
- **DOCUMENTED — PagerDuty & Etsy Blameless Postmortem Practices (Public Engineering Blogs / Docs):** Both popularized blameless postmortems, clear IC handoffs, and treating human mistakes as symptoms of missing systemic guardrails.
- **INFERRED:** Reducing `MTTR` from `45 min` to `10 min` via feature-flag kill switches and practiced runbooks often yields a larger availability jump (three nines → four nines) than spending months trying to eliminate every rare bug.
- **OUR DESIGN:** Alert on multi-window SLO burn rates, enforce IC/Ops/Comms separation, require 1-click kill switches for every non-critical feature, and mandate blameless postmortems within 48 hours with SLO-gated P0 action items.

---

## 9. Interview Questions

<details>
<summary>1. Why should an Incident Commander avoid debugging the issue themselves?</summary>

Debugging induces tunnel vision. The IC must maintain global situational awareness—tracking mitigation progress, preventing conflicting changes by different engineers, managing handoffs, and ensuring customer communications happen on schedule.
</details>

<details>
<summary>2. Why is "mitigate first, root-cause later" critical during a 100x spike?</summary>

Every minute of a `100x` outage burns massive error budget and revenue, and can cause secondary damage (full disks, exhausted DB connections, retry storms from mobile clients). Rolling back, shedding load, or enabling edge caching restores service in minutes; logs and metrics can be analyzed calmly afterward.
</details>

<details>
<summary>3. What makes a postmortem genuinely "blameless" without removing accountability?</summary>

Blamelessness assumes engineers acted with good intent given the information and tools they had, so we never punish individuals for mistakes. Accountability shifts to **systemic fixes**: the team is strictly accountable for adding automated tests, canary gates, rate limits, or guardrails so that the same human mistake cannot cause an outage again.
</details>

<details>
<summary>4. Why are symptom-based SLO alerts better than CPU/memory alerts?</summary>

High CPU (`90%`) on a batch worker or well-cached service might cause zero user impact (waking engineers unnecessarily), whereas a `50%` CPU service stuck on DB locks can have `100%` user errors. Alerting on user-facing error rate and `p99` burn rate ensures every page corresponds to real user pain.
</details>

<details>
<summary>5. How can a 100x traffic spike break your incident response tooling?</summary>

A `100x` flood can saturate log ingestion, tracing collectors, or internal SSO/VPN auth if those tools share infrastructure with production. Keep status pages, runbooks, and emergency WAF/DNS controls on out-of-band, isolated infrastructure.
</details>

---

## 10. Further Reading
- [Google SRE Book — Managing Incidents (Ch. 14) & Postmortem Culture (Ch. 15)](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [PagerDuty Incident Response Documentation](https://response.pagerduty.com/)

---

**Navigation:** [Prev: Chaos Engineering and Resilience Testing](./19-chaos-engineering-and-resilience-testing.md) | [Module Index](./README.md) | [Next: Cost of Handling Peaks](./21-cost-of-handling-peaks.md)
