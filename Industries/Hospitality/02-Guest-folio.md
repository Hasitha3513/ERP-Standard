# I07.02 · Guest folio

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Route accepted outlet charges to the folio. This is step 2 of the hotels and resorts process **Hotel stay**.

## Evidence and screen

Show stay, night, room charge, outlet reference side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Room inventory](01-Room-inventory.md) record and identify the lines still eligible for this step.
2. Route accepted outlet charges to the folio. Compare the input to **Room inventory**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Never collect a transferred charge twice.
4. Pass the accepted revision and unresolved quantities to [Night audit](03-Night-audit.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Front desk agent | Capture, correct a draft and submit guest folio evidence | Assigned scope only. Cannot approve own exception |
| Night auditor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` |
| [M19.04 · Split tenders and vouchers](../../POS/Split-tenders-and-vouchers.md) | `pos_payment`, `pos_tender`, `voucher_use` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **never collect a transferred charge twice**. Show the unresolved item to the night auditor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
