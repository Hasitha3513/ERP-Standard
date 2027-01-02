# I01.01 · Price book

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Resolve scanned pack and promotion. This is step 1 of the retail process **Outlet trading**.

## Evidence and screen

Present outlet, barcode, pack size, effective price together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized retail source document and its effective policy.
2. Resolve scanned pack and promotion. Open a new price book record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Reject expired or overlapping exclusive offers.
4. Pass the accepted revision and unresolved quantities to [Tender split](02-Tender-split.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Cashier | Capture, correct a draft and submit price book evidence | Assigned scope only. Cannot approve own exception |
| Store manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.04 · Products and variants](../../Master-Data/Products-and-variants.md) | `product`, `variant` |
| [M03.07 · Pricing and currencies](../../Master-Data/Pricing-and-currencies.md) | `price_list`, `price_band` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject expired or overlapping exclusive offers**. Show the unresolved item to the store manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
