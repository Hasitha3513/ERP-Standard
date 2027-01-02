# I26.01 · Connection register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify active meter installation. This is step 1 of the electricity process **Meter billing**.

## Evidence and screen

Present premise, meter serial, multiplier, start reading together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized electricity source document and its effective policy.
2. Verify active meter installation. Open a new connection register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not join readings across a replacement.
4. Pass the accepted revision and unresolved quantities to [Reading validation](02-Reading-validation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Meter clerk | Capture, correct a draft and submit connection register evidence | Assigned scope only. Cannot approve own exception |
| Billing supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) | `equipment`, `meter_reading` |
| [M12.03 · Custody and verification](../../Assets/Custody-and-verification.md) | `asset_transfer`, `asset_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not join readings across a replacement**. Show the unresolved item to the billing supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
