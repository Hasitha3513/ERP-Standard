# I32.01 · Yarn allocation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Track material by production batch. This is step 1 of the textiles process **Fabric roll accounting**.

## Evidence and screen

Present batch, yarn lot, issue, return together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized textiles source document and its effective policy.
2. Track material by production batch. Open a new yarn allocation record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Preserve source lots on splits.
4. Pass the accepted revision and unresolved quantities to [Roll inspection](02-Roll-inspection.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Production clerk | Capture, correct a draft and submit yarn allocation evidence | Assigned scope only. Cannot approve own exception |
| Mill supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) | `production_order`, `production_input`, `operation_result` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve source lots on splits**. Show the unresolved item to the mill supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
