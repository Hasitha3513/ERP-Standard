# I18.01 · Unit availability

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify units for sale or occupancy. This is step 1 of the real estate process **Property transactions**.

## Evidence and screen

Present project, unit, tenure, blocked dates together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized real estate source document and its effective policy.
2. Identify units for sale or occupancy. Open a new unit availability record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Reject overlapping exclusive commitments.
4. Pass the accepted revision and unresolved quantities to [Reservation terms](02-Reservation-terms.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Property officer | Capture, correct a draft and submit unit availability evidence | Assigned scope only. Cannot approve own exception |
| Portfolio manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.01 · Estimates and BOQ](../../Projects/Estimates-and-BOQ.md) | `project`, `boq_item` |
| [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) | `rental_booking`, `booking_unit` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject overlapping exclusive commitments**. Show the unresolved item to the portfolio manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
