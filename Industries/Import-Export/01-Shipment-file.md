# I14.01 · Shipment file

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match commercial and transport references. This is step 1 of the import export process **Shipment costing**.

## Evidence and screen

Present entry, shipment, invoice, currency together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized import export source document and its effective policy.
2. Match commercial and transport references. Open a new shipment file record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Retain original currency evidence.
4. Pass the accepted revision and unresolved quantities to [Document review](02-Document-review.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Trade officer | Capture, correct a draft and submit shipment file evidence | Assigned scope only. Cannot approve own exception |
| Cost controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M30.01 · Shipments and tracking](../../Trade/Shipments-and-tracking.md) | `shipment`, `shipment_milestone`, `shipment_item` |
| [M30.02 · Letters of credit and insurance](../../Trade/Letters-of-credit-and-insurance.md) | `trade_facility`, `trade_condition` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **retain original currency evidence**. Show the unresolved item to the cost controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
