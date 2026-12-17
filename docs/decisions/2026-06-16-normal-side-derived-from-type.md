---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: chart-of-accounts
status: accepted
source: initial commit ea3509b; src/domain/constants.py
---
There are five account types. Asset and expense are debit-normal. Liability, equity and income are credit-normal. The normal side is derived from the type when the account is created; callers never set it. Balances are shown positive on the normal side.

Why: this is standard double-entry practice. Deriving it removes a way for an agent to create an account that reports with the wrong sign.
