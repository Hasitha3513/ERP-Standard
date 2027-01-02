# I27.01 · Zone register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Define a consistent measurement boundary. This is step 1 of the water process **District water accounting**.

## Evidence and screen

Present district, inlet meter, outlet meter, period together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized water source document and its effective policy.
2. Define a consistent measurement boundary. Open a new zone register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude cross-period readings.
4. Pass the accepted revision and unresolved quantities to [Consumption aggregation](02-Consumption-aggregation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Meter analyst | Capture, correct a draft and submit zone register evidence | Assigned scope only. Cannot approve own exception |
| District manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M25.01 · Equipment meters](../../Maintenance/Equipment-meters.md) | `equipment`, `meter_reading` |
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude cross-period readings**. Show the unresolved item to the district manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
