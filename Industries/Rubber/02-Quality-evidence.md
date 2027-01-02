# I43.02 · Quality evidence

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match an externally approved measurement. This is step 2 of the rubber plantations process **Rubber purchase settlement**.

## Evidence and screen

Show lot, approved fraction, certificate, revision side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Grower receipt](01-Grower-receipt.md) record and identify the lines still eligible for this step.
2. Match an externally approved measurement. Compare the input to **Grower receipt**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not estimate a missing quality fraction.
4. Pass the accepted revision and unresolved quantities to [Settlement weight](03-Settlement-weight.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Receiving clerk | Capture, correct a draft and submit quality evidence evidence | Assigned scope only. Cannot approve own exception |
| Quality reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not estimate a missing quality fraction**. Show the unresolved item to the quality reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
