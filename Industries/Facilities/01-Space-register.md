# I52.01 · Space register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Identify chargeable occupied spaces. This is step 1 of the facilities process **Building services**.

## Evidence and screen

Present building, floor, area, occupation dates together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized facilities source document and its effective policy.
2. Identify chargeable occupied spaces. Open a new space register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not include excluded common space twice.
4. Pass the accepted revision and unresolved quantities to [Maintenance requests](02-Maintenance-requests.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Facilities coordinator | Capture, correct a draft and submit space register evidence | Assigned scope only. Cannot approve own exception |
| Property manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M12.01 · Capitalization and asset register](../../Assets/Capitalization-and-asset-register.md) | `asset`, `capital_cost`, `asset_location` |
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not include excluded common space twice**. Show the unresolved item to the property manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
