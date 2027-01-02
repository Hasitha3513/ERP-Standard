# I09.03 · Fee statement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Issue itemized incremental fees. This is step 3 of the professional services process **Client engagements**.

## Evidence and screen

Include retainer used, extras, disbursements on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Time approval](02-Time-approval.md) record and identify the lines still eligible for this step.
2. Issue itemized incremental fees. Compare with **Time approval** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not rebill prior approved time.
4. Compare the approved outcome with **billable utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Consultant | Capture, correct a draft and submit fee statement evidence | Assigned scope only. Cannot approve own exception |
| Engagement partner | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not rebill prior approved time**. Show the unresolved item to the engagement partner, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
