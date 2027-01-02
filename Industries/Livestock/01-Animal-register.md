# I46.01 · Animal register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Verify individual identification. This is step 1 of the livestock process **Herd register**.

## Evidence and screen

Present tag, group, owner, arrival date together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized livestock source document and its effective policy.
2. Verify individual identification. Open a new animal register record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Block duplicate active tags.
4. Pass the accepted revision and unresolved quantities to [Group movement](02-Group-movement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Farm recorder | Capture, correct a draft and submit animal register evidence | Assigned scope only. Cannot approve own exception |
| Herd manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M12.03 · Custody and verification](../../Assets/Custody-and-verification.md) | `asset_transfer`, `asset_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **block duplicate active tags**. Show the unresolved item to the herd manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
