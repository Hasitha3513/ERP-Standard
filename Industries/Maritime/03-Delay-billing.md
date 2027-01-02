# I29.03 · Delay billing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile carrier charge to custody events. This is step 3 of the maritime process **Container turnaround**.

## Evidence and screen

Include charge days, band, rate, accepted exceptions on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Free time](02-Free-time.md) record and identify the lines still eligible for this step.
2. Reconcile carrier charge to custody events. Compare with **Free time** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude waived days only once.
4. Compare the approved outcome with **average container dwell** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Shipping coordinator | Capture, correct a draft and submit delay billing evidence | Assigned scope only. Cannot approve own exception |
| Freight controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.08 · Carrier freight](../../Transport/Carrier-freight.md) | `freight_contract`, `freight_charge` |
| [M21.08 · Supplier bills and matching](../../Procurement/Supplier-bills-and-matching.md) | `supplier_bill`, `bill_line` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude waived days only once**. Show the unresolved item to the freight controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
