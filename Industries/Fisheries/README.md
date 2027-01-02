# I45 · Fisheries

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Landing and auction

**Decision to resolve** — Do auction allocations fit the landing?

Landing clerk → Auction supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I45.01 · Landing receipt](01-Landing-receipt.md) | Record verified landing weight | [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) · [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) |
| [I45.02 · Auction lots](02-Auction-lots.md) | Allocate accepted bids to distinct quantities | [M18.01 · Quotations and discounts](../../Sales/Quotations-and-discounts.md) · [M22.03 · Reservations](../../Inventory/Reservations.md) |
| [I45.03 · Seller settlement](03-Seller-settlement.md) | Reconcile auction proceeds to remaining stock | [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) · [M08.04 · Payables](../../Accounts/Payables.md) |

**Additional workflow** — [Shared landing costs](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Landing receipt**, **Auction lots** and **Seller settlement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unsold kg, unsettled proceeds. Start with [Auction sell-through](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — If a buyer withdraws before confirmation, release the allocation without creating a receipt.
- **Related cross-module example** — [V2 journey 65](../../V2/65-Order-to-cash.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
