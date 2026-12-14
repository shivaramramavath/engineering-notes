# Code Quality and Code Reviews

> **Summary:** Code quality measures how readable, maintainable, and defect-resistant a codebase is, enforced through static analysis, complexity metrics, automated formatting, and collaborative peer code reviews.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Intermediate |
| **Prerequisites** | [03 — UML and Design Basics](./03-uml-and-design-basics.md), [05 — Version Control Concepts](./05-version-control-concepts.md) |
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
**Code Quality** encompasses internal software attributes (readability, modularity, low complexity, testability, security) that govern how safely and cheaply engineers can modify code over time.

Teams safeguard code quality via two complementary mechanisms:
1. **Automated Static Checks:** Formatters, linters, type checkers, and SAST (Static Application Security Testing) that catch mechanical errors before humans read a line.
2. **Code Review (Peer Review):** Structured human inspection of Pull Requests (PRs) to verify design fit, edge-case correctness, clarity, and shared ownership.

## 2. Why It Exists
Code is read roughly **10x more often than it is written**:
1. **Defect prevention:** Research (e.g., SmartBear/Cisco studies) shows peer reviews catch 60%+ of defects before QA, especially subtle logic and concurrency flaws.
2. **Knowledge sharing (Bus Factor):** Reviews spread context across the team so no single engineer becomes a bottleneck or single point of failure.
3. **Architectural consistency:** Prevents local "quick hacks" from eroding system boundaries.

## 3. Intuition & Analogy
Think of **editing a newspaper article before print**:
- **Spellcheck & grammar tools** (Linters / Formatters) automatically fix punctuation, spacing, and typos so the human editor never wastes time on commas.
- **The human editor** (Code Reviewer) checks whether the argument makes sense, facts are verified, edge cases are addressed, and the story fits the paper's tone.

## 4. How It Works
```mermaid
flowchart LR
    DEV["Author Writes Small PR (<400 LOC)"] --> AUTO["Automated Gates (Formatter, Linter, Type Check, Tests, SAST)"]
    AUTO -->|Fail| DEV
    AUTO -->|Pass| REV["Human Peer Review (Design, Correctness, Readability)"]
    REV -->|Changes Requested| DEV
    REV -->|Approved| MERGE["Merge to Main"]
```

### Quantitative Code Quality Metrics
1. **Cyclomatic Complexity ($M$):** Number of linearly independent paths through a function's Control Flow Graph (CFG):
   $$M = E - N + 2P \quad (\text{or } 1 + \text{number of decision points})$$
   - $M \le 10$: Simple, low risk.
   - $M > 20$: High risk, hard to test and maintain; refactor into smaller functions.
2. **Halstead Complexity / Cognitive Complexity:** Measures how hard code is for a human to *mentally trace* (penalizing deep nesting more than flat `switch` statements).
3. **PR Size Sweet Spot:** Review effectiveness drops sharply past **200–400 lines of code (LOC)** because reviewers suffer fatigue and skim ("LGTM").

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cyclomatic Complexity** | McCabe metric counting independent execution paths ($1 + \text{branches}$); lower bound on tests needed for branch coverage. |
| **Cognitive Complexity** | Metric measuring human comprehension difficulty, heavily penalizing nested loops/conditionals. |
| **Static Analysis (SAST)** | Analyzing source code without executing it to find bugs, code smells, and security vulnerabilities. |
| **Code Smell** | Surface symptom indicating deeper design issues (e.g., Long Method, God Class, Feature Envy, Shotgun Surgery). |
| **Bus Factor** | Minimum number of team members who must leave before a project stalls due to lost knowledge. |
| **Nit (Nitpick)** | Minor, non-blocking style/naming suggestion in a code review (`Nit: rename x -> userCount`). |
| **LGTM** | "Looks Good To Me" — approval sign-off (anti-pattern when given blindly on huge PRs). |

