---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: journal
status: accepted
source: commit ae0de47 "Audit fixes" (2026-06-22)
---
A reversal is dated at the original transaction's `txn_date`, not at the day it was made.

Why: before this, an "as of" report for a past date still showed the reversed transaction as live. Dating the contra at the original date makes the pair net to zero on every date.
