# M10 · Banking and cash

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Cashier / payment authorizer

**Practical example** — [Cash application](Field-Guide.md)

## Functional scope

Cashbooks, transfers, petty cash, payment batches, cheques, bank feeds, loans and cash forecasts.

## Main workflow

Propose → authorize → transmit → confirm → match statement → reconcile.

## Data and interfaces

- Key business fields include bank account, value date, beneficiary revision, statement line, instrument reference.
- Coordinate with [Accounts](../Accounts/README.md), [Workflow](../Workflow/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Bank reconciliation, uncleared cheques, liquidity forecast.

## Acceptance scenario M10-01

Timeout after transmission requires status enquiry before retry. A returned cheque reopens the balance.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M10.01 | [Bank accounts and beneficiaries](Bank-accounts-and-beneficiaries.md) | `bank_account`, `bank_verification` | Treasury clerk → Treasurer |
| M10.02 | [Cashbooks and petty cash](Cashbooks-and-petty-cash.md) | `cashbook`, `cash_entry` | Cashier → Treasurer |
| M10.03 | [Payment batches](Payment-batches.md) | `payment_batch`, `payment_line` | Payment maker → Payment releaser |
| M10.04 | [Transfers and cheques](Transfers-and-cheques.md) | `bank_transfer`, `instrument_event` | Treasury clerk → Treasurer |
| M10.05 | [Bank reconciliation](Bank-reconciliation.md) | `statement`, `statement_line`, `bank_match` | Reconciliation officer → Controller |
| M10.06 | [Loans and financing](Loans-and-financing.md) | `loan`, `instalment` | Treasury analyst → Treasurer |
| M10.07 | [Cash forecasts](Cash-forecasts.md) | `cash_forecast`, `cash_projection` | Treasury analyst → Treasurer |
| M10.08 | [Customer receipts and unapplied cash](Customer-receipts-and-unapplied-cash.md) | `customer_receipt`, `receipt_match` | Cash application officer → Treasury supervisor |
| M10.09 | [Bank guarantees](Bank-guarantees.md) | `bank_guarantee`, `guarantee_event` | Treasury officer → Treasurer |
