---
paths:
  - "src/money.py"
---
# Money: read before changing
- All amounts are integer cents. No float, anywhere.
- Every displayed amount goes through format_minor (integer divmod only).
- Entry-line amounts are positive; the direction carries the sign.
- One base currency per deployment; format_minor prints "$" today.
Full context: docs/areas/money.md
