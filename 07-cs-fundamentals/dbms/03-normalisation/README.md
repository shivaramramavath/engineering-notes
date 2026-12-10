# Module 03: Normalisation (`03-normalisation/`)

> **Scope:** Functional dependencies, attribute closure, Armstrong's axioms, candidate key discovery, normal forms (1NF, 2NF, 3NF, BCNF, 4NF, 5NF), lossless-join and dependency-preserving decomposition, canonical/minimal cover, and practical denormalisation.

---

## Contents

| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Functional Dependencies & Attribute Closure](./00-functional-dependencies-and-closure.md) | Beginner | Editorial judgement: Core | Complete |
| 01 | [Armstrong's Axioms](./01-armstrong-axioms.md) | Beginner | Editorial judgement: Common | Complete |
| 02 | [Finding Candidate Keys](./02-finding-candidate-keys.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [1NF, 2NF, 3NF, and BCNF](./03-1nf-2nf-3nf-bcnf.md) | Intermediate | Editorial judgement: Core | Complete |
| 04 | [Multi-Valued Dependencies, 4NF, and 5NF](./04-mvd-4nf-and-5nf-overview.md) | Advanced | Editorial judgement: Common | Complete |
| 05 | [Lossless-Join & Dependency Preservation](./05-lossless-join-and-dependency-preservation.md) | Intermediate | Editorial judgement: Core | Complete |
| 06 | [Canonical Cover & Minimal Cover](./06-canonical-cover-and-minimal-cover.md) | Intermediate | Editorial judgement: Common | Complete |
| 07 | [Denormalisation & When to Use It](./07-denormalisation-and-when-to-use.md) | Intermediate | Editorial judgement: Core | Complete |

---

## Learning Outcomes

By the end of this module, you will be able to:
1. Compute attribute closures ($X^+$) and functional dependency closures ($F^+$) systematically.
2. Apply Armstrong's axioms (and derived rules) to prove implied functional dependencies.
3. Find all candidate keys and classify prime vs. non-prime attributes for any relation schema.
4. Diagnose update, insertion, and deletion anomalies and normalise schemas through 1NF, 2NF, 3NF, BCNF, 4NF, and 5NF.
5. Contrast 3NF and BCNF precisely, including the trade-off between dependency preservation and full redundancy elimination.
6. Verify lossless-join (binary and Chase test) and dependency-preserving decompositions.
7. Compute a canonical/minimal cover $F_c$ and use Bernstein's algorithm for lossless, dependency-preserving 3NF synthesis.
8. Decide when and how to denormalise safely in read-heavy OLTP or analytical workloads.

---

## Prerequisites

- [Module 01: ER & Relational Model](../01-er-and-relational-model/README.md) (relations, tuples, attributes, superkeys, primary keys).
- [Module 02: SQL Essentials](../02-sql-essentials/README.md) (joins, constraints, foreign keys).

---

**Next Module:** [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md)
