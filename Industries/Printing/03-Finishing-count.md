# I33.03 · Finishing count

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match accepted output to order tolerance. This is step 3 of the printing and packaging process **Print production**.

## Evidence and screen

Include passed units, rejects, overrun, delivery on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Sheet planning](02-Sheet-planning.md) record and identify the lines still eligible for this step.
2. Match accepted output to order tolerance. Compare with **Sheet planning** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not bill waste or unapproved excess.
4. Compare the approved outcome with **spoilage rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Estimator | Capture, correct a draft and submit finishing count evidence | Assigned scope only. Cannot approve own exception |
| Production lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M18.05 · Fulfilment and delivery](../../Sales/Fulfilment-and-delivery.md) | `fulfilment`, `fulfilment_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not bill waste or unapproved excess**. Show the unresolved item to the production lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
