# I52.03 · Service allocation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Apportion common costs under approved terms. This is step 3 of the facilities process **Building services**.

## Evidence and screen

Include period, eligible cost, area days, charge on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Maintenance requests](02-Maintenance-requests.md) record and identify the lines still eligible for this step.
2. Apportion common costs under approved terms. Compare with **Maintenance requests** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Retain unrecoverable residuals separately.
4. Compare the approved outcome with **recoverable cost coverage** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Facilities coordinator | Capture, correct a draft and submit service allocation evidence | Assigned scope only. Cannot approve own exception |
| Property manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M08.12 · Cost allocation and overheads](../../Accounts/Cost-allocation-and-overheads.md) | `allocation_run`, `allocation_share` |
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **retain unrecoverable residuals separately**. Show the unresolved item to the property manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
