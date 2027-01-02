# I57.03 · Makegood review

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Assign approved replacement inventory. This is step 3 of the media and advertising process **Advertising inventory**.

## Evidence and screen

Include contracted units, eligible delivery, replacement, credit on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Delivery evidence](02-Delivery-evidence.md) record and identify the lines still eligible for this step.
2. Assign approved replacement inventory. Compare with **Delivery evidence** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not compensate the same shortfall twice.
4. Compare the approved outcome with **delivery attainment** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Campaign coordinator | Capture, correct a draft and submit makegood review evidence | Assigned scope only. Cannot approve own exception |
| Commercial manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.07 · Returns and credit notes](../../Sales/Returns-and-credit-notes.md) | `sales_return`, `return_line`, `credit_note` |
| [M08.11 · Revenue recognition schedules](../../Accounts/Revenue-recognition-schedules.md) | `revenue_plan`, `performance_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not compensate the same shortfall twice**. Show the unresolved item to the commercial manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
