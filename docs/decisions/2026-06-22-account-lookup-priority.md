---
date: 2026-06-22
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: chart-of-accounts
status: accepted
source: commit ae0de47 "Audit fixes" (2026-06-22); test test_resolve_account_priority_is_deterministic
---
Wherever a tool takes an account, it accepts an id, a code or a name. If more than one account matches, the id match wins, then the code match, then the name match. Name matching ignores case.

Why: agents refer to accounts by name ("Bank") or code ("1010"). Before this, the match was not deterministic, so a code that looked like another account's name could hit the wrong account.
