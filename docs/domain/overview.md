# Overview

OpenLedger is Attri's open-source, local-first double-entry accounting ledger
(Apache 2.0, v0.1.0). It keeps one set of books in a SQLite file on the operator's
machine and offers them through an MCP server. AI agents and people read and write
the same books through the same 15 tools.

It is part of a family of local-first agent services: open-crm (memory), openwatch
(observability) and OpenLedger (money).

## Who uses it

- Agents that do operational finance work: recording sales, paying bills, moving
  money between accounts, answering "how much cash do we have?".
- People who use Claude Desktop, Claude Code or Cowork with the OpenLedger connector.
- Developers who self-host it as a system of record for agents.

There is no outside client. Sahil Khirsaria builds it and makes the product calls.

## What it promises

Five principles from VISION.md shape every rule in this knowledge base:

1. Correct by construction: balanced postings and integer cents ([journal](../areas/journal.md), [money](../areas/money.md)).
2. Immutable, not editable: corrections are reversals ([journal](../areas/journal.md)).
3. Agent-callable from day one: every action is a tool ([agent tools](../areas/agent-tools.md)).
4. Auditable: every change has an audit row written with it ([audit log](../areas/audit-log.md)).
5. Local-first: SQLite and one Python process; no data leaves the machine.

## What it is not, in v0.1

No multiple currencies, no multiple tenants, no tax or invoicing, no period close and
no bank feeds ([decision](../decisions/2026-06-16-v0-1-scope-limits.md)).

## Roadmap

- v0.2: REST API twin of every tool (FastAPI, port 8790); API keys with read, write
  and admin roles; the audit actor from the signed-in caller; optimistic locking and
  idempotency keys.
- v0.3: React and TypeScript front end on the REST API; hash-chained audit log.
- v1.0: Postgres option; fiscal periods and closing entries; stable schema.

The repo has had no commits since 30 June 2026.
