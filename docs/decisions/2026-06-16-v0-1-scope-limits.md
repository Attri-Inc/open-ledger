---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: none
status: accepted
source: VISION.md "What OpenLedger is not (v0.1)"
---
v0.1 is deliberately limited: one base currency per deployment with no FX, one set of books per deployment (not multi-tenant), no tax, invoicing, AR/AP aging or period close, and no bank feeds. Transactions are posted explicitly.

Why: keep the core small and correct first. REST, auth, Postgres and period close are on the roadmap (v0.2 to v1.0).
