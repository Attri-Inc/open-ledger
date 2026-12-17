---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: journal
status: accepted
source: VISION.md principle 1 and CHANGELOG 0.1.0; initial commit ea3509b
---
A transaction is saved only if it has at least two lines and its debits equal its credits.
The check lives in the service layer (`LedgerService.post`), inside the same database transaction as the write.

Why: this is the core promise of a double-entry ledger. SQLite cannot express "sum of debits equals sum of credits" as a `CHECK` constraint, so the database alone cannot enforce it. Every caller (MCP today, REST later) must go through the service so they cannot diverge.
