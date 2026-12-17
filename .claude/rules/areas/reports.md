---
paths:
  - "src/services/reports.py"
---
# Reports: read before changing
- Reports only read: they get an AccountReader and must not write.
- The balance sheet's equity includes a Current Earnings line (income minus expenses). Keep it until period close exists.
- Trial balance puts each account's net in one column; `balanced` must stay a real check.
- Archived accounts are excluded from every report.
- Tests assert exact January seed figures (income 400000, expenses 480000 cents).
Full context: docs/areas/reports.md
