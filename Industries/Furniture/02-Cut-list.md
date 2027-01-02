# I34.02 · Cut list

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate pieces to compatible stock. This is step 2 of the furniture process **Made-to-order furniture**.

## Evidence and screen

Show component, required length, trim, stock piece side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Customer specification](01-Customer-specification.md) record and identify the lines still eligible for this step.
2. Allocate pieces to compatible stock. Compare the input to **Customer specification**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Respect material and grain restrictions.
4. Pass the accepted revision and unresolved quantities to [Installation](03-Installation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Design adviser | Capture, correct a draft and submit cut list evidence | Assigned scope only. Cannot approve own exception |
| Workshop manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) | `bom`, `bom_item` |
| [M22.03 · Reservations](../../Inventory/Reservations.md) | `reservation`, `reserved_stock` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **respect material and grain restrictions**. Show the unresolved item to the workshop manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
