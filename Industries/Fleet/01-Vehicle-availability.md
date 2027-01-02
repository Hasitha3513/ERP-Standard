# I53.01 · Vehicle availability

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm eligible planned usage. This is step 1 of the vehicle fleets process **Vehicle economics**.

## Evidence and screen

Present registration, driver, assignment, service block together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized vehicle fleets source document and its effective policy.
2. Confirm eligible planned usage. Open a new vehicle availability record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** An unresolved blocking repair prevents dispatch.
4. Pass the accepted revision and unresolved quantities to [Trip log](02-Trip-log.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Fleet officer | Capture, correct a draft and submit vehicle availability evidence | Assigned scope only. Cannot approve own exception |
| Transport controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.01 · Vehicle register](../../Transport/Vehicle-register.md) | `vehicle`, `vehicle_document` |
| [M24.02 · Driver qualifications](../../Transport/Driver-qualifications.md) | `driver`, `driver_class`, `driver_availability` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **an unresolved blocking repair prevents dispatch**. Show the unresolved item to the transport controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
