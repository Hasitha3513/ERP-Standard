# I28 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent commercial supervisor. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I28-01 | Reproduce the main calculation | Two legs have 6 and 3 seats free. A group of 4 cannot be confirmed as one booking. No first-leg hold may remain indefinitely. |
| I28-02 | Independently calculate commercial seat utilization | 72 confirmed of 90 gives 80 percent. Unpaid holds stay separate. |
| I28-03 | Challenge the segment inventory rule | No dispatch or safety decisions. Preserve the source evidence |
| I28-04 | Submit inconsistent booking hold evidence | Release incomplete multi-leg holds. Show the conflict to the assigned reviewer |
| I28-05 | Exercise the ticket exchange control | Preserve the original coupon history. No unapproved change to the final record |
| I28-06 | Introduce a real-world exception | If payment arrives after expiry, verify capacity again or route the amount for resolution. |
| I28-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I28-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I28-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I28-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I28-11 | Disrupted itinerary. An authorized schedule change invalidates one leg. Identify affected segment references and preserve still-valid coupons while finding an alternative. | Reserve replacement capacity before releasing viable alternatives under the agreed rebooking policy. Keep one customer liability per affected coupon. |

**Sign-off.** The reservations agent demonstrates the normal route and the commercial supervisor checks the exception route. Reconcile expired holds, unallocated receipts with the same source population. These are proposed tests. No software result is implied.
