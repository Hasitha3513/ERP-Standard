# I02 · Distribution

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Van sales

**Decision to resolve** — Do van stock and cash both reconcile?

Route seller → Depot supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I02.01 · Route allocation](01-Route-allocation.md) | Move verified load into van custody | [M22.04 · Transfers and transit](../../Inventory/Transfers-and-transit.md) · [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) |
| [I02.02 · Shop visit](02-Shop-visit.md) | Record delivered quantities and collections | [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) · [M24.07 · Cash on delivery](../../Transport/Cash-on-delivery.md) |
| [I02.03 · Depot return](03-Depot-return.md) | Count residual goods and hand over funds | [M22.06 · Physical counts](../../Inventory/Physical-counts.md) · [M10.02 · Cashbooks and petty cash](../../Treasury/Cashbooks-and-petty-cash.md) |

**Additional workflow** — [Overnight van load](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Route allocation**, **Shop visit** and **Depot return**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Van variance, collection gap. Start with [Route collection rate](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Missing stock must be investigated even when cash balances.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Sales](../../Sales/README.md) · [Warehouse](../../Warehouse/README.md) · [Transport](../../Transport/README.md) · [CRM](../../CRM/README.md)

### Additional requirements

Territories, van stock, customer credit limits, route selling and collections.

### Pilot workflow

Allocate van → visit shops → deliver → collect → unload → reconcile.

### Acceptance test

Van opening plus loads less sales and returns to depot equals van closing. Track outstanding route cash.
