# I01 · Retail

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Outlet trading

**Decision to resolve** — Do confirmed tenders cover the basket?

Cashier → Store manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I01.01 · Price book](01-Price-book.md) | Resolve scanned pack and promotion | [M03.04 · Products and variants](../../Master-Data/Products-and-variants.md) · [M03.07 · Pricing and currencies](../../Master-Data/Pricing-and-currencies.md) |
| [I01.02 · Tender split](02-Tender-split.md) | Verify cash and card totals | [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) · [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) |
| [I01.03 · Exchange](03-Exchange.md) | Restore inspected items and reconcile drawer | [M19.05 · Refunds and voids](../../POS/Refunds-and-voids.md) · [M19.06 · Offline synchronization](../../POS/Offline-synchronization.md) |

**Additional workflow** — [Cross-outlet exchange](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Price book**, **Tender split** and **Exchange**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Tender variance, repeat refunds. Start with [Drawer difference](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — An offline receipt replay must reference the same drawer movement and stock issue.
- **Related cross-module example** — [V2 journey X1](../../V2/X1-Offline-checkout-to-till-close.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[POS](../../POS/README.md) · [Sales](../../Sales/README.md) · [Inventory](../../Inventory/README.md) · [Treasury](../../Treasury/README.md)

### Additional requirements

Outlet price books, barcode packs, promotions, exchanges, loyalty and daily till close.

### Pilot workflow

Receive → price → scan → split payment → exchange → close shift.

### Acceptance test

Offline receipt synced twice changes sales once. Compare cash counted to expected drawer balance.
