# M34 · Product development and retirement

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Product manager / engineering lead

## Functional scope

Concept funnel and unresolved assumptions • Version history and effective designs • Open change impacts and overdue actions • Launch blockers and residual stock.

## Main workflow

Concept and feasibility → Design revisions → Engineering change control → Launch and retirement.

## Data and interfaces

[Master-Data](../Master-Data/README.md) · [Manufacturing](../Manufacturing/README.md) · [Quality](../Quality/README.md) · [Service](../Service/README.md)

Display launch readiness, approved versions, affected orders and the last service date together.

## Acceptance scenario M34-01

A drawing changes on 1 July. June jobs stay on revision A unless reviewed. New July jobs use B. Keep service parts available for the older version. Compare released variants with approved designs and unresolved change actions.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M34.01 | [Concept and feasibility](Concept-and-feasibility.md) | `concept`, `concept_trial` | Product analyst → Product manager |
| M34.02 | [Design revisions](Design-revisions.md) | `design_record`, `design_version` | Design engineer → Engineering lead |
| M34.03 | [Engineering change control](Engineering-change-control.md) | `engineering_change`, `change_impact` | Change coordinator → Change board |
| M34.04 | [Launch and retirement](Launch-and-retirement.md) | `product_transition`, `transition_check` | Product manager → Commercial director |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Product Lifecycle))
    M34.01 Concept and feasibility
    M34.02 Design revisions
    M34.03 Engineering change control
    M34.04 Launch and retirement
```

### Related end-to-end journeys

- [30 · Concept to market](../V2/30-Concept-to-market.md)
- [40 · Design to retire](../V2/40-Design-to-retire.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M34.01 · Concept and feasibility](Concept-and-feasibility.md) | Product analyst → Product manager | Capture customer need | Decide whether to proceed |
| [UC-M34.02 · Design revisions](Design-revisions.md) | Design engineer → Engineering lead | Create design baseline | Release revision |
| [UC-M34.03 · Engineering change control](Engineering-change-control.md) | Change coordinator → Change board | Request change | Verify completion |
| [UC-M34.04 · Launch and retirement](Launch-and-retirement.md) | Product manager → Commercial director | Select markets and channels | Review residual commitments |
