# Glossary

Terms used in OpenLedger and what they map to in the code.

| Term | Means | In the code |
|---|---|---|
| Books | The whole ledger of one deployment | One SQLite file (`OPENLEDGER_DB`) |
| Chart of accounts | The list of accounts | `accounts` table, `AccountService` |
| Normal side | The side (debit or credit) on which an account's balance is positive | `accounts.normal_side`, `NORMAL_SIDE` in `src/domain/constants.py` |
| Transaction, journal entry, posting | A dated, balanced set of entry lines | `transactions` table, `LedgerService.post` |
| Entry line | One debit or credit to one account | `entry_lines` table |
| Minor units, cents | Integer amount where 100 = $1.00 | `amount_minor`, `*_minor` fields |
| Transfer | Two-line posting that moves money from one account to another | `transfer_funds`, `LedgerService.transfer` |
| Reversal, contra posting | A new transaction that flips every line of an earlier one | `reverse_transaction`, `transactions.reverses_id` |
| Reversed | Status of an original that has a reversal | `transactions.status = 'reversed'`, `reversed_by_id` |
| Archived account | Account hidden from lists and reports; cannot be posted to | `accounts.is_archived` |
| Trial balance | Every account's debit or credit balance; totals must match | `TrialBalanceReport` |
| P&L, profit and loss | Income minus expenses over a period | `ProfitLossReport` |
| Balance sheet | Assets = liabilities + equity at a date | `BalanceSheetReport` |
| Current Earnings | Income minus expenses to date, shown in equity | Line added by `BalanceSheetReport` |
| Audit log | Append-only record of every change | `audit_log` table, `AuditService` |
| Actor | Who made a change | `audit_log.actor`, `transactions.created_by`; always `mcp` in v0.1 |
| Source | Channel a transaction came from | `transactions.source`: api, mcp, ui, seed, import |
| Escape hatch | Read-only raw SQL tool | `run_query`, `QueryService` |
| Org settings | Single-row business profile | `org_settings` table |
| MCP | Model Context Protocol, how Claude calls tools | `src/mcp_server.py` (FastMCP) |
