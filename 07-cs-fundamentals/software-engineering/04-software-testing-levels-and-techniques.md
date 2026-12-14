# Software Testing Levels and Techniques

> **Summary:** Software testing systematically verifies and validates system behavior across progressive scope levels (Unit, Integration, System, UAT) using black-box specification techniques and white-box structural coverage.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Intermediate |
| **Prerequisites** | [02 — Requirements Engineering](./02-requirements-engineering.md), [03 — UML and Design Basics](./03-uml-and-design-basics.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Software Testing** is the process of evaluating a software artifact to detect defects and verify that it meets both functional specifications and non-functional quality attributes.

It is organized along two orthogonal axes:
1. **Testing Levels (Scope):**
   - **Unit Testing:** Isolated functions, classes, or modules (dependencies replaced with test doubles).
   - **Integration Testing:** Interactions between modules, databases, APIs, or external services.
   - **System Testing:** End-to-end (E2E) behavior of the complete integrated system, including NFRs (load, security).
   - **User Acceptance Testing (UAT):** Business/customer validation against real-world workflows before release.
2. **Testing Techniques (Knowledge of Internals):**
   - **Black-Box:** Tests derived from specifications/inputs/outputs without reading code (Equivalence Partitioning, Boundary Value Analysis).
   - **White-Box:** Tests derived from internal control flow and logic (Statement, Branch, Condition, Path coverage).

## 2. Why It Exists
- **Catch regressions early:** Automated unit/integration tests detect breaking changes seconds after a commit rather than weeks later in production.
- **Enable safe refactoring:** Without a reliable test suite, engineers fear touching legacy code.
- **Balance speed vs. confidence:** Running only slow E2E UI tests makes CI take hours and flake; the **Test Pyramid** balances fast unit tests at the base with targeted integration and E2E tests at the top.

## 3. Intuition & Analogy
Imagine manufacturing a **commercial car**:
- **Unit Testing:** Testing each spark plug, brake caliper, and fuel injector on a bench.
- **Integration Testing:** Bolting the engine to the transmission and verifying they transfer torque smoothly.
- **System Testing:** Driving the assembled car on a test track at 120 km/h and testing ABS braking in rain.
- **UAT:** Letting fleet customers drive the car on city streets to confirm ergonomics and cargo fit.
- **Black-Box vs. White-Box:** Pressing the brake pedal to see if the car stops (Black-Box) vs. inspecting the hydraulic pressure lines and ABS sensor firmware branches (White-Box).

## 4. How It Works
```mermaid
flowchart TB
    E2E["System / E2E & UAT (Few, Slow, High Confidence)"] --> INT["Integration Tests (Moderate, Real DB/APIs)"]
    INT --> UNIT["Unit Tests (Many, Fast, Isolated)"]
```

### Black-Box Techniques
1. **Equivalence Partitioning (EP):** Divide input domain into valid/invalid classes where any value behaves equivalently; pick 1 representative per class.
2. **Boundary Value Analysis (BVA):** Defects cluster at edges (`min-1, min, min+1, max-1, max, max+1`), so explicitly test boundaries.

### White-Box Coverage Criteria (Weakest -> Strongest)
1. **Statement Coverage:** Every executable line runs at least once.
2. **Branch (Decision) Coverage:** Every `if/else` branch evaluates to both `true` and `false`.
3. **MC/DC (Modified Condition/Decision Coverage):** Every individual boolean condition independently affects the overall decision outcome (required in avionics DO-178C).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Test Pyramid** | Strategy favoring many fast unit tests, fewer integration tests, and minimal brittle E2E tests. |
| **Test Double** | Stand-in for a real dependency in unit tests: **Stub** (canned return), **Mock** (verifies calls), **Fake** (lightweight working impl like in-memory DB). |
| **Equivalence Partitioning** | Grouping inputs into classes expected to be handled identically to minimize redundant tests. |
| **Boundary Value Analysis** | Testing exact edge values of input ranges where off-by-one bugs occur. |
| **Regression Testing** | Re-running existing tests after code changes to ensure previously working features did not break. |
| **Mutation Testing** | Injecting small faults (e.g., `>` to `>=`) into code to measure whether the test suite actually catches bugs. |
| **Flaky Test** | A test that passes and fails non-deterministically without code changes (due to timing, shared state, or network). |

## 6. Worked Example / Numerical
**1. Black-Box EP + BVA**
Suppose an age field accepts integers **`18` to `65`** inclusive.
- **Equivalence Partitions:**
  - Invalid Low: $(-\infty, 17]$ (e.g., `10`)
  - Valid: $[18, 65]$ (e.g., `30`)
  - Invalid High: $[66, +\infty)$ (e.g., `80`)
- **Boundary Values (2-value or 3-value BVA):**
  - Lower edge: `17` (invalid), `18` (valid), `19` (valid)
  - Upper edge: `64` (valid), `65` (valid), `66` (invalid)
  - Total minimal high-yield test cases = **7** (`17, 18, 19, 30, 64, 65, 66`).

**2. White-Box Statement vs. Branch Coverage**
Consider:
```pseudo
function discount(price, isVip):
    if isVip and price > 100:
        price = price * 0.8
    return price
```
- **100% Statement Coverage:** 1 test `(price=200, isVip=true)` executes every line (4/4 statements = 100%), *but* never tests the `false` branch!
- **100% Branch Coverage:** Requires **2 tests**: `(200, true)` -> takes `true` branch; `(50, true)` -> takes `false` branch.
- **100% Condition Coverage:** Also tests `isVip=false` with `price=200` so both sub-conditions vary independently.

## 7. Advantages, Disadvantages & Trade-Offs
- **Unit Tests:** Ultra-fast (milliseconds), pinpoints exact failing function; *trade-off:* heavy mocking can give false confidence if mocks drift from real APIs.
- **Integration Tests:** Catches SQL syntax, serialization, and contract bugs; *trade-off:* slower, requires test containers or staging DBs.
- **E2E / System Tests:** Validates real user journeys; *trade-off:* slow, expensive to maintain, prone to UI timing flakiness.

## 8. Comparison Table
| Dimension | Unit | Integration | System / E2E | UAT |
| :--- | :--- | :--- | :--- | :--- |
| **Scope** | Single function/class | 2+ modules or service + DB | Full deployed stack | Business workflow |
| **Speed** | Milliseconds | Seconds | Minutes | Hours / Manual |
| **Dependencies** | Mocked / Faked | Real DB / local containers | Real or staging env | Production-like env |
| **Primary Owner** | Developer | Developer | QA / SDET / Dev | Product / Customer |
| **Technique Bias** | Mostly White-box | Mixed | Mostly Black-box | Black-box |

## 9. Real-World Usage
- **Testcontainers:** Modern backend teams run real PostgreSQL/Redis Docker containers during integration tests instead of mocking SQL queries.
- **Contract Testing (Pact):** Microservice teams verify API provider/consumer compatibility without spinning up 20 services for E2E tests.
- **Shift-Left Testing:** Moving static analysis, unit tests, and security checks into pre-commit hooks and PR pipelines rather than a separate QA phase weeks later.

## 10. Common Misconceptions
1. **"100% code coverage means zero bugs."** — Coverage only measures *executed lines*, not *asserted correctness* or missing edge cases (e.g., forgetting to handle `null`).
2. **"Mock everything in every test."** — Over-mocking tests your mocks rather than your system; use real collaborators for pure logic and Testcontainers for DB integration.
3. **"QA is solely responsible for quality."** — Quality is a whole-team responsibility; developers write unit/integration tests, and QA focuses on exploratory testing, edge cases, and system-level risk.

## 11. Quick Revision
- **Levels:** Unit (isolated) -> Integration (interfaces/DB) -> System/E2E (full stack + NFRs) -> UAT (business sign-off).
- **Test Pyramid:** Many fast unit tests, moderate integration tests, few high-value E2E tests.
- **Black-Box:** Equivalence Partitioning + Boundary Value Analysis (no source code needed).
- **White-Box:** Statement < Branch < Condition < MC/DC coverage.
- **Test Doubles:** Stub (returns data), Mock (verifies interaction), Fake (working lightweight substitute).
- **1-Minute Spoken Interview Answer:** "Software testing spans four levels: Unit tests verify isolated logic quickly using test doubles; Integration tests check real interactions like databases and APIs; System tests validate the full stack including performance and security; and UAT confirms business workflows with stakeholders. We combine Black-Box techniques—like Equivalence Partitioning and Boundary Value Analysis from specs—with White-Box metrics like Branch coverage. Following the Test Pyramid keeps most tests fast at the unit and integration layers while reserving E2E tests for critical user journeys, and remembering that high coverage alone doesn't guarantee bug-free code without strong assertions."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] Explain the Test Pyramid and why we shouldn't rely mostly on E2E UI tests.</summary>

