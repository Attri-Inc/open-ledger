---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: agent-tools
status: accepted
source: commit ae0de47 "Audit fixes" (2026-06-22); SECURITY.md
---
`run_query` accepts only queries that start with `SELECT` or `WITH`, rejects write keywords as whole words, and runs on a separate connection opened with `PRAGMA query_only=ON`, so the database engine itself refuses writes.

Why: `run_query` takes raw SQL from an agent. A keyword filter alone can be bypassed; the engine-level read-only connection is the real guard. Whole-word matching stops false rejects such as the column `created_at`.
