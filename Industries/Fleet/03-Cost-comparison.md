# I53.03 · Cost comparison

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compute weighted operating cost. This is step 3 of the vehicle fleets process **Vehicle economics**.

## Evidence and screen

Include eligible expense, distance, period, vehicle class on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Trip log](02-Trip-log.md) record and identify the lines still eligible for this step.
2. Compute weighted operating cost. Compare with **Trip log** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude missing distance and disclose omitted trips.
4. Compare the approved outcome with **fleet availability** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Fleet officer | Capture, correct a draft and submit cost comparison evidence | Assigned scope only. Cannot approve own exception |
| Transport controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M25.02 · Preventive schedules](../../Maintenance/Preventive-schedules.md) | `service_plan`, `service_trigger` |
| [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) | `metric`, `metric_source` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude missing distance and disclose omitted trips**. Show the unresolved item to the transport controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
