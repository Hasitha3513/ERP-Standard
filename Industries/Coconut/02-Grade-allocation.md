# I44.02 · Grade allocation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Separate sale grades and processing inputs. This is step 2 of the coconut plantations process **Harvest and grading**.

## Evidence and screen

Show lot, grade, selected count, rejects side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Harvest lots](01-Harvest-lots.md) record and identify the lines still eligible for this step.
2. Separate sale grades and processing inputs. Compare the input to **Harvest lots**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** One nut can enter only one disposition.
4. Pass the accepted revision and unresolved quantities to [Buyer packing](03-Buyer-packing.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Harvest supervisor | Capture, correct a draft and submit grade allocation evidence | Assigned scope only. Cannot approve own exception |
| Trade manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **one nut can enter only one disposition**. Show the unresolved item to the trade manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
