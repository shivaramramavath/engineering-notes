# Version Control Concepts (Git DAG, Branching, Rebase vs Merge)

> **Summary:** Distributed version control systems like Git model project history as an immutable Directed Acyclic Graph (DAG) of snapshots, enabling parallel branching, merging, and history rewriting via rebase.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Beginner |
| **Prerequisites** | [00 — SDLC Models](./00-sdlc-models.md) |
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
**Version Control (VCS)** tracks changes to source code over time, allowing teams to collaborate concurrently, audit who changed what and why, and revert safely.
- **Centralized VCS (e.g., SVN):** Single server holds the master history; clients check out working copies.
- **Distributed VCS (e.g., Git):** Every developer has a complete local repository clone, including full history.

In **Git**, history is a **Directed Acyclic Graph (DAG)** of content-addressed **commit objects** identified by SHA hashes. Branches (`main`, `feature/auth`) are simply lightweight, movable pointers to specific commits.

## 2. Why It Exists
- **Concurrent collaboration:** Multiple engineers edit the same codebase simultaneously without overwriting each other's files.
- **Safe experimentation:** Branches isolate unfinished features or risky refactors from production-ready code.
- **Forensics & rollback:** `git blame`, `git bisect`, and `git revert` pinpoint which commit introduced a bug and undo it cleanly.

## 3. Intuition & Analogy
Think of Git as a **time-traveling photo album**:
- Every commit is a **full snapshot** of the project (deduplicated under the hood—unchanged files just point to the previous photo), labeled with a tamper-evident fingerprint (SHA hash) and a pointer to its parent snapshot(s).
- A **branch** is just a **sticky note** (`main`, `HEAD`) stuck onto one photo.
- **Merge** takes two diverging sticky notes and creates a new photo with *two* parents, preserving both timelines.
- **Rebase** replays your sticky note's recent edits on top of the latest `main` photo, creating brand-new photos in a single straight line.

## 4. How It Works
```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "C3"
    merge feature id: "M1 (Merge Commit)"
```

### Git's Object Model (4 Core Objects)
1. **Blob:** Stores file contents (compressed, no filename).
2. **Tree:** Stores directory structure (filenames, permissions, pointers to blobs/sub-trees).
3. **Commit:** Points to a root `Tree`, parent commit(s), author, timestamp, and message.
4. **Tag:** Annotated pointer to a specific commit (e.g., `v1.4.0`).

### Merge vs. Rebase
- **Fast-Forward Merge:** When `main` has no new commits since `feature` branched, Git simply moves the `main` pointer forward.
- **3-Way Merge:** Finds the **Lowest Common Ancestor (merge base)** of two branches, computes diffs from base to each tip, and creates a merge commit with 2 parents.
- **Rebase (`git rebase main`):** Finds the common ancestor, temporarily saves feature commits as patches, moves the base to `main`'s tip, and reapplies each commit—producing **new commit hashes** and a linear history.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DAG (Directed Acyclic Graph)** | Commit graph where edges point from child commits to parent commits with no cycles. |
| **HEAD** | Symbolic reference pointing to the currently checked-out branch (or directly to a commit in "detached HEAD" state). |
| **3-Way Merge** | Merging two branches using their common ancestor (merge base) plus both branch tips. |
| **Rebase** | Replaying commits from one base commit onto another, rewriting commit hashes for linear history. |
| **Squash** | Combining multiple feature commits into a single clean commit before merging. |
| **Cherry-Pick** | Copying a single specific commit from one branch onto the current branch (useful for hotfixes). |
| **Reflog** | Local log of where `HEAD` and branch pointers used to point; safety net for recovering "lost" commits. |

## 6. Worked Example / Numerical
**Scenario: Merge vs. Rebase Commit Graph**
Initial state: `main` is at `C2 -> C3`. `feature` branched from `C2` and has `F1 -> F2`.
- **Option A (`git merge feature` into `main`):**
  - Merge base = `C2`.
  - Creates `M1` with parents `[C3, F2]`.
  - Commit hashes `F1`, `F2` are **preserved**. History shows parallel branch topology.
