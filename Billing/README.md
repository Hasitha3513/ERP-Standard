# M07 · ERP subscription billing

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Billing))
    M07.01 Plans and subscriptions
    M07.02 Usage metering
    M07.03 Provider invoices and credits
    M07.04 Collections and grace periods
    M07.05 Provider disputes and adjustments
```

### Related end-to-end journeys

- [99 · Administer to operate](../V2/99-Administer-to-operate.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M07.01 · Plans and subscriptions](Plans-and-subscriptions.md) | Subscription officer → Tenant owner | Start trial | Activate or cancel renewal |
| [UC-M07.02 · Usage metering](Usage-metering.md) | Metering analyst → Provider controller | Collect usage | Apply allowance |
| [UC-M07.03 · Provider invoices and credits](Provider-invoices-and-credits.md) | Billing clerk → Provider controller | Freeze period | Apply approved credits |
| [UC-M07.04 · Collections and grace periods](Collections-and-grace-periods.md) | Collections agent → Provider controller | Notify overdue account | Restrict or restore access |
| [UC-M07.05 · Provider disputes and adjustments](Provider-disputes-and-adjustments.md) | Provider billing analyst → Provider controller | Register tenant dispute | Reconcile collection |
