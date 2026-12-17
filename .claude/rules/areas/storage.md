---
paths:
  - "scripts/**"
  - "src/repositories/**"
  - "src/infrastructure/**"
  - "src/container.py"
  - "src/config.py"
---
# Storage: read before changing
- Only src/repositories/ writes SQL. Services use the protocols.
- Writes run in one unit of work under one lock: commit on success, roll back on error.
- The schema cannot enforce balanced postings; never insert ledger rows outside LedgerService (seed.py is the checked exception).
- seed.py deletes and rebuilds the database. Never point it at real books.
- No migrations exist: a schema change needs a re-seed or a hand migration.
- OPENLEDGER_DB is read at import time; close the container at exit or aiosqlite hangs.
- requirements.txt mirrors pyproject runtime dependencies.
Full context: docs/areas/storage.md
