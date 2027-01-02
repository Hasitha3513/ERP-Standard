# M20 · Digital sales

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Channel manager / fulfilment lead

**Practical example** — [Late payment](Field-Guide.md)

## Functional scope

Catalog publishing, availability feeds, carts, checkout, gateways, marketplace orders, refunds and settlement fees.

## Main workflow

Publish → reserve → authorize → confirm → fulfil → reconcile payout.

## Data and interfaces

- Key business fields include channel, external order, reservation expiry, payment state, fulfilment link.
- Coordinate with [Sales](../Sales/README.md), [Integrations](../Integrations/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Abandoned carts, channel margin, settlement differences.

## Acceptance scenario M20-01

Payment received after reservation expiry triggers reallocation or review for refund.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M20.01 | [Online catalogue](Online-catalogue.md) | `channel`, `listing` | Catalogue editor → Channel manager |
| M20.02 | [Cart and checkout](Cart-and-checkout.md) | `cart`, `cart_item` | Channel operator → Channel manager |
| M20.03 | [Gateway payments and refunds](Gateway-payments-and-refunds.md) | `gateway_payment`, `gateway_event` | Payment operator → Finance manager |
| M20.04 | [Marketplace orders](Marketplace-orders.md) | `channel_order`, `channel_item` | Channel operator → Fulfilment lead |
| M20.05 | [Settlement fees](Settlement-fees.md) | `payout`, `payout_line` | Reconciliation officer → Controller |
| M20.06 | [Chargebacks and disputes](Chargebacks-and-disputes.md) | `chargeback`, `chargeback_step` | Payment analyst → Finance reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((E Commerce))
    M20.01 Online catalogue
    M20.02 Cart and checkout
    M20.03 Gateway payments and refunds
    M20.04 Marketplace orders
    M20.05 Settlement fees
    M20.06 Chargebacks and disputes
```

### Related end-to-end journeys

- [30 · Concept to market](../V2/30-Concept-to-market.md)
- [X2 · Online checkout to settlement](../V2/X2-Online-checkout-to-settlement.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M20.01 · Online catalogue](Online-catalogue.md) | Catalogue editor → Channel manager | Map SKUs | Withdraw listing |
| [UC-M20.02 · Cart and checkout](Cart-and-checkout.md) | Channel operator → Channel manager | Add items | Start payment |
| [UC-M20.03 · Gateway payments and refunds](Gateway-payments-and-refunds.md) | Payment operator → Finance manager | Create payment intent | Reconcile |
| [UC-M20.04 · Marketplace orders](Marketplace-orders.md) | Channel operator → Fulfilment lead | Import order | Resolve cancellation |
| [UC-M20.05 · Settlement fees](Settlement-fees.md) | Reconciliation officer → Controller | Import payout | Match bank deposit |
| [UC-M20.06 · Chargebacks and disputes](Chargebacks-and-disputes.md) | Payment analyst → Finance reviewer | Receive provider case | Settle outcome |
