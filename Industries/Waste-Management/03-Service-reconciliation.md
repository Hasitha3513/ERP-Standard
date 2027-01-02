# I47.03 · Service reconciliation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match chargeable events to agreed terms. This is step 3 of the waste management process **Collection accounting**.

## Evidence and screen

Include accepted quantity, fee basis, exceptions, invoice on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Facility ticket](02-Facility-ticket.md) record and identify the lines still eligible for this step.
2. Match chargeable events to agreed terms. Compare with **Facility ticket** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Separate facility charges from customer revenue.
4. Compare the approved outcome with **acceptance rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Route clerk | Capture, correct a draft and submit service reconciliation evidence | Assigned scope only. Cannot approve own exception |
| Facility supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **separate facility charges from customer revenue**. Show the unresolved item to the facility supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
