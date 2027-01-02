# M09 · Sri Lanka tax administration

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Tax preparer / company tax reviewer

**Practical example** — [Reproducible calculations](Field-Guide.md)

## Functional scope

Registration profiles, VAT, SSCL, withholding, tax adjustments, filing workpapers and submission evidence.

## Main workflow

Determine applicability → calculate → review → post → reconcile → file and retain acknowledgement.

## Data and interfaces

- Key business fields include tax point, registration, rule version, base, classification, amount, return reference.
- Coordinate with [Master-Data](../Master-Data/README.md), [Documents](../Documents/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Sales and purchase schedules, exceptions, return-to-ledger bridge.

## Acceptance scenario M09-01

Missing effective rule blocks issue. A later rule change leaves an issued invoice unchanged.

[Invoice requirements](Invoice.md)

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M09.01 | [Registrations and tax rules](Registrations-and-tax-rules.md) | `tax_registration`, `tax_rule` | Tax analyst → Tax reviewer |
| M09.02 | [VAT and invoice validation](VAT-and-invoice-validation.md) | `vat_record`, `vat_line` | Tax preparer → Tax reviewer |
| M09.03 | [SSCL assessment](SSCL-assessment.md) | `levy_assessment`, `levy_base` | Tax preparer → Tax reviewer |
| M09.04 | [Withholding and certificates](Withholding-and-certificates.md) | `withholding`, `withholding_item` | AP tax officer → Tax reviewer |
| M09.05 | [Income tax workpapers](Income-tax-workpapers.md) | `income_workpaper`, `tax_adjustment` | Tax accountant → Tax reviewer |
| M09.06 | [Returns and payments](Returns-and-payments.md) | `tax_return`, `filing_event`, `tax_return_line` | Tax preparer → Authorized filer |
| M09.07 | [Tax exceptions and amendments](Tax-exceptions-and-amendments.md) | `tax_exception`, `tax_resolution` | Tax analyst → Tax reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Tax))
    M09.01 Registrations and tax rules
    M09.02 VAT and invoice validation
    M09.03 SSCL assessment
    M09.04 Withholding and certificates
    M09.05 Income tax workpapers
    M09.06 Returns and payments
    M09.07 Tax exceptions and amendments
```

### Related end-to-end journeys

- [65 · Order to cash](../V2/65-Order-to-cash.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M09.01 · Registrations and tax rules](Registrations-and-tax-rules.md) | Tax analyst → Tax reviewer | Confirm company applicability | Release rules |
| [UC-M09.02 · VAT and invoice validation](VAT-and-invoice-validation.md) | Tax preparer → Tax reviewer | Resolve supply and registration | Record tax and adjustments |
| [UC-M09.03 · SSCL assessment](SSCL-assessment.md) | Tax preparer → Tax reviewer | Group turnover by activity | Reconcile levy |
| [UC-M09.04 · Withholding and certificates](Withholding-and-certificates.md) | AP tax officer → Tax reviewer | Identify payment type | Issue certificate |
| [UC-M09.05 · Income tax workpapers](Income-tax-workpapers.md) | Tax accountant → Tax reviewer | Import signed profit | Review provision |
| [UC-M09.06 · Returns and payments](Returns-and-payments.md) | Tax preparer → Authorized filer | Compile schedules | Record receipt and payment |
| [UC-M09.07 · Tax exceptions and amendments](Tax-exceptions-and-amendments.md) | Tax analyst → Tax reviewer | Investigate inconsistent classification | Record acceptance |
