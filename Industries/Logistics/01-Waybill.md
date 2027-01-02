# I03.01 · Waybill

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Validate consignment and promised window. This is step 1 of the logistics process **Consignment freight**.

## Evidence and screen

Present shipper, destination, packages, weight together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized logistics source document and its effective policy.
2. Validate consignment and promised window. Open a new waybill record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Retain individual waybills on shared trips.
4. Pass the accepted revision and unresolved quantities to [Load consolidation](02-Load-consolidation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispatcher | Capture, correct a draft and submit waybill evidence | Assigned scope only. Cannot approve own exception |
| Transport manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.03 · Routes and stops](../../Transport/Routes-and-stops.md) | `route`, `route_stop` |
| [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) | `shipment`, `shipment_milestone`, `shipment_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **retain individual waybills on shared trips**. Show the unresolved item to the transport manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
