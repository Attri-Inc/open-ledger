---
paths:
  - "src/services/audit.py"
---
# Audit log: read before changing
- Every change writes exactly one audit row in the same database transaction.
- The audit log is append-only: no update or delete path, ever.
- Actor is always "mcp" until v0.2 auth.
Full context: docs/areas/audit-log.md
