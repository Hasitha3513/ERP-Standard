# I06.03 · Retention release

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Issue incremental certificate and track holdback. This is step 3 of the construction process **Contract certification**.

## Evidence and screen

Include certificate, retention, release evidence on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Progress measurement](02-Progress-measurement.md) record and identify the lines still eligible for this step.
2. Issue incremental certificate and track holdback. Compare with **Progress measurement** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Keep unpaid retention separate from due cash.
4. Compare the approved outcome with **remaining retention** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Quantity surveyor | Capture, correct a draft and submit retention release evidence | Assigned scope only. Cannot approve own exception |
| Contract manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.05 · Milestones retention and handover](../../Projects/Milestones-retention-and-handover.md) | `certificate`, `retention_release` |
| [M08.03 · Receivables](../../Accounts/Receivables.md) | `receivable`, `ar_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep unpaid retention separate from due cash**. Show the unresolved item to the contract manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
