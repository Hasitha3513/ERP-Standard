# I59.03 · Tender handover

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile shift takings by method. This is step 3 of the fuel station process **Forecourt settlement**.

## Evidence and screen

Include cash, card, fleet account, verified drop on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Sales allocation](02-Sales-allocation.md) record and identify the lines still eligible for this step.
2. Reconcile shift takings by method. Compare with **Sales allocation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Account sales must not increase cash due.
4. Compare the approved outcome with **cash drawer difference** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Shift cashier | Capture, correct a draft and submit tender handover evidence | Assigned scope only. Cannot approve own exception |
| Station manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) | `pos_payment`, `pos_tender`, `voucher_use` |
| [M10.02 · Cashbooks and petty cash](../../Treasury/Cashbooks-and-petty-cash.md) | `cashbook`, `cash_entry` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **account sales must not increase cash due**. Show the unresolved item to the station manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
