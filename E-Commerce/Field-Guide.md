# M20 · Late payment

[E-Commerce specifications](README.md) · [Reference library](../Resources/README.md)

## Decision for the process owner

When does an online hold expire and how should a late successful payment be resolved?

## Screen and review requirements

Display order, stock hold, payment and shipment as independent timelines. Provide a review queue for paid orders without stock.

## Worked example

Hold expires at 14:00. A confirmed payment arrives at 14:03 after the item sells elsewhere. Record funds once. Require a new allocation or an approved refund before fulfilment.

## What to reconcile

Compare captured amounts less refunds and fees with payout totals. Identify funds still in transit.

## Related teams and records

[Sales](../Sales/README.md) · [Inventory](../Inventory/README.md) · [Treasury](../Treasury/README.md)

Use this example in a [requirements workshop](../Resources/Workshop.md). Quantities, amounts and approval limits are illustrative.
