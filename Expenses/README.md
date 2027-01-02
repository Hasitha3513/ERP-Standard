# M13 · Staff expenses

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Employee / line manager / finance

**Practical example** — [Advance settlement](Field-Guide.md)

## Functional scope

Travel requests, advances, mileage, claims, receipts, reimbursements.

## Main workflow

Request → approve advance → submit claim → check receipts → offset → settle.

## Data and interfaces

- Key business fields include employee, trip, category, advance, receipt reference, project.
- Coordinate with [HR](../HR/README.md), [Accounts](../Accounts/README.md), [Treasury](../Treasury/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Unsettled advances, policy breaches, spend by team.

## Acceptance scenario M13-01

A 5000 advance against 4200 accepted cost leaves 800 recoverable.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M13.01 | [Travel and advances](Travel-and-advances.md) | `travel_request`, `travel_advance` | Employee → Line manager |
| M13.02 | [Receipts and mileage claims](Receipts-and-mileage-claims.md) | `expense_claim`, `expense_item` | Employee → Line manager |
| M13.03 | [Reimbursement and recovery](Reimbursement-and-recovery.md) | `expense_settlement`, `advance_offset` | Expense officer → Finance manager |
| M13.04 | [Corporate card reconciliation](Corporate-card-reconciliation.md) | `card_statement`, `card_transaction` | Cardholder → Expense reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Expenses))
    M13.01 Travel and advances
    M13.02 Receipts and mileage claims
    M13.03 Reimbursement and recovery
    M13.04 Corporate card reconciliation
```

### Related end-to-end journeys

- [X4 · Travel request to reimbursement](../V2/X4-Travel-request-to-reimbursement.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M13.01 · Travel and advances](Travel-and-advances.md) | Employee → Line manager | Submit itinerary | Track settlement |
| [UC-M13.02 · Receipts and mileage claims](Receipts-and-mileage-claims.md) | Employee → Line manager | Attach evidence | Submit for review |
| [UC-M13.03 · Reimbursement and recovery](Reimbursement-and-recovery.md) | Expense officer → Finance manager | Review approved items | Reconcile |
| [UC-M13.04 · Corporate card reconciliation](Corporate-card-reconciliation.md) | Cardholder → Expense reviewer | Import masked transactions | Reconcile company payment |
