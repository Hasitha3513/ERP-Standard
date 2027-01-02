# I50 · Equipment Rental

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Plant hire

**Decision to resolve** — Are meter evidence and charge approvals complete?

Rental agent → Fleet supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I50.01 · Hire window](01-Hire-window.md) | Reserve an eligible serial | [M36.01 · Rental pool and rates](../../Rentals/Rental-pool-and-rates.md) · [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) |
| [I50.02 · Meter handover](02-Meter-handover.md) | Confirm actual usage and condition | [M36.03 · Checkout and extensions](../../Rentals/Checkout-and-extensions.md) · [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) |
| [I50.03 · Deposit settlement](03-Deposit-settlement.md) | Offset only authorized charges | [M36.04 · Return inspection and settlement](../../Rentals/Return-inspection-and-settlement.md) · [M25.04 · Work orders and spares](../../Maintenance/Work-orders-and-spares.md) |

**Additional workflow** — [Early return and extension conflict](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Hire window**, **Meter handover** and **Deposit settlement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Fleet utilization, deposits pending. Start with [Hire utilization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A disputed damage amount remains outside final confirmed charges until independently reviewed.
- **Related cross-module example** — [V2 journey 93](../../V2/93-Rent-to-return.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
