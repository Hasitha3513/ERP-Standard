# I44.03 · Buyer packing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm whole packs and residual inventory. This is step 3 of the coconut plantations process **Harvest and grading**.

## Evidence and screen

Include grade, pack size, packs, loose count on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Grade allocation](02-Grade-allocation.md) record and identify the lines still eligible for this step.
2. Confirm whole packs and residual inventory. Compare with **Grade allocation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Retain loose units for the next eligible pack.
4. Compare the approved outcome with **whole-pack utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Harvest supervisor | Capture, correct a draft and submit buyer packing evidence | Assigned scope only. Cannot approve own exception |
| Trade manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.05 · Units and conversions](../../Master-Data/Units-and-conversions.md) | `unit`, `conversion` |
| [M23.05 · Packing and staging](../../Warehouse/Packing-and-staging.md) | `package`, `package_content` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **retain loose units for the next eligible pack**. Show the unresolved item to the trade manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
