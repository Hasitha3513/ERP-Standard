# M28 · Project accounting

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Project manager / quantity surveyor

**Practical example** — [Cumulative certificates](Field-Guide.md)

## Functional scope

Estimates, work breakdown, bill of quantities, resources, timesheets, variations, milestone billing, retention and handover.

## Main workflow

Estimate → approve baseline → execute → certify → invoice → release retention → close.

## Data and interfaces

- Key business fields include project, task, baseline, variation, certified amount, retention.
- Coordinate with [Budgeting](../Budgeting/README.md), [HR](../HR/README.md), [Sales](../Sales/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Cost to complete, project margin, unbilled work, retention ageing.

## Acceptance scenario M28-01

An unapproved variation cannot raise the contract ceiling.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M28.01 | [Estimates and BOQ](Estimates-and-BOQ.md) | `project`, `boq_item` | Quantity surveyor → Project manager |
| M28.02 | [Work breakdown and resources](Work-breakdown-and-resources.md) | `project_task`, `resource_booking`, `task_dependency` | Project planner → Project manager |
| M28.03 | [Timesheets and costs](Timesheets-and-costs.md) | `project_sheet`, `project_time` | Project employee → Project manager |
| M28.04 | [Variations](Variations.md) | `variation`, `variation_item` | Quantity surveyor → Contract manager |
| M28.05 | [Milestones retention and handover](Milestones-retention-and-handover.md) | `certificate`, `retention_release` | Quantity surveyor → Contract manager |
| M28.06 | [Project risks and dependencies](Project-risks-and-dependencies.md) | `project_risk`, `mitigation_step` | Project planner → Project manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Projects))
    M28.01 Estimates and BOQ
    M28.02 Work breakdown and resources
    M28.03 Timesheets and costs
    M28.04 Variations
    M28.05 Milestones retention and handover
    M28.06 Project risks and dependencies
```

### Related end-to-end journeys

- [80 · Project to profit](../V2/80-Project-to-profit.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M28.01 · Estimates and BOQ](Estimates-and-BOQ.md) | Quantity surveyor → Project manager | Estimate quantities | Approve baseline |
| [UC-M28.02 · Work breakdown and resources](Work-breakdown-and-resources.md) | Project planner → Project manager | Break project into tasks | Update progress |
| [UC-M28.03 · Timesheets and costs](Timesheets-and-costs.md) | Project employee → Project manager | Enter hours | Mark billed hours |
| [UC-M28.04 · Variations](Variations.md) | Quantity surveyor → Contract manager | Request change | Adjust approved baseline |
| [UC-M28.05 · Milestones retention and handover](Milestones-retention-and-handover.md) | Quantity surveyor → Contract manager | Verify progress | Release due retention |
| [UC-M28.06 · Project risks and dependencies](Project-risks-and-dependencies.md) | Project planner → Project manager | Register risk | Close with evidence |
