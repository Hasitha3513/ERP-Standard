# I35 · Precious material custody

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I35-1 · Process a normal case

**Participants.** The workshop issuer supplies evidence. The independent custodian decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Metal intake](01-Metal-intake.md) | Separate owned and customer materials | lot, declared grade, gross weight, owner | Do not combine incompatible grades |
| [Artisan issue](02-Artisan-issue.md) | Record signed custody by job | job, issued weight, stone weight, return reference | Exclude stones from metal-only comparison |
| [Weight reconciliation](03-Weight-reconciliation.md) | Reconcile same-grade material before job closure | finished metal, recoverable scrap, residual, approval | Investigate unexplained differences |

**Release decision** — Is all issued metal accounted for? Run [ALG-I35-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I35-2 · Resolve an exception

A discrepancy cannot be silently converted into a sale or approved loss.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Metal intake** with **Artisan issue** and the existing **Weight reconciliation** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I35-3 · Correct a completed case

Start from the confirmed **Weight reconciliation** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **unexplained grams, metal out on custody** at the same cutoff. Do not resubmit the entire original case.

## UC-I35-4 · Customer stone custody

**Trigger and handling.** A customer leaves a stone for resetting. Identify the sealed intake reference and separately record handover to and from the workshop.

**Required outcome.** Final acknowledgement must identify the original stone and its custody trail. Never use metal recovery calculations as proof of stone return.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