## 6. Worked Example / Numerical
**Computing Cyclomatic Complexity ($M$)**
Consider this function:
```pseudo
function shipCost(weight, isExpress, isMember):
    cost = 5
    if weight > 10:          // +1
        cost = cost + 10
    if isExpress:            // +1
        if isMember:         // +1
            cost = cost + 5
        else:
            cost = cost + 15
    return cost
```
- **Decision points (`if`s):** 3 (`weight > 10`, `isExpress`, `isMember`).
- **Cyclomatic Complexity:** $M = 1 + 3 = \mathbf{4}$.
- **Implication:** At least **4 independent paths** exist, so achieving 100% branch/path coverage requires up to 4 targeted test cases.

**Fixing Deep Nesting with Guard Clauses (Reducing Cognitive Complexity):**
Flattening nested `if/else` into early returns keeps $M$ similar or lower while cutting mental stack depth in half.

## 7. Advantages, Disadvantages & Trade-Offs
- **Automated Linters/Formatters:** *Pros:* Zero bikeshedding in reviews, instant feedback. *Cons:* Overly rigid rules can annoy developers if not tuned to team norms.
- **Mandatory Code Reviews:** *Pros:* Catches bugs, raises Bus Factor, mentors junior engineers. *Cons:* Adds review latency (waiting hours/days for approval) if PRs are too large or reviewers are overloaded.
- **Pair Programming (Alternative/Complement):** *Pros:* Real-time continuous review with zero PR wait queue. *Cons:* Higher synchronous focus cost; tiring if done 8 hours/day.

## 8. Comparison Table
| Check Type | Timing | Catches Best | Human Effort |
| :--- | :--- | :--- | :--- |
| **Formatter (Prettier, Black, gofmt)** | Pre-commit / Save | Whitespace, indentation, braces | Zero (auto-fixed) |
| **Linter / Type Checker (ESLint, mypy)** | Pre-commit / CI | Dead variables, null risks, type mismatches | Low (automated) |
| **SAST / Secret Scanner** | CI Pipeline | SQLi patterns, hardcoded keys, CVEs | Low (automated) |
| **Peer Code Review** | Pull Request | Business logic flaws, poor abstractions, missing tests | Medium-High (human) |

## 9. Real-World Usage
- **Google Engineering Practices:** Recommends small CLs/PRs, automating all style checks, and reviewing for *design, functionality, complexity, tests, and naming*—approving once a PR *improves* overall codebase health rather than demanding perfection.
- **Conventional Comments (`nit:`, `suggestion:`, `blocking:`):** Teams prefix PR comments so authors know what actually blocks merge versus what is optional polish.

## 10. Common Misconceptions
1. **"Code reviews are for catching formatting and variable typos."** — Formatters and linters should handle 100% of style; humans should focus on logic, edge cases, architecture, and test quality.
2. **"Strict code reviews mean blocking a PR until it matches how *I* would write it."** — If two approaches are equally valid, prefer the author's style and move on; perfectionism slows velocity and breeds resentment.
3. **"Low Cyclomatic Complexity guarantees clean code."** — A 300-line linear function with zero `if`s has $M=1$ yet is still unreadable and unmodular.

## 11. Quick Revision
- Automate style/formatting/linting/SAST so human reviews focus on **design, logic, edge cases, and tests**.
- **Cyclomatic Complexity** $M = 1 + \text{decision points}$; keep functions small ($M \le 10$).
- Keep PRs **small (<200–400 LOC)**; giant PRs get rubber-stamped ("LGTM").
- Reviews increase **Bus Factor** and spread architectural knowledge across the team.
- Use **Conventional Comments** (`nit:`, `issue:`, `question:`) and critique *code, never the person*.
- **1-Minute Spoken Interview Answer:** "Code quality is maintained through a mix of automated static gates and collaborative peer reviews. We let formatters, linters, type checkers, and SAST tools catch mechanical issues automatically in CI so human reviewers can focus on design, edge cases, test coverage, and readability. Keeping PRs small—under 300 to 400 lines—and keeping cyclomatic complexity low makes reviews fast and thorough, while also spreading codebase knowledge to raise the team's bus factor."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What should you look for when reviewing a teammate's Pull Request?</summary>

