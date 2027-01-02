# I15.03 · Split check

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate shared items and close each seat. This is step 3 of the restaurant process **Kitchen and table service**.

## Evidence and screen

Include seat, shared item, share, tender on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Kitchen dispatch](02-Kitchen-dispatch.md) record and identify the lines still eligible for this step.
2. Allocate shared items and close each seat. Compare with **Kitchen dispatch** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Prevent payment of an already closed share.
4. Compare the approved outcome with **kitchen waste rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Server | Capture, correct a draft and submit split check evidence | Assigned scope only. Cannot approve own exception |
| Shift lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) | `pos_payment`, `pos_tender`, `voucher_use` |
| [M19.05 · Refunds and voids](../../POS/Refunds-and-voids.md) | `pos_refund`, `refund_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent payment of an already closed share**. Show the unresolved item to the shift lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
