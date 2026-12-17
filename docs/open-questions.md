# Open questions

Questions nobody has answered yet, each with who must answer it. When one is
answered, record the answer as a decision and delete the question here.

- **run_query no longer uses the read-only connection. Restore it?** The ruling of
  2026-06-22 ([decision](decisions/2026-06-22-run-query-read-only-connection.md)) put
  `run_query` on a `PRAGMA query_only=ON` connection. The layered refactor the same
  evening (commit 5b4b8df) dropped it: `Database.readonly()` exists but nothing calls
  it, so only the keyword filter guards `run_query`. Docstrings in `database.py`,
  `sqlite.py` and `query.py` still claim the engine guard. Checked on 2026-12-17: `SELECT * FROM
  pragma_query_only` through `run_query` returns 0. Ask: Sahil Khirsaria.
  Raised 2026-12-17 by Sahil Khirsaria.
- **What happens to an archived account that still has a balance?** Reports skip
  archived accounts, so the trial balance and balance sheet would stop balancing. Must
  the balance be zero before archiving, or should reports include archived accounts?
  No tool archives accounts yet. Checked on 2026-12-17: archiving the funded
  Wallet B account made `balanced` and `equation_holds` both false. Ask: Sahil Khirsaria. Raised 2026-12-17 by Sahil Khirsaria.
- **Should money formatting follow `org_settings.base_currency`?** It is stored as
  `USD` but `format_minor` always prints `$`. Is USD fixed for v0.1, or should the
  symbol and decimals follow the setting? Ask: Sahil Khirsaria. Raised 2026-12-17 by
  Sahil Khirsaria.
- **Should `run_query` say when it cuts results at 500 rows?** Today it drops the rest
  without telling the agent, which can then give a wrong total. Ask: Sahil Khirsaria.
  Raised 2026-12-17 by Sahil Khirsaria.
