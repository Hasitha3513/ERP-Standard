# I36.02 · Duty attendance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compare verified attendance with requirements. This is step 2 of the security service providers process **Guard service contracts**.

## Evidence and screen

Show assignment, actual start, actual end, substitute side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Post requirements](01-Post-requirements.md) record and identify the lines still eligible for this step.
2. Compare verified attendance with requirements. Compare the input to **Post requirements**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Reject simultaneous assignment at separate sites.
4. Pass the accepted revision and unresolved quantities to [Service statement](03-Service-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Roster planner | Capture, correct a draft and submit duty attendance evidence | Assigned scope only. Cannot approve own exception |
| Operations manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M15.01 · Shifts and rosters](../../Attendance/Shifts-and-rosters.md) | `shift`, `roster` |
| [M15.03 · Timesheets and corrections](../../Attendance/Timesheets-and-corrections.md) | `timesheet`, `time_entry` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject simultaneous assignment at separate sites**. Show the unresolved item to the operations manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
