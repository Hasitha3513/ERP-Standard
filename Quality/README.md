# M27 · Quality management

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Inspector / quality manager

**Practical example** — [Recall boundaries](Field-Guide.md)

## Functional scope

Specifications, sampling, inspections, nonconformance, corrective actions, recalls and supplier quality.

## Main workflow

Hold → inspect → accept, rework or reject → verify action → close.

## Data and interfaces

- Key business fields include spec revision, lot, sample, result, disposition, corrective action.
- Coordinate with [Inventory](../Inventory/README.md), [Documents](../Documents/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Defect rate, open actions, recall coverage.

## Acceptance scenario M27-01

A failed lot cannot ship. Trace affected customer deliveries from the source lot.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M27.01 | [Specifications and sampling](Specifications-and-sampling.md) | `specification`, `quality_limit` | Quality engineer → Quality manager |
| M27.02 | [Inspections](Inspections.md) | `inspection`, `sample_result`, `lot_disposition` | Inspector → Quality manager |
| M27.03 | [Nonconformance and CAPA](Nonconformance-and-CAPA.md) | `nonconformance`, `corrective_action` | Quality officer → Independent verifier |
| M27.04 | [Lot recalls](Lot-recalls.md) | `recall`, `recall_target` | Quality officer → Quality manager |
| M27.05 | [Instrument calibration](Instrument-calibration.md) | `instrument`, `calibration_result` | Quality technician → Quality manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Quality))
    M27.01 Specifications and sampling
    M27.02 Inspections
    M27.03 Nonconformance and CAPA
    M27.04 Lot recalls
    M27.05 Instrument calibration
```

### Related end-to-end journeys

- [20 · Case to resolution](../V2/20-Case-to-resolution.md)
- [30 · Concept to market](../V2/30-Concept-to-market.md)
- [40 · Design to retire](../V2/40-Design-to-retire.md)
- [70 · Plan to produce](../V2/70-Plan-to-produce.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M27.01 · Specifications and sampling](Specifications-and-sampling.md) | Quality engineer → Quality manager | Identify product | Approve specification |
| [UC-M27.02 · Inspections](Inspections.md) | Inspector → Quality manager | Hold lot | Release or quarantine |
| [UC-M27.03 · Nonconformance and CAPA](Nonconformance-and-CAPA.md) | Quality officer → Independent verifier | Contain issue | Verify effectiveness |
| [UC-M27.04 · Lot recalls](Lot-recalls.md) | Quality officer → Quality manager | Block affected stock | Reconcile recovery |
| [UC-M27.05 · Instrument calibration](Instrument-calibration.md) | Quality technician → Quality manager | Identify measuring device | Review affected inspections |
