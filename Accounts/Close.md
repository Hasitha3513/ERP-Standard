# Ledger design and period close

Maintain account types for assets, liabilities, equity, income and expenses. Each company maps its own account numbers to report lines and group accounts. Configure posting profiles by transaction, item class, site and tax code. Block missing or ambiguous mappings. Prevent direct manual posting to subledger control accounts except supervised migration.

## Posting contract

One source action and revision maps to one posting batch per company and book. Persist header, lines, source links and event atomically. Require equal functional-currency debits and credits. Retain original currency, exchange rate source/date and settlement differences. A reversal references the original and uses an authorized open date.

| Event | Debit | Credit | Reconcile against |
|---|---|---|---|
| Customer invoice with recognized sale | Receivable gross | Revenue net and applicable output tax | Sales register |
| Supplier stock bill after receipt | GRNI and eligible recoverable tax | Payable | Matched lines and tax schedule |
| Payroll accrual | Wage expense and employer costs | Net salary payable, deductions and employer liabilities | Authorized pay run |
| Depreciation | Depreciation expense | Accumulated depreciation | Asset book |
| Advance from customer | Bank | Customer advances | Unapplied receipts |

Accounting policy owners must approve mappings, valuation, timing, non-recoverable tax treatment and applicable reporting framework. Handle deferred income separately where delivery obligations remain.

## Controller checklist

1. Stop backdating at cutoff. Resolve unposted batches, receipt accruals, unbilled deliveries, pending returns and suspended integrations.
2. Tie receivables and payables by customer/supplier to control accounts. Match cashbooks to bank statements with outstanding items identified.
3. Tie stock layers, goods in transit, work in progress, assets, payroll liabilities and tax schedules to the ledger. Record explanations for variances.
4. Review accruals, prepayments, provisions, depreciation, FX revaluation and intercompany differences. Approve adjustments separately.
5. Produce trial balance, statement of financial position, profit or loss and other comprehensive income where applicable, changes in equity, cash flows and supporting notes. Map group currencies, eliminate reciprocal balances and review consolidation differences.
6. Lock subledgers then ledger. Archive signed report versions and exceptions. Year-end carries balances and retained earnings per policy. Reopening needs reason, controller approval, reclose and revised reports.

Run [T01 and T02](../Design/Transactions.md) as one test. Supplier balance must be 1,800 and gross margin 1,200 before other costs.
