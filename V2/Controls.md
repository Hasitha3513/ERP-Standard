# Decision algorithms shared across modules

[V2 index](README.md) · [Data conventions](../Design/Data-Contract.md) · [Permission directory](../Design/Permissions.md)

The rules below describe observable behavior. They are independent of programming language or database vendor. Monetary examples use synthetic values. Confirm the company's unit, rounding, tax and accounting policies before accepting a result.

## A1 · Authorization and separation of duties

1. Resolve the current identity, selected tenant and active membership. Map a delegated contact to one verified mandate.
2. Match the action to the enabled module, authorized company and applicable branch. For record and field permissions, intersect role scope with ownership and explicit restrictions.
3. Re-evaluate the record version, approval amount and effective time. Deny a reviewer who prepared the decision, including through delegation.
4. Recheck permissions before executing a queued operation and again before delivering sensitive output. Log the decision without copying sensitive fields.

| Example | Expected result |
|---|---|
| User administers the tenant but lacks payroll field permission | No salary data in searches or exports |
| User can view a case and cannot approve it | Allow reading only the authorized evidence |
| A branch grant expires during report generation | Re-evaluate the output and block stale delivery |

## A2 · One business effect per operation

Use a stable reference within tenant, company, operation and source namespace. Store the accepted request identity and outcome. Check access before returning any prior result.

| Observation | Decision | Side effect |
|---|---|---|
| New reference, valid revision | Reserve the reference and process | One local change and its publication record |
| Same reference and equivalent normalized input | Return existing result or pending status | No new change |
| Same reference and changed amount, recipient or units | Decline as conflict | Require a separately reviewed amendment |
| Sink accepted but acknowledgement missing | Reconcile with original reference | Do not assume failure |
| Same event delivered again | Each consumer checks its own receipt | No duplicate stock movement, payment or email |

Persist related local changes together. Publish externally only after local success. A durable outbox supports redelivery. It cannot by itself guarantee that an outside bank or service acts only once. See [payment uncertainty](Walkthrough.md).

## A3 · Reservations under concurrency

Recompute eligible quantity from disjoint stock statuses, scoped to ownership, unit, SKU, site and lot. Free quantity is eligible quantity less unconsumed holds. Use a stable order when several lots are needed. Before accepting, ensure the affected balances still match the evaluated revisions and record the new holds as one decision. On a conflict, recompute before returning availability.

**Boundary test.** Five units are free. A and B each request four simultaneously. Under strict allocation exactly one gets four and one unit remains free. Under partial allocation the second may receive one with three outstanding. A confirmed pick consumes a hold once. Expiry releases only unconsumed units.

## A4 · Proportional money and rounding

Use exact decimal quantities and an explicit currency precision. For a nonnegative pool and nonnegative eligible weights, compute each share in the smallest posting unit. Take the whole part, sort by descending fractional remainder then stable source reference, and distribute remaining units one per row. For a credit apply the sign after allocation or reverse the original stored distribution. A zero denominator needs an explicit alternative.

**Checks.** Shares must add to the pool. A zero-weight item receives zero. Reordering equally weighted inputs must preserve the same recipient of a rounding unit. This is an allocation method. Invoice tax rounding uses its own reviewed rule.

## A5 · Intervals, precedence and historical changes

Normalize intervals to a common time basis. Treat starts as included and ends as excluded for comparisons. Convert inclusive business end dates to the next local day boundary. Two intervals overlap if each starts before the other ends. Sort valid pause intervals by start, combine overlaps and subtract the combined duration once.

**Checks.** A shift ending at 06:00 and one starting at 06:00 do not overlap. A two-hour turnaround can still block a rental. For a dated rule, resolve eligibility and specificity before priority. Ambiguous equally ranked matches require review. Keep the selected revision on the issued document.

## A6 · Reconciliation and exception ownership

Compare records at the same grain and cutoff. Aggregate many-to-one sources independently before joining. Use signed differences and retain unmatched rows from either side. Separate accepted timing differences from unexplained balances. A net zero across two companies or control accounts cannot close two independent exceptions.

**Checks.** One invoice for 1,000 has two payments totaling 800 and three items totaling 1,000. Aggregating before comparison yields 200 open. Combining all payment and item rows directly creates six pairs and repeats values.

## A7 · Choosing a planning method

| Decision | Starting method | When to revisit | Acceptance measure |
|---|---|---|---|
| Demand forecast | Compare a seasonal baseline with a recent moving average using only information available at forecast time | New products, promotions or intermittent sales | Rolling holdout error by SKU and horizon, signed bias and shortage cost |
| Route planning | Assign feasible stops by lowest incremental travel time, then test swaps that preserve all constraints | Pickup loads, tight windows or multiple depots | Unserved stops, late arrivals, route cost and feasibility on every leg |
| Production scheduling | Order ready operations by due date, then setup group and stable job ID. Place each in its earliest feasible slot | Shared tools, expensive changeovers or high delay penalties | Late jobs, setup minutes and unauthorized overlaps |
| Statement matching | Prefer unique exact reference plus currency and amount. Rank ambiguous candidates for human review | Split payments, fees and reused references | False matches, unmatched totals and time to resolution |

A heuristic provides a candidate, not proof of optimality. Compare proposals against the current policy on the same historical inputs. Reject any plan that violates a hard constraint, even if its estimated cost is lower.
