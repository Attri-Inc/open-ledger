# OpenLedger

Attri's open-source, local-first double-entry accounting ledger. Books live in one
SQLite file and are offered to AI agents through an MCP server with 15 tools. Python
3.11+, aiosqlite with raw SQL (no ORM), FastMCP. There is no outside client; Sahil
Khirsaria makes the product calls.

## Code instructions

Setup and run:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python scripts/seed.py          # deletes and rebuilds ./data/openledger.db
python run_mcp.py               # stdio MCP server
MCP_TRANSPORT=sse python run_mcp.py   # SSE on :8791
```

Checks (the same ones CI runs, on Python 3.11 and 3.12):

```bash
ruff check . && ruff format --check .
mypy . --ignore-missing-imports
pytest -q
python scripts/seed.py && python scripts/smoke_test.py
docker build -t openledger:ci .
```

Conventions:

- Layers: `mcp_server.py` (transport) calls `services/` (all rules), which call
  `repositories/` (all SQL). Wire new classes in `container.py`.
- Ruff, line length 100. Type hints throughout; mypy must pass.
- One logical change per PR. Add tests for behaviour changes.
- Add a line to `CHANGELOG.md` under `[Unreleased]`.
- Keep `requirements.txt` in step with runtime dependencies in `pyproject.toml`.
- New or changed tools: update the README tool table and `docs/claude-connector.md`.

## Knowledge base

@docs/INDEX.md
