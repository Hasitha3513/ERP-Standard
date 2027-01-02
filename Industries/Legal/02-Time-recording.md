# I39.02 · Time recording

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Approve billable effort under engagement terms. This is step 2 of the law firms process **Matter administration**.

## Evidence and screen

Show matter, professional, duration, charge category side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Matter acceptance](01-Matter-acceptance.md) record and identify the lines still eligible for this step.
2. Approve billable effort under engagement terms. Compare the input to **Matter acceptance**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Restrict privileged descriptions.
4. Pass the accepted revision and unresolved quantities to [Fee review](03-Fee-review.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Matter coordinator | Capture, correct a draft and submit time recording evidence | Assigned scope only. Cannot approve own exception |
| Responsible partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.03 · Timesheets and costs](../../Projects/Timesheets-and-costs.md) | `project_sheet`, `project_time` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **restrict privileged descriptions**. Show the unresolved item to the responsible partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
