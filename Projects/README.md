# M28 · Project accounting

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
