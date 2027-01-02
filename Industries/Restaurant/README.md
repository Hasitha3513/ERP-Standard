# I15 · Restaurant

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Kitchen and table service

**Decision to resolve** — Do seat totals equal the final check?

Server → Shift lead · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I15.01 · Table order](01-Table-order.md) | Open a ticket and confirm item modifiers | [M19.01 · Register shifts](../../POS/Register-shifts.md) · [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) |
| [I15.02 · Kitchen dispatch](02-Kitchen-dispatch.md) | Route only changed quantities to kitchen | [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) · [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) |
| [I15.03 · Split check](03-Split-check.md) | Allocate shared items and close each seat | [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) · [M19.05 · Refunds and voids](../../POS/Refunds-and-voids.md) |

**Additional workflow** — [Kitchen cancellation after preparation](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Table order**, **Kitchen dispatch** and **Split check**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unpaid tables, kitchen voids. Start with [Kitchen waste rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A printer timeout must not resend a prepared dish as new demand.
- **Related cross-module example** — [V2 journey X1](../../V2/X1-Offline-checkout-to-till-close.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
