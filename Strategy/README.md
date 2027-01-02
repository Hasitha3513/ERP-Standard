# M39 · Objectives and investment portfolio

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Business sponsor / steering committee

## Functional scope

Target attainment and overdue reviews • Proposal pipeline and funding gap • Selected initiatives and capacity conflicts • Verified benefits versus forecast.

## Main workflow

Objectives and targets → Investment proposals → Portfolio selection → Benefits review.

## Data and interfaces

[Budgeting](../Budgeting/README.md) · [Projects](../Projects/README.md) · [Reporting](../Reporting/README.md) · [Compliance](../Compliance/README.md)

Show baseline, target, funding request, dependencies, decision and actual benefit by review date.

## Acceptance scenario M39-01

Two projects both claim the same 100,000 saving. Assign a shared benefit owner and divide attribution before adding portfolio results. Trace approved initiatives to funded budgets, accountable owners and independently verified outcomes.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M39.01 | [Objectives and targets](Objectives-and-targets.md) | `objective`, `objective_target` | Strategy analyst → Executive sponsor |
| M39.02 | [Investment proposals](Investment-proposals.md) | `investment`, `investment_option` | Business sponsor → Investment committee |
| M39.03 | [Portfolio selection](Portfolio-selection.md) | `portfolio`, `portfolio_item` | Portfolio planner → Steering committee |
| M39.04 | [Benefits review](Benefits-review.md) | `benefit_review`, `benefit_share` | Benefits analyst → Independent reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Strategy))
    M39.01 Objectives and targets
    M39.02 Investment proposals
    M39.03 Portfolio selection
    M39.04 Benefits review
```

### Related end-to-end journeys

- [30 · Concept to market](../V2/30-Concept-to-market.md)
- [80 · Project to profit](../V2/80-Project-to-profit.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M39.01 · Objectives and targets](Objectives-and-targets.md) | Strategy analyst → Executive sponsor | Define outcome | Review progress |
| [UC-M39.02 · Investment proposals](Investment-proposals.md) | Business sponsor → Investment committee | Define business case | Decide funding route |
| [UC-M39.03 · Portfolio selection](Portfolio-selection.md) | Portfolio planner → Steering committee | Score initiatives | Reassess changes |
| [UC-M39.04 · Benefits review](Benefits-review.md) | Benefits analyst → Independent reviewer | Capture actual result | Schedule follow-up |
