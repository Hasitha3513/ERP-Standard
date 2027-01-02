# I31.01 · Storage register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify authorized custody balances. This is step 1 of the oil and gas process **Bulk fuel custody**.

## Evidence and screen

Present tank reference, product, owner, agreed unit together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized oil and gas source document and its effective policy.
2. Identify authorized custody balances. Open a new storage register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep third-party holdings separate.
4. Pass the accepted revision and unresolved quantities to [Movement documents](02-Movement-documents.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Terminal clerk | Capture, correct a draft and submit storage register evidence | Assigned scope only. Cannot approve own exception |
| Inventory controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) | `consignment`, `consignment_line` |
| [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) | `equipment`, `meter_reading` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep third-party holdings separate**. Show the unresolved item to the inventory controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
