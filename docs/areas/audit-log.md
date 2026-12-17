---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Audit log

An append-only record of every change to the books: who did it, what they did, to
which object, and when. Agents read it to answer "who did what?" and "what was
reversed recently, and why?".

## Rules

- Every change writes exactly one audit row, in the same database transaction as
  the change. If the change fails, no audit row is written
  ([why](../decisions/2026-06-16-audit-row-in-same-transaction.md)).
- Audit rows are never updated or deleted. No tool or service can do so.
- Actions in use: `create_account`, `post_transaction`, `transfer_funds`,
  `reverse_transaction`, and `seed` from the seed script.
- For a reversal, the row points at the new reversal transaction. Its details name
  the original and the reason.
- `get_audit_log` lists newest first, with filters by action and actor.

## Actor

In v0.1 there is no login, so the actor is always `mcp`. The v0.2 roadmap adds API
keys, and the actor will then come from the signed-in caller. Until then the audit
log cannot tell two agents or people apart.

## If you are changing this

- A new write use case must append its audit row inside the same unit of work as the
  change ([storage](storage.md)). Never commit the change and the audit row separately.
- Do not add a tool that edits or deletes audit rows.
- A tamper-evident hash chain is on the v0.3 roadmap. Do not add one without asking
  Sahil; it changes the schema.
