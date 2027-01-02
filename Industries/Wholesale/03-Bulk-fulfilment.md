# I54.03 · Bulk fulfilment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Invoice accepted quantities at agreed rates. This is step 3 of the wholesale process **Bulk order pricing**.

## Evidence and screen

Include ordered units, accepted units, backorder, billable on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Credit reservation](02-Credit-reservation.md) record and identify the lines still eligible for this step.
2. Invoice accepted quantities at agreed rates. Compare with **Credit reservation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not reprice the remaining quantity without agreement.
4. Compare the approved outcome with **unit fill rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Account executive | Capture, correct a draft and submit bulk fulfilment evidence | Assigned scope only. Cannot approve own exception |
| Credit manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.05 · Fulfilment and delivery](../../Sales/Fulfilment-and-delivery.md) | `fulfilment`, `fulfilment_line` |
| [M18.06 · Customer invoicing](../../Sales/Customer-invoicing.md) | `sales_invoice`, `invoice_line`, `invoice_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not reprice the remaining quantity without agreement**. Show the unresolved item to the credit manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