- **Concise Answer (2–5 sentences):** The Test Pyramid recommends a large base of fast, isolated unit tests, a middle layer of integration tests, and a small top layer of end-to-end (E2E) tests. Relying mostly on E2E tests creates an "inverted pyramid" (ice-cream cone) where suites take hours to run, fail flakily on UI timing, and give vague error messages that take long to debug.
- **Go Deeper:** For CRUD-heavy microservices with minimal business logic, a "Testing Trophy" (emphasizing integration tests over heavily mocked unit tests) is often a pragmatic variation.
- **Likely Follow-Up:** *What belongs in the E2E layer?* Critical revenue/auth paths—like sign-up, login, and checkout.
- **Common Trap:** Claiming E2E tests are useless and should be removed completely.
</details>

<details>
<summary>2. [Basic] What is the difference between a Mock, a Stub, and a Fake?</summary>

- **Concise Answer (2–5 sentences):** A **Stub** returns hardcoded canned responses to drive a test without asserting how it was called. A **Mock** records interactions and asserts that specific methods were called with expected arguments (behavior verification). A **Fake** has a real, working—but simplified—implementation, such as an in-memory SQLite database or an in-memory `HashMap` repository.
- **Go Deeper:** Overusing Mocks couples tests to internal implementation details, causing tests to break during harmless refactoring.
- **Likely Follow-Up:** *When do you prefer a Fake over a Mock?* When testing repository/storage logic where state transitions matter more than exact method call counts.
- **Common Trap:** Using the word "Mock" for every kind of test double without distinguishing state vs. behavior verification.
</details>

