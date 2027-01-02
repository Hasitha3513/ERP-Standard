# I35.01 · Metal intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Separate owned and customer materials. This is step 1 of the jewellery process **Precious material custody**.

## Evidence and screen

Present lot, declared grade, gross weight, owner together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized jewellery source document and its effective policy.
2. Separate owned and customer materials. Open a new metal intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not combine incompatible grades.
4. Pass the accepted revision and unresolved quantities to [Artisan issue](02-Artisan-issue.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Workshop issuer | Capture, correct a draft and submit metal intake evidence | Assigned scope only. Cannot approve own exception |
| Independent custodian | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) | `consignment`, `consignment_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not combine incompatible grades**. Show the unresolved item to the independent custodian, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
