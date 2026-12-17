---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: journal
status: accepted
source: VISION.md principle 2 and CHANGELOG 0.1.0; initial commit ea3509b
---
Posted transactions and entry lines are never updated or deleted. A mistake is corrected with `reverse_transaction`, which posts a contra transaction that flips every line. The original stays and is marked `reversed`.
A transaction can be reversed once. A reversal cannot itself be reversed.

Why: "the ledger is a ledger". Agents and people must be able to trace every change, and nothing a mistake touched may vanish. The only field ever updated on a transaction is `status` and `reversed_by_id`, set once.
