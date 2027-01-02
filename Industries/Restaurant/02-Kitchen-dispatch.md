# I15.02 · Kitchen dispatch

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Route only changed quantities to kitchen. This is step 2 of the restaurant process **Kitchen and table service**.

## Evidence and screen

Show ticket line, station, sent units, voids side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Table order](01-Table-order.md) record and identify the lines still eligible for this step.
2. Route only changed quantities to kitchen. Compare the input to **Table order**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Cancel prepared items through recorded waste review.
4. Pass the accepted revision and unresolved quantities to [Split check](03-Split-check.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Server | Capture, correct a draft and submit kitchen dispatch evidence | Assigned scope only. Cannot approve own exception |
| Shift lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) | `bom`, `bom_item` |
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **cancel prepared items through recorded waste review**. Show the unresolved item to the shift lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
