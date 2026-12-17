---
paths:
  - "src/mcp_server.py"
  - "src/services/query.py"
  - "src/serialization.py"
  - "run_mcp.py"
  - "Dockerfile"
  - "docker-compose.yml"
---
# Agent tools: read before changing
- Tools hold no business rules: call a service, return JSON.
- Domain errors return {"error": "..."}; do not raise to the agent.
- run_query: SELECT/WITH only, whole-word write blocklist, and (by ruling) a query_only connection. The connection is missing today: see docs/open-questions.md.
- SSE (port 8791) stays bound to 127.0.0.1; there is no auth in v0.1.
- Tool count "15" is repeated in README, VISION, CHANGELOG, docs/claude-connector.md.
- Add every new tool to scripts/smoke_test.py.
Full context: docs/areas/agent-tools.md
