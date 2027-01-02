# I50.01 · Hire window

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve an eligible serial. This is step 1 of the equipment rental process **Plant hire**.

## Evidence and screen

Present asset, checkout, expected return, buffer together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized equipment rental source document and its effective policy.
2. Reserve an eligible serial. Open a new hire window record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Include inspection time in capacity.
4. Pass the accepted revision and unresolved quantities to [Meter handover](02-Meter-handover.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Rental agent | Capture, correct a draft and submit hire window evidence | Assigned scope only. Cannot approve own exception |
| Fleet supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M36.01 · Rental pool and rates](../../Rentals/Rental-pool-and-rates.md) | `rental_item`, `rental_rate` |
| [M36.02 · Reservations and deposits](../../Rentals/Reservations-and-deposits.md) | `rental_booking`, `booking_unit` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **include inspection time in capacity**. Show the unresolved item to the fleet supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
