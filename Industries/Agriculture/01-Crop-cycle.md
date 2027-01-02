# I08.01 · Crop cycle

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Assign field work to a growing cycle. This is step 1 of the agriculture process **Field harvest**.

## Evidence and screen

Present block, crop, season, area together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized agriculture source document and its effective policy.
2. Assign field work to a growing cycle. Open a new crop cycle record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not mix production from different seasons.
4. Pass the accepted revision and unresolved quantities to [Weigh ticket](02-Weigh-ticket.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Field clerk | Capture, correct a draft and submit crop cycle evidence | Assigned scope only. Cannot approve own exception |
| Estate manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.02 · Work breakdown and resources](../../Projects/Work-breakdown-and-resources.md) | `project_task`, `resource_booking`, `task_dependency` |
| [M15.01 · Shifts and rosters](../../Attendance/Shifts-and-rosters.md) | `shift`, `roster` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not mix production from different seasons**. Show the unresolved item to the estate manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
