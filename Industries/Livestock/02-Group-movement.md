# I46.02 · Group movement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Transfer custody with paired evidence. This is step 2 of the livestock process **Herd register**.

## Evidence and screen

Show tag, origin, destination, event date side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Animal register](01-Animal-register.md) record and identify the lines still eligible for this step.
2. Transfer custody with paired evidence. Compare the input to **Animal register**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** An internal transfer cannot change total headcount.
4. Pass the accepted revision and unresolved quantities to [Herd census](03-Herd-census.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Farm recorder | Capture, correct a draft and submit group movement evidence | Assigned scope only. Cannot approve own exception |
| Herd manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.04 · Transfers and transit](../../Inventory/Transfers-and-transit.md) | `stock_transfer`, `transfer_line` |
| [M31.06 · Audit trail and evidence](../../Compliance/Audit-trail-and-evidence.md) | `audit_stream`, `audit_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **an internal transfer cannot change total headcount**. Show the unresolved item to the herd manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