- **Concise Answer (2–5 sentences):** Focus on high-leverage areas that automated tools miss: (1) Does it actually solve the requirement and handle edge cases/errors? (2) Is the design modular, clear, and consistent with existing patterns? (3) Are there adequate automated tests covering both happy and failure paths? (4) Are there security, concurrency, or performance pitfalls (e.g., N+1 queries)?
- **Go Deeper:** Check the PR description and tests *first*—tests reveal the author's intent and edge cases immediately.
- **Likely Follow-Up:** *What should you NOT spend time commenting on?* Formatting, import order, or brace placement—automate those with a formatter.
- **Common Trap:** Nitpicking minor naming preferences while missing a race condition or missing error handling.
</details>

<details>
<summary>2. [Basic] What is Cyclomatic Complexity and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** Cyclomatic Complexity ($M$) counts the number of linearly independent execution paths through a function ($1 + \text{number of branch points}$). High complexity (e.g., $M > 15$) signals deeply nested logic that is hard for humans to reason about and requires many test cases for full branch coverage.
- **Go Deeper:** You lower $M$ by extracting cohesive helper functions, using early-return guard clauses, or replacing complex `if/else` chains with polymorphism or lookup maps.
- **Likely Follow-Up:** *How does Cognitive Complexity differ?* Cognitive complexity weights *nesting depth* heavily, better reflecting how hard code is for a human to read.
- **Common Trap:** Confusing Cyclomatic Complexity with Big-O time complexity.
</details>

<details>
<summary>3. [Basic] Why do large Pull Requests (1,500+ lines) hurt code quality?</summary>

- **Concise Answer (2–5 sentences):** Reviewer attention drops sharply beyond ~300–400 lines of diff; giant PRs overwhelm working memory, causing reviewers to skim and rubber-stamp "LGTM" while missing bugs. They also sit in review queues longer, accumulate merge conflicts, and are painful to roll back if something breaks in production.
- **Go Deeper:** Large features can be broken into stacked PRs or incremental commits behind a feature flag (e.g., schema migration -> backend service -> API -> UI).
- **Likely Follow-Up:** *How do you keep PRs small on a big refactor?* Separate mechanical/automated renames from behavioral logic changes into distinct PRs.
- **Common Trap:** Telling reviewers "just read it more carefully" instead of splitting the work.
</details>

<details>
<summary>4. [Intermediate] How do you handle disagreements in a code review constructively?</summary>

- **Concise Answer (2–5 sentences):** Frame feedback as questions or suggestions backed by objective criteria (correctness, latency, maintainability, team conventions) rather than personal taste. Distinguish blocking issues from optional `nit:` comments. If a debate stalls past a couple of comments, hop on a quick 5-minute call to align, and if both options are reasonable, defer to the author.
- **Go Deeper:** Writing "Why not use X?" can sound accusatory; "Have we considered X because of Y?" invites collaboration.
- **Likely Follow-Up:** *What if a senior engineer insists on a subjective preference?* Ask for the underlying principle and document team-wide decisions in a linter rule or ADR so it isn't re-litigated.
- **Common Trap:** Engaging in passive-aggressive multi-day comment wars over style.
</details>

<details>
<summary>5. [Intermediate] What is the difference between SAST, DAST, and Linting?</summary>

- **Concise Answer (2–5 sentences):** **Linting** checks source code for style, potential bugs, and anti-patterns. **SAST (Static Application Security Testing)** scans source code or bytecode *without running it* to detect security vulnerabilities like SQL injection sinks or hardcoded secrets. **DAST (Dynamic Application Security Testing)** tests a *running* application from the outside (black-box) by sending crafted HTTP requests to find runtime vulnerabilities.
- **Go Deeper:** SAST catches issues early in the IDE/PR but can have false positives; DAST finds deployment/auth misconfigurations that static source scans miss.
- **Likely Follow-Up:** *What is SCA?* Software Composition Analysis—scanning third-party dependencies (`package.json`, `pom.xml`) for known CVEs.
- **Common Trap:** Relying on SAST alone and assuming runtime infrastructure is secure.
</details>

<details>
<summary>6. [Intermediate] What is "Bus Factor" and how do code reviews and documentation improve it?</summary>

