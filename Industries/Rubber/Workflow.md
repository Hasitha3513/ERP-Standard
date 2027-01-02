# I43 · Rubber purchase settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I43-1 · Process a normal case

**Participants.** The receiving clerk supplies evidence. The quality reviewer decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Grower receipt](01-Grower-receipt.md) | Record net delivered quantity | grower, batch, wet mass, container tare | Never use gross container weight as eligible mass |
| [Quality evidence](02-Quality-evidence.md) | Match an externally approved measurement | lot, approved fraction, certificate, revision | Do not estimate a missing quality fraction |
| [Settlement weight](03-Settlement-weight.md) | Compute the contract-defined payable quantity | net mass, equivalent mass, rate, adjustment | Keep physical and commercial units separate |

**Release decision** — Does each lot have a verified measurement? Run [ALG-I43-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I43-2 · Resolve an exception

A replacement certificate requires a linked recalculation and independent review before settlement.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Grower receipt** with **Quality evidence** and the existing **Settlement weight** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I43-3 · Correct a completed case

Start from the confirmed **Settlement weight** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **equivalent mass, certificate gaps** at the same cutoff. Do not resubmit the entire original case.

## UC-I43-4 · Regraded pooled lot

**Trigger and handling.** A revised quality certificate changes one grower's accepted fraction in a pooled settlement. Recompute only the affected contribution and pool total.

**Required outcome.** Preserve unaffected supplier calculations. Compare the revised equivalent quantity with prior settlement and propose a linked difference.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
