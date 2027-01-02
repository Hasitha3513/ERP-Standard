# I51.03 · Charge run

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Apply agreed proration and usage. This is step 3 of the subscription services process **Recurring service plans**.

## Evidence and screen

Include interval, eligible days, excess units, invoice on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Pause accounting](02-Pause-accounting.md) record and identify the lines still eligible for this step.
2. Apply agreed proration and usage. Compare with **Pause accounting** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not charge an interval twice.
4. Compare the approved outcome with **renewal rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Contract officer | Capture, correct a draft and submit charge run evidence | Assigned scope only. Cannot approve own exception |
| Billing manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |
| [M08.11 · Revenue recognition schedules](../../Accounts/Revenue-recognition-schedules.md) | `revenue_plan`, `performance_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not charge an interval twice**. Show the unresolved item to the billing manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
