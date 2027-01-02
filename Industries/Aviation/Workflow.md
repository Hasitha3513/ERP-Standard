# I28 · Passenger booking administration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## UC-I28-1 · Process a normal case

**Participants.** The reservations agent supplies evidence. The commercial supervisor decides exceptions independently. Downstream actions require their own role grants.

| Stage | Task | Evidence | Stop condition to check |
|---|---|---|---|
| [Segment inventory](01-Segment-inventory.md) | Load commercial capacity from authorized operations | flight reference, date, cabin, approved seats | No dispatch or safety decisions |
| [Booking hold](02-Booking-hold.md) | Reserve seats for all requested segments | passenger token, segment, party size, expiry | Release incomplete multi-leg holds |
| [Ticket exchange](03-Ticket-exchange.md) | Reconcile replacement ticket evidence | original ticket, new segment, credit, fare difference | Preserve the original coupon history |

**Release decision** — Is sufficient capacity available on every segment? Run [ALG-I28-1](Algorithms.md) on the same revision and business date as the source records. A valid calculation alone does not waive required approvals.

## UC-I28-2 · Resolve an exception

If payment arrives after expiry, verify capacity again or route the amount for resolution.

1. Record the affected reference, expected result, observed evidence and responsible reviewer. Keep unaffected lines separate where the local policy permits partial processing.
2. Compare **Segment inventory** with **Booking hold** and the existing **Ticket exchange** history. Route discrepancies to the owner of the incorrect evidence.
3. Accept a corrected revision or close the exception with a recorded rejection. Recheck the original decision and retain the earlier outcome.

## UC-I28-3 · Correct a completed case

Start from the confirmed **Ticket exchange** reference. Determine whether the change affects quantities, money, entitlement or reporting only. Preserve the original evidence and identify dependent outcomes. Obtain approval for the smallest linked correction, then reconcile **expired holds, unallocated receipts** at the same cutoff. Do not resubmit the entire original case.

## UC-I28-4 · Disrupted itinerary

**Trigger and handling.** An authorized schedule change invalidates one leg. Identify affected segment references and preserve still-valid coupons while finding an alternative.

**Required outcome.** Reserve replacement capacity before releasing viable alternatives under the agreed rebooking policy. Keep one customer liability per affected coupon.

## Closure evidence

Record the three stage references, rule version, exception decision if present, final authorized result, acknowledgement and report cutoff. Confirm the [control example](Algorithms.md) independently. If a downstream acknowledgement is missing, follow [uncertain outcome handling](../../V3/Architecture.md).
