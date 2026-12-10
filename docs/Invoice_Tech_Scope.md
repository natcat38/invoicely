# Invoicely — Tech Scope

## 1. Rules

- Never accept `business_id` in a request body.
- The UI hides buttons for comfort; the API enforces.

## 2. Worked example

The money and balance tests are checked by hand against these figures. The
rules behind them are in `knowledge/domain/money.md`.

| Scenario | Subtotal | GST 9% | Total | Paid | Balance | Status |
|---|---|---|---|---|---|---|
| 2 items, registered biz | 1,420.00 | 127.80 | 1,547.80 | — | 1,547.80 | SENT |
| partial payment | 1,420.00 | 127.80 | 1,547.80 | 500.00 | 1,047.80 | SENT/OVERDUE |
| full payment | 1,420.00 | 127.80 | 1,547.80 | 1,547.80 | 0.00 | PAID |
| unregistered biz | 1,420.00 | — | 1,420.00 | … | … | … |
