---
paths:
  - "src/services/ledger.py"
---
# Journal: read before changing
- A transaction needs 2+ lines and debits == credits. This check lives only in LedgerService.post.
- amount_minor must be a positive int; bool is refused.
- Transactions and entry lines are never updated or deleted. Only mark_reversed updates, once.
- Corrections are contra reversals. One reversal per transaction; a reversal cannot be reversed.
- A reversal is dated at the original's txn_date, never today.
- Every write appends its audit row inside the same unit of work.
- Weakening any of these needs Sahil's sign-off, a reason and tests.
Full context: docs/areas/journal.md
