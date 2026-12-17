---
owners: [Sahil Khirsaria]
last_verified: 2026-12-17
---
# Reports

The three standard financial statements: trial balance, profit and loss, and balance
sheet. Agents use them to answer "are the books balanced?", "did we make money in
January?" and "what is our financial position?".

## Trial balance

- One row per non-archived account. Each account's net amount goes in the debit
  column or the credit column, never both.
- `as_of` limits it to lines dated on or before that date.
- `balanced` is true when total debits equal total credits. With every posting
  balanced, it should always be true.

## Profit and loss

- Income minus expenses over `date_from` to `date_to`, both inclusive. Either can be
  left open ("beginning", "latest").
- Accounts with no lines in the period do not appear.

## Balance sheet

- Assets, liabilities and equity from the beginning up to `as_of`.
- Equity includes a "Current Earnings" line: all income minus all expenses to date
  ([why](../decisions/2026-06-16-balance-sheet-current-earnings.md)).
- `equation_holds` is true when assets equal liabilities plus equity, including
  Current Earnings.

## Rules shared by all reports

- Reports only read. They get an account reader and cannot write
  ([why](../decisions/2026-06-22-layered-architecture.md)).
- Reversed transactions stay in. They net to zero with their reversal, which has the
  same date ([journal](journal.md)).
- Archived accounts are left out. See [chart of accounts](chart-of-accounts.md).
- Every amount is shown in both cents and formatted text ([money](money.md)).

## If you are changing this

- A new report is a new class in `src/services/reports.py` and a new method on
  `ReportService`. Existing reports do not change.
- Do not drop the Current Earnings line until a period close exists (v1.0 roadmap).
  Without it the balance sheet will not balance.
- The tests check exact January figures from the seed: income $4,000.00, expenses
  $4,800.00, net -$800.00. Changing the seed's January data breaks them.
