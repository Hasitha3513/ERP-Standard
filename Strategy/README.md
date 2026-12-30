# M39 · Objectives and investment portfolio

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
