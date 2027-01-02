# I28.02 · Booking hold

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve seats for all requested segments. This is step 2 of the airlines and aviation process **Passenger booking administration**.

## Evidence and screen

Show passenger token, segment, party size, expiry side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Segment inventory](01-Segment-inventory.md) record and identify the lines still eligible for this step.
2. Reserve seats for all requested segments. Compare the input to **Segment inventory**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Release incomplete multi-leg holds.
4. Pass the accepted revision and unresolved quantities to [Ticket exchange](03-Ticket-exchange.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Reservations agent | Capture, correct a draft and submit booking hold evidence | Assigned scope only. Cannot approve own exception |
| Commercial supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.04 · Orders and backorders](../../Sales/Orders-and-backorders.md) | `sales_order`, `sales_line`, `order_address` |
| [M22.03 · Reservations](../../Inventory/Reservations.md) | `reservation`, `reserved_stock` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **release incomplete multi-leg holds**. Show the unresolved item to the commercial supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
