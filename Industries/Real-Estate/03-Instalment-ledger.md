# I18.03 · Instalment ledger

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match approved stages and collections. This is step 3 of the real estate process **Property transactions**.

## Evidence and screen

Include milestone, due amount, receipt, released unit on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Reservation terms](02-Reservation-terms.md) record and identify the lines still eligible for this step.
2. Match approved stages and collections. Compare with **Reservation terms** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Prevent duplicate milestone demands.
4. Compare the approved outcome with **committed occupancy** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Property officer | Capture, correct a draft and submit instalment ledger evidence | Assigned scope only. Cannot approve own exception |
| Portfolio manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M08.03 · Receivables](../../Accounts/Receivables.md) | `receivable`, `ar_allocation` |
| [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) | `customer_receipt`, `receipt_match` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent duplicate milestone demands**. Show the unresolved item to the portfolio manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
