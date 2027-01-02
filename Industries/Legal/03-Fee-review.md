# I39.03 · Fee review

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Prepare reviewed client statement. This is step 3 of the law firms process **Matter administration**.

## Evidence and screen

Include approved units, agreed rate, expenses, reductions on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Time recording](02-Time-recording.md) record and identify the lines still eligible for this step.
2. Prepare reviewed client statement. Compare with **Time recording** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Separate third-party funds from operating fees.
4. Compare the approved outcome with **fee realization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Matter coordinator | Capture, correct a draft and submit fee review evidence | Assigned scope only. Cannot approve own exception |
| Responsible partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M13.02 · Receipts and mileage claims](../../Expenses/Receipts-and-mileage-claims.md) | `expense_claim`, `expense_item` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **separate third-party funds from operating fees**. Show the unresolved item to the responsible partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
