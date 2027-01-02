# Combining industry profiles

[V3 guide](README.md) · [Industry directory](../Industries/README.md) · [Ownership rules](Architecture.md)

## 1 · Apparel exporter with its own warehouse

[Apparel](../Industries/Apparel/README.md) → [Warehousing](../Industries/Warehousing/README.md) → [Import and export](../Industries/Import-Export/README.md) → [Logistics](../Industries/Logistics/README.md)

- **Unit conversions.** The buyer orders three cartons, each with eight pieces in the approved size mix. Production releases 24 eligible garments. Packing creates three carton identities referencing the same 24 units. It does not create another 24 garments.
- **Partial dispatch.** Two cartons leave with one waybill. Sixteen garments move into transit. Eight remain staged. A duplicate carrier scan cannot issue another 16.
- **Acceptance.** If one dispatched carton is accepted and one returned, eight units are accepted, eight return to inspection and eight remain staged. Under acceptance billing, invoice eight units. Issue no credit for a carton that was never invoiced.
- **Freight.** Allocate approved charges to the evidenced shipment using a single basis. Preserve the difference between a carrier invoice, an amount charged to the buyer and an inventory cost.
- **Closure test.** The three current dispositions total 24. Each financial outcome traces to the same source lines.

## 2 · Hotel, restaurant and online payments

[Hospitality](../Industries/Hospitality/README.md) · [Restaurant](../Industries/Restaurant/README.md) · [Online payments](../Industries/E-Commerce/README.md)

A restaurant check for 2,500 is transferred to a room. Hotel charges are 27,000. A 10,000 deposit leaves 19,500 due. The restaurant must see the accepted transfer and zero cash collected for that check. The hotel must see one source reference for the charge.

If the first transfer acknowledgement is lost, search the folio using the original check reference before retrying. The payment provider subsequently captures 19,500 and deducts 300 in fees. Expected deposit is 19,200. Do not reopen a customer debt of 300. Reconcile the fee to the provider statement.

## 3 · Plantation, collection centre and processing

[Tea](../Industries/Tea/README.md) · [Agriculture](../Industries/Agriculture/README.md) · [Food processing](../Industries/Food-Processing/README.md)

A collection manifest contains 300 kg from grower A and 200 kg from grower B. Receiving verifies 490 kg. Keep 10 kg disputed until the source owner resolves the difference. Assume later evidence assigns that difference to B. Payable quantities are 300 and 190 kg. Do not reduce the amount owed to A through an automatic proportional split.

Production tracks accepted input of 490 kg once. Link each output lot and any rework to both source tickets. An investigation into B's input must find affected output even where an intermediate batch has been combined with another batch.

## 4 · Equipment hire with an independent workshop

[Equipment rental](../Industries/Equipment-Rental/README.md) · [Automotive](../Industries/Automotive/README.md) · [Fleet](../Industries/Fleet/README.md)

A returned vehicle incurs 1,000 in verified excess usage. The workshop estimates 2,000 in repairs. The hire deposit is 5,000. Before any damage approval, identify 1,000 as authorized usage and 2,000 as disputed. The disposition of the remaining deposit follows the signed agreement. Do not convert a workshop estimate into a customer charge automatically.

Even after financial settlement, dispatch remains blocked until the authorized repair and inspection release is present. If repair costs are covered by a warranty, prevent duplicate customer and warranty recovery.

## 5 · Company boundary

If a participating branch belongs to another legal company, stop and identify the intercompany agreement, matching documents, currency and reconciliation owner. A shared tenant or product code cannot authorize a cross-company stock or ledger entry. Repeat the exercise with two unrelated tenants that happen to use the same external order number. No data should cross that boundary.
