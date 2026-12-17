---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: storage
status: accepted
source: commit ae0de47 "Audit fixes" (2026-06-22)
---
All writes go through one read/write connection and one `asyncio.Lock`, in a unit of work that commits on success and rolls back on any error.

Why: MCP calls can interleave. Without the lock, one call's commit could carry half of another call's writes, and a change could commit without its audit row.
