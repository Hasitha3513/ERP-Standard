# M13 · Staff expenses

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
