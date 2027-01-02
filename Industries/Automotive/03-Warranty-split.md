# I12.03 · Warranty split

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Separate covered and chargeable items. This is step 3 of the automotive process **Workshop service**.

## Evidence and screen

Include covered lines, customer lines, claim, handover on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Job card](02-Job-card.md) record and identify the lines still eligible for this step.
2. Separate covered and chargeable items. Compare with **Job card** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not collect the same line twice.
4. Compare the approved outcome with **repeat repair rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Service adviser | Capture, correct a draft and submit warranty split evidence | Assigned scope only. Cannot approve own exception |
| Workshop manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.04 · Parts and service billing](../../Service/Parts-and-service-billing.md) | `service_job`, `service_charge` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not collect the same line twice**. Show the unresolved item to the workshop manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
