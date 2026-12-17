---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Storage

How the books are kept on disk: one SQLite file, the schema, the layers that touch
it, and the seed data used for development and tests.

## Layers

- Only `src/repositories/sqlite.py` writes SQL. Services hold the business rules and
  depend on the protocols in `src/repositories/protocols.py`
  ([why](../decisions/2026-06-22-layered-architecture.md)).
- `src/container.py` wires the SQLite classes into the services. It builds one
  process-wide container when it is imported.
- Swapping to Postgres (v1.0 roadmap) should touch only `repositories/` and
  `container.py`.

## Writes and transactions

- Each write use case runs in one unit of work: one connection, one lock, commit on
  success, roll back on any error
  ([why](../decisions/2026-06-22-writes-serialized-by-one-lock.md)).
- Connections use WAL mode and enforce foreign keys.
- `Database.readonly()` opens a `query_only` connection, but nothing calls it today.
  All reads use the read/write connection. See [agent tools](agent-tools.md).

## Schema

- Tables: `accounts`, `transactions`, `entry_lines`, `audit_log`, `org_settings`.
  The canonical definition is `scripts/schema.sql`.
- The schema enforces types, directions, positive amounts, one reversal per
  transaction, and a single `org_settings` row. It cannot enforce balanced postings;
  the service does ([journal](journal.md)).
- Foreign keys use `ON DELETE RESTRICT`, so accounts with lines cannot be deleted.
- There is no migration tool. The schema is applied only by the seed script, on a
  fresh file. A schema change means re-seeding, or a hand-written migration for any
  real books.
- The comment at the top of `schema.sql` names `db.post_transaction`. That moved to
  `LedgerService.post` in the June refactor.

## Configuration

- `OPENLEDGER_DB` (default `./data/openledger.db`), `MCP_TRANSPORT`, `MCP_PORT`.
- There is no `.env` loading. Export variables in the shell.
- The database path is read at import time. Set `OPENLEDGER_DB` before anything
  imports `src`.

## Seed data

- `python scripts/seed.py` deletes the target database and rebuilds it: 10 accounts,
  January demo data plus recent monthly activity, one reversal, and audit rows. It
  fails loudly if the seeded books do not balance.
- The seed writes SQL directly, so the service checks do not run. Its own balance
  check is the guard.
- Tests and the CI smoke test seed a throwaway database. Their exact figures come
  from the seed ([reports](reports.md)).

## If you are changing this

- Never run `seed.py` against real books. It deletes the file first.
- Keep SQL out of services and tools.
- Close the container's connections at exit. aiosqlite threads are not daemon
  threads, so a missed close hangs the process (see `tests/conftest.py`).
- `requirements.txt` mirrors the runtime dependencies in `pyproject.toml`. Change both.
