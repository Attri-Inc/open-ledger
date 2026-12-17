---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Agent tools

The MCP (Model Context Protocol) server is how Claude and other agents use the books.
It offers 15 tools: reads, safe writes, reports, the audit log, and a read-only SQL
escape hatch. People and agents use the same tools under the same rules
([why](../decisions/2026-06-16-every-action-is-an-mcp-tool.md)).

## The 15 tools

| Group | Tools |
|---|---|
| Accounts | `list_accounts`, `get_account`, `get_balance`, `get_account_ledger`, `create_account` |
| Journal | `get_transaction`, `search_transactions`, `post_transaction`, `transfer_funds`, `reverse_transaction` |
| Reports | `get_trial_balance`, `get_profit_loss`, `get_balance_sheet` |
| Audit | `get_audit_log` |
| Escape hatch | `run_query` |

The count "15" appears in the README, VISION, CHANGELOG and the connector guide.
Update them all when the tool list changes.

## How tools behave

- Tools hold no business rules. Each calls a service and returns JSON.
- A domain error (not found, invalid input, conflict) comes back as
  `{"error": "<message>"}`, not as an exception. Agents read the message and retry.
- A read that finds nothing also returns the error envelope.
- Each tool's docstring is what the agent sees. It says what the tool does, the units,
  and example questions. Keep "amount_minor is integer cents" in every money tool.

## run_query

- Takes raw SQL from the agent. Only queries starting with `SELECT` or `WITH` pass.
  Write keywords (INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, ATTACH, DETACH, REPLACE,
  VACUUM, REINDEX) are refused as whole words, so `created_at` is fine.
- The ruling is that it also runs on a separate read-only connection
  (`PRAGMA query_only=ON`), so the engine refuses writes
  ([why](../decisions/2026-06-22-run-query-read-only-connection.md)).
  **The code does not do this today.** See open questions.
- Results are cut to the first 500 rows without saying so.
- The whole-word filter also refuses SQLite's `replace()` string function.

## Transports and running

- stdio is the default, for Claude Desktop and Claude Code (`python run_mcp.py`).
- SSE runs on port 8791 (`MCP_TRANSPORT=sse`). Docker Compose publishes it on
  127.0.0.1 only ([why](../decisions/2026-06-16-sse-bound-to-localhost.md)).
- There is no authentication in v0.1. Anyone who can reach the server can post.

## If you are changing this

- Put new rules in a service, not in `src/mcp_server.py`.
- A new write tool must use the domain error envelope and write an audit row
  ([audit log](audit-log.md)).
- Never widen `run_query` to writes. Restore the read-only connection before relying
  on it.
- Never publish the SSE port beyond localhost until v0.2 auth exists.
- `scripts/smoke_test.py` calls every tool by name. Add new tools to it; CI runs it.
