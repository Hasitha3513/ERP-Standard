# I56.01 · Parcel acceptance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Issue unique parcel reference. This is step 1 of the courier process **Parcel delivery**.

## Evidence and screen

Present tracking ID, origin, service class, COD due together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized courier source document and its effective policy.
2. Issue unique parcel reference. Open a new parcel acceptance record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Prevent duplicate intake scans.
4. Pass the accepted revision and unresolved quantities to [Attempt history](02-Attempt-history.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Depot coordinator | Capture, correct a draft and submit parcel acceptance evidence | Assigned scope only. Cannot approve own exception |
| Delivery supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M23.02 · Handling units and putaway](../../Warehouse/Handling-units-and-putaway.md) | `handling_unit`, `putaway_task` |
| [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent duplicate intake scans**. Show the unresolved item to the delivery supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
