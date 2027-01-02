# I04.03 · Ratio packing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Build buyer-specific assortment. This is step 3 of the apparel process **Style production**.

## Evidence and screen

Include carton, size, passed units, label on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Cut bundles](02-Cut-bundles.md) record and identify the lines still eligible for this step.
2. Build buyer-specific assortment. Compare with **Cut bundles** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Only inspected units qualify.
4. Compare the approved outcome with **fabric utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Merchandiser | Capture, correct a draft and submit ratio packing evidence | Assigned scope only. Cannot approve own exception |
| Production manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M23.05 · Packing and staging](../../Warehouse/Packing-and-staging.md) | `package`, `package_content` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **only inspected units qualify**. Show the unresolved item to the production manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
