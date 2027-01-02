# I03.02 · Load consolidation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Calculate load after every stop. This is step 2 of the logistics process **Consignment freight**.

## Evidence and screen

Show trip, leg, pickup, delivery side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Waybill](01-Waybill.md) record and identify the lines still eligible for this step.
2. Calculate load after every stop. Compare the input to **Waybill**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Check volume and mass independently.
4. Pass the accepted revision and unresolved quantities to [Carrier settlement](03-Carrier-settlement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispatcher | Capture, correct a draft and submit load consolidation evidence | Assigned scope only. Cannot approve own exception |
| Transport manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` |
| [M24.10 · Freight planning and route capacity](../../Transport/Freight-planning-and-route-capacity.md) | `load_plan`, `load_leg` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **check volume and mass independently**. Show the unresolved item to the transport manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
