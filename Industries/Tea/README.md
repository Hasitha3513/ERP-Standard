# I42 · Tea plantations

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Estate leaf accounting

**Decision to resolve** — Do accepted weights reconcile with grower statements?

Leaf receiving clerk → Factory manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I42.01 · Leaf intake](01-Leaf-intake.md) | Weigh verified grower deliveries | [M21.02 · Supplier qualification](../../Procurement/Supplier-qualification.md) · [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) |
| [I42.02 · Factory pooling](02-Factory-pooling.md) | Link input lots to output batches | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) |
| [I42.03 · Grower statement](03-Grower-statement.md) | Reconcile accepted quantities to grower payments | [M21.11 · Advance payments](../../Procurement/Advance-payments.md) · [M08.04 · Payables](../../Accounts/Payables.md) |

**Additional workflow** — [Mixed-grower intake](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Leaf intake**, **Factory pooling** and **Grower statement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Accepted kg by grower, unpaid balances. Start with [Leaf acceptance](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A disputed ticket is isolated from settlement and retains original weighing evidence.
- **Related cross-module example** — [V2 journey 75](../../V2/75-Source-to-pay.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
