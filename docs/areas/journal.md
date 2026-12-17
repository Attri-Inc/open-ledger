---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Journal

The journal holds every transaction: a date, a description and two or more entry
lines that debit and credit accounts. Agents post transactions, move money between
accounts, and undo mistakes with reversals. Nothing posted is ever edited or deleted.

## Posting a transaction

A transaction is saved only when all of these hold
([why](../decisions/2026-06-16-balanced-postings-enforced-in-service.md)):

- At least two entry lines.
- Each line's direction is `debit` or `credit`.
- Each `amount_minor` is a positive integer in cents. `true` and `false` are refused,
  because Python treats them as 1 and 0 ([money](money.md)).
- Each line's account exists and is not archived.
- `txn_date` is a real date in `YYYY-MM-DD` form.
- Total debits equal total credits.

These checks run in `LedgerService.post`, which is the only place they live. The
database cannot check the balance rule itself. Inserting rows any other way skips
every check.

Each transaction records who made it (`created_by`) and where it came from
(`source`: api, mcp, ui, seed or import). In v0.1 every write comes from MCP and the
actor is always `mcp` ([audit log](audit-log.md)).

## Transfers

`transfer_funds` is a shortcut for a two-line posting. It credits the source account
and debits the destination, with reference `TRF`. A transfer to the same account is
refused. It writes one `transfer_funds` audit row, not a `post_transaction` row.

## Reversals

- Posted transactions are immutable. A mistake is undone with `reverse_transaction`
  ([why](../decisions/2026-06-16-postings-immutable-reverse-by-contra.md)).
- The reversal is a new transaction that flips every line of the original. It links
  back through `reverses_id`. The original is kept and marked `reversed`, with
  `reversed_by_id` pointing at the reversal.
- A transaction can be reversed once. A reversal cannot be reversed. The schema
  backs the first rule with a unique `reverses_id`.
- The reversal is dated at the original's date, not today
  ([why](../decisions/2026-06-22-reversal-dated-at-original-date.md)). So an "as of"
  report for a past date changes once a reversal is made. That is intended.
- A reason is required. It goes into the reversal's description and the audit row.
- To correct an amount, reverse the transaction and post a new, correct one.

## Searching

`search_transactions` filters by text (description or reference), date range,
account and status (`posted` or `reversed`). Results are newest first. Each row
carries its debit total and line count.

## If you are changing this

- Never add an update or delete path for transactions or entry lines. The only
  update allowed is marking an original as reversed, once.
- Keep every balance check in `LedgerService.post`. A REST API (planned for v0.2)
  must call the same service, not write SQL.
- Do not date reversals "today". It breaks historical reports.
- The reversal's `source` is always `mcp`. Revisit this when REST arrives.
- Weakening any rule here needs Sahil's sign-off, a stated reason and tests
  (CONTRIBUTING.md).
