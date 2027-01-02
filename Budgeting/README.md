# M11 · Planning and control

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Budget holder / finance director

**Practical example** — [Commitment release](Field-Guide.md)

## Functional scope

Operating and capital plans, scenarios, commitments, revisions, forecasts.

## Main workflow

Draft → allocate → approve → reserve on order → consume on posting → release remainder.

## Data and interfaces

- Key business fields include year, cost centre, account, approved ceiling, committed, actual.
- Coordinate with [Accounts](../Accounts/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Budget variance, headroom, rolling forecast.

## Acceptance scenario M11-01

Two simultaneous orders cannot spend the same remaining allocation under a hard limit.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M11.01 | [Budget scenarios](Budget-scenarios.md) | `budget`, `budget_line`, `budget_approval` | Budget planner → Finance director |
| M11.02 | [Reservations and commitments](Reservations-and-commitments.md) | `commitment`, `commitment_event` | Budget officer → Budget holder |
| M11.03 | [Revisions and forecasts](Revisions-and-forecasts.md) | `budget_change`, `budget_delta` | Budget planner → Finance director |
| M11.04 | [Rolling forecasts and scenarios](Rolling-forecasts-and-scenarios.md) | `forecast_round`, `scenario_driver` | Budget analyst → Finance director |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Budgeting))
    M11.01 Budget scenarios
    M11.02 Reservations and commitments
    M11.03 Revisions and forecasts
    M11.04 Rolling forecasts and scenarios
```

### Related end-to-end journeys

- [75 · Source to pay](../V2/75-Source-to-pay.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M11.01 · Budget scenarios](Budget-scenarios.md) | Budget planner → Finance director | Collect department proposals | Approve baseline |
| [UC-M11.02 · Reservations and commitments](Reservations-and-commitments.md) | Budget officer → Budget holder | Check headroom | Release unused balance |
| [UC-M11.03 · Revisions and forecasts](Revisions-and-forecasts.md) | Budget planner → Finance director | Request adjustment | Publish new ceiling |
| [UC-M11.04 · Rolling forecasts and scenarios](Rolling-forecasts-and-scenarios.md) | Budget analyst → Finance director | Freeze actual months | Approve management outlook |
