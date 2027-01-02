# I31.03 · Period balance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compare recorded and independently measured balances. This is step 3 of the oil and gas process **Bulk fuel custody**.

## Evidence and screen

Include opening, movements, closing, approved adjustments on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Movement documents](02-Movement-documents.md) record and identify the lines still eligible for this step.
2. Compare recorded and independently measured balances. Compare with **Movement documents** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not infer technical causes from a variance.
4. Compare the approved outcome with **book-to-measurement gap** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Terminal clerk | Capture, correct a draft and submit period balance evidence | Assigned scope only. Cannot approve own exception |
| Inventory controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.06 · Physical counts](../../Inventory/Physical-counts.md) | `stock_count`, `count_line`, `recount` |
| [M31.04 · Audit and findings](../../Compliance/Audit-and-findings.md) | `audit`, `audit_finding` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not infer technical causes from a variance**. Show the unresolved item to the inventory controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
