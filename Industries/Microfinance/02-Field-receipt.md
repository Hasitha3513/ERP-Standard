# I21.02 · Field receipt

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record customer acknowledgement. This is step 2 of the microfinance process **Field collections**.

## Evidence and screen

Show device ID, instalment, amount, receipt time side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Repayment schedule](01-Repayment-schedule.md) record and identify the lines still eligible for this step.
2. Record customer acknowledgement. Compare the input to **Repayment schedule**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Retain stable receipt references while offline.
4. Pass the accepted revision and unresolved quantities to [Cash handover](03-Cash-handover.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Collection officer | Capture, correct a draft and submit field receipt evidence | Assigned scope only. Cannot approve own exception |
| Branch supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.06 · Offline synchronization](../../POS/Offline-synchronization.md) | `pos_device`, `sync_item` |
| [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) | `customer_receipt`, `receipt_match` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **retain stable receipt references while offline**. Show the unresolved item to the branch supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
