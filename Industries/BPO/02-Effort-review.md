# I60.02 · Effort review

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Validate accepted effort against timesheets. This is step 2 of the bpo and contact centres process **Client service delivery**.

## Evidence and screen

Show case, approved minutes, nonbillable time, disposition side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Client queues](01-Client-queues.md) record and identify the lines still eligible for this step.
2. Validate accepted effort against timesheets. Compare the input to **Client queues**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not charge internal training to the client.
4. Pass the accepted revision and unresolved quantities to [Service statement](03-Service-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Team leader | Capture, correct a draft and submit effort review evidence | Assigned scope only. Cannot approve own exception |
| Account manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M15.03 · Timesheets and corrections](../../Attendance/Timesheets-and-corrections.md) | `timesheet`, `time_entry` |
| [M28.03 · Timesheets and costs](../../Projects/Timesheets-and-costs.md) | `project_sheet`, `project_time` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not charge internal training to the client**. Show the unresolved item to the account manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
