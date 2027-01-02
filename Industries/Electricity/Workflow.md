# I26 · Meter billing

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I26-1 · Process a normal case

**Participants.** The meter clerk supplies evidence. The billing supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Connection register](01-Connection-register.md) | Verify active meter installation | premise, meter serial, multiplier, start reading | Do not join readings across a replacement |
| [Reading validation](02-Reading-validation.md) | Compare consecutive verified readings | meter, reading date, previous, current | Flag unexplained decreases |
| [Tariff bands](03-Tariff-bands.md) | Price the approved consumption increment | period, band width, unit price, consumption | Apply each band only to the units inside it |

**Release decision** — Are meter continuity and effective rates verified? Run [ALG-I26-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I26-2 · Resolve an exception

A meter swap requires separate verified closing and opening segments before combining usage.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Connection register** with **Reading validation** and the existing **Tariff bands** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I26-3 · Correct a completed case

Start from the confirmed **Tariff bands** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **estimated reads, unresolved meter changes** at the same cutoff. Do not resubmit the entire original case.

## UC-I26-4 · Mid-period meter exchange

**Trigger and handling.** Finish the old serial at its verified terminal reading. Start the new serial from its own installation reading and separately calculate both differences.

**Required outcome.** Old meter 950 to 1000 plus new meter 10 to 40 gives 80 units at multiplier one. Never subtract 950 from 40.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