<details>
<summary>3. [Basic] What is Boundary Value Analysis (BVA) and why is it effective?</summary>

- **Concise Answer (2–5 sentences):** BVA is a black-box technique that focuses test cases on the exact edges of valid and invalid input ranges (`min-1, min, min+1` and `max-1, max, max+1`). It is effective because programmers frequently make off-by-one errors (`<` instead of `<=`) or mishandle zero, empty strings, and max integer limits.
- **Go Deeper:** BVA complements Equivalence Partitioning: EP picks one interior value per class, while BVA hammers the boundaries between classes.
- **Likely Follow-Up:** *Give an example of BVA on a string length constraint of 1–20 chars.* Test lengths `0`, `1`, `2`, `19`, `20`, `21`.
- **Common Trap:** Testing only valid boundaries (`1` and `20`) and forgetting the adjacent invalid ones (`0` and `21`).
</details>

<details>
<summary>4. [Intermediate] Why is 100% Statement Coverage weaker than 100% Branch Coverage?</summary>

- **Concise Answer (2–5 sentences):** Statement coverage only checks whether each line of code executed at least once. If an `if` statement has no `else` block, a single test that enters the `if` achieves 100% statement coverage while completely skipping the implicit `false` path where the condition is false. Branch coverage forces tests to exercise both `true` and `false` outcomes of every decision.
- **Go Deeper:** Even 100% branch coverage can miss bugs in compound boolean expressions (`A && B`)—which is why Condition coverage and MC/DC exist.
- **Likely Follow-Up:** *What is Mutation Testing and how does it improve on coverage?* Mutation testing modifies operators (`+` to `-`, `>` to `>=`) to check if tests fail when real bugs are introduced, catching weak assertions.
- **Common Trap:** Assuming 90% line coverage automatically means 90% of bugs are caught.
</details>

<details>
<summary>5. [Intermediate] How do you test microservices without spinning up all 20 services in an E2E environment?</summary>

- **Concise Answer (2–5 sentences):** Use **Consumer-Driven Contract Testing** (e.g., Pact) alongside local component/integration tests. Consumers publish a contract of the exact requests and expected response schemas they rely on, and providers verify that contract independently in their own CI pipeline. Combined with Testcontainers for databases, this catches breaking API changes in seconds.
- **Go Deeper:** Reserve full multi-service E2E tests only for a tiny smoke suite in staging or synthetic production monitoring.
- **Likely Follow-Up:** *What happens if a provider removes a field no consumer uses?* Contract testing shows zero consumers depend on it, making removal safe.
- **Common Trap:** Suggesting mocking every downstream HTTP response manually, which silently drifts from the real provider's API.
</details>

