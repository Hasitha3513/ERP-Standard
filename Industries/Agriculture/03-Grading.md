# I08.03 · Grading

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile saleable weight with intake. This is step 3 of the agriculture process **Field harvest**.

## Evidence and screen

Include grade, accepted kg, loss kg, batch on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Weigh ticket](02-Weigh-ticket.md) record and identify the lines still eligible for this step.
2. Reconcile saleable weight with intake. Compare with **Weigh ticket** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Only approved weight feeds piece earnings.
4. Compare the approved outcome with **yield per hectare** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Field clerk | Capture, correct a draft and submit grading evidence | Assigned scope only. Cannot approve own exception |
| Estate manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M27.02 · Inspections](../../Quality/Inspections.md) | `inspection`, `sample_result`, `lot_disposition` |
| [M16.03 · Variable pay and arrears](../../Payroll/Variable-pay-and-arrears.md) | `pay_adjustment`, `pay_delta` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **only approved weight feeds piece earnings**. Show the unresolved item to the estate manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
