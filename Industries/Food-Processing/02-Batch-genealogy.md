# I05.02 · Batch genealogy

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Connect all consumed lots to outputs. This is step 2 of the food processing process **Batch traceability**.

## Evidence and screen

Show input lot, output lot, quantity, rework side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Material intake](01-Material-intake.md) record and identify the lines still eligible for this step.
2. Connect all consumed lots to outputs. Compare the input to **Material intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Preserve rework links between batches.
4. Pass the accepted revision and unresolved quantities to [Recall accounting](03-Recall-accounting.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Batch recorder | Capture, correct a draft and submit batch genealogy evidence | Assigned scope only. Cannot approve own exception |
| Quality lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) | `production_order`, `production_input`, `operation_result` |
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve rework links between batches**. Show the unresolved item to the quality lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
