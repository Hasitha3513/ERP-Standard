# I30.03 · Stockpile issue

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile dispatched weight to stock movement. This is step 3 of the mining and quarrying process **Quarry dispatch**.

## Evidence and screen

Include stockpile, net tonnes, consignee, delivery on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Weighbridge pair](02-Weighbridge-pair.md) record and identify the lines still eligible for this step.
2. Reconcile dispatched weight to stock movement. Compare with **Weighbridge pair** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Require documented differences between scales.
4. Compare the approved outcome with **scale discrepancy** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Weighbridge clerk | Capture, correct a draft and submit stockpile issue evidence | Assigned scope only. Cannot approve own exception |
| Dispatch manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |
| [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **require documented differences between scales**. Show the unresolved item to the dispatch manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
