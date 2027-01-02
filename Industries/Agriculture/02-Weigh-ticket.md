# I08.02 · Weigh ticket

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Calculate collected net weight. This is step 2 of the agriculture process **Field harvest**.

## Evidence and screen

Show ticket, gross kg, tare kg, crew side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Crop cycle](01-Crop-cycle.md) record and identify the lines still eligible for this step.
2. Calculate collected net weight. Compare the input to **Crop cycle**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Reject tare above gross.
4. Pass the accepted revision and unresolved quantities to [Grading](03-Grading.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Field clerk | Capture, correct a draft and submit weigh ticket evidence | Assigned scope only. Cannot approve own exception |
| Estate manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject tare above gross**. Show the unresolved item to the estate manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
