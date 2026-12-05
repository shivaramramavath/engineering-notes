# Optimistic vs Pessimistic Locking Decision Guide

| Dimension | Optimistic (`version` / `ETag`) | Pessimistic (`SELECT ... FOR UPDATE`) |
| :--- | :--- | :--- |
| **Contention** | Low–Moderate | High (hot inventory, seat holds) |
| **Across HTTP `GET -> edit -> PUT`** | **Yes** (`If-Match` / `version`) | **Never** hold DB locks across HTTP requests! |
| **Failure Mode** | `409`/`412` conflict → retry or merge | Lock wait timeouts / deadlocks |
