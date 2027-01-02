# I37.01 · Itinerary

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Build the dated package. This is step 1 of the travel process **Tour packages**.

## Evidence and screen

Present departure, party size, service dates, currency together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized travel source document and its effective policy.
2. Build the dated package. Open a new itinerary record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Separate provisional and confirmed inventory.
4. Pass the accepted revision and unresolved quantities to [Supplier allotment](02-Supplier-allotment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Travel consultant | Capture, correct a draft and submit itinerary evidence | Assigned scope only. Cannot approve own exception |
| Tour manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M17.04 · Opportunities and pipeline](../../CRM/Opportunities-and-pipeline.md) | `opportunity`, `deal_stage` |
| [M18.01 · Quotations and discounts](../../Sales/Quotations-and-discounts.md) | `quotation`, `quote_line`, `quote_approval` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **separate provisional and confirmed inventory**. Show the unresolved item to the tour manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
