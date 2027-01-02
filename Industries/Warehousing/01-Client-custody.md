# I55.01 · Client custody

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify client ownership at intake. This is step 1 of the third-party warehousing process **Third-party storage**.

## Evidence and screen

Present owner, pallet ID, bin, arrival together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized third-party warehousing source document and its effective policy.
2. Verify client ownership at intake. Open a new client custody record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep same-SKU inventory separated by owner.
4. Pass the accepted revision and unresolved quantities to [Occupancy events](02-Occupancy-events.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Warehouse clerk | Capture, correct a draft and submit client custody evidence | Assigned scope only. Cannot approve own exception |
| Contract manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) | `consignment`, `consignment_line` |
| [M23.01 · Sites zones and bins](../../Warehouse/Sites-zones-and-bins.md) | `warehouse`, `bin` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep same-sku inventory separated by owner**. Show the unresolved item to the contract manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
