# I05.01 · Material intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record verified incoming lots. This is step 1 of the food processing process **Batch traceability**.

## Evidence and screen

Present lot, supplier, expiry, disposition together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized food processing source document and its effective policy.
2. Record verified incoming lots. Open a new material intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Blocked receipts cannot enter available stock.
4. Pass the accepted revision and unresolved quantities to [Batch genealogy](02-Batch-genealogy.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Batch recorder | Capture, correct a draft and submit material intake evidence | Assigned scope only. Cannot approve own exception |
| Quality lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) | `goods_receipt`, `grn_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **blocked receipts cannot enter available stock**. Show the unresolved item to the quality lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