<details>
<summary>6. [Intermediate] How do you diagnose and fix a flaky test suite?</summary>

- **Concise Answer (2–5 sentences):** First, quarantine or track flaky tests so they don't train developers to ignore red builds. Second, eliminate common root causes: replace arbitrary `sleep(2000)` waits with deterministic polling/await conditions, isolate shared database/global state per test, freeze/inject clocks for time-dependent logic, and stub external network calls.
- **Go Deeper:** Running tests in randomized order (`--random-order`) quickly exposes hidden test-order dependencies caused by shared mutable state.
- **Likely Follow-Up:** *Why are flaky tests dangerous?* They erode trust in CI, causing teams to blindly hit "Re-run" and merge real regressions.
- **Common Trap:** Simply adding `sleep()` or auto-retrying 5 times as a permanent fix.
</details>

<details>
<summary>7. [Advanced] Compare TDD (Test-Driven Development) and BDD (Behavior-Driven Development). When does TDD hurt?</summary>

- **Concise Answer (2–5 sentences):** TDD is a developer practice using Red-Green-Refactor cycles (write a failing unit test, write minimal code to pass, refactor) to drive clean modular design. BDD extends TDD to collaboration between product, QA, and devs using ubiquitous Given-When-Then specifications. TDD can slow teams down during exploratory spikes/prototypes where requirements and APIs are completely unknown.
- **Go Deeper:** TDD naturally enforces loose coupling because hard-to-mock dependencies feel painful immediately when writing the test first.
- **Likely Follow-Up:** *Is TDD about testing or design?* Primarily design and fast feedback—testing is a valuable byproduct.
- **Common Trap:** Thinking TDD means writing all 100 tests upfront before writing any production code.
</details>

<details>
<summary>8. [Advanced] How do you design tests for non-deterministic systems (e.g., LLM outputs, randomized algorithms, or distributed eventual consistency)?</summary>

- **Concise Answer (2–5 sentences):** Avoid brittle exact-equality assertions. For distributed eventual consistency, assert invariants with bounded retry/polling (`eventually(() => ...)`) and verify idempotency. For randomized or ML/LLM systems, test deterministic properties (schema validity, bounds, safety filters), seed RNGs in unit tests, and run statistical/rubric evaluations across benchmark datasets in CI.
- **Go Deeper:** Separating pure deterministic logic (parsing, prompt assembly, post-processing) from the stochastic call allows 100% deterministic unit testing of the surrounding code.
- **Likely Follow-Up:** *How do you test idempotency?* Send the exact same request/event twice with the same idempotency key and assert the final state and side effects occur only once.
- **Common Trap:** Using fixed `sleep(5s)` for async queues or asserting exact text matches on probabilistic outputs.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A shipping calculator charges `$5` for weights `(0, 5]` kg, `$10` for `(5, 20]` kg, and rejects `<= 0` or `> 20` kg. List a minimal BVA + EP test set.
- **Solution:** Invalid low: `0`, `-2`; Tier 1 boundaries & interior: `0.1`, `2.5`, `5`; Tier 2 boundaries & interior: `5.1`, `12`, `20`; Invalid high: `20.1`, `50`.

**Problem 2:** How many tests are needed for 100% Statement vs. 100% Branch coverage on:
```pseudo
if a > 0:
    x = 1
if b > 0:
    y = 1
```
- **Solution:** **1 test** `(a=1, b=1)` gives 100% Statement coverage. **2 tests** `(a=1, b=1)` and `(a=-1, b=-1)` give 100% Branch coverage (each `if` takes both `true` and `false`).

## 14. Further Reading
- [Martin Fowler — The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Martin Fowler — Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
- [ISTQB Foundation Level Syllabus (Testing Levels & Techniques)](https://www.istqb.org/certifications/certified-tester-foundation-level)

---
**Navigation:** [Previous: UML and Design Basics](./03-uml-and-design-basics.md) | [Module Index](./README.md) | [Next: Version Control Concepts](./05-version-control-concepts.md)
