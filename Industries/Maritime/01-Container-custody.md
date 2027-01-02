# I29.01 · Container custody

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Track gate-out and gate-in events. This is step 1 of the maritime process **Container turnaround**.

## Evidence and screen

Present container, terminal, gate time, condition together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized maritime source document and its effective policy.
2. Track gate-out and gate-in events. Open a new container custody record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Preserve original terminal timestamps.
4. Pass the accepted revision and unresolved quantities to [Free time](02-Free-time.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Shipping coordinator | Capture, correct a draft and submit container custody evidence | Assigned scope only. Cannot approve own exception |
| Freight controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) | `shipment`, `shipment_milestone`, `shipment_item` |
| [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve original terminal timestamps**. Show the unresolved item to the freight controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
