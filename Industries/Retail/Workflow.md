# I01 · Outlet trading

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I01-1 · Process a normal case

**Participants.** The cashier supplies evidence. The store manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Price book](01-Price-book.md) | Resolve scanned pack and promotion | outlet, barcode, pack size, effective price | Reject expired or overlapping exclusive offers |
| [Tender split](02-Tender-split.md) | Verify cash and card totals | receipt, method, paid, change | Change cannot exceed cash tendered |
| [Exchange](03-Exchange.md) | Restore inspected items and reconcile drawer | original line, returned units, refund | Do not refund a previously returned unit |

**Release decision** — Do confirmed tenders cover the basket? Run [ALG-I01-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I01-2 · Resolve an exception

An offline receipt replay must reference the same drawer movement and stock issue.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Price book** with **Tender split** and the existing **Exchange** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I01-3 · Correct a completed case

Start from the confirmed **Exchange** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **tender variance, repeat refunds** at the same cutoff. Do not resubmit the entire original case.

## UC-I01-4 · Cross-outlet exchange

**Trigger and handling.** Outlet B receives goods sold at A. Retrieve the issued receipt under an authorized inter-outlet mandate, inspect the unit and separate refund authority from custody.

**Required outcome.** If A cannot be reached, produce a pending-return acknowledgement. A later sync must reduce the original remaining returnable quantity once and put stock only at B.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
