# I07.03 · Night audit

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Balance folio and notify housekeeping. This is step 3 of the hotels and resorts process **Hotel stay**.

## Evidence and screen

Include business date, deposit, settlement, room status on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Guest folio](02-Guest-folio.md) record and identify the lines still eligible for this step.
2. Balance folio and notify housekeeping. Compare with **Guest folio** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Keep unsettled late charges visible.
4. Compare the approved outcome with **room occupancy** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Front desk agent | Capture, correct a draft and submit night audit evidence | Assigned scope only. Cannot approve own exception |
| Night auditor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) | `customer_receipt`, `receipt_match` |
| [M08.05 · Accruals and prepayments](../../Accounts/Accruals-and-prepayments.md) | `deferral`, `deferral_slice` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep unsettled late charges visible**. Show the unresolved item to the night auditor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
