# I48.03 · Attendance credit

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Apply confirmed visits to member allowance. This is step 3 of the sports and member clubs process **Membership and facilities**.

## Evidence and screen

Include session, visit reference, included visits, balance on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Court scheduling](02-Court-scheduling.md) record and identify the lines still eligible for this step.
2. Apply confirmed visits to member allowance. Compare with **Court scheduling** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not charge a cancelled eligible visit.
4. Compare the approved outcome with **court utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Club coordinator | Capture, correct a draft and submit attendance credit evidence | Assigned scope only. Cannot approve own exception |
| Club manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M38.04 · Renewal pause and cancellation](../../Contract-Billing/Renewal-pause-and-cancellation.md) | `contract_amendment`, `amendment_impact` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not charge a cancelled eligible visit**. Show the unresolved item to the club manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
