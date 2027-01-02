# I33.01 · Artwork control

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Approve exact artwork before scheduling. This is step 1 of the printing and packaging process **Print production**.

## Evidence and screen

Present job, proof version, trim size, client signoff together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized printing and packaging source document and its effective policy.
2. Approve exact artwork before scheduling. Open a new artwork control record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Withdraw superseded proofs.
4. Pass the accepted revision and unresolved quantities to [Sheet planning](02-Sheet-planning.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Estimator | Capture, correct a draft and submit artwork control evidence | Assigned scope only. Cannot approve own exception |
| Production lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M34.02 · Design revisions](../../Product-Lifecycle/Design-revisions.md) | `design_record`, `design_version` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **withdraw superseded proofs**. Show the unresolved item to the production lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
