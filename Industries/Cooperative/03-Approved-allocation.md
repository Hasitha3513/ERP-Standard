# I41.03 · Approved allocation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate only the authorized distribution pool. This is step 3 of the cooperative process **Member patronage**.

## Evidence and screen

Include pool, eligible weight, share, balance on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Trading record](02-Trading-record.md) record and identify the lines still eligible for this step.
2. Allocate only the authorized distribution pool. Compare with **Trading record** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not distribute when total eligible activity is zero.
4. Compare the approved outcome with **participation rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Member registrar | Capture, correct a draft and submit approved allocation evidence | Assigned scope only. Cannot approve own exception |
| Committee reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M08.12 · Cost allocation and overheads](../../Accounts/Cost-allocation-and-overheads.md) | `allocation_run`, `allocation_share` |
| [M10.03 · Payment batches](../../Treasury/Payment-batches.md) | `payment_batch`, `payment_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not distribute when total eligible activity is zero**. Show the unresolved item to the committee reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
