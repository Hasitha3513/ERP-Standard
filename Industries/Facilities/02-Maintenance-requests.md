# I52.02 · Maintenance requests

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Separate recoverable work from landlord responsibility. This is step 2 of the facilities process **Building services**.

## Evidence and screen

Show asset, tenant reference, fault, completion side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Space register](01-Space-register.md) record and identify the lines still eligible for this step.
2. Separate recoverable work from landlord responsibility. Compare the input to **Space register**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Keep disputed repairs outside common costs.
4. Pass the accepted revision and unresolved quantities to [Service allocation](03-Service-allocation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Facilities coordinator | Capture, correct a draft and submit maintenance requests evidence | Assigned scope only. Cannot approve own exception |
| Property manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) | `ticket`, `ticket_event` |
| [M25.04 · Work orders and spares](../../Maintenance/Work-orders-and-spares.md) | `repair_order`, `repair_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep disputed repairs outside common costs**. Show the unresolved item to the property manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
