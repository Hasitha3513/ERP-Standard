# M38 · Customer subscriptions and recurring services

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Contract administrator / finance controller

## Functional scope

Active agreements and renewal exposure • Usage exceptions and excess units • Billed, skipped and failed contract lines • Renewal pipeline and unused service credits.

## Main workflow

Customer service agreements → Usage and allowances → Recurring invoices and proration → Renewal pause and cancellation.

## Data and interfaces

[Sales](../Sales/README.md) · [Service](../Service/README.md) · [Accounts](../Accounts/README.md) · [Tax](../Tax/README.md)

Show service dates, charge components, pauses, invoice run and fulfillment evidence separately from provider subscription fees.

## Acceptance scenario M38-01

A 30-day service costs 3,000 with five nonbillable days. Under daily proration the charge is 2,500. Two runs for the same period must not double it. Separate invoiced value, earned amounts under the approved policy and unpaid balances.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M38.01 | [Customer service agreements](Customer-service-agreements.md) | `customer_contract`, `contract_charge` | Contract officer → Commercial manager |
| M38.02 | [Usage and allowances](Usage-and-allowances.md) | `usage_period`, `usage_reading` | Usage analyst → Billing lead |
| M38.03 | [Recurring invoices and proration](Recurring-invoices-and-proration.md) | `billing_cycle`, `cycle_charge` | Billing officer → Finance manager |
| M38.04 | [Renewal pause and cancellation](Renewal-pause-and-cancellation.md) | `contract_amendment`, `amendment_impact` | Contract officer → Commercial manager |
