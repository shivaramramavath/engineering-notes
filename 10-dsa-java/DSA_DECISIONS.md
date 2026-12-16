# DSA with Java — Architectural & Curriculum Decisions (`DSA_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Rejected |
| :--- | :--- | :--- | :--- |
| `DSA-ADR-001` | Track located at `10-dsa-java/` | `09-system-design/` is the highest numbered top-level folder in use. | Unnumbered `dsa-java/` (breaks repo numeric ordering). |
| `DSA-ADR-002` | Baseline JDK 25 LTS (`25.0.1`) with Java 17+ compatible core templates | Local JDK is `25.0.1 LTS`; marking Java 21+ APIs (`SequencedCollection` JEP 431) with Java 17 alternatives keeps notes usable on both LTS versions. | Java 8/11 (misses records, enhanced switch, `SequencedCollection`). |
| `DSA-ADR-003` | Single shared `dsa` toolbox package in `01-java-toolbox/00-shared-classes.md` | Avoids repeating `ListNode`, `TreeNode`, `Pair`, `DSU`, `Trie` definitions across 100+ notes. | Redefining helper classes in every note. |
| `DSA-ADR-004` | Verification harness in `E:\Learning\dsa-java-scratch\` | Enforces strict Markdown-only policy inside `10-dsa-java/` while proving every template and problem via unit tests, brute-force randomized stress tests, and max-constraint timing checks. | Storing `.java` files inside the repository. |
| `DSA-ADR-005` | `01-languages/java/27-dsa/README.md` gets a non-destructive "superseded by `10-dsa-java`" banner | Preserves all existing user notes per safety rules while directing learners to the canonical track. | Deleting or overwriting `01-languages/java/27-dsa/`. |
