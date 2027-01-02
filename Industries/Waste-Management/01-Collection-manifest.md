# I47.01 · Collection manifest

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify contractual collection event. This is step 1 of the waste management process **Collection accounting**.

## Evidence and screen

Present customer, route, material class, collection ID together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized waste management source document and its effective policy.
2. Verify contractual collection event. Open a new collection manifest record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not combine incompatible billing units.
4. Pass the accepted revision and unresolved quantities to [Facility ticket](02-Facility-ticket.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Route clerk | Capture, correct a draft and submit collection manifest evidence | Assigned scope only. Cannot approve own exception |
| Facility supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.03 · Routes and stops](../../Transport/Routes-and-stops.md) | `route`, `route_stop` |
| [M24.04 · Trips and load manifests](../../Transport/Trips-and-load-manifests.md) | `trip`, `manifest_line`, `trip_assignment` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not combine incompatible billing units**. Show the unresolved item to the facility supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
