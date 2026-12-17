---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Money

How amounts are stored and shown. Every amount in OpenLedger is a whole number of
cents. One function turns cents into text for people and agents.

## Rules

- Amounts are integer minor units (cents): 100 means $1.00. They are stored, passed
  and summed as integers. There is no float anywhere
  ([why](../decisions/2026-06-16-money-as-integer-cents.md)).
- Tool inputs take `amount_minor`. Tool outputs give both `*_minor` (the integer) and
  a formatted string, such as `balance_minor` and `balance`.
- Entry-line amounts are always positive. The direction (debit or credit) carries the
  sign. The database refuses zero or negative amounts.
- All display goes through `format_minor` in `src/money.py`. It uses integer `divmod`,
  so `-12345` becomes `-$123.45` with no rounding
  ([why](../decisions/2026-06-22-one-integer-money-formatter.md)).

## Currency

- One base currency per deployment, with no conversion
  ([v0.1 scope](../decisions/2026-06-16-v0-1-scope-limits.md)).
- `org_settings.base_currency` is stored (seeded as `USD`) but no code reads it.
  `format_minor` always prints `$` and two decimals. See open questions.

## If you are changing this

- Never parse or compute money as float, including in seed data and tests. Write
  `5_000` for $50.00.
- Never format money by hand. Call `format_minor`, so every layer rounds the same way.
- A currency with no cents or three decimals would need `format_minor` to change.
  That is a product decision for Sahil.
