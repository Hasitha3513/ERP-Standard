# M32 · Analytics

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Reporting))
    M32.01 Metrics and models
    M32.02 Dashboards and drilldown
    M32.03 Snapshots and refresh
    M32.04 Schedules and exports
    M32.05 Data lineage and quality
```

### Related end-to-end journeys

- [90 · Record to report](../V2/90-Record-to-report.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M32.01 · Metrics and models](Metrics-and-models.md) | BI analyst → Data owner | Define business meaning | Publish version |
| [UC-M32.02 · Dashboards and drilldown](Dashboards-and-drilldown.md) | BI analyst → Data owner | Choose metrics | Open detail |
| [UC-M32.03 · Snapshots and refresh](Snapshots-and-refresh.md) | Data operator → Data owner | Capture cutoff | Swap published snapshot |
| [UC-M32.04 · Schedules and exports](Schedules-and-exports.md) | Report scheduler → Data owner | Resolve schedule | Purge output |
| [UC-M32.05 · Data lineage and quality](Data-lineage-and-quality.md) | BI analyst → Data owner | Map sources and transformations | Publish validated version |
