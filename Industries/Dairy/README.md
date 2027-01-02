# I58 · Dairy

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Collection centre accounting

**Decision to resolve** — Does every paid litre have an accepted ticket?

Collection clerk → Settlement manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I58.01 · Producer intake](01-Producer-intake.md) | Identify each verified delivery | [M21.02 · Supplier qualification](../../Procurement/Supplier-qualification.md) · [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) |
| [I58.02 · Acceptance evidence](02-Acceptance-evidence.md) | Apply authorized external inspection results | [M27.02 · Inspections](../../Quality/Inspections.md) · [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) |
| [I58.03 · Producer statement](03-Producer-statement.md) | Price accepted volume by grade | [M21.11 · Advance payments](../../Procurement/Advance-payments.md) · [M08.04 · Payables](../../Accounts/Payables.md) |

**Additional workflow** — [Route pool correction](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Producer intake**, **Acceptance evidence** and **Producer statement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Accepted litres, producer balance. Start with [Collection acceptance](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A rejected ticket remains excluded even if another supplier in the same route is approved.
- **Related cross-module example** — [V2 journey 75](../../V2/75-Source-to-pay.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
