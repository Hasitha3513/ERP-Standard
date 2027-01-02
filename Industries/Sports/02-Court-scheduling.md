# I48.02 · Court scheduling

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve available facility intervals. This is step 2 of the sports and member clubs process **Membership and facilities**.

## Evidence and screen

Show court, start, duration, booking side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Membership plan](01-Membership-plan.md) record and identify the lines still eligible for this step.
2. Reserve available facility intervals. Compare the input to **Membership plan**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Reject conflicting exclusive bookings.
4. Pass the accepted revision and unresolved quantities to [Attendance credit](03-Attendance-credit.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Club coordinator | Capture, correct a draft and submit court scheduling evidence | Assigned scope only. Cannot approve own exception |
| Club manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M36.01 · Rental pool and rates](../../Rentals/Rental-pool-and-rates.md) | `rental_item`, `rental_rate` |
| [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) | `rental_booking`, `booking_unit` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject conflicting exclusive bookings**. Show the unresolved item to the club manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
