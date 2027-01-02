# I42.01 · Leaf intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Weigh verified grower deliveries. This is step 1 of the tea plantations process **Estate leaf accounting**.

## Evidence and screen

Present estate, grower, ticket, net kg together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized tea plantations source document and its effective policy.
2. Weigh verified grower deliveries. Open a new leaf intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Deduct container weight once.
4. Pass the accepted revision and unresolved quantities to [Factory pooling](02-Factory-pooling.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Leaf receiving clerk | Capture, correct a draft and submit leaf intake evidence | Assigned scope only. Cannot approve own exception |
| Factory manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.02 · Supplier qualification](../../Procurement/Supplier-qualification.md) | `supplier_profile`, `supplier_check` |
| [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) | `goods_receipt`, `grn_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **deduct container weight once**. Show the unresolved item to the factory manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
