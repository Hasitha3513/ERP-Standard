# M32 · Analytics

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Business analyst / data owner

**Practical example** — [Metric definitions](Field-Guide.md)

## Functional scope

Dashboards, drill-through, scheduled reports, exports, snapshots and metric definitions.

## Main workflow

Define → validate against source → publish → refresh → deliver.

## Data and interfaces

- Key business fields include metric revision, company scope, as-of time, filters, refresh watermark.
- Coordinate with [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Refresh latency, reconciliation errors, scheduled failures.

## Acceptance scenario M32-01

A branch manager cannot infer another branch total through a chart or drill-down.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M32.01 | [Metrics and models](Metrics-and-models.md) | `metric`, `metric_source` | BI analyst → Data owner |
| M32.02 | [Dashboards and drilldown](Dashboards-and-drilldown.md) | `dashboard`, `widget` | BI analyst → Data owner |
| M32.03 | [Snapshots and refresh](Snapshots-and-refresh.md) | `report_snapshot`, `refresh_step` | Data operator → Data owner |
| M32.04 | [Schedules and exports](Schedules-and-exports.md) | `report_schedule`, `report_delivery` | Report scheduler → Data owner |
| M32.05 | [Data lineage and quality](Data-lineage-and-quality.md) | `lineage_review`, `lineage_check` | BI analyst → Data owner |
