# I20.01 · Policy snapshot

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Capture coverage evidence for review. This is step 1 of the insurance process **Claims administration**.

## Evidence and screen

Present policy reference, incident date, version, claimant token together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized insurance source document and its effective policy.
2. Capture coverage evidence for review. Open a new policy snapshot record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Never infer eligibility from current status alone.
4. Pass the accepted revision and unresolved quantities to [Claim assessment](02-Claim-assessment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Claims handler | Capture, correct a draft and submit policy snapshot evidence | Assigned scope only. Cannot approve own exception |
| Claims supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **never infer eligibility from current status alone**. Show the unresolved item to the claims supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
