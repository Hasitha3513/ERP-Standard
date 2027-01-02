# I31.02 · Movement documents

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record externally verified commercial movements. This is step 2 of the oil and gas process **Bulk fuel custody**.

## Evidence and screen

Show transfer reference, accepted receipt, issue, cutoff side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Storage register](01-Storage-register.md) record and identify the lines still eligible for this step.
2. Record externally verified commercial movements. Compare the input to **Storage register**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Require matching measurement basis.
4. Pass the accepted revision and unresolved quantities to [Period balance](03-Period-balance.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Terminal clerk | Capture, correct a draft and submit movement documents evidence | Assigned scope only. Cannot approve own exception |
| Inventory controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.04 · Transfers and transit](../../Inventory/Transfers-and-transit.md) | `stock_transfer`, `transfer_line` |
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **require matching measurement basis**. Show the unresolved item to the inventory controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
