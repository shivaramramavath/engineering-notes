# Last-Write-Wins (LWW) vs Versioned Writes

> **Intent:** Know when blind `UPDATE ... WHERE id = :id` (Last-Write-Wins) is acceptable vs when `version` / CAS is mandatory.

| Scenario | Safe with LWW? | Why |
| :--- | :---: | :--- |
| **User profile bio / theme preference** | Usually Yes | Single owner, low concurrent-edit conflict |
| **Collaborative document / CMS / ticket status** | **No** | Two editors silently overwrite each other's work |
| **Balances, stock, permissions** | **Never** | Causes overselling, double-spend, or privilege drift |
