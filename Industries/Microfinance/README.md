# I21 · Microfinance

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Field collections

**Decision to resolve** — Do field receipts match verified handover?

Collection officer → Branch supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I21.01 · Repayment schedule](01-Repayment-schedule.md) | Load a reviewed payment schedule | [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) · [M08.03 · Receivables](../../Accounts/Receivables.md) |
| [I21.02 · Field receipt](02-Field-receipt.md) | Record customer acknowledgement | [M19.06 · Offline synchronization](../../POS/Offline-synchronization.md) · [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) |
| [I21.03 · Cash handover](03-Cash-handover.md) | Match receipt totals to cash handed over | [M10.02 · Cashbooks and petty cash](../../Treasury/Cashbooks-and-petty-cash.md) · [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) |

**Additional workflow** — [Collector handover interruption](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Repayment schedule**, **Field receipt** and **Cash handover**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unsettled field cash, overdue schedule items. Start with [Receipt reconciliation rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A delayed sync cannot charge a borrower again or erase a prior receipt.
- **Related cross-module example** — [V2 journey 65](../../V2/65-Order-to-cash.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
