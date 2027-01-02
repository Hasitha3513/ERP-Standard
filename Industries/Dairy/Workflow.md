# I58 · Collection centre accounting

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I58-1 · Process a normal case

**Participants.** The collection clerk supplies evidence. The settlement manager decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Producer intake](01-Producer-intake.md) | Identify each verified delivery | producer, route, collection ticket, litres | Protect supplier-specific results |
| [Acceptance evidence](02-Acceptance-evidence.md) | Apply authorized external inspection results | ticket, approved litres, rejected litres, grade | Do not infer product suitability from price |
| [Producer statement](03-Producer-statement.md) | Price accepted volume by grade | grade, rate version, deduction, amount | Avoid double settlement of pooled deliveries |

**Release decision** — Does every paid litre have an accepted ticket? Run [ALG-I58-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I58-2 · Resolve an exception

A rejected ticket remains excluded even if another supplier in the same route is approved.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Producer intake** with **Acceptance evidence** and the existing **Producer statement** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I58-3 · Correct a completed case

Start from the confirmed **Producer statement** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **accepted litres, producer balance** at the same cutoff. Do not resubmit the entire original case.

## UC-I58-4 · Route pool correction

**Trigger and handling.** A route receipt is corrected after the producer statement closes. Match the replacement ticket to one original producer and collection date.

**Required outcome.** Adjust only the relevant accepted volume and related charge. Keep historical payment evidence for all other producers.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
