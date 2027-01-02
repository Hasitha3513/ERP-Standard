# I50.02 · Meter handover

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm actual usage and condition. This is step 2 of the equipment rental process **Plant hire**.

## Evidence and screen

Show dispatch, initial reading, final reading, included hours side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Hire window](01-Hire-window.md) record and identify the lines still eligible for this step.
2. Confirm actual usage and condition. Compare the input to **Hire window**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Flag meter resets for verification.
4. Pass the accepted revision and unresolved quantities to [Deposit settlement](03-Deposit-settlement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Rental agent | Capture, correct a draft and submit meter handover evidence | Assigned scope only. Cannot approve own exception |
| Fleet supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M36.03 · Checkout and extensions](../../Rentals/Checkout-and-extensions.md) | `rental_dispatch`, `rental_meter` |
| [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) | `equipment`, `meter_reading` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **flag meter resets for verification**. Show the unresolved item to the fleet supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
