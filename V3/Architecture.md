# Architecture, ownership and integration

[V3 guide](README.md) · [Core reuse](Reuse.md) · [Record conventions](../Design/Data-Contract.md) · [Shared requirements](../Design/Rules.md)

## Boundaries

A tenant selects profiles. Each legal company determines which profile actions it permits at each branch. The profile records specialist evidence such as a buyer size matrix or room-night assignment. Inventory owns the stock movement, Sales owns the customer invoice, Treasury owns the confirmed payment and Accounts owns the journal. Adding a profile cannot introduce a second owner for those events.

| Question | Owner | Boundary check |
|---|---|---|
| Who represents the company or customer? | Identity and the verified mandate owner | Recheck company, branch, record, field and expiry at each use |
| Which version of the terms applies? | Sales, Procurement or the contract owner | Preserve terms as of the business event |
| What physical quantity moved? | Inventory with warehouse evidence | An allocation changes availability, a movement changes custody |
| What outcome did the industry accept? | Named specialist reviewer | The review can supply evidence but cannot override core posting privileges |
| What is payable or collectible? | Finance and the relevant subledger | One application against each source obligation |
| What was actually paid? | Treasury | Keep confirmed, pending and failed attempts distinct |
| What can be reported? | Data owner | Confirm cutoff, unit, scope, exclusions and source grain |

## Minimal information for an industry event

- **Identity** — tenant, legal company, authorized site, source namespace, industry case reference, operation and original line reference.
- **Time** — effective business date, capture timestamp, posting period where applicable, policy revision and expected current revision.
- **Evidence** — source document version, accepted quantity and unit or amount and currency, reviewer decision, reason and linked correction where applicable.
- **Delivery** — stable operation reference, correlation reference, status, receiving owner, external acknowledgement and reconciliation outcome.

Keep clinical, payroll, legal and financial detail with the authorized owner. A profile should consume a scoped reference and decision where that is sufficient. Restrict exports, cached copies, search results, logs and background tasks using the same effective scope as the operational screen.

## Handoff algorithm

1. Resolve membership and selected company on the server. Require entitlement, role, assignment and field access together. Recheck conflicting duties at approval rather than relying only on role names.
2. Read the eligibility evidence under the applicable business date. Validate source revision and all referenced owners. Recalculate affected amounts if a decision changed.
3. Compare the stable operation reference to prior attempts. For equivalent input return the recorded outcome. For different input hold the conflict. A new revision must explain which prior outcome it changes.
4. Confirm the local change, audit record and pending publication together. Dispatch the accepted outcome after local success. Each receiving module records its own acceptance reference.
5. If a remote outcome is unknown, preserve the reservation and query the original reference. Never infer external failure from a timeout. If no enquiry mechanism exists, assign manual reconciliation before a second release.
6. Reconcile the downstream result to source detail. Correct confirmed effects through linked adjustments. Keep failed attempts visible without duplicating successful operations.

## Optional modules and interfaces

| Missing capability | Evidence required for a manual path | What must remain blocked |
|---|---|---|
| Warehouse | Site-level receipt, issue, lot and count approved by stock owner | Unsupported bin confirmation |
| Transport | Accepted quantities and independent proof of delivery | Billing rejected quantities under acceptance-based policy |
| Payroll | Restricted external summary and independently checked bank totals | Recreating personal deductions in unrestricted journals |
| Payment gateway | Provider statement, approved reconciliation and payment reference | Marking unknown payments as successful |
| External professional system | Authorized decision with scope, applicable date and evidence | Inferring clinical, regulatory or safety approval from a commercial record |

## Change and scale decisions

Start with [V2 technology candidates](../V2/Technology.md) and [operations assumptions](../Design/Operations.md). Compare alternatives using measured transaction bursts, tenant isolation, report delay, support skills and recovery cost. Split deployments only when measurements justify the extra reconciliation and failure paths. For interface changes test old, new and delayed messages against identical worked examples. Keep historical data interpretable until active consumers and queued work have moved to the reviewed version.
