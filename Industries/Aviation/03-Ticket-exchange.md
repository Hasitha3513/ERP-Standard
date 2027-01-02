# I28.03 · Ticket exchange

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile replacement ticket evidence. This is step 3 of the airlines and aviation process **Passenger booking administration**.

## Evidence and screen

Include original ticket, new segment, credit, fare difference on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Booking hold](02-Booking-hold.md) record and identify the lines still eligible for this step.
2. Reconcile replacement ticket evidence. Compare with **Booking hold** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Preserve the original coupon history.
4. Compare the approved outcome with **commercial seat utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Reservations agent | Capture, correct a draft and submit ticket exchange evidence | Assigned scope only. Cannot approve own exception |
| Commercial supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.07 · Returns and credit notes](../../Sales/Returns-and-credit-notes.md) | `sales_return`, `return_line`, `credit_note` |
| [M10.08 · Customer receipts and unapplied cash](../../Treasury/Customer-receipts-and-unapplied-cash.md) | `customer_receipt`, `receipt_match` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve the original coupon history**. Show the unresolved item to the commercial supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
