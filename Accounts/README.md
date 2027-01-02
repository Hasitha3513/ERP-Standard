# M08 · Finance and accounting

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Accounts))
    M08.01 Chart of accounts
    M08.02 Journals and reversals
    M08.03 Receivables
    M08.04 Payables
    M08.05 Accruals and prepayments
    M08.06 Currency revaluation
    M08.07 Intercompany and consolidation
    M08.08 Period close and statements
    M08.09 Collections and payment promises
    M08.10 Impairment and write-offs
    M08.11 Revenue recognition schedules
    M08.12 Cost allocation and overheads
```

### Related end-to-end journeys

- [10 · Acquire to dispose](../V2/10-Acquire-to-dispose.md)
- [65 · Order to cash](../V2/65-Order-to-cash.md)
- [75 · Source to pay](../V2/75-Source-to-pay.md)
- [80 · Project to profit](../V2/80-Project-to-profit.md)
- [90 · Record to report](../V2/90-Record-to-report.md)
- [X3 · Import to landed cost](../V2/X3-Import-to-landed-cost.md)
- [X5 · Agreement to recurring revenue](../V2/X5-Agreement-to-recurring-revenue.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M08.01 · Chart of accounts](Chart-of-accounts.md) | GL accountant → Controller | Design account hierarchy | Activate |
| [UC-M08.02 · Journals and reversals](Journals-and-reversals.md) | GL accountant → Controller | Import or enter lines | Post or reverse |
| [UC-M08.03 · Receivables](Receivables.md) | AR officer → Credit controller | Open customer balance | Resolve disputes |
| [UC-M08.04 · Payables](Payables.md) | AP officer → Finance manager | Validate supplier liability | Close balance |
| [UC-M08.05 · Accruals and prepayments](Accruals-and-prepayments.md) | GL accountant → Controller | Classify expense | Post each period |
| [UC-M08.06 · Currency revaluation](Currency-revaluation.md) | GL accountant → Controller | Freeze open foreign balances | Post adjustment |
| [UC-M08.07 · Intercompany and consolidation](Intercompany-and-consolidation.md) | Group accountant → Group controller | Authorize company scope | Consolidate |
| [UC-M08.08 · Period close and statements](Period-close-and-statements.md) | GL accountant → Controller | Reconcile subledgers | Archive report versions |
| [UC-M08.09 · Collections and payment promises](Collections-and-payment-promises.md) | Collections officer → Credit controller | Identify overdue items | Monitor broken promises |
| [UC-M08.10 · Impairment and write-offs](Impairment-and-write-offs.md) | Credit analyst → Controller | Review exposure | Track write-off or recovery |
| [UC-M08.11 · Revenue recognition schedules](Revenue-recognition-schedules.md) | Revenue accountant → Controller | Identify obligations | Reconcile |
| [UC-M08.12 · Cost allocation and overheads](Cost-allocation-and-overheads.md) | Cost accountant → Controller | Identify indirect pool | Reconcile to source |
