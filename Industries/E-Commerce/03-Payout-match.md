# I49.03 · Payout match

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match expected deposit to bank statement. This is step 3 of the e commerce process **Online order settlement**.

## Evidence and screen

Include payout, captured amount, refund, fees on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Gateway event](02-Gateway-event.md) record and identify the lines still eligible for this step.
2. Match expected deposit to bank statement. Compare with **Gateway event** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not post a second receipt for a payout.
4. Compare the approved outcome with **payout realization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Channel operator | Capture, correct a draft and submit payout match evidence | Assigned scope only. Cannot approve own exception |
| Settlement reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M20.05 · Settlement fees](../../E-Commerce/Settlement-fees.md) | `payout`, `payout_line` |
| [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) | `statement`, `statement_line`, `bank_match` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not post a second receipt for a payout**. Show the unresolved item to the settlement reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
