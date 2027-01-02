# I03.03 · Carrier settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Allocate shared carrier charges. This is step 3 of the logistics process **Consignment freight**.

## Evidence and screen

Include proof, charge basis, fee, invoice on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Load consolidation](02-Load-consolidation.md) record and identify the lines still eligible for this step.
2. Allocate shared carrier charges. Compare with **Load consolidation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Reject duplicate freight bills.
4. Compare the approved outcome with **on-time consignments** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Dispatcher | Capture, correct a draft and submit carrier settlement evidence | Assigned scope only. Cannot approve own exception |
| Transport manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` |
| [M24.08 · Carrier freight](../../Transport/Carrier-freight.md) | `freight_contract`, `freight_charge` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **reject duplicate freight bills**. Show the unresolved item to the transport manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
