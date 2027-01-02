# I16.01 · Prescription intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record the external authorization reference. This is step 1 of the pharmacy process **Dispensing administration**.

## Evidence and screen

Present restricted reference, issuer, review state, expiry together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized pharmacy source document and its effective policy.
2. Record the external authorization reference. Open a new prescription intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Only an authorized professional can clear a hold.
4. Pass the accepted revision and unresolved quantities to [Batch issue](02-Batch-issue.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispensing clerk | Capture, correct a draft and submit prescription intake evidence | Assigned scope only. Cannot approve own exception |
| Authorized pharmacist | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |
| [M31.02 · Policies and obligations](../../Compliance/Policies-and-obligations.md) | `obligation`, `obligation_task` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **only an authorized professional can clear a hold**. Show the unresolved item to the authorized pharmacist, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