- **Option B (`git rebase main` on `feature`, then fast-forward `main`):**
  - Replays `F1`, `F2` onto `C3`, creating new commits `F1'`, `F2'`.
  - `main` fast-forwards to `F2'`.
  - History is strictly linear: `C1 -> C2 -> C3 -> F1' -> F2'`.
  - **Golden Rule of Rebase:** Never rebase commits that have already been pushed to a shared/public branch (`main`) that teammates base work on, because rewriting hashes diverges everyone else's local history.

## 7. Advantages, Disadvantages & Trade-Offs
- **Merge:** *Pros:* Preserves exact historical truth and timestamps, safe on shared branches. *Cons:* Pollutes `git log` with many merge commits in busy repos.
- **Rebase:** *Pros:* Clean linear history, makes `git bisect` and `git log` effortless. *Cons:* Rewrites commit hashes; resolving conflicts per-commit can be tedious if a branch is huge.
- **Squash-and-Merge:** *Pros:* One clean commit per PR on `main` (easy `git revert` of an entire feature). *Cons:* Loses granular per-commit history inside the PR.

## 8. Comparison Table
| Branching Strategy | Long-Lived Branches | Release Cadence | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **GitFlow** | `main`, `develop`, `release/*`, `hotfix/*` | Scheduled / versioned releases (mobile, on-prem) | Strict release isolation & hotfix support | Heavy ceremony, merge hell, slows CI/CD |
| **GitHub Flow** | `main` only (+ short feature branches) | Continuous deployment (web/SaaS) | Simple, PR-driven, always deployable `main` | Less structured for multiple supported versions |
| **Trunk-Based Development (Trunk-Based Dev)** | `main` (trunk) + <1-day branches or direct commits | High-frequency CI/CD (multiple deploys/day) | Minimal merge conflicts, forces small batches & feature flags | Requires strong automated tests & feature-flag discipline |

## 9. Real-World Usage
- **Trunk-Based Development + Feature Flags:** Dominant pattern in high-performing engineering teams (highlighted in DORA *Accelerate* research) because short-lived branches eliminate massive merge conflicts.
- **`git bisect`:** Binary searches commit history ($O(\log N)$ steps) to find the exact commit that broke a test—e.g., searching 1,024 commits takes at most 10 steps.

## 10. Common Misconceptions
1. **"Git stores file diffs (deltas) per commit."** — Conceptually, each commit stores a full snapshot (via tree/blob pointers); packfiles later delta-compress objects on disk for storage efficiency.
2. **"`git reset --hard` permanently destroys commits immediately."** — Unreferenced commits remain in Git's object database until garbage collection (default ~30–90 days) and can be recovered via `git reflog`.
3. **"`git revert` rewrites history."** — `git revert` creates a *new* commit that applies the inverse diff, making it safe for shared `main` branches (unlike `git reset`).

## 11. Quick Revision
- Git models history as an immutable **DAG** of commits (SHA-addressed snapshots: Blob, Tree, Commit, Tag).
- **Branches** are just movable pointers to commits; `HEAD` points to your active branch/commit.
- **Merge** preserves branching topology; **Rebase** replays commits for linear history (never rebase shared public branches).
- **Revert** = safe undo via new commit (public); **Reset** = moves branch pointer backward (local/private).
- **Branching strategies:** GitFlow (versioned releases) vs. GitHub Flow (PRs to `main`) vs. **Trunk-Based Development** (tiny branches + feature flags).
- **1-Minute Spoken Interview Answer:** "Git represents project history as a Directed Acyclic Graph of immutable commit snapshots, where branches are simply movable pointers. When integrating work, a 3-way merge preserves exact branch history by creating a merge commit from the common ancestor, whereas rebase replays your commits onto the target branch for a clean linear history—with the golden rule never to rebase shared public branches because it rewrites commit hashes. For team workflows, high-velocity CI/CD teams prefer Trunk-Based Development or GitHub Flow with short-lived branches and feature flags to avoid long-lived merge conflicts, while GitFlow is reserved for versioned software like mobile apps."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the difference between `git merge` and `git rebase`?</summary>

