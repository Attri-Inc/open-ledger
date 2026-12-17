---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: agent-tools
status: accepted
source: initial commit ea3509b; docker-compose.yml
---
The default transport is stdio. When run as an SSE server (port 8791), Docker Compose publishes it on 127.0.0.1 only, never on the local network.

Why: v0.1 has no authentication. Anyone who can reach the port can post transactions, so it must stay on the operator's machine.
