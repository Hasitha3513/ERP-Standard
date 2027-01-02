# I07 · Hotels and resorts

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Hotel stay

**Decision to resolve** — Are all room nights and outlet charges accounted for?

Front desk agent → Night auditor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I07.01 · Room inventory](01-Room-inventory.md) | Reserve eligible room nights | [M36.01 · Rental pool and rates](../../Rentals/Rental-pool-and-rates.md) · [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) |
| [I07.02 · Guest folio](02-Guest-folio.md) | Route accepted outlet charges to the folio | [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) · [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) |
| [I07.03 · Night audit](03-Night-audit.md) | Balance folio and notify housekeeping | [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) · [M08.05 · Accruals and prepayments](../../Accounts/Accruals-and-prepayments.md) |

**Additional workflow** — [Room move after night audit](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Room inventory**, **Guest folio** and **Night audit**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Occupied room nights, open folios. Start with [Room occupancy](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A checkout-day extension requires a new availability check before extending the stay.
- **Related cross-module example** — [V2 journey 93](../../V2/93-Rent-to-return.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[POS](../../POS/README.md) · [Inventory](../../Inventory/README.md) · [Service](../../Service/README.md) · [Accounts](../../Accounts/README.md)

### Additional requirements

Room inventory, rate plans, reservations, guest folios, housekeeping, restaurant orders and night audit.

### Pilot workflow

Reserve → check in → post charges → settle → check out → clean.

### Acceptance test

Block overlapping confirmed stays for one room. Reconcile room and outlet charges without duplicate revenue.
