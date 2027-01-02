# I39.01 · Matter acceptance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record an authorized conflict review. This is step 1 of the law firms process **Matter administration**.

## Evidence and screen

Present client token, matter, conflict decision, access group together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized law firms source document and its effective policy.
2. Record an authorized conflict review. Open a new matter acceptance record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not expose unrelated matter details.
4. Pass the accepted revision and unresolved quantities to [Time recording](02-Time-recording.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Matter coordinator | Capture, correct a draft and submit matter acceptance evidence | Assigned scope only. Cannot approve own exception |
| Responsible partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |
| [M02.04 · Role assignments](../../Identity/Role-assignments.md) | `role_assignment`, `access_review` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not expose unrelated matter details**. Show the unresolved item to the responsible partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
