# I14.03 · Landed allocation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Distribute approved charges to receipts. This is step 3 of the import export process **Shipment costing**.

## Evidence and screen

Include receipt, driver weight, freight, allocated cost on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Document review](02-Document-review.md) record and identify the lines still eligible for this step.
2. Distribute approved charges to receipts. Compare with **Document review** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude duplicate charges and zero denominators.
4. Compare the approved outcome with **landed unit cost** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Trade officer | Capture, correct a draft and submit landed allocation evidence | Assigned scope only. Cannot approve own exception |
| Cost controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M30.04 · Landed costs](../../Trade/Landed-costs.md) | `landed_charge`, `landed_allocation` |
| [M22.05 · Costing and valuation](../../Inventory/Costing-and-valuation.md) | `cost_layer`, `cost_consumption` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude duplicate charges and zero denominators**. Show the unresolved item to the cost controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
