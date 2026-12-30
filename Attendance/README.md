# M15 · Time and leave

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
