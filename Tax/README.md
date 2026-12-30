# M09 · Sri Lanka tax administration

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
