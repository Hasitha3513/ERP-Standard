# I43.03 · Settlement weight

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compute the contract-defined payable quantity. This is step 3 of the rubber plantations process **Rubber purchase settlement**.

## Evidence and screen

Include net mass, equivalent mass, rate, adjustment on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Quality evidence](02-Quality-evidence.md) record and identify the lines still eligible for this step.
2. Compute the contract-defined payable quantity. Compare with **Quality evidence** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Keep physical and commercial units separate.
4. Compare the approved outcome with **certificate completeness** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Receiving clerk | Capture, correct a draft and submit settlement weight evidence | Assigned scope only. Cannot approve own exception |
| Quality reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.08 · Supplier bills and matching](../../Procurement/Supplier-bills-and-matching.md) | `supplier_bill`, `bill_line` |
| [M08.04 · Payables](../../Accounts/Payables.md) | `payable`, `ap_allocation` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep physical and commercial units separate**. Show the unresolved item to the quality reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
