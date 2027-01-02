# I55 · Third-party warehousing

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Third-party storage

**Decision to resolve** — Are all billed pallet-days supported by custody?

Warehouse clerk → Contract manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I55.01 · Client custody](01-Client-custody.md) | Verify client ownership at intake | [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) · [M23.01 · Sites zones and bins](../../Warehouse/Sites-zones-and-bins.md) |
| [I55.02 · Occupancy events](02-Occupancy-events.md) | Capture daily occupancy by agreement | [M23.02 · Handling units and putaway](../../Warehouse/Handling-units-and-putaway.md) · [M23.03 · Bin replenishment](../../Warehouse/Bin-replenishment.md) |
| [I55.03 · Storage statement](03-Storage-statement.md) | Reconcile service charges to floor records | [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) · [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) |

**Additional workflow** — [Pallet ownership change](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Client custody**, **Occupancy events** and **Storage statement**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Pallet-days, occupancy discrepancies. Start with [Pallet capacity usage](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — An exit recorded after statement close requires evidence and a linked adjustment.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
