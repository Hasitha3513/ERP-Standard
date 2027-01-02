# I09.02 · Time approval

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Separate internal time from chargeable hours. This is step 2 of the professional services process **Client engagements**.

## Evidence and screen

Show consultant, task, approved hours, date side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Engagement terms](01-Engagement-terms.md) record and identify the lines still eligible for this step.
2. Separate internal time from chargeable hours. Compare the input to **Engagement terms**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Reject overlapping approved entries.
4. Pass the accepted revision and unresolved quantities to [Fee statement](03-Fee-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Consultant | Capture, correct a draft and submit time approval evidence | Assigned scope only. Cannot approve own exception |
| Engagement partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.03 · Timesheets and costs](../../Projects/Timesheets-and-costs.md) | `project_sheet`, `project_time` |
| [M13.02 · Receipts and mileage claims](../../Expenses/Receipts-and-mileage-claims.md) | `expense_claim`, `expense_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject overlapping approved entries**. Show the unresolved item to the engagement partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
