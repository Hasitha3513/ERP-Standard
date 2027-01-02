# I22.03 · End of term

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Track authorized return or ownership transfer. This is step 3 of the leasing process **Lease servicing**.

## Evidence and screen

Include inspection, residual decision, closure evidence, handover on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Payment application](02-Payment-application.md) record and identify the lines still eligible for this step.
2. Track authorized return or ownership transfer. Compare with **Payment application** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Payment alone cannot transfer title.
4. Compare the approved outcome with **instalment arrears ratio** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Lease officer | Capture, correct a draft and submit end of term evidence | Assigned scope only. Cannot approve own exception |
| Finance reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M12.03 · Custody and verification](../../Assets/Custody-and-verification.md) | `asset_transfer`, `asset_check` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **payment alone cannot transfer title**. Show the unresolved item to the finance reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
