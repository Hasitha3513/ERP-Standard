# I56.03 · COD remittance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match collection and seller remittance. This is step 3 of the courier process **Parcel delivery**.

## Evidence and screen

Include parcel, collected, remitted, beneficiary on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Attempt history](02-Attempt-history.md) record and identify the lines still eligible for this step.
2. Match collection and seller remittance. Compare with **Attempt history** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude uncollected returns from seller payout.
4. Compare the approved outcome with **first-attempt delivery** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Depot coordinator | Capture, correct a draft and submit cod remittance evidence | Assigned scope only. Cannot approve own exception |
| Delivery supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.07 · Cash on delivery](../../Transport/Cash-on-delivery.md) | `cod_sheet`, `cod_event` |
| [M10.03 · Payment batches](../../Treasury/Payment-batches.md) | `payment_batch`, `payment_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude uncollected returns from seller payout**. Show the unresolved item to the delivery supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
