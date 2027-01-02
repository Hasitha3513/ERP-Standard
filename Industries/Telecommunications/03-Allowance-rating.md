# I25.03 · Allowance rating

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Apply the selected plan to the period. This is step 3 of the telecommunications process **Subscriber usage**.

## Evidence and screen

Include bucket, included units, overage, rate on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Usage mediation](02-Usage-mediation.md) record and identify the lines still eligible for this step.
2. Apply the selected plan to the period. Compare with **Usage mediation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Preserve old tariff versions for corrections.
4. Compare the approved outcome with **unrated event rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Service administrator | Capture, correct a draft and submit allowance rating evidence | Assigned scope only. Cannot approve own exception |
| Billing controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve old tariff versions for corrections**. Show the unresolved item to the billing controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
