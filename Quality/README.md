# M27 · Quality management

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
