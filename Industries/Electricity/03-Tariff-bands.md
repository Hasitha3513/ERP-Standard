# I26.03 · Tariff bands

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Price the approved consumption increment. This is step 3 of the electricity process **Meter billing**.

## Evidence and screen

Include period, band width, unit price, consumption on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Reading validation](02-Reading-validation.md) record and identify the lines still eligible for this step.
2. Price the approved consumption increment. Compare with **Reading validation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Apply each band only to the units inside it.
4. Compare the approved outcome with **estimated meter share** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Meter clerk | Capture, correct a draft and submit tariff bands evidence | Assigned scope only. Cannot approve own exception |
| Billing supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **apply each band only to the units inside it**. Show the unresolved item to the billing supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
