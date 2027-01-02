# I34.01 · Customer specification

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Freeze approved dimensions and finish. This is step 1 of the furniture process **Made-to-order furniture**.

## Evidence and screen

Present room, dimensions, finish, accepted drawing together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized furniture source document and its effective policy.
2. Freeze approved dimensions and finish. Open a new customer specification record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Use one unit system per calculation.
4. Pass the accepted revision and unresolved quantities to [Cut list](02-Cut-list.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Design adviser | Capture, correct a draft and submit customer specification evidence | Assigned scope only. Cannot approve own exception |
| Workshop manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.01 · Quotations and discounts](../../Sales/Quotations-and-discounts.md) | `quotation`, `quote_line`, `quote_approval` |
| [M34.02 · Design revisions](../../Product-Lifecycle/Design-revisions.md) | `design_record`, `design_version` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **use one unit system per calculation**. Show the unresolved item to the workshop manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