- **Concise Answer (2–5 sentences):** `git merge` combines two diverging branches by creating a new merge commit with two parents, preserving the exact commit hashes and branching history. `git rebase` takes the commits from your branch and replays them one by one on top of the target branch's tip, creating brand-new commit hashes and a clean, linear history.
- **Go Deeper:** Use rebase (or squash) on your local feature branch before merging; avoid rebasing branches others have already pulled.
- **Likely Follow-Up:** *What happens if you rebase a shared branch anyway?* Teammates' local branches still point to the old hashes, causing duplicated commits or messy force-push conflicts.
- **Common Trap:** Saying "rebase deletes old commits permanently"—the old commits still exist in `reflog` until GC.
</details>

<details>
<summary>2. [Basic] What is the difference between `git revert` and `git reset`?</summary>

- **Concise Answer (2–5 sentences):** `git reset` moves the current branch pointer backward to an earlier commit, rewriting history (and optionally modifying the staging area/working directory with `--soft`, `--mixed`, or `--hard`). `git revert` leaves existing history intact and creates a *new* commit that applies the inverse changes of a target commit.
- **Go Deeper:** Always use `git revert` on shared branches like `main` because it doesn't require force-pushing; use `git reset` only for unpushed local cleanup.
- **Likely Follow-Up:** *What is the difference between `--soft`, `--mixed`, and `--hard` in `git reset`?* `--soft` keeps changes staged; `--mixed` (default) unstages them; `--hard` discards working tree changes too.
- **Common Trap:** Running `git reset --hard` and force-pushing to `main` to undo a bad deploy.
</details>

<details>
<summary>3. [Basic] What is a "detached HEAD" in Git, and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** Normally `HEAD` points to a branch name (like `main`), which in turn points to a commit. A detached `HEAD` occurs when you check out a specific commit hash or tag directly, so `HEAD` points straight to a commit instead of a branch. If you make commits there and switch away, they become unreachable; to save them, simply run `git switch -c <new-branch-name>`.
- **Go Deeper:** Detached `HEAD` is normal and harmless when inspecting old tags or running `git bisect`.
- **Likely Follow-Up:** *How do you recover commits made in detached HEAD if you already switched back to `main`?* Find the commit hash in `git reflog` and create a branch or cherry-pick it.
- **Common Trap:** Panicking and assuming detached `HEAD` is an error state that corrupted the repo.
</details>

<details>
<summary>4. [Intermediate] How does Git perform a 3-way merge, and what causes a merge conflict?</summary>

- **Concise Answer (2–5 sentences):** Git finds the **merge base** (Lowest Common Ancestor commit in the DAG) of the two branches and compares the base snapshot against both branch tips. If only one branch modified a line/region, Git takes that change automatically. A **merge conflict** occurs when *both* branches modified the exact same lines differently (or one modified a file the other deleted), requiring human resolution.
- **Go Deeper:** Even without textual conflicts, *semantic conflicts* can occur (e.g., Branch A renames a function while Branch B adds a new call to the old name)—which is why CI tests must run after merging.
- **Likely Follow-Up:** *How does `git rerere` help with repeated conflicts?* "Reuse recorded resolution" caches how you resolved a conflict so subsequent rebases apply the same fix automatically.
- **Common Trap:** Thinking Git merges by comparing only the two branch tips without the common ancestor.
</details>

<details>
<summary>5. [Intermediate] Compare Trunk-Based Development (Trunk-Based Dev) and GitFlow. Why do DORA metrics favor Trunk-Based Dev?</summary>

- **Concise Answer (2–5 sentences):** GitFlow maintains multiple long-lived branches (`develop`, `release`, `hotfix`, `main`), which delays integration and causes painful merge conflicts. Trunk-Based Development keeps everyone integrating into `main` at least daily via tiny short-lived branches or direct commits, using feature flags to hide incomplete work. DORA research correlates Trunk-Based Dev with higher deployment frequency and lower change failure rates because small batches are easier to test and debug.
- **Go Deeper:** GitFlow still makes sense for software with parallel supported versions (e.g., enterprise on-prem `v2.1` and `v2.2`, or mobile app store review queues).
- **Likely Follow-Up:** *How do you ship incomplete features to `main` safely in Trunk-Based Dev?* Wrap them in runtime **feature flags** (branch by abstraction) toggled off in production until ready.
- **Common Trap:** Thinking Trunk-Based Dev means pushing untested code directly to production without PRs or CI gates.
</details>

