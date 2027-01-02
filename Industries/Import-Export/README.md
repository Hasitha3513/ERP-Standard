# I14 · Import Export

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Shipment costing

**Decision to resolve** — Are clearance and allocation evidence complete?

Trade officer → Cost controller · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I14.01 · Shipment file](01-Shipment-file.md) | Match commercial and transport references | [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) · [M30.02 · Letters of credit and insurance](../../Trade/Letters-of-credit-and-insurance.md) |
| [I14.02 · Document review](02-Document-review.md) | Resolve count discrepancies | [M30.03 · Customs and duties](../../Trade/Customs-and-duties.md) · [M30.05 · Document discrepancies](../../Trade/Document-discrepancies.md) |
| [I14.03 · Landed allocation](03-Landed-allocation.md) | Distribute approved charges to receipts | [M30.04 · Landed costs](../../Trade/Landed-costs.md) · [M22.05 · Costing and valuation](../../Inventory/Costing-and-valuation.md) |

**Additional workflow** — [One shipment in two receipts](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Shipment file**, **Document review** and **Landed allocation**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unallocated charges, clearance delays. Start with [Landed unit cost](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Late freight requires splitting the adjustment between sold and remaining quantities under reviewed policy.
- **Related cross-module example** — [V2 journey X3](../../V2/X3-Import-to-landed-cost.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).

## Earlier pilot brief

[All industries](../README.md) · [Sri Lanka checks](../../Sri-Lanka/README.md)

### Proposed modules

[Trade](../../Trade/README.md) · [Procurement](../../Procurement/README.md) · [Sales](../../Sales/README.md) · [Treasury](../../Treasury/README.md)

### Additional requirements

Shipment files, container tracking, foreign currency commitments and landed costs.

### Pilot workflow

Order → finance → ship → clear → allocate charges → reconcile settlement.

### Acceptance test

A late freight bill allocates across sold and unsold units according to approved costing policy.
