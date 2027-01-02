# I59 · Fuel Station

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Forecourt settlement

**Decision to resolve** — Do meter-based sales and receipts agree?

Shift cashier → Station manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I59.01 · Shift register](01-Shift-register.md) | Capture authorized commercial meter totals | [M19.01 · Register shifts](../../POS/Register-shifts.md) · [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) |
| [I59.02 · Sales allocation](02-Sales-allocation.md) | Compare meter change to recorded sales | [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I59.03 · Tender handover](03-Tender-handover.md) | Reconcile shift takings by method | [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) · [M10.02 · Cashbooks and petty cash](../../Treasury/Cashbooks-and-petty-cash.md) |

**Additional workflow** — [Shift boundary](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Shift register**, **Sales allocation** and **Tender handover**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Volume discrepancy, drawer variance. Start with [Cash drawer difference](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Missing commercial readings keep the comparison provisional and require authorized review.
- **Related cross-module example** — [V2 journey X1](../../V2/X1-Offline-checkout-to-till-close.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
