---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: money
status: accepted
source: commit ae0de47 "Audit fixes" (2026-06-22)
---
Every amount shown to a person or agent is formatted by `src/money.py::format_minor`, which uses integer `divmod` only. The seed script uses the same function.

Why: the service code and the seed script each formatted money their own way, so rounding could differ. One formatter makes display identical everywhere.
