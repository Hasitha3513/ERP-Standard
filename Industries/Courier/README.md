# I56 · Courier

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Parcel delivery

**Decision to resolve** — Does each remitted parcel have confirmed collection?

Depot coordinator → Delivery supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I56.01 · Parcel acceptance](01-Parcel-acceptance.md) | Issue unique parcel reference | [M23.02 · Handling units and putaway](../../Warehouse/Handling-units-and-putaway.md) · [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) |
| [I56.02 · Attempt history](02-Attempt-history.md) | Record every delivery attempt | [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) · [M33.05 · Retries and reconciliation](../../Integrations/Retries-and-reconciliation.md) |
| [I56.03 · COD remittance](03-COD-remittance.md) | Match collection and seller remittance | [M24.07 · Cash on delivery](../../Transport/Cash-on-delivery.md) · [M10.03 · Payment batches](../../Treasury/Payment-batches.md) |

**Additional workflow** — [Return to sender](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Parcel acceptance**, **Attempt history** and **COD remittance**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — First-attempt success, pending remittances. Start with [First-attempt delivery](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — An offline confirmation arriving after a return scan requires investigation before remittance.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
