# I16.03 · Partial fulfilment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record actual issue and remaining permission. This is step 3 of the pharmacy process **Dispensing administration**.

## Evidence and screen

Include authorization, issued units, remaining, receipt on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Batch issue](02-Batch-issue.md) record and identify the lines still eligible for this step.
2. Record actual issue and remaining permission. Compare with **Batch issue** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** No automated substitutions or dosage decisions.
4. Compare the approved outcome with **near-expiry stock** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispensing clerk | Capture, correct a draft and submit partial fulfilment evidence | Assigned scope only. Cannot approve own exception |
| Authorized pharmacist | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) | `stock_move`, `stock_line`, `stock_cost` |
| [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **no automated substitutions or dosage decisions**. Show the unresolved item to the authorized pharmacist, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
