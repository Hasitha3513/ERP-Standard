# I34 · Made-to-order furniture

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I34-1 · Process a normal case

**Participants.** The design adviser supplies evidence. The workshop manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Customer specification](01-Customer-specification.md) | Freeze approved dimensions and finish | room, dimensions, finish, accepted drawing | Use one unit system per calculation |
| [Cut list](02-Cut-list.md) | Allocate pieces to compatible stock | component, required length, trim, stock piece | Respect material and grain restrictions |
| [Installation](03-Installation.md) | Confirm installed components | job, delivered pieces, defects, signoff | Keep incomplete punch-list items open |

**Release decision** — Does the cut plan fit eligible stock? Run [ALG-I34-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I34-2 · Resolve an exception

A revised room measurement triggers review of already cut components before releasing replacements.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Customer specification** with **Cut list** and the existing **Installation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I34-3 · Correct a completed case

Start from the confirmed **Installation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **offcut length, installation revisits** at the same cutoff. Do not resubmit the entire original case.

## UC-I34-4 · Customer-owned material

**Trigger and handling.** The customer supplies premium wood for one job. Record owner, measured dimensions and permitted use before scheduling cuts.

**Required outcome.** Return reusable offcuts or obtain evidence of another disposition. Do not include customer-provided material in purchased stock valuation.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
