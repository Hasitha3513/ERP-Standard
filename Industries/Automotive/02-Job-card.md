# I12.02 · Job card

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Track actual work and parts use. This is step 2 of the automotive process **Workshop service**.

## Evidence and screen

Show technician, labour hours, issued parts, returned parts side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Vehicle intake](01-Vehicle-intake.md) record and identify the lines still eligible for this step.
2. Track actual work and parts use. Compare the input to **Vehicle intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not bill unused stock.
4. Pass the accepted revision and unresolved quantities to [Warranty split](03-Warranty-split.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Service adviser | Capture, correct a draft and submit job card evidence | Assigned scope only. Cannot approve own exception |
| Workshop manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M25.04 · Work orders and spares](../../Maintenance/Work-orders-and-spares.md) | `repair_order`, `repair_cost` |
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not bill unused stock**. Show the unresolved item to the workshop manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
