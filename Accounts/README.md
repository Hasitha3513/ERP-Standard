# M08 · Finance and accounting

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Accountant / financial controller

**Practical example** — [Close differences](Field-Guide.md)

## Functional scope

Chart of accounts, journals, receivables, payables, accruals, prepayments, FX, intercompany, consolidation and close.

## Main workflow

Validate source → approve → post balanced journal → reconcile → lock period.

## Data and interfaces

- Key business fields include journal ID, source, period, account, dimensions, currency, debit, credit.
- Coordinate with [Master-Data](../Master-Data/README.md), [Tax](../Tax/README.md), [Workflow](../Workflow/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Trial balance, general ledger, ageing, financial statements.

## Acceptance scenario M08-01

Reject an unbalanced batch atomically. Reverse an error with a linked journal.

[Detailed operating plan](Close.md)

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M08.01 | [Chart of accounts](Chart-of-accounts.md) | `gl_account`, `account_mapping` | GL accountant → Controller |
| M08.02 | [Journals and reversals](Journals-and-reversals.md) | `journal`, `journal_line`, `journal_evidence` | GL accountant → Controller |
| M08.03 | [Receivables](Receivables.md) | `receivable`, `ar_allocation` | AR officer → Credit controller |
| M08.04 | [Payables](Payables.md) | `payable`, `ap_allocation` | AP officer → Finance manager |
| M08.05 | [Accruals and prepayments](Accruals-and-prepayments.md) | `deferral`, `deferral_slice` | GL accountant → Controller |
| M08.06 | [Currency revaluation](Currency-revaluation.md) | `revaluation`, `revaluation_item` | GL accountant → Controller |
| M08.07 | [Intercompany and consolidation](Intercompany-and-consolidation.md) | `consolidation`, `consolidation_entry` | Group accountant → Group controller |
| M08.08 | [Period close and statements](Period-close-and-statements.md) | `fiscal_period`, `close_check` | GL accountant → Controller |
| M08.09 | [Collections and payment promises](Collections-and-payment-promises.md) | `collection_plan`, `promise_instalment` | Collections officer → Credit controller |
| M08.10 | [Impairment and write-offs](Impairment-and-write-offs.md) | `debt_assessment`, `debt_action` | Credit analyst → Controller |
| M08.11 | [Revenue recognition schedules](Revenue-recognition-schedules.md) | `revenue_plan`, `performance_item` | Revenue accountant → Controller |
| M08.12 | [Cost allocation and overheads](Cost-allocation-and-overheads.md) | `allocation_run`, `allocation_share` | Cost accountant → Controller |
