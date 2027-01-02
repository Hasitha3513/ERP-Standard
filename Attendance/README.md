# M15 · Time and leave

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Roster planner / supervisor

**Practical example** — [Overnight work](Field-Guide.md)

## Functional scope

Shifts, biometric clock imports, breaks, holidays, overtime, absence, leave accruals and carry forward.

## Main workflow

Plan → capture → pair punches → resolve anomalies → approve → freeze.

## Data and interfaces

- Key business fields include employee, shift date, punch ID, local time, leave type, approved minutes.
- Coordinate with [HR](../HR/README.md), [Workflow](../Workflow/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Late arrivals, overtime, leave balances, unmatched punches.

## Acceptance scenario M15-01

A 22:00–06:00 shift with a 30 minute unpaid break yields 450 worked minutes before premium rules.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M15.01 | [Shifts and rosters](Shifts-and-rosters.md) | `shift`, `roster` | Roster planner → Shift supervisor |
| M15.02 | [Clock imports](Clock-imports.md) | `clock_device`, `punch` | Timekeeper → Attendance supervisor |
| M15.03 | [Timesheets and corrections](Timesheets-and-corrections.md) | `timesheet`, `time_entry` | Timekeeper → Shift supervisor |
| M15.04 | [Overtime and premiums](Overtime-and-premiums.md) | `overtime`, `premium_segment` | Shift supervisor → Department head |
| M15.05 | [Leave balances and accruals](Leave-balances-and-accruals.md) | `leave_account`, `leave_movement` | Leave administrator → HR manager |
| M15.06 | [Leave requests and absence](Leave-requests-and-absence.md) | `leave_request`, `leave_day` | Employee → Line manager |
| M15.07 | [Shift swaps and coverage](Shift-swaps-and-coverage.md) | `shift_swap`, `swap_decision` | Roster coordinator → Shift supervisor |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Attendance))
    M15.01 Shifts and rosters
    M15.02 Clock imports
    M15.03 Timesheets and corrections
    M15.04 Overtime and premiums
    M15.05 Leave balances and accruals
    M15.06 Leave requests and absence
    M15.07 Shift swaps and coverage
```

### Related end-to-end journeys

- [55 · Hire to retire](../V2/55-Hire-to-retire.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M15.01 · Shifts and rosters](Shifts-and-rosters.md) | Roster planner → Shift supervisor | Define shift and breaks | Publish roster |
| [UC-M15.02 · Clock imports](Clock-imports.md) | Timekeeper → Attendance supervisor | Validate device | Queue unmatched events |
| [UC-M15.03 · Timesheets and corrections](Timesheets-and-corrections.md) | Timekeeper → Shift supervisor | Pair punches | Freeze totals |
| [UC-M15.04 · Overtime and premiums](Overtime-and-premiums.md) | Shift supervisor → Department head | Request extra hours | Approve payroll inputs |
| [UC-M15.05 · Leave balances and accruals](Leave-balances-and-accruals.md) | Leave administrator → HR manager | Allocate entitlement | Expire or carry forward |
| [UC-M15.06 · Leave requests and absence](Leave-requests-and-absence.md) | Employee → Line manager | Request time off | Apply or release reservation |
| [UC-M15.07 · Shift swaps and coverage](Shift-swaps-and-coverage.md) | Roster coordinator → Shift supervisor | Request exchange | Publish roster change |
