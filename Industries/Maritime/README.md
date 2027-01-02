# I29 · Maritime

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Container turnaround

**Decision to resolve** — Is the return interval verified?

Shipping coordinator → Freight controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I29.01 · Container custody](01-Container-custody.md) | Track gate-out and gate-in events | [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) · [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) |
| [I29.02 · Free time](02-Free-time.md) | Select the applicable agreed counting rule | [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) · [M03.06 · Calendars and holidays](../../Master-Data/Calendars-and-holidays.md) |
| [I29.03 · Delay billing](03-Delay-billing.md) | Reconcile carrier charge to custody events | [M24.08 · Carrier freight](../../Transport/Carrier-freight.md) · [M21.08 · Supplier bills and matching](../../Procurement/Supplier-bills-and-matching.md) |

**Additional workflow** — [Free-time extension](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Container custody**, **Free time** and **Delay billing**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Container dwell, disputed detention. Start with [Average container dwell](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Conflicting gate evidence keeps the disputed line on hold while other containers reconcile.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
