# I32.03 · Grade release

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Release conforming length by grade. This is step 3 of the textiles process **Fabric roll accounting**.

## Evidence and screen

Include usable length, grade, roll label, customer on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Roll inspection](02-Roll-inspection.md) record and identify the lines still eligible for this step.
2. Release conforming length by grade. Compare with **Roll inspection** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude held sections from available stock.
4. Compare the approved outcome with **grade yield** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Production clerk | Capture, correct a draft and submit grade release evidence | Assigned scope only. Cannot approve own exception |
| Mill supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |
| [M22.03 · Reservations](../../Inventory/Reservations.md) | `reservation`, `reserved_stock` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude held sections from available stock**. Show the unresolved item to the mill supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