- **Concise Answer (2–5 sentences):** Bus Factor is the minimum number of team members who could suddenly leave before a project stalls due to unshared knowledge. A Bus Factor of 1 is a severe operational risk. Mandatory peer reviews, rotating reviewers across modules, pair programming, and concise Architecture Decision Records (ADRs) distribute system knowledge so multiple people can maintain any component.
- **Go Deeper:** CODEOWNERS files help ensure domain experts review critical paths, while adding a secondary reviewer spreads context to newcomers.
- **Likely Follow-Up:** *Can strict single-owner CODEOWNERS hurt Bus Factor?* Yes—if only one person ever understands or approves a module, they become a permanent bottleneck.
- **Common Trap:** Thinking Bus Factor is solved by writing a 100-page wiki once a year.
</details>

<details>
<summary>7. [Advanced] How do you reduce Pull Request review turnaround time without sacrificing quality?</summary>

- **Concise Answer (2–5 sentences):** Treat PR reviews as high-priority flow work (reviewing teammates' PRs before starting new tickets), enforce small PR sizes (<300 LOC), automate all style/test/security checks before requesting human review, and use stacked PRs or feature flags so work isn't blocked. Measure PR cycle time (time-to-first-review and time-to-merge) to spot bottlenecks.
- **Go Deeper:** In Kanban terms, unreviewed PRs are inventory sitting in a queue; putting a WIP limit on "In Review" nudges the team to clear reviews first.
- **Likely Follow-Up:** *When is synchronous pair programming better than async PR review?* On high-ambiguity architecture work or onboarding, where async back-and-forth would take days.
- **Common Trap:** Removing required reviews altogether instead of fixing PR size and review prioritization.
</details>

<details>
<summary>8. [Advanced] You inherit a legacy codebase with high Cyclomatic Complexity, zero tests, and frequent regressions. Where do you start?</summary>

- **Concise Answer (2–5 sentences):** Don't attempt a risky "big-bang rewrite." Start by adding **characterization tests** (high-level integration/golden-master tests) around the highest-churn, highest-bug-rate modules (identified via Git history) to lock down current behavior. Then introduce automated formatting/linting on *changed files only* and refactor incrementally ("Boy Scout Rule") as you touch code for features or bug fixes.
- **Go Deeper:** Measuring `git log` churn vs. complexity highlights the exact 10% of files causing 80% of production pain.
- **Likely Follow-Up:** *Why shouldn't you run an auto-formatter across the entire legacy repo in one commit?* It pollutes `git blame` for every line in the repository, making historical forensics harder (unless configured in `.git-blame-ignore-revs`).
- **Common Trap:** Proposing a 6-month feature freeze to rewrite everything from scratch.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Calculate the Cyclomatic Complexity of:
```pseudo
function grade(score):
    if score < 0 or score > 100: return "Invalid"
    if score >= 90: return "A"
    else if score >= 80: return "B"
    else if score >= 70: return "C"
    return "F"
```
- **Solution:** Counting `if`/`else if` decision points = 4 (or 5 if counting the compound `or` condition separately in extended McCabe). Standard decision-point count: $1 + 4 = \mathbf{5}$ (with compound boolean split: $1 + 5 = \mathbf{6}$).

**Problem 2:** A PR has 1,200 lines: 900 lines of auto-generated protobuf/OpenAPI client code and 300 lines of new business logic. How should the author structure this for review?
- **Solution:** Split into **two PRs**: PR 1 contains only the generated client code (clearly labeled as generated), and PR 2 contains only the 300 lines of hand-written business logic and unit tests.

## 14. Further Reading
- [Google Engineering Practices — How to Do a Code Review](https://google.github.io/eng-practices/review/)
- [Conventional Comments](https://conventionalcomments.org/)
- [SonarSource — Cognitive Complexity Whitepaper](https://www.sonarsource.com/resources/white-papers/cognitive-complexity/)

---
**Navigation:** [Previous: Estimation & Project Management](./07-estimation-and-project-management.md) | [Module Index](./README.md) | [Next: Maintenance and Technical Debt](./09-maintenance-and-technical-debt.md)
