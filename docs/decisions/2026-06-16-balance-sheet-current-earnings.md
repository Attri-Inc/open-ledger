---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: reports
status: accepted
source: initial commit ea3509b; src/services/reports.py
---
The balance sheet adds a "Current Earnings" line to equity: all income minus all expenses up to the as-of date. The equation check (`equation_holds`) uses equity including that line.

Why: v0.1 has no fiscal-period close, so profit never moves into a retained-earnings account. Without this line the balance sheet would not balance.
