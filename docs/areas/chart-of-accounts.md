---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Chart of accounts

The list of accounts the books post to: cash, bank, payables, equity, revenue and
expense accounts. Each account has a code, a name, a type and a normal side. Agents
list accounts, read balances and ledgers, and add new accounts.

## Account types and normal side

- Five types: asset, liability, equity, income, expense. Nothing else is accepted.
- Asset and expense are debit-normal. Liability, equity and income are credit-normal.
- The normal side comes from the type at creation. Callers never set it
  ([why](../decisions/2026-06-16-normal-side-derived-from-type.md)).
- A balance is shown positive on the account's normal side. A negative balance means
  the account is on its "wrong" side, such as an overdrawn bank account.
- Adding a type is a data change in `src/domain/constants.py`, not new branches.

## Codes and names

- Codes and names are both unique. Names are unique ignoring case ("bank" clashes with
  "Bank"). A duplicate returns a conflict error.
- The seeded chart uses four-digit codes grouped by type: 1xxx assets, 2xxx liabilities,
  3xxx equity, 4xxx income, 5xxx expenses. This is a convention, not enforced.

## Finding an account

Every tool that takes an account accepts an id, a code or a name. If several match,
id wins, then code, then name (case ignored)
([why](../decisions/2026-06-22-account-lookup-priority.md)).

## Balances and the account ledger

- `get_balance` takes an optional `as_of` date. It counts every entry line dated on or
  before it, reversed transactions included. A reversed pair nets to zero because the
  reversal carries the original's date (see [journal](journal.md)).
- `get_account_ledger` lists each entry line with a running balance. When `date_from`
  is set, the running balance still starts from the account's full history, so the
  first row shows the true balance, not zero. `limit` keeps the most recent rows.

## Archived accounts

- An account has an `is_archived` flag. No tool sets it in v0.1; only direct database
  work can.
- Posting to an archived account is refused.
- `list_accounts` hides archived accounts unless `include_archived` is true.
- The trial balance and the balance sheet skip archived accounts. An archived account
  that still holds a balance would make them stop balancing. See open questions.

## If you are changing this

- Do not let callers pass `normal_side`. Derive it from the type.
- Keep the lookup order id, code, name. Agents rely on "1010" meaning the account
  coded 1010, even if another account is named "1010".
- Before adding an archive tool, decide what happens to a non-zero balance. Ask Sahil.
- The tests assume exactly 10 seeded accounts and codes 1000 to 5100. Changing the
  seed chart breaks them.
