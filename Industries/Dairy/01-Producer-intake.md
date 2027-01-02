# I58.01 · Producer intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify each verified delivery. This is step 1 of the dairy process **Collection centre accounting**.

## Evidence and screen

Present producer, route, collection ticket, litres together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized dairy source document and its effective policy.
2. Identify each verified delivery. Open a new producer intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Protect supplier-specific results.
4. Pass the accepted revision and unresolved quantities to [Acceptance evidence](02-Acceptance-evidence.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Collection clerk | Capture, correct a draft and submit producer intake evidence | Assigned scope only. Cannot approve own exception |
| Settlement manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.02 · Supplier qualification](../../Procurement/Supplier-qualification.md) | `supplier_profile`, `supplier_check` |
| [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) | `goods_receipt`, `grn_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **protect supplier-specific results**. Show the unresolved item to the settlement manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
