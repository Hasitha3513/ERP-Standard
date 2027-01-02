# I30 · Mining and quarrying

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Quarry dispatch

**Decision to resolve** — Is the paired weight valid and available?

Weighbridge clerk → Dispatch manager · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I30.01 · Haul register](01-Haul-register.md) | Identify the approved commercial load | [M24.01 · Vehicle register](../../Transport/Vehicle-register.md) · [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) |
| [I30.02 · Weighbridge pair](02-Weighbridge-pair.md) | Pair verified weighings for one vehicle | [M27.05 · Instrument calibration](../../Quality/Instrument-calibration.md) · [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) |
| [I30.03 · Stockpile issue](03-Stockpile-issue.md) | Reconcile dispatched weight to stock movement | [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) · [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) |

**Additional workflow** — [Split truckload delivery](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Haul register**, **Weighbridge pair** and **Stockpile issue**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Tonnes dispatched, scale discrepancies. Start with [Scale discrepancy](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A reused ticket cannot trigger another stock issue or invoice.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
