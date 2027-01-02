# I30.01 · Haul register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify the approved commercial load. This is step 1 of the mining and quarrying process **Quarry dispatch**.

## Evidence and screen

Present vehicle, source zone, material grade, ticket together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized mining and quarrying source document and its effective policy.
2. Identify the approved commercial load. Open a new haul register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not combine different material grades.
4. Pass the accepted revision and unresolved quantities to [Weighbridge pair](02-Weighbridge-pair.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Weighbridge clerk | Capture, correct a draft and submit haul register evidence | Assigned scope only. Cannot approve own exception |
| Dispatch manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.01 · Vehicle register](../../Transport/Vehicle-register.md) | `vehicle`, `vehicle_document` |
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not combine different material grades**. Show the unresolved item to the dispatch manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
