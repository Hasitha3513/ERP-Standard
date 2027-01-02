# I53.02 · Trip log

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Validate consecutive meter readings. This is step 2 of the vehicle fleets process **Vehicle economics**.

## Evidence and screen

Show odometer start, end, fuel, route side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Vehicle availability](01-Vehicle-availability.md) record and identify the lines still eligible for this step.
2. Validate consecutive meter readings. Compare the input to **Vehicle availability**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Isolate meter replacements and missing distances.
4. Pass the accepted revision and unresolved quantities to [Cost comparison](03-Cost-comparison.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Fleet officer | Capture, correct a draft and submit trip log evidence | Assigned scope only. Cannot approve own exception |
| Transport controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` |
| [M24.06 · Fuel and operating costs](../../Transport/Fuel-and-operating-costs.md) | `trip_log`, `trip_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **isolate meter replacements and missing distances**. Show the unresolved item to the transport controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
