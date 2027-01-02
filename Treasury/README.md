# M10 · Banking and cash

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Treasury))
    M10.01 Bank accounts and beneficiaries
    M10.02 Cashbooks and petty cash
    M10.03 Payment batches
    M10.04 Transfers and cheques
    M10.05 Bank reconciliation
    M10.06 Loans and financing
    M10.07 Cash forecasts
    M10.08 Customer receipts and unapplied cash
    M10.09 Bank guarantees
```

### Related end-to-end journeys

- [55 · Hire to retire](../V2/55-Hire-to-retire.md)
- [65 · Order to cash](../V2/65-Order-to-cash.md)
- [75 · Source to pay](../V2/75-Source-to-pay.md)
- [90 · Record to report](../V2/90-Record-to-report.md)
- [93 · Rent to return](../V2/93-Rent-to-return.md)
- [X1 · Offline checkout to till close](../V2/X1-Offline-checkout-to-till-close.md)
- [X2 · Online checkout to settlement](../V2/X2-Online-checkout-to-settlement.md)
- [X4 · Travel request to reimbursement](../V2/X4-Travel-request-to-reimbursement.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M10.01 · Bank accounts and beneficiaries](Bank-accounts-and-beneficiaries.md) | Treasury clerk → Treasurer | Register account | Activate |
| [UC-M10.02 · Cashbooks and petty cash](Cashbooks-and-petty-cash.md) | Cashier → Treasurer | Open float | Replenish |
| [UC-M10.03 · Payment batches](Payment-batches.md) | Payment maker → Payment releaser | Select due items | Reconcile line outcomes |
| [UC-M10.04 · Transfers and cheques](Transfers-and-cheques.md) | Treasury clerk → Treasurer | Reserve instrument | Confirm or return |
| [UC-M10.05 · Bank reconciliation](Bank-reconciliation.md) | Reconciliation officer → Controller | Import statement | Sign reconciliation |
| [UC-M10.06 · Loans and financing](Loans-and-financing.md) | Treasury analyst → Treasurer | Register drawdown | Reconcile outstanding principal |
| [UC-M10.07 · Cash forecasts](Cash-forecasts.md) | Treasury analyst → Treasurer | Load open balances | Publish cash gaps |
| [UC-M10.08 · Customer receipts and unapplied cash](Customer-receipts-and-unapplied-cash.md) | Cash application officer → Treasury supervisor | Identify receipt | Resolve residuals |
| [UC-M10.09 · Bank guarantees](Bank-guarantees.md) | Treasury officer → Treasurer | Record facility terms | Verify claim, extension or release |
