# I49 · Online order settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I49-1 · Process a normal case

**Participants.** The channel operator supplies evidence. The settlement reviewer decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Basket hold](01-Basket-hold.md) | Reserve eligible catalogue quantities | channel, cart, reserved units, expiry | An expired hold cannot guarantee stock |
| [Gateway event](02-Gateway-event.md) | Verify and deduplicate payment events | provider, event ID, order, amount | Never treat authorization alone as capture |
| [Payout match](03-Payout-match.md) | Match expected deposit to bank statement | payout, captured amount, refund, fees | Do not post a second receipt for a payout |

**Release decision** — Do captured payments and payout adjustments reconcile? Run [ALG-I49-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I49-2 · Resolve an exception

Late capture after hold expiry requires replacement allocation or a reviewed refund.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Basket hold** with **Gateway event** and the existing **Payout match** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I49-3 · Correct a completed case

Start from the confirmed **Payout match** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **settlement variance, paid unfulfilled orders** at the same cutoff. Do not resubmit the entire original case.

## UC-I49-4 · Chargeback after refund

**Trigger and handling.** A buyer disputes the full capture after an earlier partial refund. Compare the provider claim to every confirmed repayment.

**Required outcome.** Submit the existing refund evidence for the overlapping portion. Keep any disputed settlement fee separate from the customer refund.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
