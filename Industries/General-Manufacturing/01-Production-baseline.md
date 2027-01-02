# I13.01 · Production baseline

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Select the effective recipe and route. This is step 1 of the general manufacturing process **Discrete production**.

## Evidence and screen

Present item, revision, target, routing together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized general manufacturing source document and its effective policy.
2. Select the effective recipe and route. Open a new production baseline record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Preserve released revisions.
4. Pass the accepted revision and unresolved quantities to [Material netting](02-Material-netting.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Production planner | Capture, correct a draft and submit production baseline evidence | Assigned scope only. Cannot approve own exception |
| Plant manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) | `bom`, `bom_item` |
| [M26.03 · Routing and capacity](../../Manufacturing/Routing-and-capacity.md) | `work_centre`, `routing_step` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve released revisions**. Show the unresolved item to the plant manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
