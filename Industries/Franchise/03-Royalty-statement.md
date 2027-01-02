# I40.03 · Royalty statement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Calculate agreed royalty and issue statement. This is step 3 of the franchise process **Franchise settlement**.

## Evidence and screen

Include eligible base, rate, credit, settlement on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Sales declaration](02-Sales-declaration.md) record and identify the lines still eligible for this step.
2. Calculate agreed royalty and issue statement. Compare with **Sales declaration** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Keep brand contributions separately documented.
4. Compare the approved outcome with **declaration completeness** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Outlet accountant | Capture, correct a draft and submit royalty statement evidence | Assigned scope only. Cannot approve own exception |
| Franchise controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.03 · Recurring invoices and proration](../../Contract-Billing/Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` |
| [M08.03 · Receivables](../../Accounts/Receivables.md) | `receivable`, `ar_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep brand contributions separately documented**. Show the unresolved item to the franchise controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
