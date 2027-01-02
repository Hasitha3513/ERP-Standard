# I37.03 · Departure costing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Calculate final package contribution. This is step 3 of the travel process **Tour packages**.

## Evidence and screen

Include vendor charges, confirmed guests, shared cost, credits on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Supplier allotment](02-Supplier-allotment.md) record and identify the lines still eligible for this step.
2. Calculate final package contribution. Compare with **Supplier allotment** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Use confirmed travellers and comparable currency.
4. Compare the approved outcome with **departure contribution** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Travel consultant | Capture, correct a draft and submit departure costing evidence | Assigned scope only. Cannot approve own exception |
| Tour manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.01 · Estimates and BOQ](../../Projects/Estimates-and-BOQ.md) | `project`, `boq_item` |
| [M08.04 · Payables](../../Accounts/Payables.md) | `payable`, `ap_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **use confirmed travellers and comparable currency**. Show the unresolved item to the tour manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
