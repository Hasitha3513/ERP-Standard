# I38.02 · Ticket hold

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Convert valid holds to issued tickets. This is step 2 of the events process **Ticketed events**.

## Evidence and screen

Show seat reference, cart, expiry, payment side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Seat plan](01-Seat-plan.md) record and identify the lines still eligible for this step.
2. Convert valid holds to issued tickets. Compare the input to **Seat plan**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Prevent concurrent claims on a seat.
4. Pass the accepted revision and unresolved quantities to [Entry reconciliation](03-Entry-reconciliation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Box office agent | Capture, correct a draft and submit ticket hold evidence | Assigned scope only. Cannot approve own exception |
| Event controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M20.02 · Cart and checkout](../../E-Commerce/Cart-and-checkout.md) | `cart`, `cart_item` |
| [M20.03 · Gateway payments and refunds](../../E-Commerce/Gateway-payments-and-refunds.md) | `gateway_payment`, `gateway_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent concurrent claims on a seat**. Show the unresolved item to the event controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