<details>
<summary>6. [Intermediate] Explain `git fetch` vs. `git pull`.</summary>

- **Concise Answer (2–5 sentences):** `git fetch` downloads new commits, branches, and tags from the remote repository into your local remote-tracking branches (like `origin/main`) without touching your working directory or local branches. `git pull` is a shorthand that runs `git fetch` followed immediately by `git merge` (or `git rebase` with `--rebase`) into your current branch.
- **Go Deeper:** Running `git fetch` first lets you inspect incoming changes (`git log HEAD..origin/main`) before integrating them.
- **Likely Follow-Up:** *Why do many teams prefer `git pull --rebase`?* It prevents unnecessary local merge commits like "Merge branch 'main' of ..." when you have unpushed local commits.
- **Common Trap:** Assuming `git fetch` updates your local working files.
</details>

<details>
<summary>7. [Advanced] How does `git bisect` work, and how can it be automated?</summary>

- **Concise Answer (2–5 sentences):** `git bisect` performs a binary search across the commit DAG between a known `good` commit and a `bad` commit to locate the exact commit that introduced a regression in $O(\log N)$ steps. You can automate it with `git bisect run <test-script>`, where Git checks out each midpoint commit, runs the script, and uses its exit code (`0` = good, non-zero = bad) until the culprit commit is isolated.
- **Go Deeper:** Linear history (from rebase or squash-merge) makes `git bisect` cleaner because every tested commit represents a complete, buildable change.
- **Likely Follow-Up:** *What if a midpoint commit doesn't compile?* Return exit code `125` in the script (or run `git bisect skip`) so Git tests an adjacent commit.
- **Common Trap:** Manually checking out random commits one by one in $O(N)$ time.
</details>

<details>
<summary>8. [Advanced] You accidentally committed an API secret to a feature branch and pushed it. How do you remediate it?</summary>

- **Concise Answer (2–5 sentences):** First and foremost, **revoke and rotate the secret immediately**, because any pushed commit may already be cached, mirrored, or scraped. Second, remove it from branch history before merging (e.g., `git filter-repo` or interactive rebase) and force-push with `--force-with-lease`. Never rely solely on a follow-up commit that deletes the line, as the secret remains in prior commit history.
- **Go Deeper:** Add pre-commit secret scanners (e.g., gitleaks/trufflehog) and CI secret scanning to block future leaks before push.
- **Likely Follow-Up:** *Why `--force-with-lease` instead of `--force`?* `--force-with-lease` aborts if someone else pushed new commits you haven't fetched yet, preventing accidental overwrites.
- **Common Trap:** Thinking rewriting Git history alone is enough without rotating the exposed credential.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A repo has 512 commits between `v1.0` (working) and `HEAD` (broken). At most how many test runs does `git bisect` need to find the exact breaking commit?
- **Solution:** $\lceil \log_2(512) \rceil = 9$ steps (plus 1 if boundaries are verified), compared to up to 512 linear checks.

**Problem 2:** You are on `feature/pay` with 3 messy commits (`WIP`, `fix typo`, `done`) and `main` has moved ahead by 2 commits. Write the conceptual workflow to produce 1 clean commit on top of the latest `main`.
- **Solution:** Run `git fetch origin`, then `git rebase -i origin/main` (squashing the 3 commits into 1 clean commit and resolving any conflicts against `main`), verify tests pass, and merge via fast-forward or PR.

## 14. Further Reading
- [Pro Git Book (Official, Free Online)](https://git-scm.com/book/en/v2)
- [Atlassian — Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)

---
**Navigation:** [Previous: Software Testing Levels & Techniques](./04-software-testing-levels-and-techniques.md) | [Module Index](./README.md) | [Next: CI/CD Concepts](./06-ci-cd-concepts.md)
