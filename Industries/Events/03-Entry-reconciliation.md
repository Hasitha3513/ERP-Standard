# I38.03 · Entry reconciliation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Count distinct admitted tickets. This is step 3 of the events process **Ticketed events**.

## Evidence and screen

Include ticket, admission time, cancellation, reentry on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Ticket hold](02-Ticket-hold.md) record and identify the lines still eligible for this step.
2. Count distinct admitted tickets. Compare with **Ticket hold** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not treat retries as additional attendance.
4. Compare the approved outcome with **attendance conversion** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Box office agent | Capture, correct a draft and submit entry reconciliation evidence | Assigned scope only. Cannot approve own exception |
| Event controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M33.02 · Webhooks and events](../../Integrations/Webhooks-and-events.md) | `webhook`, `hook_attempt` |
| [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) | `metric`, `metric_source` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not treat retries as additional attendance**. Show the unresolved item to the event controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
