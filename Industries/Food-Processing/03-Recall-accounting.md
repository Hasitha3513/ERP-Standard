# I05.03 · Recall accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Account for affected shipments. This is step 3 of the food processing process **Batch traceability**.

## Evidence and screen

Include affected units, consignee, recovered, held on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Batch genealogy](02-Batch-genealogy.md) record and identify the lines still eligible for this step.
2. Account for affected shipments. Compare with **Batch genealogy** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not double count recovered goods.
4. Compare the approved outcome with **recall coverage** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Batch recorder | Capture, correct a draft and submit recall accounting evidence | Assigned scope only. Cannot approve own exception |
| Quality lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M27.04 · Lot recalls](../../Quality/Lot-recalls.md) | `recall`, `recall_target` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not double count recovered goods**. Show the unresolved item to the quality lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
