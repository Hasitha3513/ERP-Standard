# I58.03 · Producer statement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Price accepted volume by grade. This is step 3 of the dairy process **Collection centre accounting**.

## Evidence and screen

Include grade, rate version, deduction, amount on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Acceptance evidence](02-Acceptance-evidence.md) record and identify the lines still eligible for this step.
2. Price accepted volume by grade. Compare with **Acceptance evidence** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Avoid double settlement of pooled deliveries.
4. Compare the approved outcome with **collection acceptance** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Collection clerk | Capture, correct a draft and submit producer statement evidence | Assigned scope only. Cannot approve own exception |
| Settlement manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.11 · Advance payments](../../Procurement/Advance-payments.md) | `supplier_advance`, `advance_application` |
| [M08.04 · Payables](../../Accounts/Payables.md) | `payable`, `ap_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **avoid double settlement of pooled deliveries**. Show the unresolved item to the settlement manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
