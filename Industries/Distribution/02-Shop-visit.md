# I02.02 · Shop visit

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record delivered quantities and collections. This is step 2 of the distribution process **Van sales**.

## Evidence and screen

Show stop, signed units, receipt, credit side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Route allocation](01-Route-allocation.md) record and identify the lines still eligible for this step.
2. Record delivered quantities and collections. Compare the input to **Route allocation**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Separate credit sales from collected cash.
4. Pass the accepted revision and unresolved quantities to [Depot return](03-Depot-return.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Route seller | Capture, correct a draft and submit shop visit evidence | Assigned scope only. Cannot approve own exception |
| Depot supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` |
| [M24.07 · Cash on delivery](../../Transport/Cash-on-delivery.md) | `cod_sheet`, `cod_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **separate credit sales from collected cash**. Show the unresolved item to the depot supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
