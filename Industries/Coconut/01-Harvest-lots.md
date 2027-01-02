# I44.01 · Harvest lots

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Capture full harvested count. This is step 1 of the coconut plantations process **Harvest and grading**.

## Evidence and screen

Present estate block, count, date, crew together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized coconut plantations source document and its effective policy.
2. Capture full harvested count. Open a new harvest lots record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude prior-day tickets.
4. Pass the accepted revision and unresolved quantities to [Grade allocation](02-Grade-allocation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Harvest supervisor | Capture, correct a draft and submit harvest lots evidence | Assigned scope only. Cannot approve own exception |
| Trade manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.02 · Work breakdown and resources](../../Projects/Work-breakdown-and-resources.md) | `project_task`, `resource_booking`, `task_dependency` |
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude prior-day tickets**. Show the unresolved item to the trade manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
