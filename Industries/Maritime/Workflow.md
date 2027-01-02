# I29 · Container turnaround

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I29-1 · Process a normal case

**Participants.** The shipping coordinator supplies evidence. The freight controller decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Container custody](01-Container-custody.md) | Track gate-out and gate-in events | container, terminal, gate time, condition | Preserve original terminal timestamps |
| [Free time](02-Free-time.md) | Select the applicable agreed counting rule | agreement, start date, included days, calendar | Do not mix terminal and off-site charges |
| [Delay billing](03-Delay-billing.md) | Reconcile carrier charge to custody events | charge days, band, rate, accepted exceptions | Exclude waived days only once |

**Release decision** — Is the return interval verified? Run [ALG-I29-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I29-2 · Resolve an exception

Conflicting gate evidence keeps the disputed line on hold while other containers reconcile.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Container custody** with **Free time** and the existing **Delay billing** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I29-3 · Correct a completed case

Start from the confirmed **Delay billing** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **container dwell, disputed detention** at the same cutoff. Do not resubmit the entire original case.

## UC-I29-4 · Free-time extension

**Trigger and handling.** A carrier approves two additional days after a preliminary detention statement. Verify effective container IDs, dates and existing waivers.

**Required outcome.** Apply only newly covered calendar days. A waiver already counted as a free day cannot reduce a second charge.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
