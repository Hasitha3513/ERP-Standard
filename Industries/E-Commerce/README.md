# I49 · E Commerce

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Online order settlement

**Decision to resolve** — Do captured payments and payout adjustments reconcile?

Channel operator → Settlement reviewer · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I49.01 · Basket hold](01-Basket-hold.md) | Reserve eligible catalogue quantities | [M20.01 · Online catalogue](../../E-Commerce/Online-catalogue.md) · [M20.02 · Cart and checkout](../../E-Commerce/Cart-and-checkout.md) |
| [I49.02 · Gateway event](02-Gateway-event.md) | Verify and deduplicate payment events | [M20.03 · Gateway payments and refunds](../../E-Commerce/Gateway-payments-and-refunds.md) · [M33.02 · Webhooks and events](../../Integrations/Webhooks-and-events.md) |
| [I49.03 · Payout match](03-Payout-match.md) | Match expected deposit to bank statement | [M20.05 · Settlement fees](../../E-Commerce/Settlement-fees.md) · [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) |

**Additional workflow** — [Chargeback after refund](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Basket hold**, **Gateway event** and **Payout match**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Settlement variance, paid unfulfilled orders. Start with [Payout realization](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Late capture after hold expiry requires replacement allocation or a reviewed refund.
- **Related cross-module example** — [V2 journey X2](../../V2/X2-Online-checkout-to-settlement.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
