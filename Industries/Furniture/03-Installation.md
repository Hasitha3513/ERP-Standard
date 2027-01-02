# I34.03 · Installation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm installed components. This is step 3 of the furniture process **Made-to-order furniture**.

## Evidence and screen

Include job, delivered pieces, defects, signoff on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Cut list](02-Cut-list.md) record and identify the lines still eligible for this step.
2. Confirm installed components. Compare with **Cut list** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Keep incomplete punch-list items open.
4. Compare the approved outcome with **offcut ratio** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Design adviser | Capture, correct a draft and submit installation evidence | Assigned scope only. Cannot approve own exception |
| Workshop manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.03 · Field visits and dispatch](../../Service/Field-visits-and-dispatch.md) | `field_visit`, `visit_task` |
| [M29.04 · Parts and service billing](../../Service/Parts-and-service-billing.md) | `service_job`, `service_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep incomplete punch-list items open**. Show the unresolved item to the workshop manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
