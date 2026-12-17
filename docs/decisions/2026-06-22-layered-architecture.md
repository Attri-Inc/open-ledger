---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: storage
status: accepted
source: commit 5b4b8df "Refactor to layered SOLID architecture" (2026-06-22)
---
Only `src/repositories/` writes SQL. Services hold every business rule and depend on repository protocols, never on aiosqlite. `src/container.py` is the one place concrete classes are wired. Reports receive only an account reader, so they cannot write.

Why: a Postgres backend is on the v1.0 roadmap. With this split, swapping the database touches only `repositories/` and `container.py`.
