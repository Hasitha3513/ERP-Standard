# I48 · Sports and member clubs

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Membership and facilities

**Decision to resolve** — Are interval and membership entitlement valid?

Club coordinator → Club manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I48.01 · Membership plan](01-Membership-plan.md) | Verify active access on booking date | [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) · [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) |
| [I48.02 · Court scheduling](02-Court-scheduling.md) | Reserve available facility intervals | [M36.01 · Rental pool and rates](../../Rentals/Rental-pool-and-rates.md) · [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) |
| [I48.03 · Attendance credit](03-Attendance-credit.md) | Apply confirmed visits to member allowance | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M38.04 · Renewal pause and cancellation](../../Contract-Billing/Renewal-pause-and-cancellation.md) |

**Additional workflow** — [Membership freeze](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Membership plan**, **Court scheduling** and **Attendance credit**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Court utilization, remaining visits. Start with [Court utilization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A facility closure releases the reservation and restores any unused credit exactly once.
- **Related cross-module example** — [V2 journey 93](../../V2/93-Rent-to-return.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
