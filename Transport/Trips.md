# Dispatch, delivery and settlement

## Planning board

Show unassigned orders, dispatch window, pickup and drop-off, service duration, weight, volume, vehicle class, driver availability and route. Check document expiry, service blocks, overlapping assignments and both load dimensions. Record hired-carrier quote and agreed charges separately from owned fleet cost.

## Driver workflow

1. Scan handling units against the manifest. Require sign-off for discrepancies. Move loaded goods into transit once.
2. Start with timestamp and odometer. Record stop sequence, fuel quantity, receipts, tolls, allowance and incident reports. Flag decreasing meter readings.
3. Capture accepted, refused, damaged and pending quantities per line, recipient confirmation, timestamp and reason. Collect location or photos only under approved policy. Keep device queues scoped to the assigned driver and purge synced sensitive data.
4. Each offline action has a stable device ID and sequence. Retry on reconnect. Route conflicting revisions to the dispatcher. A duplicated proof of delivery must never generate another invoice.
5. Reconcile loaded = accepted + returned + authorized losses + still in transit. Keep damaged returns in quarantine. Cash due = collected cash less verified handovers and authorized refunds. Record shortages for independent review.
6. Close after stock, cash, carrier bills and open incidents have owners and all unresolved balance exceptions have been cleared.

## Fleet review

Calculate cost per km from agreed trip cost categories divided by valid distance. Show missing distance separately. Compare litres per 100 km only over comparable fuel measurement periods. Track on-time stops against promised windows, failed attempts by reason and carrier invoice variance.

Test a 20-carton load with 17 accepted, 2 refused and 1 damaged. Return 3, release only 2 to usable inventory after inspection and hold 1. Settle cash against accepted lines only under a per-delivery collection agreement.
