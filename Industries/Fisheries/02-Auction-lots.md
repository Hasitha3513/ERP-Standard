# I45.02 · Auction lots

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate accepted bids to distinct quantities. This is step 2 of the fisheries process **Landing and auction**.

## Evidence and screen

Show grade, offer weight, buyer, accepted rate side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Landing receipt](01-Landing-receipt.md) record and identify the lines still eligible for this step.
2. Allocate accepted bids to distinct quantities. Compare the input to **Landing receipt**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not sell more than the eligible weight.
4. Pass the accepted revision and unresolved quantities to [Seller settlement](03-Seller-settlement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Landing clerk | Capture, correct a draft and submit auction lots evidence | Assigned scope only. Cannot approve own exception |
| Auction supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.01 · Quotations and discounts](../../Sales/Quotations-and-discounts.md) | `quotation`, `quote_line`, `quote_approval` |
| [M22.03 · Reservations](../../Inventory/Reservations.md) | `reservation`, `reserved_stock` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not sell more than the eligible weight**. Show the unresolved item to the auction supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
