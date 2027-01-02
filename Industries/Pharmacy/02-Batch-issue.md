# I16.02 · Batch issue

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate only authorized quantities from eligible lots. This is step 2 of the pharmacy process **Dispensing administration**.

## Evidence and screen

Show product, lot, released units, request reference side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Prescription intake](01-Prescription-intake.md) record and identify the lines still eligible for this step.
2. Allocate only authorized quantities from eligible lots. Compare the input to **Prescription intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Exclude expired and recalled stock.
4. Pass the accepted revision and unresolved quantities to [Partial fulfilment](03-Partial-fulfilment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispensing clerk | Capture, correct a draft and submit batch issue evidence | Assigned scope only. Cannot approve own exception |
| Authorized pharmacist | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M22.03 · Reservations](../../Inventory/Reservations.md) | `reservation`, `reserved_stock` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude expired and recalled stock**. Show the unresolved item to the authorized pharmacist, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
