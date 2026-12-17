---
paths:
  - "src/services/accounts.py"
  - "src/domain/**"
---
# Chart of accounts: read before changing
- Five account types only. Normal side is derived from the type; callers never set it.
- Balances are positive on the account's normal side.
- Account lookup order is id, then code, then name (case ignored). Keep it deterministic.
- Codes are unique; names are unique ignoring case. Duplicates raise ConflictError.
- Posting to an archived account is refused; reports skip archived accounts.
- The ledger's running balance starts from full history even when date_from is set.
Full context: docs/areas/chart-of-accounts.md
