# I46 · Herd register

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I46-1 · Process a normal case

**Participants.** The farm recorder supplies evidence. The herd manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Animal register](01-Animal-register.md) | Verify individual identification | tag, group, owner, arrival date | Block duplicate active tags |
| [Group movement](02-Group-movement.md) | Transfer custody with paired evidence | tag, origin, destination, event date | An internal transfer cannot change total headcount |
| [Herd census](03-Herd-census.md) | Reconcile individual and group totals | opening, additions, exits, counted | Record unexplained missing tags for review |

**Release decision** — Does verified headcount balance? Run [ALG-I46-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I46-2 · Resolve an exception

A missing tag prompts a recount and owner review instead of automatic disposal.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Animal register** with **Group movement** and the existing **Herd census** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I46-3 · Correct a completed case

Start from the confirmed **Herd census** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **headcount difference, unresolved transfers** at the same cutoff. Do not resubmit the entire original case.

## UC-I46-4 · Group transfer across cutoff

**Trigger and handling.** Animals leave one site before the count and arrive at another after cutoff. Preserve the tag-level transfer manifest.

**Required outcome.** Report animals in transit once in the herd total. Do not count them as simultaneous residents of both sites.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
