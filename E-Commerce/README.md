# M20 · Digital sales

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
