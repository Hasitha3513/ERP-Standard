# I28 · Airlines and aviation

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Passenger booking administration

**Decision to resolve** — Is sufficient capacity available on every segment?

Reservations agent → Commercial supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I28.01 · Segment inventory](01-Segment-inventory.md) | Load commercial capacity from authorized operations | [M33.01 · API clients and scopes](../../Integrations/API-clients-and-scopes.md) · [M35.04 · Available to promise](../../Planning/Available-to-promise.md) |
| [I28.02 · Booking hold](02-Booking-hold.md) | Reserve seats for all requested segments | [M18.04 · Orders and backorders](../../Sales/Orders-and-backorders.md) · [M22.03 · Reservations](../../Inventory/Reservations.md) |
| [I28.03 · Ticket exchange](03-Ticket-exchange.md) | Reconcile replacement ticket evidence | [M18.07 · Returns and credit notes](../../Sales/Returns-and-credit-notes.md) · [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) |

**Additional workflow** — [Disrupted itinerary](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Segment inventory**, **Booking hold** and **Ticket exchange**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Expired holds, unallocated receipts. Start with [Commercial seat utilization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — If payment arrives after expiry, verify capacity again or route the amount for resolution.
- **Related cross-module example** — [V2 journey 85](../../V2/85-Prospect-to-quote.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
