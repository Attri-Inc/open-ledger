---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: audit-log
status: accepted
source: VISION.md principle 4 and CHANGELOG 0.1.0; initial commit ea3509b
---
Every change to the books writes exactly one audit row, in the same database transaction as the change. The audit log is append-only.

Why: the audit trail must never be ahead of or behind the ledger. If the change rolls back, its audit row rolls back too. A transfer once wrote two audit rows by committing twice; the 2026-06-22 audit fix made it one atomic row.
