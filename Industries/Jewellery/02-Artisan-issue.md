# I35.02 · Artisan issue

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record signed custody by job. This is step 2 of the jewellery process **Precious material custody**.

## Evidence and screen

Show job, issued weight, stone weight, return reference side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Metal intake](01-Metal-intake.md) record and identify the lines still eligible for this step.
2. Record signed custody by job. Compare the input to **Metal intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Exclude stones from metal-only comparison.
4. Pass the accepted revision and unresolved quantities to [Weight reconciliation](03-Weight-reconciliation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Workshop issuer | Capture, correct a draft and submit artisan issue evidence | Assigned scope only. Cannot approve own exception |
| Independent custodian | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) | `production_order`, `production_input`, `operation_result` |
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude stones from metal-only comparison**. Show the unresolved item to the independent custodian, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
