# M07 · ERP subscription billing

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Provider finance / tenant owner

**Practical example** — [Subscription changes](Field-Guide.md)

## Functional scope

Trials, plan changes, seat metering, invoices, grace periods and credits.

## Main workflow

Select plan → activate → meter → invoice → collect → renew or restrict.

## Data and interfaces

- Key business fields include subscription, service period, meter key, proration basis, provider invoice.
- Coordinate with [Platform](../Platform/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Recurring revenue, churn, overdue subscriptions.

## Acceptance scenario M07-01

A duplicate usage event counts once. Provider income never posts to a customer ledger automatically.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M07.01 | [Plans and subscriptions](Plans-and-subscriptions.md) | `subscription`, `plan_change` | Subscription officer → Tenant owner |
| M07.02 | [Usage metering](Usage-metering.md) | `meter`, `usage_sample` | Metering analyst → Provider controller |
| M07.03 | [Provider invoices and credits](Provider-invoices-and-credits.md) | `provider_invoice`, `billing_line` | Billing clerk → Provider controller |
| M07.04 | [Collections and grace periods](Collections-and-grace-periods.md) | `collection_case`, `collection_action` | Collections agent → Provider controller |
| M07.05 | [Provider disputes and adjustments](Provider-disputes-and-adjustments.md) | `provider_dispute`, `billing_resolution` | Provider billing analyst → Provider controller |
