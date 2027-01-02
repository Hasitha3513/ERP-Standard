# I55.03 · Storage statement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile service charges to floor records. This is step 3 of the third-party warehousing process **Third-party storage**.

## Evidence and screen

Include client, period, chargeable days, rate on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Occupancy events](02-Occupancy-events.md) record and identify the lines still eligible for this step.
2. Reconcile service charges to floor records. Compare with **Occupancy events** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude another client from statements.
4. Compare the approved outcome with **pallet capacity usage** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Warehouse clerk | Capture, correct a draft and submit storage statement evidence | Assigned scope only. Cannot approve own exception |
| Contract manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude another client from statements**. Show the unresolved item to the contract manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
