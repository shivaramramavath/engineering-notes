# 13 — System Design Interview Playbook

> Actionable frameworks, estimation drills, curveball banks, unexpected-traffic defenses, and full 45-minute mock walkthroughs for Senior and Staff+ system design interviews.

| Metadata | Value |
| :--- | :--- |
| **Module** | `13-interview` |
| **Notes** | 10 (`00`–`09`) |
| **Prerequisites** | [`07-reliability-and-unexpected-traffic`](../07-reliability-and-unexpected-traffic/README.md), [`10-classic-design-problems`](../10-classic-design-problems/README.md) |
| **Status** | Complete |

---

## How to Use This Module

- **If your interview is in 48 hours:** Read `01` (45-Minute Framework), `03` (Estimation Drills), `05` (Unexpected Traffic Questions), and `09` (Anti-Patterns).
- **If you are preparing over 2–4 weeks:** Read `00`–`06` in order, practice `07` and `08` out loud with a timer before reading the candidate responses, and cross-reference [`10-classic-design-problems`](../10-classic-design-problems/README.md) and [`09-case-studies-famous-applications`](../09-case-studies-famous-applications/README.md).
- **Unexpected-Traffic Focus:** Modern Senior/Staff interviews rarely fail candidates on the happy path—they test what happens at **10x–100x load**, during **cache stampedes**, **retry storms**, and **hot-key spikes**. Notes `05`, `07`, and `08` drill this explicitly.

---

## Module Index (`00`–`09`)

| # | Note | Focus | Key Takeaway |
| :--- | :--- | :--- | :--- |
| `00` | [How System Design Interviews Are Evaluated](./00-how-system-design-interviews-are-evaluated.md) | Grading rubrics & level calibration | Mid vs Senior vs Staff signals across 5 axes |
| `01` | [The 45-Minute Framework](./01-the-45-minute-framework.md) | Time-boxed execution loop | Exact minute-by-minute pacing and verbal transitions |
| `02` | [Requirements Clarification Checklist](./02-requirements-clarification-checklist.md) | Scoping & SLOs | 10 high-leverage questions to bound the problem fast |
| `03` | [Back-of-the-Envelope Estimation Drills](./03-back-of-the-envelope-estimation-drills.md) | Capacity & bandwidth math | Shortcuts + 4 worked drills (URL, Feed, Chat, Video) |
| `04` | [Common Follow-Up Curveballs Bank](./04-common-follow-up-curveballs-bank.md) | Deep-dive probes | 12 classic curveballs with structured `<details>` answers |
| `05` | [Unexpected Traffic Interview Questions](./05-unexpected-traffic-interview-questions.md) | 10x–100x spikes & overload | Flash crowds, thundering herds, retry storms, load shedding |
| `06` | [Senior vs Staff Trade-Off Signals](./06-senior-vs-staff-tradeoff-signals.md) | Leveling differentiation | Concrete phrasing and architectural judgment upgrades |
| `07` | [Mock Interview 1: URL Shortener & 100x Spike](./07-mock-interview-walkthrough-1-url-shortener-and-spike.md) | Full 45-min walkthrough | Read-heavy caching, KGS/IDs, and viral QR spike survival |
| `08` | [Mock Interview 2: Live Video & Chat](./08-mock-interview-walkthrough-2-live-video-and-chat.md) | Full 45-min walkthrough | 20 Tbps CDN egress + sharded/sampled WebSocket chat |
| `09` | [Anti-Patterns That Fail Interviews](./09-anti-patterns-that-fail-interviews.md) | Failure modes & recovery | 12 common traps and how to course-correct live |

---

**Navigation:** [Track Home](../README.md) | [Prev: Low-Level Design](../12-low-level-design/README.md) | [Start: 00 Evaluation](./00-how-system-design-interviews-are-evaluated.md) | [Next: Cheatsheets](../14-cheatsheets/README.md)
